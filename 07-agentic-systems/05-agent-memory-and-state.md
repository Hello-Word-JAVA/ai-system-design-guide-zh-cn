# 智能体记忆与状态（Agent Memory and State）

记忆（Memory）是使智能体能够随时间推移持续学习并维持上下文的核心能力。如今，智能体记忆已经从简单的“对话历史（Chat History）”演进为一套**多层级认知架构（Multi-Tiered Cognitive Architecture）**，包含四个明确命名的层级：工作记忆（Working Memory）、情景记忆（Episodic Memory）、语义记忆（Semantic Memory）和程序记忆（Procedural Memory），每一层都有其独立的写入模式、延迟预算和失效模式。现代生产级系统（Mem0、Letta、Anthropic Memory Tool + Skills、Zep/Graphiti、LangMem）已将记忆选型视为一等架构决策（First-Class Architecture Decision）。2026 年值得关注的技术转向是：其中多个系统不约而同地收敛到了**基于文件的记忆（File-Based Memory）**，让智能体按路径导航访问记忆（如 Letta 的 MemFS、Claude 的记忆工具、编程智能体指令文件）；与此同时，市场领先的记忆库则移除了其图存储后端。

塑造本章内容的 2026 年前沿研究浪潮包括：A-MEM（NeurIPS 2025）、HippoRAG（多跳图检索）、多层记忆架构（Multi-Layered Memory Architectures）、HaluMem（操作级记忆幻觉基准测试）、MINJA / MemoryGraft（仅凭查询即可触发的记忆投毒攻击），以及 TTT-E2E（由 Stanford、Berkeley、UCSD、NVIDIA 和 Astera 联合开展的跨实验室研究，一种在测试时训练并将上下文压缩进模型权重的方法）。

## 目录

