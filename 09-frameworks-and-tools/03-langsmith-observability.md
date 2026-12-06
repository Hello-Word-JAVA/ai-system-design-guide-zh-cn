# LangSmith 可观测性

在 2023 年，LLM 可观测性还只是“记录字符串日志”。而如今，它已经演进为**全轨迹调试（Full Trajectory Debugging）**与**自动化评估流水线（Automated Evaluation Pipelines）**；到了 2026 年底，各大平台正在打通从链路追踪（Trace）、评估（Eval）到微调（Fine-tune）的完整闭环。在拥挤的“LLMOps”赛道中，LangSmith 是 LangChain 原生方案，同层竞品还包括 Langfuse（自 2026 年 1 月起归属 ClickHouse；其 Python SDK 5.2.0 发布于 2026 年 11 月 5 日，自 10 月 14 日起进入新的大版本，要求 Python 3.11+ 以及 Langfuse server v4.59.0 或更高版本，因此直接运行 `pip install langfuse` 会导致 v4 时期的示例代码及自托管 v3 服务端失效）、LangWatch、Braintrust 以及 Arize Phoenix（采用 Elastic-2.0 协议；Dynatrace 于 2026 年 10 月 1 日完成了对 Arize 价值 \$915M 的收购）。Phoenix 21.0.0（10 月 30 日发布）默认开启了身份认证，因此自托管升级前需先配置认证。平台所有权变更如今也成为选型考量标准之一：优先选择支持接入 OpenTelemetry 且允许导出链路追踪（Traces）与数据集（Datasets）的工具。

## 目录

