> [!IMPORTANT]
> **非官方简体中文全量精译版声明（Unofficial Simplified Chinese Translation）**
> - 本仓库完整翻译自开源项目 [ombharatiya/ai-system-design-guide](https://github.com/ombharatiya/ai-system-design-guide)（原作者：[Om Bharatiya](https://github.com/ombharatiya)），覆盖全书 **20 大核心章节与根目录专题共 143 篇文档（100% 全量汉化）**，遵循 [MIT License](LICENSE) 协议开源发布。
> - 本项目为社区维护的非官方简体中文版本，与原作者无商业关联；文内保留的在线站点、模拟面试预约（EngineBogie / Topmate）及社交账号信息均归属英文上游原作者所有。
> - 如中文译文与英文原版存在歧义或版本更新滞后，请以[英文上游原仓库](https://github.com/ombharatiya/ai-system-design-guide)为准。

# 🧠 AI 系统设计指南（AI System Design Guide）
### 面试与生产实践完整参考手册

<p align="center">
  <a href="https://www.aidaddy.tech"><img src="assets/badges/read-online.svg" alt="在 aidaddy.tech 在线阅读本指南"></a>
  <a href="https://enginebogie.com/u/ombharatiya"><img src="assets/badges/mock-interview.svg" alt="在 EngineBogie 预约 1 对 1 模拟面试"></a>
  <a href="https://topmate.io/ombharatiya"><img src="assets/badges/mentorship.svg" alt="在 Topmate 预约导师辅导"></a>
</p>
<p align="center">
  <sub>🌐 在 <b><a href="https://www.aidaddy.tech">aidaddy.tech</a></b> 享受即时搜索体验。🎯 与 Om 进行 1 对 1 模拟面试与职业辅导。⭐ 点亮 Star 支持本项目。</sub>
</p>

<p align="center">
  <a href="https://github.com/ombharatiya"><img src="assets/badges/github-follow.svg" alt="在 GitHub 上关注"></a>
  <a href="https://x.com/ombharatiya"><img src="assets/badges/x-account.svg" alt="在 Twitter 上关注"></a>
  <a href="https://linkedin.com/in/ombharatiya"><img src="assets/badges/linkedin-connect.svg" alt="在 LinkedIn 上建立联系"></a>
</p>

<p align="center">
  <b>如果本指南对你有所帮助，欢迎在 GitHub 上关注 <a href="https://github.com/ombharatiya">@ombharatiya</a>，以及关注 <a href="https://x.com/ombharatiya">X</a> 和 <a href="https://linkedin.com/in/ombharatiya">LinkedIn</a>，以便在新章节、模型刷新与面试题发布时第一时间收到通知。</b>
</p>

<p align="center">
  <a href="https://github.com/ombharatiya/ai-system-design-guide/commits/main"><img src="assets/badges/upstream-sync.svg" alt="上游同步版本"></a>
  <a href="README.md"><img src="assets/badges/zh-coverage.svg" alt="100% 全量中文精译"></a>
  <a href="LICENSE"><img src="assets/badges/license-mit.svg" alt="MIT 开源协议"></a>
  <a href="CONTRIBUTING.md"><img src="assets/badges/prs-welcome.svg" alt="欢迎提交 PR"></a>
  <a href="https://github.com/ombharatiya/ai-system-design-guide"><img src="assets/badges/upstream-repo.svg" alt="英文上游原仓库"></a>
  <a href="https://github.com/ombharatiya/ai-system-design-guide/issues"><img src="assets/badges/upstream-issues.svg" alt="上游讨论区"></a>
</p>


> **面向生产级 AI 系统的活文档参考指南。** 持续更新，兼具面试所需的深度。

这是一份实用且持续更新的指南，涵盖 AI 系统设计、RAG 架构、LLM 工程、智能体 AI（Agentic AI）、MCP 与 A2A 协议以及 AI 工程面试准备。内容覆盖生产级模式、模型选型、评测（Evaluation）以及源自 Staff 级面试的真实世界案例研究。

**初次来访？** 可直接跳转至 [193 道面试题库](00-interview-prep/01-question-bank.md)、[RAG 基础章节](06-retrieval-systems/01-rag-fundamentals.md)，或学习如何[为生产环境选择合适的 LLM](02-model-landscape/01-model-taxonomy.md)。

---

## 📚 快速导航

| 我想…… | 从这里开始 |
|--------------|------------|
| **准备面试** | [面试题库](00-interview-prep/01-question-bank.md) → [答题框架](00-interview-prep/02-answer-frameworks.md) |
| **与真实面试官实战演练** | [预约 1 对 1 模拟面试或导师辅导](https://enginebogie.com/u/ombharatiya)（也可在 [Topmate](https://topmate.io/ombharatiya) 预约） |
| **快速掌握 AI 系统** | [LLM 内部原理](01-foundations/01-llm-internals.md) → [RAG 基础](06-retrieval-systems/01-rag-fundamentals.md) |
| **构建生产级 RAG** | [分块策略](06-retrieval-systems/02-chunking-strategies.md) → [向量数据库](06-retrieval-systems/04-vector-databases.md) → [重排序策略](06-retrieval-systems/06-reranking-strategies.md) → [大规模生产级 RAG](06-retrieval-systems/14-production-rag-at-scale.md) |
| **进阶检索技术** | [上下文检索（Contextual Retrieval）](06-retrieval-systems/10-contextual-retrieval.md) → [ColBERT](06-retrieval-systems/11-late-interaction-colbert.md) → [多模态 RAG](06-retrieval-systems/12-multimodal-rag.md) |
| **设计多租户 AI 系统** | [访问控制](12-security-and-access/02-access-control.md) → [案例研究](16-case-studies/08-multi-tenant-saas.md) |
| **构建智能体（Agent）** | [智能体基础](07-agentic-systems/01-agent-fundamentals.md) → [MCP 与 A2A](07-agentic-systems/03-tool-use-and-mcp.md) → [LangGraph](09-frameworks-and-tools/02-langgraph-orchestration.md) |
| **运行自主驱动的智能体循环** | [循环工程（Loop Engineering）](07-agentic-systems/12-loop-engineering.md)（四个循环层级、终止条件、预算控制、验证机制与极限循环优化 loopmaxxing） |
| **工具调用与计算机操控智能体** | [技术全景](17-tool-use-and-computer-agents/01-tool-use-landscape.md) → [OpenClaw](17-tool-use-and-computer-agents/03-openclaw-deep-dive.md) → [安全与治理](17-tool-use-and-computer-agents/07-safety-and-governance.md) |
| **自主编程智能体** | [Claude Code](09-frameworks-and-tools/09-claude-code.md) → [OpenCoder 全景指南](09-frameworks-and-tools/10-opencoderguide.md) |
| **应对框架版本快速更迭** | [应对框架频繁迭代](09-frameworks-and-tools/12-navigating-framework-churn.md)（过时教程、版本锁定与真正该学的内容） |
| **选择合适模型（2026）** | [模型分类体系](02-model-landscape/01-model-taxonomy.md) → [定价与成本](02-model-landscape/03-pricing-and-costs.md) |
| **在生产环境中评测 AI** | [AI Eval 综合指南（Phoenix/Langfuse）](ai_evals_comprehensive_study_guide.md) → [AI Eval 完整指南（LangWatch/Langfuse）](ai_evals_complete_guide_langwatch_langfuse.md) |
| **正确解读基准测试与排行榜** | [基准测试与排行榜](14-evaluation-and-observability/03-benchmarks-and-leaderboards.md)（指标饱和、数据污染与评测框架差异） |
| **追踪前沿研究（2026）** | [前沿研究雷达](RESEARCH-RADAR.md)（热门论文与下一步学习重点） |
| **构建语音智能体** | [实时语音智能体](18-voice-and-audio-agents/01-realtime-voice-agents.md)（流水线 vs 端到端语音到语音 vs 全双工前端、延迟与每分钟成本） → [语音 AI 面试题](00-interview-prep/01-question-bank.md#voice-ai-questions) |
| **跨模型路由与网关接入** | [AI 网关与模型路由](11-infrastructure-and-mlops/03-ai-gateways-and-model-routing.md)（降级容灾、限流与 LiteLLM） |
| **控制 AI 成本** | [FinOps 与 Token 经济学](11-infrastructure-and-mlops/04-finops-and-token-economics.md)（缓存、批处理、成本归因与单位经济效益） |
| **满足 AI 合规监管要求** | [AI 治理与合规](13-reliability-and-safety/04-ai-governance-and-compliance.md)（欧盟 AI 法案、NIST RMF 与落地实践） |
| **生成图像、视频与音频** | [多模态生成](19-multimodal-generation/01-multimodal-generation.md)（流水线、内容溯源与评测） |
| **训练推理模型** | [RLVR 与 GRPO](03-training-and-adaptation/08-rlvr-and-reasoning-models.md)（o 系列与 R1 的训练原理） |
| **本地运行模型** | [端侧与边缘部署](04-inference-optimization/09-on-device-and-edge-deployment.md)（Ollama vs vLLM、量化与硬件选型） |
| **让智能体具备防崩溃能力** | [持久化执行（Durable Execution）](07-agentic-systems/11-durable-execution.md)（状态重放、精确一次语义与 Temporal） |
| **构建 AI 数据层工程** | [面向 AI 的数据工程](06-retrieval-systems/15-data-engineering-for-ai.md)（数据摄取、去重、PII 脱敏与去污染） |
| **寻找学习 AI 的最佳课程** | [推荐课程与学习路径](COURSES.md) |
| **从现有岗位转型到 AI 领域** | [岗位转型指南](TRANSITION_GUIDE.md) |
| **了解 2026 年 AI 就业市场** | [就业市场趋势](00-interview-prep/06-job-market-trends-2026.md) |
| **快速获取常见问题的解答** | [常见问题解答（FAQ）](00-interview-prep/07-faq.md)（RAG、智能体、模型、Eval、推理、记忆与安全） |
| **查阅专业术语** | [术语表](GLOSSARY.md)（完整术语定义） |

### 选择学习路径

```mermaid
flowchart TD
    A["新访客"] --> B{"你的目标"}
    B -->|"准备面试"| C["面试题库"]
    B -->|"构建 RAG"| D["RAG 基础"]
    B -->|"构建智能体"| E["智能体基础"]
    B -->|"模型选型"| F["模型分类体系"]
    B -->|"评测 AI"| G["AI Eval 指南"]
    C --> H["答题框架"]
    D --> I["分块策略 + 向量数据库"]
    E --> J["MCP 与工具调用"]
    F --> K["2026 模型定价"]
    G --> L["Phoenix 或 LangWatch"]
```

---

## 🎯 为什么需要本指南

**传统技术图书在出版付印之前就已经过时了。** 本指南是一份活文档：每当新模型发布、架构模式演进时，内容都会同步更新。

| 本指南 | 传统纸质图书 |
|------------|---------------|
| 2026 年 12 月最新模型（GPT-6.3 Astra、GPT-6.2 Astra/Sol、Claude Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.1、GPT-6.1 Terra/Sol、GPT-6 Astra/Sol/Luna、Gemini 4 Argon、Gemini 3.8 Flash、Grok 4.7、Muse Wonder、Muse Spark 1.3、DeepSeek V4.1-Flash、Mistral Large 4、MiMo-V2.6、GLM-5.3、Kimi K3.1 Pro、Qwen3.8） | 仍停留在 GPT-4 |
| MCP 规范 2026-07-28、A2A v1.0.1、OpenClaw、Computer Use、全双工语音智能体（Full-Duplex Voice Agents）、Agentic RAG、ColBERT、潜空间推理（Latent Reasoning）、MoE 推理服务（MoE Serving） | 书中完全不存在 |
| 附带 2026 年 11–12 月核验日期的真实定价 | 价格早已失真 |
| Staff 级面试问答（截至 2026 年 11 月共 193 题，包含语音 AI 专项及近期候选人面经轮次）+ 就业市场趋势 | 只有泛泛而谈的问题 |

**快速模型选型指南（2026 年 12 月 OpenAI 模型刷新版）：**

- **智能体编程与高难度生产任务：** Claude Opus 5.5（每 1M Token $4/$20），Anthropic 官方建议客户优先采用的默认模型（在 Artificial Analysis Intelligence Index v5.0.1 中得分 59）；若在 OpenAI 栈追求最高推理上限、原生音视频理解或最长 24 小时自主运行的 Persistent Mode（持久模式），12 月 11 日发布的 **GPT-6.3 Astra**（`gpt-6.3-astra`，$8/$40，缓存读取 $0.40）在 AA v5.0.2（`max`）拿下 **64 分**，价格较初代 GPT-6 Astra（$10/$50）下调 20%。
- **生产环境默认首选：** $2/$10 价位档，包括 **Claude Sonnet 5.5** 与 11 月 17 日升级的 **GPT-6.2 Sol**（`gpt-6.2-sol`，AA 得分 57，追平了 9 月初代 GPT-6 Astra 的上限得分，缓存读取同为 $0.10 / 0.05x）。可将智能体集群、对话系统及通用工作负载优先路由至此档位。Gemini 4 Argon（10 月 13 日正式发布 GA）自 12 月 1 日起按 $4/$20 计费，且仅支持隐式缓存（Implicit Caching）。
- **全新中端档位：** GPT-6.1 Terra（$1/$5，10 月 26 日发布）将 $2/$10 档位的价格减半，在指数榜上得分 51（注意 OpenAI 采用非对称版本号演进：当前现役四级梯队为 `gpt-6.3-astra`、`gpt-6.2-sol`、`gpt-6.1-terra` 与 `gpt-6-luna`，官方未发布 6.1/6.2 Luna 或 6.2 Terra）。在为更大模型付费之前，建议先在稳态流量上对其进行对比评测。
- **能力上限之选：** **GPT-6.3 Astra**（$8/$40）或 **Claude Fable 5.1**（$10/$50），当你的 Eval 结果表明处于 `high effort` 的 Opus 5.5 或 $2/$10 主力模型仍力有不逮时选用。
- **高并发走量场景：** Claude Haiku 5.5 与 GPT-6 Luna 均为 $0.10/$0.50，但 Haiku 5.5 一旦单个 Prompt 超过 100K Token（缓存读取与写入均计入），整个请求将按 $0.50/$2.50 计费，因此务必保持其 Prompt 简短。Gemini 3.8 Flash 在 12 月 31 日前执行半价 $0.75/$3.75，之后恢复 $1.50/$7.50，预算规划应按目录价计算；DeepSeek V4.1-Flash 适合可调度至非高峰时段的批处理任务，非高峰价格仅为峰值 $0.30/$1.20 的一半。
- **开源权重模型（Open Weights）：** 月之暗面（Moonshot）于 2026 年 11 月 4 日开源了 Kimi K3.1 Pro 权重（总参数 2.8T，激活参数 104B，自定义许可证），其在指数 v5.0.1 上得分 46，仅落后 Opus 5.5 13 分；紧随其后的开源权重模型是 DeepSeek V4.1-Flash，得分为 33（`max effort`）。截至 11 月 6 日，Artificial Analysis 仍将 K3.1 Pro 标注为闭源模型，因此引用开闭源差距时会出现 13 分或 26 分两种口径，引用时请注明分类标准。当前成熟选择包括 MiMo-V2.6-Pro 和 DeepSeek V4.1-Flash（均为 MIT 协议）、GLM-5.3 以及 Kimi K3；10 月份又新增了 Meta 的 Muse Spark Open 与 Mistral Large 4。使用前请务必阅读许可证条款：GLM-5.3 仅对年收入超过 100 亿美元的 MaaS 运营商增加安全审查要求；Kimi K3、Kimi K3.1 Pro 与 Muse Spark Open 要求年收入超过 2000 万美元的 MaaS 企业签署单独授权协议（其中 K3.1 Pro 在月活用户超 1 亿或月收入超 2000 万美元时还需在界面显著位置标注 "Kimi K3.1-Pro" 署名）；Mistral Large 4 则要求任何 MaaS 商业运营均需取得商业许可证。
- **切换模型前的避坑提示：** OpenAI 对输入超过 272K Token 的请求会按长上下文费率对整次请求计费，Haiku 5.5 的该阈值为 100K；Anthropic 的 `2026-10-21` API 版本（新版主版本 SDK 默认发送）对所有模型传入任何 `temperature`、`top_p` 或 `top_k` 参数都会直接返回 400 错误，哪怕传的是默认值也不例外；Opus 5.5、Sonnet 5.5 与 Fable/Mythos 5.1 在强制指定 `tool_choice` 时会返回 400 错误，而 Haiku 5.5 虽会接收该参数但会跳过思考过程；此外 Opus 5.5 的默认推理力度为 `medium`，而此前的 Opus 5 默认使用 `high`。

完整解析请参阅[模型分类体系](02-model-landscape/01-model-taxonomy.md)与[模型选型指南](02-model-landscape/04-model-selection-guide.md)。

---

## 🎯 本指南的定位（与非定位）

**本指南是：**
- 面向 Staff 级工程师的生产级 AI 系统设计参考手册（涵盖 RAG、智能体、MCP、Eval 流水线以及多租户隔离（Multi-Tenant Isolation））。
- 面试备战伴侣，包含 193 道真实面试题（含语音 AI 专题及基于近期候选人面经整理的题库）、附带完整模拟面试对话实录的答题框架，以及截至 2026 年 11 月的十道白板架构设计练习题。
- 一份持续追踪新模型发布、协议演进以及一线新兴工程模式的活文档。
- 对技术权衡（Tradeoff）持有鲜明立场：延迟 vs 成本、准确率 vs 忠实度（Faithfulness）、单智能体 vs 多智能体。
- 免费、采用 MIT 开源协议，并欢迎一线实践者提交 PR。

**本指南不是：**
- Python、PyTorch 或机器学习基础入门教程（建议先修一门基础课，请参阅 [COURSES.md](COURSES.md)）。
- 模棱两可的“厂商中立端水文”：本书会点名具体的模型、价格与框架，因为构建真实系统必须做出真实的技术选型。
- 动手实践的替代品：请结合实际项目边做边读，而不要纸上谈兵。
- 学术论文摘要合集：本指南仅在论文真正改变工程实践时才加以引用，而非为了凑全而罗列。

---

## 📖 指南目录结构

```
├── 00-interview-prep/           # 面试题库（193 题）、答题框架、白板练习与就业市场趋势（2026 年 11 月）
├── 01-foundations/              # Transformer 架构、注意力机制与 Embedding 向量表示
├── 02-model-landscape/          # Claude Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.1、GPT-6 与 6.1、Gemini 4 Argon 与 3.8、Grok 4.7、DeepSeek V4.1、开源权重模型与定价
├── 03-training-and-adaptation/  # 模型微调、LoRA、DPO、知识蒸馏与 RLVR/GRPO
├── 04-inference-optimization/   # KV Cache、PagedAttention、vLLM、扩散式 LLM 与端侧部署
├── 05-prompting-and-context/    # 提示词工程、CoT、扩展思考（Extended Thinking）、DSPy 与提示词注入（Prompt Injection）
├── 06-retrieval-systems/        # RAG、分块策略、GraphRAG、Agentic RAG、ColBERT、Contextual Retrieval 与数据工程
├── 07-agentic-systems/          # MCP（2026-07-28 规范）、A2A v1.0.1、多智能体、Computer Use、持久化执行（Durable Execution）与循环工程（Loop Engineering）
├── 08-memory-and-state/         # L1-L3 分层记忆架构、Mem0 与缓存机制
├── 09-frameworks-and-tools/     # LangGraph、DSPy、LlamaIndex、Claude Code、OpenCoder 与应对框架迭代
├── 10-document-processing/      # 视觉大模型 OCR 与多模态文档解析
├── 11-infrastructure-and-mlops/ # GPU 集群、LLMOps、AI 网关与 FinOps 成本治理
├── 12-security-and-access/      # RBAC、ABAC 与多租户隔离
├── 13-reliability-and-safety/   # Guardrails 安全护栏、红队测试与 AI 治理合规
├── 14-evaluation-and-observability/ # RAGAS、LangSmith、基准测试与排行榜及漂移检测
├── 15-ai-design-patterns/       # 设计模式目录与反模式警示
├── 16-case-studies/             # 附带架构图的真实世界系统设计案例
├── 17-tool-use-and-computer-agents/ # OpenClaw、Computer Use、工具智能体与安全机制
├── 18-voice-and-audio-agents/   # 语音智能体：流水线、端到端语音到语音、全双工前端、轮次切换与每分钟成本
├── 19-multimodal-generation/    # 图像/视频/音频生成：流水线、内容溯源与评测
├── GLOSSARY.md                  # 完整专业术语表
│
├── ai_evals_comprehensive_study_guide.md      # 🔬 深度专题：AI Eval 实战（Phoenix + Langfuse）
├── ai_evals_complete_guide_langwatch_langfuse.md  # 🔬 深度专题：AI Eval 实战（LangWatch + Langfuse）
├── COURSES.md                   # 🎓 推荐课程与学习路径
├── TRANSITION_GUIDE.md          # 🔄 后端/测试/产品/研发管理转型 AI 岗位指南
└── RESEARCH-RADAR.md            # 🛰️ 前沿研究雷达：热门论文与下一步学习方向
```

### 按 AI 系统生命周期阶段划分的章节全景

```mermaid
mindmap
  root((AI 系统设计指南))
    基础理论
      LLM 内部原理
      模型全景图谱
      训练与微调适配
    系统构建
      提示词与上下文工程
      检索系统
      智能体系统
      工具调用与计算机操控智能体
      语音与音频智能体
      多模态生成
    运维与优化
      推理优化
      记忆与状态管理
      框架与工具链
      基础设施与 MLOps
    治理与评测
      安全与访问控制
      可靠性与安全护栏
      评测与可观测性
    工程落地
      AI 设计模式
      真实案例研究
      面试准备
```

---

## 🔥 精选案例研究

包含完整解决方案与架构图的真实面试原题：

| 案例研究 | 核心问题 | 关键架构模式 |
|------------|---------|--------------|
| [实时搜索引擎](16-case-studies/06-real-time-search.md) | 大规模场景下 5 分钟级数据新鲜度 | 流式摄取 + 混合检索 |
| [自主编程智能体](16-case-studies/07-autonomous-coding-agent.md) | 跨多文件自主修改代码 | 沙箱隔离 + 自我纠错 |
| [多租户 SaaS 平台](16-case-studies/08-multi-tenant-saas.md) | 可口可乐与百事可乐共用同一基础设施 | 纵深防御隔离（Defense-in-Depth Isolation） |
| [智能客服自动化](16-case-studies/09-customer-support-automation.md) | 实现 60% 工单自动解决率 | 分级路由 + 人工升级接管 |
| [智能文档理解](16-case-studies/10-document-intelligence.md) | 每月 5 万份合同信息抽取 | 视觉大模型 + 并行抽取器 |
| [推荐系统引擎](16-case-studies/11-recommendation-engine.md) | 为 5000 万用户生成个性化推荐理由 | 机器学习排序 + LLM 解释生成 |
| [合规自动化审查](16-case-studies/12-compliance-automation.md) | FDA 法规合规预筛查 | 声明条款抽取 + 先例知识库 |
| [医疗语音助手](16-case-studies/13-voice-ai-healthcare.md) | 实时生成临床病历记录 | BAA 合规下的 ASR + 循证病历生成 + 护士复核 |
| [金融反欺诈检测](16-case-studies/14-fraud-detection.md) | 100ms 内完成可解释的决策 | 机器学习 + 规则混合引擎 |
| [企业知识管理](16-case-studies/15-knowledge-management.md) | 200 万份文档的精细化权限管控 | 权限感知型 RAG（Permission-Aware RAG） |
| [生产级 Computer-Use 智能体](16-case-studies/16-computer-use-agent-production.md) | 跨 3 套遗留 UI 自动化处理报销单 | Firecracker 微虚拟机 + 动作门控 + 间接提示词注入防御 |
| [多租户微调平台](16-case-studies/17-multi-tenant-fine-tuning-platform.md) | 280 个租户共享基座模型 + 租户独立 LoRA | LoRA 热切换 + 单租户 Eval 即 PRD（Eval-as-PRD） |
| [Eval 门禁 CI/CD](16-case-studies/18-eval-gated-cicd.md) | 拦截导致 AI 质量回退的 PR | 黄金测试集 + LLM 裁判 + 统计学置信度校准 |
| [面向客户的模型蒸馏流水线](16-case-studies/19-customer-distillation-pipeline.md) | 将每月 $50K 的前沿模型账单降至约 $9K 且 3 个月内回本 | 基于轨迹的蒸馏 + 金丝雀灰度发布 |
| [MCP 跨系统知识智能体](16-case-studies/20-mcp-knowledge-agent.md) | 跨 Snowflake/Confluence/Jira/Slack 联合问答 | MCP + OAuth 资源服务器 + 能力权限门控 |

---

## 🔬 额外附赠深度专题指南

两份独立成篇的深度配套指南（每篇均超过 3,000 行），面向工程师、产品经理（PM）与测试工程师（QA）系统讲解端到端 AI 评测：

| 指南名称 | 涵盖平台 | 核心内容 |
|-------|------------------|---------------|
| [AI Eval：综合学习指南](ai_evals_comprehensive_study_guide.md) | Arize Phoenix + Langfuse | LLM-as-a-Judge、RAG 评测、多轮对话评测、生产环境安全护栏、基于 `judgy` 的统计校正与 30 天学习路线 |
| [AI Eval：LangWatch + Langfuse 指南](ai_evals_complete_guide_langwatch_langfuse.md) | LangWatch + Langfuse | 相同知识大纲配合 LangWatch 的 30+ 开箱即用评测器、平台横向对比与平台选型决策指南 |

**两份指南共同涵盖的核心主题：**
- 链路追踪与可观测性搭建（Phoenix、LangWatch、Langfuse）
- 错误分析方法论：开放式编码（Open Coding）→ 轴心编码（Axial Coding）→ 失败模式分类体系
- 基于 Train/Dev/Test 数据集划分与真值校准构建 LLM 裁判（LLM Judge）
- 基于代码的确定性评测器（正则表达式、JSON Schema 与格式校验器）
- RAG 专项评测指标：忠实度（Faithfulness）、上下文召回率（Context Recall）与答案相关性（Answer Relevance）
- 多步流水线评测与多轮对话评测
- 生产环境 Guardrails 安全护栏、安全监控与实时漂移检测
- 使用 `judgy` 库进行统计学偏差校正
- 人工标注最佳实践与标注者间一致性（Inter-Rater Reliability）
- 大规模 Eval 流水线的成本与延迟优化

---

## 🎓 面试备战指南

AI 工程与系统设计面试通常会考察如下问题：

> “请设计一个多租户 RAG 系统，确保竞争对手之间绝对无法看到彼此的数据。”

> “你的智能体完成一个原本只需 3 步的任务却走了 15 步，你该如何排查与调试？”

本指南为你提供**可直接落地的架构模式**、**真实工程权衡**以及**生产环境故障模式**——这正是高级与 Staff 级面试官考察的深度所在。

➡️ 从 [面试准备专区](00-interview-prep/) 开始

**想在正式面试循环（Loop）前先实战演练一次吗？** 阅读优秀答案能积累知识，但真实面试考察的是另一项能力：在倒计时压力下口头阐述系统设计方案，并在面试官不断质疑你的权衡决策时从容应对。Om 长期为冲击高级 AI 岗位的技术人员提供 1 对 1 模拟 AI 系统设计面试、答案与简历精修以及长期职业辅导。可在 [EngineBogie](https://enginebogie.com/u/ombharatiya) 或 [Topmate](https://topmate.io/ombharatiya) 预约。

<p align="center">
  <a href="https://enginebogie.com/u/ombharatiya"><img src="assets/badges/mock-interview.svg" alt="在 EngineBogie 预约模拟面试"></a>
  <a href="https://topmate.io/ombharatiya"><img src="assets/badges/mentorship.svg" alt="在 Topmate 预约导师辅导"></a>
</p>

---

## ❓ 常见问题解答（FAQ）

### 什么是 AI 系统设计？
AI 系统设计是一门围绕 LLM、检索系统、智能体以及评测体系构建生产级系统的工程学科。它涵盖模型选型、RAG 流水线、智能体编排、记忆管理、可观测性与安全防护。可参阅 [LLM 内部原理](01-foundations/01-llm-internals.md) 与 [AI 设计模式](15-ai-design-patterns/) 快速建立整体认知。

### 我该如何准备 AI 工程面试？
先从[面试题库](00-interview-prep/01-question-bank.md)（截至 2026 年 11 月共 193 题）入手，再结合[答题框架](00-interview-prep/02-answer-frameworks.md)与[白板练习题](00-interview-prep/04-whiteboard-exercises.md)进行演练。大多数高级岗位面试重点考察 RAG 架构设计、智能体调试排障、多租户隔离以及成本/延迟权衡，这些内容在[案例研究](16-case-studies/)中均有详尽覆盖。在正式面试前，至少进行一次限时模拟面试，找一位会打断你并追问细节的面试官实战演练；你可以在 [EngineBogie](https://enginebogie.com/u/ombharatiya) 或 [Topmate](https://topmate.io/ombharatiya) 与 Om 预约模拟面试。

### 什么是 RAG（检索增强生成）？
RAG 是一种架构模式：让 LLM 在生成答案之前，先从外部知识源（向量数据库、搜索引擎索引、知识图谱）检索相关上下文（Context），从而降低幻觉（Hallucination）并将回答锚定在你的自有数据之上。完整流水线详见 [RAG 基础](06-retrieval-systems/01-rag-fundamentals.md)，大规模生产实践详见[大规模生产级 RAG](06-retrieval-systems/14-production-rag-at-scale.md)。

### 什么是 AI 智能体（AI Agent），它与聊天机器人（Chatbot）有何区别？
AI 智能体是由 LLM 驱动的系统，能够自主规划、调用工具并在多个步骤中持续执行动作以达成目标；而聊天机器人通常只在单轮交互中直接给出回复。智能体引入了执行循环、记忆系统、错误恢复以及基于 MCP 等协议的工具调用能力。建议从[智能体基础](07-agentic-systems/01-agent-fundamentals.md)开始阅读。

### 什么是 MCP（模型上下文协议），它与 A2A 有什么区别？
MCP 是一种开放协议，使 LLM 应用能够以标准化方式发现并调用外部工具和数据源。A2A（Agent2Agent）则是与之互补的协议，用于将任务委派给不由你控制的外部智能体：远端智能体在 `/.well-known/agent-card.json` 发布 Agent Card，客户端向其发送消息，由远端智能体决定是否开启一个长时运行任务（Long-Running Task）。两者解决的是不同层面的问题：MCP 面向工具边界，A2A 面向智能体边界，且绝大多数系统远在需要 A2A 之前就需要先接入 MCP。目前两大协议均已归入 Linux 基金会旗下的 Agentic AI 基金会（A2A 于 2026 年 8 月加入）。面试中请精确引用版本号：MCP 规范采用按日期命名的修订版本，当前版本（`2026-07-28`）将协议核心改造为无状态（Stateless），下一版计划于 2027 年 3 月 30 日发布，并不存在所谓 “MCP 2.0”；A2A 的最新规范版本为 `v1.0.1`。详见[工具调用与 MCP](07-agentic-systems/03-tool-use-and-mcp.md)。

### 生产环境应该选哪个 LLM：Claude、GPT、Gemini 还是开源模型？
这取决于你的延迟预算、上下文长度、单任务成本（单任务消耗 Token 数乘以单价，而非单纯看每 Token 单价）、工具调用质量以及数据驻留合规要求。2026 年 11 月的一个务实起点如下：智能体编程与高难度任务选用 Claude Opus 5.5（每 1M Token $4/$20）；绝大多数生产流量选用 $2/$10 档位（Claude Sonnet 5.5、GPT-6 Sol、GPT-6.1 Sol）；只要能满足质量门槛就优先上 GPT-6.1 Terra（$1/$5）；高并发走量场景选用 Claude Haiku 5.5、GPT-6 Luna 或 Gemini 3.8 Flash（注意 Haiku 5.5 仅在 100K Token 以下的 Prompt 才适用 $0.10/$0.50 价格）；仅当 Eval 表明上述低价档位确有不足时，再启用 Claude Fable 5.1 或 GPT-6 Astra（$10/$50）。[模型分类体系](02-model-landscape/01-model-taxonomy.md)与[定价与成本](02-model-landscape/03-pricing-and-costs.md)章节对上述模型以及 Gemini 4 Argon、Grok 4.7、Muse Spark 1.3、DeepSeek V4.1-Flash 和开源权重模型（如 MiMo-V2.6、GLM-5.3、Kimi K3.1 Pro（已于 2026 年 11 月 4 日开源权重）与 Mistral Large 4）做了全面对比，[模型选型指南](02-model-landscape/04-model-selection-guide.md)则进一步将其整理为选型决策树。切换模型前务必运行自己的 Eval：厂商公布的跑分无法直接跨评测框架（Harness）或跨推理力度（Effort）设置迁移。

### 如何在生产环境中评测 LLM 或 RAG 系统？
将离线评测（采用经过真值校准的 LLM-as-a-Judge）、线上监控指标（忠实度 Faithfulness、上下文召回率 Context Recall、答案相关性 Answer Relevance）以及持续链路追踪结合起来。配套深度指南 [AI Eval：Phoenix + Langfuse](ai_evals_comprehensive_study_guide.md) 与 [AI Eval：LangWatch + Langfuse](ai_evals_complete_guide_langwatch_langfuse.md) 提供了端到端完整实操流程。

### 如何安全地构建多租户 RAG 系统？
采用纵深防御（Defense-in-Depth）策略：租户级独立索引或命名空间（Namespace）、查询时权限校验以及 Prompt 层安全护栏。[访问控制](12-security-and-access/02-access-control.md)章节与[多租户 SaaS 案例研究](16-case-studies/08-multi-tenant-saas.md)详细讲解了在面试与生产环境中均经得起考验的架构模式。

### 什么是 Agentic RAG？
Agentic RAG 将信息检索与智能体循环结合在一起，让系统能够自主决定检索什么内容、何时重新构造查询以及何时升级上报，而不是死板地执行单次“先检索后生成”的固定流水线。架构方案与权衡分析详见 [Agentic RAG](06-retrieval-systems/08-agentic-rag.md)。

### 本指南免费吗？我可以参与贡献吗？
是的，本指南免费且采用 MIT 开源协议。非常欢迎提交 PR，请参阅[贡献指南](CONTRIBUTING.md)。如果你有生产环境故障案例、新模型基准测试数据或优质面试真题希望补充，欢迎随时发起 PR。

### 本指南的更新频率如何？
持续更新。每当新模型发布、协议变更（MCP、A2A）以及新兴工程模式出现时都会及时补充。2026 年 11 月的大版本更新已将模型、定价、协议与框架版本全面同步至 2026 年 11 月 6 日的最新状态。近期新增内容包括：12 道[源自近期面经的新增面试题](00-interview-prep/01-question-bank.md#questions-from-recent-interview-reports)（Q174–Q185：安全遥测智能体、权限匹配代码浏览器、Devbox 开发沙箱、含提示词注入风险的评论摄取、智能体电商检索、AI 必考系统设计轮）、8 道 [2026 年 11 月进阶面试题](00-interview-prep/01-question-bank.md#advanced-questions---november-2026)（Q186–Q193：按终端客户隔离的策略执行、服务端消息线程、多厂商模型下线迁移计划、网络防御专项准入项目、开源权重许可证审查、重评分排行榜、失效开放型租户隔离漏洞、智能体审批控制）、18 道[源自近期面经的面试题](00-interview-prep/01-question-bank.md#questions-from-recent-interview-reports)（Q156–Q173：设计文档评审、模型分发、GPU 调度、从零手写 KV Cache 与 Tokenizer、无框架构建智能体、AI 辅助编程面试轮、上线就绪检查与安全筛查）、8 道 [2026 年 10 月进阶面试题](00-interview-prep/01-question-bank.md#advanced-questions---october-2026)（Q148–Q155：智能体监控、事故分级分类、网关供应链安全、微调模型迁移、阶梯计价悬崖、决策模型、API 版本灰度发布与补丁 SLA）、包含 12 道题的[语音 AI 专题](00-interview-prep/01-question-bank.md#voice-ai-questions)、7 道 2026 年 9 月面试题、第 10 道白板练习题、全面重构的[实时语音智能体](18-voice-and-audio-agents/01-realtime-voice-agents.md)章节，以及 [2026 年 11 月就业市场趋势](00-interview-prep/06-job-market-trends-2026.md)。

### 如果我正从后端、测试（QA）、产品（PM）或研发管理（EM）转型 AI 领域，本指南适合我吗？
非常适合。[岗位转型指南](TRANSITION_GUIDE.md) 将你现有的技术与工程能力映射到 AI 工程师、MLE 以及 AI 架构师成长路径，并为不同岗位提供专属阅读路线。配合 [COURSES.md](COURSES.md) 中的精选学习资源效果更佳。

---

## 🔄 活文档计划（Living Book）

本指南持续追踪以下动态：
- 新模型发布与真实生产环境表现
- 新兴架构模式（MCP、Agentic RAG、Flow Engineering）
- 最新模型定价与速率限制（Rate Limit）
- 模型下线弃用动态与最佳实践演进

**⭐ 点亮 Star 并 Watch** 本仓库，即可在内容推送更新时第一时间获知。

---

## 🤝 参与贡献 <a id="-contributing"></a>

发现过时信息？或是有宝贵的一线生产经验愿意分享？欢迎提交 PR！
详情请参阅[贡献指南](CONTRIBUTING.md)。

---

## 👋 保持联系

如果本指南对你有帮助，最直接的支持方式就是关注以下渠道，新章节与内容更新会第一时间在这些平台发布：

- **官方网站：** [aidaddy.tech](https://www.aidaddy.tech) —— 支持全文搜索、清晰导航与移动端友好排版，在线畅读完整指南。
- **GitHub：** [@ombharatiya](https://github.com/ombharatiya) —— 关注作者、点亮项目 Star 并 Watch 新版本发布。
- **X / Twitter：** [@ombharatiya](https://x.com/ombharatiya) —— 获取关于新模型发布、MCP、智能体与面试的精炼短评。
- **LinkedIn：** [ombharatiya](https://linkedin.com/in/ombharatiya) —— 阅读深度技术文章与高级 AI 岗位面试备战技巧。
- **模拟面试与导师辅导：** [EngineBogie](https://enginebogie.com/u/ombharatiya) 或 [Topmate](https://topmate.io/ombharatiya) —— 预约 1 对 1 模拟 AI 系统设计面试、答题精修或转型 AI 岗位的持续辅导。

<p align="center">
  <a href="https://github.com/ombharatiya"><img src="assets/badges/github-follow.svg" alt="在 GitHub 上关注"></a>
  <a href="https://x.com/ombharatiya"><img src="assets/badges/x-account.svg" alt="在 Twitter 上关注"></a>
  <a href="https://linkedin.com/in/ombharatiya"><img src="assets/badges/linkedin-connect.svg" alt="在 LinkedIn 上建立联系"></a>
</p>

---

## 📄 开源协议

采用 MIT 开源协议。详见 [LICENSE](LICENSE)。

---

<p align="center">
  <b>由 <a href="https://github.com/ombharatiya">Om Bharatiya</a> 构建并持续维护 · <a href="https://github.com/ombharatiya">GitHub</a> · <a href="https://x.com/ombharatiya">Twitter</a> · <a href="https://linkedin.com/in/ombharatiya">LinkedIn</a></b>
</p>
