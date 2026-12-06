# LLM 内部原理

现代 LLM 的架构核心：Transformer、MoE、注意力机制数学原理、RoPE、GQA、KV Cache，以及推动 2026 年模型设计的推理最优（Inference-Optimal）缩放趋势。

本章涵盖大语言模型背后的核心概念。理解这些内部原理对于制定合理的 AI 系统架构决策至关重要。关于这些架构选择在工程实践中的影响，请参阅[推理优化](../04-inference-optimization/)（KV Cache、PagedAttention）、[模型分类学](../02-model-landscape/01-model-taxonomy.md)（生产环境中的 MoE 模型），以及[术语表](../GLOSSARY.md)中关于 MoE、RoPE、ALiBi、GQA 和 MLA 的定义。

## 目录

- [Transformer 革命](#the-transformer-revolution)
- [架构变体](#architecture-variants)
- [混合专家（MoE）](#mixture-of-experts-moe)
- [缩放定律：训练最优 vs. 推理最优](#scaling-laws-training-vs-inference-optimal)
- [原生多模态](#native-multimodality)
- [自注意力机制](#self-attention-mechanism)
- [多头注意力](#multi-head-attention)
- [位置编码](#position-encodings)
- [前馈网络](#feed-forward-networks)
- [层归一化](#layer-normalization)
- [整体串联](#putting-it-all-together)
- [关键数字速记](#key-numbers-to-know)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## Transformer 革命 <a id="the-transformer-revolution"></a>

2017 年以前，序列建模主要依赖循环神经网络架构（RNN、LSTM），它们按顺序逐个处理 Token。这带来了两个问题：

1. **训练速度慢**：顺序处理阻碍了并行计算
2. **长距离依赖难以捕捉**：信息必须依次流经大量的隐藏状态（Hidden States）

《Attention Is All You Need》（Vaswani 等，2017）提出的 Transformer 架构通过用自注意力（Self-Attention）替代循环结构，同时解决了这两个问题。

**面向分布式系统工程师的心智模型：**
可以把循环结构想象成一条单线程请求流水线，每一步都必须依赖上一步的结果；而自注意力则像一张全连接图，其中每个节点都可以并行向其他所有节点发起查询。

```mermaid
flowchart LR
    subgraph RNN ["RNN 顺序处理"]
        A1[t1] --> A2[t2]
        A2 --> A3[t3]
        A3 --> A4[t4]
    end
    subgraph TX ["Transformer 并行处理"]
        B1[t1]
        B2[t2]
        B3[t3]
        B4[t4]
        B1 <--> B2
        B1 <--> B3
        B1 <--> B4
        B2 <--> B3
        B2 <--> B4
        B3 <--> B4
    end
```

---

## 架构变体 <a id="architecture-variants"></a>

根据使用原始 Transformer 的哪些部分，衍生出了三种主要架构变体：

| 架构 | 注意力类型 | 代表模型 | 最适用场景 |
|------|-----------|----------|-----------|
| 仅编码器（Encoder-only） | 双向注意力 | BERT、RoBERTa | 分类、命名实体识别（NER）、Embedding |
| 仅解码器（Decoder-only） | 因果注意力（从左到右） | GPT-3、Llama、Qwen、Mistral | 文本生成、对话 |
| 编码器-解码器（Encoder-Decoder） | 交叉注意力（Cross-attention） | T5、BART | 翻译、摘要 |
| 因果编码器-解码器（2026） | 因果注意力；Decoder 的 KV 从 Encoder 状态投影得到 | DeepSeek V4.1-Flash | 具备极小 KV Cache 的长上下文服务 |

### 仅解码器架构（当今绝大多数 LLM）

```
┌─────────────────────────────────────────────────────┐
│                 Decoder 模块 (×N)                   │
│  ┌───────────────────────────────────────────────┐  │
│  │        掩码自注意力 (Masked Self-Attention)    │  │
│  │       （每个 Token 仅关注其之前的 Token）       │  │
│  └───────────────────────────────────────────────┘  │
│                         │                           │
│            残差连接与归一化 (Add & Norm)             │
│                         │                           │
│  ┌───────────────────────────────────────────────┐  │
│  │         前馈网络 (Feed-Forward Network)       │  │
│  └───────────────────────────────────────────────┘  │
│                         │                           │
│            残差连接与归一化 (Add & Norm)             │
└─────────────────────────────────────────────────────┘
                          │
                          ▼
               输出概率 (Output Probabilities)
```

**为什么仅解码器架构占据主导地位：**
- 架构最为简洁
- 预训练目标（下一个 Token 预测）与文本生成任务天然契合
- 能够随算力规模良好扩展

### 仅编码器架构（BERT 风格）

使用双向注意力，每个 Token 都能看到序列中的所有其他 Token。它无法进行自回归文本生成，但在理解类任务上表现卓越。

**工程实践价值：**
- 经微调后用于分类任务（意图识别、情感分析）
- 作为 Embedding 模型的骨干网络
- 在特定任务上体积更小、推理更快

### 编码器-解码器架构（编码器的回归）

尽管仅解码器架构仍占主导，但编码器已不再仅作为 T5 风格的翻译栈出现，而是重新回归到大型生成式模型内部。公开的典型案例是 **DeepSeek V4.1-Flash**（2026 年 9 月 10 日发布，MIT 开源权重）：它采用**因果编码器-解码器（Causal Encoder-Decoder）**架构，40 层网络拆分为 20 层因果编码器与 20 层解码器，解码器的全局 KV Cache 由编码器最终隐藏状态投影而来。据 DeepSeek 报告，其预填充（Prefill）阶段每 Token 激活 8B 参数，解码（Decode）阶段激活 16B 参数，且每 Token 全局 KV Cache 仅占 890 字节，约为 V4-Flash 的 1/4。

**对系统设计的意义：** 如今 Prefill 和 Decode 阶段的激活参数量不再相同，KV Cache 也不再是每层一组独立的 K/V 栈。无论是“FLOPs = 2 × 激活参数量”还是教科书上的 KV 计算公式，现在都必须以模型卡（Model Card）中的实际参数为准。参见[预填充与解码阶段](06-inference-pipeline.md#prefill-and-decode-phases)。

---

## 混合专家（MoE） <a id="mixture-of-experts-moe"></a>

**开源前沿模型的默认架构（包括 DeepSeek V4 与 V4.1、Kimi K3、GLM-5.3、Qwen3.8、MiMo-V2.6、Tencent Hy4，以及 2026 年 10 月发布的 Mistral Large 4 和 Meta Muse Spark Open；早期代表有 Llama 4 Maverick 和 Mixtral）。** Google 的 Gemini 技术报告与模型卡同样描述了稀疏 MoE Transformer；而 OpenAI 和 Anthropic 从未公开其内部架构，因此任何关于 GPT 或 Claude 内部结构的说法都应视为猜测。

混合专家（Mixture of Experts, MoE）将密集的前馈网络（Feed-Forward Network, FFN）替换为多个“专家（Experts）”以及一个负责选择由哪些专家处理给定 Token 的“路由器（Router）”。

```
┌─────────────────────────────────────────────────────┐
│                  MoE 层 (Decoder)                   │
│  ┌───────────────────────────────────────────────┐  │
│  │             注意力层 (Attention Layer)         │  │
│  └───────────────────────────────────────────────┘  │
│                         │                           │
│                 ┌───────▼───────┐                   │
│                 │ 路由器 (Router)│                   │
│                 └─┬───┬───┬───┬─┘                   │
│          ┌────────┘   │   │   └────────┐            │
│          ▼            ▼   ▼            ▼            │
│   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐│
│   │ 专家 1   │ │ 专家 2   │ │ 专家 3   │ │ 专家 N   ││
│   └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘│
│        └────────────┴───┬───┴────────────┘          │
└─────────────────────────▼───────────────────────────┘
```

### 系统设计中的关键 MoE 细节：
1. **总参数量 vs. 激活参数量**：Xiaomi MiMo-V2.6-Pro（2026 年 9 月）总计存储 1.02T 参数，但每个 Token 仅激活 42B 参数。DeepSeek V4 Pro 为 1.6T 总参数 / 49B 激活参数。Llama 4 Maverick 为 400B 总参数 / 17B 激活参数，并在交替的 MoE 层中配置了 128 个路由专家和 1 个共享专家。
    - **显存约束**：所有专家都必须常驻在显存中的某个位置。1.02T 参数在 FP8 精度下约占 1 TB，即使量化到 4-bit 在未计入 KV Cache 前也超过 500 GB。Xiaomi 的 SGLang 部署方案将 MiMo-V2.6-Pro 分布在两台 8 卡 GPU 节点上（16 路张量并行）。
    - **算力约束**：单 Token 的 FLOPs 随 42B 激活参数量缩放，而非随 1.02T 总参数量缩放。
    - **大 Batch 下的陷阱**：不同的 Token 会被路由到不同的专家，因此大 Batch 在每一步都会触及绝大多数专家，从而使显存带宽节省幅度大幅缩水。MoE 服务本质上是一个专家放置与全对全（All-to-All）通信问题（即专家并行，Expert Parallelism），而不仅仅是“一个更小的模型”。
2. **路由坍缩（Routing Collapse）**：如果路由器总是只挑选某一个专家，其他专家就无法得到训练。现代模型使用**负载均衡损失（Load Balancing Loss）**和**辅助损失（Auxiliary Losses）**来确保所有专家都能被充分利用。
3. **DeepSeek 的演进**：**多头潜在注意力（Multi-head Latent Attention, MLA）**（最早引入于 DeepSeek-V2）与**无辅助损失负载均衡（Auxiliary-loss-free Load Balancing）**（DeepSeek-V3）已成为提升 MoE 效率的事实标准，其他实验室也纷纷采纳了 MLA（如 Kimi K2、Tencent Hy4）。而 DeepSeek 本身已继续向前推进：V4（2026 年 4 月预览）采用了压缩稀疏注意力（Compressed Sparse Attention）与重度压缩注意力（Heavily Compressed Attention）的混合架构，据 DeepSeek 称在 1M Token 上下文下其 KV Cache 仅需 V3.2 的约 10%，单 Token FLOPs 仅为 27%。V4.1-Flash（2026 年 9 月）进一步引入了压缩稀疏注意力 2（Compressed Sparse Attention 2）和 FP4 KV 缓存（参见[注意力机制](03-attention-mechanisms.md#hybrid-and-sparse-attention-in-2026-open-models)）。

单 Token 的路由决策流程如下：

```mermaid
flowchart TD
    A["Token"] --> B["注意力层 (Attention layer)"]
    B --> C["路由器 (Router)"]
    C -->|"Top-2 路由"| D["专家 1"]
    C -->|"Top-2 路由"| E["专家 3"]
    C -.跳过.-> F["专家 2"]
    C -.跳过.-> G["专家 N"]
    D --> H["加权求和"]
    E --> H
    H --> I["下一层"]
```

---

## 缩放定律：训练最优 vs. 推理最优 <a id="scaling-laws-training-vs-inference-optimal"></a>

最初的 Chinchilla 缩放定律（2022）关注的是**训练最优（Training-Optimal）**：即在给定训练预算下寻找最佳的模型尺寸。

如今行业已经全面转向**推理最优（Inference-Optimal）**缩放：
- **过度训练（Over-training）**：用海量数据（15T+ Token）对较小的模型（例如 Llama 3 8B）进行训练，远远超出 Chinchilla 最优点。
- **原因**：服务数百万用户所产生的长期推理成本，远远超过一次性的训练成本。把一个 7B 模型多训练 10 倍，其部署推理成本依然远低于在 Chinchilla 最优点训练出来的 70B 模型。

---

## 原生多模态 <a id="native-multimodality"></a>

早期模型采用**视觉适配器（Vision Adapters）**（将冻结的 CLIP 风格视觉编码器连接到 LLM）。而前沿模型现在普遍采用**原生多模态（Native Multimodality）**训练，2026 年的开源模型展示了这一设计已经推进到何种程度：

- **共享词表（Shared Vocabulary）**：视觉 Token 与文本 Token 共存于同一个潜在空间中。
- **统一 Transformer（Uniform Transformer）**：相同的网络模块同时处理像素与文本。
- **无编码器输入（Encoder-free inputs）**：Gemma 4 12B "Unified"（2026 年 6 月，Apache 2.0 协议）直接通过轻量级线性层将原始图像块（Image Patches）和音频波形投影到 LLM 的 Embedding 空间中，完全省去了独立的视觉编码器。
- **开源旗舰默认支持多模态**：MiMo-V2.6 接收文本、图像、视频和音频；GLM-5.3-Flash 是首个原生多模态 GLM-5 模型，专为 GUI Agent 打造；DeepSeek V4.1-Flash 也加入了原生图像输入支持。如今自部署推理栈不仅要为文本 Token 预留预算，还必须为图像和音频 Token 做好容量规划。
- **优势**：相比基于适配器的方案，具备更强的空间推理能力与跨模态对齐（Cross-modal Grounding）效果。

---

## 自注意力机制 <a id="self-attention-mechanism"></a>

自注意力是 Transformer 的核心创新，它允许每个 Token“关注（attend to）”（即从中聚合信息）序列中的所有其他 Token。

### 直觉理解

考虑句子："The animal didn't cross the street because it was too tired."（这只动物没有过马路，因为它太累了。）

其中的 "it" 指代什么？理解这句话需要将 "it" 与 "animal" 关联起来。自注意力通过计算所有 Token 对之间的相关性得分来学习这类联系。

### 数学原理

对于长度为 n、维度为 d 的输入序列 X：

```
Q = XW_Q   (Query：我在寻找什么？)
K = XW_K   (Key：我包含什么信息？)
V = XW_V   (Value：我能贡献什么信息？)

Attention(Q, K, V) = softmax(QK^T / √d_k) × V
```

**分步解析：**
1. **QK^T**：点积计算用于衡量 Query 与 Key 之间的相似度（得到 n × n 矩阵）
2. **/ √d_k**：进行缩放，防止维度较大时 Softmax 进入饱和区
3. **softmax**：将分数转换为概率分布（每行之和为 1）
4. **× V**：基于注意力权重对 Value 进行加权求和

### 为什么要除以 √d_k 进行缩放？

**高频面试题**：这道题经常被问到，因为它能考察候选人对数值稳定性的理解。

如果不进行缩放，随着维度 d 的增大，点积结果会按比例增长。过大的点积值会把 Softmax 推入梯度趋近于零的饱和区域，导致梯度消失。

```python
# 不缩放（当 d 较大时会出现数值问题）
d = 512
q = np.random.randn(d)
k = np.random.randn(d)
dot = np.dot(q, k)  # 期望量级：~√d ≈ 22.6

# 缩放后
scaled_dot = dot / np.sqrt(d)  # 期望量级：~1
```

### 注意力复杂度

| 运算 | 时间复杂度 | 空间复杂度 |
|------|-----------|-----------|
| QK^T 计算 | O(n²d) | O(n²) |
| Softmax | O(n²) | O(n²) |
| 与 V 加权求和 | O(n²d) | O(nd) |

O(n²) 的复杂度限制了上下文长度。100K 大小的上下文窗口意味着每一层都需要执行 100 亿次注意力计算。

---

## 多头注意力 <a id="multi-head-attention"></a>

现代 Transformer 不再只使用单组注意力，而是并行运行多个“头（Heads）”，以同时关注不同的特征维度。

```
┌─────────────────────────────────────────────────────────────┐
│                多头注意力 (Multi-Head Attention)              │
│                                                              │
│   ┌─────────┐  ┌─────────┐  ┌─────────┐       ┌─────────┐   │
│   │ Head 1  │  │ Head 2  │  │ Head 3  │  ...  │ Head h  │   │
│   │ d_k=64  │  │ d_k=64  │  │ d_k=64  │       │ d_k=64  │   │
│   └────┬────┘  └────┬────┘  └────┬────┘       └────┬────┘   │
│        │            │            │                  │        │
│        └────────────┴────────────┴──────────────────┘        │
│                              │                               │
│                       拼接 (Concatenate)                      │
│                              │                               │
│                      W_O（线性投影）                          │
└─────────────────────────────────────────────────────────────┘
```

**为什么要使用多个头？**
- 不同的头学习不同的语言模式（句法、语义、指代消解）
- 类似于集成学习（Ensemble）方法：多视角表征能够提升模型鲁棒性
- 支持跨注意力头的并行计算

**典型配置：**
- GPT-3 175B：96 个头 × 128 维 = 总维度 12,288
- Llama 2 70B：64 个头 × 128 维 = 总维度 8,192

### 分组查询注意力（GQA）

**生产系统关键技术**：标准多头注意力（MHA）要求在 KV Cache 中为每个注意力头分别存储独立的 K 和 V。而分组查询注意力（Grouped Query Attention, GQA）则让一组 Query 头共享同一组 K 和 V。

| 注意力类型 | 每个 Query 组对应的 K,V 比例 | KV Cache 缩减倍数 | 代表模型 |
|-----------|----------------------------|-------------------|---------|
| 多头注意力（MHA） | 1:1 | 基准值 | GPT-3 |
| 分组查询注意力（GQA） | 典型值 8:1 | ~8x | Llama 2 70B、Llama 3、Mistral |
| 多查询注意力（MQA） | 全部:1 | ~n_heads × | PaLM、Falcon |

**工程实际影响：**
以 Llama 3 70B（注意力结构与 Llama 2 70B 相同）在 8K 上下文（BF16 精度）下为例：
- 若采用 MHA 的 KV Cache（假设有 64 个 KV 头）：每个请求约占 21 GB
- 实际采用 GQA 的 KV Cache（8 个 KV 头）：每个请求仅约 2.7 GB

这会直接影响最大并发 Batch Size，从而决定系统的整体吞吐量。

---

## 位置编码 <a id="position-encodings"></a>

自注意力本身具有置换不变性（Permutation-invariant）。如果没有位置信息，“dog bites man”（狗咬人）和“man bites dog”（人咬狗）在模型看来将是完全一样的。位置编码（Position Encodings）负责向序列中注入顺序信息。

### 正弦位置编码（原始 Transformer）

利用不同频率的正弦和余弦函数：

```
PE(pos, 2i) = sin(pos / 10000^(2i/d))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d))
```

**特性：**
- 确定性计算，不含可学习参数
- 理论上可外推（Extrapolate）至更长序列
- 但在实践中外推效果并不理想

### 可学习绝对位置编码（Learned Absolute）

为每个绝对位置分别学习一个独立的 Embedding 向量：

```python
position_embeddings = nn.Embedding(max_length, d_model)
```

**特性：**
- 实现简单且有效
- 无法外推到训练长度之外
- 绝大多数早期模型采用（GPT-2、BERT）

### 旋转位置编码（RoPE）

通过旋转 Query 和 Key 向量来编码位置信息：

```
RoPE(x, pos) = x × cos(pos × θ) + rotate(x) × sin(pos × θ)
```

**特性：**
- 相对位置编码：注意力得分取决于相对距离 (pos_q - pos_k)
- 外推能力优于绝对位置编码
- 广泛用于：Llama、Mistral、PaLM、Qwen、DeepSeek
- 上下文扩展：Position Interpolation、YaRN 等缩放方法可以拉伸已训练好的 RoPE 上下文窗口。Qwen3.8-Flash-Next 原生支持 262K 上下文，结合 YaRN 可扩展至 1M。

### ALiBi（线性偏置注意力）

直接向注意力分数矩阵中添加与位置距离成正比的偏置项：

```
Attention = softmax(QK^T / √d_k - m × distance)
```

其中 m 是特定于注意力头的斜率常数，distance 为 |pos_q - pos_k|。

**特性：**
- 无需修改 Embedding 层
- 具备极佳的长度外推能力
- 应用于：BLOOM、MPT

### 位置编码方案对比

| 方法 | 外推能力 | 计算开销 | 现代应用情况 |
|------|---------|---------|-------------|
| 正弦编码（Sinusoidal） | 差 | 无 | 极少使用 |
| 可学习绝对编码（Learned） | 无 | 极低 | 早期遗留模型 |
| RoPE | 良好 | ~5% | 绝大多数 LLM |
| ALiBi | 极佳 | ~2% | 部分 LLM |

---

## 前馈网络 <a id="feed-forward-networks"></a>

每个 Transformer 层中都包含一个前馈网络（FFN），用于独立处理序列中的每个位置：

```python
def feed_forward(x):
    hidden = activation(x @ W1 + b1)  # 扩展：d → 4d
    output = hidden @ W2 + b2         # 收缩：4d → d
    return output
```

**核心属性：**
- 逐位置独立处理（Position-wise）：对每个位置应用相同的权重
- 扩展倍率：通常为 4 倍（例如 4096 → 16384 → 4096）
- 参数集中地：FFN 占据了单层网络约 2/3 的参数量

### 激活函数

| 激活函数 | 公式 | 特性 | 使用场景 |
|---------|------|------|---------|
| ReLU | max(0, x) | 简单、具有稀疏性 | 原始 Transformer |
| GELU | x × Φ(x) | 平滑，用于 BERT | GPT-2、BERT |
| SwiGLU | Swish(xW) × xV | 当前最优（SOTA） | Llama、PaLM |

SwiGLU 引入了门控机制，以 FFN 参数量增加约 50% 为代价换取了更优的模型性能。

### GLU 变体

```python
# 标准 FFN
hidden = gelu(x @ W1)
output = hidden @ W2

# SwiGLU FFN
gate = silu(x @ W_gate)
hidden = x @ W_up
output = (gate * hidden) @ W_down
```

---

## 层归一化 <a id="layer-normalization"></a>

层归一化（Layer Normalization）通过对激活值进行归一化来稳定训练过程：

```python
def layer_norm(x, gamma, beta):
    mean = x.mean(dim=-1, keepdim=True)
    var = x.var(dim=-1, keepdim=True)
    normalized = (x - mean) / sqrt(var + eps)
    return gamma * normalized + beta
```

### Pre-LN vs Post-LN

**Post-LN（原始 Transformer）：**
```
x = LayerNorm(x + Attention(x))  # Post-LN：残差连接后归一化
```

**Pre-LN（现代 LLM）：**
```
x = x + Attention(LayerNorm(x))  # Pre-LN：子层计算前归一化
```

| 变体 | 训练稳定性 | 最终效果 | 使用情况 |
|------|-----------|---------|---------|
| Post-LN | 较难稳定 | 略好 | 早期原始论文 |
| Pre-LN | 更容易稳定 | 良好 | 绝大多数现代 LLM |

Pre-LN 已成为行业标准，因为它无需极其精细的学习率预热与调参即可稳定训练更深的网络。

### RMSNorm

一种省去均值中心化（Mean Centering）步骤的简化归一化方法：

```python
def rms_norm(x, gamma):
    rms = sqrt(mean(x^2) + eps)
    return gamma * (x / rms)
```

计算速度比 LayerNorm 快约 10-15%，而性能表现相近。应用于 Llama、Mistral 等模型。

---

## 整体串联 <a id="putting-it-all-together"></a>

一个完整的 Transformer 层：

```python
class TransformerLayer:
    def __init__(self, d_model, n_heads, d_ff):
        self.attn_norm = RMSNorm(d_model)
        self.attn = MultiHeadAttention(d_model, n_heads)
        self.ff_norm = RMSNorm(d_model)
        self.ff = SwiGLU_FFN(d_model, d_ff)
    
    def forward(self, x, mask=None):
        # 带残差连接的 Pre-Norm 注意力
        h = x + self.attn(self.attn_norm(x), mask)
        # 带残差连接的 Pre-Norm FFN
        out = h + self.ff(self.ff_norm(h))
        return out
```

**完整模型结构：**
```
Token IDs → Embedding → [Transformer 层 × N] → 输出归一化 (Output Norm) → LM Head → Logits
```

---

## 关键数字速记 <a id="key-numbers-to-know"></a>

### 模型规模

| 模型 | 参数量 | 层数 | 注意力头数 | 隐藏维度 | FFN 维度 |
|------|-------|------|-----------|---------|---------|
| GPT-3 | 175B | 96 | 96 | 12,288 | 49,152 |
| Llama 2 70B | 70B | 80 | 64 | 8,192 | 28,672 |
| Llama 2 7B | 7B | 32 | 32 | 4,096 | 11,008 |
| Mistral 7B | 7B | 32 | 32 | 4,096 | 14,336 |

### 显存需求

```
模型权重显存 ≈ 单参数字节数 × 参数量
- 70B 模型 BF16 精度：~140 GB；FP8：~70 GB；FP4（NVFP4/MXFP4，含块缩放因子）：~37-40 GB
- 7B 模型 BF16 精度：~14 GB

每 Token 的 KV Cache 占用（BF16，标准 MHA/GQA 注意力）：
= 2（K 与 V）× 层数 × kv_heads × head_dim × 2 字节
- Llama 2/3 70B（80 层、8 个 KV 头、head_dim 为 128）：
  2 × 80 × 8 × 128 × 2 = 320 KiB / Token
- 8K 上下文下：单请求约 2.7 GB；128K 上下文（Llama 3.1）下：约 43 GB
- 同等规格采用完整 MHA（64 个 KV 头）：每 Token 2.6 MB，8K 上下文下约 21 GB
- MLA、滑动窗口、线性注意力混合架构以及压缩 KV 会打破这一公式：
  DeepSeek V4.1-Flash 报告其全局 KV Cache 仅需 890 字节 / Token
  （其滑动窗口 KV 另计，且受限于窗口长度上限）
```

### 算力需求

```
单 Token 前向传播计算量（FLOPs）≈ 2 × 激活参数量
- 70B 密集模型：约 140 GFLOPs / Token
- 生成 100 个 Token：约 14 TFLOPs

H100 SXM：约 989 TFLOPS 密集 BF16 算力，约 3.35 TB/s HBM 显存带宽
- Batch=1 时计算 1 个 Token 的算术耗时：约 0.14 ms
- 读取一次 140 GB 的 BF16 权重耗时：约 42 ms
- Batch=1 时的解码阶段受显存带宽限制约 300 倍；通过 Batch 批处理可将每次权重读取分摊到多个请求上
  （实践中 70B BF16 模型需跨 2 张及以上 GPU 部署，但此处的算力与带宽比值正是核心要点）
```

---

## 核心要点

- 从 RNN 到 Transformer 的转变核心在于**并行化**而非仅仅是生成质量提升，这也正是后来 GPU 缩放定律得以成立的根本原因。
- MoE 将总参数量（显存成本）与激活参数量（计算成本）解耦：MiMo-V2.6-Pro 存储了 1.02T 参数，但每个 Token 仅用 42B 参数参与计算。这种节省在小 Batch 时最显著；而在大 Batch 下，每一步几乎都会触及绝大多数专家。
- 在生产环境中，推理最优缩放优于 Chinchilla 定律：由于模型全生命周期内的推理成本远超训练成本，对小模型进行过度训练更具经济性。
- GQA 是基础的 KV Cache 优化手段（在 Llama 70B 上实现 8 倍缩减）；在讨论推理服务成本之前，务必先理解 N:G 的头数比例。2026 年的开源旗舰模型通过 MLA、滑动窗口与线性注意力混合架构及压缩 KV 走得更远，不同模型间单 Token 的 KV 字节数如今已相差数个数量级。请依据模型卡（Model Card）而非教科书公式来估算显存规模。
- 搭配 RMSNorm 的 Pre-LN 是现代模型的默认选择；如果在面试回答中听到有人使用 Post-LN，说明对方参考的还是 2018 年的论文。

---

## 面试问题

### 问：解释为什么 Transformer 注意力机制的复杂度是 O(n²)，以及有哪些替代方案？

**高分回答：**
注意力机制（Attention）会计算所有 Token 之间的两两相似度。对于长度为 n 的序列：
- 每个注意力头的 QK^T 计算为 [n, d] × [d, n] = n² 次乘法运算
- 注意力权重存储开销：n² 个浮点数

替代方案：
- 稀疏注意力（Sparse Attention，如 Longformer）：采用局部 + 全局注意力模式，复杂度为 O(n)
- 线性注意力（Linear Attention，如 Performer）：使用随机特征近似，复杂度为 O(n)
- Flash Attention：计算复杂度仍为 O(n²)，但通过算子融合（Kernel Fusion）将显存复杂度降至 O(n)
- 状态空间模型（State-Space Models，如 Mamba）：完全线性的 O(n) 复杂度
- 混合架构（2026 年生产环境主流方案）：将线性注意力层或滑动窗口层与少量全注意力层或稀疏注意力层交错排布。例如 Qwen3.8-Flash-Next 每 4 层中有 3 层运行 Gated DeltaNet；MiMo-V2.6-Pro 则采用了 60 层滑动窗口注意力搭配 10 层全局注意力。

权衡之处：实现完整的长距离依赖需要 O(n²) 的交互，但大多数任务并不需要计算所有 Token 之间的两两交互。纯线性注意力会损失精确召回能力，这正是生产级模型保留部分全注意力层或稀疏注意力层、而非完全舍弃它们的原因。

### 问：什么是 KV Cache，为什么它对推理服务至关重要？

**高分回答：**
在自回归生成（Autoregressive Generation）过程中，模型每次只生成一个 Token。如果不使用缓存，每一步都需要重新计算之前所有 Token 的 K 和 V。

KV Cache 会保存之前所有位置的 K 和 V。每当生成新 Token 时：
1. 仅针对当前新位置计算 Q、K、V
2. 将新的 K、V 拼接到已缓存的 K、V 之后
3. 使用完整的 K、V 计算注意力

这使得每个新 Token 在 K 和 V 计算上的复杂度从 O(n) 降低到 O(1)。

**代价：** 显存占用会随序列长度线性增长。以 Llama 70B（GQA、8 个 KV 头、BF16 精度）为例，8K 上下文下每个请求的 KV Cache 约为 2.7 GB，而在 128K 上下文下约为 43 GB；如果没有 GQA，显存占用还将再放大 8 倍。这限制了推理批大小（Batch Size），并需要借助 PagedAttention、KV 量化（FP8 KV Cache 配合 FP4 权重是 2026 年最具代表性的推理服务配置）以及主机内存卸载（Offload）等技术来缓解。

### 问：为什么现代 LLM 采用 Pre-LN 而不是 Post-LN？

**高分回答：**
Pre-LN 将归一化层放置在每个子层之前而非之后，从而为梯度通过残差连接（Residual Connections）回传提供了一条更直接的路径。

在 Post-LN 结构中，梯度必须经过归一化层，这在训练初期容易引发不稳定，因此 Post-LN 需要学习率预热（Learning Rate Warmup）和精细的参数初始化。

Pre-LN 无需特殊初始化即可训练极深的模型（100 层以上）。其代价是最终性能可能会略低一点，但在工程实践中，训练稳定性的收益远大于这点损失。

### 问：MHA、MQA 和 GQA 之间有什么区别？

**高分回答：**
这三者都是多头注意力机制的变体，核心区别在于 K 和 V 注意力头的共享方式不同：

- **MHA（多头注意力，Multi-Head Attention）**：每个 Query 头都有独立的 K 和 V 头，比例为 N:N。
- **MQA（多查询注意力，Multi-Query Attention）**：所有 Query 头共享同一组 K 和 V 头，比例为 N:1。
- **GQA（分组查询注意力，Grouped-Query Attention）**：将 Query 头分组，每组共享一组 K 和 V 头，比例为 N:G（通常 G=8）。

对 KV Cache 显存占用的影响：
- MHA：完整大小
- MQA：1/N 大小（但模型质量会下降）
- GQA：1/G 大小（最佳权衡）

Llama 2 70B 采用 GQA，用 8 个 KV 头对应 64 个 Query 头，在几乎不损失模型质量的前提下将 KV Cache 缩小了 8 倍。

---

## 参考资料

- Vaswani 等，"Attention Is All You Need" (2017)
- Su 等，"RoFormer: Enhanced Transformer with Rotary Position Embedding" (2021)
- Press 等，"Train Short, Test Long: Attention with Linear Biases" (ALiBi, 2022)
- Shazeer，"GLU Variants Improve Transformer" (2020)
- Ainslie 等，"GQA: Training Generalized Multi-Query Transformer Models" (2023)
- Peng 等，"YaRN: Efficient Context Window Extension of Large Language Models" (2023)
- DeepSeek-AI，"DeepSeek-V3 Technical Report" (2024)
- [DeepSeek-V4.1-Flash 模型卡](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash) (2026)
- [图解 Transformer（Illustrated Transformer）](https://jalammar.github.io/illustrated-transformer/)
- [带注释的 Transformer（The Annotated Transformer）](https://nlp.seas.harvard.edu/2018/04/03/attention.html)

---

*下一篇：[分词技术深度解析](02-tokenization-deep-dive.md)*