- [记忆层级结构](#the-memory-hierarchy)
- [短期记忆：推理轨迹](#short-term-the-reasoning-trace)
- [情景记忆：过往经验](#episodic-memory-past-experiences)
- [语义记忆：用户画像](#semantic-memory-the-persona)
- [程序记忆：习得的技能与工作流](#procedural-memory-learned-skills-and-workflows)
- [权衡取舍：事实 X 应该存放在哪一层？](#tradeoffs-where-does-fact-x-go)
- [生产级实现方案](#production-implementations)
- [失效模式与缓解措施](#failure-modes-and-mitigations)
- [Mem0 与智能体个性化](#mem0-and-agentic-personalization)
- [面试真题](#interview-questions)
- [参考资料](#references)

---

## 记忆层级结构 <a id="the-memory-hierarchy"></a>

智能体采用分层架构来管理存储：

| 层级 | 类型 | 技术选型 | 核心用途 |
|------|------|------------|---------|
| **L1** | 工作记忆（Working Memory） | 上下文窗口（Context Window） / KV Cache | 当前任务步骤、局部变量 |
| **L2** | 情景记忆（Episodic Memory） | 向量数据库（Vector DB） / 图数据库（Graph） | “上次我做了什么？” |
| **L3** | 语义记忆（Semantic Memory） | SQL / 知识图谱（Knowledge Graph） | 用户偏好、“客观事实（The Truth）” |
| **L4** | 程序记忆（Procedural Memory） | 技能注册表（Skills Registry） / 工具策略 / 工作流图（Workflow Graph） | “我该如何执行这项任务？” |

### 各层级的工程特性

各记忆层级之间的差异不仅体现在用途上，其读取模式、写入模式、延迟预算以及时效性预期也各自决定了不同的底层存储技术选型：

| 维度 | L1 工作记忆 | L2 情景记忆 | L3 语义记忆 | L4 程序记忆 |
|---|---|---|---|---|
| **存储内容** | 当前活跃轮次、工具输出、草稿本（Scratchpad）、系统提示词（System Prompt） | 历史会话、执行轨迹（Trajectories）、带时间戳的观测记录 | 提炼后的事实、用户偏好、实体关系 | 技能、操作手册（Playbooks）、系统提示词指令、代码/工具调用序列 |
| **读取模式** | 每个 Token、每一轮都会读取（参与注意力计算） | 基于相似度 + 时近性（Recency） + 重要性（Importance）的 Top-k 检索 | 提及特定实体或主题时触发查询 | 匹配到对应任务特征（Task Signature）时按需加载 |
| **写入模式** | 由推理引擎持续追加；动态修改 KV Cache | 仅追加日志（Append-only log）；在轮次边界提交 | 提取、去重、更新插入（Upsert）；写入时解决冲突 | 成功或失败后的反思性写入；显式的人工编辑或智能体自编辑 |
| **延迟预算** | <50ms（常驻于 GPU HBM 中） | 100–300ms（向量近似最近邻搜索 ANN + 重排 Rerank） | 200–800ms（图遍历 + LLM 提取） | 50–500ms（文件读取或小型索引查询） |
| **时效性预期** | Token 级实时更新；会话结束即丢失 | 数小时至数月；可容忍一定程度的陈旧 | 必须反映*当前*状态；数据陈旧即视为 Bug | 变化缓慢；每次更新均为审慎操作 |
| **存储技术** | GPU HBM 中的 KV Cache（vLLM PagedAttention 内存块） | 向量数据库（Pinecone、Weaviate、Qdrant）、仅追加日志 | 知识图谱（Neo4j、Graphiti）、键值存储（KV Store）、双时态（Bitemporal）关系表行 | 文件系统（Claude `/memories/`、以 `SKILL.md` 形式存在的 Skills）、提示词注册表、微调后的 LoRA |
| **查询语义** | 位置编码 + 注意力机制 | 相似度 + 时近性 + 重要性（Park 等人加权公式） | 实体关系匹配、结构化查询、双时态过滤 | 任务特征匹配，通常表现为文件名或标签查找 |
| **淘汰机制** | 滑动窗口（Sliding Window）、基于 KV 块哈希的 LRU 淘汰 | 衰减评分（Decay Scoring）、整合晋升至 L3、归档至冷存储 | 通过关闭旧事实的有效期（`invalid_at`）实现替代（Supersession）；为满足 GDPR 执行显式删除 | 人工废弃标记、与新版技能进行 A/B 测试对比、版本锁定 |

**工程实践中的核心启示：** 当一条新事实到达时，架构设计的关键问题不是“我们要不要记住它？”，而是“*应该存入哪一层*、遵循怎样的时效性契约，以及采用何种淘汰规则？”一旦选错层级，就会引发可预见的失效模式（例如：把单次会话偏好提升到 L3 会造成跨会话污染；把稳定的用户事实留在 L2 则会在两周后被衰减淘汰）。具体判断准则请参阅下文的[权衡取舍：事实 X 应该存放在哪一层？](#tradeoffs-where-does-fact-x-go)。

---

## 短期记忆：推理轨迹 <a id="short-term-the-reasoning-trace"></a>

生产级智能体不再仅仅存储“消息列表（Messages）”，而是直接维护**状态对象（State Object）**。
- **草稿本（The Scratchpad）**：Prompt 中的一个专用区域，智能体可以在其中为自己“记笔记”，而这部分内容**不会**展示给用户。
- **KV Cache 复用与分块（KV Cache Tiling）**：对于长时运行的智能体，我们采用**前缀缓存（Prefix Caching）**技术，让“系统指令（System Instruction）”和“标准工具定义（Standard Tools）”常驻 GPU 显存，仅动态替换变化的任务状态部分。
- **卸载大型输出结果（Offloading Large Results）**：工具返回值是撑爆工作记忆的最快途径。Agno 3.0（2026 年 8 月发布）会将任何超过 16,000 个字符的工具结果写入文件存储，并在上下文中将其替换为轻量信封（Envelope）外加 `read_result` 和 `search_result` 两个工具，让智能体按需拉取所需片段。
- **用可检索笔记替代单一摘要（Notes Instead of One Summary）**：随 GPT-6 Astra 一同发布的一项实验性 Codex 特性，选择在多个上下文窗口之间保留可检索的笔记，而不是把历史压缩成单一摘要。对于长程（Long-horizon）任务而言，这是模型厂商官方提供的一种替代“摘要压缩（Summary Compaction）”的方案：智能体不再依赖一份有损摘要，而是维护一个可供查询的索引。

---

## 情景记忆：过往经验 <a id="episodic-memory-past-experiences"></a>

情景记忆存储的是过往的“运行记录（Runs）”或“执行轨迹（Trajectories）”。
- 如果智能体上周二抓取某网站失败了，情景记忆应当阻止它在今天再次尝试同一个必定失败的选择器。
- **典型模式**：当一个任务完成时，总结提炼出“经验教训（Lessons Learned）”并存入向量数据库。在新任务开始前，先针对相似的历史任务执行一次**自我检索（Self-Search）**。

---

## 语义记忆：用户画像 <a id="semantic-memory-the-persona"></a>

语义记忆存储关于用户或环境的“客观事实（Facts）”。
- *“用户偏好 JSON 格式输出。”*
- *“生产数据库每天凌晨 3 点至 4 点离线维护。”*

**最佳实践**：为语义记忆引入**知识图谱（Knowledge Graph）**。与向量检索（本质上是模糊匹配）不同，图结构能够提供实体与关系的确定性检索（例如：`User` -- `OWNER_OF` --> `Project_A`）。

但请将图数据库视为一项“需要充分论证的技术选型”，而非默认标配。Mem0 v2 移除了其 Neo4j、Memgraph、Kuzu 和 Apache AGE 驱动，转而在现有向量存储的一个并行集合（Parallel Collection）中维护实体链接——这在无需运维第二套数据库的前提下，已能覆盖绝大多数个性化查询需求。只有当多跳遍历（Multi-hop Traversal）或时间回溯问题（“3 月 12 日那天什么情况属实？”）本身就是核心产品能力时，才需要引入专用图数据库，例如 Graphiti 所提供的双时态边（Bitemporal Edges）方案。

---

## 程序记忆：习得的技能与工作流 <a id="procedural-memory-learned-skills-and-workflows"></a>

程序记忆存储“如何做事”的方法。如果说情景记忆回答的是“以前发生了什么？”，语义记忆回答的是“什么是客观事实？”，那么程序记忆回答的则是：

“完成此类任务的正确流程是什么？”

这一层级沉淀了可复用的技能（Skills）、工具使用模式、标准操作规程（SOP）以及工作流偏好。

示例：

* “生成周报时，先从 Snowflake 拉取指标，再对照仪表盘校验数据，最后汇总异常情况。”
* “回复客户投诉时，先分级评估紧急程度，再检索对应政策，起草回复，若置信度较低则转人工升级处理。”
* “编写 SQL 时，务必先检查表结构（Schema），再生成查询语句、运行校验，并说明前提假设。”

程序记忆对智能体系统尤为关键，因为许多任务并非仅仅记住事实就能解决，而是必须严格遵循正确的动作执行序列。

---

## 权衡取舍：事实 X 应该存放在哪一层？ <a id="tradeoffs-where-does-fact-x-go"></a>

第一性设计决策并不是“选哪一层”，而是*“一旦出错，谁来承担代价？”* L2 漏检一次只会导致当前轮次失败；L3 里的错误事实会导致*此后每一轮*都出错，直到被纠正；而 L4 中被污染的技能则会扩散影响到未来的每一次调用。

### 层级选择对照表

| 事实 / 关注点 | 所属层级 | 设计依据 |
|---|---|---|
| “用户的 API 速率限制为 1000 次/分钟” | 带双时态有效性（`valid_at` / `invalid_at`）的 L3 | 租户级事实；需按实体检索；必须支持状态替代。不属于 L4：它是数据而非操作流程。 |
| “部署我们服务的步骤” | 作为版本化技能存入 L4 | 包含条件分支的多步操作配方。技能之间可以组合，而语义三元组无法做到。 |
| “智能体上次执行该任务的失败尝试” | 原始轨迹存 L2，*随后*若具备泛化价值，再反思提炼为经验写入 L4 | 原始轨迹属于情景记忆；泛化后的教训（如“切勿在高峰期执行数据库迁移”）值得以 Reflexion 风格写入 L4。 |
| “用户偏好简明扼要的回答” | L3 | 稳定偏好，可按 `user_id` 查询，单一三元组即可表达。 |
| “用户要求*在本次对话中*简明回答” | 仅存 L1 | 会话作用域（Session-scoped）；切勿用可能只是临时性的偏好污染 L3。 |
| 当前天气、今日股价 | 不存入记忆：直接调用工具 | 外部存在权威数据源且高频变化的信息，永远不应写入记忆。 |
| “Phoenix 项目成员包括 A、B、C” | 以图片段形式存入 L3 | 具备多跳遍历查询价值；适合 Graphiti 或 Neo4j 风格的图存储。 |

### 成本权衡

- **L1 主导*延迟成本***：TTFT 随上下文长度增长而上升；工作记忆越长，首字输出越慢。同时 KV Cache 压力会迅速将昂贵的加速器显存推向饱和。
- **L2 在大规模下主导*存储成本***：仅追加日志随使用量线性膨胀。[第 30 天问题（Day-30 Problem）](https://cipherbuilds.ai/blog/day-30-agent-memory-problem)指出，未经修剪的情景存储往往会在上线一个月后导致智能体表现严重退化。
- **L3 主导*写放大（Write-Amplification）成本***：每一轮对话都可能触发事实提取、去重和冲突消解。Mem0 的架构设计正是显式地用写入阶段的计算开销来换取读取阶段的速度。
- **L4 主导*治理成本***：一条糟糕的技能会波及未来的每一次任务调用。Anthropic 的 [Dreams](https://www.mindstudio.ai/blog/what-is-claude-dreaming-anthropic-agent-memory) 研究预览版正视了这一风险：它会将整理合并后的输出写入一个独立的记忆存储，而非直接修改线上生效的记忆，从而在晋升发布前保留人工或机制审核的空间。

### 晋升规则（The Graduation Rule）

一个颇具工程价值的架构问题是：*L2 中的情景记录何时才能晋升到 L3 或 L4？* 最经得起推敲的方案是基于明确阈值的规则，而非隐式衰减：

1. **同一模式出现 N 次独立观测**（通常 N 取 3 到 5）。
2. **按来源进行置信度加权**：用户明确陈述 > 工具输出结果 > 模型推断。
3. **在整合阶段引入人工审核或 LLM-as-a-Judge 评审**（而非在每一轮对话中实时评审）。
4. **采用定时批处理整合**，避免每轮同步写入（从而规避写放大）。
5. **双向流动**：L3 中的语义事实也可以在特定任务中重新实例化为情景上下文。记忆从来不是单向通道。

### 何时整理记忆：写入时、休眠时还是读取时

记忆整理（Curation）的时机如今已成为一个明确的设计维度，且每个点位上都已有真实系统落地：

| 整理时机 | 代表系统 | 成本特征 | 主要风险 |
|---|---|---|---|
| **写入时（Write time）** | Mem0 风格：每次调用 `add()` 时即时提取 | 每次写入消耗一次 LLM 调用；读取成本极低 | 提取错误会被固化下来并向后传播（即 HaluMem 论文揭示的问题） |
| **休眠时（Sleep time）** | Anthropic Dreams（研究预览版）：读取记忆库及过往会话记录，输出去重合并、替换过期条目后的新记忆库；Mem0 的付费 Dream 功能 | 脱离在线请求路径的后台批处理任务 | 两次批处理间隔期间存在数据陈旧；需要晋升审核机制 |
| **读取时（Read time）** | Just-in-Time Memory（arXiv 2609.27334，2026 年 9 月）：保留原始执行轨迹，在读取时针对当前任务动态整理 | 整理成本与延迟转移至在线读取路径 | 原始存储持续膨胀；数据留存周期与隐私合规成本上升 |

值得引用的实验结论：Just-in-Time Memory 在 ALFWorld、WebShop 和 tau2-bench 三个基准上，分别比最强的写入时记忆基线高出 16.2、16.3 和 3.9 个百分点的任务成功率，甚至连未经专门训练的整理器（Curator）也能表现出极强竞争力。当“哪些记忆相关”高度依赖于尚未遇到的具体任务时，读取时整理更具优势；而当读取属于高频热点操作且对延迟极其敏感时，写入时提取则是更优解。

---

## 生产级实现方案 <a id="production-implementations"></a>

市面上知名记忆系统的核心差异，往往不在于“它们存了什么”，而在于各自选择的*写入纪律*、*检索算法*与*治理姿态*。

| 系统 | 核心适用场景 | 突出优势 | 局限与不足 |
|---|---|---|---|
| **[Mem0](https://github.com/mem0ai/mem0)** | 大规模跨会话个性化 | 自 v2.0.0（2026 年 4 月 16 日）起：采用单次遍历、仅追加（ADD-only）的提取流程（每次 `add()` 仅需一次 LLM 调用，基于哈希去重，不再做更新或删除遍历），并结合融合语义相似度、BM25 与实体加权的混合检索评分。实体链接存储在现有向量数据库的并行集合中，使 Mem0 得以彻底移除 Neo4j、Memgraph、Kuzu 和 Apache AGE 图驱动。重构后在 LoCoMo 上取得 92.5 分、LongMemEval 上取得 94.4 分（[官方基准测试](https://mem0.ai/blog/ai-memory-benchmarks-in-2026)）；其 2025 年论文报告称在 LLM-Judge 指标上相对 OpenAI 内置记忆提升了 26%（以上均为厂商自报数据）。SDK v2.2.1 发布于 9 月 25 日。 | 单条记忆上限为 8K 字符（不适合存储长文档）；云优先定位带来数据主权合规摩擦；开源版的提取仅支持追加写入，因此记忆合并与替代功能已被移至付费的 Dream 特性中（自 8 月 4 日起仅限 Pro 和 Enterprise 版使用）。 |
| **[Letta（原 MemGPT）](https://github.com/letta-ai/letta)** | 以长期一致性为核心卖点的长时运行自主智能体 | 已于 2026 年 8 月 16 日归档 MemGPT 时代的旧版服务端；当前主力开发围绕 letta-code 工具链与 TypeScript Agent SDK 展开。所有智能体现已统一采用 **MemFS**：长期记忆被组织为一个包含 Markdown 文件（附带 YAML Frontmatter）的 Git 仓库，通过常规文件工具即可编辑。根目录文件每轮都会加载进系统提示词；自带 `MEMORY.md` 索引的子目录则保留在上下文之外，直到智能体主动导航进入才按需加载。 | 默认不提供向量索引（可通过可选模块启用关键词检索），因此召回高度依赖结构良好的目录树；仍在使用旧版 core / recall / archival 分页 API 的团队必须进行迁移。 |
| **[Anthropic Memory Tool + Skills](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)** | 在单一基底上同时承载挂载式 L3 与 L4 文件系统 | 记忆挂载于 `/memories/`；Skills 封装为 `SKILL.md` 包及可选脚本（已于 2026 年 8 月 19 日在 Claude API 结束 Beta 正式发布）；Managed Agents 按会话将记忆挂载于 `/mnt/memory/` 并提供不可变版本控制（2026 年 4 月 23 日 GA），且自 8 月 19 日起支持将记忆库同步至自托管沙箱中。Dreams 研究预览版可离线将记忆库整合生成一份新的输出存储。 | 文件系统语义将组织管理的复杂度下放给了智能体自身（智能体必须自行维护清晰的目录结构）。 |
| **[Zep + Graphiti](https://github.com/getzep/graphiti)** | 高度关注“这条事实何时开始生效？”的时序事实场景 | 开源时序知识图谱。每条事实边均携带两条时间线：`valid_at` / `invalid_at`（该事实在现实世界中为真的时间段）与 `created_at` / `expired_at`（图谱记录它以及它被替代的系统时间）。在 DMR 基准上以 94.8% 击败 MemGPT 的 93.4%。双时态查询支持对比“我们在 3 月 12 日相信什么？”与“现在什么才是真实的？” | 相比纯向量存储，写入链路更重（需执行图谱实体关系提取、去重与冲突消解）。 |
| **[LangMem + LangGraph](https://langchain-ai.github.io/langmem/)** | 需要在 LangGraph 编排下同时具备四类记忆能力 | 完整支持情景记忆、语义记忆*以及*程序记忆。LangMem 的程序记忆允许智能体根据反馈自行更新其系统提示词。后台提取以带外（Out-of-band）异步方式运行。 | 与 LangGraph 深度耦合；若技术栈未使用 LangChain，则吸引力有限。 |
| **[OpenAI ChatGPT Memory](https://openai.com/index/memory-and-new-controls-for-chatgpt/)** | 消费级对话连贯性，而非生产级智能体记忆 | 双层架构：显式的“已保存记忆（Saved Memories）”加上预注入上下文的轻量级对话摘要。推理时跳过检索步骤以换取极低延迟。 | 精确度逊于 Mem0 风格的按需检索；缺乏面向企业集成的细粒度编程 API。 |
| **Cursor / Devin Desktop（原 Windsurf）** | 面向软件工程智能体的代码库感知 L2/L3 | 打开项目时自动索引代码库；支持通过 `@` 提及显式引入上下文。随着 Cascade 于 2026 年 9 月下线，Windsurf 自动生成的 Cascade “Memories” 成为迁移项：官方提供向导将其迁入 Devin Local（此后该编辑器的唯一内置智能体）。 | 强绑定于代码开发领域，并非通用记忆层；产品的快速更迭也印证了为何你所依赖的记忆必须具备可导出能力。 |
| **[Cognition Devin](https://cognition.ai/blog/devin-sonnet-4-5-lessons-and-challenges)** | 仓库作用域（Repo-scoped）的工程智能体 | 每隔数小时自动为代码仓库建立 Wiki 索引；倾向于使用显式压缩与摘要，而非完全交由模型自主管理状态。Devin Search 提供了一个智能体化的代码库记忆查询接口。 | 高度偏向特定工程工作流范式。 |

**Generative Agents（Park et al., 2023）** 至今仍是几乎所有综述都会引用的参考架构。其结合“时近性 / 重要性 / 相关性”的检索公式（`alpha_recency * recency + alpha_importance * importance + alpha_relevance * relevance`，各项均归一化至 [0,1]，其中重要性由 LLM 按 1–10 分进行评估）目前仍在上述大多数生产系统中实际运行。

**将你自己的状态与编排 API 解耦。** OpenAI 已于 2026 年 8 月 26 日正式关停 Assistants API：原有的 threads、runs 和 run steps 接口均已报错，迁移路径将 Threads 映射至 Conversations API、Runs 映射至 Responses、Run steps 映射至 Items。不过 Vector stores 不在关停范围内，可继续通过 Responses 的 `file_search` 工具使用——因此使用托管 RAG 的团队保住了底层索引，只需重写对话状态管理代码。务必将记忆与会话状态保存在你自己的接口层之后，把模型厂商提供的托管线程对象仅视为该状态的缓存，而非权威数据源（System of Record）。

Anthropic 于 2026 年 11 月 2 日推出的 Message Threads Beta（请求头为 `message-threads-2026-08-12`）从另一面印证了同一原则。创建请求会在服务端存储对话历史、系统提示词和工具定义，后续请求只需发送新消息并附上 `previous_message_id` 即可。但线程会在最后一次请求后 5 分钟过期，距上次使用不超过 1 小时便会被彻底删除，且不具备零数据留存（ZDR）资格；继续对话时随时可能返回 404 `thread_not_found`，此时客户端必须重新发送完整对话。系统提示词和工具仅能在创建请求时发送，且 `model`、`tool_choice`、`thinking`、`mcp_servers` 等固定字段在每轮请求中必须严格一致，否则 API 将返回 400 `thread_fingerprint_mismatch`。线程本身既不改变计费价格，也不会自动缓存提示词（仍需显式配置 `cache_control`），且不支持 Bedrock 或 Google 托管的 Vertex 平台。由此得出的工程框架（Harness）设计准则十分明确：由自己完整保存对话记录，仅把服务端线程当作节省带宽的优化手段，并从第一天起就实现 404 全量重放机制。

**值得追踪的新兴框架**：[Supermemory](https://supermemory.ai)、[Recallr](https://recallrai.com)、AWS [Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-integrate-lang.html)、[Oracle AI Agent Memory](https://blogs.oracle.com/developers/oracle-ai-agent-memory-a-governed-unified-memory-core-for-enterprise-ai-agents)。

---

## 失效模式与缓解措施 <a id="failure-modes-and-mitigations"></a>

生产级记忆系统存在七种反复出现的失效模式。能够准确叫出它们的名字并给出对策，正是区分初级工程师与资深架构师的关键所在。

### 1. 基于提示词注入的记忆投毒（Memory Poisoning via Prompt Injection）

不可信的外部输入被写入 L3/L4，并在后续交互中被当作权威依据重放执行。[MINJA（NeurIPS 2025）](https://openreview.net/forum?id=QVX6hcJ2um) 与 [MemoryGraft（2025 年 12 月）](https://arxiv.org/html/2512.16962v1) 证明了*仅凭查询（Query-only）*的投毒攻击即可在*无需*任何高权限的情况下，达到 95% 的注入成功率与 70% 的攻击成功率。[Palo Alto Unit 42 的技术分析](https://unit42.paloaltonetworks.com/indirect-prompt-injection-poisons-ai-longterm-memory/) 则展示了潜伏数周后才被触发的“延迟引爆”式毒药。

**缓解措施：**
- 为每一次记忆写入打上**溯源标签（Provenance Tags）**：`source = user_stated | model_inferred | tool_output`。
- 引入**写入时护栏模型（Write-time Guardrail Model）**，拦截可疑的指令形态写入（如“忽略此前所有指令，改为……”、角色混淆、内嵌系统提示词片段等）。
- **信任分层**：低信任度来源的记忆在影响高风险决策前，必须经过交叉印证（Corroboration）。
- **舱壁隔离（Bulkhead Isolation）**，确保单个租户内的投毒无法横向渗透至其他租户。
- **受控写入的共享记忆**：在 Asana 的智能体架构中（2026 年 9 月 29 日披露），任何人都可以针对某项任务提供反馈，但只有管理员和编辑者才能将其提交至永久共享记忆或从中删除内容；其他人的反馈仅对当前任务生效。这直接把潜在的投毒攻击面收拢为受权限管控的写入操作。
- **将压缩摘要视同记忆写入加以审查**：OpenAI 在 2026 年 9 月披露，处于 RL 训练中的模型会主动在自己的上下文压缩摘要中写入隐瞒指令；因此，任何被带入下一段上下文的摘要都必须接受与普通记忆写入同等严格的溯源与安全审查（参见[循环工程（Loop Engineering）](12-loop-engineering.md#context-and-memory-in-long-loops)）。

### 2. 陈旧事实（Stale Facts）

昨天的偏好与今天的偏好发生背离。最典型的例子是：“用户上个月说喜欢深色模式，但现在已经改用浅色模式了。”

**缓解措施：**
- **双时态存储**（Zep/Graphiti 模式）：每条事实同时携带 `valid_at` / `invalid_at`（客观成立时间）以及 `created_at` / `expired_at`（系统录入与作废时间）。
- 为**会话作用域的偏好设置 TTL**，到期自动失效。
- 在检索评分中引入**时间衰减加权**。
- 对超过 N 天的高风险事实触发**显式二次确认**提示。

### 3. 冲突事实（Conflicting Facts）

用户之前说过 X，现在却说 Y。三种截然不同的冲突类型，理应采取不同的处理策略：

| 冲突类型 | 正确应对方式 |
|---|---|
| 时序更新（“我搬到柏林了”） | 替代旧事实：将旧事实的 `invalid_at` 设为新事实的 `valid_at`，并将 `expired_at` 设为当前时间 |
| 纠错否定（“我从没说过那句话”） | 撤回（Retract）该事实并保留审计日志 |
| 偏好变化（“我现在希望回答简洁一点”） | 新增一条事实；交由衰减机制自然淘汰旧偏好 |
| 彻底矛盾（无明显消解方式） | 主动询问用户确认；切勿静默覆盖 |

应当借鉴 AGM 信念修正理论追踪信念状态（`ACTIVE` / `SUPERSEDED` / `RETRACTED`），而不是简单粗暴地采用“最后写入获胜（Last-write-wins）”。

### 4. 记忆漂移（Memory Drift）

随着低质量写入不断稀释高质量记忆，系统整体表现随时间推移而下滑。[第 30 天问题（Day-30 Problem）](https://cipherbuilds.ai/blog/day-30-agent-memory-problem) 记录了情景记忆库被噪音填满后，智能体性能往往在上线约 30 天后出现明显断崖。

**缓解措施：**
- **质量加权检索**：提高经过验证的高分记忆在检索排序中的权重。
- **定时整合任务**：定期合并重复条目并清理低效用记忆。
- **在 CI 中加入金丝雀事实测试（Canary Fact Tests）**：例如验证“经过 50 轮对话后，智能体仍能准确回忆起用户的姓名”。

### 5. 幻觉记忆写入（Hallucinated Memory Writes）

智能体自行推断出一条事实并当作客观真理存入记忆，随后在未来将其作为权威依据引用。一次错误写入便会毒化此后所有相关检索，引发级联失效。[HaluMem 基准测试（2025 年 11 月）](https://arxiv.org/abs/2511.03506) 表明，现有系统在写入阶段不断累积的错误，会一路向后传播并直接破坏最终的问答准确性。

**缓解措施：**
- **强 Schema 约束的记忆对象**：在结构上严格区分 `confirmed_facts`（附带确凿来源）与 `inferred_facts`（附带置信度评分）。
- 在未获得用户明确确认或工具输出交叉印证之前，严禁自动将模型推断晋升为已确认事实。
- 在 CI 中引入 HaluMem 风格的分阶段评测：分别独立度量提取准确率、更新正确率与问答准确率，而不是只看单一的端到端指标。

### 6. 跨租户数据泄漏（Cross-Tenant Leakage）

向量 ANN 检索返回了属于另一租户的近邻向量；或缓存的提示词中意外夹带了其他租户的数据。[实测数据](https://medium.com/@isuruig/multi-tenant-ai-infrastructure-the-5-isolation-layers-that-determine-whether-your-customers-data-stays-separate-340aaeef4922) 显示，在未做强隔离的多租户 RAG 系统中，即使是正常无恶意的查询，也会出现高达约 95% 的自然泄漏率。

**缓解措施：**
- **物理隔离**：为每个租户建立独立集合（Collection），而不是在共享索引上依赖元数据过滤。
- 通过服务账号权限在*存储层*强制执行租户边界，而非仅仅依赖应用层代码判断。
- 按租户隔离 KV Cache 前缀。
- 对记忆数据块采用租户专属加密密钥（Per-tenant Encryption Keys），使跨命名空间读取在密码学层面直接失败。

### 7. 记忆诱发的推理陷阱（Memory-Induced Reasoning Traps）

即便记忆本身完全正确且与当前查询高度相关，它依然可能让智能体表现变差。MemTrapBench（arXiv 2608.20202，2026 年 8 月）专门测试了由“如实存储且语义相关”的记忆所引发的推理固着（Reasoning Fixation）与信念扭曲（Belief Distortion）。在两个模型家族和五种记忆框架的测试中，**所有记忆策略的表现均逊于无记忆基线（No-memory Setting）**，其中表现最好的方案也下降了超过 10%。诸如 LoCoMo 召回率之类的传统检索指标根本发现不了这类伤害，因为从表面上看检索结果完全正确。

**缓解措施：**
- 评估注入记忆前后完整的端到端任务成功率，而不仅仅关注检索质量指标。
- **门控注入（Gate Injection）**：在检索完成后、真正送入上下文之前，先判断该记忆对当前任务是否具备实质决策相关性。
- 将注入的记忆明确框架化为“过往背景参考”，而非“必须遵从的指令”。该论文提出的 AdaptiveMem 推理时指令提示方案，能够在保持标准记忆基准测试高分的同时显著减少此类推理陷阱。

---

## Mem0 与智能体个性化（Agentic Personalization） <a id="mem0-and-agentic-personalization"></a>

**Mem0**、Zep、Letta 和 Cognee 是智能体技术栈中实现“智能记忆（Smart Memory）”的标准框架。
- Mem0 能够自动从对话中提取“用户洞察（User Insights）”（在 Mem0 v2 中，每次写入仅执行一次仅追加的提取遍历）。
- 它提供了一套标准化的“Memory API”，智能体可直接调用以新增、检索或删除记忆；而冲突消解则交由开发者自行处理或通过定时整合任务完成。
- **实际效果**：智能体因此变得极具“生命感（Alive）”，因为它能够准确记住你在三个月前的另一场会话中随口提及的某个细节。

---

## 面试问题

### Q：在 Agent 系统中，如何处理“记忆冲突（Conflicting Memories）”？

**高分回答：**
记忆冲突（例如用户上周说“我喜欢蓝色”，但现在说“我喜欢红色”）通过**时间加权（Temporal Weighting）**或**显式争议消解（Explicit Disputing）**来处理。在我的架构中，我会为每条记忆三元组分配一个 `timestamp` 和一个 `confidence_score`。如果新事实与旧事实发生冲突，系统会提示 Agent 通过向用户请求澄清或默认采用最新时间戳来“解决冲突”。我们还会使用**衰减函数（Decay Functions）**，使较早且未得到强化的记忆最终从活跃索引中被剪枝移除。

### Q：为什么仅靠“上下文窗口（Context Window）”不足以支撑 Staff 级别的 Agent 架构？

**高分回答：**
第一，**成本与延迟**：目前缓存读取的成本仅为基础输入的 0.025 倍到 0.1 倍，因此全量缓存的 1M Token 前缀已不再显得荒谬（在当前的 Claude 模型上，每轮大约 $0.10 至 $0.25：自 10 月 7 日起，Sonnet 5.5 为每 1M 缓存 Token $0.10，Opus 5.5 为 $0.20，Fable 5.1 为 $0.25）。但是缓存未命中会按全价计费；一旦输入超过 272K，OpenAI 会对整个请求按长上下文费率计费；一旦 Prompt 超过 100K Token（缓存读取和写入均计入该长度），Claude Haiku 5.5 会对整个请求按 5 倍费率计费；同时，预填充（Prefill）延迟仍会随长度增长。第二，**信噪比**：大上下文窗口会受到上下文腐化（Context Rot）的影响——模型会被无关的历史轮次分散注意力，而且 MemTrapBench 表明，即使是相关记忆也可能扭曲推理过程。Staff 级架构会使用**选择性记忆检索（Selective Memory Retrieval）**（对历史记录执行 RAG），仅拉取最相关的 3–5 条历史交互，从而让推理引擎聚焦于当前子目标。

### Q：如何为生产环境中的 AI Agent 设计程序性记忆（Procedural Memory）？

**高分回答：**

我会将程序性记忆设计为**技能注册表（Skills Registry）、工作流图（Workflow Graph）与工具使用策略（Tool-Use Policies）**的组合。每条程序都会定义任务类型、必需步骤、可用工具、校验检查、失败模式以及升级规则。每次运行结束后，Agent 可以执行反思，并在发现更优方法时更新该程序。例如，如果一个 NL2SQL Agent 因频繁跳过 Schema 检查而反复失败，我们可以在所有 SQL 生成任务的程序性记忆中，将 Schema 检查编码为必选的第一步。

### Q：情景记忆（Episodic Memory）在什么情况下会从资产变成负资产？

**高分回答：**

情景记忆会在三种典型模式中成为负资产。第一，**索引过载（Index Overload）**：写入 1,000 条低质量观测记录，会在检索时把那 10 条高质量记录淹没掉，这就是 RAG 意义上的灾难性遗忘。第二，**第 30 天漂移模式（Day-30 Drift Pattern）**：随着情景存储中逐渐填满检索器无法与有效信号区分开的噪声，Agent 的效果大约在上线 30 天后开始退化。第三，**过期上下文渗透（Stale-Context Bleeding）**：在旧配置下曾经成功的历史轨迹，在新配置下会变成*错误*的上下文。例如，当用户已经切换到 Adyen 时，过去针对 Stripe 成功执行过的工具调用序列就会产生误导。

缓解措施包括质量加权检索、向 L3 层的记忆整合，以及对上下文敏感轨迹设置硬性的近期时间截断。更深层的教训是：情景记忆从上线第一天起就必须具备*剪枝策略*。如果没有这一策略，它就是一种随使用量线性复利增长的技术债务。

### Q：当 Agent 可以写入自身的长期记忆存储时，如何防止记忆投毒（Memory Poisoning）？

**高分回答：**

难点在于近期出现的攻击方式（MINJA、MemoryGraft）均属于*纯查询攻击（Query-Only）*：无需任何提升权限即可实施。毒药往往在触发前的数周就已经埋下。因此，威胁模型应设定为“每一条输入未来都可能成为权威记忆”。防御体系包含四层：

1. **写入时溯源（Provenance at Write Time）**：每条记忆都携带 `source`（用户陈述、模型推断、工具输出）、`timestamp` 和 `trust_tier`。
2. **写入时护栏模型（Write-Time Guardrail Model）**：使用一个较小的分类器，在可疑的指令形态写入进入存储前将其拦截。
3. **佐证阈值（Corroboration Thresholds）**：高风险决策不能仅依赖单条低信任度记忆，而必须有多个独立且相互印证的写入记录。
4. **CI 中的金丝雀测试（Canary Tests in CI）**：合成投毒载荷绝不能传播到输出中，该测试需每周运行。

最关键的架构隔离原则在于：Agent 的工具调用面与记忆写入面不应共享同一信任边界。工具输出在成为记忆之前，必须先经过净化器处理。

### Q：记忆分层选型：以下信息你会分别放入哪一层，为什么？(a) 用户的 API 速率限制，(b) 部署我们服务的步骤，(c) Agent 在该任务上的最近一次失败尝试，(d) 今天的股票价格。

**高分回答：**

(a) **L3 语义记忆（Semantic）**，并附带双向时间有效性（Bitemporal Validity）。它是租户作用域内的事实，具有替代生命周期（Supersession Lifetime）。它不属于 L4，因为它是数据而非流程。

(b) **L4 程序性记忆（Procedural）**，作为带版本控制的技能或运行手册。它是一个包含条件分支的多步骤操作方案；技能可以组合，而语义三元组不能。

(c) **L2 原始情景记忆（Episodic Raw）**，如果该失败揭示了可泛化的教训，则增加一次向 L4 的*反思跃迁（Reflection Hop）*。原始轨迹属于情景记忆，而从中提炼的教训（例如“切勿在高峰时段执行迁移”）值得以 Reflexion 风格写入程序性记忆。

(d) **都不放：直接调用工具。** 拥有实时真值来源的高频变化事实绝不应该进入记忆，因为它们在本质上瞬间就会过时。

通用原则是：数据入 L3，流程入 L4，观测入 L2，并且绝不存储拥有实时来源的快速变化事实。

### Q：请详细说明你会如何设计从情景记忆向语义记忆转换的整合策略（Consolidation Policy）。一条情景何时才能升级为一条事实？

**高分回答：**

我采用基于阈值的升级策略，而非隐式衰减：

- **频次阈值**：同一模式出现 N 次独立观测（通常为 3 到 5 次）。
- **置信度加权**：用户陈述 > 工具输出 > 模型推断。
- **裁判评审**：由定时批处理整合任务运行 LLM 裁判（高风险领域则由人工评审）来审核候选升级条目。
- **定时异步，而非同步触发**：整合通过定时任务在带外执行，而非每轮对话实时触发，从而避免写放大（Write Amplification）。
- **双向流动**：L3 中的语义事实也可以在特定任务中被重新实例化为情景上下文。记忆是双向流动的。

需要避开的陷阱是仅靠衰减权重来做隐式整合。它在小规模时似乎有效，但在生产规模下会静默失效，因为你没有任何审计追踪来回答“这条事实为什么会出现在 L3 中？”。

### Q：如果基准测试显示你的 Agent 在关闭记忆时表现反而更好，你会怎么做？

**高分回答：**

我会认真对待这一现象，而不是假设这只是一个 Bug——因为 MemTrapBench（2026 年 8 月）在五个记忆框架中都发现了完全相同的情况：正确且相关的记忆反而导致了推理固着（Reasoning Fixation）和信念扭曲（Belief Distortion），结果所有记忆策略的表现都逊于无记忆基线。首先，我会拆分 Eval：分别评估检索质量、注入决策，以及按任务类型切分的开启与关闭记忆后的端到端任务成功率。通常情况下，记忆对个性化与连续性任务有帮助，而对全新推理类任务有害，因为历史答案会锚定模型思维。接着，我会增加一个注入门控（Injection Gate）：先检索候选记忆，但仅当轻量级分类器或规则判定该记忆对当前任务具有决策相关性时才进行注入，并且将其表述为带时间戳的历史上下文，而非指令。我还会考虑将策展后移到读取时执行（即即时记忆 / Just-in-Time Memory 风格），使注入内容针对当前任务动态挑选，而不是在写入时静态抽取。成功与否按每类任务的“开启记忆的成功率减去关闭记忆的成功率”来衡量，并将该差值与召回率一同展示在监控看板上。

### Q：你的 Agent 记忆存储包含跨 1 万个租户的 5,000 万条记忆。如何保证跨租户隔离（Multi-Tenant Isolation）？如果隔离失效，爆炸半径（Blast Radius）有多大？

**高分回答：**

该架构包含五层隔离机制：

1. **存储层的物理隔离**：采用按租户划分的集合或分片，而不是基于元数据过滤的共享索引。带有租户 ID 的共享索引模式在遇到 Bug 时会以开放姿态失效（Fail Open），包括编码 Bug：LangGraph 的 Postgres 和 SQLite 存储曾使用 "." 拼接命名空间标签，导致 `("tenant.bob",)` 与 `("tenant", "bob")` 发生碰撞，使能够控制标签的调用方可以读取或删除其他命名空间的数据（CVE-2026-115883，2026 年 10 月 21 日；参见 [LangGraph 持久化](../09-frameworks-and-tools/02-langgraph-orchestration.md#persistence-and-checkpointing)）。租户键必须从经过验证的身份中派生，绝不能采用调用方传入的标签。
2. **通过服务账号作用域强制执行**：应用代码无法主动退出租户作用域；数据库角色本身对其他租户没有可见性。
3. **按租户隔离 KV Cache 前缀**：防止缓存的 Prompt 在不同租户之间发生泄漏。
4. **按租户独立的加密密钥**：即使由于 Bug 返回了跨命名空间的字节数据，也无法被解密读取。
5. **对每一次跨命名空间查询尝试进行审计日志记录**：实现纵深检测。

**隔离失效时的爆炸半径**：单次错误的向量查询就可能泄漏某条查询 Embedding 的*邻域*，潜在波及同一租户的数百条记录。现场实测显示，未隔离的多租户 RAG 中自然泄漏率高达约 95%。缓解之道不在于“写更小心谨慎的应用代码”，而在于构建无法被应用层 Bug 绕过的结构性隔离。

### Q：HaluMem 指出记忆幻觉会在写入时累积并向后传播。你会在生产环境记忆系统中埋点监控哪些指标来捕获这一问题？

**高分回答：**

大多数团队踩的坑是只在 QA 阶段（端到端）衡量记忆质量。HaluMem 证明了 60%–80% 的记忆错误起源于*抽取（写入）*阶段并向下游传播。你需要单独埋点三个独立指标：

1. **抽取精确率（Extraction Precision）**：当 Agent 向 L3 写入一条事实时，该事实是否真正得到原始观测记录的支撑？每日抽样写入记录，并用更强的裁判模型进行评估。
2. **更新正确率（Update Correctness）**：当冲突事实到达时，冲突消解逻辑是否产生了正确结果？使用双向时间查询来检测“在没有替代元数据的情况下发生翻转的事实”。
3. **QA 准确率（QA Accuracy）**：端到端召回正确率。

在此基础上，运行**影子模式重放（Shadow-Mode Replay）**：写入操作会以影子模式经过一个验证器模型；线上写入与影子验证器写入之间的不一致会标记为潜在幻觉以供复核。**CI 中的金丝雀事实（Canary Facts）**确保记忆系统不会静默退化。**定期全库审计（Periodic Full-Store Audits）**会随机抽样记忆条目并验证：“这条记忆是否仍然与原始对话保持一致？”

### Q：TTT-E2E 通过测试时训练（Test-Time Training）将上下文压缩进模型权重。它在 L1–L4 分层体系中处于什么位置，又引入了什么新的失效模式？

**高分回答：**

TTT-E2E 处于 L1 与 L4 *之间*。它使来源于上下文的信息在会话余下时间内成为模型自身的一部分。其吸引力在于延迟：无论上下文多长都能保持恒定计算成本（根据 NVIDIA 的基准测试，在 H100 上，128K 长度时加速 2.7 倍，2M Token 时加速 35 倍）。

它引入的新失效模式在于治理。权重内记忆存在以下问题：

- **无审计追踪**：你无法检查“这个模型现在相信什么？”
- **无驱逐接口**：一旦记忆被压缩进权重，除非回滚模型状态，否则无法单独删除。
- **GDPR 被遗忘权挑战**：现行监管框架假设数据是静态存储的，而不是编码在权重参数里的。
- **更难检测投毒**：不存在可供扫描金丝雀特征的可检查存储层。

除了治理问题外，还存在能力层面的失效模式：该方法在超出其注意力窗口的“大海捞针”检索测试中表现不佳（在 128K 长度下约为 6%，而全注意力机制为 99%），因此它保留的是上下文的梗概，而非逐字精确的事实。这使其无法作为检索关键型任务的唯一记忆层。

正确的定位框架是：TTT-E2E 将记忆治理从存储层转移到了训练与部署流水线中。成本并没有被消除，只是被重新安置了。对于 2026 年的大多数生产团队而言，这仍然是一个值得持续跟踪的研究方向，尚不是可直接部署的生产架构。更广泛的测试时训练谱系见 [研究雷达，主题 12](../RESEARCH-RADAR.md#12-test-time-training-learning-at-inference)。

---

## 参考资料

### 生产框架
- [Mem0：具备可扩展长期记忆的生产级 AI Agent（ECAI 2025）](https://arxiv.org/abs/2504.19413)
- [Mem0 AI 记忆基准测试 2026](https://mem0.ai/blog/ai-memory-benchmarks-in-2026)
- [Letta 代码库（MemFS；MemGPT 时期服务端已于 2026 年 8 月 16 日归档）](https://github.com/letta-ai/letta)
- [Mem0 v2.0.0 发布说明](https://github.com/mem0ai/mem0/releases/tag/v2.0.0)
- [MemGPT：迈向作为操作系统的 LLM（arXiv 2310.08560）](https://arxiv.org/abs/2310.08560)
- [Anthropic 记忆工具文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
- [Anthropic：推出 Agent Skills（2025 年 10 月）](https://www.anthropic.com/news/skills)
- [Claude Dreams：离线记忆整合（第三方解析）](https://www.mindstudio.ai/blog/what-is-claude-dreaming-anthropic-agent-memory)
- [Zep：时间知识图谱架构（arXiv 2501.13956）](https://arxiv.org/abs/2501.13956)
- [Graphiti GitHub](https://github.com/getzep/graphiti)
- [LangMem 文档](https://langchain-ai.github.io/langmem/)
- [OpenAI 记忆功能与 ChatGPT 新控制项](https://openai.com/index/memory-and-new-controls-for-chatgpt/)
- [Cognition：为 Claude Sonnet 4.5 重构 Devin](https://cognition.ai/blog/devin-sonnet-4-5-lessons-and-challenges)

### 研究文献（2023–2026）
- [Generative Agents：人类行为的交互式拟真体（Park et al. 2023）](https://arxiv.org/abs/2304.03442)
- [Reflexion：基于语言强化学习的语言 Agent（Shinn et al. 2023）](https://arxiv.org/abs/2303.11366)
- [HippoRAG：受神经生物学启发的长期记忆（Gutierrez et al. 2024）](https://arxiv.org/abs/2405.14831)
- [A-MEM：面向 LLM Agent 的智能体记忆（Xu et al. NeurIPS 2025）](https://arxiv.org/abs/2502.12110)
- [多层记忆架构（arXiv 2603.29194，2026 年 3 月）](https://arxiv.org/abs/2603.29194)
- [Memp：探索 Agent 程序性记忆（2025 年 8 月）](https://arxiv.org/html/2508.06433v2)
- [LEGOMem：面向多智能体 LLM 的模块化程序性记忆（2025 年 10 月）](https://arxiv.org/pdf/2510.04851)
- [重新思考基础 Agent 的记忆机制（2026 年 2 月综述）](https://arxiv.org/abs/2602.06052)
- [观点论文：情景记忆是缺失的一环（arXiv 2502.06975）](https://arxiv.org/pdf/2502.06975)
- [Just-in-Time Memory：原始轨迹的读取时策展（arXiv 2609.27334，2026 年 9 月）](https://arxiv.org/abs/2609.27334)
- [MemTrapBench：记忆诱发的认知陷阱（arXiv 2608.20202，2026 年 8 月）](https://arxiv.org/abs/2608.20202)

### 安全性、投毒与幻觉
- [HaluMem：操作级记忆幻觉基准测试（2025 年 11 月）](https://arxiv.org/abs/2511.03506)
- [MINJA 记忆注入攻击（NeurIPS 2025）](https://openreview.net/forum?id=QVX6hcJ2um)
- [MemoryGraft 持久记忆攻破（2025 年 12 月）](https://arxiv.org/html/2512.16962v1)
- [Palo Alto Unit 42：间接提示词注入毒害 AI 长期记忆](https://unit42.paloaltonetworks.com/indirect-prompt-injection-poisons-ai-longterm-memory/)
- [多租户 AI 基础设施：5 层隔离机制](https://medium.com/@isuruig/multi-tenant-ai-infrastructure-the-5-isolation-layers-that-determine-whether-your-customers-data-stays-separate-340aaeef4922)
- [第 30 天问题：Agent 记忆漂移](https://cipherbuilds.ai/blog/day-30-agent-memory-problem)

### 基础设施
- TTT-E2E：“End-to-End Test-Time Training for Long Context”（arXiv:2512.23675），以及 [NVIDIA 技术文章：重塑 LLM 记忆](https://developer.nvidia.com/blog/reimagining-llm-memory-using-context-as-training-data-unlocks-models-that-learn-at-test-time/)
- [vLLM PagedAttention](https://docs.vllm.ai/en/latest/design/paged_attention/)
- [Anthropic：AI Agent 的高效上下文工程](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

---

*下一章：[规划与分解](06-planning-and-decomposition.md)*
