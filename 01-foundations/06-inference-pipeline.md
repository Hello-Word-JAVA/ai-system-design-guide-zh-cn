# 推理流水线

本章涵盖 LLM 在推理阶段如何生成文本、涉及的计算阶段，以及生产环境服务中的关键指标。

## 目录

- [生成基础](#generation-basics)
- [预填充与解码阶段](#prefill-and-decode-phases)
- [采样策略](#sampling-strategies)
- [停止条件](#stopping-conditions)
- [投机解码](#speculative-decoding)
- [延迟指标、有效吞吐与速度分层](#latency-metrics)
- [显存与计算需求](#memory-and-compute-requirements)
- [流式输出](#streaming)
- [生产环境考量](#production-considerations)
- [连续批处理与前缀缓存](#continuous-batching-and-prefix-caching)
- [多 LoRA 服务](#multi-lora-serving)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 生成基础 <a id="generation-basics"></a>

LLM 以自回归（Autoregressive）方式生成文本：每次生成一个 Token，并将之前的所有 Token 作为上下文。

```
输入: "The quick brown"
第 1 步: 生成 "fox" -> "The quick brown fox"
第 2 步: 生成 "jumps" -> "The quick brown fox jumps"
第 3 步: 生成 "over" -> "The quick brown fox jumps over"
...
```

### 生成循环

```python
def generate(prompt: str, max_tokens: int, model) -> str:
    tokens = tokenize(prompt)
    
    for _ in range(max_tokens):
        # 前向传播：获取下一个 Token 的 logits
        logits = model.forward(tokens)
        
        # 从概率分布中采样下一个 Token
        next_token = sample(logits[-1])
        
        # 检查停止条件
        if next_token == EOS_TOKEN:
            break
        
        tokens.append(next_token)
    
    return detokenize(tokens)
```

---

## 预填充与解码阶段 <a id="prefill-and-decode-phases"></a>

推理包含两个特征截然不同的阶段：

### 预填充阶段（Prefill Phase）

并行处理整个输入 Prompt。

```
输入: "The quick brown fox"（4 个 Token）

Prefill:
- 同时处理全部 4 个 Token
- 计算所有 Token 对之间的注意力
- 为所有位置填充 KV Cache
- 输出: 下一个 Token 的 logits
```

**特征：**
- 计算受限（Compute-bound，包含大量矩阵运算）
- 可跨 Token 并行化
- 耗时随 Prompt 长度增加而增长
- 每次生成仅执行一次

### 解码阶段（Decode Phase）

每次生成一个 Token。

```
Decode 第 1 步:
- 输入: 仅新 Token 的位置
- 对全部 KV Cache（Prompt + 已生成内容）计算注意力
- 生成一个 Token

Decode 第 2 步:
- 将新的 K、V 追加到缓存
- 输入: 最新 Token 的位置
- 生成下一个 Token

...重复直至完成
```

**特征：**
- 访存受限（Memory-bound，每一步都要从 HBM 重新读取模型权重和 KV Cache）
- 串行执行（必须完成当前步才能开始下一步）
- 每个 Token 的耗时大致恒定
- 重复执行直至满足停止条件

### 为何如此重要

| 阶段 | 瓶颈 | 优化手段 |
|------|------|----------|
| Prefill | 计算（GPU 核心） | Flash Attention、更强的 GPU |
| Decode | 显存带宽（Memory Bandwidth） | GQA、批处理（Batching）、量化、投机解码 |

**对服务的启示：**
- 长 Prompt 会增加 Prefill 时间（影响 TTFT）
- 长生成会增加 Decode 时间（影响总延迟）
- 批处理对 Decode 效率的提升大于 Prefill

### 分离式预填充与解码（Disaggregated Prefill and Decode）

由于两个阶段的瓶颈截然相反，大型部署会将其运行在各自独立的资源池中：Prefill 工作节点构建 KV Cache 并移交，Decode 工作节点负责流式输出 Token。

```mermaid
flowchart LR
    R["请求"] --> P["Prefill 池<br/>计算受限"]
    P -->|"KV Cache 传输<br/>NIXL、Mooncake、LMCache"| D["Decode 池<br/>带宽受限"]
    D --> S["流式输出 Token"]
    R -.->|"短 Prompt 绕过"| D
```

- **收益在于有效吞吐（Goodput），而非峰值吞吐量**：即能够同时满足 TTFT 与词元间延迟（ITL）SLO 的请求速率。突发性的 Prefill 请求不再会阻塞正在进行的 Decode 任务。（vLLM 在 2026 年 9 月发布的分离式服务指南正是以此视角阐述的。）
- **代价在于 KV 传输**：采用 BF16 精度的 Llama-3.1-70B 每个 Token 需存储 320 KiB，因此一个 10K Token 的 Prompt 移交给 Decode 时约有 3 GB 数据，在 400 Gb/s 网络下会给 TTFT 增加约 65 ms 的延迟。对于短 Prompt 往往得不偿失；NVIDIA Dynamo 1.5 引入了条件绕过机制，将其直接发送至 Decode 池。
- **跨芯片架构方案**将 Prefill 部署在 HBM GPU 上，而将 Decode 部署在 SRAM 或晶圆级（Wafer-scale）芯片上以服务高优先级低延迟等级：包括 NVIDIA Rubin 搭配 Groq 3 LPX（已投产）、AMD Helios 搭配 Cerebras（已发布，通过 Cerebras Cloud 提供），以及 Intel 搭配 SambaNova 的蓝图方案。
- **模型设计也开始围绕这种分离演进**：DeepSeek V4.1-Flash 在 Prefill 阶段每个 Token 激活 8B 参数，而在 Decode 阶段激活 16B 参数。

---

## 采样策略 <a id="sampling-strategies"></a>

计算出 logits 后，我们需要选择下一个 Token。不同的策略会产生不同的输出。

### 贪心解码（Greedy Decoding）

始终选择概率最高的 Token：

```python
def greedy_sample(logits):
    return torch.argmax(logits)
```

**特点：**
- 具有确定性
- 长文本生成时容易出现重复
- 适合事实性或结构化输出

### 温度采样（Temperature Sampling）

在 Softmax 之前缩放 logits，以控制随机性：

```python
def temperature_sample(logits, temperature=1.0):
    scaled_logits = logits / temperature
    probs = torch.softmax(scaled_logits, dim=-1)
    return torch.multinomial(probs, num_samples=1)
```

**温度参数的影响：**

| Temperature | 行为特征 | 适用场景 |
|-------------|----------|----------|
| 0 | 贪心解码（数学上确定，但在批处理 GPU 服务中并非逐比特精确一致） | 事实问答、代码生成 |
| 0.3-0.7 | 低随机性 | 通用任务 |
| 1.0 | 基准分布 | 创意写作 |
| 1.5+ | 高随机性 | 头脑风暴 |

### Top-K 采样

仅考虑概率最高的 K 个 Token：

```python
def top_k_sample(logits, k=50):
    values, indices = torch.topk(logits, k)
    probs = torch.softmax(values, dim=-1)
    sampled_idx = torch.multinomial(probs, num_samples=1)
    return indices[sampled_idx]
```

**效果：** 过滤掉可能毫无意义的低概率长尾 Token。

### Top-P（核采样 / Nucleus Sampling）

按概率从高到低纳入 Token，直到累积概率超过 P：

```python
def top_p_sample(logits, p=0.9):
    sorted_probs, sorted_indices = torch.sort(
        torch.softmax(logits, dim=-1), descending=True
    )
    cumulative_probs = torch.cumsum(sorted_probs, dim=-1)
    
    # 查找截断位置
    cutoff_idx = torch.searchsorted(cumulative_probs, p)
    
    # 从截断后的分布中采样
    selected_probs = sorted_probs[:cutoff_idx + 1]
    selected_probs = selected_probs / selected_probs.sum()
    sampled_idx = torch.multinomial(selected_probs, num_samples=1)
    
    return sorted_indices[sampled_idx]
```

**相比 Top-K 的优势：** 能够根据概率分布动态调整候选集大小。高置信度预测时包含的 Token 更少；不确定性高时包含的 Token 更多。

### 常见配置

| 使用场景 | Temperature | Top-P | Top-K |
|----------|-------------|-------|-------|
| 代码生成 | 0-0.2 | 0.95 | - |
| 事实问答 | 0.1-0.3 | 1.0 | - |
| 通用对话 | 0.7 | 0.9 | - |
| 创意写作 | 1.0 | 0.95 | - |
| 头脑风暴 | 1.2 | 1.0 | - |

这些配置适用于自托管推理引擎以及仍接受采样参数的托管模型。许多托管前沿模型已不再支持这些参数；参见[托管前沿模型的采样控制](#sampling-controls-on-hosted-frontier-models)。

### 重复惩罚（Repetition Penalties）

降低近期已生成 Token 的概率：

```python
def apply_repetition_penalty(logits, generated_tokens, penalty=1.2):
    for token_id in set(generated_tokens):
        logits[token_id] /= penalty
    return logits
```

**变体：**
- 存在惩罚（Presence Penalty）：对所有出现过的 Token 统一施加惩罚
- 频率惩罚（Frequency Penalty）：按 Token 出现的次数成比例施加惩罚

### 托管前沿模型的采样控制 <a id="sampling-controls-on-hosted-frontier-models"></a>

上述内容在自托管引擎上依然全部适用：vLLM、SGLang 和 llama.cpp 均完整暴露了这些参数。而托管推理模型（Reasoning Models）正在逐步移除这些调节旋钮：

| 提供商 | 变更内容 |
|--------|----------|
| Anthropic | 自 API 版本 `2026-10-21`（2026 年 10 月 21 日）起，在任意 Claude 模型上传入 `temperature`、`top_p` 或 `top_k`（即使是默认值）都会返回 400 错误；全部 8 个新版主力 SDK 和 CLI（Python、TypeScript、Go、Java、C#、PHP、Ruby 以及 ant CLI）默认发送该版本头。此前，400 错误仅针对 Claude 4.7 及后续模型的非默认值，且 Python SDK 1.0（2026 年 8 月 20 日）已从 Messages 方法签名中移除了这些参数。在 Bedrock 上，该新版本仅适用于 Claude 4.7 及后续模型。 |
| Google | 于 2026 年 7 月 21 日在 Gemini API 中弃用了 `temperature`、`top_p` 和 `top_k`。Gemini 3.8 Flash 将 `thinking_budget` 替换为 `thinking_level`（`low`、默认 `medium`、`high`）。 |
| OpenAI | GPT-6 Astra（2026 年 9 月 3 日）不接受自定义的 `temperature` 或 `top_p`，也不返回 logprobs。 |

如今的控制界面已转变为**推理力度（Reasoning Effort）**（或思考深度），而不再是采样器。这带来的变化包括：
- **确定性**：过去为了“可复现性”而设置 `temperature=0` 的代码如今会报错或正被淘汰（在当前 API 版本的全部 Claude 模型上返回 400、GPT-6 Astra 不支持、Gemini 已弃用），而且它本来也从未保证过逐比特完全一致的输出。批处理 GPU 服务、MoE 路由以及浮点归约顺序都会导致每次运行结果存在差异，除非引擎以牺牲一定吞吐量为代价运行在确定性、批处理不变（Batch-invariant）模式下。
- **置信度信号**：基于 logprob 的评分机制（用于路由、拒答或人工介入升级）在 Astra 上已失效。请改用经校准的分类器、验证器（Verifier）二次校验或结构化自我评估，或者使用能够返回带概率的类型化答案的决策模型（Decision Model，如 OpenAI 的 Decisions API，或 vLLM 与 SGLang 中的原生端点；参见[研究雷达主题 16](../RESEARCH-RADAR.md#16-decision-models-typed-answers-with-probabilities)）。请务必在自有数据上校准这些概率：早期研究表明决策模型往往偏于不自信（Underconfident）。
- **多样性**：best-of-n 的结果多样性现在需要通过 Prompt 变体、不同模型或提供商内置的采样来实现，而不再靠调高 temperature。
- **抽象层**：硬编码采样参数的封装层在切换到这些模型时会报错。请将特定于提供商的参数隔离在轻量的、按模型划分的配置层之后。

---

## 停止条件 <a id="stopping-conditions"></a>

生成过程持续进行，直到满足以下任一停止条件：

### EOS Token

模型生成了序列结束符（End-of-Sequence Token）：

```python
if next_token == tokenizer.eos_token_id:
    break
```

### Max Tokens

生成长度的硬性上限：

```python
for i in range(max_tokens):
    # 生成中...
```

### 停止序列（Stop Sequences）

用于终止生成的自定义字符串：

```python
stop_sequences = ["###", "\n\n", "Human:"]

for seq in stop_sequences:
    if output.endswith(seq):
        output = output[:-len(seq)]
        break
```

---

## 投机解码 <a id="speculative-decoding"></a>

**对延迟敏感的解码场景中，已成为所有主流服务引擎的标准配置。**

一个轻量廉价的草稿器（Drafter）先提议接下来的 K 个 Token；目标大模型在一次前向传播中并行验证全部 K 个 Token，保留它认同的最长前缀，并由目标模型自身再采样 1 个 Token。采用标准的拒绝采样（Rejection-sampling）验证后，输出分布与目标模型完全一致，因此投机解码只改变速度，不改变输出质量。

```
草稿器（轻量）: 提议 "The", "quick", "brown", "fox", "jumps"
目标模型（大型）: 在一次前向传播中验证全部 5 个 Token
结果: 若目标模型接受其中 4 个，再自行补充 1 个：仅用一次大型前向传播就产出 5 个 Token（外加草稿器的开销）
```

| 方法 | 草稿来源 | 状态（2026 年 10 月） |
|------|----------|-----------------------|
| 草稿模型（Draft model） | 共享同一分词器的独立小模型 | 仍受支持；需要匹配的小模型 |
| EAGLE-3 | 基于目标模型隐藏状态训练的轻量级预测头 | 无内置预测头模型的常见选择 |
| MTP 头 | 随模型一同发布的 Multi-Token-Prediction 模块 | DeepSeek V3 起支持；MiMo-V2.6-Pro（5 层 MTP，单步 7 Token）；Qwen3.8-Flash-Next（4B MTP 模块） |
| DSpark | DeepSeek 的草稿器，直接打包在模型权重检查点中 | DeepSeek-V4-Flash-DSpark 与 V4-Pro-DSpark（2026 年 6 月 27 日）为同一检查点附加草稿模块；vLLM 设置 `method: "dspark"`，支持 7 个投机 Token |
| DFlash 2 | 块扩散（Block-diffusion）草稿器，并行提议整块 Token | Inco AI 于 2026 年 8 月 18 日发布；在 Qwen3.8-27B 上达 2.7x 至 3.4x（厂商报告数据）；8 月 19–27 日已合并至 SGLang、vLLM 和 llama.cpp |
| N-gram、Prompt 查找、后缀解码 | 来自 Prompt 或历史输出的子串匹配 | 无需额外模型；在存在文本重复的 RAG、代码编辑与 Agent 循环中表现强劲 |

曾是 2024 年热门方案的 Medusa 头已从 vLLM 中移除：v0.33.0（2026 年 11 月 2 日）移除了 Medusa 和 MLP 投机器，因此升级后若配置中仍设置 `medusa` 将直接失败。请迁移至 EAGLE-3 或模型自带的 MTP 头。

**批大小（Batch-size）的权衡陷阱。** 投机解码通过消耗额外的计算资源来换取带宽受限的 Decode 步数减少。在低并发下，这部分算力几乎是空闲免费的；但在高并发下，GPU 本就处于繁忙状态，每一个被拒绝的草稿 Token 都是浪费——这也是过去经典建议强调“大 Batch 时关闭投机解码”的原因。vLLM 的**自适应验证（Adaptive Verification）**（2026 年 8 月 14 日发布；在 v0.30 中扩展至 MTP、EAGLE-3 和 DFlash 草稿器）会为每个草稿位置评估存活概率，每步仅准入全局得分最高的 Top-B 个草稿槽位。在 DeepSeek-V4-Pro-0813 上，7 个草稿 Token 中的第 1 个存活率超过 70%，而最后一个不足 10%；vLLM 报告称该机制下投机解码在并发数高达 256 时依然保持正向收益。

**运维影响：**
- 模型发布方如今已随权重一同交付草稿器，因此自托管吞吐量估算应默认开启投机解码，且 Eval 一致性校验应当经过与实际服务相同的投机路径来运行。
- MLPerf Inference v6.1（2026 年 9 月）允许在 gpt-oss-120b 的 Interactive 场景中使用投机解码，因此该测试的公开结果可能已包含投机解码收益。

完整技术细节参见[投机解码](../04-inference-optimization/03-speculative-decoding.md)。

---

## 延迟指标 <a id="latency-metrics"></a>

### 首字延迟（Time to First Token, TTFT）

从发出请求到收到第一个生成 Token 的时间。

```
TTFT = network_latency + queue_time + prefill_time
```

**影响 TTFT 的因素：**
- Prompt 长度（Prefill 耗时随 Prompt 长度线性增长，在长上下文下当二次方注意力占主导时增长更快）
- 模型规模
- GPU 算力速度
- 队列深度（Queue depth）

**常见目标：**
- 交互式对话：< 500ms
- 实时应用：< 200ms
- 批处理任务：要求较低

### 每秒生成词元数（Tokens Per Second, TPS）

首个 Token 之后生成 Token 的速率。单请求的 TPS 是**词元间延迟（Inter-Token Latency, ITL）**（也称每输出词元耗时 TPOT）的倒数。

```
TPS = (total_tokens - 1) / (total_time - TTFT)
```

**影响 TPS 的因素：**
- 模型规模（对于 MoE 模型则是激活参数量）
- 批大小（Batch size）
- GPU 显存带宽
- KV Cache 大小
- 投机解码接受率

**典型数值：**
- H100 上的 Llama 70B：单请求 30–50 tokens/sec
- 托管前沿 API（标准档）：单请求数十 tokens/sec，随模型、推理力度和负载而变化
- 小模型（7B）：100+ tokens/sec

对于推理模型，隐藏的思考过程 Token 会在首个可见 Token 之前流式生成，因此用户感知的 TTFT 实际上包含了部分 Decode 阶段。请单独测量首个*可见* Token 的到达时间。

### 速度已成为独立计价层级

服务商现已将生成速度与模型能力分开定价销售：
- **OpenAI**：Fast 档（2026 年 7 月 30 日由 Priority 更名而来）价格为 Standard 档的 2 倍（GPT-5.5 上为 2.5 倍）；Ultrafast 档为 6 倍，自 2026 年 9 月 29 日起在 GPT-6 Astra 上全面可用（GA），并自 10 月 8 日起在 GPT-6.1 Sol 上面向所有 API 用户开放（每百万 Token \$12/\$60）。OpenAI 还面向部分客户预览了运行在 Cerebras 上的 GPT-5.6 Sol Ultrafast，输出速度最高可达 750 tok/s。
- **Anthropic**：Claude Opus 5.5 的 fast 模式定价为每百万 Token \$8/\$40（标准档的 2 倍），自 10 月 15 日起结束研究预览，在 Claude API、Google Cloud 上的 Claude Models（Anthropic 托管）以及 Foundry 的 Azure 托管部署中全面提供。
- **扩散语言模型（Diffusion LMs）**用并行精炼取代了逐 Token 解码：Inception 报告其 Mercury 2.5 在 NVIDIA GPU 上达到 1,107 tok/s，官网标价为每百万 Token \$0.20/\$0.75。

延迟如今已成为一个路由维度：将面向用户的交互轮次路由至快速档，而将后台 Agent 步骤路由至 Standard 或 Batch 档。

### 总延迟（Total Latency）

```
Total = TTFT + (output_tokens / TPS)
```

**示例：**
- TTFT: 200ms
- TPS: 50 tokens/sec
- 输出长度: 100 tokens
- 总延迟: 200ms + 2000ms = 2.2s

### 吞吐量（Throughput）

单位时间内完成的请求数：

```
Throughput = concurrent_requests * TPS / average_output_tokens
```

增大批大小可以提高系统吞吐量，但可能会增加单个请求的延迟。

### 有效吞吐与帕累托曲线（Goodput and Pareto Curves）

单独看峰值吞吐量或 Batch-1 速度都会产生误导。**有效吞吐（Goodput）**是指能够同时满足你的 TTFT 和 ITL SLO 的请求速率。在对比推理引擎或加速器时，应当对比在你的 SLO 约束下、且采用与你真实业务一致的流量形态测得的**吞吐量-交互性帕累托曲线（Throughput-versus-Interactivity Pareto Curves）**。

SemiAnalysis 的 AgentX 场景（多轮、长上下文、高前缀复用率的 Agent 流量）充分说明了工作点选择的重要性。在 DeepSeek V4 Pro 上，其报告显示在自有硬件成本假设下、单用户 170 tok/s 速度要求下，Vera Rubin NVL72 的单位 TCO 吞吐量约为 GB300 的 67 倍；但在 3 年租赁定价、80 tok/s P90 SLA 条件下，Vera Rubin 仅比 GB300 NVL72 多出 62% 的 Token 产出（分析师报告数据）。同一套硬件、同一个模型：究竟是 67 倍的吸睛标题，还是 1.6 倍的实际提升，完全取决于你选择的交互速度目标与成本核算口径。首个独立第三方测试 Artificial Analysis 的 AA-AgentPerf（2026 年 10 月 15 日）测得，取决于具体模型，Rubin 每兆瓦的峰值吞吐量仅为 GB300 的 1.14 倍至 1.45 倍，仅在极高的单用户速度需求下才会拉开更大差距。在采信任何加速器性能宣称之前，请务必索要完整的帕累托曲线，并核实测试方是谁。

---

## 显存与计算需求 <a id="memory-and-compute-requirements"></a>

### 模型权重

```
Memory = parameters * bytes_per_parameter

BF16 精度 70B 模型:        70B * 2 bytes   = 140 GB
FP8 精度 70B 模型:         70B * 1 byte    = 70 GB
INT4 或 FP4 精度 70B 模型: 70B * 0.5 bytes = 35 GB
  (加上分块缩放因子: NVFP4 约 4.5 bits/权重，约 39 GB；MXFP4 约 4.25 bits，约 37 GB)
```

**2026 年的精度现状：** FP4 权重（NVIDIA 平台为 NVFP4，AMD 及其他 OCP 格式硬件为 MXFP4）搭配 FP8 KV Cache 已成为主流服务的标配方案，且 SGLang 可在加载时将 NVFP4 检查点重量化为 MXFP4 以运行在 AMD 硬件上。低精度只有配合优秀的算子内核才能发挥速度优势：NVIDIA Dynamo 的 Nemotron 3.5 Lightning 配方实测显示，在 Marlin 内核上 BF16 比 NVFP4 快 80%，在 CuTeDSL 内核上 BF16 也比 NVFP4 快 12%。在默认认为 FP4 更快之前，请务必针对具体的内核路径进行基准测试。

对于 MoE 模型，显存容量按**总参数量**计算（每个专家都必须常驻显存），而计算量按**激活参数量**计算。

### KV Cache

```
每个 Token: 2 * layers * kv_heads * head_dim * bytes
每个请求: per_token * sequence_length

Llama 3.x 70B（80 层、通过 GQA 实现 8 个 KV 头、head_dim 128、BF16 精度）:
= 2 * 80 * 8 * 128 * 2 bytes
= 每个 Token 320 KiB

4K 上下文时:   每请求约 1.3 GB
8K 上下文时:   每请求约 2.7 GB
128K 上下文时: 每请求约 43 GB
（采用 FP8 KV Cache 可减半。若为 64 个 KV 头的完整 MHA，则会扩大 8 倍。）
```

该公式仅适用于标准的 GQA/MHA 层。滑动窗口、线性注意力以及压缩 KV 模型需要套用各自的计算公式；参见[混合与稀疏注意力](03-attention-mechanisms.md#hybrid-and-sparse-attention-in-2026-open-models)。

### 总 GPU 显存

```
Total = model_weights + kv_cache * batch_size + activations

示例: Llama 3.x 70B、8K 上下文、Batch 16
- 权重（INT4/FP4）: ~35-40 GB
- KV Cache（BF16、8K、Batch 16）: 16 * 2.7 GB = ~43 GB
- 激活值与运行时开销: ~5 GB
- 总计: ~83-88 GB，略超单张 H100 80GB。可装入单张 H200 141GB，
  或使用 FP8 KV Cache 装入单张 H100（KV 占用由约 43 GB 降至约 21 GB）
```

### 单 Token FLOPs

```
前向传播 FLOPs ≈ 2 * active parameters

70B 稠密模型:
≈ 每个 Token 140 GFLOPs

单请求以 40 tokens/sec 运行时:
≈ 持续算力 5.6 TFLOPS，不足 H100 约 989 稠密 BF16 TFLOPS 的 1%。
Decode 阶段受限于显存带宽而非 FLOPs，直到批处理提高算术强度（Arithmetic Intensity）为止。
```

---

## 流式输出 <a id="streaming"></a>

对于交互式应用，应在 Token 生成的同时流式传输：

### 服务器发送事件（Server-Sent Events, SSE）

```python
# 服务端
async def generate_stream(prompt: str):
    for token in model.generate_iter(prompt):
        yield f"data: {json.dumps({'token': token})}\n\n"
    yield "data: [DONE]\n\n"

# 客户端
async for event in sse_client.stream("/generate"):
    token = json.loads(event.data)["token"]
    display(token)
```

### 优势

| 维度 | 流式输出（Streaming） | 非流式输出（Non-streaming） |
|------|-----------------------|-----------------------------|
| 感知延迟 | 仅 TTFT | 完整生成总耗时 |
| 用户体验 | 渐进式呈现 | 长时间等待后一次性显示 |
| 提前终止 | 用户可随时中止 | 必须等待完成 |
| 内存占用 | 较低 | 较高（需缓冲完整响应） |

### 实现细节

- 每生成一个 Token 后立即刷新（Flush）缓冲区
- 优雅地处理连接中断
- 当生成速度极快时，考虑适当进行微批量缓冲
- 部分 Web 框架默认启用响应缓冲，流式接口务必禁用它
- 仅在首个 Token 到达客户端之前允许故障转移（Failover）；一旦开始输出，若重试其他后端会导致与已展示内容重复或自相矛盾。现代网关现已直接内置此能力（例如 Envoy AI Gateway 1.1 的 `streamIdleTimeout` 会在未收到首个 Token 时自动切换至下一个后端）

---

## 生产环境考量

### 通过批处理提升吞吐量

合并多个请求以最大化 GPU 利用率：

```python
# 不使用批处理：GPU 利用率不足
for request in requests:
    response = model.generate(request)

# 使用批处理：并行处理
batch = collect_requests(timeout_s=0.010, max_batch=32)
responses = model.generate_batch(batch)
```

### 连续批处理与前缀缓存

**连续批处理（Continuous Batching，迭代级调度 / Iteration-level Scheduling）：**
与静态批处理不同，只要批次中的任意请求遇到 EOS Token，连续批处理就会立即注入新请求。Anyscale 在 2023 年测得其吞吐量比朴素静态批处理高出最高 23 倍；如今所有主流推理引擎默认都采用这种方式。需配合准入控制（admission control）使用：vLLM 0.29 新增了 `--max-num-queued-reqs` 和 `--max-num-queued-tokens`，从而在过载时快速返回错误，避免队列无限积压和 TTFT 失控。

**前缀缓存（Prefix Caching，vLLM 自动前缀缓存、SGLang RadixAttention）：**
缓存公共前缀（系统 Prompt、工具定义、少样本示例、历史 Agent 轮次）的 KV 张量。
- **降低 TTFT**：跳过共享前缀的预填充（Prefill）计算，因此节省的时间与 Prompt 中共享部分的比例成正比。具有长且稳定前缀的 Agent 循环从中受益最大。
- **实现机制**：vLLM 将固定大小的 KV 块哈希为一条链，以前序所有内容作为键值；SGLang 则将前缀存储在基数树（radix tree）中。被驱逐的块可以逐级溢出到更低层级的存储链：GPU HBM，再到主机 DRAM，再到磁盘、对象存储或对等节点。
- **安全性**：共享前缀缓存会构成跨租户计时侧信道（timing side channel），因为缓存命中会比未命中返回更快。应按租户对缓存键加盐（vLLM `cache_salt`）并保持引擎及时打补丁：vLLM 安全公告 GHSA-935w-9g4m-p28p（已于 0.30.0 修复）发现，某条 API 路径上的工具续接轮次会丢失该盐值。请将 vLLM 0.32.0 视为最低基线版本（在加载第三方仓库的主机上为 0.33.0）；完整安全公告列表及当前基线版本见[服务基础设施](../04-inference-optimization/06-serving-infrastructure.md#operational-posture)。

### 多 LoRA 服务

**场景：** 在同一个基础模型上同时服务 1000 个不同的微调模型（适配器 / adapter）。
**挑战：** 加载 1000 个独立模型需要数 TB 的显存（VRAM）。

**解决方案（由 LoRAX / S-LoRA 开创，现已原生集成于 vLLM 和 SGLang）：**
1. 在显存中加载一个基础模型。
2. 将 LoRA 适配器（仅数 MB）存放在主机内存（RAM）或 SSD 中。
3. 在前向传播过程中，根据请求 ID 动态切换适配器。
4. **实现方式**：使用专用内核（S-LoRA），在同一个批次中为多个不同的适配器并行执行矩阵-向量乘法。

### 请求优先级调度

```python
class RequestQueue:
    def __init__(self):
        self.high_priority = asyncio.Queue()
        self.low_priority = asyncio.Queue()
    
    async def get_next(self):
        if not self.high_priority.empty():
            return await self.high_priority.get()
        return await self.low_priority.get()
```

**优先级划分标准：**
- 客户等级
- 请求类型
- 等待时间
- 预估计算成本

### 超时处理

```python
async def generate_with_timeout(prompt: str, timeout: float):
    try:
        result = await asyncio.wait_for(
            model.generate(prompt),
            timeout=timeout
        )
        return result
    except asyncio.TimeoutError:
        return {"error": "timeout", "partial": partial_output}
```

### 优雅降级

```python
async def generate_with_fallback(prompt: str):
    try:
        return await primary_model.generate(prompt)
    except RateLimitError:
        return await fallback_model.generate(prompt)
    except TimeoutError:
        return await small_fast_model.generate(prompt)
```

至少要有一个跨供应商的降级方案（fallback）。供应商故障往往会同时导致该厂商的所有模型和产品不可用，因此回退到同一厂商的姊妹模型常常会同时失败。在 2026 年 8 月 16 日至 9 月 29 日期间，Anthropic 的状态页面记录了至少 12 起重大或严重故障；而 OpenAI 在 9 月 29 日的宕机（持续约 5 小时 20 分钟）同时波及了 API、ChatGPT 和 Codex。

### 成本追踪

```python
@dataclass
class RequestMetrics:
    input_tokens: int          # 未缓存的输入。Anthropic 会单独报告缓存读取量；
                               # OpenAI 的输入计数包含已缓存的 Token，因此需先减去
    cached_input_tokens: int   # 缓存读取量
    output_tokens: int         # 包含推理 Token
    model: str
    latency_ms: float
    cost_usd: float

def calculate_cost(metrics: RequestMetrics) -> float:
    # 截至 2026 年 11 月每 100 万 Token 的标准阶梯公开报价（美元）。
    # 忽略缓存写入溢价、批处理折扣以及长上下文附加费
    # （OpenAI 超过 272K 输入；Claude Haiku 5.5 超过 100K Token 的 Prompt）。
    pricing = {
        "gpt-6-sol": {"input": 2.00, "cached": 0.20, "output": 10.00},
        "claude-sonnet-5-5": {"input": 2.00, "cached": 0.10, "output": 10.00},
    }
    rates = pricing[metrics.model]
    return (
        (metrics.input_tokens / 1_000_000) * rates["input"] +
        (metrics.cached_input_tokens / 1_000_000) * rates["cached"] +
        (metrics.output_tokens / 1_000_000) * rates["output"]
    )
```

---

## 面试高频问题

### Q：请解释预填充（Prefill）与解码（Decode）阶段的区别。

**高质量回答：**
LLM 推理包含两个截然不同的阶段：

**预填充（Prefill）：**
- 一次性处理整个输入 Prompt
- 所有 Token 并行计算彼此之间的注意力
- 为所有 Prompt 位置填充 KV Cache
- 计算受限（Compute-bound）：高效利用 GPU 计算核心
- 耗时随 Prompt 长度增加而增长

**解码（Decode）：**
- 每次生成一个 Token
- 新 Token 对所有 KV Cache 条目计算注意力
- 将新的 K、V 追加到缓存中
- 访存受限（Memory-bound）：每一步都要重新读取模型权重（在小批次时占主导）以及 KV Cache（在长上下文和大批次时占主导）
- 生成每个 Token 的时间大致恒定，但会随着 KV Cache 的增长而缓慢上升

这对系统设计至关重要，因为：
- 长 Prompt 会增加 TTFT（预填充密集型）
- 批处理对解码阶段的收益大于预填充阶段
- 两个阶段需要采用不同的优化策略

### Q：Temperature 和 Top-p 如何影响生成结果？

**高质量回答：**
两者都用于控制 Token 选择时的随机性：

**Temperature：**
- 在执行 softmax 之前对 logits 进行缩放
- 较低值（0-0.3）：更趋于确定性，倾向选择高概率 Token
- 较高值（1.0+）：更具随机性，使概率分布更加平缓
- 零值：贪心解码（Greedy Decoding）

**Top-p（核采样 / Nucleus Sampling）：**
- 筛选出累积概率 > p 的最小 Token 集合
- 根据当前概率分布动态调整截断阈值
- 高置信度时：仅考虑极少数 Token
- 低置信度时：考虑大量 Token

典型生产环境设置：
- 事实问答：temperature 0.1，top-p 0.95
- 通用对话：temperature 0.7，top-p 0.9
- 创意写作：temperature 1.0+，top-p 0.95

关键洞察在于两者协同工作：Temperature 重塑概率分布的形状，而 Top-p 对分布进行截断。

2026 年的注意事项：许多托管推理模型已不再接受这些参数（在 `2026-10-21` 版 API 中，Claude API 对所有模型均拒绝这些参数，即使传入默认值也不允许；Google 已于 2026 年 7 月在 Gemini API 中弃用了这些参数；GPT-6 Astra 也不支持它们）。在这些模型上，推理强度（reasoning effort）是主要调节杠杆，采样器设置则由服务商决定。上表仍然适用于自托管推理引擎。

### Q：当 API 不再接受 Temperature 参数时，如何获得可复现的输出？

**高质量回答：**
首先，要区分不同的目标。即便在 batch GPU 服务中将 temperature 设为 0，也从未保证过逐比特完全一致（bit-identical）的输出，因此“可复现（reproducible）”应当指“足够稳定，使系统表现出一致的行为”，而不是“字节完全相同”。

实际中我依赖以下策略：
1. **约束输出空间。** 使用带 JSON Schema 的结构化输出、用于分类的枚举值（enum），以及会拒绝异常并触发重试的校验器（validator）。绝大多数关于“非确定性”的抱怨，其实都源于本不需要自由文本的场景却使用了自由文本。
2. **锁定一切可变因素。** 固定精确的模型 ID、推理强度（effort level）、Prompt 版本以及工具定义。供应商曾在保持模型 ID 不变的情况下修复过 Bug（OpenAI 在 2026 年 9 月对 GPT-6 Sol 和 Luna 的图像理解能力就这样做过），因此当供应商宣布变更时需重新运行 Eval。
3. **按输入缓存。** 对于完全相同的请求，基于规范化输入构建响应缓存可直接返回相同答案，且零成本。
4. **衡量方差，而非单次运行结果。** Eval 应对每个测试用例运行多次，并跟踪通过率与离散程度（spread）；所谓的回归（regression）是指分布发生偏移。
5. **当必须要求逐比特精确一致时采用自托管**（如审计回放、部分受监管的工作流）：使用开源权重、贪心解码以及推理引擎的确定性批次无关（batch-invariant）模式，并接受相应的吞吐量代价。

### Q：是什么决定了 TTFT 与 TPS？

**高质量回答：**
**TTFT（Time to First Token，首 Token 延迟）：**
- 到达服务器的网络延迟
- 队列等待时间
- 预填充计算时间
- 主要受限于：Prompt 长度、GPU 计算速度

**TPS（Tokens Per Second，每秒生成 Token 数）：**
- 解码阶段的执行效率
- 读取权重与 KV Cache 所需的显存带宽
- 主要受限于：显存带宽、批大小（batch size）、模型大小（对于 MoE 而言是激活参数量）

两者的优化策略不同：
- TTFT：尽可能精简 Prompt、使用更快的网络、尽量减少排队
- TPS：增大批大小、使用 GQA/MQA 模型、优化显存访问、在中低并发下启用投机解码（Speculative Decoding）

权衡（Tradeoff）：批处理能提高 TPS（吞吐量），但如果请求需要等待组批，可能会增加 TTFT（延迟）。

### Q：如何估算服务一个模型所需的 GPU 资源？

**高质量回答：**
主要有三大显存消耗项：

1. **模型权重：**
   - BF16/FP16：参数量 * 2 字节
   - FP8/INT8：参数量 * 1 字节
   - FP4/INT4：参数量 * 0.5 字节（外加分块缩放因子 / block scales）
   - MoE：按总参数量计算，而非激活参数量

2. **KV Cache：**
   - 每个 Token：`2 * layers * kv_heads * head_dim * 2` 字节（BF16），仅适用于标准 GQA/MHA 模型
   - 每个请求：`per_token * sequence_length`
   - 总计：`per_request * batch_size`

3. **激活值（Activations）：** 通常占 5-10% 的额外开销

以服务 Llama 3.x 70B（GQA，8 个 KV 头）为例：
- 权重（INT4/FP4）：约 35-40 GB
- KV Cache（8K 上下文，batch 8，BF16）：`8 * 2.7 GB` = 约 21 GB
- 总需求：约 60-65 GB

硬件选型方案：
- 1 张 H100 80GB 配合 4-bit 权重，在 8K 上下文下还有空间将 batch 扩大到约 13-14
- 1 张 H200 141GB 配合 FP8 权重（70 GB），可支持更大的 batch
- 2 张 H100 80GB 配合张量并行（Tensor Parallelism）运行 FP8，或用于长上下文场景（在 128K 上下文下，每个请求大约需要 43 GB 的 KV Cache）

需要避免的常见错误是用查询头数（query heads）而不是 KV 头数（KV heads）来估算 KV Cache：在这个例子中会算出 168 GB，整整高估了 8 倍。此外，对于混合注意力（hybrid-attention）模型（滑动窗口、线性注意力或压缩 KV），必须使用该模型自身的 KV 计算公式。随后再通过基准测试在目标 SLO 下验证实际吞吐量。

---

## 参考资料

- Holtzman et al. "The Curious Case of Neural Text Degeneration"（核采样 / nucleus sampling，2020）
- Kwon et al. "Efficient Memory Management for Large Language Model Serving with PagedAttention"（vLLM，2023）
- Leviathan et al. "Fast Inference from Transformers via Speculative Decoding"（2023）
- [vLLM 文档](https://docs.vllm.ai/)
- [vLLM：分离式服务指南（Disaggregated Serving Guide）](https://vllm.ai/blog/2026-09-29-disaggregated-serving-guide)（2026）
- [vLLM：投机解码的自适应验证（Adaptive Verification for Speculative Decoding）](https://vllm.ai/blog/2026-08-14-dspark-adaptive-verification)（2026）
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)
- [OpenAI API 文档](https://platform.openai.com/docs/api-reference)

---

*上一章：[嵌入与向量空间](05-embeddings-and-vector-spaces.md) | 下一章：[模型分类体系](../02-model-landscape/01-model-taxonomy.md)*
