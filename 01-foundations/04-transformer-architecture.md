# Transformer 架构

本章提供完整 Transformer 架构的全局视角，将前几章介绍的各个组件整合为一个统一的整体。

## 目录

- [架构概览](#architecture-overview)
- [输入处理](#input-processing)
- [Transformer 块](#the-transformer-block)
- [输出处理](#output-processing)
- [非绑定嵌入与绑定嵌入](#untied-vs-tied-embeddings)
- [现代架构变体（混合 MoE、MLA）](#modern-architecture-variations)
- [缩放特性](#scaling-properties)
- [架构对比表](#architecture-comparison-table)
- [面试题](#interview-questions)
- [参考文献](#references)

---

## 架构概览 <a id="architecture-overview"></a>

一个仅解码器 Transformer（Decoder-Only Transformer，即 GPT-3、Llama 以及大多数开源模型背后的架构，也是外界普遍推测设计未公开的闭源前沿模型所采用的架构）由以下部分组成：

```
┌─────────────────────────────────────────────────────────────────┐
│                  Token 嵌入 (Token Embeddings)                  │
│             + 位置嵌入 (Position Embeddings 或 RoPE)            │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│    ┌─────────────────────────────────────────────────────┐      │
│    │                    Transformer 块                   │      │
│    │  ┌─────────────────────────────────────────────┐    │      │
│    │  │             RMSNorm / LayerNorm             │    │      │
│    │  └───────────────────┬─────────────────────────┘    │      │
│    │                      ▼                              │      │
│    │  ┌─────────────────────────────────────────────┐    │      │
│    │  │         掩码多头注意力 (Masked MHA)         │    │      │
│    │  │               (配合 KV Cache)               │    │      │
│    │  └───────────────────┬─────────────────────────┘    │      │
│    │                      │                              │      │
│    │                  + 残差连接                         │      │
│    │                      │                              │      │
│    │  ┌─────────────────────────────────────────────┐    │      │
│    │  │             RMSNorm / LayerNorm             │    │      │
│    │  └───────────────────┬─────────────────────────┘    │      │
│    │                      ▼                              │      │
│    │  ┌─────────────────────────────────────────────┐    │      │
│    │  │             前馈神经网络 (FFN)              │    │      │
│    │  │               (SwiGLU / GELU)               │    │      │
│    │  └───────────────────┬─────────────────────────┘    │      │
│    │                      │                              │      │
│    │                  + 残差连接                         │      │
│    └──────────────────────┴──────────────────────────────┘      │
│                           │                                     │
│                      重复 × N 层                                │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                        输出 RMSNorm                             │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│               语言模型头 (Language Model Head)                  │
│              (线性层: hidden_dim → vocab_size)                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
                         Logits
```

---

## 输入处理 <a id="input-processing"></a>

### Token 嵌入

将 token ID 转换为稠密向量：

```python
class TokenEmbedding(nn.Module):
    def __init__(self, vocab_size, d_model):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, d_model)
    
    def forward(self, token_ids):
        return self.embedding(token_ids)
```

**维度：**
- 输入：`[batch_size, seq_len]` token ID
- 输出：`[batch_size, seq_len, d_model]` 嵌入向量（Embedding）

### 位置信息

位置信息通过以下方式之一引入：

**1. 旋转位置编码（Rotary Position Embedding, RoPE）：**
在注意力机制内部应用，而不是加到嵌入向量上：
```python
def apply_rope(q, k, positions):
    # 根据位置旋转 q 和 k 向量
    freqs = compute_frequencies(positions)
    q_rotated = rotate_embeddings(q, freqs)
    k_rotated = rotate_embeddings(k, freqs)
    return q_rotated, k_rotated
```

**2. 可学习位置嵌入（Learned Position Embeddings）：**
直接加到 Token 嵌入上：
```python
position_embeddings = nn.Embedding(max_seq_len, d_model)
x = token_embeddings + position_embeddings(positions)
```

**现代开源模型（Llama、Mistral、Qwen、DeepSeek、Gemma）均使用 RoPE** 以获得更好的长度泛化能力，且通常会配合 YaRN 等缩放方法来扩展训练时的上下文窗口。闭源实验室则不公开其位置编码方案。

---

## Transformer 块 <a id="the-transformer-block"></a>

### 前置归一化结构

现代 Transformer 采用前置归一化（Pre-Normalization / Pre-Norm）：

```python
class TransformerBlock(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.attn_norm = RMSNorm(config.d_model)
        self.attn = GroupedQueryAttention(
            d_model=config.d_model,
            n_heads=config.n_heads,
            n_kv_heads=config.n_kv_heads
        )
        self.ff_norm = RMSNorm(config.d_model)
        self.ff = SwiGLUFFN(
            d_model=config.d_model,
            d_ff=config.d_ff
        )
    
    def forward(self, x, mask=None, kv_cache=None):
        # 带残差连接的注意力
        h = x + self.attn(self.attn_norm(x), mask, kv_cache)
        
        # 带残差连接的 FFN
        out = h + self.ff(self.ff_norm(h))
        
        return out
```

### 注意力组件

```python
class GroupedQueryAttention(nn.Module):
    def __init__(self, d_model, n_heads, n_kv_heads):
        super().__init__()
        self.n_heads = n_heads
        self.n_kv_heads = n_kv_heads
        self.head_dim = d_model // n_heads
        
        self.q_proj = nn.Linear(d_model, n_heads * self.head_dim)
        self.k_proj = nn.Linear(d_model, n_kv_heads * self.head_dim)
        self.v_proj = nn.Linear(d_model, n_kv_heads * self.head_dim)
        self.o_proj = nn.Linear(n_heads * self.head_dim, d_model)
    
    def forward(self, x, mask, kv_cache):
        B, T, D = x.shape
        
        # 投影
        q = self.q_proj(x).view(B, T, self.n_heads, self.head_dim)
        k = self.k_proj(x).view(B, T, self.n_kv_heads, self.head_dim)
        v = self.v_proj(x).view(B, T, self.n_kv_heads, self.head_dim)
        
        # 应用 RoPE
        q, k = apply_rope(q, k, positions)
        
        # 更新 KV Cache
        if kv_cache is not None:
            k = torch.cat([kv_cache.k, k], dim=1)
            v = torch.cat([kv_cache.v, v], dim=1)
            kv_cache.update(k, v)
        
        # 为 GQA 复制 KV 头
        k = k.repeat_interleave(self.n_heads // self.n_kv_heads, dim=2)
        v = v.repeat_interleave(self.n_heads // self.n_kv_heads, dim=2)
        
        # 计算注意力（实际中使用 Flash Attention）
        attn_out = flash_attention(q, k, v, mask)
        
        # 输出投影
        out = self.o_proj(attn_out.view(B, T, -1))
        return out
```

### 前馈神经网络

```python
class SwiGLUFFN(nn.Module):
    def __init__(self, d_model, d_ff):
        super().__init__()
        # SwiGLU 包含 3 个投影层，而非 2 个
        self.gate_proj = nn.Linear(d_model, d_ff, bias=False)
        self.up_proj = nn.Linear(d_model, d_ff, bias=False)
        self.down_proj = nn.Linear(d_ff, d_model, bias=False)
    
    def forward(self, x):
        gate = F.silu(self.gate_proj(x))  # SiLU 即 Swish
        up = self.up_proj(x)
        return self.down_proj(gate * up)
```

SwiGLU 的 **FFN 隐藏层维度**通常为模型维度的 2.7 倍到 3.5 倍（标准 GELU FFN 则为 4 倍）。在 8/3 倍（约 2.67 倍）时，SwiGLU 的三个矩阵与两矩阵的 4 倍 FFN 具有相同的参数量；Llama 2 7B 使用约 2.7 倍，而 Llama 2 70B 和 Llama 3 则将其扩展至 3.5 倍。

### RMSNorm

```python
class RMSNorm(nn.Module):
    def __init__(self, d_model, eps=1e-6):
        super().__init__()
        self.weight = nn.Parameter(torch.ones(d_model))
        self.eps = eps
    
    def forward(self, x):
        rms = torch.sqrt(torch.mean(x ** 2, dim=-1, keepdim=True) + self.eps)
        return self.weight * (x / rms)
```

由于省去了均值中心化（Mean Centering），它比 LayerNorm 更简单且更快。

---

## 输出处理 <a id="output-processing"></a>

### 最终归一化

在最后一个 Transformer 块之后应用 RMSNorm：

```python
hidden_states = self.output_norm(hidden_states)
```

### 语言模型头

投影到词表大小：

```python
class LMHead(nn.Module):
    def __init__(self, d_model, vocab_size):
        super().__init__()
        self.linear = nn.Linear(d_model, vocab_size, bias=False)
    
    def forward(self, x):
        return self.linear(x)  # 返回 logits
```

### 获取预测结果

```python
# 生成阶段
logits = lm_head(hidden_states[:, -1, :])  # 仅取最后一个位置
next_token = sample(logits)

# 训练阶段
logits = lm_head(hidden_states)  # 取所有位置
loss = cross_entropy(logits, targets)
```

## 非绑定嵌入与绑定嵌入 <a id="untied-vs-tied-embeddings"></a>

**绑定（Tied：GPT-2、T5、Gemma、小参数版 Llama 3.2 与 Qwen 模型）：** 权重绑定（Weight Tying）
- 输出头与输入嵌入共享权重。
- **优点**：节省显存/内存（`vocab_size * hidden_dim`）。
- **缺点**：强制输入和输出的潜在空间完全一致，这可能并非最优选择。

**非绑定（Untied：Llama 1 至 Llama 3 的 7B 及以上版本、大多数大型开源模型）：** 独立输出头
- 输出头拥有自己独立的权重。
- **为什么模型规模决定了是否绑定**：当词表大小达到 128K–262K 时，嵌入表在小模型中占据极高的比例。Llama 3.2 1B 的嵌入表约有 2.63 亿（263M）参数（128,256 × 2,048），约占整个模型的五分之一；Gemma 3 1B 的嵌入表约有 3 亿（300M）参数（262,144 × 1,152），接近三分之一。采用权重绑定可以省下这部分参数。而在 70B+ 规模下，嵌入表几乎可以忽略不计（如同舍入误差），因此各大实验室选择解绑，让输出头专注于生成任务。
- **系统影响**：解绑会额外增加 `vocab_size × d_model` 个需要加载和服务的参数；对于端侧模型而言，是否进行权重绑定往往决定了模型能否装入设备内存。

---

## 现代架构变体 <a id="modern-architecture-variations"></a>

### Llama 2/3 架构

| 组件 | 实现方式 |
|-----------|----------------|
| 注意力（Attention） | 分组查询注意力（Grouped Query Attention, GQA） |
| 位置编码（Position） | 旋转位置编码（Rotary Position Embedding, RoPE） |
| 归一化（Normalization） | RMSNorm（前置归一化 / pre-norm） |
| 激活函数（Activation） | SwiGLU |
| 偏置项（Bias） | 线性层无偏置项 |

### Mistral 7B 架构

与 Llama 相同，但增加了：
- **滑动窗口注意力（Sliding Window Attention, SWA）**：每一层仅关注 4K 个 token
- 信息仍可通过堆叠的层向更远处传播（理论感受野随深度增长）
- 后来的 Mistral 版本放弃了纯 SWA；这一思想以滑动窗口层与全局层交替出现的形式得以延续（如 Gemma 2 和 3、gpt-oss，以及 MiMo-V2.6-Pro 等 2026 年模型；见下文）

### 混合专家（MoE）与混合架构

最前沿的开源模型不仅混合使用稠密块与稀疏块，也越来越多地混合使用不同的注意力类型：
- **稠密层加共享专家**：部分设计将前几层保留为稠密层（DeepSeek-V3：前 3 层；Tencent Hy4：第 1 层），另一些则交替排列稠密层与 MoE 层（Llama 4 Maverick）。许多模型还会在路由专家（Routed Experts）之外添加一个每个 token 都会经过的**共享专家（Shared Expert）**（DeepSeek V4.1-Flash：384 个路由专家加 1 个共享专家，每个 token 激活 6 个路由专家；Hy4：256 个路由专家加 1 个共享专家，top-8 路由）。
- **混合注意力（Hybrid Attention）**：线性注意力或滑动窗口层承担大部分深度，仅在少数层中使用全注意力或稀疏注意力以确保精确召回（Qwen3.8-Flash-Next：每 4 层中有 3 层采用 Gated DeltaNet；MiMo-V2.6-Pro：60 个滑动窗口层加 10 个全局层）。参见[注意力机制](03-attention-mechanisms.md#hybrid-and-sparse-attention-in-2026-open-models)。
- **专家并行（Expert Parallelism）**：将不同的专家分布到不同的 GPU 上。这使得**节点间带宽**（NVLink / InfiniBand）以及全对全通信（All-to-All Communication）成为首要的架构瓶颈，也是推理服务栈如今开始探索注意力-FFN 分离部署（Attention-FFN Disaggregation，即将注意力放在一个计算池，专家放在另一个计算池）的原因。

### 多头潜在注意力（MLA）的集成
[DeepSeek-V3](03-attention-mechanisms.md#multi-head-latent-attention-mla) 及其后续采用该设计的模型（Kimi K2、Tencent Hy4）中的注意力块，用低秩潜在压缩（Low-Rank Latent Compression）取代了标准的 K/V 投影。
- **架构转变**：此时的“KV Cache”变成了压缩后的潜在表示（Latent Representation），从而改变了整个 Transformer 块的显存/计算比。
- **超越 MLA**：DeepSeek 的 V4 系列用压缩稀疏注意力（Compressed Sparse Attention）与重度压缩注意力（Heavily Compressed Attention）的混合方案取代了 MLA，而 V4.1-Flash 则直接从编码器状态（Encoder States）投影出解码器的 KV。如今“KV Cache”的具体形态完全取决于模型架构本身，因此计算 KV 容量必须从模型卡（Model Card）出发。

### 设计选择对比

| 选择项 | 传统方案 | 现代方案 | 收益 |
|--------|--------------|-----------------|---------|
| 归一化（Norm） | Post-LN | Pre-LN / RMSNorm | 训练稳定性、速度提升 |
| 位置编码（Position） | 正弦/可学习编码 | RoPE | 更好的长度外推能力 |
| 激活函数（Activation） | GELU | SwiGLU | 质量提升（基准测试约 +1%） |
| 注意力（Attention） | MHA | GQA；2026 年开源旗舰中采用 MLA 或混合层 | GQA 可使 KV Cache 缩小 8 倍，MLA 或混合方案缩减幅度更大 |
| 偏置项（Bias） | 带偏置项 | 无偏置项 | 参数更少，质量相当 |

---

## 缩放特性 <a id="scaling-properties"></a>

### 参数量统计

| 组件 | 参数量 |
|-----------|------------|
| Token 嵌入 | `vocab_size * d_model` |
| 每层 Q/K/V | `3 * d_model * d_model`（针对 MHA） |
| 每层 O 投影 | `d_model * d_model` |
| 每层 FFN | `3 * d_model * d_ff`（针对 SwiGLU） |
| 语言模型头（LM head） | `d_model * vocab_size`（小模型中通常绑定） |

**仅解码器模型的近似公式：**
```
总参数量 ≈ 12 * n_layers * d_model^2（假设 d_ff = 4 * d_model，且采用 MHA）
```

该公式假设使用的是 4 倍宽度的两矩阵 FFN。当 SwiGLU FFN 的 `d_ff = 8/3 * d_model` 时，每层参数量同样为 `8 * d_model^2`；GQA 和更宽的 SwiGLU FFN 会改变各部分的占比，此外嵌入表还会额外增加 `vocab_size * d_model` 的参数。

### 算力需求

**训练：** 每 token FLOPs ≈ `6 * 参数量`（前向传播 + 反向传播）

**推理：** 每 token FLOPs ≈ `2 * 参数量`（仅前向传播）

对于 MoE 模型，两个公式中均使用**激活参数量（Active Parameters）**；而显存占用仍随**总参数量（Total Parameters）**缩放。

### 缩放定律

Chinchilla 缩放定律（Chinchilla Scaling Law）给出的算力最优分配建议为：

```
D（数据 token 数）≈ 20 * N（参数量）
```

对于一个 70B 模型，在约 1.4T token 上训练即可达到算力最优训练（Compute-Optimal Training）。

**但是：** 为了获得更好的推理效率，许多现代模型会相对于 Chinchilla 标准进行“过训练（Overtrain）”。Llama 2 在 2T token 上训练；Llama 3 8B 则训练了超过 15T token，相当于每个参数对应约 1,900 个 token，约为 Chinchilla 比例的 95 倍。

---

## 架构对比表 <a id="architecture-comparison-table"></a>

| 模型 | 参数量 | 层数 | d_model | 注意力头数 | KV 头数 | FFN | 上下文长度 |
|-------|--------|--------|---------|-------|----------|-----|---------|
| GPT-3 | 175B | 96 | 12288 | 96 | 96 | GELU | 2K |
| Llama 2 70B | 70B | 80 | 8192 | 64 | 8 | SwiGLU | 4K |
| Llama 3.1 405B | 405B | 126 | 16384 | 128 | 8 | SwiGLU | 128K |
| DeepSeek V3 | 671B（37B 激活） | 61 | 7168 | 128 | MLA | MoE | 128K |
| Llama 4 Maverick | 400B（17B 激活） | 48 | 5120 | 40 | 8 | MoE，交替层 | 1M |
| DeepSeek V4.1-Flash | 552B 主干（8B prefill / 16B decode 激活） | 40（20 编码器 + 20 解码器） | 5120 | 64 | 压缩（编码器投影） | MoE，384 + 1 共享 | 1M |

Mistral 7B（未在表中列出）在每一层都使用了滑动窗口注意力；2026 年的开源模型则改为将滑动窗口层或线性注意力层与全局层交替排布。

从表格最后几行可以看出两个显著趋势：激活参数量不再随总参数量同步增长，且如今不同模型之间在 KV 设计（MLA、压缩 KV、混合方案）上的差异已经超过了层数或模型宽度的差异。GPT、Claude 和 Gemini 的具体配置并未公开。

---

## 面试题 <a id="interview-questions"></a>

### 问：请完整梳理一遍 Transformer 的前向传播过程。

**参考高分回答：**
对于一个生成文本的仅解码器模型：

1. **分词（Tokenization）：** 将输入文本转换为 token ID

2. **嵌入（Embedding）：** 从嵌入表中查表获取 Token 嵌入向量

3. **对于每一层 Transformer 层：**
   - 对输入应用 RMSNorm
   - 计算 Q、K、V 投影
   - 对 Q 和 K 应用 RoPE 以注入位置信息
   - 若处于生成阶段：将新的 K、V 追加到 KV Cache 中
   - 计算注意力（带掩码，确保每个位置只能看到之前的位置）
   - 对注意力输出做投影并加上残差连接
   - 应用 RMSNorm
   - 通过 SwiGLU 前馈神经网络
   - 加上残差连接

4. **输出归一化：** 应用最终的 RMSNorm

5. **LM 头：** 投影到词表大小，得到 logits

6. **采样（Sample）：** 使用 temperature / top-p 从 logits 中选出下一个 token

在文本生成过程中，对每一个新生成的 token 重复步骤 3 到步骤 6，并复用之前位置的 KV Cache。

### 问：Pre-Norm 和 Post-Norm 有什么区别？

**参考高分回答：**
区别在于层归一化（Layer Normalization）相对于子层（注意力层、FFN 层）所处的位置：

**Post-Norm（原始 Transformer）：**
```
x = LayerNorm(x + Sublayer(x))
```
在加上残差之后再进行归一化。

**Pre-Norm（现代 Transformer）：**
```
x = x + Sublayer(LayerNorm(x))
```
在进入子层之前先进行归一化。

Pre-Norm 更受青睐的原因如下：
1. 梯度可以更直接地通过残差连接反向传播
2. 训练过程更稳定，尤其是对于深层模型
3. 对参数初始化和学习率不那么敏感
4. 无需依赖 Post-LN 所必需的漫长学习率预热（Warmup）即可训练（不过大多数训练任务仍会保留较短的预热阶段）

其代价是在某些基准测试上的最终性能略低，但对于大模型而言，换取的训练稳定性完全值得。

### 问：请解释 GQA，以及为什么它对模型推理服务至关重要。

**参考高分回答：**
分组查询注意力（Grouped Query Attention, GQA）在多组查询头（Query Heads）之间共享键（Key）头和值（Value）头。

标准多头注意力（MHA）：64 个查询头，64 个 KV 头（1:1）
GQA：64 个查询头，8 个 KV 头（8:1）

实现方式：每个 KV 头通过复制扩展（Repetition）供 8 个查询头共同使用。

**为什么至关重要：**
在生成过程中，KV Cache 需要存储所有位置上的 K 和 V。以 Llama 70B 在 8K 上下文长度下为例：
- MHA：2.6 MB/token × 8K = 每个请求 21 GB
- GQA (8:1)：320 KiB/token × 8K = 每个请求约 2.7 GB

显存占用降低 8 倍带来了以下收益：
- 更大的批处理大小（Batch Size，支持更多并发用户）
- 更长的上下文窗口
- 更低的 GPU 显存需求

对质量的影响：很小。GQA 原论文发现，经过增量微调（Uptrained）的 GQA 在质量上接近 MHA，同时在解码速度上接近 MQA，这也是它成为开源模型默认选择的原因。

### 问：GPT-2 和 Llama 2 之间有哪些关键架构变化？

**参考高分回答：**
关键架构改进如下：

| 组件 | GPT-2 | Llama 2 |
|-----------|-------|---------|
| 归一化（Norm） | Post-LayerNorm | Pre-RMSNorm |
| 位置编码（Position） | 可学习绝对位置编码 | RoPE（旋转位置编码） |
| 激活函数（Activation） | GELU | SwiGLU |
| 注意力（Attention） | MHA | GQA（用于 70B 版本） |
| 偏置项（Bias） | 保留 | 移除 |

影响：
- RMSNorm：计算更快且效果相当
- RoPE：具备更好的长度外推能力
- SwiGLU：模型质量提升约 1%
- GQA：推理服务时 KV Cache 缩小 8 倍
- 无偏置项：参数更少，且无质量损失

这些改进使得更大规模模型的训练更加稳定，推理服务也更加高效。

---

## 参考文献 <a id="references"></a>

- Vaswani et al. "Attention Is All You Need" (2017)
- Touvron et al. "Llama: Open and Efficient Foundation Language Models" (2023)
- Touvron et al. "Llama 2: Open Foundation and Fine-Tuned Chat Models" (2023)
- Llama Team, AI @ Meta. "The Llama 3 Herd of Models" (2024)
- DeepSeek-AI. "DeepSeek-V3 Technical Report" (2024)
- Zhang and Sennrich. "Root Mean Square Layer Normalization" (2019)
- Shazeer. "GLU Variants Improve Transformer" (2020)
- Su et al. "RoFormer: Enhanced Transformer with Rotary Position Embedding" (2021)
- Jiang et al. "Mistral 7B" (2023)

---

*上一章：[注意力机制](03-attention-mechanisms.md) | 下一章：[嵌入与向量空间](05-embeddings-and-vector-spaces.md)*