- [可观测性金字塔](#the-observability-pyramid)
- [链路追踪与轨迹](#tracing-and-trajectories)
- [LLM 的单元测试（数据集）](#unit-testing-for-llms-datasets)
- [自动化评估器（LLM-as-Judge）](#automated-evaluators)
- [管理部署：A/B 测试](#ab-testing)
- [平台变更（2026 年 9 月至 10 月）](#platform-changes-september-to-october-2026)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## 可观测性金字塔 <a id="the-observability-pyramid"></a>

1. **顶层（业务价值，Value）**：用户任务是否顺利完成？（成功率，Success Rate）
2. **中层（流转过程，Flow）**：哪个 Agent 节点是性能瓶颈？（单节点延迟 / 成本）
3. **底层（原始数据，Raw）**：确切的 Prompt 与补全输出（Completion）对是什么？（链路追踪，Traces）

---

## 链路追踪与轨迹 <a id="tracing-and-trajectories"></a>

LangSmith 会自动捕获 **LangGraph** 或 **Chain** 中的每一个节点。
- **元数据标记（Metadata Tagging）**：为每条链路追踪打上 `user_id`、`model_tier` 和 `is_canary` 标签。
- **调试器（The Debugger）**：你可以在 LangSmith UI 中“回放”一条链路追踪，修改其中的 Prompt 并查看响应如何变化，无需重新运行整个应用程序。
- **轨迹视图（Trajectories view）**：一种会话级视图（2026 年 9 月推出），用于展示完整的多轮 Agent 运行过程，而非每次仅查看单条 Trace。
- **传输层注意事项**：OpenAI Python SDK 3.0（2026 年 8 月 12 日）和 Anthropic Python SDK 1.0（2026 年 8 月 20 日）已迁移至 `httpx2`。根据 Anthropic 的迁移指南，挂载在 `httpx` 上的插桩工具（如 OpenTelemetry 的 HTTPX instrumentor、Sentry、`respx`、`vcrpy`）可能会静默漏掉 SDK 调用，除非在任何模块导入 `httpx` 之前先执行 `httpx2.alias_httpx()`。在升级 SDK 后，请务必先确认 Span 数据仍能正常上报，再信任风平浪静的监控面板。

---

## LLM 的单元测试（数据集） <a id="unit-testing-for-llms-datasets"></a>

在没有**数据集（Dataset）**的情况下构建 LLM 应用，无异于“凭感觉开发（vibe-based development）”。
- **黄金标准数据集（Gold Standard Datasets）**：一组 `(Input, Expected_Output)` 数据对的集合。
- **标准工作流**：每当用户给出负面反馈时，该次交互会自动灌入“纠偏数据集（Correction Dataset）”，用于后续回归测试。

---

## 自动化评估器 <a id="automated-evaluators"></a>

你不可能每天早上人工检查 1,000 条日志记录。
- **LLM-as-Judge**：使用一个能力强大的模型——理想情况下来自与被测模型不同的模型家族（例如用 Claude Opus 5.5 评估 GPT-6.1 Sol Agent）——从**语气（Tone）**、**准确性（Accuracy）**以及**安全动作执行（Safe Action execution）**等维度对生产模型进行评分。
- **决策模型裁判（Decision-model judges）**：第三层评估方案于 2026 年 9 月面世。TypeSafe 推出的 Jev（抢先体验版，每百万输入 Token 定价 \$0.042，输出不计费）不生成自由文本，而是直接返回带概率值的强类型是/否（yes/no）、选项或分数；LangSmith 于 9 月 21 日将其集成为评估器。LangChain 实测每次调用成本约为 \$0.00035，平均延迟为 0.44 秒，而传统 LLM 裁判延迟为 2.16 至 2.83 秒（厂商自测数据）。但需要注意一个问题：一项配对研究（arXiv 2609.29769）发现，在 Jev 最确信的错误样本中，约 96% 的 LLM 裁判判定结果也重复了相同的错误答案，且裁判级联（judge cascades）最多仅带来 2.7 个百分点的提升。因此，建议将决策模型用于全量 100% 流量的低成本二元校验，在需要书面理由说明的场景保留 LLM 裁判，并始终维护一套人工标注的黄金数据集——因为在不同裁判之间做级联升级并不能捕获相关性错误（correlated errors）。
- **自定义评估器（Custom Evaluators）**：用于检查正则表达式匹配、JSON Schema 合法性或毒性（Toxicity）分数的 Python 函数。

---

## A/B 测试 <a id="ab-testing"></a>

LangSmith 支持线下的**实验对比（Experiment Comparison）**与线上的变体标记（variant tagging）。流量切分与回滚机制位于你的部署层（特性开关 Feature Flags 或网关），而非链路追踪工具内部：
- 将 2% 的流量分配给新版“System Prompt”，并为每条 Trace 标记对应的变体标识。
- 对采样 Trace 运行在线评估器，近实时对比各变体的**成功率（Success Rate）**与 **Token 成本（Token Cost）**。
- 将失败率阈值告警接入特性开关系统，以便触发自动回滚。

---

## 平台变更（2026 年 9 月至 10 月） <a id="platform-changes-september-to-october-2026"></a>

| 变更项 | 日期 | 架构设计影响 |
|---|---|---|
| 采用基于 LangChain 标准单位的**按用量计费（Usage-based pricing）**（1 LSU = \$1），取代原有的按次运行及运行时长计费 | 2026 年 10 月 1 日 | 部署算力与链路追踪均以 LSU 计价（企业版价目表显示可观测性与评估为每条 Trace 0.0075 LSU），因此 Trace 体量直接成为预算项。应对高并发、低价值的 Trace 进行采样，仅对错误请求与金丝雀流量保留全量追踪，并在对全量流量开启在线评估器前重新测算成本模型 |
| SaaS 扩展保留期的 Trace **最长保留 180 天** | 2026 年 9 月 14 日起 | SaaS 追踪存储并非审计日志。若合规要求更长的留存周期，应导出至自有存储，或采用自托管 / BYOC 部署（保留策略不变） |
| **LangSmith Fine-Tuning** 开启公测（`smithtune` CLI） | 2026 年 9 月 24 日 | 追踪到的轨迹可通过 Fireworks 或 Baseten 转化为开源权重模型的 SFT 或 LoRA 微调任务，随后进行评估与部署。由于 OpenAI 正在逐步停止自助微调服务（自 2027 年 1 月 6 日起不再接受活跃客户的新微调任务），此能力尤为关键 |
| **Engine v2** | 2026 年 9 月 24 日至 25 日 | 支持红队测试假设生成、错误/延迟/成本趋势与重复工具调用检测，以及在更广泛评估集上验证拟议修复方案。LangChain 表示新版 Engine 的用量额度消耗降低了 40% |
| SDK 发布节奏 | 2026 年 8 月至 10 月 | `langsmith` 从 0.11.0（8 月 14 日）升级至 0.14.16（10 月 29 日），仅 10 月就发布了 14 个版本：应像其他依赖一样锁定版本号 |

---

## 面试问题 <a id="interview-questions"></a>

### Q：为什么“链路追踪归因（Trace Attribution）”对 Staff 级工程师至关重要？

**高分回答：**
在复杂的多智能体系统中，最终输出可能很差，但真正的错误其实发生在 10 步之前的某个“Researcher（研究员）”节点。如果没有**链路追踪归因**，你只能盲猜应该修改哪里的 Prompt。归因能力让我能够看清完整的**推理链条（Line of Reasoning）**——我可以定位到是“Researcher”未能找到正确的 URL，进而导致后续“Summarizer（总结器）”产生幻觉。这使得团队能够进行**定点优化（Targeted Optimization）**，而不是漫无目的地做泛泛的“提示词工程（Prompt Engineering）”。

### Q：如何证明引入 LangSmith 这类可观测性平台的成本是合理的？

**高分回答：**
这笔成本可以被**研发生产力（Developer Productivity）**和 **Token 效率（Token Efficiency）**的提升所抵消；此外，自 2026 年 10 月 1 日 LangSmith 转向按用量计费后，费用随实际追踪量线性扩展，因此我可以按 Trace 规模而非按席位（seat）来规划预算。一名工程师花一天时间“猜测”模型为何失效的人力成本，就远超月度订阅费用。更重要的是，借助 LangSmith 识别“冗余绕路（Meandering）”的 Agent（即执行步数过多的 Agent），我可以优化图结构，将平均执行步数从 8 步压缩至 5 步。由于每一步都会重复发送不断增长的上下文，这一优化带来的输入 Token 降幅将远超步数减少 37.5% 的表面比例——在输入输出 Token 比动辄数百比一的 Agent 负载下，这种收益非常可观。同时我还会为评估裁判单独编制预算：对每条 Trace 运行 LLM 裁判的开销可能超过可观测性平台本身的费用，因此“对 100% 流量使用低成本决策模型裁判 + 对采样流量使用 LLM 裁判”是一个合理的默认方案。

---

## 参考资料 <a id="references"></a>
- LangChain. "LangSmith Observability" 文档：https://docs.langchain.com/langsmith/home
- LangChain. LangSmith 计费说明（2026 年 10 月 1 日起按用量计费）：https://docs.langchain.com/langsmith/billing
- LangChain. "LangSmith Engine, agents, fine-tuning and trajectories"（2026 年 9 月）：https://www.langchain.com/blog/langsmith-engine-agents-fine-tuning-trajectories
- Rao 与 Callison-Burch. "JEV vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places"（arXiv 2609.29769，2026 年 9 月）：https://arxiv.org/abs/2609.29769

---

*下一篇：[LlamaIndex 与以数据为中心的 AI](04-llamaindex.md)*
