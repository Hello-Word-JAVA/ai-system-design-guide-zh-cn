# 注意力机制（Attention Mechanisms）

注意力机制（Attention）是使 Transformer 得以成立的核心创新。本章涵盖对于系统设计与技术面试至关重要的数学基础、变体以及优化技术。

## 目录

- [注意力机制基础](#attention-fundamentals)
- [缩放点积注意力](#scaled-dot-product-attention)
- [多头注意力](#multi-head-attention)
- [注意力模式](#attention-patterns)
- [高效注意力变体](#efficient-attention-variants)
- [Flash Attention（v2 至 v4）](#flash-attention)
- [多头潜在注意力（MLA）](#multi-head-latent-attention-mla)
- [KV Cache 优化与上下文缓存](#kv-cache-optimizations--context-caching)
- [工程实践影响](#practical-implications)
- [面试高频问题](#interview-questions)
- [参考资料](#references)

---

## 注意力机制基础 <a id="attention-fundamentals"></a>

### 核心思想

注意力机制允许序列中的每个位置从所有其他位置收集信息。与循环网络（一步一步传递信息）不同，注意力机制建立了直接连接。

**面向分布式系统工程师的心智模型：**
- RNN：沿着链条进行消息传递
- Attention：发布/订阅（Pub/Sub）模式，每个节点都可以向其他所有节点发起查询

### Query、Key、Value 框架

注意力机制对输入使用三种投影（Projection）：

| 组件 | 作用 | 类比 |
|------|------|------|
| Query (Q) | 我在寻找什么？ | 搜索查询词 |
| Key (K) | 我包含什么内容？ | 文档索引 |
| Value (V) | 我能贡献什么信息？ | 文档正文内容 |

```python
# 输入：x 的形状为 [batch, seq_len, d_model]

Q = x @ W_q  # [batch, seq_len, d_k]
K = x @ W_k  # [batch, seq_len, d_k]
V = x @ W_v  # [batch, seq_len, d_v]
```

---

## 缩放点积注意力 <a id="scaled-dot-product-attention"></a>

最基础的注意力计算操作如下：

```python
def scaled_dot_product_attention(Q, K, V, mask=None):
    d_k = Q.shape[-1]
    
    # 计算注意力分数
    scores = Q @ K.transpose(-2, -1)  # [batch, seq_len, seq_len]
    scores = scores / math.sqrt(d_k)  # 缩放
    
    # 应用掩码（用于因果注意力）
    if mask is not None:
        scores = scores.masked_fill(mask == 0, float('-inf'))
    
    # 转换为概率分布
    attention_weights = F.softmax(scores, dim=-1)
    
    # 对 Value 进行加权求和
    output = attention_weights @ V
    
    return output, attention_weights
```

### 为什么要除以 d_k 的平方根？

**面试高频题**：这个问题主要考察数值直觉。

如果不进行缩放，点积结果会随维度增大而增长：
- 对于维度为 d 的向量 q 和 k，若其各分量独立、均值为 0 且方差为 1
- 则期望 E[q . k] = 0，但方差 Var[q . k] = d
- 标准差 = sqrt(d)

当 d 很大时（512 或更高），点积结果可能会变得非常大或非常小。对极大数值做 Softmax 会趋近于独热（one-hot）分布，从而导致梯度消失（Vanishing Gradients）。

```python
# 示例演示
import numpy as np

d = 512
q = np.random.randn(d)
k = np.random.randn(d)

unscaled = np.dot(q, k)        # 量级约 sqrt(512) ~ 22
scaled = unscaled / np.sqrt(d)  # 量级约 1
```

### 因果掩码（Causal Masking）

在自回归生成（Autoregressive Generation）中，每个位置只能关注其前面的位置：

```python
def create_causal_mask(seq_len):
    # 下三角矩阵
    mask = torch.tril(torch.ones(seq_len, seq_len))
    return mask

# seq_len=4 时的示例：
# [[1, 0, 0, 0],
#  [1, 1, 0, 0],
#  [1, 1, 1, 0],
#  [1, 1, 1, 1]]
```

mask=0 的位置会被赋予负无穷的分数，经过 Softmax 后概率变为 0。

---

## 多头注意力 <a id="multi-head-attention"></a>

不使用单一的注意力函数，而是使用多个“头（Heads）”同时关注不同维度的特征：

```python
class MultiHeadAttention(nn.Module):
    def __init__(self, d_model, num_heads):
        super().__init__()
        self.num_heads = num_heads
        self.d_k = d_model // num_heads
        
        self.W_q = nn.Linear(d_model, d_model)
        self.W_k = nn.Linear(d_model, d_model)
        self.W_v = nn.Linear(d_model, d_model)
        self.W_o = nn.Linear(d_model, d_model)
    
    def forward(self, x, mask=None):
        batch_size, seq_len, d_model = x.shape
        
        # 投影得到 Q, K, V
        Q = self.W_q(x)  # [batch, seq_len, d_model]
        K = self.W_k(x)
        V = self.W_v(x)
        
        # 重塑为多头形状
        Q = Q.view(batch_size, seq_len, self.num_heads, self.d_k).transpose(1, 2)
        K = K.view(batch_size, seq_len, self.num_heads, self.d_k).transpose(1, 2)
        V = V.view(batch_size, seq_len, self.num_heads, self.d_k).transpose(1, 2)
        # 此时形状：[batch, num_heads, seq_len, d_k]
        
        # 按头计算注意力
        attn_output, _ = scaled_dot_product_attention(Q, K, V, mask)
        
        # 拼接多头输出
        attn_output = attn_output.transpose(1, 2).contiguous()
        attn_output = attn_output.view(batch_size, seq_len, d_model)
        
        # 最终输出投影
        output = self.W_o(attn_output)
        return output
```

**为什么需要多头？**
1. 不同的头可以学习不同的模式（句法、语义、指代消解）
2. 提供表征多样性（类似集成学习效应）
3. 支持跨多个头进行并行计算

### 头数配置模式

| 模型 | d_model | 头数（Heads） | 每个头的 d_k |
|------|---------|---------------|--------------|
| BERT-base | 768 | 12 | 64 |
| GPT-2 | 768 | 12 | 64 |
| GPT-3 175B | 12288 | 96 | 128 |
| Llama 2 70B | 8192 | 64 | 128 |

在不同参数规模的模型中，单头维度 `d_k` 取 64 或 128 表现出极高的一致性。

---

## 注意力模式 <a id="attention-patterns"></a>

### 注意力机制学到了什么

不同的注意力头会专门化，用于捕捉不同的模式：

| 模式类型 | 捕捉的内容 | 示例 |
|----------|------------|------|
| 位置模式（Positional） | 相邻 Token | 上一个词 / 下一个词 |
| 句法模式（Syntactic） | 语法关系 | 主谓关系 |
| 语义模式（Semantic） | 语义关联 | 指代消解（Coreference） |
| 分隔符模式（Delimiter） | 标点符号、文本结构 | 章节边界 |
| 稀有模式（Rare） | 低频模式 | 罕见词复制 |

### 注意力可视化

注意力权重可以可视化为热力图，展示哪些位置关注了哪些位置：

```
Query 位置（行）vs Key 位置（列）

"The cat sat on the mat"

         The  cat  sat  on   the  mat
The     [□    ○    ○    ○    ○    ○ ]
cat     [●    □    ○    ○    ○    ○ ]
sat     [○    ●    □    ○    ○    ○ ]
on      [○    ○    ●    □    ○    ○ ]
the     [○    ○    ○    ○    □    ○ ]
mat     [○    ●    ○    ●    ●    □ ]

● = 高注意力权重，○ = 低注意力权重
```

"mat" 会强烈关注 "cat"（语义关联）、"on"（句法关联）以及 "the"（限定词）。

---

## 高效注意力变体 <a id="efficient-attention-variants"></a>

标准注意力在序列长度上的复杂度是 O(n^2)。许多变体致力于降低这一复杂度：

### 稀疏注意力（Sparse Attention）

仅关注一部分位置，而非全部位置：

| 变体 | 模式 | 复杂度 | 示例 |
|------|------|--------|------|
| 局部（Local） | 每个位置周围的窗口 | O(n * w) | Longformer |
| 跨步（Strided） | 每隔 k 个位置 | O(n^2 / k) | Sparse Transformer |
| 全局（Global） | 特殊 Token 关注所有位置 | O(n * g) | Longformer、BigBird |
| 分块（Block） | 块对角注意力 | O(n * b) | BigBird |

**Longformer 模式：**
```
局部窗口 + 全局 Token

[G] [L] [L] [L] [L] [G] [L] [L] [L] [L]

G：全局 Token（与所有位置双向关注）
L：局部 Token（仅在窗口内关注）
```

### 线性注意力（Linear Attention）

用可线性化的替代方案替换 Softmax：

```python
# 标准注意力（平方复杂度）
attention = softmax(Q @ K.T) @ V

# 线性注意力近似
attention = (Q @ (K.T @ V))  # 利用矩阵乘法结合律技巧
```

**常见变体：**
- Performer：随机特征近似（Random Feature Approximation）
- Linear Transformer：`elu(Q) @ (elu(K).T @ V)`
- 门控线性注意力（Gated DeltaNet、Kimi Delta Attention）：增加了可学习的门控机制与 delta-rule 状态更新，是 2026 年混合架构模型实际落地的方案

**权衡（Tradeoff）：** 速度更快但质量有所下降，尤其是对于需要精确注意力的任务（如精确召回很早之前的某个 Token）。正因如此，生产级模型会将线性注意力层与全注意力层或稀疏注意力层交替混排，而不是全部采用线性层。

### 复杂度对比

| 方法 | 时间复杂度 | 空间复杂度 | 质量 | 备注 |
|------|------------|------------|------|------|
| 标准注意力（Standard） | O(n^2) | O(n^2) | 最佳 | 基线方案 |
| 稀疏注意力（Longformer） | O(n) | O(n) | 接近最佳 | 适用于长文档 |
| 线性注意力（Performer） | O(n) | O(n) | 有退化 | 最适合超长序列 |
| Flash Attention | O(n^2) | O(n) | 最佳 | 精确注意力，IO 感知内核 |
| 混合架构（线性或 SWA + 少量全量/稀疏层） | 大部分为 O(n) | 大部分为 O(n) | 接近最佳 | 2026 年开源旗舰模型常见方案 |

### 2026 年开源模型中的混合与稀疏注意力 <a id="hybrid-and-sparse-attention-in-2026-open-models"></a>

上述变体已经不再停留在研究阶段。根据其模型卡（Model Card），以下五款发布于 2026 年 8 月下旬至 9 月的旗舰级开源模型均搭载了非标准注意力或非标准 KV 方案。当然并非所有模型都采用混合方案：IBM 的 Granite 4.2（8 月 25 日发布）仍是一款纯 GQA 稠密 Transformer。

| 模型（发布日期） | 注意力方案 | 对 KV 的影响 |
|------------------|------------|--------------|
| Qwen3.8-Flash-Next（8 月 26 日） | 每 4 层中有 3 层采用 Gated DeltaNet 线性注意力，第 4 层采用 Qwen Sparse Attention | 每 4 层中只有 1 层保留不断增长的 KV Cache；线性层仅维护固定大小的状态 |
| GLM-5.3-Flash（8 月 26 日） | 每 4 层中有 3 层采用 Kimi Delta Attention（线性），第 4 层在 MLA 潜在空间上采用 DeepSeek 风格的稀疏注意力 | 约每 4 层中有 1 层保留不断增长的（压缩后）KV Cache；智谱（Z.ai）表示该混合架构显著降低了长上下文推理服务成本 |
| Tencent Hy4 预览版（8 月 28 日） | 基于 MLA 潜在缓存，采用带 IndexCache 的门控 DeepSeek 稀疏注意力（Gated DeepSeek Sparse Attention） | 缓存为每层每个 Token 存储一个 512 维潜在向量外加一个 64 维 RoPE Key；每个 Query 仅读取选出的 Top 2,048 个 Key |
| DeepSeek V4.1-Flash（9 月 10 日） | 因果编码器-解码器架构（解码器全局 KV 由编码器状态投影得到）、压缩稀疏注意力 2（Compressed Sparse Attention 2）、FP4 主 KV | 每个 Token 仅占 890 字节全局 KV；DeepSeek 表示比 V4-Flash 减少约 4 倍，比 DeepSeek-V1 减少约 437 倍 |
| MiMo-V2.6-Pro（9 月 21 日） | 60 层滑动窗口注意力（128 Token 窗口）加 10 层全局注意力 | 70 层中只有 10 层的 KV 随上下文长度增长 |

这五款模型全部支持 1M Token 上下文（其中 Qwen3.8-Flash-Next 通过 YaRN 从原生 262K 扩展而来）。

**这对系统设计带来的改变：**
- **KV 容量估算必须因架构而异。** `2 x layers x kv_heads x head_dim x bytes` 这条公式适用于 Llama 风格的 GQA 模型（70B 模型每 Token 占用 320 KiB），但无法描述上述新模型：DeepSeek V4.1-Flash 报告其全局 KV 为每 Token 890 字节，比上述 Llama 数值低约 370 倍。注意这 890 字节仅涵盖全局缓存：模型卡同时提到还存在滑动窗口 KV，其容量受限于窗口长度而不会随上下文线性增长，因此这一比例反映的是长上下文下的增长斜率，而非短请求的总缓存内存。评估时应从配置文件和模型卡中核对每 Token 的 KV 字节数，而非仅看参数量，并确认公开数字具体包含哪几部分缓存。
- **稀疏注意力减少了读取量，但并不自动减少存储量。** 基于索引器（Indexer）的方案为每个 Query 挑选 Top-k 个 Key，从而降低长上下文下的注意力计算量与内存带宽消耗，但只有当稀疏注意力与压缩技术结合时（如 Hy4 中的 MLA 潜在向量、V4.1-Flash 中的压缩 FP4 KV），缓存占用才会真正缩小。
- **前缀缓存（Prefix Caching）需要能够感知混合架构的推理引擎。** 滑动窗口层与线性注意力层保存的状态并非简单的逐 Token KV 列表。SGLang v0.5.20 引入的 SWA 感知基数树（SWA-aware radix tree）在共享系统 Prompt 的 DeepSeek-V4-Flash 负载上，将 Token 命中率从 43.8% 提升至 60.8%，并将平均 TTFT 从 1.57 秒降至 1.07 秒（SGLang 官方报告）。在假定前缀缓存能带来收益之前，务必确认所用推理引擎版本是否支持该架构的缓存布局。

---

## Flash Attention <a id="flash-attention"></a>

Flash Attention 是当前最先进的注意力实现方案，能够在计算**精确注意力**的同时将显存复杂度降至 O(n)。

### 它解决的核心问题

标准注意力需要在显存中物化（Materialize）完整的 n x n 注意力矩阵：
- 8K 上下文：6,400 万个浮点数 = 每层每个头占用 256 MB
- 100K 上下文：100 亿个浮点数 = 每层每个头占用 40 GB

这种显存需求严重限制了批大小（Batch Size）和上下文长度。

### 工作原理

Flash Attention 使用分块（Tiling）与重计算（Recomputation）来避免存储完整的注意力矩阵：

```
标准方案:  Q, K -> 注意力矩阵 (n x n)              -> 输出
Flash方案: Q, K -> 分块 (block_size x block_size) -> 增量输出
```

**核心思想：**
1. 以能放入片上 SRAM 的小块（Block）为单位处理注意力计算
2. 绝不在 HBM 中物化完整的注意力矩阵
3. 在反向传播时重计算注意力权重（比从 HBM 加载快得多）

### FlashAttention-2（工作量划分）
通过改善跨注意力头与跨序列长度的并行度，针对 A100/H100 进行了深度优化。

### FlashAttention-3（FP8 与 H100 优化）
**Hopper 架构（H100/H200）上的标准内核：**
- **异步执行（Asynchronous Execution）**：利用 Warp 特化（Warp Specialization）与 TMA（Tensor Memory Accelerator，张量内存加速器）将 GEMM（矩阵乘法）与 Softmax 操作重叠执行。
- **FP8 支持**：在 H100 上 FP8 算力接近 1.2 PFLOPS（对比 FP16 最高 740 TFLOPS），采用分块量化（Block Quantization）与非相干处理（Incoherent Processing，一种通过 Hadamard 旋转打散异常值的技术）来将 FP8 误差保持在极低水平。
- **加速比**：在 FP16 下比 FlashAttention-2 快约 1.5x–2.0x（所有数据均出自原论文报告）。

### FlashAttention-4（Hopper 与 Blackwell）
FlashAttention-3 仅针对 Hopper 架构。**FlashAttention-4** 采用 CuTe DSL 编写，同时支持 Hopper 与 Blackwell（H100、B200），并作为独立包发布（`flash-attn-4`），截至 2026 年 9 月仍处于 4.0.0 beta 测试版阶段。Blackwell 级别硬件上的推理服务引擎还会提供其他注意力后端（如 FlashInfer 和厂商内核），因此引用注意力吞吐量数据时，请先确认引擎实际选用的后端。

---

## 多头潜在注意力（MLA） <a id="multi-head-latent-attention-mla"></a>

MLA（Multi-head Latent Attention）最初在 DeepSeek-V2 中引入并延续至 DeepSeek-V3，是**应对极端 KV Cache 显存压力时替代 GQA 的现代方案**。

MLA 不再仅仅对注意力头分组，而是在存入缓存之前，将 Key 和 Value 向量压缩到一个**低维潜在空间（Low-dimensional Latent Space）**中。

```
Query（上投影）───────────────┐
                              ▼
Key, Value（下投影）────────▶ [低维潜在缓存] ────────▶ [输出]
                              ▲
                              └─ 投影矩阵
```

| 指标 | MHA | GQA | MLA |
|------|-----|-----|-----|
| KV Cache 大小 | 100% | 12.5% | **仅占几个百分点**（DeepSeek-V2 每层每 Token 缓存 576 个数值，在其 128 个头的配置下约为 MHA 的 1.8%；DeepSeek 报告其缓存比稠密模型 DeepSeek 67B 缩小 93.3%） |
| 质量 | 基线 | 接近基线 | **在 DeepSeek 的消融实验中持平或超越 MHA** |
| 延迟 | 基线 | 更快 | **长上下文下最快（大幅减少 I/O）** |

**MLA 取胜的原因**：缓存中每个 Token 仅保留一个压缩后的潜在向量以及一个很小的用于位置编码的 Key。在解码（Decode）阶段，上投影矩阵会被直接吸收到 Query 和 Output 的投影矩阵中，因此潜在向量永远不需要被还原展开为完整的 K 和 V。标准 RoPE 会阻碍这种矩阵吸收，因此 MLA 采用了**解耦 RoPE（Decoupled RoPE）**：单独开辟一小部分旋转维度来承载位置信息。最终效果是在长上下文场景下，每步解码所需的显存带宽大幅降低。

MLA 已经推广到 DeepSeek 之外的模型（Kimi K2 采用了该方案，Tencent Hy4 和 GLM-5.3-Flash 的稀疏注意力层也构建在 512 维 KV 潜在空间之上），而 DeepSeek 自己的 V4 系列则进一步演进为压缩稀疏注意力（Compressed Sparse Attention）与高压缩注意力（Heavily Compressed Attention）的混合架构；参见[2026 年开源模型中的混合与稀疏注意力](#hybrid-and-sparse-attention-in-2026-open-models)。

---

## KV Cache 优化与上下文缓存 <a id="kv-cache-optimizations--context-caching"></a>

### 上下文缓存（系统级）
主流 API 提供商（OpenAI、Gemini、Anthropic、DeepSeek）均提供**上下文缓存（Context Caching / Prompt Caching）**功能。
- **工作原理**：为长“前缀”（例如 100k Token 的法律条文手册）预先计算并存储 KV 张量，当后续请求以相同的字节序列开头时直接复用这些张量。
- **延迟收益**：跳过了已缓存前缀的预填充（Prefill）阶段，因此 TTFT 的节省比例与 Prompt 中共享部分的占比成正比。
- **成本收益**：缓存读取在目前大多数 OpenAI、Anthropic 和 Google 模型上按输入价格的 0.1 倍计费；Claude Opus 5.5、Claude Sonnet 5.5、GPT-6.1 Sol 和 GPT-6.1 Terra 为 0.05 倍；Claude Fable 5.1 为 0.025 倍。其他厂商各有不同（xAI 的 Grok 4.7 为 0.25 倍；DeepSeek V4.1-Flash 缓存命中为 0.02 倍）。缓存写入需要额外付费：OpenAI 的 30 分钟缓存（GPT-5.6 及更高版本）和 Anthropic 的 5 分钟缓存为 1.25 倍，Anthropic 的 1 小时缓存为 2 倍，OpenAI 的 12 小时缓存为 2.5 倍；Google 则改为按小时对显式缓存存储空间计费（Gemini 4 Argon 仅提供隐式缓存）。当前费率请参见[定价与成本](../02-model-landscape/03-pricing-and-costs.md)，设计模式请参见[KV Cache 与上下文缓存](../04-inference-optimization/02-kv-cache-and-context-caching.md)。

### 滑动窗口注意力（SWA）
将某一层的注意力范围限制在固定窗口内（例如 Mistral 7B 为 4,096 个 Token），使该层的 KV Cache 不再随上下文长度增长。现代模型会将 SWA 层与少数全局注意力层交替排布，以保留长距离召回能力：Gemma 3 每隔 5 个局部层配备 1 个全局层，而 MiMo-V2.6-Pro 则使用了 60 个滑动窗口层（128 Token 窗口）和 10 个全局层。

### 多查询注意力（MQA）

所有 Query 头共享同一组 K 和 V：

```python
# 标准 MHA
Q: [batch, num_heads, seq, d_k]  # 32 个头
K: [batch, num_heads, seq, d_k]  # 32 个独立的 K
V: [batch, num_heads, seq, d_k]  # 32 个独立的 V

# MQA
Q: [batch, num_heads, seq, d_k]  # 32 个头
K: [batch, 1, seq, d_k]          # 1 个共享的 K
V: [batch, 1, seq, d_k]          # 1 个共享的 V
```

**效果：** KV Cache 大小缩小 32 倍，伴随一定的质量损失。

### 分组查询注意力（GQA）

将 Query 头分组，每组内共享一组 K 和 V：

```python
# 采用 8 个 KV 头对应 64 个 Query 头的 GQA（8:1 比例）
Q: [batch, 64, seq, d_k]  # 64 个 Query 头
K: [batch, 8, seq, d_k]   # 8 个 KV 头
V: [batch, 8, seq, d_k]   # 8 个 KV 头

# 每个 KV 头服务 8 个 Query 头
```

**效果：** KV Cache 缩小 8 倍，且质量损失极小。

**使用 GQA 的代表模型：**
- Llama 2 70B 与 Llama 3.x 70B：8 个 KV 头对应 64 个 Query 头
- Llama 3.1 405B：8 个 KV 头对应 128 个 Query 头
- Llama 4 Maverick：8 个 KV 头对应 40 个 Query 头
- Mistral 7B：8 个 KV 头对应 32 个 Query 头
- Gemma：多种配置

### 综合对比

| 注意力类型 | KV Cache | 质量 | 代表模型 |
|------------|----------|------|----------|
| MHA | 完整 | 最佳 | GPT-3 |
| GQA | 通常为 1/8 | 接近最佳 | Llama 2 70B、Llama 3、Mistral |
| MQA | 1/n_heads | 有所下降 | PaLM、Falcon |
| MLA | 压缩潜在向量，占 MHA 的几个百分点 | 在 DeepSeek 消融实验中持平 MHA | DeepSeek-V2 与 V3 系列、Kimi K2、Tencent Hy4 |

---

## 工程实践影响 <a id="practical-implications"></a>

### 对系统设计的影响

1. **批大小（Batch Size）与上下文长度的权衡：**
   - GPU 总显存 = 模型权重 + KV Cache * batch_size
   - 更长的上下文意味着更小的批大小
   - GQA 模型能够同时服务更多的并发请求

2. **延迟预算分配：**
   - 注意力的计算复杂度是 O(n^2)；Flash Attention 将其**显存复杂度**降为 O(n)，但未改变计算复杂度
   - 预填充（Prefill，处理输入 Prompt）耗时随 Prompt 长度扩展
   - 解码（Decode，生成输出）耗时随（已生成长度 + Prompt 长度）扩展

3. **显存带宽瓶颈：**
   - 文本生成阶段通常是显存带宽受限（Memory-bound）的
   - 每步解码都会重新读取模型权重（小批大小时占主导）以及 KV Cache（长上下文和大批大小时占主导）
   - 更大的批大小可以摊销权重的读取成本；而 KV 读取量则会随着每增加一个请求而线性增长

### 预填充（Prefill）vs 解码（Decode）

| 阶段 | 计算模式 | 性能瓶颈 |
|------|----------|----------|
| Prefill | 并行处理所有输入 Token | 计算受限（GPU 核心算力） |
| Decode | 逐个生成单个 Token | 访存受限（显存带宽） |

这就是为什么业界通常将 TTFT（首 Token 延迟，Time to First Token）和 TPS（每秒 Token 数，Tokens Per Second）分开衡量的原因。

### 上下文长度扩展规律

| 上下文长度 | 注意力计算量 | KV Cache（Llama 3.x 70B，GQA，BF16） | 同规格全量 MHA |
|------------|--------------|--------------------------------------|----------------|
| 4K | 基线 | 1.3 GB | 10.7 GB |
| 8K | 4x | 2.7 GB | 21.5 GB |
| 32K | 64x | 10.7 GB | 86 GB |
| 128K | 1024x | 43 GB | 344 GB |

支持长上下文通常需要：
- Flash Attention（高显存效率）
- GQA、MQA 或 MLA（更小的 KV Cache），或混合注意力架构
- FP8 KV Cache（将上表 BF16 数值减半）以及向主机内存（Host DRAM）卸载（Offload）
- 必要时采用模型并行（Model Parallelism）

---

## 面试高频问题 <a id="interview-questions"></a>

### 问：请解释注意力机制，以及为什么它的计算复杂度呈平方级增长。

**高分回答：**
注意力机制计算序列中所有位置之间的两两交互。对于长度为 n 的序列：

1. `Q @ K^T` 生成一个 `n x n` 的分数矩阵
2. 每个注意力分数都是一个 Query 向量与一个 Key 向量的点积
3. 总计需要计算 `n^2` 次点积

因此其复杂度与序列长度呈平方关系。对于 8K 个 Token，每层每个头需要计算 6,400 万个两两分数；对于 128K 个 Token，这一数字达到 160 亿。

平方级扩展限制了上下文长度。常见解决思路包括：
- Flash Attention：O(n^2) 计算复杂度，但实现 O(n) 显存复杂度
- 稀疏注意力：通过只关注部分子集达到 O(n)
- 线性注意力：采用 O(n) 近似计算
- 混合架构：大部分层使用线性或滑动窗口注意力，辅以少量全量或稀疏注意力层保证精确召回（这是 2026 年多数开源旗舰模型采用的设计模式）

### 问：什么是 KV Cache，为什么它对推理服务至关重要？

**高分回答：**
在自回归生成过程中，我们每次只生成一个 Token。如果没有缓存，每生成一个新 Token 都需要为之前的所有位置重新计算一遍 K 和 V。

KV Cache 存储了此前各个位置的 K 和 V 张量。在生成每个新 Token 时：
1. 仅为当前新位置计算 Q、K、V
2. 将新的 K、V 追加到缓存中
3. 基于完整的已缓存 K、V 计算注意力

这将投影计算的单 Token 复杂度从 O(n) 降为了 O(1)。

其代价是显存消耗：KV Cache 随序列长度线性增长。对于 Llama 70B 在 8K 上下文下，使用 GQA（8 个 KV 头）每个请求约占 2.7 GB，而如果用全量 MHA 则需要约 21 GB；到了 128K 上下文时，即使开启 GQA 也要占用约 43 GB。这直接限制了批大小和系统吞吐量。

GQA 和 MQA 通过跨 Query 头共享 K、V 来减小体积；MLA 将 K、V 压缩进潜在向量；FP8 KV 则直接将字节数减半。

### 问：对比 MHA、GQA 和 MQA。

**高分回答：**
| 变体 | K,V 头数 | KV Cache | 质量 | 适用场景 |
|------|----------|----------|------|----------|
| MHA | 与 Q 头数相等 | 完整 | 最佳 | 模型训练、对质量极度敏感的场景 |
| GQA | 少于 Q 头数 | 显著减小 | 接近 MHA | 生产环境推理服务 |
| MQA | 1 | 最小 | 有所下降 | 显存极度受限的场景 |

MHA：每个 Query 头拥有自己独立的 K 和 V。质量最好，但 KV Cache 最大。

GQA：将 Query 头分组，每组共享一组 K 和 V。Llama 2 70B 使用 8 个 KV 头对应 64 个 Query 头（8:1 比例），在质量损失极微小的情况下实现了 8 倍的缓存压缩。

MQA：所有 Query 头共享唯一一组 K 和 V。显存节省最多，但会带来可感知的质量下滑。PaLM 曾采用此方案。

在推理服务中，GQA 是最佳的折中方案。它允许更大的批大小（更高的吞吐量），同时保持几乎与 MHA 相同的模型质量。

### 问：Flash Attention 是如何实现 O(n) 显存复杂度的？

**高分回答：**
标准注意力会在 GPU 显存中物化完整的 `n x n` 注意力矩阵。Flash Attention 通过以下技术规避了这一点：

1. **分块（Tiling）：** 将 Q 和 K 切分为能装入片上 SRAM 的小块进行处理
2. **在线 Softmax（Online Softmax）：** 在不存储全部分数的前提下增量式地计算 Softmax
3. **重计算（Recomputation）：** 在反向传播过程中重新计算注意力，而不是从显存读取保存的中间值

关键洞察在于片上 SRAM 比 HBM 快一个数量级，但容量极小。FlashAttention 原论文给出的 A100 硬件数据为：每个 SM 拥有 192 KB SRAM（108 个 SM 共约 20 MB），带宽约 19 TB/s；而 HBM 容量为 40–80 GB，带宽仅 1.5–2.0 TB/s。通过在 SRAM 中执行更多算术运算并减少 HBM 读写次数，Flash Attention 既更快又更省显存。

最终结果是实现了**精确注意力**（而非近似算法），达到 O(n) 显存占用，并在原论文测试中相比标准注意力取得 2–4 倍加速。后续的 FlashAttention-3 面向 Hopper 架构，FlashAttention-4 进一步支持 Blackwell 架构。

### 问：你会如何为一款 2026 年的新开源权重模型估算 KV Cache 容量？

**高分回答：**
不能仅仅套用教科书公式。`2 x layers x kv_heads x head_dim x bytes` 假设每一层都为每个 Token 存储完整的 K 和 V，这在 Llama 风格的 GQA 上成立（BF16 精度下 70B 模型每 Token 占 320 KiB），但不再适用于当前的开源旗舰模型：

- **混合层架构：** MiMo-V2.6-Pro 有 60 层 128 Token 窗口的滑动窗口层和 10 层全局层，只有全局层的缓存会随上下文增长。Qwen3.8-Flash-Next 则在每四层中的三层里保留固定大小的线性注意力状态。
- **压缩或共享 KV：** DeepSeek V4.1-Flash 从编码器状态投影出解码器的全局 KV 并存储 FP4 主 KV，每 Token 全局 KV 仅为 890 字节（DeepSeek 官方报告），比 Llama 70B 的数值小 300 倍以上。该数字未计入其滑动窗口 KV（这是受窗口大小限制的固定每请求开销），因此长上下文下两者的差距最为悬殊。
- **量化精度：** FP8 KV 将 BF16 体积减半；在通过质量校验的前提下，FP4 可在此基础上再减半。

我的评估流程如下：首先查阅 `config.json`（确认各层类型、窗口大小、KV 头数或潜在维度、KV 数据类型），如果厂商公布了每 Token KV 占用字节数则作为参考，接着在目标推理引擎上按真实业务上下文分布实测实际缓存占用——因为不同版本的引擎对混合缓存布局的支持程度各异。最终的并发容量即由 `(HBM 总显存 - 模型权重) / P95 上下文长度下的单请求 KV 占用`，再加上引擎支持的主机内存卸载（Host-memory Offload）层级空间计算得出。

---

## 参考资料 <a id="references"></a>

- Vaswani et al. "Attention Is All You Need" (2017)
- Dao et al. "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness" (2022)
- Dao "FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning" (2023)
- Shah et al. "FlashAttention-3: Fast and Accurate Attention with Asynchrony and Low-precision" (2024)
- DeepSeek-AI "DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model" (MLA, 2024)
- Beltagy et al. "Longformer: The Long-Document Transformer" (2020)
- Ainslie et al. "GQA: Training Generalized Multi-Query Transformer Models" (2023)
- Shazeer "Fast Transformer Decoding: One Write-Head is All You Need" (MQA, 2019)
- [Flash Attention 仓库](https://github.com/Dao-AILab/flash-attention)

---

*上一章：[Tokenization 深度解析](02-tokenization-deep-dive.md) | 下一章：[Transformer 架构](04-transformer-architecture.md)*
