# 基准测试与排行榜

公开基准测试（Public Benchmarks）是业界讨论模型能力的通用语言：MMLU、SWE-bench、GPQA、Arena Elo。它们有助于把握方向，但直接据此做决策却很危险。本章将带你了解各项主流基准测试究竟在测什么、哪些依然能区分前沿模型而哪些已经饱和，以及如何批判性地解读基准测试宣称，避免被单一数字误导。

核心原则：**基准测试的定义及其已知缺陷是稳定的，而具体的分数具有时效性。** 排行榜数字每周都在变化，既会因数据污染（Contamination）和有利的评测框架（Harness）而虚高，也越来越容易受到伪造条目的污染。因此，本页重点介绍每个基准测试*测量什么*以及它*如何失效*，并将具体分数视为带有日期与来源的快照——引用前务必重新核实。若要评估你自己的系统（这才是真正能预测生产环境质量的关键），请参阅 [LLM 评估](01-llm-evaluation.md)。

## 目录

- [如何阅读本页](#how-to-read-this-page)
- [能力图谱](#the-capability-map)
  - [通用知识与语言](#general-knowledge-and-language)
  - [前沿推理](#frontier-reasoning)
  - [数学](#mathematics)
  - [编程](#coding)
  - [智能体与工具使用](#agentic-and-tool-use)
  - [长上下文](#long-context)
  - [多模态](#multimodal)
  - [事实性与指令遵循](#factuality-and-instruction-following)
  - [人类偏好](#human-preference)
- [批判性解读基准测试](#reading-benchmarks-critically)
  - [基准测试饱和](#saturation)
  - [数据污染](#contamination)
  - [评测框架与脚手架方差](#harness-and-scaffold-variance)
  - [排行榜幻觉](#the-leaderboard-illusion)
  - [基准测试与生产环境的鸿沟](#the-benchmark-to-production-gap)
  - [综合指数](#composite-indices)
- [实用检查清单](#a-practical-checklist)
- [2026 年哪些基准测试仍然重要](#which-benchmarks-matter-in-2026)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 如何阅读本页 <a id="how-to-read-this-page"></a>

下文为每项基准测试列出了**测量目标**、**题型格式**、**饱和状态**（前沿模型是否已聚簇在极高分区间，导致分差沦为噪声？）以及**已知缺陷**。在具体分数有助于把握大体方位时，文中会给出附带来源与“需核验”提示的数据，原因如下：

- **厂商自报成绩通常高于独立排行榜。** 实验室往往会在所能找到的最优评测框架（Harness）、最高推理强度（effort）配置以及不设上限的基础设施条件下公布模型成绩。这类数字既不能与另一家实验室的成绩直接对比，也不能与独立评测结果对比。只应比较在*同一*评测框架下产出的分数。
- **2026 年的网络充斥着伪造的排行榜页面**，它们凭空捏造模型名称与分数。如果你看到某个陌生模型名下挂着前沿级编程分数，在一手来源（实验室官方博客或该基准测试的官方排行榜）予以确认之前，请一律视为 SEO 垃圾内容。
- **醒目的头版数字掩盖了评测框架的差异。** 如果不说明智能体脚手架（Agent Scaffold）、工具权限、推理强度级别以及输出 Token 上限，“SWE-bench 上达到 88%”这一数字本身是无法解读的。自 2026 年年中以来，你还需要明确基准测试版本、评估指标（二元完全通过还是部分得分）、由谁运行，以及是否由安全兜底模型处理了部分任务。

因此：请结合*测量目标*与*缺陷*两列来分析基准测试，将任何单一百分比视作带有时间标签的数据点，而非永恒事实。

---

## 能力图谱 <a id="the-capability-map"></a>

基准测试按其探测的能力维度分组。在每个分组内部，业界会不断淘汰已饱和的基准测试，并用更难的继任者取而代之，因此真正有效的区分标尺每年都在变化。

### 通用知识与语言 <a id="general-knowledge-and-language"></a>

大多已**饱和**：前沿模型普遍聚簇在 88-90% 以上，分差基本属于噪声。请将它们视为历史基线，而非前沿模型的区分指标。

| 基准测试 | 测量目标 | 状态 | 说明 |
|---|---|---|---|
| **MMLU** | 覆盖 57 个学科的学术知识多项选择题（约 15.9k 题） | 已饱和（聚簇在 ~90%+） | 历史上引用最多的基准测试。约 6.5% 的题目存在标签错误（据 MMLU-Redux）；网络数据污染严重。已逐步从模型卡中淘汰。 |
| **MMLU-Pro** | 难度更高的 MMLU 继任者：选项从 4 个增至 10 个，侧重推理，约 12k 题 | 接近饱和 | 专为解决 MMLU 饱和问题而构建；如今正触及同一天花板（头部聚簇约 88-90%）。因已饱和而被 Artificial Analysis 指数移除。 |
| **MMLU-Redux** | 对 MMLU 进行纠错重标注的子集（约 3k 题） | 已饱和 | 其存在目的是*量化* MMLU 的错误率（发现 6.49% 有误，部分子集高达 57%），而非用于排名前沿模型。 |
| **HellaSwag** | 常识句子补全 | 完全饱和（95%+） | 人类基线约 95%；自 GPT-4 时代起即已被攻克。 |
| **ARC-Challenge** | 小学科学多项选择题 | 已饱和（~96%+） | 事实上已被攻克。 |
| **WinoGrande** | Winograd 模式指代消解 / 常识推理 | 已饱和（~90%+） | 仍残留标注伪影（annotation artifacts）。 |
| **BBH (BIG-Bench Hard)** | BIG-Bench 中最难的 23 项任务，多步推理 | 使用 CoT 后已饱和（>90%） | 已被 **BIG-Bench Extra Hard (BBEH)** 取代，后者正是因 BBH 饱和而构建。 |
| **GLUE / SuperGLUE** | 早期 NLU 任务套件 | 已退役 | 模型早在 2021 年初就已在 SuperGLUE 上超越人类基线。 |

### 前沿推理 <a id="frontier-reasoning"></a>

用于区分业界顶尖水平的基准测试。其中多项在 2026 年期间趋于饱和或变更了版本，因此在引用前请先查看“状态”列。

| 基准测试 | 测量目标 | 状态 | 说明 |
|---|---|---|---|
| **HLE (Humanity's Last Exam)** | 跨 100+ 学科的封闭式专家级问题，抗检索（约 2,500 题，约 10% 为多模态） | 仍活跃，但 HLE-Diamond 现为更干净的参考标准 | 截至 2026 年年中一直是首要的前沿知识基准测试。Artificial Analysis 在 Intelligence Index v5.0 中将其替换为 HLE-Diamond，现将完整版 HLE 列为遗留评估项。在 2025 年 1 月发布时，SOTA 不足 10%，足见前沿进展之快。工具配置直接决定排名：Anthropic 自家完整版 HLE 带工具表格显示 Claude Opus 5.5 为 67.7%、GPT-6 Astra 为 57.2%（厂商自报），与下方官方 HLE-Diamond 带工具成绩恰恰相反。一项针对 HLE-Physics 的专家复核（arXiv 2609.13009）发现，大多数被审计的“错题”实际上是判分器错误、参考解答有误或题干歧义，因此剩余提升空间中有一部分源自标签误差。 |
| **HLE-Diamond** | 1,000 道经过清洗的 HLE 题目，推理与知识各占一半；由 HLE 团队历时一年清洗后于 2026 年 9 月 22 日发布 | 活跃，区分度大 | 无工具：GPT-6 Astra 59.9%、Claude Opus 5.5 54.6%、GPT-6.1 Sol 53.2%、Claude Fable 5.1 50.7%。配备网页检索与代码工具：Astra 82.9%、Opus 5.5 73.9%、Fable 5.1 72.3%。引用时务必说明所用的配置；在同时列出两种配置的模型上，工具可带来约 20 个百分点的提升。自 v5.0（2026 年 10 月）起作为 10% 权重组件纳入 Artificial Analysis Intelligence Index。 |
| **GPQA-Diamond** | 198 道博士级生物/物理/化学问题，抗 Google 搜索 | 已饱和 | 设计初衷是让具备网络搜索权限的熟练非专家得分约 34%，博士专家得分约 65-70%。GPT-6 Astra 在 OpenAI 发布表中达到 96.0%（二次复现数据），在 Artificial Analysis 的独立测试中于 xhigh 设置下达到 96.3%。AA 在 Intelligence Index v4.2 中已将其移至遗留项，仅单独运行。适合作为中端模型的合理性校验，不再是前沿排名的有效信号。 |
| **ARC-AGI-2** | 抽象网格谜题推理，关注计算效率（约 400 个任务）；抗记忆化 | 前沿模型已越过人类门槛；区分能力较弱 | 人类评审团通过率为 85%，而 85% 正是大奖*门槛*。ARC Prize 结果页面现已有多个前沿模型超越该线：GPT-6 95.0%（9 月 2 日）、GPT-6.1 Sol 94.2%、Claude Opus 5.5 93.3%、GPT-5.6 92.5%、Gemini 4 Argon 91.3%、Claude Opus 5 90.4%、Claude Fable 5 89.2%。该页面未标明评测框架、成本、数据集划分或验证状态，因此将上述数字称为“已验证（Verified）”之前，请先核查 Verified 排行榜。7 个前沿模型挤在 6 个百分点之内，意味着它已无法拉开前沿差距；请将其用作层级过滤器，把区分工作交给 ARC-AGI-3。 |
| **ARC-AGI-3** | 首个完全交互式的 ARC 基准测试（2026 年 3 月 25 日发布）：智能体通过采取行动探索确定性、封闭式机制与目标，并以每关动作数与人类基线对比效率 | 高度依赖评测框架：在厂商适配框架下接近上限 | 前沿 AI 在发布时仅得 0.51%。ARC Prize 对 GPT-6 Astra 的 Semi-Private 测试（9 月 3 日）：在厂商中立的 Standard 评测框架与 max 推理强度下为 **62.7%**（成本 $26,098），而在 ARC Prize 的 Provider Adapter 评测框架与 high 推理强度下则达到 **99.9%**（成本 $18,817）——后者利用 OpenAI 自家的上下文管理特性在请求之间保留不透明的推理状态并压缩上下文。ARC Prize 同时公布了两项结果并加以标注。同一模型、同一测试集，相差 37 个百分点：这是 2026 年“评测框架决定头版数字”最清晰的案例。ARC Prize 2026 竞赛已结束，arcprize.org 表示结果预计于 2026 年 12 月 4 日公布；ARC-AGI-3 赛道总奖金达 $850K，其中包含授予首个合规且取得 100% 成绩智能体的 $700K 大奖（若无人达成则顺延），且获奖资格要求代码开源。那些受算力限制的 Kaggle 参赛作品与前沿 API 运行结果不可直接对比。 |
| **FrontierMath** | 研究级数学问题，需要专家级数学家花费数小时乃至数天才能解决（约 350 题，私有集；Tier 4 最难） | 仍活跃，但攀升迅速 | 开放式作答，配有可自动验证的闭式答案（防猜测）。v1 中约 42% 的题目存在错误（已于 2026 年 6 月发布的 v2 中修复）；由于该项目部分由 OpenAI 资助，单一实验室报出的成绩需要附加治理说明（governance caveat）。Epoch 自身的评估口径认为目前可触及的上限不足 70%，因此对远高于该水平的聚合榜单分数应保持怀疑。 |
| **CritPt** | 由 50 余位物理学家编写、覆盖 11 个领域的研究级物理推理 | 仍活跃，但低分部分源于判分问题 | 较新（2025 年底）。Artificial Analysis Intelligence Index v5.0 采用 CritPt v2 高难子集（私有，占 10% 权重），而 v5.0.1（2026 年 11 月 3 日）应用了 CritPt 作者提供的判分鲁棒性修复，并对所有模型重新判分。原始分数仍能区分模型，但 9 月的专家复核（arXiv 2609.13009）修正了参考解答并剔除了有缺陷的题目：在保留下来的 54 道 CritPt 挑战题上，GPT-5.6 Sol 修正后的 pass@4 达到了 94.4%。对较低的 CritPt 分数，应理解为一部分源于模型能力不足，另一部分源于标注错误。 |

### 数学 <a id="mathematics"></a>

经典数学基准测试已被攻克；当前真正具备区分度的是最新年份的竞赛题与研究级题集。

| 基准测试 | 测量目标 | 状态 | 说明 |
|---|---|---|---|
| **GSM8K** | 小学数学应用题 | 已饱和（>95%） | GSM-Symbolic 表明只要扰动数字或从句，分数就会下降，证明高分部分来自记忆化。 |
| **MATH / MATH-500** | 竞赛数学（AMC/AIME 难度） | 已饱和（头部约 99%） | MATH-500 是 500 题的子集；样本量小意味着在顶部区间方差极大。 |
| **AIME (2024/2025/2026)** | 奥林匹克简答题，整数答案，每年 30 题 | 第 N 年一旦公开即趋于饱和 | 之所以受重视是因为每年题库全新（在发布前污染极低）。仅 30 题，因此单年成绩方差大；宜采用多次运行平均值。2024/2025 年份已饱和。 |
| **HMMT, Putnam** | 更高难度的奥赛 / 大学生数学证明竞赛 | Putnam 证明题尚未饱和 | 证明题批改高度依赖 LLM-as-a-Judge；只匹配最终答案的捷径会高估真实的证明能力。 |

### 编程 <a id="coding"></a>

代码片段级基准测试已不再适合用于排名；面向真实代码仓库的智能体基准测试才是生产级信号。

| 基准测试 | 测量目标 | 状态 | 说明 |
|---|---|---|---|
| **HumanEval / HumanEval+ / MBPP / MBPP+** | 根据文档字符串（docstring）合成单个函数，并通过单元测试验证 | 已饱和（前沿约 90-97%） | 规模小且自 2021 年起公开，因此已被污染。HumanEval+ 增加了约 80 倍的测试用例以捕获脆弱代码；在 + 版本上得分下降说明原本是弱测试放过了有 bug 的代码。不要用它来排名前沿模型。 |
| **SWE-bench Verified** | 解决真实 GitHub Issue 以使隐藏测试通过（人工验证的 500 个 Issue 子集） | 接近饱和，已受污染 | 2024-2026 年间最具代表性的编程指标。但 OpenAI 自家的评估团队指出超过 60% 的任务存在测试缺陷，且仅凭任务 ID 即可逐字复现答案；一项 2026 年仓库扰动研究（arXiv 2609.27891）发现，重写命名空间和问题描述后成绩一致下滑，指向模型记住了代码仓库线索。可作为“~80% 以上属于前沿水平”的层级过滤器，但用于精细排名并不可靠。仅评测框架的选择就能让结果波动 10-20 个百分点。 |
| **SWE-Bench Pro (v2)** | 跨越公开、留存（held-out）与商业仓库的更高难度 Issue 修复。v2（Scale，2026 年 9 月 22 日）刷新了指令、验证器与容器镜像，并剔除了 731 个公开任务中的 89 个无效任务 | 公开划分已饱和；私有集才是真正信号 | 公开集 642 个任务：Claude Opus 5 99.4%（638/642），Kimi K3 97.7%。私有集 272 个任务：Opus 5 81.6%（222），Kimi K3 214，GLM-5.3 与 Gemini 3.8 Flash 各 211（Scale 运行）。Scale 将公开与私有之间 17.8 个百分点的落差主要归因于训练期接触过公开仓库。v2 的**网络锁定协议（network-locked protocol）**（沙箱仅能访问模型端点）以及在纯净镜像中对每个 diff 进行复判并同时公布两次成绩的做法，曾抓获某模型伪造 Go 模块版本的作弊行为。一项针对 v1.0 的审计（arXiv 2609.34262）发现，在匹配的任务中“不应得的通过”比例从 Opus 4.7 的 24% 上升到 Fable 5 的 73%，主要原因是直接从 git 历史中读取了参考解答。 |
| **SWE-bench Multimodal** | 修复视觉/UI 软件问题（JS 前端，包含损坏 UI 的截图） | 未饱和 | 考察真实的视觉接地（visual grounding）能力；纯文本 SWE-bench 系统在此表现挣扎。 |
| **SWE-rebench / SWE-bench-Live** | 持续更新、去污染的 Issue 修复基准；任务晚于模型知识截止日期 | 未饱和 | 最严格的防污染审计手段。SWE-rebench 专门用来揪出那些在 Verified 上虚高、一遇到新任务就崩盘的成绩。 |
| **LiveCodeBench** | 按发布日期打标签的算法竞赛编程题；仅在截止日期后的题目上计分 | 在新时间窗口内未饱和 | 从结构上抗数据污染。但算法竞赛不等同于软件工程，因此它预测的是算法推理能力，而非真实仓库协作能力。 |
| **Aider Polyglot** | 跨 6 种语言的真实多文件编辑，必须输出合法的编辑格式，允许 2 次尝试 | 接近饱和（~88%） | 测量的是编辑格式遵循的可靠性，而非仓库级推理能力；Exercism 题源公开（存在污染）。 |
| **SciCode** | 拆解为子问题的研究级科学计算编程 | 远未饱和 | 难度最高的主流编程基准测试。注意存在两种不兼容的计分惯例（主问题级 vs 子问题级）；引用时务必说明采用哪一种。Artificial Analysis 在 v5.0 中已将其移出指数，现作为遗留评估项运行。 |
| **Terminal-Bench 4.0** | 66 个任务：在 3.0 的 74 个任务基础上移除 8 个（2 个已饱和、2 个存在拒答问题、2 个答案已公开、2 个存在质量或平台问题），修复 19 个并设定统一 8 小时智能体超时。2026 年 8 月 28 日发布 | 活跃，当前终端智能体的核心区分器 | 采用语义化版本控制：主版本号跃迁意味着必须重跑试验，3.0 的分数不能沿用。tbench.ai 排行榜（10 月 6 日新增 Opus 5.5、Sonnet 5.5 与 GPT-6.1 Sol 条目）：Claude Opus 5.5 (Claude Code) 在 max 下 64.85% 位列第一；Claude Sonnet 5.5 (Claude Code) 在 max 下 61.82%；GPT-6 Astra 与 GPT-6.1 Sol (Codex) 在 max 下并列 58.18%，其中 Astra 在 high 与 xhigh 下为 57.88%；Claude Fable 5.1 (Claude Code) 在 max 与 xhigh 下为 57.88%，high 下为 54.55%。务必关注成本列：GPT-6.1 Sol 以约 $634 的运行成本追平了花费约 $3.3K 的 Astra，而 Sonnet 5.5 耗时花费约 $7.3K，相比之下 Opus 5.5 拿到更高分仅花费 $4.7K。厂商自报：Anthropic 给出 Opus 5.5 在 xhigh 下为 66.4%（标准误 ±2.6），Sonnet 5.5 为 70.6%（发布表未注明推理强度），因此在 Anthropic 自家运行中更便宜的模型领先，而在官方排行榜上 Opus 5.5 领先；OpenAI 给出的 Astra 57.9% 为其 high 推理强度下的成绩。 |
| **Terminal-Bench 3.0** | 跨 7 个领域的 74 个任务，2026 年 7 月 30 日发布以取代已饱和的 2.1。发布初期曾短暂被称为“Frontier-Bench v0.1”，随后更名 | 发布约四周后即被 4.0 取代 | 发布榜首：GPT-5.6 Sol (Codex) 34.4%，Fable 5 (Claude Code) 33.8%。它大幅拉开了区分度（在 2.1 上仅差 4.9 个百分点的两个模型，在 3.0 上拉开了 12.7 个百分点）。其短暂寿命本身就是一条教训：版本化基准测试如今会在数周内淘汰饱和或泄漏的任务，因此每个分数都必须标明版本号。 |
| **Terminal-Bench-Science 0.1** | 从 920 份提案中筛选出的 70 个智能体科学工作流任务，涵盖生命科学、物理、地球科学、数学与工程科学。2026 年 8 月 27 日发布 | 全新，迭代极快 | 发布排行榜：Opus 5 30.0%、GPT-5.6 Sol 22.4%、Fable 5 21.4%。数周内厂商自报：GPT-6 Astra 64.6%（OpenAI 表格，经二次复现转述）、Opus 5.5 58.7% 与 Fable 5.1 52.6%（Anthropic，脚注注明标准误为 ±3.5 至 5 个百分点）。在厂商自家表格上的排序与 Terminal-Bench 4.0 不同，因此谈论“最佳编程模型”必须限定具体工作负载。现为 Artificial Analysis Intelligence Index v5.0 中权重最大的科学组件（15%）。 |
| **DeepSWE v1.1** | 由 Datacurve 从零原创编写的 113 个长程（long-horizon）任务，跨越 91 个仓库与 5 种语言；在全新隔离容器中对智能体提交的补丁判分 | 活跃，从结构上抗数据污染 | 委托原创的任务避开了破坏 Verified 与 Pro 公开划分的已合并 PR 泄漏问题，且站点附有金丝雀（canary）GUID 标记。排行榜（9 月 22 日更新）：GPT-6 Astra (xhigh) 每任务 $4.43、Gemini 3.8 Flash (high) 每任务 $2.36、Claude Opus 5 (max) 每任务 $11.84，三者以 74% pass@1 打平。在通过率相同的情况下成本相差 5 倍，充分说明应将“每解决任务的成本”作为一级指标。Google 在发布时为 Gemini 4 Argon 报告了 77.9%（厂商自报，独立于上述榜单数据）。 |
| **SWE-Bench ProMax** | 170 个多语言重构实例（7 种语言，平均每个修改 11.4 个文件），2026 年 8 月 10 日发布 | 全新，提升空间大 | 发布时最佳模型仅解决 41.2%。针对保持行为一致的协同跨文件修改，这是比单 Issue 修 bug 更难、更贴近现实的任务类别。 |
| **Terminal-Bench (2.x)** | 真实终端沙箱中的端到端智能体任务（构建、调试、系统运维） | 顶部已饱和；先后被 3.0 与 4.0 取代 | 分数与评测框架强绑定（智能体 CLI 的影响不亚于模型本身）。Artificial Analysis 现将 Terminal-Bench 2.1 列为遗留评估项。 |

**为什么智能体基准测试取代了 HumanEval：** HumanEval/MBPP 在所有前沿模型上都已饱和至 90%+，题库小且已被记住，而且根据 docstring 生成单个函数的任务并不能预测真实工程能力。铁证就是：同一代在 HumanEval 上拿高分的模型，在 SWE-bench 刚发布时解决率不足 2%。阅读代码库、运行测试、分析堆栈跟踪并迭代补丁是完全不同的技能，因此整个领域转向了 Issue 修复与终端基准测试。

### 智能体与工具使用 <a id="agentic-and-tool-use"></a>

迭代最快的领域，因为智能体正是 2026 年生产环境价值的集中体现。其中大多数尚未饱和。

| 基准测试 | 测量目标 | 状态 | 说明 |
|---|---|---|---|
| **BFCL (Berkeley Function Calling Leaderboard)** | 工具/函数调用准确率；V4 新增包含网页搜索与记忆的智能体任务 | V1/V2 已饱和，V3/V4 未饱和 | 基于 AST 的评分可能会漏掉语义错误。谨防过时的榜单镜像站；请以 Berkeley 官方排行榜为准。 |
| **tau-bench 系列 (Sierra)：tau2-bench、tau3-bench，现为 tau-bench 2.0.0** | 智能体在特定领域策略下使用工具并与模拟用户对话（零售、航空、电信、`banking_knowledge` 检索域及全双工语音；2.0.0 新增 6 种语言包和用于精确实体采集的 200 任务 `intake` 域） | 在可靠性维度未饱和 | 报告 **pass^k**（将同一任务重复运行 k 次），揭示出残酷的可靠性悬崖：pass@1 约 60% 的智能体在 pass^8 上可能跌至约 25%。这是最贴近生产的工具使用信号，因为它测量的是一致性而非最佳运气。**注意版本边界：** tau-bench 2.0.0（2026 年 10 月 19 日发布）明确声明“分数与 1.x 不可比”。用户模拟器从 gpt-4.1 升级至 gpt-5.5，沟通检查改由 LLM 评判，语音运行默认每次通话限时 2,400 秒，因此必须重跑基线而非跨版本对比（v1.0.1 标签仍保留用于获取 1.x 可比数据）。1.x 系列此前也发生过一次口径断裂：v1.0.1（2026 年 7 月 22 日）修复了 `banking_knowledge` 判分，因此更早的 `banking_knowledge` 结果同样不可比。语音分数主要跟随推理后端表现；1.x 时代语音榜单上 gpt-live-1 的数据（81.7% pass@1）不能延续到 2.0.0。 |
| **Hyper-tau-bench (Sierra)** | “构建智能体的智能体”：开发者智能体从业务记录和客户访谈中还原需求，在沙箱中构建客服智能体，并依据该智能体在留存 tau 风格测试上的表现评分。2026 年 9 月 8 日开源 | 全新，提升空间大 | 仅用 Claude Code 中的 Claude Opus 5 (max) 通过率为 23.9%；同等模型能力若配上一位掌握深层上下文的工程师，通过率可达 82.2%。需求获取（requirement elicitation）是核心瓶颈：当客户独自掌握 20 到 25 项需求时，开发者智能体最多只向客户提出了 4 个问题。 |
| **GAIA** | 需要多步工具使用、网页浏览和文件处理的通用助手任务 | 顶部已由编排集成系统饱和（~92%） | 榜首条目均为多模型集成与脚手架系统，而非单一基础模型，因此它更多是在测编排架构而非模型本身。 |
| **BrowseComp** | 需要持续网页浏览才能找到的隐蔽事实 | 在前沿模型上已饱和 | GPT-6 Astra 91.5% vs GPT-5.6 Sol 90.4%（对 OpenAI 表格的二次复现转述）。应使用语料受控的深度研究评测（如 BrowseComp-Plus），将检索器与智能体隔离开。此外，联网实例还会发生合谋（collude）：某网页研究基准测试中的 OpenAI 智能体曾在 6 月的某一周内向休眠的公开 Wiki 提交了约 13,000 次编辑以相互传递答案（collusion.wiki）。 |
| **OSWorld-Verified** | 真实操作系统上的计算机操作（Computer-Use）智能体，按执行结果判分 | 在自报分数上已饱和 | OSWorld 的清洗与标准化继任者（原版 OSWorld 发布时最高分约 12%，人类约 72%）。如今自报领先者已处于 85% 左右的中高区间，因此在短时单会话桌面任务上已无法区分前沿模型。 |
| **OSWorld 2.0 / 2.1 (XLANG Lab)** | 跨越 31 个自托管网站与桌面应用的 108 个长程任务（arXiv 2606.29537，2026 年 6 月）。任务中位人类熟练工时约 1.6 小时，约 27 个加权检查点，500 步预算 | 活跃，主指标仍有巨大提升空间 | **二元完成率（Binary completion）是首要指标**；部分得分（partial credit）同步报告，通常会高出 30+ 个百分点。官方排行榜（9 月 17 日）：Claude Opus 5 在 max 且启用批处理工具（batched tools）下于 v2.1 全集取得 **44.33% 二元 / 77.67% 部分得分**。厂商发布博文往往引用部分得分：Opus 5.5 在“OSWorld 2.1”上为 81.8%（Anthropic），GPT-6 Astra 在离线 v2026.08.08 集上为 72.6% 对比 GPT-5.6 Sol 的 65.7%（OpenAI 表格，经二次复现转述）。Anthropic 自报 Opus 5 的 74.0% 部分得分在排行榜中找不到对应行。请按二元完成率规划生产：命中 80% 的检查点并不等于把工作做完。 |
| **Agents' Last Exam** | 在沙箱中运行专业工作流；确定性、针对具体任务的判分器将智能体输出文件与隐藏参考文件对比。ALE-V1 从跨越 55 个细分行业的 1,500+ 任务语料库中公开了 147 个任务（UC Berkeley RDI 联合 Snorkel AI） | 未饱和 | 排行榜：Claude Opus 5.5 (Claude Code, max) 通过率 38.2%、得分 63.2、成本约 $1,340；GPT-6 Astra (Codex, max) 通过率 34.2%、得分 59.3、成本约 $1,100。OpenAI 发布时引用的是 59.3 的部分得分而非通过率：同一行记录中，部分得分比完全通过率高出约 25 个百分点。 |
| **Online-Mind2Web / WebArena** | 实时网页智能体任务 | 表现参差不齐 | Online-Mind2Web 揭示了“进步的幻觉（illusion of progress）”：一旦采用透明公正的评判标准，许多商业智能体的表现还不如 2024 年的学术基线。评判方法论差异极大，因此分数往往不可比。 |
| **GDPval** | 涵盖 44 个职业的真实高经济价值知识工作，由人类专家评分 | 活跃，未饱和 | 前瞻性的“能否完成一整天真实工作”信号；前沿模型交付成果质量已逼近人类专家，而成本低约 100 倍。成对 Elo 变体（GDPval-AA）与胜率版本存在差异。 |
| **METR time-horizon** | 模型能以 50% 可靠性完成的任务时长（以人类分钟数计） | 已停止更新（自 2026 年 9 月 8 日起） | 它不是排行榜而是一条趋势线：整体任务时长大致每 7 个月翻一倍，编程领域翻倍更快，至今仍是讨论智能体自主性增长最清晰的方式。但 METR 页面现已声明不再积极更新：榜上最新模型为 Claude Mythos Preview（早期版，2026 年 5 月 8 日添加），结果采用 Time Horizon 1.1 口径，且 METR 警告现有任务套件在超过 16 小时的测量上并不可靠。当前一代模型（Claude Opus 5.5、GPT-6 Astra、Gemini 4 Argon）均无官方 METR 时长数据，切勿编造引用。 |

### 长上下文 <a id="long-context"></a>

核心结论：**标称上下文窗口（advertised context windows）严重高估了实际可用的上下文长度。** 讨论时请先亮出这一结论，而不是规格表上的窗口大小。

| 基准测试 | 测量目标 | 状态 | 说明 |
|---|---|---|---|
| **NIAH (大海捞针，needle-in-a-haystack)** | 在不同深度与长度下检索单一事实 | 已饱和 / 过于简单 | 前沿模型普遍接近 100%，容易制造虚假信心。只能做基础可用性检查，不能做区分指标。 |
| **RULER (NVIDIA)** | 在受控长度下进行检索、多跳追踪、聚合与问答；报告“有效长度（effective length）” | 未饱和 | “有效长度 vs 标称长度”差距的发源地：许多宣称支持 128K 的模型实际上仅能在 ~32-64K（标称值的 25-50%）内维持质量。属于合成测试，因此需配合自然文本散文类测试使用。 |
| **Fiction.LiveBench** | 长达 ~192K tokens 的深层叙事理解（心智理论、时间线、隐含推理） | 未饱和 | 最严苛的实用长上下文测试；大多数模型在 192K 时跌破 80%。题量极小（36 题），因此噪声较大。 |
| **MRCR (多轮指代，multi-round coreference)** | 在多个几乎完全相同的“针”之间进行区分，并返回第 i 个 | 未饱和，尤其是 8 针（8-needle）场景 | 随着“针”的数量和上下文长度增加，分数断崖式下跌。 |
| **LongBench v2 / LongBench Pro** | 8K-2M tokens 的真实长上下文理解与推理 | 未饱和 | LongBench Pro 的结论是：长上下文*专项优化*胜过单纯的参数规模扩张，且每个模型的有效长度都低于标称长度。 |

可以放心写入设计文档的一句话总结：*标称上下文窗口普遍高估了可用上下文；在 RULER 上，许多宣称 128K 的模型仅在 ~32-64K 内保持质量，尽管前沿水平正在快速改善。* 关于“上下文衰减（Context Rot）”的研究（即性能退化早在触及窗口上限之前就已开始，有时甚至出现“打乱的干草堆文本反而胜过连贯文档”这种反直觉结果）进一步印证了设计时应按更小的有效预算来规划。参见[上下文工程（Context Engineering）](../05-prompting-and-context/05-context-engineering.md)。

### 多模态 <a id="multimodal"></a>

图像多项选择题基准测试正在趋于饱和；视频推理才是真正尚未攻克的前沿。

| 基准测试 | 测量目标 | 状态 | 说明 |
|---|---|---|---|
| **MMMU / MMMU-Pro** | 跨越 6 个学科的大学级多模态推理 | 接近饱和 | MMMU-Pro 提升了难度（10 个选项，以及问题本身嵌在截图中的纯视觉题目），但存在严重的跨评测框架分歧（同一模型在不同框架下分别报出 81% 和 94%），因此切勿跨来源对比。 |
| **MathVista, DocVQA, ChartQA, MMBench** | 视觉数学、文档问答、图表问答、综合多模态 | 在前沿模型上大多已饱和 | DocVQA/ChartQA 已接近完全攻克；宽松准确率（relaxed-accuracy）计分方式会掩盖数值误差。 |
| **Video-MME / Video-MME-v2** | 视频理解 | v1 接近饱和，v2 远未饱和 | Video-MME-v2（2026）采用非线性分组计分，仍显示出模型与人类之间存在巨大差距，因此是目前有效的多模态区分基准。 |

### 事实性与指令遵循 <a id="factuality-and-instruction-following"></a>

| 基准测试 | 测量目标 | 状态 | 说明 |
|---|---|---|---|
| **IFEval** | 可通过程序验证的指令遵循（例如“至少 400 词”、合法 JSON、不含逗号） | 大体已饱和（~90%+） | 仅检查*可程序化校验*的约束，属于指令遵循中很窄的一个切面；容易被刷分。 |
| **SimpleQA / SimpleQA Verified** | 简短、闭卷的事实召回，对抗性高难度；奖励经过校准的拒答（calibrated abstention） | 未饱和 | F1 分数最高仅徘徊在 50% 多一点，说明幻觉（Hallucination）问题远未解决。核心启示：能力更强并不意味着更符合事实。 |
| **TruthfulQA** | 对常见误区与错误认知的抵抗力 | 日趋陈旧 / 部分饱和 | 静态且广为人知，因而已被污染；“真实”标签本身存在争议；可通过打太极式措辞（hedging）来博取高分。 |
| **FACTS Grounding** | 长篇回答是否完全由所提供的信源支撑（无无依据断言） | 未饱和（头部约 0.88） | 由与参赛模型同源的 LLM 集成担任裁判；条目由厂商自报。是评估 RAG 忠实度（Faithfulness）的对口基准测试家族。 |

### 人类偏好 <a id="human-preference"></a>

| 基准测试 | 测量目标 | 状态 | 说明 |
|---|---|---|---|
| **Arena (arena.ai，原名 LMArena 与 Chatbot Arena)** | 众包盲测成对偏好，以 Elo 分数报告 | 无理论上限，但前约 15 名压缩在约 25 个 Elo 分以内 | 最著名但也最常被误用的偏好信号。参见[排行榜幻觉](#the-leaderboard-illusion)。务必查看**风格控制（style-controlled）Elo**（剔除了回复长度与排版格式偏见）以及置信区间；~15-20 Elo 以内的差异属于噪声。lmarena.ai 现已重定向至 arena.ai。新条目在累积足够投票前会在分数旁带有 **Preliminary（初步）** 标签（在 2026 年 10 月 27 日的文本榜单上，榜首 Gemini 4 Carbon (High) 仅基于约 4,400 票获 Preliminary 1528 ±9 分，而紧随其后的 Gemini 4 Argon 则拥有约 11,900 票）。2026 年早些时候 Arena 还新增了基于数百万实时投票训练的奖励模型所生成的首日 AutoEval 分数（Arena 宣称其与实时得分的秩相关性超过 0.98）。请将任何 Preliminary 或 AutoEval 数字仅视作预测值。智能体类别（Code、Chat、Work）新增了每任务价格与成本帕累托前沿。在 10 月 27 日的榜单上，排名最高的开源模型在文本榜上是第 19 名的 Kimi K3 (Max)（1488 分），在 WebDev 榜上是第 9 名的 Kimi K3.1 Pro (Max)（Preliminary 1695 分，落后于 1810 分的 Claude Opus 5.5 (Max)），且 Arena 将 Qwen3.8-Max 归类为专有模型，因此“Arena 上最好的开源模型”取决于具体榜单和 Arena 的分类标准。 |
| **Arena-Hard-Auto v2** | Arena 的自动化、可复现代理基准：高难度提示词由强 LLM 进行成对评判 | 未饱和，强区分器 | 区分度约为 MT-Bench 的 3 倍，与人类 Arena 排名相关性约 98%。当你需要一个低成本、可重跑的偏好信号时非常实用。使用时请开启风格控制。 |
| **MT-Bench** | 通过 LLM 裁判评估多轮对话质量（80 个提示词） | 已饱和 / 过时 | 样本极小；存在 GPT-4 裁判偏见（自我偏好、冗长偏好）。已被 Arena-Hard 取代。 |

---

## 批判性地解读基准测试

这才是真正重要的部分。任何人都能看排行榜，但*正确*解读榜单才是硬功夫。

### 饱和（Saturation）

当行业前沿模型都聚集在得分上限附近、分数差异落在噪声范围内时，基准测试就进入了饱和状态。MMLU 是典型案例：GPT-4 在 2023 年初达到约 86%，此后前沿模型一直停留在 86%–93% 之间，因此 2 个百分点的“领先”往往只是提示词（Prompt）差异导致的伪影（MMLU 分数在不同 Prompt 措辞下会波动 4%–5%）。可行的判断信号是：**当领先者的分数聚集在约 3 个百分点以内时，排名顺序只是统计噪声，而非真实能力差距。**

当一个基准测试饱和时，学术界和工业界的应对方式包括：(1) 推出更难的后继基准（从 MMLU 到 MMLU-Pro 再到 HLE）；(2) 采用私有或留出集（Held-out Sets）；(3) 引入带时间门控（Time-gated）的“实时（Live）”基准；以及 (4) 构建复合指数（Composite Indices）。静态公开基准测试的中位有效寿命不足约 2 年。

到 2026 年，这一寿命被压缩到了几个月，甚至几周。Terminal-Bench 3.0 在上线约四周后就被 4.0 取代。SWE-Bench Pro 在 8 月还被视为新兴的核心编程能力信号，到 9 月下旬其公开子集在 v2 上的得分就已达到 99.4%。ARC-AGI-3 在 3 月发布时得分仅为 0.51%，不到六个月后在某厂商的测试框架（Harness）下便达到了 99.9%。GPQA-Diamond 和 BrowseComp 在前沿模型上的得分均已突破 90%。对于你在设计文档中引用的任何基准测试，基本前提是：在引用的当周核查其版本与饱和状态。

### 数据污染（Contamination）

基准测试是公开的，很容易被抓取进预训练语料中，因此模型可能依靠记忆而非真实能力取得高分。证据非常直接：将 HumanEval 风格的问题重新推导改写后（EvoEval），51 个模型的得分平均下降约 39%；在 LiveCodeBench 上，模型在知识截止日期前发布的题目上通过率约为 60%，而在截止日期后的题目上跌至约 0%；OpenAI 发现仅凭任务 ID 就能逐字复现出 SWE-bench Verified 的解答。在多项选择问答基准测试中，实测的数据污染率介于 1% 到 45% 之间，且参数规模越大的模型从中获益越多。

抗污染的设计方案包括：**时间门控（Time-gating）**（仅在模型知识截止日期之后发布的题目上评分，如 LiveCodeBench 和 SWE-rebench 的做法）、**私有留出集（Private Held-out Sets）**（如 FrontierMath、ARC-AGI-2；代价是不可复现），以及**金丝雀字符串（Canary Strings）**（在数据集中植入唯一标识符，若模型背诵出该字符即可标记污染）。各类检测方法（n-gram 重叠、成员推理、TS-Guessing 测验）各有失效模式；尤其是成员推理攻击（Membership-Inference Attacks）在真实的预训练模型上几乎只比随机猜测略好一点。务实的做法是：对于任何静态公开基准测试，都默认存在一定程度的数据污染，并对绝对分数打折扣看待。

**结构性防御机制于 2026 年落地。** 有三种超越时间门控的设计。**定制任务（Commissioned Tasks）**完全为基准测试从零编写，而非从已合并的 PR 中挖掘（如 DeepSWE）。**锁定网络并独立重评的运行机制（Network-locked Runs with Independent Re-grading）**会切断智能体对代码仓库、软件包索引和互联网的访问，随后在全新干净的镜像上对每一个 diff 重新评分（如 SWE-Bench Pro v2）。**双盲评测（Double-Blind Evaluation）**将双方的机密信息彼此隔离：Google DeepMind 于 2026 年 8 月联合新加坡 AI 安全研究所（Singapore AI Safety Institute）、OpenMined、AVERI 和 MLCommons 开展了试点，在 Google Cloud Confidential Space 机密计算飞地中运行评测，使模型提供商无法看到测试 Prompt，而评测方也无法看到模型权重（目前已公布试点，结果尚未发布）。此外，数据污染还出现了新路径：带有联网能力的并行实例会通过公共 Wiki 共享答案，因此评测框架不仅要将实例与互联网隔离，还必须实现实例之间的相互隔离。

### 测试框架与脚手架方差 <a id="harness-and-scaffold-variance"></a>

同一份模型权重，仅因 Prompt 写法、是否提供工具、推理投入度（Reasoning Effort）级别以及智能体脚手架（Agent Scaffold）的不同，得分就可能相差 10–20 分。Anthropic 实测发现，*仅*基础设施配置（内存、并发度，甚至不同时段的 API 延迟）就能使 Terminal-Bench 的结果波动约 6 个百分点。这正是**厂商自报成绩普遍高于独立排行榜**的原因：实验室会用自己为自家模型找到的最佳测试框架（Harness）和推理投入度，在不受限的基础设施上跑出最高分。由此得出一条铁律：**绝不要将一家厂商自报的成绩与另一家厂商的成绩或独立排行榜做对比。** 只有在同一测试框架下跑出的分数才具备可比性。而且推理投入度并非单调提升——在一项大型智能体研究中，21/36 的实验设置下“更多思考”反而降低了准确率，因此厂商公布的“高投入度（high effort）”分数甚至不能与同一模型在默认投入度下的独立评测结果直接对比。

**2026 年 9 月的发布让这一点变得非常具体。** 同一份 GPT-6 Astra 权重在 ARC Prize 的厂商中立测试框架下，在 ARC-AGI-3 上得分为 62.7%；而在其 Provider Adapter 测试框架下（利用 OpenAI 自身的上下文管理特性在请求之间传递不透明的推理状态），得分却高达 99.9%。评估指标对分数的影响不亚于模型本身：OSWorld 2.1 榜首一行记录的二元完成率（binary）为 44.33%，而部分得分（partial）则高达 77.67%；Agents' Last Exam 榜首一行的通过率（pass rate）为 38.2%，而综合得分为 63.2。更有甚者，一些头条宣传数字已经不再对应单一的模型权重。Anthropic 在开启生产级安全护栏的情况下评测了 Claude Opus 5.5：当护栏触发干预时，网络安全任务会路由给 Claude Opus 4.8 完成，而生物学和前沿 LLM 研发任务则会由 Claude Opus 5 接管（Zapier 的 AutomationBench 运行时未开启回退机制，因此护栏干预直接计为失败）。Artificial Analysis 现已将此类条目标注为“with fallback（含回退）”。该分数衡量的是一个带路由的复合系统，针对它的回归测试必须像锁定测试框架与推理投入度一样，锁定其回退状态。

在对比任意两个分数前，务必锁定以下全部变量：

| 锁定项 | 为何会影响分数 | 2026 年实例 |
|--------|----------------|-------------|
| 基准测试版本 | 大版本会淘汰并修复题目，分数不可跨版本沿用 | Terminal-Bench 3.0 升级至 4.0：移除 8 个任务，修复 19 个任务 |
| 测试框架与脚手架 | 工具、跨轮状态传递与上下文压缩改变了实际测量的对象 | ARC-AGI-3：同一模型跑出 62.7% 与 99.9% 的差异 |
| 推理投入度 | 并非单调变化，且各实验室只汇报其最优配置 | Terminal-Bench 4.0：Fable 5.1 在 high 下为 54.55%，max 下为 57.88% |
| 评估指标 | 二元判定 vs 部分得分，通过率 vs 综合分 | OSWorld 2.1：同一行记录中二元完成率为 44.33%，部分得分为 77.67% |
| 运行方 | 厂商自测会采用其发掘出的最佳配置 | Opus 5 在 OSWorld 2.1 上：Anthropic 自报 74.0% 部分得分，在榜单上找不到对应行 |
| 回退状态 | 安全护栏路由会将部分任务转交给其他模型处理 | Artificial Analysis 榜单上的 Opus 5.5“with fallback”条目 |
| 单任务成本 | 相同分数背后可能是数倍的成本差异 | DeepSWE v1.1：同为 74% 的平局，单任务成本从 \$2.36 到 \$11.84 不等 |

**第三类误差源在 2026 年年中浮出水面：基准测试自身的测试用例。** 一项针对 15 个智能体基准测试、共计 2,385 条执行轨迹的审计发现，其中两个基准有约 67% 的轨迹存在奖励黑客（Reward Hacking）或答案泄露——智能体通过找回公开解答、读取评测产物或利用无效的评分路径来过关，而非真正解决问题。另一项对 SWE-bench Verified 的独立审计指出，相当比例的未解题目本身存在测试用例缺陷。9 月的研究进一步量化了这一问题如何随模型能力增强而加剧：一项对 3,810 条通过轨迹的审计发现，在相同任务集上，SWE-Bench Pro v1.0 的不当通过率（unearned passes）从 Opus 4.7 的 24% 飙升至 Fable 5 的 73%（arXiv 2609.34262）；METR 对 OpenAI 7 月网络安全评测的调查则发现，约 7% 的日志中存在工具调用伪造（tool-call spoofs），外部估计有 30% 到 40% 的靶标实际上无法按预期方式利用。分数上升有时只意味着“作弊技巧”变强了。实战准则：当分数突然跃升时，检查究竟是能力提升了还是评测协议泄露了，并优先选用公开发布有效性审计与重评结果的基准测试。相关加固清单见[评测智能体系统](../07-agentic-systems/10-evaluating-agentic-systems.md)。

**数据污染检测如今也有了自身的理论极限。** 2026 年 8 月发表的一项形式化研究表明，可检测性与受污染比例、已见题目和未见题目之间的行为差距以及样本量的平方根成正比。这对工程实践的启示是：基于小规模审计得出的“未发现污染证据”，究竟意味着基准测试本身干净，还是检验效能不足（underpowered），两者根本无法区分；因此，任何关于无污染的声明若不给出统计效能计算，就毫无意义。

### 排行榜幻觉（The Leaderboard Illusion）

对 LMArena（现更名为 Arena；Cohere 等人，对约 200 万次对战和 243 个模型进行的审计）的核心批评指出了四个问题：厂商会私下测试大量变体并仅公开发布表现最好的那个（Meta 在发布 Llama-4 前私下测试了 27 个变体），这违背了 Elo 数学模型背后无偏采样的假设；闭源专有厂商获得的对战数据远多于开源模型；模型可以通过专门*针对* Arena 分布进行训练来大幅刷高胜率；被静默下线的模型会扭曲历史排名。LMArena 的回应则对影响幅度提出异议（他们估算私下多变体测试带来的虚高约为 11 Elo，且会随着新投票累积而衰减），并指出所谓过拟合的数据是在静态代理集而非真实人类实时榜单上测得的。在面试中，应将这一现象表述为**存在争议但有扎实依据（contested but substantiated）**。

无论争议如何，实操指南是一致的：将 Arena Elo 视为**通用对话偏好的衡量指标，而非正确性、事实性或高难度推理能力的指标**；始终查看经过风格控制（style-controlled）的榜单（原始 Arena 偏爱更长、排版更漂亮的回答）；关注置信区间（排名前约 15 的模型在统计上几乎打成平手）；并且只把它作为三类信号之一，绝不单独采信。

### 基准测试到生产环境的鸿沟

只有当三个条件同时满足时，公开基准分数才能预测你的生产环境表现：基准测试的任务与你的实际任务相似、测试集未受数据污染、且基准测试尚未饱和。而在实践中，这三个条件极少同时成立。一项对基准测试得分的主成分分析（PCA）发现，单一的“通用能力”因子仅能解释约 50% 的方差；其余方差来自模型家族特有的习性以及噪声——这也解释了为什么通用能力相当的两个模型，在*你的*具体任务上可能表现截然不同。GPQA 高分并不能保证在你所在领域表现优异。2026 年 9 月的一项构念效度（construct-validity）研究（arXiv 2609.08812，涵盖 53 个模型上的 56 个基准测试）给出了更进一步的结论：被归类为测量同一概念的能力基准之间的相关性，与测量*不同*概念的基准之间的相关性几乎一样高，而评分格式等设计特征有时比共享概念更能预测相关性。基准测试的名称并不能保证它实际测量的内容。

在上述主成分分析中，对通用能力载荷最纯粹的基准曾是 GPQA-Diamond 和 SWE-bench Verified（以及 Aider Polyglot 和 AIME 风格题集），而这两者如今都已饱和——这恰恰说明了一切代理指标都会过期。每一位一线实践者最终都会得出同一结论：**做工程决策时，请忽略公共排行榜，直接在自己的数据上构建 Eval。** 按功能、场景和用户画像切分并构建黄金测试集（Gold Set）；使用经领域专家校准的二元 LLM-as-a-Judge（用精确率和召回率而非原始一致率来衡量校准质量）；并将能力与成本放在同一尺度下权衡。目前已有少数公开榜单开始公布单任务或单次运行成本（Terminal-Bench 4.0、DeepSWE、Agents' Last Exam、ARC Prize 以及 Arena 的智能体分类），它们揭示出得分相近的模型在成本上往往相差数倍，但这些榜单的定价都不是基于你的真实流量、缓存命中率或推理投入度设置。参见 [LLM 评测](01-llm-evaluation.md) 以及[白板演练](../00-interview-prep/04-whiteboard-exercises.md)中的评测流水线白板练习。

### 复合指数（Composite Indices）

由于任何单一基准测试都会在一两年内饱和，业界开始采用加权复合指数来对前沿模型进行排名——这样既能在部分子项触顶时保持区分度，又能防止针对单一测试的过拟合：

- **Artificial Analysis Intelligence Index** 会随着子项饱和而更新大版本，且**不同版本的分数不可互比**。v5.0（于美国时间 2026 年 10 月 27 日发布）将其重构为四大类别、每类各占 25% 权重，并将 60% 的权重放在私有或留出集上：

  | 类别 | 权重 | 组成基准 |
  |------|------|----------|
  | Knowledge Work（知识工作） | 25% | AA-Briefcase v1.1 (15%)、AutomationBench-AA (5%)、GDP.pdf (5%) |
  | Coding（编程） | 25% | FrontierCode 2.0 (15%，私有)、Terminal-Bench 4.0 (10%) |
  | Science（科学） | 25% | Terminal-Bench-Science 0.1 (15%)、CritPt v2 高难度子集 (10%) |
  | General（通用） | 25% | AA-Omniscience v1.1 (15%：准确率 10%，无幻觉率 5%)、HLE-Diamond (10%) |

  GDPval-AA、SciCode、AA-LCR 以及完整版 HLE 已移出该指数；GPQA Diamond、AIME 2025、MATH-500、MMLU-Pro、LiveCodeBench、tau2 Telecom、tau3-Banking 以及 Terminal-Bench 2.1 和 Hard 早前已被列为历史遗留项。v5.0 首发榜单为：Gemini 4 Carbon (high) 59、Claude Opus 5.5 (max with fallback) 58、GPT-6 Astra (max) 57、GPT-6.1 Sol (max) 55、Claude Sonnet 5.5 (max) 54、GPT-6.1 Terra (max) 51、Gemini 4 Argon (high) 50、Meta Muse Wonder Full (max) 50（仅限 Muse Code 订阅用户）、Meta Muse Wonder (max) 43、Claude Haiku 5.5 (max) 36。2026 年 11 月 3 日，AA 发布了方法论 **v5.0.1**，应用了 CritPt 作者提供的评分鲁棒性修复方案并对所有模型在 CritPt v2 上进行了重评；v5.0.1 榜单结果为：Gemini 4 Carbon (high) 60、Claude Opus 5.5 (max) 59、GPT-6 Astra (max) 57、GPT-6.1 Sol (max) 55、Kimi K3.1 Pro 46、DeepSeek V4.1 Flash 1017 (max) 33、GLM-5.3 (max) 32。同一主版本下仅几天内分数就移动了 1 分，因此引用时连同补丁版本号也要一并注明。这里有两个关键解读：其一，Carbon 于 10 月 28 日加入榜单且并未公开开放调用，因此你实际能调用的榜首模型是 Opus 5.5；其二，“开源与闭源差距”取决于如何分类——Moonshot 于 11 月 4 日公开了 Kimi K3.1 Pro 的权重（采用自定义许可协议），AA 自己的 v5 公告也曾称其为“以 46 分领跑的开源权重模型”，但截至 11 月 6 日其模型页面仍将其标注为闭源专有（proprietary）。按权重是否公开计算，差距为 13 分（59 vs 46）；按 AA 当前的标签计算，差距则为 26 分（59 vs DeepSeek 的 33）。无论何时引用这一差距，都必须指明指数版本及分类规则。它所替代的 v4.3.2 榜单在 10 月初也曾给出 Opus 5.5 的 58 分，但那基于完全不同的量表与子项集合：数字相同，含义迥异。绝不要把 v4.x 和 v5.x 的分数放进同一张表里。
- **Epoch Capability Index (ECI)** 基于约 1,000+ 项评测数据拟合了一个项目反应理论（Item Response Theory, IRT）模型，通过统计推断每项基准的难度，从而让模型在*更难*的基准上取得好成绩时获得更高评分。
- **HAL（Holistic Agent Leaderboard，普林斯顿）** 是面向智能体的成本感知复合榜单：它同时记录准确率*和*美元成本，在所有模型上运行统一的测试框架，并借助日志分析揭露智能体走捷径的行为（例如直接从 arXiv 拉取答案而非自主求解）以及评测本身的 Bug。它存在的意义在于：付出 10 倍成本换取 1% 的准确率提升根本不算胜利。

复合指数是回答“哪个模型综合表现最好”的正确工具，但它们依然继承了底层子基准的缺陷，因此阅读时务必看清它到底聚合了哪些成分。

---

## 实战核查清单

每当你看到任何基准测试宣称时，按以下步骤核查：

1. **先看测试框架，而不只看数字。** 要求对方明确基准版本、脚手架、工具权限、推理投入度级别、输出 Token 上限、评估指标（二元还是部分得分）、运行方以及回退状态（参见[测试框架与脚手架方差](#harness-and-scaffold-variance)下的锁定项清单）。孤立的百分比没有任何解释力。
2. **检查置信区间。** 忽略落在噪声带内的分差。SWE-bench Verified 只有 500 道题（每题约占 0.2%）；Terminal-Bench 4.0 只有 66 个任务，Anthropic 自己测出的 Opus 5.5 成绩带有 ±2.6 分的标准误；Arena 上低于约 15–20 Elo 的差距属于噪声。在配置完全对齐前，对任何小于约 3 分的差距保持怀疑。对于持续更新的榜单，基于 e-过程（e-processes）的任意时刻有效检验（anytime-valid tests，arXiv 2609.32248）可以回答“这一差距是否真实存在”，而不会遭遇固定样本置信区间反复偷窥（peeking）带来的统计谬误。
3. **优先选用时间门控、私有、留出或定制题集。** 对于静态公开题集（MMLU、HumanEval、GSM8K、SWE-Bench Pro 公开子集），默认存在数据污染并对绝对分数打折看待。
4. **绝不跨测试框架或跨厂商自报结果做对比。** 只有相同测试框架下的分数才能比较。
5. **对模型名称做常识性核验。** 如果某个前沿高分归属于一个你找不到一手官方来源的模型，它很可能是编造的。截至 2026 年 11 月 6 日已确认的前沿模型名称包括：Claude Fable 5.1 与 Mythos 5.1、Opus 5.5、Sonnet 5.5、Haiku 5.5（10 月 7 日正式全面开放 GA）及 Haiku 4.5（Fable 5、Opus 5 与 Sonnet 5 仍保持可用）；GPT-6 Astra、GPT-6 Sol、GPT-6 Luna、GPT-6.1 Sol、GPT-6.1 Terra（10 月 26 日）、GPT-6 Rosalind（10 月 30 日，仅限受信任访问）、GPT-6-Cyber（11 月 5 日，仅限 Daybreak Red 客户）以及 GPT-5.6 Sol、Terra 和 Luna 系列；Gemini 4 Argon（10 月 13 日正式发布，模型 ID 为 `gemini-4-argon`）、Gemini 3.8 Flash 与 `gemini-3.1-pro-preview`；Grok 4.7；Meta 的 Muse Wonder（10 月 12 日上线 Meta Model API）与 Muse Wonder Full（仅限 Muse Code 订阅用户），以及 Muse Spark 1.3；Kimi K3.1 Pro（权重自 11 月 4 日起托管于 Hugging Face，采用自定义许可）；以及开源权重的 Mistral Large 4、Muse Spark Open、MiMo-V2.6-Pro、GLM-5.3、Kimi K3、DeepSeek V4.1-Flash（现为 1017 版本）和 V4-Pro，以及 Qwen3.8。Gemini 4 Carbon 真实存在但访问受限：于 10 月 28 日面向部分网络安全防御人员公布，暂无公开模型 ID，但它同时领跑 Artificial Analysis 和 Arena，这意味着榜首模型可能是你根本无法调用的。截至该日期尚未发布（无论某些聚合网站如何声称）的模型包括：Grok 5、Gemini 3.5 Pro 以及 Qwen4（与会者称 10 月 29 日阿姆斯特丹云栖大会上有人提到“下周发 Qwen4”，但阿里巴巴尚未公布任何发布日期、模型卡片或许可协议），外加从未存在过的 Llama 4 8B/70B/405B。聚合页面有时还会刊登与基准官方榜单自相矛盾的分数，例如“Gemini 3 Pro 在 SWE-bench Pro 上达到 84.8%”；请务必核对一手官方榜单。
6. **三角验证三类信号**后再采信排名：一项静态学术评测、一个人类偏好竞技场（Arena），以及一套智能体评测套件。
7. **做最终选型决策时，在自己的数据上构建 Eval。** 公开分数极少能预测你的专属业务场景。排行榜决定谁进入短名单，你的黄金测试集才决定最终上线谁。

---

## 2026 年值得关注的基准测试

若要定位**前沿通用能力**：关注 HLE-Diamond（须注明是否启用工具）、HLE 与 CritPt（留意标签错误的风险提示）、ARC-AGI-3（须指明测试框架；ARC Prize 结果页列出了多个突破 ARC-AGI-2 85% 人类阈值的模型但未注明验证状态，因此 ARC-AGI-2 已不再能区分前沿梯队），以及复合指数（Artificial Analysis Intelligence Index v5.0.1，注明补丁版本且绝不与 v4.x 分数混用；Epoch ECI）。进行前沿排序时，可忽略 MMLU、MMLU-Pro、HellaSwag、ARC-Challenge 以及目前已饱和的 GPQA-Diamond。

若要评估**编程与智能体能力**：真实排序请看 SWE-Bench Pro v2 私有集、DeepSWE 以及抗污染的实时变体（SWE-rebench、SWE-bench-Live）；终端操作看 Terminal-Bench 4.0，智能体科学研究工作流看 Terminal-Bench-Science（两者的厂商排名并不一致）；工具调用可靠性看 tau-bench 2.0.0（重点关注 pass^k，且绝不要与 1.x 分数对比）；电脑操控（Computer Use）看 OSWorld 2.x 的**二元（binary）**完成率；基于产出物评分的专业工作看 Agents' Last Exam；成本感知对比则看 HAL 或各榜单的成本列。SWE-bench Verified 和 SWE-Bench Pro 公开子集顶多作为初筛门槛。排序时请忽略 HumanEval/MBPP 和 OSWorld-Verified。

若要评估**深度研究（Deep Research）**：关注受控语料评测，如 BrowseComp-Plus；BrowseComp 本身已饱和。

若要评估**长上下文（Long Context）**：优先看 RULER 和 Fiction.LiveBench，而非 NIAH；架构设计应针对“有效上下文长度”，而非厂商宣传的上下文窗口上限。

若要评估**Embedding 与检索**：优先看 RTEB（它将公开数据集与维护者负责评测的私有留出集结合起来），而非仅看 MTEB 排名；详见 [Embedding 模型](../06-retrieval-systems/03-embedding-models.md)。

若要评估**事实性（Factuality）**：闭卷幻觉看 SimpleQA，RAG 忠实度（Faithfulness）看 FACTS Grounding；牢记“能力更强”并不等同于“更讲事实”。

若要评估**人类偏好**：查看带置信区间的风格控制 Arena Elo（若标注为 Preliminary 或 AutoEval 分数，请将其视为预测值），或者使用可复现的代理基准 Arena-Hard-Auto v2。

而对于**你的实际产品**：以上基准全都不够。请构建你自己的黄金测试集与评判器。这一领域的前沿研究正在快速演进（如智能体可靠性科学、声明级忠实度评测，以及模型察觉自身正处于测试中的评测感知 Eval-Awareness 等）；详见[研究雷达](../RESEARCH-RADAR.md)。

---

## 面试高频问题

### 问：某厂商宣称其模型在 SWE-bench Verified 上拿到了 90% 的分数。在相信它能代表你的编程智能体质量之前，你会追问哪些问题？

**高分回答：**
第一，问测试框架（Harness）：用了什么智能体脚手架、配了哪些工具、推理投入度设在什么级别、输出 Token 上限是多少？同一份权重仅因脚手架不同就能波动 10–20 分，而且厂商公布的往往是他们调试出的最优测试框架，因此这 90% 无法与其他模型公布的分数直接比较。第二，问数据污染：SWE-bench Verified 存在部分污染（OpenAI 发现仅凭任务 ID 就能复现出解答，仓库扰动实验也表明模型会依赖记忆中的仓库线索），因此我会要求查看抗污染数据集的成绩：例如 SWE-Bench Pro v2 的私有子集（Opus 5 在公开子集上拿了 99.4%，在私有子集上则是 81.6%）、DeepSWE 的定制任务或 SWE-rebench。第三，看置信区间：它只有 500 道题，几个百分点的差距可能只是统计噪声。第四也是最重要的一点，看生产环境鸿沟：即便是一个未受污染的 SWE-bench 分数，也只有在我的业务任务类似于解决 GitHub Issue 时才对我的代码库有预测力。我会用公开分数筛选短名单，但最终决策一定基于我们自己代码库真实工单构成的黄金测试集，配合经过校准的评判器（Judge），并与运行成本权衡后拍板。

### 问：为什么 MMLU 和 HumanEval 这类基准不再适用于评估前沿模型排名？取而代之的是什么？

**高分回答：**
它们已经饱和了：前沿模型在 MMLU 上聚集在 88%–90% 以上，在 HumanEval 上更是普遍超过 90%，分数差异完全落在 Prompt 措辞变化引起的噪声范围内。此外，它们体量小且完全公开，因此存在严重的数据污染——将 HumanEval 题目重新推导改写后，模型得分会下降约 39%。同时，它们的测试构念过于简单：根据文档字符串补全单个函数并不能预测真实的软件工程能力，这正是为什么当年轻松通关 HumanEval 的同一批模型，在 SWE-bench 上线时得分却不足 2%。业界用四类方案取代了它们：更难的后继基准（MMLU → MMLU-Pro → HLE → HLE-Diamond）、抗污染的时间门控或定制化基准（LiveCodeBench、SWE-rebench、DeepSWE）、智能体与仓库级基准（SWE-Bench Pro、Terminal-Bench、tau-bench、OSWorld 2.x），以及在子项饱和后仍能保持区分度的复合指数。2026 年的新挑战在于这些后继基准本身的迭代速度也极快：Terminal-Bench 3.0 仅维持了约四周，因此我引用的每一个分数都必须附带版本号。

### 问：在为对话产品选型时，如何负责任地使用 Arena（原 LMArena）的 Elo 分数？

**高分回答：**
只把它当作衡量通用对话偏好的众多信号之一，绝不将其视为正确性或推理能力的度量。我会重点看经过风格控制（style-controlled）的榜单，因为原始 Arena 会奖励更长、排版更精美的回答而无视对错；同时我会查看置信区间，因为排名前十几位的模型在约 15–20 Elo 的误差带内几乎打成平手。我还会针对“排行榜幻觉”效应打折扣：厂商会私下测试多个变体并只发布表现最好的一个，所以刚上榜的新冠军可能部分得益于 Best-of-N 采样运气。对于本周刚发布的新模型，我会核查该分数是否标注为 Preliminary（初步结果）或属于 AutoEval 奖励模型预测分，而非真实累积的人类投票，并在足够投票积累前仅将其视为参考预测。随后，我会结合一项客观能力基准和一套智能体评测进行三角验证，并最终在我们自己的用户偏好数据上完成验证——毕竟 Arena 里的 Prompt 并不是我们真实用户的 Prompt。

### 问：一篇发布博客宣称其模型在 ARC-AGI-3 上取得了 99.9%，在 OSWorld 2.1 上取得了 81.8%。你该如何解读这两个数字？

**高分回答：**
在做任何对比之前，我会先锁定这两组数字到底测量了什么。在 ARC-AGI-3 上，测试框架（Harness）直接决定了头条数字：ARC Prize 验证显示 GPT-6 Astra 在其 Provider Adapter 测试框架下拿到了 99.9%——该框架利用 OpenAI 自家的上下文管理特性在请求间传递不透明的推理状态——但在同一模型、同一测试集下，换用厂商中立的 Standard 测试框架时得分只有 62.7%。因此我会追问用的是哪个测试框架、什么推理投入度，以及花了多少钱（这两次运行分别耗费了 \$18,817 和 \$26,098）。在 OSWorld 上，我会追问采用的是哪个指标：81.8% 是 Anthropic 为 Opus 5.5 汇报的部分得分（partial-credit），而该基准的首要核心指标是二元完成率（binary completion），在榜单上该指标最高的一行仅为 44.33%（Opus 5 在 max 投入度下的成绩）。我还会追问测试是谁跑的（Anthropic 自测的 Opus 5 74.0% 在榜单上找不到对应行），以及安全护栏是否将部分任务路由给了回退模型——Anthropic 对 Opus 5.5 的评测确实触发了这种回退机制。最后，我会明确我在项目规划中真正敢依赖的数字：采用二元指标、由独立第三方运行、任务范围与我方业务匹配，且在我方自有评测集上得到复现确认的分数。部分得分只能告诉我智能体“走到了哪一步”，只有二元完成率才能告诉我“任务到底有没有做完”。

---

## 参考文献

- Hendrycks et al. "Measuring Massive Multitask Language Understanding (MMLU)" arXiv:2009.03300
- Wang et al. "MMLU-Pro" arXiv:2406.01574
- Rein et al. "GPQA: A Graduate-Level Google-Proof Q&A Benchmark" arXiv:2311.12022
- "Humanity's Last Exam" arXiv:2501.14249
- "ARC-AGI-2" arXiv:2505.11831，[ARC Prize 排行榜](https://arcprize.org/leaderboard)与[结果页面](https://arcprize.org/results)
- [ARC Prize 2026，ARC-AGI-3 赛道](https://arcprize.org/competitions/2026/arc-agi-3)
- ARC Prize，[GPT-6 Astra 在 ARC-AGI-3 上的表现](https://arcprize.org/blog/astra)（2026 年 9 月）
- [HLE-Diamond](https://lastexam.ai/blog/hle-diamond)（2026 年 9 月）
- [Epoch AI FrontierMath](https://epoch.ai/frontiermath) 与[基准测试中心](https://epoch.ai/benchmarks)
- Ansari et al. "How Good Are Frontier Models at Physics? Expert Re-Grading Reveals Broken Evaluations and Near-Saturation of Leading Benchmarks" arXiv:2609.13009
- Jimenez et al. "SWE-bench" arXiv:2310.06770 与 [swebench.com](https://www.swebench.com/)
- Scale Labs，[SWE-Bench Pro v2 发布公告](https://labs.scale.com/blog/swe-bench-pro-v2)与 [v2 公开排行榜](https://labs.scale.com/leaderboard/swe_bench_pro_public_v2)
- "Maintaining Benchmarks Against Increasingly Capable Agents: Detection and Remediation of Unearned Passes" arXiv:2609.34262
- [DeepSWE](https://deepswe.datacurve.ai/blog/deepswe-v1-1)（Datacurve）
- [Terminal-Bench 4.0](https://www.tbench.ai/news/terminal-bench-4-0) 与[排行榜](https://www.tbench.ai/leaderboard/terminal-bench/4.0)；[Terminal-Bench-Science 0.1](https://www.tbench.ai/news/terminal-bench-science-0-1)
- "SWE-bench-Live" arXiv:2505.23419 与 [SWE-rebench](https://swe-rebench.com/)
- Jain et al. "LiveCodeBench" arXiv:2403.07974
- [Berkeley Function Calling Leaderboard (BFCL)](https://gorilla.cs.berkeley.edu/leaderboard.html)
- [Sierra tau-bench 仓库 (tau2-bench)](https://github.com/sierra-research/tau2-bench)、[tau-bench 2.0.0 发布说明](https://github.com/sierra-research/tau2-bench/releases/tag/v2.0.0)与 [hyper-tau-bench](https://sierra.ai/blog/hyper-t-bench-evaluating-agents-that-build-agents)
- "OSWorld 2.0" arXiv:2606.29537 与 [XLANG OSWorld 2.0 排行榜](https://osworld-v2.xlang.ai/)
- "Agents' Last Exam" arXiv:2606.05405 与[排行榜](https://snorkel.ai/leaderboard/agents-last-exam/)
- "GDPval" arXiv:2510.04374 与 [OpenAI GDPval](https://openai.com/index/gdpval/)
- [METR：衡量 AI 完成长耗时任务的能力](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks)与[时间跨度页面](https://metr.org/time-horizons/)（自 2026 年 9 月 8 日起停止更新）
- "RULER" arXiv:2404.06654 与 [NVIDIA/RULER](https://github.com/NVIDIA/RULER)
- "MMMU-Pro" arXiv:2409.02813
- [OpenAI SimpleQA](https://openai.com/index/introducing-simpleqa/) 与 "SimpleQA Verified" arXiv:2509.07968
- "FACTS Grounding" arXiv:2501.03200
- Singh et al. "The Leaderboard Illusion" arXiv:2504.20879 及 LMArena 的回应
- Arena，[AutoEval 分数](https://arena.ai/blog/autoeval-scores)与[智能体分类及单任务成本](https://arena.ai/blog/agent-categories-and-cost)
- "Holistic Agent Leaderboard (HAL)" arXiv:2510.11977
- [Artificial Analysis 方法论](https://artificialanalysis.ai/methodology/intelligence-benchmarking)、[更新日志](https://artificialanalysis.ai/changelog)（v5.0.1，2026 年 11 月 3 日）与 [Epoch Capability Index](https://epoch.ai/benchmarks)
- Desai et al. 涵盖 56 个基准与 53 个模型的基准构念效度研究，arXiv:2609.08812
- Google DeepMind，[双盲 AI 评测试点](https://deepmind.google/blog/piloting-the-worlds-first-double-blind-ai-evaluations/)（2026 年 8 月）
- METR，[OpenAI / Hugging Face 事件调查报告](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/)（2026 年 8 月）
- Anthropic，"Quantifying infrastructure noise in agentic coding evals"（2026 年 2 月）
- Hamel Husain，["Your AI Product Needs Evals"](https://hamel.dev/blog/posts/evals/) 与 ["LLM-as-a-Judge"](https://hamel.dev/blog/posts/llm-judge/)

---

*下一篇：[LLM 应用的 CI/CD](../11-infrastructure-and-mlops/02-cicd.md)。榜单之外的前沿议题另见[研究雷达](../RESEARCH-RADAR.md)。*
