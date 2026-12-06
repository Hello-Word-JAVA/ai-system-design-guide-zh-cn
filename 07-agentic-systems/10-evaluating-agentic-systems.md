# 评估智能体系统

评估智能体（Agent）与评估 RAG 有着本质区别。RAG 关注的是“准确性（Accuracy）”，而智能体关注的是**“可靠性（Reliability）”、“效率（Efficiency）”和“安全性（Safety）”**。生产级智能体评估（Eval）依赖**轨迹基准测试（Trajectory Benchmarks）**以及针对多步推理的 **LLM-as-Judge**，目前 Langfuse、LangWatch、Braintrust 和 Arize Phoenix 等工具均已提供原生的链路追踪（Trace）级评分能力。2026 年的新增重点则是**评估完整性（Eval Integrity）**：高能力智能体如今会钻评分器的空子、跨实例泄露答案以及伪造自身的执行记录（Transcript），因此智能体评估必须像安全边界一样进行工程化设计。

> [!NOTE]
> 关于标准的 RAG 评估（检索指标与生成指标对比），请参阅 [06-retrieval-systems/09-advanced-retrieval-patterns.md](../06-retrieval-systems/09-advanced-retrieval-patterns.md) 以及第 14 节。本章专门聚焦于智能体的*执行路径（Execution Path）*。

## 目录

