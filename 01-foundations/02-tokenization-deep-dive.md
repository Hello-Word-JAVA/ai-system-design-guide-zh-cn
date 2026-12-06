# 分词深度解析

分词（Tokenization）是将文本转换为模型可处理的离散单元（Token）的过程。它直接影响模型的能力、成本与性能。

## 目录

- [为什么分词至关重要](#why-tokenization-matters)
- [分词算法](#tokenization-algorithms)
- [词表设计权衡](#vocabulary-design-tradeoffs)
- [特殊 Token](#special-tokens)
- [多语言分词](#multilingual-tokenization)
- [多模态分词（从像素到 Token）](#multimodal-tokenization-pixels-to-tokens)
- [用于成本估算的 Token 计数](#token-counting-for-cost-estimation)
- [常见分词问题](#common-tokenization-issues)
- [实用分词模式](#practical-tokenization-patterns)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## 为什么分词至关重要 <a id="why-tokenization-matters"></a>

### 对系统设计的意义

1. **成本**：LLM API 按 Token 计费，分词效率直接决定调用成本。
2. **上下文限制（Context Limits）**：决定上下文窗口中能容纳多少内容的，是 Token 数量而非单词数量。
3. **模型能力**：某些任务（如字符计数、变位词判断）之所以困难，根源在于分词机制。
4. **一致性**：同一段文本在不同模型上的分词结果并不相同。

### 对理解 LLM 行为的意义

**经典面试题**：为什么 GPT 很难数清 `"strawberry"` 中有几个字母？

因为 `"strawberry"` 会被切分为多个子词（Subword）。模型根本看不到单个字母，它看到的只是子词单元。要数清字母数量，模型必须对 Token 的内部字符结构进行推理。

---

## 分词算法 <a id="tokenization-algorithms"></a>

### 字节对编码（Byte Pair Encoding, BPE）

这是最常见的分词算法，被 GPT 系列、Llama、Qwen 和 DeepSeek 等模型广泛采用。

**训练算法：**
1. 从由单个字节组成的词表（256 个 Token）开始
2. 统计训练语料中所有相邻 Token 对的出现频次
3. 将出现频次最高的 Token 对合并为一个新 Token
4. 重复上述过程，直到达到目标词表（Vocabulary）大小

**示例：**
```
语料："low lower lowest"
初始状态：['l', 'o', 'w', ' ', 'l', 'o', 'w', 'e', 'r', ' ', 'l', 'o', 'w', 'e', 's', 't']

第 1 步：最高频词对是 ('l', 'o')，合并为 'lo'。
['lo', 'w', ' ', 'lo', 'w', 'e', 'r', ' ', 'lo', 'w', 'e', 's', 't']

第 2 步：最高频词对是 ('lo', 'w')，合并为 'low'。
['low', ' ', 'low', 'e', 'r', ' ', 'low', 'e', 's', 't']

第 3 步：最高频词对是 ('low', 'e')，合并为 'lowe'。
['low', ' ', 'lowe', 'r', ' ', 'lowe', 's', 't']

继续迭代直到达到目标词表大小...
```

**特性：**
- 给定训练好的词表后，分词结果是确定性的
- 高频常见词通常会成为单个 Token
- 低频罕见词会被切分为多个子词

### WordPiece

用于 BERT 系列模型。

**与 BPE 的核心区别：**
- BPE：基于频次（Frequency）进行合并
- WordPiece：基于似然提升（Likelihood Improvement）进行合并

```
Score = freq(AB) / (freq(A) * freq(B))
```

这种方式倾向于选择比随机共现更有意义的合并组合。

**视觉标记**：WordPiece 使用 `##` 前缀来标识后续延续 Token：
```
"embedding" 会被切分为 ["em", "##bed", "##ding"]
```

### Unigram（SentencePiece）

用于 T5、ALBERT 以及部分多语言模型。

**训练算法：**
1. 从一个较大的候选词表开始
2. 计算移除每个 Token 后对整体损失（Loss）的影响
3. 移除导致损失增加最少的 Token
4. 重复上述过程，直到达到目标词表大小

**核心区别**：基于概率而非频次工作，能够从早期次优合并造成的局部结构中恢复。

### 算法对比

| 算法 | 合并准则 | 分词方式 | 代表模型 |
|------|----------|----------|----------|
| BPE | 频次 | 确定性 | GPT、Llama、Qwen |
| WordPiece | 似然 | 确定性 | BERT、DistilBERT |
| Unigram | 概率 | 概率性 | T5、mT5、XLNet |

---

## 词表设计权衡 <a id="vocabulary-design-tradeoffs"></a>

### 词表大小

| 规模 | 代表模型 | 优点 | 缺点 |
|------|----------|------|------|
| 小（10K） | 部分早期模型 | Embedding 表更小 | Token 序列较长 |
| 中（32K） | Llama 2、Mistral 7B | 平衡性较好 | 多语言压缩效率较低 |
| 大（100K-152K） | GPT-4（cl100k）、Llama 3（128K）、DeepSeek V3 与 V4.1（约 129K）、Mistral Tekken（约 131K）、Qwen3（约 152K） | **开源模型的常见默认配置**，压缩率高 | Embedding 表更大 |
| 超大（200K+） | GPT-4o 至 GPT-5.x（o200k，约 200K）、Llama 4（约 202K）、Gemma 3（约 262K） | 多模态与多语言效率高 | LM Head 显存压力增大 |

Anthropic 和 Google 并未公开 Claude 与 Gemini 的词表大小，而 `tiktoken` 仅覆盖 OpenAI 已公布的编码（`o200k_base` 适用于 GPT-4o 至 GPT-5.x）。对于无法直接加载并确认分词器（Tokenizer）的任何模型，请使用服务商提供的 Token 计数 API 或响应中的 `usage` 字段进行统计，不要使用代理分词器代替。

**词表扩容深度解析：**
- **Llama 3（128K）**：Meta 将来自 `tiktoken` 的 100K 个 Token 与面向非英语语言的 28K 个额外 Token 结合，在相同文本下相比 Llama 2 最高可减少 15% 的 Token 数量。Llama 4 进一步扩展至约 202K。
- **GPT-4o 至 GPT-5.x（o200k_base）**：将 `cl100k` 的词表容量翻倍，显著提升了代码与非英语文本的压缩率；即使按单 Token 价格计费不变，也能降低单位语义的信息成本。
- **单价不变，账单却变了**：即使价目表未作调整，分词器的变更也会直接改变你的账单金额。Anthropic 文档指出，Claude 4.7 及更高版本采用了更新的分词器，相同文本下生成的 Token 数量比早期 Claude 模型大约多出 30%（具体增幅取决于文本内容）。Claude Haiku 5.5 将这一变化带入了轻量级模型档位：其 Token 数量比 Haiku 4.5 多约 30%，因此尽管其标价仅为 Haiku 4.5 的十分之一，按单位文本折算的实际降幅仍低于价目表表面呈现的比例。每次切换模型家族时，都应重新建立 Token 计数基线。

### 字符级 vs 子词级 vs 词级

| 粒度 | 示例模型/方法 | `"running"` 的分词结果 | 权衡取舍 |
|------|---------------|------------------------|----------|
| 字符级（Character） | ByT5 | `['r','u','n','n','i','n','g']` | 可处理任意文本，但序列极长 |
| 子词级（Subword） | GPT | `['running']` 或 `['run','ning']` | 兼顾词表大小与序列长度的良好折中 |
| 词级（Word） | 早期 NLP | `['running']` | 序列较短，但无法处理未登录词（Out-of-Vocabulary, OOV） |

现代 LLM 普遍采用子词分词（Subword Tokenization），以在词表大小与序列长度之间取得平衡。

### 字节级 BPE（Byte-Level BPE）

GPT-2 引入了字节级 BPE：
- 基础词表是 256 个字节，而非字符
- 无需 `UNK` Token 即可表示任意文本
- 天然将 Unicode 编码作为字节序列处理

```python
# 字符级：需要显式处理各类字符
text = "cafe"  # 未知字符可能会变成 [UNK]

# 字节级：适用于任意文本（无需 UNK）
text = "cafe"  # 先转换为字节序列，再在字节上执行 BPE
```

---

## 特殊 Token <a id="special-tokens"></a>

特殊 Token 用于承载正常文本之外的结构化信息：

| Token | 用途 | 示例 |
|-------|------|------|
| BOS | 序列起始（Beginning of sequence） | 标识生成开始 |
| EOS | 序列结束（End of sequence） | 标识生成完成 |
| PAD | 填充（Padding） | 将批次（Batch）中的序列补齐到相同长度 |
| UNK | 未知 Token（Unknown token） | OOV 回退标记（在字节级 BPE 中极少使用） |
| SEP | 分隔符（Separator） | 划分不同文本片段（BERT 风格） |

### 对话模板（Chat Templates）

现代对话模型使用特殊 Token 来表达对话结构：

**Llama 2 格式：**
```
[INST] <<SYS>>
You are a helpful assistant.
<</SYS>>

此处为用户消息 [/INST] 此处为助手回复
```

**ChatML（OpenAI 风格）：**
```
<|im_start|>system
You are a helpful assistant.<|im_end|>
<|im_start|>user
Hello!<|im_end|>
<|im_start|>assistant
Hi there!<|im_end|>
```

**为何这一点至关重要：**
- 错误的模板格式会导致模型输出质量大幅下降
- 特殊 Token 并不会出现在常规预训练语料中
- `transformers` 等库会通过 `chat_template` 自动完成格式化

---

## 多语言分词 <a id="multilingual-tokenization"></a>

### 面临的挑战

主要基于英文语料训练的分词器，在处理其他语言时压缩效率较差：

| 语言 | `"Hello"` 的 Token 数 | 等价问候语的 Token 数 |
|------|-----------------------|-----------------------|
| 英语 | 1（`"Hello"`） | - |
| 中文 | - | 等价表达需 2-3+ 个 |
| 日语 | - | 等价表达需 3-5+ 个 |
| 韩语 | - | 等价表达需 2-4+ 个 |

**成本影响**：在以英语为中心的分词器上，非英语用户为每个语义单元支付的费用往往高出 2-3 倍。现代更大规模的词表缩小了主流语言之间的差距，但并未完全消除这一差异。

### 解决方案

1. **多语言训练语料**：使用各语言分布均衡的多语言数据训练分词器
2. **扩大词表容量**：为非英语 Token 预留更多词表空间
3. **语言专用分词器**：为不同语系分别构建独立的分词器

**多语言支持较好的模型：**
- mT5、XLM-R：基于 100+ 种语言训练
- 当前的 GPT、Claude 与 Qwen 模型：拥有覆盖广泛多语言的大词表
- Gemini：自设计之初即面向原生多语言场景

相对于等价英文文本的近似 Token 倍率（仅供参考；不同领域与文字体系差异较大，请在自有语料上实测）：

| 分词器 | 中文 | 日语 | 韩语 | 印地语 |
|--------|------|------|------|--------|
| GPT-2 | 2.5x | 3.0x | 2.8x | 6.0x |
| GPT-4（cl100k） | 1.4x | 1.6x | 1.5x | 3.2x |
| o200k（GPT-4o 至 GPT-5.x） | 1.1x | 1.2x | 1.1x | 1.4x |
| Llama 3（128K） | 1.2x | 1.3x | 1.2x | 1.5x |

---

## 多模态分词（从像素到 Token） <a id="multimodal-tokenization-pixels-to-tokens"></a>

现代原生多模态模型不只是“看到”图像，而是同样会对其进行分词处理。

### 图像分词（视觉 Transformer，Vision Transformers）
图像会被切分为若干图像块（Patch，例如 14x14 像素）。每个图像块经过视觉编码器（如 SigLIP）处理后，生成一个对应的视觉 Token。
- **固定 Token 开销**：大多数模型在特定分辨率下对每张图像消耗固定数量的 Token（例如每张图 256 或 729 个 Token）。
- **动态分辨率**：部分模型（如 Gemini 3）会根据图像的宽高比和细节级别动态分配不同数量的 Token。
- **无编码器架构（Encoder-free）**：Gemma 4 12B "Unified"（2026 年 6 月）跳过了独立的视觉编码器，直接通过轻量级线性层将原始图像块与音频波形投影至 LLM 的 Embedding 空间。此时，Token 消耗直接与图像块数量成正比。

### 音频/视频分词
- **音频**：使用 EnCodec 等编解码器将音频压缩为离散单元，再将其表示为音频 Token 序列。
- **视频**：将视频视为一系列连续图像帧（时间维度分词）。一段 1 FPS 的 1 秒视频，其开销可能相当于 1 张高分辨率图像。
- **智能体视频处理（Agentic Video Processing）**：自 2026 年 9 月 1 日起，Gemini API 在 Gemini 3.8 Flash、3.6 Flash 与 3.5 Flash-Lite 上提供了可选开启的 `"processing": "agentic"` 模式（发布时同样支持的 `gemini-3.7-flash` 请求已自 10 月 8 日起路由至 3.8 Flash）。模型不再按固定速率采样，而是自主决定检查哪些片段、以何种速率检查以及通过哪种模态（视频帧、音频或转录文本）进行查看。Google 报告称，该模式在标准视频基准测试上最高可减少 88% 的 Token 消耗并降低最高 66% 的成本，按常规 Token 单价计费。静态 1 FPS 采样仍然是默认方式，因此基于固定采样率构建的成本模型可能会将智能体模式下的 Token 消耗高估约 8 倍。

---

## 用于成本估算的 Token 计数 <a id="token-counting-for-cost-estimation"></a>

### 快速估算经验法则

对于英文文本：
- **单词转 Token**：约 1.3 个 Token / 单词
- **字符转 Token**：约 4 个字符 / Token
- **页数转 Token**：约 500-800 个 Token / 页

```python
def estimate_tokens(text: str) -> int:
    # 针对英文文本的粗略估算
    word_count = len(text.split())
    return int(word_count * 1.3)
```

### 精确计数

请使用特定模型对应的分词器；若分词器未公开，则调用服务商提供的计数接口：

```python
import tiktoken

# 适用于 OpenAI 模型（tiktoken 仅内置 OpenAI 编码；o200k_base
# 覆盖 GPT-4o 至 GPT-5.x）
encoding = tiktoken.get_encoding("o200k_base")
tokens = encoding.encode("Your text here")
token_count = len(tokens)

# 适用于开源权重模型，使用模型自带的 Hugging Face 分词器
from transformers import AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.1-8B-Instruct")
tokens = tokenizer.encode("Your text here")
token_count = len(tokens)

# 对于 Claude，分词器未公开：需调用 count_tokens 接口
import anthropic
client = anthropic.Anthropic()
count = client.messages.count_tokens(
    model="claude-sonnet-5-5",
    messages=[{"role": "user", "content": "Your text here"}],
)
token_count = count.input_tokens
```

Gemini 也提供了等效的 `countTokens` 调用，而 OpenAI 的 Responses API 为 `tiktoken` 未映射的模型提供了输入 Token 计数端点。切勿使用 `tiktoken` 来估算 Claude 或 Gemini 的 Token 数：不同词表对同一文本的计数结果存在显著差异。

### 推理 Token（Reasoning Tokens）

在使用推理模型时，可见的最终回答只是输出账单的一部分。无论原始推理过程是否返回，OpenAI、Anthropic 和 Google 模型都会将思考（Thinking）或推理（Reasoning）Token 计入输出 Token 费用中，且其消耗量取决于你设置的推理强度（effort）或思考等级（thinking level）。应根据真实流量中 API 返回的 `usage` 字段来编制预算，而非仅依据可见响应的长度。

### 成本计算

```python
# 单位为美元 / 百万 Token，采用截至 2026 年 11 月的标准档位目录价。
# 不含缓存读写、批处理折扣及长上下文附加费
# （当输入超过 272K Token 时，OpenAI 会对整个请求按更高费率计费；
# 当 Prompt 超过 100K Token 时，Claude Haiku 5.5 按 5 倍费率计费）。
PRICING = {
    "gpt-6-sol": {"input": 2.00, "output": 10.00},
    "gpt-6-luna": {"input": 0.10, "output": 0.50},
    "claude-sonnet-5-5": {"input": 2.00, "output": 10.00},
    "claude-haiku-5-5": {"input": 0.10, "output": 0.50},
}

def calculate_cost(input_tokens: int, output_tokens: int, model: str) -> float:
    """Token 数量应取自响应的 usage 字段（输出包含推理 Token），
    而不应使用其他分词器重新分词估算。"""
    rates = PRICING[model]
    return (
        (input_tokens / 1_000_000) * rates["input"] +
        (output_tokens / 1_000_000) * rates["output"]
    )
```

---

## 常见分词问题 <a id="common-tokenization-issues"></a>

### 问题 1：Token 边界错位

**问题**：字符级文本操作可能与 Token 边界不对齐。

```python
text = "Hello world"
# Token 序列：["Hello", " world"]  # 注意：空格属于第二个 Token 的一部分

# 在第 6 个字符处截断（"Hello "）会破坏一个完整的 Token
```

**解决方案**：在管理上下文时，务必按 Token 边界进行截断。

### 问题 2：分词结果不一致

**问题**：同一段文本会因上下文环境不同而被切分为不同的 Token。

```python
# GPT 分词器示例
"New York"     # 可能是 ["New", " York"]
"NewYork"      # 可能是 ["New", "York"]
" New York"    # 可能是 [" New", " York"]
```

**影响**：Token 计数会受前后文本影响而变化。请始终对完整上下文进行分词。

### 问题 3：代码与结构化数据

**问题**：代码与 JSON 的分词效率通常较低。

```python
# Python 代码往往切分得非常零碎
"def calculate_average(numbers):"
# 会被切分成大量 Token：["def", " calculate", "_", "average", "(", "numbers", "):", ...]

# JSON 键名会被逐个拆分
'{"firstName": "John"}'
# 结构化符号也会消耗大量 Token
```

**缓解措施**：
- 部分模型配备了针对代码优化的分词器
- 发送前可考虑对 JSON 进行压缩（如去除多余缩进与空格）
- 在可用时尽量使用结构化输出模式

### 问题 4：空白字符处理

**问题**：不同分词器对空白字符的处理方式各异。

```python
# 前导空格常常会成为独立 Token
" Hello"  # 可能是 [" ", "Hello"] 或 [" Hello"]

# 多个连续空格可能被合并，也可能保持分离
"Hello  world"  # 具体行为因分词器而异
```

**最佳实践**：在分词前先对空白字符进行规范化处理。

---

## 实用分词模式 <a id="practical-tokenization-patterns"></a>

### 模式 1：上下文窗口（Context Window）管理

```python
def fit_to_context(
    system_prompt: str,
    user_message: str,
    history: list[str],
    max_tokens: int = 8000,
    reserve_for_output: int = 2000
) -> str:
    # 使用目标模型的分词器；o200k_base 仅适用于 OpenAI 模型
    encoding = tiktoken.get_encoding("o200k_base")
    
    available = max_tokens - reserve_for_output
    
    # 始终保留系统 Prompt
    tokens_used = len(encoding.encode(system_prompt))
    available -= tokens_used
    
    # 始终保留用户当前消息
    tokens_used = len(encoding.encode(user_message))
    available -= tokens_used
    
    # 从最近的历史消息开始添加，必要时丢弃最旧的消息
    included_history = []
    for msg in reversed(history):
        msg_tokens = len(encoding.encode(msg))
        if msg_tokens <= available:
            included_history.insert(0, msg)
            available -= msg_tokens
        else:
            break
    
    return format_prompt(system_prompt, included_history, user_message)
```

### 模式 2：按 Token 边界分块（Chunking）

```python
def chunk_at_token_boundaries(
    text: str,
    chunk_size: int = 500,
    overlap: int = 50
) -> list[str]:
    encoding = tiktoken.get_encoding("o200k_base")
    tokens = encoding.encode(text)
    
    chunks = []
    start = 0
    while start < len(tokens):
        end = min(start + chunk_size, len(tokens))
        chunk_tokens = tokens[start:end]
        chunk_text = encoding.decode(chunk_tokens)
        chunks.append(chunk_text)
        start = end - overlap
    
    return chunks
```

### 模式 3：Token 预算分配

```python
class TokenBudget:
    def __init__(self, total: int):
        self.total = total
        self.allocated = {}
    
    def allocate(self, component: str, tokens: int) -> bool:
        used = sum(self.allocated.values())
        if used + tokens > self.total:
            return False
        self.allocated[component] = tokens
        return True
    
    def remaining(self) -> int:
        return self.total - sum(self.allocated.values())

# 使用示例
budget = TokenBudget(total=8000)
budget.allocate("system_prompt", 500)
budget.allocate("retrieved_context", 2000)
budget.allocate("user_message", 200)
budget.allocate("output_reserve", 2000)
# 剩余：3300 个 Token 用于对话历史
```

---

## 面试问题 <a id="interview-questions"></a>

### 问：为什么 LLM 在简单的字符计数任务上表现不佳？

**高分回答：**
分词会将文本转换为子词单元，而非单个字符。当被问到“strawberry 中有几个 'r'？”时，模型看到的可能是 `["str", "aw", "berry"]` 这样的 Token，而不是一个个独立的字母。

模型必须对自己并未直接观察到的 Token 内部结构进行推理。这需要模型记住或推导出各个 Token 的字符组成——这是一种并不总是可靠的涌现能力。

解决思路是在 Prompt 中引导模型先逐个字母拼写出单词，然后再进行计数。这会迫使模型生成字符级 Token。

### 问：如何为成本规划估算 Token 数量？

**高分回答：**
粗略估算时：对于英文文本，可将单词数乘以 1.3。

精确计数时：应使用对应模型专用的分词器。
- OpenAI：对于内置支持的编码使用 `tiktoken`（`o200k_base` 覆盖 GPT-4o 至 GPT-5.x）；对于 `tiktoken` 未映射的模型，使用 Responses API 的输入 Token 计数端点或 `usage` 字段
- 开源权重模型：使用模型自带的 Hugging Face 分词器
- Claude 与 Gemini：调用服务商提供的 Token 计数端点（其分词器未公开）

重要考量因素：
- 非英语文本消耗更多 Token：在现代 128K-200K 词表下，主流语言约为英文的 1.1-1.5 倍；在旧版分词器或覆盖不足的文字体系中可达 3 倍及以上
- 代码和结构化数据的分词效率较低
- 务必为输出 Token 预留充足预算（通常为输入单价的 3-6 倍，当前大多数前沿模型为 5 倍），其中包括推理 Token——推理 Token 按输出计费，且消耗量随所设推理强度增加
- 需把系统 Prompt、工具定义以及格式控制 Token 一并纳入计算
- 相同文本在不同厂商上的 Token 消耗量不同，因此应比较“完成单个任务的成本”，而不是单纯比较“每 Token 单价”

在进行生产环境成本估算时，我会对真实请求进行抽样，通过 API 的 `usage` 字段测量实际 Token 消耗，并在此基础上预留安全余量。每次迁移模型时我都会重新测量，因为分词器变更（据 Anthropic 说明，Claude 4.7 及后续版本对相同文本的计数比早期 Claude 模型大约多 30%）或默认推理强度的变化，都会在单价不变的情况下改变实际账单。

### 问：在模型之间切换分词器会发生什么？

**高分回答：**
每个模型家族都有自己专属的分词器，不同模型之间的 Token 不能复用，原因如下：

1. **词表不同**：相同的 Token ID 在不同词表中对应不同的字符串
2. **合并规则不同**：同一段文本的切分方式不同
3. **特殊 Token 不同**：对话格式与控制标记存在差异

实际影响：
- 进行 Token 计数时务必使用对应模型的正确分词器
- 缓存的 Embedding 与特定模型强绑定，无法跨模型复用
- Prompt 模板需要根据具体模型进行适配调整
- 微调后的模型会继承其基座模型的分词器

### 问：如何为 RAG 分块（Chunking）处理分词？

**高分回答：**
核心考量如下：

1. **按 Token 边界分块**：在 Token 中间截断会导致解码后出现乱码或文本损坏
2. **计入模板 Token 开销**：系统 Prompt 和格式化标记都会占用 Token 额度
3. **预留足够空间**：检索到的文本块加上用户问题必须能完整放入上下文窗口

实现方案：
```python
# 计算可用于文本块的剩余 Token 额度
available = max_context - system_prompt_tokens - question_tokens - output_reserve

# 按 Token 边界进行带重叠（overlap）的分块
chunks = chunk_at_token_boundaries(document, chunk_size=500, overlap=50)

# 依次选取文本块，直到达到预算上限
selected = []
tokens_used = 0
for chunk in ranked_chunks:
    chunk_tokens = count_tokens(chunk)
    if tokens_used + chunk_tokens <= available:
        selected.append(chunk)
        tokens_used += chunk_tokens
```

---

## 参考文献

- Sennrich 等人，"Neural Machine Translation of Rare Words with Subword Units"（BPE，2016）
- Wu 等人，"Google's Neural Machine Translation System"（WordPiece，2016）
- Kudo 与 Richardson，"SentencePiece: A simple and language independent subword tokenizer"（2018）
- OpenAI tiktoken 库：https://github.com/openai/tiktoken
- Anthropic Token 计数文档：https://platform.claude.com/docs/en/build-with-claude/token-counting
- HuggingFace tokenizers 库：https://github.com/huggingface/tokenizers

---

*上一节：[LLM 内部原理](01-llm-internals.md) | 下一节：[注意力机制](03-attention-mechanisms.md)*
