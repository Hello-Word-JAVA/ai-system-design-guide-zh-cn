# KV Cache 与上下文缓存

KV Cache（键值缓存）是长上下文 AI 系统中最大的显存消耗源。能否高效地管理这一缓存，直接决定了系统是能扩展到 100 万以上 Token，还是在 1 万 Token 时就发生崩溃。

## 目录

- [KV Cache 问题](#the-kv-cache-problem)
- [GQA：分组查询注意力](#gqa-grouped-query-attention)
- [上下文缓存（自托管部署）](#context-caching-self-hosted)
- [API 级上下文缓存（Prompt Caching）](#api-level-context-caching-prompt-caching)
- [KV 压缩与紧凑架构](#kv-compression-and-compact-architectures)
- [面试高频问题](#interview-questions)
- [参考文献](#references)

---

## KV Cache 问题 <a id="the-kv-cache-problem"></a>

在生成阶段，模型需要用到所有先前 Token 对应的 Key（K，键）和 Value（V，值）张量。将这些张量保存在显存中代价高昂。

**显存计算（以 Llama 3.3 70B、标准 GQA 为例）：**
- **Token 数**：128,000
- **精度**：BF16（每个数值占 2 字节）
- **显存占用**：`2 (KV) * layers (80) * context (128k) * kv_heads (8) * head_dim (128) * 2 bytes`
- **单个 Token 占用**：320 KiB
- **总计**：在 128k 上下文中，**每位用户约占 42 GB**。

该公式仅适用于标准多头注意力（MHA）或分组查询注意力（GQA）。2026 年的许多开源旗舰模型采用了潜在注意力（Latent Attention）、稀疏注意力（Sparse Attention）、滑动窗口注意力（Sliding-Window Attention）或线性注意力（Linear Attention），其单 Token 的 KV 占用可能相差两个数量级甚至更多（参见[KV 压缩与紧凑架构](#kv-compression-and-compact-architectures)）。请务必根据每个模型自身的架构来评估容量。

---

## GQA：分组查询注意力 <a id="gqa-grouped-query-attention"></a>

GQA（分组查询注意力，Grouped Query Attention）是传统 Transformer 架构中在不损失模型性能的前提下缩减 KV Cache 大小的标准方法。

| 方法 | 比例 | KV Cache 缩减倍数 | 质量损失 |
|---|---|---|---|
| **多头注意力（MHA）** | 1:1 | 1x（基准） | 0% |
| **分组查询注意力（GQA）** | 8:1 | **8x** | < 0.2% |
| **多查询注意力（MQA）** | All:1 | 64x-128x | 2-3% |
| **多头潜在注意力（MLA）** | 每个 Token 压缩为潜在向量 | DeepSeek-V2 报告相比其 67B MHA 前代减少了 93.3% 的 KV 占用 | 较小（DeepSeek 官方报告） |

**关键细节**：GQA 允许模型中的多个“推理（Query）”头去关注同一份 KV“记忆”，从而大幅降低了 Decode（解码）阶段所需的显存带宽。

---

## 上下文缓存（自托管部署） <a id="context-caching-self-hosted"></a>

生产系统会为具有公共前缀的 Prompt（例如 1,000 名用户共享一份 100 页的知识库）启用**共享 KV 缓存（Shared KV Caches）**。

### 分层 KV 存储（Tiered KV Storage）
- **GPU HBM**：即时访问，但容量严格受限。
- **主机 DRAM（Host DRAM）**：容量更大，隔着一跳 PCIe 或 NVLink-C2C 互联。
- **磁盘、共享存储或对等节点**：访问较慢，但容量几乎无限。

目前两大主流开源推理引擎均已实现这一存储层级。**SGLang HiCache** 采用三层架构（GPU 显存、CPU 主机内存，以及通过 Mooncake、3FS 或 NIXL 后端接入的存储层）。**vLLM 的分层 KV 卸载（tiered KV offloading）**则以主机内存为中心：所有 KV 数据均流经锁页（pinned）主机 DRAM，一旦拷贝完成即刻释放 GPU 显存，二级存储层（文件系统、对象存储、远程对等节点）再由主机内存向下同步；v0.28.0 还新增了磁盘层。规范化的主机内存布局意味着具有不同张量并行（Tensor Parallel）规模的节点之间也能共享缓存块（chunks）。NVIDIA Dynamo 已弃用其独立的 KV 块管理器（KVBM），转而采用这种引擎原生的卸载机制，因此在新系统设计中不要再基于 KVBM 构建。

两个设计推论：
- **混合注意力机制需要更智能的前缀缓存。** SGLang v0.5.20 会在前缀分支点处缓存滑动窗口状态；在带有共享系统提示词（System Prompt）的 DeepSeek-V4-Flash 上，Token 命中率从 43.8% 提升至 60.8%，平均 TTFT 从 1.57 秒降至 1.07 秒。
- **主机 DRAM 并非免费容量。** 内存制造商预计到 2028 年前需求都将持续超过供给（据 The Register 引述 Micron 消息），而且如今部分模型也会将参数存放在主机内存中：例如 Qwen3.8-Flash-Next 新增了一个专为卸载至主机内存并配合异步预取而设计的 51B 参数 N-gram Embedding，这将与你的 KV 缓存层争夺同一份 DRAM 资源。
- **智能体编辑缓存会打破纯前缀键机制。** 研究型推理引擎如今允许智能体（Agent）直接编辑自身的 KV Cache：AKV（arXiv 2610.28577，2026 年 10 月发布，已在 SGLang 上开源）支持 "drop"（从后续注意力计算中剔除已缓存的 Token）和 "repos"（对保留下来的 Key 位置重新执行旋转位置编码）操作，作者报告称其输出吞吐量最高可提升 1.2 倍，P95 延迟最高可加快 1.5 倍。一旦缓存被就地编辑，两个拥有完全相同 Token 序列的请求可能会持有不同的缓存状态，因此缓存键（cache key）必须包含编辑历史，而不仅仅是 Token 前缀。

**多租户警示：前缀缓存是一条侧信道（Side Channel）。** 如果多个租户共享同一个缓存，恶意租户可以通过缓存命中的响应时间差异，探测其他租户是否发送过某个特定前缀。推理引擎通常使用按租户隔离的 `cache_salt` 来缓解这一问题，但该机制必须在每一条代码路径上都严格生效：vLLM 曾修复过一个漏洞（GHSA-935w-9g4m-p28p，于 v0.30.0 修复），当时在某条 API 路径的工具调用续接（tool-continuation）轮次中意外丢失了该盐值，从而重新暴露了跨租户探测通道（cross-tenant oracle）。因此务必按租户加盐、逐个接口测试验证，并始终保持推理引擎处于已打补丁的版本。

---

## API 级上下文缓存（Prompt Caching） <a id="api-level-context-caching-prompt-caching"></a>

主流模型提供商（OpenAI、Anthropic、Google、DeepSeek）均提供**提示词缓存（Prompt Caching）**折扣，且如今的计费倍率不仅因厂商而异，同一厂商的不同模型之间也各有区别。

| 提供商 | 功能名称 | 定价（每 100 万 Token） | 说明 |
|---|---|---|---|
| **Anthropic** | Prompt caching（显式断点） | 读取在大多数模型上为 0.1x（Haiku 5.5：$0.01），在 Opus 5.5（$0.20）和 Sonnet 5.5（$0.10，自 10 月 7 日起）上为 0.05x，在 Fable 5.1（$0.25）上为 0.025x。写入为 1.25x（5 分钟 TTL）或 2x（1 小时 TTL） | Opus 5.5 从 512 个 Token 起即可缓存 Prompt；一项测试版（beta）功能支持在对话中途添加工具而不使缓存失效。在 Haiku 5.5 上，缓存读取与写入均计入 100K Token 的 Prompt 长度阈值，一旦超过该阈值，整次请求将按 5x 计费 |
| **OpenAI** | Prompt caching（自动） | GPT-5.6 及更高版本：写入 1.25x（30 分钟 TTL）或 2.5x（12 小时 TTL，自 10 月 20 日起）；读取在 GPT-6 Sol 上为 0.1x（$0.20），在 GPT-6.1 Sol（$0.10）和 GPT-6.1 Terra（$0.05）上为 0.05x。旧版模型无写入费用 | 最低 1,024 个 Token 起步；需根据复用间隔选择合适的 TTL |
| **Google** | Context Caching（隐式和显式） | Gemini 3.8 Flash：读取 $0.075（0.1x，促销价截至 2026 年 12 月 31 日；2027 年 1 月 1 日起恢复为 $0.15），另加每小时每 100 万 Token $0.50 的存储费（2027 年 1 月 1 日起为 $1.00）；Gemini 3.1 Pro Preview 在 200K 以内读取为 $0.20 | 存储按小时计费，因此长生命周期的显式缓存需要有足够的请求流量才能摊薄成本。Gemini 4 Argon 仅支持隐式缓存 |
| **DeepSeek** | Context Caching（自动） | V4.1-Flash 缓存命中高峰期 $0.006 / 低谷期 $0.003；V4-Pro 为 $0.044 / $0.022 | 高峰时段为工作日的 UTC 01:00-04:00 及 06:00-10:00，中国法定节假日除外 |

**盈亏平衡细节**：在 1.25x 写入和 0.1x 读取的费率下（Anthropic 以及 OpenAI 的 GPT-5.6+ 均如此），缓存在**第一次命中**（即 TTL 内的第二次请求）时即可回本：1.25 + 0.1 < 2。Anthropic 2x 费率的 1 小时写入缓存需要第二次命中才能回本（2 + 0.1 > 2，但 2 + 0.2 < 3），OpenAI 2.5x 费率的 12 小时写入缓存同样如此（2.5 + 0.2 < 3）。缓存永远不会降低长上下文计费阈值所计算的 Prompt 长度：在 Haiku 5.5 上，带有 120K Token 缓存前缀的请求仍会触发 5x 费率。真正导致缓存失效的常见原因并非盈亏平衡计算失误，而是**命中率（hit rate）**：例如智能体多轮交互间隙发生 TTL 过期、前缀发生变动（时间戳、工具列表顺序变化、靠前位置包含按用户区分的 ID），以及 Prompt 低于最小可缓存长度。OpenAI（Responses API，2026 年 9 月 8 日）和 Anthropic（9 月 23 日）如今均已提供缓存诊断指标，因此请将命中率作为一项 SLO 并对其配置告警。

**价差对比**：DeepSeek V4.1-Flash 的高峰期缓存命中价格（$0.006）比 GPT-6 Sol 的缓存输入价（$0.20）低约 33 倍，但与 GPT-6 Luna 和 Claude Haiku 5.5（$0.01）相比差距不到 2 倍。DeepSeek 在 2026 年已多次调价，最近一次是在 8 月 16 日推出峰谷分时计费以及 9 月 10 日上线 V4.1-Flash，因此任何基于上述数字构建的成本模型都应标注数据生效日期。

---

## KV 压缩与紧凑架构 <a id="kv-compression-and-compact-architectures"></a>

除了降低数据类型精度（如 FP8 或 4-bit KV，详见[量化深度解析](../03-training-and-adaptation/07-quantization-deep-dive.md#kv-cache-quantization-the-vram-saver)）之外，还有两大类缩减 KV 占用的方法。

**1. 架构级缩减（直接融入模型训练，相对于该模型自身属于无损）。** 2026 年的开源旗舰模型全都采用了非标准的注意力或 KV 方案：

| 模型 | 方案 | KV 影响 |
|---|---|---|
| Llama 3.3 70B | GQA, BF16 | 每个 Token 占 320 KiB（基准） |
| DeepSeek V4.1-Flash | 因果编码器-解码器（Causal encoder-decoder）；解码器全局 KV 由编码器状态投影得到；Compressed Sparse Attention 2；FP4 主 KV | 每个 Token 仅占约 890 字节的全局 KV，约为 V4-Flash 的四分之一（DeepSeek 官方报告） |
| MiMo-V2.6-Pro | 60 层滑动窗口注意力（128-token 窗口）加 10 层全局注意力 | 仅这 10 层全局层的 KV 会随上下文长度增长 |
| Qwen3.8-Flash-Next | 每 4 层中有 3 层采用 Gated DeltaNet 线性注意力，第 4 层采用 Qwen Sparse Attention | 线性层维持固定大小的状态；仅每第 4 层需要保留不断增长的 KV Cache |
| GLM-5.3-Flash | 线性注意力（KDA）与类 DeepSeek 稀疏注意力的混合架构 | 线性层维持固定状态；稀疏层主要削减注意力计算量，对 KV 大小的削减相对次要 |
| Tencent Hy4 preview | 带索引缓存的门控类 DeepSeek 稀疏注意力 | 需要推理引擎提供稀疏路径专用算子内核，否则仍需付出稠密注意力的成本 |

**2. 运行时压缩（在推理服务阶段应用，属于有损压缩）。** 例如保留少量“注意力汇聚（attention sink）”Token 外加最近窗口（StreamingLLM），或者驱逐累计注意力分数较低的 Token（H2O、SnapKV）。这些方法有助于延长长对话会话，但可能会悄无声息地丢弃检索密集型 Prompt 恰好需要的那一条关键事实，因此在启用前务必运行大海捞针（needle-style）测试及任务级 Eval 评测。

带来的实际影响是：“单个节点能容纳多少个并发的 1M Token 会话”如今更多地取决于模型架构以及推理引擎对其的支持程度（如支持滑动窗口感知的前缀缓存、稀疏注意力算子内核、诸如 vLLM HiSparse 这类驻留在主机内存的稀疏 KV 层），而非单纯取决于 GPU 数量。

---

## 面试高频问题 <a id="interview-questions"></a>

### 问：PagedAttention 如何助力 KV Cache 管理？（简化版）

**高分回答：**
标准的 KV Cache 需要连续的显存分配（一整块巨大的内存区域），这会导致**外部碎片（External Fragmentation）**（显存总量足够，但分散在无法利用的碎片间隙中）。PagedAttention（应用于 vLLM 中）将 KV Cache 切分为固定大小的“页（pages）”（类似操作系统的虚拟内存分页）。这使得缓存在物理上可以是非连续的，意味着我们可以真正做到按需分配显存，并在具有相同前缀的不同请求之间共享物理页。vLLM 论文实测显示，早期系统因显存碎片与过度预留浪费了 60%-80% 的 KV 显存，而采用分页机制后浪费率降至 4% 以下——这正是其获得 2-4 倍吞吐量提升的来源。

### 问：对于 50k Token 的文档，为什么 Context Caching（上下文缓存）往往优于 RAG？

**高分回答：**
随着低成本上下文缓存（DeepSeek、Gemini、Anthropic）的普及，对于中等篇幅的文档而言，引入 RAG 往往显得“杀鸡用牛刀”。
1. **召回率（Recall）**：上下文缓存能提供 100% 的检索召回率（整份文档都在上下文窗口内），而 RAG 受限于检索准确率。当然，模型在长窗口中仍可能遗漏细节，因此需要针对目标文档长度运行大海捞针式 Eval 进行验证。
2. **连贯性（Coherence）**：模型能够直接看到通篇文档中的交叉引用关系。
3. **经济性（Economics）**：在 50k Token 的规模下，缓存输入的调用成本通常低于维护向量数据库和检索流水线的工程复杂度与运维开销。

### 问：你的容量规划对集群中的所有模型都统一使用了单 Token 占用公式 `2 × layers × kv_heads × head_dim × bytes`。这会出什么问题？

**高分回答：**
该公式仅对标准的 MHA 或 GQA 成立。而 2026 年的开源旗舰模型大多不再采用这两种结构：DeepSeek 使用了潜在注意力或配合 FP4 主 KV 的压缩稀疏注意力（V4.1-Flash 每个 Token 的全局 KV 仅约 890 字节，而 BF16 的 Llama-3.3-70B 则高达 320 KiB）；MiMo 大部分层采用滑动窗口注意力；Qwen 的最新架构在每四层中有三层采用线性注意力，仅维持固定大小的状态。因此，不同模型单 Token 的 KV 占用差异超过 300 倍，该公式会对部分模型高估数个数量级的显存需求，同时却忽略了另一些模型的固定状态内存与滑动窗口开销。正确的做法是：根据每个模型的配置分别核算 KV 占用，确认推理引擎确实完整实现了对应的紧凑缓存方案（否则你依然要按全尺寸 KV 付出显存代价），将前缀缓存行为纳入考量（滑动窗口模型需要分支点感知的缓存才能获得高命中率），并在目标上下文长度下通过压测进行验证。此外，如今模型的 Prefill（预填充）与 Decode（解码）阶段甚至可能激活不同数量的参数，因此我还会将这两个资源池分开评估和扩缩容。

---

## 参考文献 <a id="references"></a>
- Kwon 等. "Efficient Memory Management with PagedAttention" (2023)
- DeepSeek-AI. "DeepSeek-V2" (MLA) arXiv:2405.04434 (2024)
- Xiao 等. "Efficient Streaming Language Models with Attention Sinks" (StreamingLLM, 2023)
- Anthropic. "Prompt Caching Documentation"（提示词缓存文档）
- OpenAI. [Prompt caching 指南](https://developers.openai.com/api/docs/guides/prompt-caching)
- vLLM 博客. [《分层 KV 卸载（Tiered KV offloading）》](https://vllm.ai/blog/2026-09-10-tiered-kv-offloading) (2026)
- SGLang. [HiCache 设计文档](https://docs.sglang.io/advanced_features/hicache_design.html)

---

*下一篇：[投机解码](03-speculative-decoding.md)*
