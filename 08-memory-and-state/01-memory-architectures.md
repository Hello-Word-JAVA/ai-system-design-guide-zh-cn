# 记忆架构

LLM 记忆已经从简单的“历史缓冲区”演进为**三层认知架构（Three-Tiered Cognitive Architecture）**。这一层级体系模仿人类认知系统（L1-L3），旨在速度、成本与召回容量之间取得平衡。如今，生产级 Agent 技术栈更倾向于采用专用记忆层（Mem0、Zep、Letta、Cognee）或托管 Agent 平台内置的记忆能力，而非从零自研；此外，在 2026 年，继向量和图谱之后，第三种记忆载体加入了阵营：**纯文本文件（Plain Files）**——通过 git 进行版本控制，并按路径导航访问。若需了解以 Agent 为中心的四层视角（额外包含程序性记忆），请参阅 [Agent 记忆与状态](../07-agentic-systems/05-agent-memory-and-state.md)。

## 目录

- [三层架构体系](#the-three-tiered-hierarchy)
- [第一层：工作记忆（L1）](#tier-1-working-memory-l1)
- [第二层：情景记忆（L2）](#tier-2-episodic-memory-l2)
- [第三层：语义记忆（L3）](#tier-3-semantic-memory-l3)
- [基于文件的记忆：按路径检索](#file-based-memory-retrieval-by-path)
- [记忆固化模式](#memory-consolidation-patterns)
- [面试高频问题](#interview-questions)
- [参考资料](#references)

---

## 三层架构体系 <a id="the-three-tiered-hierarchy"></a>

| 层级 | 类型 | 人类类比 | 技术实现 | 延迟 |
|------|------|----------|----------|------|
| **L1** | 工作记忆（Working Memory） | 即时注意力 | 上下文窗口（Context Window） / KV Cache | <50ms |
| **L2** | 情景记忆（Episodic Memory） | 过往经历 | 向量数据库 / 原始轨迹日志 | 100-300ms |
| **L3** | 语义记忆（Semantic Memory） | 通用知识 | 事实存储（Mem0）、时序图谱（Zep/Graphiti）、SQL、记忆文件 | >500ms |

---

## 第一层：工作记忆（L1） <a id="tier-1-working-memory-l1"></a>

L1 是模型当前的**活跃注意力焦点**。
- **上下文窗口（Context Window）**：当前前沿模型约为 1M Token（Claude Opus 5.5 和 Sonnet 5.5 为 1M，GPT-6.1 Sol 为 1.05M，Gemini 4 Argon 为与输出共享的 1M）；高速轻量级档位也已追平这一容量（Gemini 3.8 Flash 为 1,048,576，GPT-6 Luna 为 1.05M）；开源权重模型则为 128K 到 1M 不等。
- **KV Cache**：GPU 的“内存（RAM）”，用于存储预计算的 Key 和 Value。
- **管理策略**：**滑动窗口（Sliding Windows）**、**压缩（Compaction）**与**前缀缓存（Prefix Caching）**（vLLM/PagedAttention、SGLang RadixAttention）。
- **冗余控制说明**：我们在 L1 中只保留最近几轮对话和关键的系统指令。

---

## 第二层：情景记忆（L2） <a id="tier-2-episodic-memory-l2"></a>

L2 存储本次会话或该用户过往会话中“此前发生过什么”。
- **存储方式**：向量数据库（Pinecone、Weaviate、Qdrant），同时将原始日志存储在对象存储中。
- **检索方式**：语义搜索。如果用户询问“上周二我们聊了什么？”，L2 会给出答案。
- **典型模式**：**经验回放（Experience Replay）**。Agent 会检索过去成功的执行轨迹，以指导当前决策。

---

## 第三层：语义记忆（L3） <a id="tier-3-semantic-memory-l3"></a>

L3 存储**持久事实（Durable Facts）**和**习得规则（Learned Rules）**，除非被新的信息覆盖替代，否则这些内容应当持续有效。
- **知识图谱（Knowledge Graphs）**：存储实体间关系（例如 `User` -- `WORKS_FOR` --> `Company_X`），并在需要回答“这是何时开始生效的？”这类问题时附加有效时间区间（Zep/Graphiti）。
- **Mem0**：一个开源库及托管平台，能够自动提取事实（例如“用户喜欢深色模式”）并支持跨会话调用。自 v2.0.0（2026 年 4 月）起，它不再依赖图数据库，而是将事实存储在你的向量数据库中，并配合一个并行的实体索引。
- **真值锚定（Truth Anchoring）**：当 L1 和 L2 提供相互冲突的信息时，L3 充当“权威真值（Ground Truth）”；但这一机制有效的前提是冲突必须在某个环节得到消解（在写入时、在定时固化任务中，或在读取时）。

---

## 基于文件的记忆：按路径检索 <a id="file-based-memory-retrieval-by-path"></a>

2026 年最大的架构转变，是将记忆存储为**Agent 可用常规工具直接读取和编辑的文件**，而不再依赖按 Embedding 相似度检索的数据行。

| 系统 | 工作方式 |
|------|----------|
| **Letta MemFS** | Letta 于 2026 年 8 月 16 日归档了其 MemGPT 时代的旧版服务端。所有 Agent 现已全面采用 MemFS：长期记忆是一个包含带有 YAML frontmatter 的 Markdown 文件的 git 仓库。位于记忆根目录的文件每轮都会加载到系统提示词（System Prompt）中；拥有各自 `MEMORY.md` 索引的子目录则保留在上下文之外，并通过索引路标进行指引。默认不使用向量索引。 |
| **Claude 记忆工具与 Managed Agents 记忆存储** | 模型通过工具读写 `/memories` 目录；Managed Agents 按会话挂载记忆存储，自托管沙箱也已于 2026 年 8 月 19 日起支持记忆存储。 |
| **编程 Agent（Coding agents）** | `CLAUDE.md`、`AGENTS.md` 以及技能文件（skill files）：可供人类在 Pull Request 中直接审查的项目记忆。 |

**为什么它在 Agent 场景中胜出**：人类可以直接阅读、查看 diff 并进行评审；git 天然免费提供版本控制与回滚能力；Agent 通过目录结构（索引文件、文件夹）进行导航，而不必寄希望于最关键的文本块恰好获得最高检索得分。**它的短板所在**：面对大规模或高频变动的事实集合、跨用户聚合，以及跨越数千段历史经历的模糊召回时，依然是向量检索的擅长领域。

---

## 记忆固化模式 <a id="memory-consolidation-patterns"></a>

记忆通过**固化（Consolidation）**在不同层级之间流转：
1. **提取（Extraction）**：在会话结束时，由一个担任“评审者（Reviewer）”的 LLM 从 L1 中提取事实。
2. **索引（Indexing）**：提取出的事实会被写入 L2（以向量形式）和 L3（以事实记录、图谱边或记忆文件形式）。
3. **衰减（Decay）**：长期未被强化的旧情景记忆会被归档至冷存储或删除；而晋升到 L3 的事实则通过新版本覆盖替代，不会静默衰减消失。

面试官如今重点考察的设计维度，是记忆固化**何时**运行：

| 执行时机 | 代表案例 | 权衡取舍 |
|----------|----------|----------|
| **写入时（Write time）** | Mem0 v2：每次调用 `add()` 执行一次仅追加（ADD-only）的提取调用 | 读取成本低；但提取错误会被直接固化下来 |
| **休眠时（Sleep time）** | Anthropic Dreams（研究预览版）、Mem0 的 Dream（付费方案） | 脱离在线请求主路径；两次运行之间存在状态陈旧期 |
| **读取时（Read time）** | 即时记忆（Just-in-Time Memory，arXiv 2609.27334）：保留原始轨迹，按任务动态策展 | 在任务成功率上比最强的写入时基线高出 3.9 到 16.3 个百分点；策展成本转移到了读取阶段 |

记忆并非越多越好：在专门构造记忆陷阱的 MemTrapBench（arXiv 2608.20202）基准测试中，所有受测的记忆策略表现均不如无记忆（no-memory）基线，因为即使是正确且相关的历史记忆，依然会诱发推理固着（reasoning fixation）。因此，务必对记忆注入设置门控机制，并在开启与关闭记忆的情况下分别评测任务成功率。

真正需要超越的基准线，是在原始历史记录上的朴素检索。论文 arXiv 2610.30755（《复杂的 Agentic 记忆总是必需的吗？》，2026 年 10 月 22 日）在 LoCoMo、LongMemEval、MEME 和 MemoryAgentBench 上，将 Raw-RAG（在原始对话日志上执行稠密检索加 Reranker 重排）与包括 Mem0、A-MEM、MemoryOS 和 MemMachine 在内的 12 种记忆系统进行了对比。Raw-RAG 在 7 组“基准-模型”配置中的 6 组里排名第一，领先幅度为 0.13 到 5.53 分（例如在搭配 GPT-4o-mini 的 LoCoMo 上达到 89.07，高于 MemMachine 的 88.12），甚至在读取端能够完整访问经过转换的记忆库时，这些记忆系统依然落后于直接检索原始证据。尽管分差不大，但这揭示了一个核心事实：复杂的提取、摘要和图谱构建往往并无收益——因此应先上线 Raw-RAG 基线，让每一层新增的记忆机制都必须证明自己能跑赢它。

---

## 面试高频问题 <a id="interview-questions"></a>

### 问：为什么不直接用一个 1M Token 的上下文窗口来承载所有记忆（L1-L3）？

**高分回答：**
虽然技术上可行，但这样做在**经济性和认知效率上都是低效的**。
1. **成本**：在 Claude Opus 5.5 上发起一次 1M Token 的调用，每轮未命中缓存的输入成本高达 $4.00，即便完全命中缓存也需要 $0.20；而使用检索上下文的 10K Token 调用仅需 $0.04。缓存机制虽然缩小了差距但并未消除它，此外 OpenAI 一旦输入超过 272K Token，就会对整个请求按长上下文费率计费。
2. **注意力稀释（Attention Dilution）**：即便对于“长上下文（Long Context）”模型，“中间迷失（Lost in the Middle）”和上下文腐化（context rot）依然客观存在。如果上下文中充斥着无关的历史对话轮次，模型在*当前*任务上的推理能力就会下降。
3. **延迟**：TTFT（首 Token 延迟，Time to First Token）会随着未缓存上下文长度的增加而上升，且长上下文下的单 Token 解码速度也更慢。
资深（Staff 级）架构师会采用**策略性检索（Strategic Retrieval）**，让上下文窗口保持精简与聚焦。

### 问：如何处理第三层（全局语义记忆）中的“隐私泄露”问题？

**高分回答：**
第三层（语义记忆）必须**按命名空间分片（Sharded by Namespace）**。每个用户或组织在向量数据库和知识图谱中都拥有唯一的 `namespace_id`，该 ID 必须源自经过认证的身份信息，绝不能由调用方自行传入的标签直接决定。LangGraph 的 Postgres 和 SQLite 存储曾暴露出这一风险的原因：它们使用 `"."` 来拼接命名空间标签，导致 `("tenant.bob",)` 与 `("tenant", "bob")` 解析到了同一个命名空间，且当时仅有 `put` 操作拒绝带点号的标签（CVE-2026-115883，2026 年 10 月 21 日；修复版本请参阅 [LangGraph 编排](../09-frameworks-and-tools/02-langgraph-orchestration.md)）。我们在底层数据库启用**行级安全策略（RLS，Row Level Security）**，从而确保哪怕出现键名构造 Bug，也不会演变为跨租户越权读取。此外，我们在固化（Consolidation）阶段引入**PII 脱敏层（PII-Scrubbing Layer）**，确保密码、个人身份信息（PII）等敏感数据绝不会从短暂的 L1 上下文流转到持久化的 L3 知识库中。如果业务要求连系统运营方自身也无法读取记忆内容，参考架构方案是“客户端持有密钥 + 硬件安全飞地（Hardware Enclave）内处理”：Google 在 2026 年 9 月 23 日公布了一项规划（尚无具体产品落地日期），为其 Private AI Compute 平台设计了服务端记忆机制——存储密钥仅保存在用户设备上，经过远程证明（Attested）的安全飞地按单次请求解密并在处理后重新加密，同时服务端软件代码会发布到防篡改的公共账本中，以便设备在发送数据前进行校验。这与 Apple 的 Private Cloud Compute 采用了相同的架构模式。

### 问：什么时候应该将 Agent 记忆存储为文件，而不是存入向量数据库？

**高分回答：**
当记忆具有**规模较小、经过人工精编、且需要人类监督**的特征时，适合采用文件存储：例如项目规范、用户偏好、操作流程和关键决策。数百个带有索引的 Markdown 文件天然契合 Agent 的导航方式，每次变更都是可审查的 git diff，回滚也只需一次 revert。这正是 Letta 将所有 Agent 迁移至基于 git 的 MemFS、以及各大编程 Agent 纷纷收敛到 `CLAUDE.md` 和 `AGENTS.md` 的原因。当记忆具有**体量庞大、高频追加写入、且需要模糊召回**的特征时，适合采用向量存储：例如成千上万条无法提前预知哪几条会派上用场的历史对话或执行轨迹。大多数生产系统最终会同时采用两者：语义层和程序性层使用文件，情景层使用向量（或保留原始日志并结合读取时策展）。采用文件存储时有一个运维层面的注意事项：根据 GDPR 删除某位用户的数据时，意味着必须彻底清除 git 历史记录，而不仅仅是在最新提交中删除文件。

---

## 参考资料 <a id="references"></a>
- Park et al. "Generative Agents: Interactive Simulacra of Human Behavior" (2023)
- Packer et al. "MemGPT: Towards LLMs as Operating Systems" (2023)
- [Mem0 v2.0.0 发布说明](https://github.com/mem0ai/mem0/releases/tag/v2.0.0)
- [Letta Code 代码仓库（MemFS，基于 git 追踪的记忆）](https://github.com/letta-ai/letta-code)；已退役的 V1 服务端代码保留在 [letta-ai/letta](https://github.com/letta-ai/letta) 的 archive 分支中。
- [即时记忆（Just-in-Time Memory, arXiv 2609.27334）](https://arxiv.org/abs/2609.27334)
- [MemTrapBench（arXiv 2608.20202）](https://arxiv.org/abs/2608.20202)
- [复杂的 Agentic 记忆总是必需的吗？朴素 RAG 比我们想象的更强（Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought, arXiv 2610.30755）](https://arxiv.org/abs/2610.30755)
- [Google DeepMind.《利用安全的服务端记忆推进 Private AI Compute》（2026 年 9 月）](https://deepmind.google/blog/advancing-private-ai-compute-with-secure-server-side-memory/)

---

*下一节：[短期上下文管理](02-short-term-context.md)*
