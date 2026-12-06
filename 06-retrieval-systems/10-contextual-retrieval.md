# 上下文检索（Contextual Retrieval）

上下文检索（Contextual Retrieval）是一种数据摄取阶段（ingestion-time）的技术，用于解决 RAG 失败的首要原因：**文本块（Chunk）在与源文档分离后失去语义**。该技术由 Anthropic 于 2024 年末率先提出，如今已成为高精度检索的生产级标准。Anthropic 的实测数据显示，结合上下文嵌入（Contextual Embeddings）与上下文 BM25（Contextual BM25）可将 Top-20 检索失败率降低 49%，在此基础上叠加重排序（Reranking）后失败率降幅可达 67%。

## 目录

- [问题根源：上下文稀释](#the-problem-context-dilution)
- [上下文检索的工作原理](#how-contextual-retrieval-works)
- [上下文嵌入](#contextual-embeddings)
- [上下文 BM25](#contextual-bm25)
- [完整流水线：混合检索 + 重排序](#the-full-pipeline-hybrid--reranking)
- [实现模式](#implementation-patterns)
- [成本考量](#cost-considerations)
- [上下文检索与其他方案的对比](#contextual-retrieval-vs-other-approaches)
- [生产级架构](#production-architecture)
- [面试高频问题](#interview-questions)
- [参考文献](#references)

---

## 问题根源：上下文稀释 <a id="the-problem-context-dilution"></a>

当我们为 RAG 对文档进行分块（Chunking）时，单个文本块会丢失赋予其含义的上下文信息，这就是上下文稀释（Context Dilution）。

**上下文稀释示例：**

```
原始文档：《Acme Corp 2025 年 Q3 财务报告》
  第 4 节：产品定价

  "标准版方案费用为 $200/月。企业版方案包含 SSO 与审计日志，
   费用为 $800/月。"

-------- 分块之后 --------

文本块 17："它每月费用为 $200。"
文本块 18："企业版方案包含 SSO 与审计日志，
           费用为 $800/月。"
```

**文本块 17 存在的问题**：当用户搜索“Acme 标准版方案多少钱？”时，很可能会漏掉这个文本块，因为它完全没有提及“Acme”、“标准版”或“方案”。“它每月费用为 $200。”的 Embedding 在语义空间上与查询相距甚远。

**核心洞察**：Anthropic 的研究表明，传统分块方式会导致 Top-20 检索结果出现 **5.7% 的检索失败率**。这意味着即便相关信息确实存在于知识库中，大约每 18 次查询仍有 1 次无法检索到正确内容。

---

## 上下文检索的工作原理 <a id="how-contextual-retrieval-works"></a>

其核心思想非常简单：**在对文本块进行向量化（Embedding）之前，先在前面拼接一段简短的上下文说明，解释该文本块在整篇文档中所处的语境与主题**。

```
┌────────────────────────────────────────────────────────┐
│                       传统分块                          │
│                                                        │
│  文档 ──► 切分 ──► 文本块 ──► Embedding ──► 向量数据库   │
│                                                        │
└────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────┐
│                         上下文检索                                    │
│                                                                      │
│  文档 ──► 切分 ──► 文本块 ───────┐                                    │
│                                 ├──► 上下文生成 ──►                   │
│  完整文档 ──────────────────────┘  (每个文本块调用一次 LLM)            │
│                                                                      │
│  ──► 含上下文的文本块 ──► Embedding ──► 向量数据库                     │
│                                       + BM25 索引                    │
└──────────────────────────────────────────────────────────────────────┘
```

**上下文生成步骤（Contextualization）** 会使用如下 Prompt 将完整文档和单个文本块一起发送给 LLM：

```
<document>
{{WHOLE_DOCUMENT}}
</document>

以下是我们希望置于整篇文档语境中的文本块：
<chunk>
{{CHUNK_CONTENT}}
</chunk>

请给出一段简明扼要的上下文说明，将该文本块置于整篇文档的语境中，
以提升该文本块的检索效果。请仅输出这段简明上下文，不要包含其他任何内容。
```

**文本块 17 的处理结果**：

```
处理前："它每月费用为 $200。"

处理后："该文本块出自《Acme Corp 2025 年 Q3 财务报告》第 4 节“产品定价”，
        描述了标准版方案的费用。
        它每月费用为 $200。"
```

现在，该文本块的 Embedding 已经包含了“Acme”、“标准版方案”以及“产品定价”——这些正是用户在查询时会自然使用的关键词。

---

## 上下文嵌入 <a id="contextual-embeddings"></a>

上下文嵌入（Contextual Embeddings）是第一项子技术：对补充了上下文的文本块（而非原始文本块）生成 Embedding。

### 如何提升检索效果

| 场景 | 原始文本块 Embedding | 上下文嵌入 |
|------|--------------------|-----------|
| 用户询问“Acme 定价” | 漏掉“它每月费用为 $200” | 匹配“Acme……标准版方案……费用为 $200” |
| 用户询问“SSO 功能” | 匹配“SSO 与审计日志” | 附带“企业版方案”上下文，匹配更精准 |
| 用户询问“Q3 财务情况” | 无法匹配（未提及 Q3） | 通过前置的“2025 年 Q3 财务报告”成功匹配 |

**性能表现**：仅使用上下文嵌入即可将 Top-20 检索失败率从 **5.7% 降至 3.7%**，检索失败率**降低 35%**。

### 向量空间偏移

```
                    ▲ 维度 2
                    │
                    │    ● "Acme 定价"（查询）
                    │         \
                    │          \  距离更近（含上下文）
                    │           \
                    │            ● 补充上下文后的文本块
                    │
                    │                          ● 原始文本块 "它每月费用为 $200"
                    │                            （距离查询很远）
                    │
                    └─────────────────────────────► 维度 1
```

---

## 上下文 BM25 <a id="contextual-bm25"></a>

第二项子技术将同样的上下文生成方法应用于 **BM25 关键词索引**，即在增强后的文本块上构建 BM25 索引。

### 为什么 BM25 依然重要

稠密向量（Dense Embeddings）擅长语义相似度匹配，但在以下场景往往表现不佳：
- **精确词条**：产品 ID、版本号、首字母缩略词
- **生僻 Token**：Embedding 模型表征不足的领域专属术语
- **专有名词**：公司名称、人名、地名

**示例**：如果用户搜索“Widget-X 定价”，在原始文本块“它每月费用为 $200。”上执行 BM25 检索将得到零匹配，因为原文根本没有出现“Widget-X”。而使用上下文 BM25 后，前置的上下文中包含了关键词“Widget-X”，从而能够命中 BM25 检索。

### 性能提升（累计效果）

| 配置方案 | 失败率 | 相比基线的降幅 |
|---------|-------|--------------|
| 传统 Embedding（基线） | 5.7% | -- |
| 仅上下文嵌入 | 3.7% | 35% |
| 上下文嵌入 + 上下文 BM25 | 2.9% | **49%** |
| 上下文嵌入 + 上下文 BM25 + 重排序（Reranking） | 1.9% | **67%** |

**核心结论**：上下文嵌入 + 上下文 BM25 的组合，是你能对 RAG 流水线做出的最高杠杆单点改进。在此基础上再叠加重排器（Reranker），可将失败率降幅推高至 67%。

---

## 完整流水线：混合检索 + 重排序 <a id="the-full-pipeline-hybrid--reranking"></a>

生产级上下文检索流水线包含四个阶段：

```
┌─────────────────────────────────────────────────────────────────┐
│                         数据摄取流水线                           │
│                                                                 │
│  1. 文档分块（递归切分，300-500 Tokens）                          │
│  2. 遍历每个文本块：                                             │
│     a. 将 (full_doc + chunk) 发送给 LLM                          │
│     b. 获取上下文描述文本（50-100 Tokens）                        │
│     c. 将上下文拼接到文本块前面                                   │
│  3. 对含上下文的文本块生成 Embedding ──► 向量数据库               │
│  4. 对含上下文的文本块建立索引 ──► BM25 索引                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                         查询检索流水线                           │
│                                                                 │
│  用户查询                                                        │
│      │                                                          │
│      ├──► 向量检索 (Top 50) ───┐                                 │
│      │                        ├──► RRF 融合 (Top 25)            │
│      └──► BM25 检索 (Top 50) ──┘         │                       │
│                                         ▼                       │
│                                  Reranker (Top 5)               │
│                                         │                       │
│                                         ▼                       │
│                                     LLM 生成                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 使用倒数排序融合（RRF）合并结果

此处沿用标准混合检索（Hybrid Search）中的倒数排序融合（Reciprocal Rank Fusion，RRF）技术：

```
RRF_Score(doc) = sum( 1 / (k + rank_in_list) )
                 针对 doc 出现的每一个检索结果列表求和

k = 60（标准平滑常数）
```

---

## 实现模式 <a id="implementation-patterns"></a>

### 模式 1：基础上下文检索（Python）

```python
import anthropic
from typing import List

client = anthropic.Anthropic()

CONTEXT_PROMPT = """<document>
{document}
</document>

Here is the chunk we want to situate within the whole document:
<chunk>
{chunk}
</chunk>

Please give a short succinct context to situate this chunk
within the overall document for the purposes of improving
search retrieval of the chunk. Answer only with the succinct
context and nothing else."""


def contextualize_chunk(
    full_document: str,
    chunk: str,
    model: str = "claude-haiku-5-5"  # 使用小模型：上下文文本简短且注重事实性
) -> str:
    """为单个文本块生成上下文说明。"""
    response = client.messages.create(
        model=model,
        max_tokens=200,
        messages=[{
            "role": "user",
            "content": CONTEXT_PROMPT.format(
                document=full_document,
                chunk=chunk
            )
        }]
    )
    # 读取 text 内容块，而不是直接取 content[0]：对于默认开启思考模式的模型
    # （Haiku 5.5、Sonnet 5.5、Opus 5.5），thinking 块可能会排在第一位。
    context = next(b.text for b in response.content if b.type == "text")
    return f"{context}\n\n{chunk}"


def process_document(document: str, chunks: List[str]) -> List[str]:
    """为文档中的所有文本块补充上下文。"""
    contextualized = []
    for chunk in chunks:
        ctx_chunk = contextualize_chunk(document, chunk)
        contextualized.append(ctx_chunk)
    return contextualized
```

### 模式 2：基于提示词缓存的成本优化

最大的成本驱动因素在于处理每个文本块时都要重复发送整篇文档。**提示词缓存（Prompt Caching）** 可以解决这一问题：

```python
def contextualize_with_caching(
    full_document: str,
    chunks: List[str],
    model: str = "claude-haiku-5-5"
) -> List[str]:
    """
    使用提示词缓存，使完整文档在所有文本块的处理过程中
    仅被处理一次。
    """
    results = []

    for chunk in chunks:
        response = client.messages.create(
            model=model,
            max_tokens=200,
            messages=[{
                "role": "user",
                "content": [
                    {
                        "type": "text",
                        "text": f"<document>\n{full_document}\n</document>",
                        "cache_control": {"type": "ephemeral"}
                    },
                    {
                        "type": "text",
                        "text": (
                            f"<chunk>\n{chunk}\n</chunk>\n\n"
                            "Please give a short succinct context to "
                            "situate this chunk within the overall "
                            "document for the purposes of improving "
                            "search retrieval of the chunk. Answer "
                            "only with the succinct context and "
                            "nothing else."
                        )
                    }
                ]
            }]
        )
        context = next(b.text for b in response.content if b.type == "text")
        results.append(f"{context}\n\n{chunk}")

    return results
```

**提示词缓存的成本影响**：对于一篇切分为 30 个文本块的 10,000-Token 文档，提示词缓存可将文档输入成本降低约 **85%**：只需按输入单价的 1.25 倍支付一次缓存写入（cache write），随后 29 次读取仅需 0.1 倍单价，而不必支付 30 次全价输入费用。

以下几类运维陷阱会抵消这笔成本节省：
- **交错调度与冷启动扇出（Interleaving and cold fan-out）**：默认缓存 TTL 为 5 分钟。必须将同一篇文档的所有文本块安排在该时间窗口内完成处理；如果队列将同一文档的文本块分散在数小时内执行，每次调用都会变成缓存写入。此外，应当先单独发送第一个请求，待其返回后再扇出其余并发请求：如果首批请求同时并发发出，它们会全部缓存未命中并全部支付缓存写入费用。
- **短文档无法命中缓存**：最小可缓存前缀长度取决于具体模型：Claude Haiku 5.5、Sonnet 5.5、Opus 5.5 和 Fable 5.1 为 512 Tokens，而 Claude Haiku 4.5 则高达 4,096 Tokens。在 Haiku 4.5 上，一篇 3,000-Token 的文档会静默跳过缓存而永远无法命中；务必检查 `usage.cache_read_input_tokens`，不要想当然地以为缓存已生效。
- **Haiku 5.5 上的长文档阶梯计价**：其 $0.10/$0.50 的单价仅在包含缓存文档在内的整个 Prompt 总长度不超过 100K Tokens 时生效。一旦超过该阈值，整次请求将按 $0.50/$2.50 计费，导致一份 150K-Token 合同的每一次文本块调用都按 5 倍价格结算。对于超长文档，应将其拆分为不超过该阈值的章节，或提前按高价档位做预算（即使如此，仍只有 Haiku 4.5 公开价的一半）。
- **已退役的模型 ID**：带日期后缀的模型 ID 会定期退役：`claude-sonnet-4-20250514` 已于 2026 年 6 月 15 日从 Claude API 下线，所有硬编码该 ID 的流水线都会中断。应将模型 ID 放在配置文件而非代码中，并将其与每条生成的上下文字符串一同存储。

### 模式 3：上下文切分标题（轻量级替代方案）

如果基于 LLM 的上下文生成成本过高，可以使用**上下文切分标题（Contextual Chunk Headers，CCH）**作为确定性的替代方案：

```python
def add_chunk_headers(
    document_title: str,
    section_hierarchy: List[str],
    chunk: str
) -> str:
    """
    在文本块前拼接文档和章节元数据。
    无需调用 LLM：纯结构化处理。
    """
    header_parts = [f"Document: {document_title}"]

    for i, section in enumerate(section_hierarchy):
        prefix = "  " * i
        header_parts.append(f"{prefix}Section: {section}")

    header = "\n".join(header_parts)
    return f"{header}\n\n{chunk}"


# 使用示例：
contextualized = add_chunk_headers(
    document_title="Acme Corp Q3 2025 Financial Report",
    section_hierarchy=["Finance", "Product Pricing", "Standard Plan"],
    chunk="It costs $200/month."
)

# 输出结果：
# Document: Acme Corp Q3 2025 Financial Report
#   Section: Finance
#     Section: Product Pricing
#       Section: Standard Plan
#
# It costs $200/month.
```

**何时使用 CCH 与 LLM 上下文生成：**

| 维度 | 切分标题（CCH） | LLM 上下文生成 |
|------|----------------|---------------|
| **成本** | 免费（无 LLM 调用） | 开启缓存后，每 100 万文档 Tokens 约 $0.50（GPT-6 Luna 或 Claude Haiku 5.5，未计入推理 Tokens）至 $5（Claude Haiku 4.5） |
| **质量** | 对结构化文档效果良好 | 对各类文档均表现优异 |
| **速度** | 瞬时完成 | 每次调用 0.5-2 秒；吞吐量依赖并发度 |
| **最适用场景** | 带有清晰标题层级的 Markdown、HTML、PDF | 非结构化文本、法律文档、医疗文档 |

---

## 成本考量 <a id="cost-considerations"></a>

### 上下文生成成本

假设一个知识库包含 10,000 个文本块（每块 400 Tokens），来自 500 篇 8,000-Token 的文档；在开启文档缓存、每次调用约 500 个未缓存 Prompt Tokens 与 75 个输出 Tokens 的条件下，按 2026 年 11 月 2 日的公开报价计算：

| 方案 | 每 100 万 Tokens 价格（输入 / 缓存读取 / 输出） | 单块成本 | 总成本 | 备注 |
|------|----------------------------------------------|---------|--------|------|
| **GPT-6 Luna** | $0.10 / $0.01 / $0.50 | ~$0.0002 | ~$2 | OpenAI 自动缓存；30 分钟缓存写入为 1.25 倍，12 小时缓存选项为 2.5 倍 |
| **Claude Haiku 5.5** | $0.10 / $0.01 / $0.50（Prompt 上限 100K Tokens） | ~$0.0002 | ~$2-3 + 推理开销 | 默认开启自适应思考（默认力度 `medium`），建议设为低力度；其分词器对同一文本统计的 Token 数比 Haiku 4.5 多约 30%（即接近 $3 的上限）；最小可缓存前缀为 512 Tokens |
| **Claude Haiku 4.5** | $1 / $0.10 / $5 | ~$0.002 | ~$21 | 默认不开启思考模式；最小可缓存前缀为 4,096 Tokens |
| **Claude Sonnet 5.5** | $2 / $0.10 / $10 | ~$0.003 | ~$36 + 推理开销 | 默认开启思考模式；此任务应传入 `thinking: {type: "between_tools"}` 或设为低力度 |
| **Claude Opus 5.5** | $4 / $0.20 / $20 | ~$0.007 | ~$70 + 推理开销 | 无法关闭思考模式；用于此任务属于大材小用 |
| **voyage-context-4**（无需 LLM 调用） | $0.12（Embedding 价格） | ~$0.00005 | ~$0.50 | 直接替代 Embedding 步骤；仅提升稠密向量检索效果（见下文） |

**最佳实践**：使用小模型进行上下文生成。由于上下文文本简短且偏向事实陈述，使用旗舰前沿模型只会增加成本，并且在最新的 Claude 模型上还会产生推理 Tokens（默认开启，且在 Opus 5.5 上无法关闭），却不会带来可观的质量提升。请结合提示词缓存使用；对于非实时的大规模历史数据回刷（backfills），可通过 Batch API（Anthropic 和 OpenAI 均提供公开价 5 折优惠）执行。

Claude Haiku 5.5（2026 年 10 月 7 日正式发布 GA）是 Claude 平台上此任务的默认首选：在 100K Tokens 以内的 Prompt 上价格仅为 Haiku 4.5 的十分之一，且公开单价与 GPT-6 Luna 持平。但它并非无缝平替（drop-in swap）：传入 `temperature`、`top_p`、`top_k`、`budget_tokens` 以及 assistant prefill 均会返回 400 错误；分词器变化会改变你原本预算的所有 Token 计数；此外它生成的上下文描述文本也与 Haiku 4.5 有所不同，因此在对语料库重新生成上下文之前，务必先在检索黄金评测集（Golden Set）上重新验证。Haiku 4.5 在 Claude API 上仍处于 Active 状态且暂无弃用公告（Anthropic 会提前至少 60 天通知，因此不会早于约 2027 年 1 月下线），而 Microsoft Foundry 上标注的日期为 2026 年 11 月 15 日。请将上下文生成器视为可替换依赖，并将模型 ID 记录在每一条上下文文本旁边。

### 何时使用上下文检索

**适用场景：**
- 语料库包含大量碎片化文档，文本块脱离上下文后就会丧失语义
- 业务中存在大量特定领域术语，常规 Embedding 模型难以准确表征
- 当前检索失败率超过 3-5%
- 团队能够承受一次性的摄取阶段处理成本

**可跳过场景：**
- 文本块本身已经语义自洽（例如 FAQ 问答对、商品卡片描述）
- 语料库体量极小（< 100 个文本块）；此时直接使用长上下文（Long Context）即可
- 系统要求实时摄取（每篇文档 < 1 秒）且无法进行批处理

---

## 上下文检索与其他方案的对比 <a id="contextual-retrieval-vs-other-approaches"></a>

| 方案 | 工作原理 | 检索效果提升 | 成本 | 复杂度 |
|------|---------|-------------|------|--------|
| **朴素分块（Naive Chunking）** | 固定大小切分，直接对原文做 Embedding | 基线水平 | 无 | 低 |
| **切分标题（CCH）** | 前置拼接文档/章节标题 | 10-20% | 无 | 低 |
| **上下文检索（Contextual Retrieval）** | 为每个文本块用 LLM 生成上下文 | 35-49% | 每 1 万个文本块约 $2-45（小模型至中等模型） | 中 |
| **上下文检索 + 重排序** | 上述方案 + 交叉编码器（Cross-Encoder）重排 | 67% | 上述费用 + 每次查询的重排费用 | 中高 |
| **上下文文本块嵌入（Contextual chunk embeddings）** | Embedding 模型读取整篇文档，为每个块输出一个向量 | 仅作用于稠密检索侧；未在 Anthropic 基准测试中实测 | 每 1 万个文本块约 $0.50 | 低 |
| **HyDE** | 在查询阶段生成假设文档（Hypothetical Document） | 20-40% | 每次查询均产生 LLM 成本 | 中 |
| **父子分块（Parent-Child Chunking）** | 对子块建立索引，检索时返回父块 | 15-30% | 无 | 中 |

**核心区别**：上下文检索是一种**摄取阶段（ingestion-time）**技术（一次性付费），而 HyDE 是一种**查询阶段（query-time）**技术（按次查询付费）。对于高并发查询系统，上下文检索的成本分摊效果要好得多。

### 上下文检索 vs. 延迟分块（Late Chunking）

**延迟分块（Late Chunking）**（Jina，2024）是一种相关但机制不同的方法：

```
上下文检索：
  文本块 ──► LLM 补充上下文 ──► 对增强后的文本块做 Embedding

延迟分块：
  完整文档 ──► 长上下文 Embedding 模型 ──► Token 级向量
  ──► 再对 Token 级向量进行分块池化（保留上下文语义）
```

延迟分块需要长上下文 Embedding 模型（例如 Jina v3），完全无需调用 LLM。它通过 Embedding 模型自身的注意力机制（Attention）保留上下文，而非显式地在文本前拼接说明。其代价是延迟分块仅能提升稠密检索效果，无法帮助 BM25 关键词检索。

### 上下文切分块嵌入模型（Contextualized Chunk Embedding Models）

同样的核心思路如今也已作为托管 Embedding API 推出，相较于使用 Claude 进行上下文生成，可将上表中的摄取成本降低一到两个数量级：

- **voyage-context-4**（Voyage AI，2026 年 6 月 29 日 GA）：为每个文本块输出一个编码了完整文档上下文的向量，内置自动分块（`enable_auto_chunking=True`）、原生重叠分块，并能透明处理超过其 32K-Token 窗口的长文档。价格为每 100 万 Tokens $0.12，低于 voyage-context-3 的 $0.18。Voyage 报告称在 39 个数据集上相比 context-3 取得了块级 2.08%、文档级 1.4% 的指标提升（厂商自测数据）。该模型也通过 MongoDB Atlas 提供服务。
- **pplx-embed-v2-context**（Perplexity，发布于 Hugging Face，含 9B 与 0.6B 参数版本，MIT 协议，技术报告发布于 2026 年 10 月 28 日）：对同一文档的所有文本块进行联合编码，且两个尺寸共享 1024 维向量空间，因此支持用 9B 构建索引、用 0.6B 执行查询。它取代了 9 月 25 日发布的预览版（2,048 维、支持 Matryoshka 截断至 1,024 维、原生 int8），该预览版模型卡片明确指出其向量不得与后续版本混用，因此基于预览版构建的索引需要重新生成 Embedding。

| 对比维度 | LLM 上下文生成 | 上下文文本块嵌入模型 |
|---------|---------------|---------------------|
| **摄取成本（1 万个文本块）** | 约 $2-45 + Embedding 费用 | 约 $0.50，直接替代传统 Embedding |
| **是否有助于 BM25** | 是（上下文文本会被纳入 BM25 索引） | 否 |
| **可调试性** | 强，可直接阅读生成的上下文文本 | 弱，上下文隐含在向量内部 |
| **厂商锁定风险** | 上下文文本在更换 Embedding 模型后依然可用 | 索引绑定单一厂商模型；切换模型需全量重建向量 |
| **文档局部更新** | 仅需为变更的文本块重新生成上下文 | 需对整篇文档重新生成 Embedding |

**2026 年的合理默认选型**：稠密检索侧采用上下文文本块嵌入模型，BM25 侧采用确定性的切分标题（CCH），仅对两者依然检索失败的特定文档类别启用 LLM 上下文生成（付费前先在黄金评测集上实测验证）。

---

## 生产级架构 <a id="production-architecture"></a>

### 参考架构：大规模上下文 RAG

```
┌─────────────────────────────────────────────────────────────────────────┐
│                             数据摄取服务                                 │
│                                                                         │
│  文档存储 ──► 分块器 (Chunker) ──► 上下文生成队列                        │
│                  │                      │                               │
│                  │                 ┌────┴────┐                          │
│                  │                 │ Workers │（N 个并发 LLM 调用）      │
│                  │                 │ + Cache │                          │
│                  │                 └────┬────┘                          │
│                  ▼                      ▼                               │
│              原始文本块            含上下文的文本块                       │
│                  │                      │                               │
│                  │                 ┌────┴────┐                          │
│                  │                 │ Embed + │                          │
│                  │                 │ BM25    │                          │
│                  │                 └────┬────┘                          │
│                  ▼                      ▼                               │
│             元数据数据库       向量数据库 + BM25 索引                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                             查询检索服务                                 │
│                                                                         │
│  查询 ──► [向量检索] + [BM25 检索]                                       │
│               │            │                                            │
│               └──── RRF ───┘                                            │
│                      │                                                  │
│                  Top 25 文本块                                           │
│                      │                                                  │
│             Reranker（Cohere Rerank 5、Voyage rerank-3                   │
│             或自托管交叉编码器）                                         │
│                      │                                                  │
│                  Top 5 文本块                                            │
│                      │                                                  │
│                  LLM 生成                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 扩展性考量

| 关注点 | 解决方案 |
|-------|---------|
| **摄取吞吐量** | 使用异步 Worker 并发调用 LLM（50-100 并发度） |
| **文档更新** | 仅对发生变更的文本块重新生成上下文；将原始文本与上下文分开存储 |
| **大规模成本控制** | 小模型 + 提示词缓存，并将同一文档的文本块集中调度；历史回刷使用 Batch API；或直接采用上下文嵌入模型 |
| **质量监控** | 抽样 1% 的文本块进行上下文质量人工评估 |
| **索引一致性** | 按文档粒度原子化更新向量数据库与 BM25 索引 |
| **模型迭代与退役** | 将上下文生成器的模型 ID 与 Prompt 版本号随每条上下文文本一同存储。当旧模型退役时，已有上下文文本依然有效；在同一索引中混用新旧风格前，先对继任模型的输出进行抽样评估 |

---

## 面试高频问题 <a id="interview-questions"></a>

### Q：请解释 Anthropic 的上下文检索（Contextual Retrieval）。什么时候应该使用它，什么时候可以跳过？

**高分回答：**
上下文检索用于解决 RAG 中的“上下文稀释（Context Dilution）”问题。当文档被切分成块后，单个文本块会脱离原有的上下文语境：比如一个文本块仅写着“它花费 $200”，如果不知道“它”指代什么，这段信息就毫无用处。该技术在数据摄取阶段利用 LLM 为每个文本块生成一段简短的上下文描述（50-100 Tokens），阐明该文本块在整篇文档中的背景与主题，并在生成 Embedding 和建立 BM25 索引之前将该上下文拼接到文本块头部。

核心效果数据如下：仅使用上下文嵌入可将检索失败率降低 35%；叠加上下文 BM25 可将失败率降低 49%；再引入重排器（Reranker）后，失败率降幅可达 67%。

当文本块在孤立状态下经常丢失语义时（例如法律合同、财务报告、技术手册），我会采用上下文检索；而当文本块本身已经高度自洽（如 FAQ、商品卡片），或者语料库规模小到可以直接使用长上下文 RAG 时，则会跳过该方案。

### Q：一个包含 50,000 篇文档的知识库需要上线上下文检索，你如何控制数据摄取阶段的成本？

**高分回答：**
可以通过以下四项策略进行成本治理：
1. **模型选型**：选用小巧且快速的模型（如 Claude Haiku 5.5 或 GPT-6 Luna 级别模型，两者单价均为 $0.10 / $0.50）来生成上下文。因为输出的是简短的事实性描述而非创意写作，前沿大模型只会徒增成本而不会带来质量增益；并且最新的 Claude Opus 和 Sonnet 模型会默认产生无法完全关闭的推理 Tokens；即便在 Haiku 5.5 上也应将思考力度设为 low。同时要控制文档长度在 Haiku 5.5 的 100K-Token 价格分界线以下，超长文档则进行拆分。
2. **提示词缓存（Prompt Caching）**：对同一文档的所有文本块上下文生成请求缓存整篇文档原文，并将同一文档的文本块集中调度，确保它们全部落在缓存 TTL 窗口内。对于包含 30 个文本块的 10,000-Token 文档，这能将文档输入成本降低约 85%。
3. **分层处理策略（Tiered approach）**：并非所有文档都需要调用 LLM 生成上下文。对于结构清晰的文档（Markdown、带标题层级的 HTML），可以直接使用免费的确定性上下文切分标题（CCH，拼接文档标题 + 章节层级），仅将 LLM 上下文生成保留给非结构化或语义模糊的文档。
4. **将上下文能力下沉至 Embedding 模型**：采用诸如 `voyage-context-4`（每 100 万 Tokens $0.12）的上下文文本块嵌入模型，无需逐块调用 LLM 即可产出感知全文语境的向量。以 50,000 篇约 8,000 Tokens 的文档（总计 4 亿 Tokens）为例，该方案成本约为 $50，而基于 Haiku 5.5 或 Luna 配合缓存的方案约为 $200 到 $300（Haiku 4.5 约为 $2,000）。如今两者价格差距已经缩小，因此核心决策依据更多取决于黄金评测集上的实际检索质量而非单纯价格。需要注意的是，该方案仅作用于稠密检索侧，因此我会配合切分标题（CCH）来服务 BM25 检索，并只对在黄金评测集上依然失败的文档保留 LLM 上下文生成。

### Q：在提升检索质量方面，上下文检索与 HyDE 相比有何异同？

**高分回答：**
两者分别从同一问题的不同侧入手。上下文检索是在**摄取阶段对文档**进行语义增强（一次性付费），而 HyDE 是在**检索阶段对查询**进行语义增强（按次查询付费）。对于一个拥有 50,000 个文本块、每天处理 10,000 次查询的系统而言，上下文检索的成本显著更低，因为摄取成本可以被海量查询充分摊薄。此外，HyDE 还存在幻觉风险——模型生成的假设文档可能会把检索带偏，从而召回错误数据。在生产实践中，效果最强的系统往往将两者结合使用：用上下文检索完成摄取侧增强，再用 HyDE（或多查询扩展）辅助处理复杂查询。

---

## 参考文献 <a id="references"></a>
- Anthropic. "Contextual Retrieval" (September 2024)
- Jina AI. "Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models" (2024)
- Voyage AI. "voyage-context-3: Contextualized Chunk Embeddings" (2025)
- Voyage AI. "voyage-context-4" (June 2026)
- Perplexity. "pplx-embed-v2-context-9b" 模型卡片 (Hugging Face, October 2026) 及技术报告 (arXiv 2610.38854, October 28, 2026)
- NirDiamant. "RAG Techniques: Contextual Chunk Headers" (GitHub, 2024)

---

*上一篇：[高级检索模式](09-advanced-retrieval-patterns.md) | 下一篇：[延迟交互与 ColBERT](11-late-interaction-colbert.md)*
