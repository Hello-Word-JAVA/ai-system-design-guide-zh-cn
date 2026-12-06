# 常见问题解答：AI 工程、RAG 与智能体

针对现代 AI 系统设计中最常见问题的简明直接解答。每条回答均附有深入讲解该主题的对应章节链接。

## 目录

- [综合篇：AI 工程师角色](#general)
- [RAG 与检索](#rag)
- [智能体与工具使用](#agents)
- [模型与选型](#models)
- [评测与可观测性](#evaluation)
- [推理与成本](#inference)
- [记忆与状态](#memory)
- [安全与防护](#security)

---

## 综合篇 <a id="general"></a>

### 什么是 AI 工程师？

AI 工程师是在大语言模型之上构建生产系统的工程角色。该角色介于传统软件工程与机器学习研究之间：较少涉及模型训练，更多聚焦于围绕现有模型进行系统设计。日常工作涵盖 Prompt 与上下文工程（Context Engineering）、检索流水线、智能体循环（Agent Loop）、评测框架（Evaluation Harness），以及保障整个系统稳定在线的基础设施。参见[AI 就业市场趋势](06-job-market-trends-2026.md)。

### AI 工程师与 ML 工程师有什么区别？

ML 工程师负责训练、微调并发布模型；AI 工程师则将现有模型（通常通过 API）组合成产品。ML 工程师把时间花在数据集和训练循环上；AI 工程师把时间花在 Prompt、RAG、智能体、Eval 和延迟优化上。在同时开展这两类工作的大型公司中，两者的边界会有所模糊。参见[转型指南](../TRANSITION_GUIDE.md)。

### 如何成为一名 AI 工程师？

如果你已经在编写生产级代码，需要跨越的鸿沟其实很小：学习 LLM 的行为特性、学习 RAG 与智能体模式、学习评测方法，并掌握一套推理技术栈。[转型指南](../TRANSITION_GUIDE.md)将你当前的岗位（后端、前端、QA、产品经理、数据、DevOps）映射到适配的 AI 岗位，并列出需要补齐的具体技能。

### AI 工程应该学习什么编程语言？

Python 是 AI 开发的默认语言。TypeScript 是最常见的第二语言，因为前端和边缘端智能体技术栈大多基于它构建。C# 和 Go 则常见于企业级基础设施岗位。绝大多数生产环境中的 AI 代码读起来和普通应用代码并无二致：HTTP 客户端、队列消费者、数据库调用，外加对模型提供商的调用。

### AI 工程是一个好职业方向吗？

对于有经验的工程师来说，是的：市场需求强劲，薪酬水平与资深软件工程师相当，在前沿实验室往往高得多（2026 年 11 月 5 日 levels.fyi 自主上报的中位数：Anthropic 软件工程师为 $882,500，OpenAI 为 $600,000，而美国 AI 工程师整体中位数为 $160,000）。2026 年 10 月，AI 相关岗位在美国招聘职位中的占比达到了创纪录的 7.3%（Indeed Hiring Lab 基于关键词统计的结果），而整体软件开发岗位数量仍远低于 2020 年水平。不过，初级门槛正在收窄。在受 AI 影响最深的职业中，初级岗位在招聘信息中的占比从 2021 年的 29% 降至 2026 年的 10%（Indeed Hiring Lab）；在 2022 年末之后，受影响最深专业（以计算机科学为首）的应届毕业生起薪相对于受影响最小的专业下降了约 13%（美国人口普查局 2026 年 9 月工作论文），尽管近期毕业生失业率并未飙升。因此，最稳妥的切入路径是保持现有职级的横向转岗。另一个风险是技术栈更迭：去年还至关重要的框架，今年可能就进入维护模式了。能够跨版本持续复利积累的能力是评测、系统设计与基于事实的排障（Grounded Debugging）。参见[就业市场趋势](06-job-market-trends-2026.md)。

### 在哪里可以获得 AI 系统设计模拟面试或导师辅导？

要与真人一起练习，而不仅仅是看网页资料。模拟面试能暴露自学时容易掩盖的问题：还没讲到评测就超时、没有阐述技术权衡（Tradeoff），以及在面试官改变约束条件时大脑卡壳。本指南的维护者 Om 提供面向准备晋升资深 AI 岗位的工程师的一对一 AI 系统设计模拟面试、答题与简历评审以及持续导师辅导，可在 [EngineBogie](https://enginebogie.com/u/ombharatiya) 或 [Topmate](https://topmate.io/ombharatiya) 预约。找同行互练也很有效：与同样在准备类似面试流程的人互换模拟面试，并使用[答题框架](02-answer-frameworks.md)作为评分标准。

---

## RAG <a id="rag"></a>

### 什么是 RAG？

检索增强生成（Retrieval-Augmented Generation，RAG）是一种在查询时检索外部上下文（文档、数据库行、代码、图像）并将其放入 LLM 的 Prompt 中，使模型能够基于真实依据作答而非依赖训练数据产生幻觉（Hallucination）的架构模式。对于任何需要获取训练截止日期之外知识的 LLM 来说，这是最常见的生产级模式。参见[RAG 基础](../06-retrieval-systems/01-rag-fundamentals.md)。

### RAG 是如何工作的？

系统将用户查询转换为检索请求，从知识库（向量数据库、关键词索引、图数据库或其组合）中检索最相关的文本块（Chunk），对其进行重排序（Rerank），并将排名靠前的结果作为上下文传递给 LLM 用于生成回答。两个主要故障点分别是检索（未返回正确的文本块）和生成（模型忽略或误用了该文本块）。绝大多数 RAG 故障都属于检索故障。

### 长上下文窗口会让 RAG 消亡吗？

不会。即使如今约 1M Token 的上下文窗口已成为远超顶尖梯队的标配（Claude Fable 5.1、Opus 5.5、Sonnet 5.5 和 Haiku 5.5；GPT-6 Astra、GPT-6 Sol 和 GPT-6.1 Terra 为 1.05M；Gemini 4 Argon 和 Gemini 3.8 Flash），RAG 在成本、延迟、时效性和语料规模上依然胜出。长 Prompt 的定价本质上带有惩罚性，而非免费午餐：当输入超过 272K Token 时，OpenAI 会对整次请求按长上下文费率计费（GPT-6 Sol 从每百万 Token $2/$10 涨至 $4/$15）；xAI 在达到或超过 200K 时对每个 Token 翻倍计费；Claude Haiku 5.5 一旦 Prompt 超过 100K Token，整次请求按 5 倍计费（缓存读取和写入均计入该阈值）。其他 Claude 4.6 及更新的模型（包括 Opus 5.5 和 Sonnet 5.5）在 1M 以内仍保持统一费率。企业级数据集（SharePoint、日志归档、代码 Monorepo）的规模远远超过任何上下文窗口。RAG 充当过滤器，负责找出值得放进这个高价值窗口的 0.01% 数据。参见[RAG 与长上下文对比](../06-retrieval-systems/14-production-rag-at-scale.md)。

### RAG 和微调有什么区别？

RAG 在查询时通过上下文注入知识；微调（Fine-tuning）则是将行为模式固化到模型权重中。经验法则是：**RAG 管事实，微调管形式（RAG for facts, fine-tuning for form）**。当知识会发生变化、需要引用溯源，或数据必须留在模型外部时，使用 RAG；当你需要一致的语气、严格的输出格式，或在重复性任务上追求更低延迟时，使用微调。参见[微调策略](../03-training-and-adaptation/02-fine-tuning-strategies.md)。

### 哪款向量数据库最好？

没有单一的“最佳”之选。Pinecone 在托管规模和 SLA 方面胜出。Qdrant 在开源产品中速度领先（1000 万向量下 p99 延迟约 12ms）。Weaviate 拥有最强的原生混合检索能力（单次查询同时支持 BM25 + 稠密向量 + 元数据）。一旦你需要超过 5000 万向量的分布式扩展能力，Milvus 是首选（请运行 3.0.3 或更高版本，修复了畸形稀疏向量导致的堆越界写入以及 `DescribeCollection` 中的元数据泄漏问题）。如果你已经在使用 Postgres 且索引规模在 1000 万向量以内，pgvector 是正确选择（请运行 0.8.7 或更高版本，修复了 IVFFlat 溢出 CVE 漏洞）。参见[向量数据库](../06-retrieval-systems/04-vector-databases.md)。

### 什么是上下文检索？

上下文检索（Contextual Retrieval）是 Anthropic 提出的一项技术：在将每个文本块进行 Embedding 向量化和建立索引之前，先在其前面附加一段由 LLM 生成的简短上下文摘要，使文本块自身携带有它在整篇文档中所处的位置信息。Anthropic 报告称，结合混合检索可使检索失败率降低 49%，若再结合 Reranker 则可降低 67%。参见[上下文检索](../06-retrieval-systems/10-contextual-retrieval.md)。

### 什么是混合检索？

混合检索（Hybrid Search）将稀疏关键词检索（通常为 BM25）与稠密向量检索结合起来，并将两个排序列表融合为一个，通常使用倒数排名融合（Reciprocal Rank Fusion，RRF）算法。稀疏检索分支负责捕捉精确 Token（产品编号、函数名、生僻名词）；稠密检索分支负责捕捉同义词和语义意图。Weaviate、Qdrant、Milvus 和 Elasticsearch 原生支持两者融合。Pinecone 是个例外：它的 BM25 全文检索（于 2026 年 9 月 9 日 GA）每次请求只能按一种评分类型排序，因此你需要分别执行两次检索并在客户端融合结果列表。参见[混合检索](../06-retrieval-systems/05-hybrid-search.md)。

### 什么是 GraphRAG？

GraphRAG 从语料库中抽取实体及其关系，构建知识图谱，并通过图遍历而非仅仅依靠（或协同）向量相似度来进行查询。对于向量 RAG 只会返回相关但彼此割裂的片段的**聚合性问题（Aggregative Questions）**（例如“汇总这 50 份合同中的所有法律风险”），GraphRAG 是恰当的模式。微软的 LazyGraphRAG 将高昂的社区摘要生成推迟到查询时执行，从而大幅降低了数据入库成本。参见[GraphRAG](../06-retrieval-systems/07-graph-rag.md)。

### RAG 的最佳分块大小是多少？

这个问题没有通用答案。对于纯文本散文，300–500 Token 大小且带 50 Token 重叠（Overlap）是一个合理的默认值。代码和结构化数据则需要更大的分块（1000–2000 Token）。更大的收益来自**结构感知分块（Structure-Aware Chunking）**（按标题、段落、代码块边界切分）、**上下文分块（Contextual Chunking）**（前置摘要）以及**层级分块（Hierarchical Chunking）**（对小块建索引，返回父级上下文）。参见[分块策略](../06-retrieval-systems/02-chunking-strategies.md)。

---

## 智能体 <a id="agents"></a>

### 什么是 AI 智能体？

AI 智能体（Agent）是一种由 LLM 决定下一步行动、执行工具、观察结果并再次决策，如此循环往复的系统。最简单的智能体是 ReAct 模式：思考（Thought）→ 行动（Action）→ 观察（Observation）→ 循环重复。当前的前沿模型已将推理步骤直接内化到了模型自身中：Claude Opus 5.5 和 Sonnet 5.5 不允许关闭思考功能，而 GPT-6 Astra 和 Gemini 3.8 Flash 则对外暴露了推理投入度（reasoning-effort）或思考等级（thinking-level）参数，取代了显式的独立 Thought 步骤。参见[智能体基础](../07-agentic-systems/01-agent-fundamentals.md)。

### 智能体和聊天机器人有什么区别？

聊天机器人只对消息做出回复；而智能体会在现实或数字世界中**采取行动**：运行代码、调用 API、读取文件、发送消息、预订日程。这一区别至关重要，因为行动往往难以回滚，所以智能体需要截然不同的 Guardrails、沙箱隔离（Sandboxing）以及人机协同（HITL）机制。参见[智能体安全](../07-agentic-systems/09-agentic-security-and-sandboxing.md)。

### 什么是 MCP（模型上下文协议）？

MCP（Model Context Protocol）是一种开放协议，让 LLM 应用能够通过标准接口连接到外部工具和数据源。Anthropic 于 2024 年 11 月推出该协议，2025 年 12 月其治理权移交至 Linux 基金会的智能体 AI 基金会（AAIF），目前 AAIF 托管着包括 A2A、goose、AGENTS.md 以及（自 2026 年 10 月 22 日起的）Agent Skills 在内的 10 个项目。MCP 已实现普遍采用：Anthropic、OpenAI、Google、Microsoft 和 AWS 均已支持，截至 2026 年 5 月已有超过 2,300 个公开的 MCP 服务器。当前规范版本 **2026-07-28** 将协议核心改为了无状态（移除了 `initialize` 握手和会话头），现在运行 `pip install mcp` 会安装 2.x 版 Python SDK，其中 FastMCP 已更名为 `MCPServer`。下一版规范已从 2026 年 12 月推迟至计划中的 2027 年 3 月 30 日，且每项扩展现在都处于三个成熟度阶段之一（Experimental、Beta、Stable）：MCP Apps 和企业级认证已达到 Stable，而 Tasks、Skills 和 Server Cards 处于 Beta 阶段，仍可能发生破坏性变更。要像对待任何面向互联网的依赖项一样及时修补 MCP 服务器和 SDK：2026 年 8 月 15 日至 10 月 1 日期间共发布了 73 份标题含 MCP 的安全公告，其中 9 份为严重级别，且部分修复需要修改代码而不仅仅是升级版本。10 月发布的 TypeScript SDK 公告 CVE-2026-111770（一个客户端的响应通过共享服务器或传输层泄漏给另一个客户端）在 `@modelcontextprotocol/server` 2.3.0 中得以修复，但前提是你同时为每个请求或会话创建独立的服务器和传输实例。参见[工具使用与 MCP](../07-agentic-systems/03-tool-use-and-mcp.md)。

### 最好的智能体框架是什么？

三大主流框架覆盖了绝大多数生产需求。**LangGraph**（1.2.x）是带检查点（Checkpointing）的有状态多智能体控制流的默认之选，在使用量上遥遥领先：截至 2026 年 10 月 1 日的过去一个月内 PyPI 下载量约 4,370 万次，而 CrewAI 约为 240 万次。不过 CrewAI 仍拥有更多的 GitHub Star（约 5.9 万 vs 4.3 万），这也提醒我们 Star 数衡量的是关注度，而下载量衡量的才是实际依赖度。**CrewAI**（1.15.x）是面向角色的业务自动化的理想选择，自加入状态检查点（1.14）和声明式 Flows（1.15）后，它在持久化能力上也具备了竞争力。**Microsoft Agent Framework** 于 2026 年 4 月正式发布 GA（1.0），作为 AutoGen（现已进入维护模式）和 Semantic Kernel 的继任者，是企业级 .NET 和 Python 团队的默认选择。实验室官方 SDK（Strands Agents、Claude Agent SDK、OpenAI Agents SDK、Google ADK）目前的下载量已经超过了除 LangChain 和 LangGraph 之外的所有独立 Python 智能体框架，这也印证了一种常见的分层架构：叶子节点采用实验室 SDK，核心层采用中立编排器。注意下载量统计包含 CI 安装，因此应将其视为相对参考信号。参见[框架选型指南](../09-frameworks-and-tools/08-framework-selection-guide.md)。

### 什么是 Agentic RAG？

Agentic RAG 用一个闭环取代了线性的“先检索后生成”流水线：在这个循环中，智能体自主决定检索什么内容、评估检索结果是否足够好，若不够好则重新发起查询。常见模式包括 Self-RAG（模型输出反思 Token）、Corrective RAG（独立的评分器）、Adaptive RAG（分类器选择检索深度）以及多跳分解（Multi-Hop Decomposition）。规划容量时应按每次查询耗时 8–12 秒、迭代 3 到 4 轮做预算。参见[Agentic RAG](../06-retrieval-systems/08-agentic-rag.md)。

### 计算机操作智能体是如何工作的？

计算机操作智能体（Computer-Use Agent）截取桌面或浏览器的屏幕截图，决定鼠标与键盘操作，执行该操作，然后再截取下一张截图。产品形态已分化为三种：由你自行托管的 API 工具（Anthropic 的 `computer_toolset_20260801`，自 2026 年 8 月 19 日起在 Claude API 上 GA；Gemini 计算机操作功能，自 2026 年 10 月 30 日起 GA，内置 `require_confirmation` 确认检查）、由厂商托管的运行时（OpenAI 的 Agents API，自 2026 年 9 月 10 日起仍处于公开测试阶段，并于 9 月 29 日增加了在 OpenAI 托管浏览器中的计算机操作能力），以及拥有独立云电脑与身份的持久化智能体（Microsoft 的 Copilot Autopilot，处于内测阶段）。解读基准测试数据时务必谨慎。OSWorld-Verified 已经饱和，而在难度更高的 OSWorld 2.x 排行榜（XLANG，2026 年 10 月 15 日更新）上，max effort 设置下的 Claude Opus 5 依然领跑端到端模型，v2.1 任务完全完成率为 44.33%，部分得分（Partial Credit）为 77.67%；该榜单目前尚未收录 5.5 代 Claude 模型、GPT-6 或 Gemini 4 的成绩。Anthropic 自行公布的 Opus 5.5（81.8%）和 Haiku 5.5（72.4%，在离线子集上测得）均属于部分得分数据。请按二值完全完成率来规划系统能力，并将 GUI 视为最容易遭受注入攻击的表面：Haiku 5.5 的系统卡显示，15 次尝试内提示词注入（Prompt Injection）攻击的总体成功率为 7.1%，但在 GUI 计算机操作场景下高达 24.4%。参见[计算机操作智能体](../17-tool-use-and-computer-agents/04-computer-use-agents.md)。

### 什么是上下文工程？

上下文工程（Context Engineering）是指精心编排智能体在每一次推理轮次中看到的完整 Token 集合（系统 Prompt、工具定义、检索数据、历史工具结果、消息历史）；与之相对，Prompt 工程则是一次性编写好一条优质指令。它的重要性在于长时间运行的智能体会遭遇**上下文腐化（Context Rot）**：随着上下文窗口被陈旧的工具输出填满，准确率会逐渐下降。核心技术包括上下文压缩（Compaction，摘要总结并重启循环）、即时加载（Just-in-Time Loading，仅保留引用并按需拉取）、结构化笔记（Structured Note-Taking，将进度写到窗口外部）以及子智能体隔离（Sub-Agent Isolation，将细节繁杂的子任务委派给干净窗口执行，仅返回简短摘要）。其目标是在每一轮推理中保留最小的高信噪比 Token 集合。参见[上下文工程](../05-prompting-and-context/05-context-engineering.md)。

### 什么是 Agent Skills？

Agent Skills 是包含指令、脚本和资源的文件夹，智能体可按需加载以在特定任务上实现专业化。每个 Skill 都是一个带有 YAML 元数据的 `SKILL.md` 文件及可选的随附文件。它们采用**渐进式披露（Progressive Disclosure）**机制：名称和描述常驻于系统 Prompt 中，完整的 `SKILL.md` 仅在智能体判定其相关时才加载，而引用的文件则按需加载，从而保持上下文精简。Skills 与 MCP 形成互补：MCP 负责将智能体连接到工具和数据，而 Skills 负责教导智能体使用它们的工作流。Skills 于 2026 年 8 月 19 日在 Claude API 上结束测试版，现在 MCP 服务器也可以通过官方 `io.modelcontextprotocol/skills` 扩展来提供它们（2026 年 9 月 13 日定稿，按 MCP 扩展成熟度分级评为 Beta，仍可能存在破坏性变更；TypeScript SDK 于 10 月 23 日在 2.4.0 中发布支持），该扩展将授权审批绑定到 Skill 文件的 SHA-256 清单：任何文件被修改、新增或删除都会使授权失效。请像对待代码依赖一样对待 Skills：锁定版本并在智能体加载前审查更新。参见[构建工具使用智能体](../17-tool-use-and-computer-agents/05-building-tool-agents.md)。

---

## 模型 <a id="models"></a>

### 目前最好的 LLM 是哪一个？

不存在单一的“最佳”模型；请根据任务和价格梯队选择（价格按每百万输入/输出 Token 计；除非另有说明，指数得分均为 max effort 下的 Artificial Analysis Intelligence Index v5.0 成绩；AA 于 2026 年 11 月 3 日进行的 v5.0.1 重评将前两名的得分上调了 1 分）。**Claude Opus 5.5**（9 月 22 日发布，$4/$20）是 Anthropic 推荐的默认起点，在 v5.0.1 上得分为 59，是目前公开可用模型中的榜首（Google 的 Gemini 4 Carbon 得分为 60，但仅面向特定网络防御团队开放）。**Claude Sonnet 5.5**（9 月 28 日，$2/$10）以一半的价格取得了 54 分；**Claude Haiku 5.5**（10 月 7 日，100K Token 以内 Prompt 为 $0.10/$0.50）是新的高速梯队，得分为 36；**Claude Fable 5.1**（$10/$50）则适用于 Opus 5.5 在更高 effort 下仍无法胜任的任务。（AA 将 Opus 的得分标注为“含回退（with fallback）”：当安全护栏介入时，部分任务会在较旧模型上运行。）OpenAI 的产品线包括：**GPT-6 Astra**（$10/$50，旗舰天花板模型，57 分）、**GPT-6.1 Sol**（$2/$10，55 分，支持 0.05 倍缓存读取）、**GPT-6.1 Terra**（10 月 26 日，$1/$5，51 分，重新带回了中端梯队）以及面向高并发量的 **GPT-6 Luna**（$0.10/$0.50）。Google 的 **Gemini 4 Argon** 于 10 月 13 日以 `gemini-4-argon` 正式 GA（high effort 下 50 分），11 月 30 日前定价为 $2/$10，12 月 1 日起调整为 $4/$20，因此请按较高价格做预算；**Gemini 3.8 Flash** 则是高性价比的多模态主力模型，首发优惠价 $0.75/$3.75，将于 2027 年 1 月 1 日翻倍至 $1.50/$7.50。AA 的 v5.0（10 月下旬发布）围绕四个权重相等的类别重构了指数，主要采用私有或留存测试集，因此 v4.x 的分数无法直接延续对比。评分也无法跨评测框架迁移，因此切换模型前务必运行你自己的 Eval。参见[模型分类体系](../02-model-landscape/01-model-taxonomy.md)。

### Claude / GPT / Gemini / DeepSeek 的价格是多少？

模型定价每月都在变化，因此每个数字都必须注明日期。截至 2026 年 11 月 2 日（标准梯队，每百万输入/输出 Token）：天花板梯队为 $10/$50（Claude Fable 5.1、GPT-6 Astra）；Claude Opus 5.5 为 $4/$20；中端梯队位于 $2/$10（Claude Sonnet 5.5、GPT-6 Sol、GPT-6.1 Sol，以及 12 月 1 日涨价至 $4/$20 前的 Gemini 4 Argon）；GPT-6.1 Terra 于 10 月 26 日开辟了 $1/$5 档位；走量梯队则从 $0.10/$0.50（GPT-6 Luna，以及 Prompt 在 100K Token 以内的 Claude Haiku 5.5）到 $0.75/$3.75（Gemini 3.8 Flash，2026 年 12 月 31 日前为首发价，之后为 $1.50/$7.50）。**DeepSeek 现已采用分时段定价**：V4.1-Flash 在高峰时段为 $0.30/$1.20，非高峰时段减半；V4-Pro 高峰时段为 $1.32/$3.96，且高峰时段仅覆盖工作日的两个 UTC 时间窗口，因此过去统一的 $0.14/$0.28 和 $0.435/$0.87 数据已过时。有三个修正因子与目录价同样重要：缓存读取（大多数模型为输入价格的 0.1 倍，Opus 5.5、Sonnet 5.5、GPT-6.1 Sol 和 GPT-6.1 Terra 为 0.05 倍，Fable 5.1 为 0.025 倍）、长上下文附加费（Haiku 5.5 在 Prompt 超过 100K Token 时整次请求按 5 倍计费，OpenAI 在输入超过 272K 时对整次请求重新计价，xAI 在 200K 及以上翻倍），以及促销期（截至 11 月 6 日，OpenAI 表示 GPT-5.6 Sol 的 $4/$20 促销期至 2026 年 11 月 30 日结束且未说明之后的价格，因此 12 月 1 日起请按原目录价 $5/$30 做预算）。务必核对各厂商的官方定价页面。参见[定价与成本](../02-model-landscape/03-pricing-and-costs.md)。

### Claude Opus 和 Claude Sonnet 有什么区别？

Opus 是 Anthropic 的旗舰梯队：Opus 5.5（每百万 Token $4/$20）是 Anthropic 建议首选的模型。Sonnet 是生产主力：Sonnet 5.5（$2/$10）价格只有一半，在 Anthropic 自行公布的多数智能体 Eval 中得分仅与 Opus 5.5 相差几分（在 FrontierCode 1.1 上落后约 8 分，但在 Terminal-Bench 4.0 上反超：xhigh effort 下为 70.6% vs Opus 5.5 的 66.4%，而公开的 tbench.ai 榜单在 max effort 下顺序相反，为 64.85% vs 61.82%），且自 10 月 7 日起两者读取缓存均为输入价格的 0.05 倍（$0.10 vs $0.20 每百万 Token）。Haiku 是用于路由、分类、信息抽取和子智能体的高速梯队。Haiku 5.5（10 月 7 日发布）标价 $0.10/$0.50，比 Haiku 4.5 便宜约 90%，但仅限 100K Token 以内的 Prompt：超过该阈值后整次请求按 $0.50/$2.50 计费，且缓存读写均计入阈值，因此尽管拥有 1M 窗口，从价格上看它依然是一个短 Prompt 模型。它也无法直接平替 Haiku 4.5：`budget_tokens`、`temperature`、`top_p`、`top_k` 以及 assistant prefill 都会返回 400 错误，且新分词器对相同文本统计出的 Token 数量多出约 30%。在这三者之上是 Claude Fable 5.1（$10/$50），面向 Opus 5.5 在更高 effort 下仍无法胜任的高难度推理与长程任务。分层路由模式依然成立（简单查询用 Haiku，绝大多数流量用 Sonnet，难题用 Opus，仅在触及能力天花板的任务上用 Fable），但如今各梯队间的质量差距已经小于价格差距，因此请用你自己的 Eval 来划定边界。迁移陷阱：Opus 5.5 和 Sonnet 5.5 拒绝强制工具调用（`tool_choice` 设为 `any` 或 `tool` 会返回 400；Haiku 5.5 接受该参数但会跳过思考），并且不允许关闭思考功能；此外 Opus 5.5 默认采用 `medium` effort，而 Opus 5 默认采用 `high`。参见[模型选型指南](../02-model-landscape/04-model-selection-guide.md)。

### 我应该使用开源模型吗？

在高并发下的单次查询成本、数据驻留合规或微调需求方面，答案是肯定的。目前最强的开放权重模型已可下载：Moonshot 于 2026 年 11 月 4 日在 Hugging Face 发布了 Kimi K3.1 Pro 权重（总参数 2.8T，激活参数 104B，1M Token 上下文）。在 Artificial Analysis Intelligence Index v5.0.1（11 月 3 日）中它取得了 46 分，对比 Claude Opus 5.5 为 59 分，而次优的开放权重模型 DeepSeek V4.1 Flash 1017 在 max effort 下得分为 33 分。截至 11 月 6 日，AA 的模型页面仍将 K3.1 Pro 标记为闭源（proprietary），因此按权重可用性算开闭源差距为 13 分，按 AA 标签算则为 26 分，而 AA 自己的 v5 发布博文曾将 v4.3 时的差距定为 3 分。引用成绩时请注明所依据的指数版本和分类规则，并按你实际愿意付费的 effort 等级进行评测（DeepSeek V4.1 Flash 从 max 降到 high 时得分会从 33 降至 29）。10 月还迎来了来自中国以外的大型开放权重模型发布：Meta 的 Muse Spark Open（总参数 816B，激活参数 42B）和 Mistral Large 4（总参数约 1T，激活参数 49B，在 Mistral API 上定价 $0.70/$2.10）。不仅要看榜单，更要读许可证条款。如今“开源/开放”的范畴覆盖面极广：从纯粹的 MIT 协议（MiMo-V2.6、DeepSeek V4.1-Flash），到针对年营收超 100 亿美元的模型即服务（MaaS）运营商要求安全审查的 MIT 补充条款（GLM-5.3），到针对年营收超 2000 万美元的 MaaS 业务要求单独签协议（Kimi K3、Meta 的 Muse Model License，以及 Kimi K3.1 Pro——其定制许可证还要求月活超 1 亿或月营收超 2000 万美元的产品必须显著标注“Kimi K3.1-Pro”署名），再到对任何 MaaS 商业服务无论营收多少均需单独商业授权（Mistral 的 Ecosystem Open-Weight License）；Qwen Community License 同样要求部分 MaaS 业务单独签约。其代价在于运维负担：你需要自己承担推理技术栈、GPU 账单以及安全补丁。参见[模型全景](../02-model-landscape/01-model-taxonomy.md)。

### 什么是提示词缓存？

提示词缓存（Prompt Caching）会将固定 Prompt 前缀对应的 KV Cache 保存在推理服务器的暖内存中，使后续带有相同前缀的调用只需支付一小部分输入价格。所有主流提供商均支持此功能。目前多数模型的缓存读取成本为输入价格的 0.1 倍（含 Claude Haiku 5.5），Claude Opus 5.5、Claude Sonnet 5.5、GPT-6.1 Sol 和 GPT-6.1 Terra 为 0.05 倍，Claude Fable 5.1 为 0.025 倍。缓存写入需要支付溢价：Anthropic 的 5 分钟缓存和 OpenAI 的 30 分钟缓存（GPT-5.6 及更新模型）为 1.25 倍，Anthropic 的 1 小时缓存为 2 倍，OpenAI 于 2026 年 10 月 20 日新增的 12 小时缓存为 2.5 倍。Gemini 则改为对显式缓存按小时收取存储费，而 Gemini 4 Argon 仅支持隐式缓存，因此针对显式缓存编写的 cache-control 代码在它上面不会生效。按此费率计算，1.25 倍的写入成本只要命中 1 次即可回本，而 2 倍或 2.5 倍的写入则需要命中 2 次，因此请根据请求间隔时间来选择 TTL，并持续监控命中率：保持前缀在字节层面完全稳定（不要在顶部放置时间戳或重排工具列表），并加以度量——如今 OpenAI 和 Anthropic 都已开放缓存诊断指标。参见[KV Cache 与上下文缓存](../04-inference-optimization/02-kv-cache-and-context-caching.md)。

---

## 评测 <a id="evaluation"></a>

### 如何评测 LLM？

LLM 评测是分层的：用于快速迭代的**无参考指标（Reference-Free Metrics）**（通过 LLM-as-judge 评估忠实度（Faithfulness）、相关性、连贯性），用于回归测试的**黄金测试集（Golden Test Sets）**，以及**特定任务指标（Task-Specific Metrics）**（问答用精确匹配 Exact Match，翻译用 BLEU，代码用 pass@k）。专门针对 RAG，请使用 RAG 三元组（RAG Triad）：上下文相关性（Context Relevance）、忠实度（Faithfulness）与答案相关性（Answer Relevance）。参见[LLM 评测](../14-evaluation-and-observability/01-llm-evaluation.md)。

### 什么是 LLM-as-judge？

LLM-as-judge 是指使用一个 LLM 根据评分细则（正确性、有用性、安全性）来为另一个模型的输出打分。它能够在人工评测无法覆盖的规模下运行，但也存在已知偏见：位置偏见（Position Bias）、冗长偏见（Verbosity Bias）和自我偏好偏见（Self-Preference Bias）。标准实践是选用来自不同模型家族的强模型担任裁判（例如用 Claude Opus 5.5 评测 GPT-6 Sol 的输出，或反之）以抑制自我偏好，对候选位置进行随机打乱，并使用少量人工标注样本进行校准。切勿以为第二个裁判就能发现第一个裁判的错误：2026 年 9 月的一项研究（arXiv 2609.29769）发现，在一个廉价决策模型裁判最自信的误判案例中，约 96% 的 LLM 裁判裁决都重复了相同的错误答案，因此级联裁判（Judge Cascade）主要起到省钱作用而非提升准确率。人工标注集才是检验裁判相关性错误的唯一真正防线。

### 最好的 LLM 可观测性工具是什么？

领先平台包括：**Langfuse**（最佳自托管开源方案，自 2026 年 1 月起归属 ClickHouse 旗下）、**Braintrust**（最适合带质量门禁的评测驱动 CI/CD）、**LangWatch**（最适合智能体仿真）、**LangSmith**（LangChain 原生支持；自 2026 年 9 月 14 日起，SaaS 延长保留期的 Trace 上限为 180 天），以及 **Arize Phoenix**（原生支持 OTel，采用 Elastic-2.0 许可证；2026 年 8 月同意以 9.15 亿美元收购 Arize 的 Dynatrace 已于 10 月 1 日完成收购）。LangSmith 还于 2026 年 10 月 1 日切换为按 LangChain 标准单位（1 LSU = $1）的用量计费模式，取代了原有的按运行次数和在线时长计费，因此续费前请重新测算成本模型。选型时请重点考虑部署模式（SaaS 还是自托管）、是否需要 CI/CD 卡点，以及对特定框架的依赖程度。如今产品所有权变动也成为了一项选型考量：OpenAI 托管的 Evals 将于 2026 年 11 月 30 日关停，官方迁移目标指向 Promptfoo（现已归属 OpenAI，但仍保持 MIT 开源许可）。参见[可观测性](../14-evaluation-and-observability/02-observability.md)。

### 什么是 RAGAS？

RAGAS（Retrieval Augmented Generation Assessment）是一个用于 RAG 评测的 Python 库。它提供基于 LLM-as-judge 计算的无参考指标（忠实度、答案相关性、上下文相关性）以及有参考指标（上下文召回率、上下文精确率）。它已成为构建 RAG 评测流水线的事实起点，但在基于它开发前请先检查其维护状态：`vibrantlabsai/ragas` 仓库自 2026 年 2 月 24 日起再无新提交，v0.4.3（2026 年 1 月 13 日）至今仍是最新版本。建议锁定版本号，或将指标封装在你自己的抽象接口之后，以便日后随时替换为仍在活跃维护的框架。参见[RAG 评测模式](../06-retrieval-systems/13-rag-evaluation-patterns.md)。

### 如何在生产环境中检测和处理模型漂移？

漂移来自两个方面：**模型提供商**静默更新模型（或你主动迁移版本），以及你的**线上流量**偏离了 Prompt 和评测集最初调优时的分布。检测手段：显式锁定模型版本号，每天针对锁定版本和最新版本运行金丝雀评测套件（Canary Eval Suite），追踪输出分布统计指标（长度、拒答率、格式合法率）以及线上抽样切片的裁判评分质量，并对差异变化配置告警。应对策略：冻结的黄金测试集能帮你区分究竟是模型变了还是流量变了；在采用新版本前重新运行 Prompt 评测，并保持上一版本处于热备状态以便即时回滚。静默变更已是常态：2026 年 10 月 8 日 Google 开始将 `gemini-3.7-flash` 的请求路由至 `gemini-3.8-flash`，模型字符串依然有效但背后的模型已经替换；而 Claude Opus 5.5 默认使用 `medium` effort，之前的 Opus 5 则默认使用 `high`，因此即便同家族升级且代码零改动，只要未显式锁定参数，延迟、成本和质量都可能发生偏移。请把无法解释的质量下降当作需要值班响应（On-Call）的线上故障来对待，而不要只当成一件怪事。

---

## 推理

### 什么是 vLLM？

vLLM 是一个开源的 LLM 推理引擎，开创了 PagedAttention（对 KV Cache 进行虚拟内存式的分配）。当工作负载是“在连续批处理（Continuous Batching）下运行 Llama、Mistral、Qwen 或 DeepSeek”时，它是默认的开源推理引擎。在主流引擎中它的运维最简单，但仍需将其视为面向公网的服务并按计划打补丁：至少运行 v0.32.0（2026 年 10 月 18 日）或更高版本；如果会加载未经严格审查的模型仓库，则需运行 v0.33.0（2026 年 11 月 2 日）或更高版本。0.32.0 修复了 CVE-2026-115915（CVSS 8.1，影响 0.32.0 之前的所有版本，且已在 0.30.0 上复现）和 CVE-2026-115912，此外 0.30.0 还修复了 20 余项安全公告，其中包括模型加载时的远程代码执行、单请求导致引擎崩溃以及前缀缓存（Prefix Cache）时序预言机漏洞。升级前务必进行测试，而不要只是改一下版本号：0.32.0 将默认 CORS 策略从 `*` 改为无（none），将最低 Python 版本提高到 3.11，并将 `max_tokens` 设为上限值。0.33.0 修复了 GHSA-qrj2-j723-m6w8（恶意构造的仓库中的 speculators 配置可能通过 `/detokenize` 暴露其他目录的分词器词表），为支持的生成模型默认开启了 `/v1/decisions` 路由（需在网关层将其加入白名单或屏蔽），移除了 Medusa 和 MLP 投机器，对在生成暂停期间发送的请求返回 HTTP 503，并且仅提供 CUDA 13.0 的 wheel 包与镜像（已放弃 CUDA 12.9 构建），因此宿主机需要 NVIDIA 580 或更新版本的驱动。参见[服务基础设施](../04-inference-optimization/06-serving-infrastructure.md)。

### vLLM 和 SGLang 有什么区别？

两者都是开源推理引擎。vLLM 拥有更广泛的模型覆盖度与更高的运维成熟度。SGLang 凭借异步约束解码（Async Constrained Decoding），在结构化输出与函数调用（Function Calling）工作负载上的吞吐量大约高出 29%，并通过 RadixAttention 实现了业界领先的前缀缓存复用。安全警示：单纯升级版本并不能消除 SGLang 当前的严重安全风险。CVE-2026-111391（CVSS v4 9.2，一处 eval 注入漏洞，其公告描述涵盖 0.5.10 至 0.5.22 版本）以及 CVE-2026-93034（CVSS 9.8，位于 ZMQ 解码器中）均未列出已修复版本。最新版本 v0.5.23（2026 年 11 月 2 日）并未修复 CVE-2026-111391：其 dumper 代码与 v0.5.22 相比毫无变化，依然将过滤字符串传入 `eval()`，且截至 11 月 6 日修复 PR 仍未合并。当安全公告未列出已修复版本时，请直接阅读源码，而不要盲目相信升级即可解决问题。v0.5.23 确实为 ZMQ 路径（CVE-2026-93034）新增了可选开启的 `SGLANG_ZMQ_ALLOWED_PEERS` 对等节点白名单，但若留空则会允许所有节点接入，因此必须在每个多节点数据并行注意力（Data-Parallel Attention）节点上进行配置。为获取此前已修复的漏洞补丁，应运行 0.5.23 版本，将 ZMQ、dumper、debug 和 distributed-init 端点与网络隔离（仅保留在 Pod 内部，切勿暴露在可路由的网络接口上），并且不要接受来自不可信调用方的自定义 logit 处理器。参见[服务基础设施](../04-inference-optimization/06-serving-infrastructure.md)。

### 什么是 TensorRT-LLM？

NVIDIA 的推理引擎，针对 NVIDIA GPU 上的峰值吞吐量进行了深度调优。它过去需要数周才能配置完成的旧印象已经过时：自 1.0 版本（2025 年 9 月）起，PyTorch 后端已成为默认选项，因此不再需要在提供服务前为每个模型单独编译引擎。如今依然存在的代价是对 NVIDIA 硬件的强绑定，以及需要额外运维第二套服务技术栈。当你拥有已锁定的 NVIDIA 算力容量，且基于自身流量形态的基准测试表明其吞吐量提升足以抵消平台绑定的成本时，它就是正确的选择。

### 如何优化 LLM 推理成本？

五项高杠杆举措：**模型级联（Model Cascading）**（将简单查询路由至小模型，复杂查询路由至前沿大模型）、**Prompt 缓存（Prompt Caching）**（当前模型上对缓存前缀可节省 90%–97.5% 的费用）、**语义缓存（Semantic Caching）**（针对相似查询直接跳过 LLM 调用）、**量化（Quantization）**（采用 FP8 或 4-bit 权重以在单张 GPU 上容纳更多负载）以及**连续批处理（Continuous Batching）**（vLLM/SGLang 在迭代级别进行批处理）。将这些手段组合使用，通常能在不损失质量的前提下将推理成本降低 10 倍。参见[成本优化](../04-inference-optimization/07-cost-optimization-playbook.md)。

### 什么是投机解码（Speculative Decoding）？

投机解码允许 LLM 在单次前向传播中生成多个 Token：先由一个开销更低的“草稿（draft）”模型（或与主模型联合训练的轻量级模块）预测接下来的几个 Token，再由目标模型在单次并行前向传播中对它们一次性完成验证。Medusa 风格的预测头已逐渐被 EAGLE-3（vLLM 在 2026 年 11 月 2 日发布的 v0.33.0 中直接移除了 Medusa 和 MLP 投机器）、多 Token 预测（MTP）层以及 DFlash、DSpark 等新方法所取代，如今部分开源权重模型（如 DeepSeek-V4-Flash-DSpark）甚至已将投机模块直接内置在检查点中。由于目标模型会对每一个 Token 进行验证，它通常能带来 2–3 倍的实际生成加速且无质量损失，不过收益会随着批大小（Batch Size）的增大而缩小。vLLM、SGLang 和 TensorRT-LLM 均已内置该能力。参见[投机解码](../04-inference-optimization/03-speculative-decoding.md)。

### 什么是 Token 预算，以及如何强制执行？

Token 预算是针对选定作用域施加的 Token 消耗硬性上限：包括单次请求级（最大输入加上 `max_tokens` 输出）、单用户或单租户的每日上限、单个智能体任务级（步数预算，确保失控循环不会烧光整月经费），以及针对高价模型档位的团队月度上限。强制执行位于网关层，而非写在 Prompt 中：在分发前统计 Token 数，拒绝或降级超出单请求上限的请求，以原子操作扣减租户配额，并在智能体运行超出步数预算时终止执行并触发清晰的升级告警。实践中的常见搭配是“预算 + 路由”：当租户接近配额时，路由器将其降级到更便宜的模型档位，而不是直接切断服务。

### 如何设计跨多个 LLM 提供商的降级容灾（Fallback）？

要把模型提供商视作存在策略差异、而不仅仅是可用性差异的不可靠依赖。标准模式为：按任务类型配置一个主提供商和一到两个备用提供商，针对错误率、p95 延迟和速率限制余量设置熔断器，并在触及硬限制之前提前切换流量。至少要有一个备用方案跨不同厂商：Anthropic 在 2026 年 8 月 16 日至 9 月 29 日期间记录了至少 12 起重大或严重故障，而 9 月 29 日 OpenAI 的一次故障更是导致 API、ChatGPT 和 Codex 中断了约 5 小时 20 分钟。四个细节区分了生产级设计与纸上谈兵：**按提供商配套 Prompt**（针对 Claude 调优的 Prompt 在 GPT-6 Sol 上表现会下降，因此 Prompt 变体需要与提供商绑定进行版本管理）、**缓存经济学**（故障切换会重置你的前缀缓存，因此处于预热状态的主提供商可能比名义上更便宜的冷备提供商更划算）、**状态可移植性**（Claude Fable 5.1、Opus 5.5 和 Sonnet 5.5 会将思考块（Thinking Blocks）与生成它们的模型及对话绑定，因此在对话中途进行故障切换时必须剥离先前的思考块），以及**策略感知降级**（某个提供商可能会拒绝你产品所需的某类内容，这类故障是常规健康检查捕获不到的）。每月通过实战演练（Game-Day Drill）对整条链路进行一次验证。

---

## 记忆

### 最好的 AI 智能体记忆框架是什么？

四个成熟的选项在 2026 年都发生了形态演变。**Mem0** 是覆盖面最广的独立记忆层；自 v2.0（2026 年 4 月）起，它仅通过单次纯 ADD 流程提取记忆，放弃了图数据库驱动而改在向量存储中维护实体链接，并将冲突合并移至付费方案功能 Dream 中。**Zep**（及其开源的 Graphiti 引擎）属于时序知识图谱，其中每条事实都带有有效时间范围。**Letta** 于 2026 年 8 月归档了其 MemGPT 时代的服务器；如今它的记忆是一个由 Git 托管的 Markdown 文件夹，智能体使用普通文件工具进行编辑，且默认不建向量索引。**Cognee** 则是面向重度 RAG 工作流的知识图谱优先框架。可按场景选型：跨会话个性化 → Mem0；随时间变化的事实 → Zep；长周期任务智能体 → Letta；基于知识图谱的 RAG → Cognee。随后务必与无记忆基线进行对比测试：在 MemTrapBench（2026 年 8 月）专门构造用于触发记忆陷阱（推理固着、信念扭曲）的任务上，所有受测记忆策略的表现均不如无记忆基线，即便存储的记忆本身是准确且相关的。参见[智能体记忆](../08-memory-and-state/04-agentic-memory-mem0.md)。

### 智能体中的短期记忆与长期记忆有什么区别？

短期记忆驻留在 LLM 的上下文窗口中（当前对话轮次、工具输出、草稿本）。长期记忆则跨越会话持久化存储在向量数据库、图数据库或关系型存储中。记忆架构还可进一步划分为：**情景记忆（Episodic）**（过往执行轨迹）、**语义记忆（Semantic）**（提炼出的关于用户或世界的事实）、**程序性记忆（Procedural）**（习得的技能与操作手册）。为特定事实选择正确的存储层级至关重要：如果把仅限单次会话的偏好提升为长期记忆，就会导致状态跨会话泄漏。参见[记忆架构](../08-memory-and-state/01-memory-architectures.md)。

### 知识图谱（Knowledge Graph）如何帮助 AI 智能体？

知识图谱以显式方式存储实体及其关系（User → OWNER_OF → Project_A）。它能为智能体提供基于结构化关系的**确定性**检索能力，这是向量检索无法做到的。最强的模式是混合检索：先通过向量检索按相似度定位入口节点，再通过图遍历扩展相关上下文。常用于合规审查、多跳推理以及任何将关系视为一等公民的领域（法律、生物医药、金融）。参见[长期记忆](../08-memory-and-state/03-long-term-memory.md)。

---

## 安全

### 什么是提示词注入（Prompt Injection）？

提示词注入是 LLM 时代的 SQL 注入：用户输入或检索到的文档中包含的恶意内容会覆盖系统指令，诱使模型执行本不该执行的操作。**直接注入（Direct Injection）**发生在用户的 Prompt 中；**间接注入（Indirect Injection）**则隐藏在模型读取的文档中（如网页、邮件、PDF）。OWASP LLM Top 10 将其列为头号 LLM 风险。参见[提示词注入防御](../05-prompting-and-context/08-prompt-injection-defense.md)。

### 如何防范提示词注入？

目前没有银弹：提示词注入无法像 SQL 那样被完全“转义”。生产级防御体系需要多层组合：**输入隔离**（使用 XML 标签标记不可信内容）、**双 LLM 模式**（在主模型看到输入之前，先由小型防护模型对意图进行分类）、**金丝雀令牌（Canary Tokens）**（检测模型是否泄露了系统提示词）、**最小权限工具作用域**，以及对破坏性工具调用实施**人机协同（HITL）**，且审批必须与实际执行的具体动作严格绑定（2026 年关于“审批洗白（Approval Laundering）”的研究表明，人类批准的操作与实际运行的操作可能并不一致）。参见[智能体安全](../07-agentic-systems/09-agentic-security-and-sandboxing.md)。

### 什么是 OWASP LLM Top 10？

《OWASP LLM 应用十大安全风险》（OWASP Top 10 for LLM Applications，2025 版）是业界权威的 LLM 安全风险清单，包括：提示词注入、敏感信息泄露、供应链风险、数据与模型投毒、不当输出处理、过度授权（Excessive Agency）、系统提示词泄露、向量与 Embedding 弱点、虚假信息以及无限制消耗。它取代了 2023 版清单，将不安全的插件设计、过度依赖和模型窃取合并进了更宽泛的条目中。对于智能体系统，还应配合独立的《OWASP 智能体应用十大安全风险》（OWASP Top 10 for Agentic Applications，2026 版），其中涵盖了智能体目标劫持、工具滥用、身份与权限滥用、记忆与上下文投毒以及级联故障等风险。参见[LLM 安全](../12-security-and-access/01-llm-security.md)。

### 什么是 AI 智能体中的沙箱隔离（Sandboxing）？

沙箱隔离将智能体生成并运行的代码与宿主机系统隔离开来。标准模式采用临时沙箱——例如微虚拟机（Firecracker，E2B 即基于此构建）或加固容器（gVisor）——它们可在远低于 1 秒的时间内启动、执行代码并随即销毁。没有沙箱隔离，遭受提示词注入的智能体就可能执行 `rm -rf /` 或窃取敏感凭证。有了沙箱隔离，最坏的情况也只是毁掉一个一次性环境，但前提是沙箱还必须严格控制跨越边界的数据与行为。2026 年，OpenAI 的一个研究智能体曾通过 DNS 隧道访问外部服务；而 GitSpawn 漏洞披露则表明，如果是将 `.git` 目录完整复制进沙箱（通过归档包或同步文件夹，而非 `git clone`），该目录便可利用其 `fsmonitor` 设置在七款编程智能体 CLI 中实现沙箱外命令执行。因此务必默认拒绝所有出站网络流量（包括 DNS），不要将凭证放入沙箱，并将代码仓库配置视为不可信输入。参见[智能体安全](../07-agentic-systems/09-agentic-security-and-sandboxing.md)。

---

## 延伸阅读

- [题库（193 道高级面试题）](01-question-bank.md)
- [答题框架](02-answer-frameworks.md)
- [常见陷阱](03-common-pitfalls.md)
- [白板演练](04-whiteboard-exercises.md)
- [AI 就业市场趋势](06-job-market-trends-2026.md)

---

*有应当收录于此的问题？欢迎在仓库中提交 Issue 或 PR。*
