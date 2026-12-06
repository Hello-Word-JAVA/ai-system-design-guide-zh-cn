# 语义缓存（Semantic Caching）

缓存已经从精确字符串匹配演进到了**语义匹配（Semantic Matching）**。语义缓存会复用“等价”查询的补全结果，在命中时将延迟从秒级降至毫秒级。成本节省完全取决于流量的重复程度：FAQ 式的客服流量可以实现大幅降本，而开放式的 Agent 任务则很少重复。它也不同于提供商提示词缓存（Provider Prompt Caching），后者是对重复的*输入*提供折扣，而不是直接跳过模型调用。

## 目录

- [精确缓存 vs. 语义缓存](#exact-cache-vs-semantic-cache)
- [语义缓存 vs. 提供商提示词缓存](#semantic-cache-vs-provider-prompt-cache)
- [语义匹配流水线](#the-semantic-matching-pipeline)
- [RedisVL 与 GPTCache](#redisvl-and-gptcache)
- [评估：命中率 vs. 语义漂移](#evaluation-hit-rate-vs-semantic-drift)
- [多模态语义缓存](#multimodal-semantic-caching)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 精确缓存 vs. 语义缓存 <a id="exact-cache-vs-semantic-cache"></a>

| 特性 | 精确缓存（Redis/Memcached） | 语义缓存（RedisVL/Qdrant） |
|---|---|---|
| **键（Key）** | 查询字符串的哈希值 | 查询的 Embedding 向量 |
| **匹配方式** | 100% 字符串完全一致 | 余弦相似度（Cosine Similarity）> 阈值 |
| **效率** | 低（轻微的拼写错误就会使缓存失效） | 高（能够理解意图） |
| **风险** | 零 | 语义漂移（Semantic Drift，返回错误答案） |

---

## 语义缓存 vs. 提供商提示词缓存 <a id="semantic-cache-vs-provider-prompt-cache"></a>

这两者解决的是不同层面的问题，并且可以很好地叠加使用：

| | 语义缓存（自建） | 提供商提示词缓存 |
|---|---|---|
| **复用内容** | 整个响应结果 | 重复输入前缀的 KV Cache |
| **节省部分** | 完整的 LLM 调用：包括输入、输出和延迟 | 仅节省输入成本和预填充（Prefill）时间 |
| **折扣力度** | 命中时节省 100% | 大多数模型上缓存读取按输入价格的 0.1 倍计费；在 Claude Opus 5.5、Claude Sonnet 5.5、GPT-6.1 Sol 和 GPT-6.1 Terra 上为 0.05 倍；在 Claude Fable 5.1 上为 0.025 倍 |
| **正确性风险** | 近似匹配可能会返回错误答案 | 无：模型仍会生成全新的回答 |
| **最适用场景** | 答案稳定的重复性问题 | 较长的共享前缀：系统 Prompt、工具定义、参考文档 |

高额的提示词缓存折扣压缩了语义缓存在输入密集型（Input-heavy）工作负载下的应用空间：如果一次请求的大部分成本来自很长的共享前缀，提供商缓存已经能消除 90% 甚至更高的成本，而且没有语义漂移风险。当**输出 Token 成本或延迟**占主导地位时，语义缓存依然胜出，因为只有响应级缓存才能彻底跳过生成阶段。

---

## 语义匹配流水线 <a id="the-semantic-matching-pipeline"></a>

1. **向量化（Embed）**：将传入的查询转换为向量（例如使用 `text-embedding-3-small`）。
2. **检索（Search）**：在缓存中检索最近邻，并按租户和权限范围（Permission Scope）进行过滤。
3. **阈值检查（Threshold Check）**：如果 `distance < 0.05`（非常相似），则返回缓存的结果。
4. **LLM 校验（LLM Verification）**：对于高风险查询，使用一个小型的“校验模型（Verifier Model）”（例如 GPT-6 Luna、Claude Haiku 5.5、Gemini 3.8 Flash）检查缓存中的响应是否真的能回答新查询。
5. **更新（Update）**：如果未命中，则调用 LLM 并将新结果存入向量缓存。

**缓存键必须包含作用域（Scope）。** 无论问题有多相似，基于用户 A 的文档、权限或记忆生成的响应绝不能提供给用户 B。应当按租户对缓存进行分区（如果答案依赖于访问权限，还需按权限集分区），并且除非按单个用户进行分区，否则切勿缓存包含个人数据的响应。

---

## RedisVL 与 GPTCache <a id="redisvl-and-gptcache"></a>

标准技术栈：
- **RedisVL**：直接在 Redis 实例内提供低延迟的向量检索。
- **混合缓存（Hybrid Caching）**：同时使用 Redis 存储元数据（键）和向量载荷（Vector Payloads）。
- **TTL**：语义缓存应当设置 TTL（Time-To-Live，生存时间）。常见的模式是**动态 TTL（Dynamic TTL）**：热门答案的存活时间更长，而“过时”信息则定期被淘汰。
- **变更即失效（Invalidate on change）**：按模型 ID、系统 Prompt 版本和数据源版本对缓存进行版本控制，确保 Prompt 更改或文档更新后，不会继续返回基于旧版本生成的答案。

---

## 评估：命中率 vs. 语义漂移 <a id="evaluation-hit-rate-vs-semantic-drift"></a>

像评估分类器一样度量缓存，因为每一次命中本质上都在预测两个查询是等价的：

| 指标 | 说明含义 |
|---|---|
| **命中率（Hit rate）** | 由缓存提供服务的请求占比（代表成本节省侧） |
| **误命中率（False-hit rate）** | 缓存答案对新查询而言是错误的命中占比，通过抽样命中结果并由裁判模型（Judge）或人工评分来度量 |
| **命中与未命中延迟（Latency on hit and on miss）** | 未命中时，除了 LLM 调用本身外，还需支付 Embedding 和向量检索的额外延迟 |
| **陈旧率（Staleness）** | 在底层数据发生变化之后仍被命中的请求占比 |

在标注好的查询对数据集（区分等价与不等价）上，将阈值调优到产品可容忍的误命中率水平，然后让命中率自然落在对应的区间。一个命中率为 40%、误命中率为 0.1% 的缓存，是比命中率 70% 但错误率达 5% 更优秀的产品。

---

## 多模态语义缓存 <a id="multimodal-semantic-caching"></a>

随着原生多模态模型（Gemini 3.8 Flash、GPT-6.1 Sol、Claude Opus 5.5）的发展，我们现在也可以缓存**图像和音频查询**。
- **视觉相似度（Visual Similarity）**：如果之前处理过语义相似的图像，则直接缓存该图像的描述结果。
- **音频指纹（Audio Fingerprinting）**：为相似的语音指令缓存转录文本。

---

## 面试题 <a id="interview-questions"></a>

### 问：什么是缓存中的“语义漂移”，如何防止它？

**参考高分回答：**
语义漂移（Semantic Drift）发生在相似度阈值设置得过于宽松时（例如设为 0.8 而不是 0.95）。像 *“How do I fix my car?”（如何修车？）* 这样的查询可能会命中 *“How do I wash my car?”（如何洗车？）* 的缓存响应。为了防止这种情况，我们采用**多阶段校验（Multi-Stage Validation）**：1）向量相似度检查；2）**实体匹配检查（Entity-Match check）**（确保两个查询都涉及“Car”且包含相同的“Verb（动作）”）；3）**收紧阈值（Threshold Tightening）**：对于技术或医疗类查询，我们要求相似度达到 $>0.98$ 才返回缓存结果。我们还会持续对命中结果进行抽样评分，从而让误命中率成为一项可追踪的指标，而不是凭空猜测。

### 问：为什么在低流量场景下，语义缓存有时反而比直接调用 LLM *更贵*？

**参考高分回答：**
因为无论命中与否，每次请求都需要支付缓存本身的开销：一次 Embedding 调用和一次向量检索。Embedding 本身几乎是免费的（`text-embedding-3-small` 的价格为每百万 Token $0.02，因此一个 50 Token 的查询成本大约只有百万分之一美元），但向量检索会增加延迟——进程内通常增加 5 到 20 毫秒，跨网络则会更高——此外还有运行和维护缓存的基础设施成本。在低命中率下，大多数请求既支付了这笔缓存开销，仍然还要去调用 LLM，导致中位延迟恶化，而节省的成本却微乎其微。再加上误命中风险和工程维护成本，语义缓存只有在具有高度重复流量的**大规模场景（High Scale）**下才能成为明显的收益项，此时足够高的命中率才能抵消这笔“Embedding 税（Embedding Tax）”。

### 问：你已经使用了提供商提示词缓存，是否还需要再叠加一层语义缓存？

**参考高分回答：**
这取决于成本结构分布在哪里。提示词缓存对重复的输入前缀提供折扣（读取价格仅为输入单价的 0.1 倍甚至更低），且没有任何正确性风险，因此对于输入占主导的 Agent 工作负载而言，它已经覆盖了绝大部分的降本空间。而语义缓存会完全跳过模型调用，所以当输出 Token 成本和延迟占主导地位，且问题本身高度重复时（例如客服 FAQ、商品查询、文档问答），它才会发挥价值。我会先分析实际流量：对一周的查询进行聚类，在满足可接受误命中率的阈值下估算命中率，然后将预期收益与漂移风险以及按租户分区的工程成本进行权衡。通常的做法是，针对少数高并发、意图明确的场景启用语义缓存，而在其余所有场景下使用提示词缓存。

---

## 参考资料 <a id="references"></a>
- Redis. "RedisVL: Python Client for Redis Vector Library" (2025)
- Bang, F. "GPTCache: An Open-Source Semantic Cache for LLM Applications Enabling Faster Answers and Cost Savings" (NLP-OSS 2023)
- [OpenAI. 提示词缓存指南（Prompt caching guide）](https://developers.openai.com/api/docs/guides/prompt-caching)
- 关于提供商缓存定价，另请参阅 [FinOps 与 Token 经济学](../11-infrastructure-and-mlops/04-finops-and-token-economics.md)。

---

*下一节：[状态管理模式](06-state-management-patterns.md)*