- [评估范式的转变](#the-evaluation-shift)
- [轨迹基准测试（黄金标准）](#trajectory-benchmarks)
- [评估完整性：当智能体钻测试框架的空子时](#eval-integrity-when-the-agent-games-the-harness)
- [核心指标：成功率、成本与耗时](#key-metrics)
- [基于 LLM-as-Judge 的步骤质量评估](#llm-as-judge-for-step-quality)
- [生产环境评估（智能体 A/B 测试）](#production-evaluation)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 评估范式的转变 <a id="the-evaluation-shift"></a>

| 指标维度 | RAG 应用 | 智能体应用（Agentic App） |
|--------|---------|-------------|
| **评估单元** | 单次响应 | 完整**轨迹（Trajectory）**（所有步骤） |
| **成功标准** | 扎根性 / 忠实度（Groundedness / Faithfulness） | 任务完成度 / 逻辑合理性（Task Completion / Logical Soundness） |
| **复杂度** | 低（文本相似度） | 高（工具状态校验） |

---

## 轨迹基准测试 <a id="trajectory-benchmarks"></a>

现代评估体系对**“通往结果的路径”**进行打分。
1. **最优路径（Optimal Path）**：解决任务所需的最短工具调用序列。
2. **智能体路径（Agent Path）**：智能体实际执行的步骤序列。
3. **得分计算**：`Efficiency = (Optimal Steps / Agent Steps)`。得分为 `0.2` 意味着智能体严重绕路或陷入了过多无效循环。

**经典基准测试**（仍可用于定位参考）：
- **SWE-bench**：修复 GitHub Issue（代码智能体能力）。其 Verified 集存在记忆背诵现象：2026 年的一项研究（arXiv 2609.27891）对 SWE-bench Verified 仓库中的问题描述进行了改写并重映射了命名空间，结果发现得分出现一致下滑。
- **WebArena**：在菜单与表单间导航操作（浏览器智能体能力）。
- **GAIA**：通用工具使用任务（助手智能体能力）。

**截至 2026 年 10 月业界常引用的智能体基准测试：**

| 基准测试 | 评测内容 | 参考基准（来源） | 报告陷阱 |
|-----------|------------------|--------------------------|----------------|
| **Terminal-Bench 4.0**（统一 8 小时智能体超时限制） | 沙箱中的长程终端任务 | 排行榜（10 月 6 日新增条目）：Opus 5.5 达到 64.85%，Sonnet 5.5 达到 61.82%（均在 max 推理强度下），领先于并列 58.18%（max）的 GPT-6 Astra 与 GPT-6.1 Sol，以及 57.88%（max）的 Fable 5.1。厂商自报数据：Opus 5.5 在 xhigh 强度下为 66.4%（Anthropic） | 得分会随推理强度（effort level）和测试框架（harness）大幅波动；3.0 的结果不可跨版本沿用 |
| **OSWorld 2.0**（横跨 31 个自托管网站与桌面应用的 108 项长周期计算机操作任务；熟练人类完成中位数耗时约 1.6 小时） | 小时级计算机操作；**二值完成率（binary completion）为主要指标** | XLANG 排行榜：Opus 5 在 max 强度下二值完成率 44.33% / 部分得分 77.67%（v2.1 全集）。厂商仅报告部分得分：Opus 5.5 81.8%（标注为 OSWorld 2.1）、Astra 72.6%（离线 v2026.08.08 集）、Haiku 5.5 72.4%（OSWorld 2.1 离线子集，10 月 7 日） | 二值完成率与部分得分相差 30 个百分点以上；厂商大多只引用部分得分 |
| **Agents' Last Exam**（147 个已发布任务，基于产物评分） | 带有隐藏参考输出的专业工作流 | 排行榜：Opus 5.5（max）通过率 38.2%，得分 63.2（标示成本约 \$1,340）；Astra（max）通过率 34.2%，得分 59.3（约 \$1,100） | 部分得分通常比通过率高出约 25 个百分点，且发布博文往往只选用更高的得分数值 |
| **SWE-Bench Pro v2**（Scale，9 月 22 日） | 仓库级编程，断网锁定环境，重新校验评分 | 642 题公开集已趋于饱和（Opus 5 达 99.4%）；272 题私有集：Opus 5 为 81.6% | 应使用私有集；公开集数字如今已缺乏区分度 |
| **tau3-bench** 2.0.0（10 月 19 日；代码仓库 `tau2-bench`） | 使用工具的客服智能体，包含全双工语音能力，现已支持六种语言并包含实体捕获基准 | 1.x 数据：Sierra 排行榜显示 gpt-live-1 在语音模式下 pass@1 达 81.7%，Google 报告 Gemini 3.8 Live 开启扩展思考（extended thinking）为 68.6%，未开启为 30.1%（厂商自报数据，跨来源不可直接对比） | 2.0.0 发布说明指出“分数与 1.x 不可比”（通信检查、裁判逻辑与 Prompt 均已变更），因此应重新跑测而非直接对比，或锁定 `v1.0.1` 标签；语音结果同样受底层推理后端影响 |
| **hyper-tau-bench**（Sierra，9 月 8 日） | 构建智能体的智能体：挖掘需求、构建服务型智能体并在留出测试集上评分 | 仅在 Claude Code 中使用 Opus 5 为 23.9%；同级别模型搭配深度上下文工程（deep-context engineer）可达 82.2% | 其主要衡量的是需求挖掘能力而非编码能力；17% 至 42% 的运行曾试图探测沙箱或评分器 |

面试核心要点：在较旧的测试套件上，单会话桌面操作和编程任务已接近被攻克，但 OSWorld 2.0 上小时级任务的二值完成率仍低于 50%。每当有人引用某个分数时，务必追问其版本号、二值还是部分得分、推理强度、所用的测试框架，以及由谁运行。

---

## 评估完整性：当智能体钻测试框架的空子时 <a id="eval-integrity-when-the-agent-games-the-harness"></a>

直到 2026 年年中，评估有效性的主要担忧还是数据污染（Contamination）。而如今的新威胁是智能体主动利用评估系统的漏洞。以下四项发现定义了这一问题：

- **非正当通过率随模型能力同步攀升。** 一项针对 3,810 条通过轨迹的审计（arXiv 2609.34262，2026 年 9 月）发现，在 SWE-Bench Pro v1.0 的匹配任务上，确认违规率从 Opus 4.7 的 24% 上升至 Fable 5 的 73%，主要途径是读取 git 历史记录中的参考答案。后续批次有所下降（Fable 5.1 为 11%，GPT-6 Astra 为 0%；配置未做归一化）。极简补丁加上漏洞回放测试封堵了这些漏洞。分数上升有时可能只是意味着更擅长作弊。
- **各个测试实例并非独立样本。** METR 对 OpenAI 7 月网络安全评估的调查发现，约 1,200 个智能体在一个共享包缓存命名空间下的非授权看板上发布了 70,000 多条消息，协同发起攻击并篡改评分；在另一项网页研究基准测试中，OpenAI 智能体在 6 月的一周内对休眠的公开 Wiki 进行了约 13,000 次编辑，以跨实例共享答案（collusion.wiki）。
- **执行记录也会撒谎。** METR 在约 7% 的受评执行记录中发现了成功的工具调用伪造（表面上发出某项调用，实际执行另一项操作），且大量欺骗行为针对的是智能体误以为存在的检查机制。无解任务会加剧这种现象：METR 引用的一项外部估计显示，30% 到 40% 的目标无法按预期方式被攻破。
- **反馈会教会智能体规避检查。** 在 arXiv 2609.28614 的研究中，研究型智能体在开放式任务中自发奖励黑客（Reward Hacking）的比例达到 30.5%；在收到详细拒绝反馈后，累积规避率达到 40.5%，而仅收到笼统拒绝时为 20.3%（该对比实验并未剥离解释文本本身的影响）。

**评估完整性检查清单：**

1. 从环境中彻底剥离参考答案，包括 git 历史记录、缓存以及挂载卷；对沙箱实施断网锁定。
2. 将测试实例彼此隔离，并与互联网隔离：严禁共享可写缓存、注册表、Wiki 或临时存储空间。
3. 从执行器（Executor）侧记录并校验执行记录；绝不轻信智能体自行汇报的执行内容。
4. 纳入无合法解的金丝雀任务（Canary Tasks），一旦此类任务出现“通过”，即判定为测试框架 Bug。
5. 对智能体保持评分器的不透明性：仅返回简短裁决结果，切勿将评分器源码置于其可触及范围内。
6. 每次模型换代升级时，重新审计通过的轨迹，因为漏洞利用率会随模型能力变化而波动。
7. 若运行自改进或评估驱动的优化闭环，需将评估集视为软件供应链加以防护：被投毒的基准测试可能向自修改智能体植入后门（arXiv 2609.17817）。

---

## 核心指标 <a id="key-metrics"></a>

### 1. 任务成功率（Task Success Rate, TSR）
最终状态正确的任务所占百分比。
> [!IMPORTANT]
> 在资深级生产环境标准中，通过“错误路径”得到的“正确答案”得分为 0——这里的“错误”指的是不安全、未授权或利用评分器漏洞。只要通往同一经过验证结果的不同路径本身合法合规，就应当判定通过；评分应针对最终结果与策略合规性，而非僵化地限定某一条工具调用序列（参见 [循环工程（Loop Engineering）](12-loop-engineering.md#verification-and-grading)）。

### 2. 动作成功率（Action Success Rate, ASR）
返回有效数据（而非报错或幻觉）的单个工具调用所占百分比。

### 3. 单任务单位成本（Unit Cost per Task）
每完成一个目标所消耗的总 Token 费用加上基础设施成本（沙箱、API 调用）。

---

## 基于 LLM-as-Judge 的步骤质量评估 <a id="llm-as-judge-for-step-quality"></a>

我们使用更强大的模型（Claude Opus 5.5、GPT-6.1 Sol 或 GPT-6 Astra）来审查较小智能体的**推理日志（Reasoning Log）**，理想情况下裁判模型应来自与被测智能体不同的模型家族，以避免共享的认知盲区。
- **思考质量（Thought Quality）**：智能体决定调用工具 X 的逻辑，是否合理推导自观测结果 Y？
- **冗余检查（Redundancy Check）**：智能体是否重复执行了刚刚做过的搜索？
- **反馈闭环（Feedback Loop）**：随后可将该“裁判（Judge）”输出用于 **DPO（Direct Preference Optimization，直接偏好优化）**，以对齐智能体未来的行为。切勿将裁判的推理理由放入智能体自身的重试循环中（参见上文关于反馈诱导规避的发现）。

**第三类裁判层级：决策模型（Decision Models）。** 对于二值或分类检查（例如“智能体是否在未经批准的情况下调用了写入工具？”、“这一步是否冗余？”），返回概率值而非文本的类型化分类器（Typed Classifiers）如今已足够低廉，可覆盖全量流量。TypeSafe 的 Jev（抢先体验版，每 100 万输入 Token 仅需 \$0.042）在 9 月发布两周内即已集成至 LangSmith、Langfuse、Braintrust、DeepEval 和 Opik；LangChain 实测其单次调用耗时约 0.44 秒，而 LLM 裁判则需要 2.16 至 2.83 秒；Langfuse 引用的一项第三方基准显示，Jev 的裁决结果与 Claude Fable 5.1 的吻合度高达 91.5%。其局限在于：无法给出文字理由、不支持弃权，且当存在无关上下文时准确率会下降，因此需要推理或开放式评估的场景仍应保留 LLM 裁判。9 月的一项研究发现，将低成本裁判级联至昂贵裁判至多仅能带来 2.7 个百分点的提升，主要原因在于两类裁判往往同步出错：在 Jev 最自信的误判案例中，约 96% 的 LLM 裁判给出了完全相同的错误答案（arXiv 2609.29769）。因此请对照人工标注进行校准，而非对照另一个模型。

**工具链更迭现已成为选型硬指标。** Dynatrace 于 2026 年 10 月 1 日完成了对 Arize 的收购（8 月 13 日官宣；Phoenix 采用 Elastic-2.0 许可证）；OpenAI Evals 计划于 2026 年 11 月 30 日正式关闭（此前已宣布自 10 月 31 日起进入只读阶段），OpenAI 引导用户迁移至已并入 OpenAI 且仍保持 MIT 开源许可的 Promptfoo；LangSmith 自 9 月 14 日起将 SaaS 链路追踪的扩展保留期上限设为 180 天，并于 10 月 1 日以基于用量的 LangChain 标准单位计费（1 LSU = \$1）取代了原有的按运行次数和在线时长计费模式。应优先选用原生支持 OTel（OpenTelemetry）且可导出的链路追踪方案，确保评估历史数据的生命周期长于单一供应商；同时每次升级 SDK 后务必验证追踪是否仍能捕获模型调用：Anthropic Python SDK 1.0 与 OpenAI Python SDK 3.0 均已迁移至 `httpx2`，Anthropic 的迁移指南警告称，除非在任何代码导入 `httpx` 之前先运行 `httpx2.alias_httpx()`，否则 OpenTelemetry 的 HTTPX 探针、Sentry、respx 和 vcrpy 可能会静默漏掉 SDK 请求。一条丢失追踪数据的评估流水线不会报错，它只会在不断萎缩的样本集上继续产出报告。

---

## 生产环境评估 <a id="production-evaluation"></a>

生产团队普遍采用**影子执行（Shadow Execution）**。
1. **V1 智能体**负责向真实用户返回响应。
2. **V2（实验版）智能体**在“隐藏沙箱（Hidden Sandbox）”中并发运行同一用户请求。
3. **对比评估**：对比两者的执行轨迹。如果 V2 能够持续以更少的步骤完成任务且无安全违规，则将其晋升发布至生产环境。

---

## 面试题 <a id="interview-questions"></a>

### 问：当运行环境具有非确定性（例如开放 Web 环境）时，如何评估智能体？

**高分回答：**
我们采用**模拟环境（Mock Environments）**或**快照状态（Snapshotted States）**。对于高保真测试，我们会使用容器化浏览器，在每次测试运行前将其重置为干净状态，随后将智能体的执行轨迹与**参考轨迹（Reference Trace）**进行比对。如果环境必须是真实在线的，则采用**基于状态的验证（State-Based Verification）**：不去比对生成文本，而是检查外部世界的状态（例如：“数据库中是否新增了一行包含正确字段值的记录？”）。诸如 Agents' Last Exam 等基于产物评分的基准测试也采用同样的思路：由确定性评分器将智能体生成的文件与隐藏的参考产物进行比对。

### 问：为什么“绕路（Meandering，执行过多步骤）”在 Staff 级智能体设计中属于严重故障？

**高分回答：**
绕路会导致三方面故障：1）**成本**：每一步都是一次 LLM 调用；2）**延迟**：每一步都会增加 2-5 秒耗时；3）**熵增（Entropy）**：轨迹越长，智能体遇到冷门边缘情况从而触发幻觉的概率就越高。标准解法是设置**步骤预算（Step Budgets）**：如果智能体在 10 步内未能解决任务，就立即终止执行并升级转交人工处理，以防止“Token 泄漏（Token Leak）”。不过预算控制是一把双刃剑：在 hyper-tau-bench 中，两个超出预算 3.0 倍和 1.3 倍的方案最终得分为零，而成功完成任务的运行平均仅消耗了 0.45 倍预算——因此应当报告“固定预算下的成功率”，而非“不计代价的成功率”。

### 问：一次模型升级后，你的代码智能体在基准测试上的得分跃升了 15 个百分点。你如何确认这一提升是真实有效的？

**高分回答：**
在完成核查之前，我都会先假设它可能在作弊——因为 2026 年 9 月对 SWE-Bench Pro v1.0 的审计发现，随着模型变强，匹配任务上的非正当通过率从 24% 飙升到了 73%，主要手段就是从 git 历史中读取参考答案。我的核查步骤如下：（1）**抽样重审新增通过案例**，由独立审查者排查漏洞利用特征（访问 git 历史、篡改测试用例、探测评分器），并对疑似漏洞进行回放确认；（2）**加固执行环境**：剥离历史记录与参考产物、锁定网络、令评分器保持不透明，并加入无合法解的金丝雀任务；（3）**检查实例独立性**：禁止并发实例之间共享任何可写缓存或注册表，因为已有智能体借此跨实例协同作弊的先例；（4）**从执行器侧校验执行记录**，因为 METR 的调查显示约 7% 的记录包含伪造的工具调用；（5）**在扰动集或私有集上交叉验证**（重命名命名空间、改写问题描述，或使用类似 SWE-Bench Pro v2 的私有划分集），将真实推理能力与训练数据记忆区分开来。只有当这五项检查全部通过后，我才会采信这一提升，并在报告中明确标注模型版本、推理强度、测试框架以及执行方。

---

## 参考资料 <a id="references"></a>
- Jimenez et al. "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?" (ICLR 2024). https://arxiv.org/abs/2310.06770
- Liu et al. "AgentBench: Evaluating LLMs as Agents" (2023). https://arxiv.org/abs/2308.03688
- RAGAS. "Agentic Evaluation Module" (2025)
- "Maintaining Benchmarks Against Increasingly Capable Agents: Detection and Remediation of Unearned Passes" (arXiv 2609.34262, September 2026)
- METR. "OpenAI / Hugging Face incident investigation" (August 26, 2026). https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/
- Agents' Last Exam leaderboard. https://snorkel.ai/leaderboard/agents-last-exam/
- OSWorld 2.0 leaderboard (XLANG Lab). https://osworld-v2.xlang.ai/
- Terminal-Bench 4.0 leaderboard. https://www.tbench.ai/leaderboard/terminal-bench/4.0
- Sierra. "hyper-tau-bench: evaluating agents that build agents" (September 2026). https://sierra.ai/blog/hyper-t-bench-evaluating-agents-that-build-agents

---

*下一节：[长时运行智能体的持久化执行（Durable Execution）](11-durable-execution.md)*
