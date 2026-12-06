# 🎓 推荐的 AI 课程与学习路径

这是一份为 AI 工程师、机器学习（ML）从业者及产品团队精选的**可靠且值得信赖的**在线课程清单，入选标准是课程内容经得起时间检验。绝无注水内容，也没有过时的 MOOC 课程。课程提供方可能会重命名、迁移或下架课程，因此如果某个链接发生跳转，请跟随跳转至提供方的最新版本。

> **关于代码时效性的说明：** 这些课程之所以入选，是因为它们所讲授的*核心概念*。它们所使用的框架 API（如 LlamaIndex、LangChain）迭代极快，因此任何录播课程中的 Notebook 代码都可能过时，并在全新安装环境中运行失败。在直接复制粘贴代码之前，请先运行[应对框架更迭](09-frameworks-and-tools/12-navigating-framework-churn.md)中的 30 秒时效性检查，并重点学习底层原语（Primitives），而非死记导入路径。

---

## 目录

- [基础理论：LLM 与 Transformer](#foundation)
- [RAG 流水线](#rag)
- [智能体 AI 与多智能体系统](#agents)
- [上下文与记忆管理](#context-memory)
- [AI 评测与可观测性](#evals)
- [提示词工程与上下文工程](#prompting)
- [微调与模型适配](#finetuning)
- [推理优化与 MLOps](#mlops)
- [AI 安全与护栏](#safety)
- [编程智能体与开发者 AI 工具](#coding-agents)
- [面向产品经理与非工程师](#pm-track)
- [YouTube 频道与免费内容](#free)
- [学习路径建议](#paths)

---

## 基础理论：LLM 与 Transformer <a name="foundation"></a>

| 课程 | 提供方 | 费用 | 值得信赖的原因 |
|--------|----------|------|-----------------|
| **[Neural Networks: Zero to Hero](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ)** | Andrej Karpathy (YouTube) | 免费 | 由 OpenAI/Tesla 传奇人物打造的权威“从零开始”系列教程，带你手写从零构建 GPT。 |
| **[CS324: Large Language Models](https://stanford-cs324.github.io/winter2022/)** | Stanford（斯坦福大学） | 免费 | 斯坦福大学水准的讲义，涵盖 LLM 基础、缩放定律（Scaling Laws）以及对齐（Alignment）。 |
| **[Generative AI with LLMs](https://www.coursera.org/learn/generative-ai-with-llms)** | DeepLearning.AI + AWS (Coursera) | 约 $50 | 动手实践的 LLM 入门课程，涵盖训练、微调与 RLHF。由吴恩达（Andrew Ng）团队出品。 |
| **[Practical Deep Learning for Coders](https://course.fast.ai/)** | fast.ai | 免费 | 自底向上、代码优先的教学方式，最适合通过动手实践学习的工程师。 |

---

## RAG 流水线 <a name="rag"></a>

| 课程 | 提供方 | 费用 | 值得信赖的原因 |
|--------|----------|------|-----------------|
| **[Building and Evaluating Advanced RAG](https://www.deeplearning.ai/short-courses/building-evaluating-advanced-rag/)** | DeepLearning.AI + LlamaIndex | 免费 | 涵盖句子窗口检索（Sentence-Window Retrieval）、自动合并检索（Auto-Merging），以及使用 TruLens 进行 RAG 评测。 |
| **[Vector Databases: from Embeddings to Applications](https://www.deeplearning.ai/short-courses/vector-databases-embeddings-applications/)** | DeepLearning.AI + Weaviate | 免费 | 实战讲解 Embedding、向量数据库以及混合检索（Hybrid Search）。 |
| **[Building RAG Agents with LLMs](https://courses.nvidia.com/courses/course-v1:DLI+S-FX-15+V1/)** | NVIDIA Deep Learning Institute | 免费 | 基于 NVIDIA NIM 的企业级 RAG，涵盖分块（Chunking）、重排序（Reranking）与评测。 |
| **[LlamaIndex: Understanding LlamaIndex](https://developers.llamaindex.ai/python/framework/understanding/)** | LlamaIndex | 免费 | LlamaIndex 官方学习路径：包含关于智能体、工作流（Workflows）和 RAG 的短篇教程，以及可观测性（Observability）和评测，最适合深入掌握 RAG 流水线。 |
| **[RAG Fundamentals (Haystack)](https://haystack.deepset.ai/tutorials)** | deepset / Haystack | 免费 | 使用 Haystack 框架构建基于流水线的 RAG 动手教程。 |

---

## 智能体 AI 与多智能体系统 <a name="agents"></a>

| 课程 | 提供方 | 费用 | 值得信赖的原因 |
|--------|----------|------|-----------------|
| **[AI Agents in LangGraph](https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/)** | DeepLearning.AI + LangChain | 免费 | 由框架作者主讲的 LangGraph 课程，涵盖 ReAct、持久化（Persistence）、人工介入（Human-in-the-Loop，HITL）以及多智能体系统（Multi-Agent Systems）。 |
| **[Multi AI Agent Systems with crewAI](https://www.deeplearning.ai/short-courses/multi-ai-agent-systems-with-crewai/)** | DeepLearning.AI + crewAI | 免费 | CrewAI 官方课程，涵盖 Crews、Flows 以及真实业务自动化场景。 |
| **[Building Agentic RAG with LlamaIndex](https://www.deeplearning.ai/short-courses/building-agentic-rag-with-llamaindex/)** | DeepLearning.AI + LlamaIndex | 免费 | 涵盖路由（Routing）、工具调用智能体以及多文档 Agentic RAG 检索。 |
| **[Functions, Tools and Agents with LangChain](https://www.deeplearning.ai/short-courses/functions-tools-agents-langchain/)** | DeepLearning.AI + LangChain | 免费 | 涵盖工具调用、OpenAI 函数调用（Function Calling）以及从零构建智能体。 |
| **[AI Agentic Design Patterns with AutoGen](https://www.deeplearning.ai/short-courses/ai-agentic-design-patterns-with-autogen/)** | DeepLearning.AI + Microsoft Research | 免费 | 多智能体设计模式：辩论、工具使用与代码执行智能体。AutoGen 本身目前已进入维护模式，由 Microsoft Agent Framework 接替（于 2026 年 4 月 GA），因此请学习其中的设计模式，而非其 API。 |
| **[CS294/194-196: LLM Agents (Berkeley)](https://rdi.berkeley.edu/llm-agents/f24)** | UC Berkeley（加州大学伯克利分校） | 免费 | 研究生级别的 LLM 智能体课程，涵盖记忆、规划、安全性与评测。 |
| **[Model Context Protocol Associate (MCPA)](https://training.linuxfoundation.org/certification/model-context-protocol-associate-mcpa/)** | Linux Foundation / Agentic AI Foundation | $250（考试费） | 这是一项认证而非课程：一场 90 分钟的监考选择题考试，对齐 2026-07-28 版 MCP 规范，于 2026 年 9 月 14 日上线。安全与治理占比达 24%。它是厂商中立的能力背书，但实际交付的 MCP 工程成果依然更有说服力。 |

---

## 上下文与记忆管理 <a name="context-memory"></a>

| 课程 | 提供方 | 费用 | 值得信赖的原因 |
|--------|----------|------|-----------------|
| **[Building Systems with the ChatGPT API](https://www.deeplearning.ai/short-courses/building-systems-with-chatgpt/)** | DeepLearning.AI + OpenAI | 免费 | 涵盖多轮对话状态、上下文管理与内容审核链（Moderation Chains）。 |
| **[Prompt Engineering with Llama 2](https://www.deeplearning.ai/short-courses/prompt-engineering-with-llama-2/)** | DeepLearning.AI + Meta | 免费 | 演示基于 Llama 2 的上下文窗口权衡与系统提示词（System Prompt）管理。 |
| **[Reasoning with o1](https://www.deeplearning.ai/short-courses/reasoning-with-o1/)** | DeepLearning.AI + OpenAI | 免费 | 面向推理模型的提示词设计与规划。虽然课程所用模型比你实际部署的要旧，但其思想可以直接映射到如今的推理强度控制（例如 OpenAI 的 `reasoning.effort`，以及 Claude 中带 effort 设置的自适应思考）。 |
| **[Mem0 Documentation](https://docs.mem0.ai/)** | Mem0（官方） | 免费 | 生产环境智能体多层记忆架构的官方参考文档。Mem0 2.x 改变了写入模型（自 2.0 起记忆为只增不改 add-only），且当前版本移除了图数据库驱动，因此旧教程会失效。 |

---

## AI 评测与可观测性 <a name="evals"></a>

| 课程 | 提供方 | 费用 | 值得信赖的原因 |
|--------|----------|------|-----------------|
| **[AI Evals For Engineers & PMs](https://maven.com/parlance-labs/evals)** | Hamel Husain & Shreya Shankar (Maven) | 付费（训练营） | AI Eval 领域的行业黄金标准，已在数十家公司的生产环境中落地应用。本仓库的 Eval 指南即基于该课程编写。 |
| **[Evaluating and Debugging Generative AI](https://www.deeplearning.ai/short-courses/evaluating-debugging-generative-ai/)** | DeepLearning.AI + W&B | 免费 | 涵盖链路追踪（Tracing）、使用 W&B Weave 进行 Eval 以及实验追踪。 |
| **[Quality and Safety for LLM Applications](https://www.deeplearning.ai/short-courses/quality-safety-llm-applications/)** | DeepLearning.AI + WhyLabs | 免费 | 涵盖幻觉检测（Hallucination Detection）、毒性（Toxicity）、偏见评测以及漂移监控（Drift Monitoring）。 |
| **[LangSmith Evaluation Concepts](https://docs.langchain.com/langsmith/evaluation-concepts)** | LangChain | 免费 | 如果你使用 LangChain 生态，LangSmith 官方文档是最佳的动手 Eval 参考资料，涵盖离线评测与在线评测。 |
| **[Arize Phoenix Docs](https://arize.com/docs/phoenix)** | Arize Phoenix | 免费 | 基于 Phoenix 进行链路追踪与 Eval 的动手教程（Phoenix 采用 Elastic License 2.0 源代码可用许可）。Dynatrace 已于 2026 年 10 月 1 日完成对 Arize 的收购，并表示 Phoenix 将继续保持可用。 |

> 📖 另请参阅本仓库的配套指南：
> - [AI Eval：综合学习指南（Phoenix + Langfuse）](ai_evals_comprehensive_study_guide.md)
> - [AI Eval：LangWatch + Langfuse 指南](ai_evals_complete_guide_langwatch_langfuse.md)

---

## 提示词工程（Prompt Engineering）与上下文工程（Context Engineering） <a name="prompting"></a>

| 课程 | 提供方 | 费用 | 值得信赖的原因 |
|--------|----------|------|-----------------|
| **[ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/)** | DeepLearning.AI + OpenAI | 免费 | 提示词工程的奠基课程，由 Isa Fulford 与吴恩达（Andrew Ng）主讲。 |
| **[Interactive Prompt Engineering Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)** | Anthropic (GitHub) | 免费 | 出自 Claude 团队之手：共九章并附带练习，涵盖 Prompt 结构、XML 标签、数据与指令分离、少样本示例以及避免幻觉。虽然教程基于较早期的 Claude 模型运行，但这些技巧完全通用可迁移。 |
| **[DSPy: Building Optimizable Pipelines](https://github.com/stanfordnlp/dspy)** | Stanford NLP (GitHub) | 免费 | 虽非正式课程，但 DSPy 仓库中的 Notebook 是学习编程式提示词工程（Programmatic Prompting）的最佳途径。 |
| **[Prompt Engineering Guide](https://www.promptingguide.ai/)** | DAIR.AI | 免费 | 全面且由社区维护的参考指南，涵盖所有主流 Prompt 技巧。 |

---

## 微调与模型适配 <a name="finetuning"></a>

| 课程 | 提供方 | 费用 | 值得信赖的原因 |
|--------|----------|------|-----------------|
| **[Finetuning Large Language Models](https://www.deeplearning.ai/short-courses/finetuning-large-language-models/)** | DeepLearning.AI + Lamini | 免费 | 涵盖 LoRA、全量微调（Full Fine-tuning）、数据集准备与评测，简明且实用。 |
| **[Reinforcement Learning from Human Feedback](https://www.deeplearning.ai/short-courses/reinforcement-learning-from-human-feedback/)** | DeepLearning.AI + AWS | 免费 | 深入剖析 RLHF：奖励模型（Reward Models）、PPO 以及偏好数据集。 |
| **[Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1)** | Hugging Face | 免费 | 原 NLP 课程。是使用 Hugging Face 生态（Trainer、PEFT 等）微调 Transformer 的最佳免费课程。 |
| **[How Diffusion Models Work](https://www.deeplearning.ai/short-courses/how-diffusion-models-work/)** | DeepLearning.AI | 免费 | 面向图像模型微调（Stable Diffusion、图像 LoRA）。 |

---

## 推理优化与 MLOps <a name="mlops"></a>

| 课程 | 提供方 | 费用 | 值得信赖的原因 |
|--------|----------|------|-----------------|
| **[Machine Learning in Production](https://www.coursera.org/learn/introduction-to-machine-learning-in-production)** | DeepLearning.AI (Coursera) | 付费 | 吴恩达讲授的生产级机器学习生命周期课程：部署模式、监控以及以数据为中心的修复（Data-centric Fixes）。早期的四门 MLOps 专项课程现已重定向至此。 |
| **[Efficiently Serving LLMs](https://www.deeplearning.ai/short-courses/efficiently-serving-llms/)** | DeepLearning.AI + Predibase | 免费 | 涵盖 vLLM、PagedAttention、量化（Quantization）与 LoRA 服务部署，与本指南的重点完全契合。 |
| **[vLLM Documentation & Tutorial](https://docs.vllm.ai/en/latest/)** | vLLM | 免费 | vLLM 官方文档是高吞吐推理服务最新、最权威的参考资料。 |

---

## AI 安全与护栏 <a name="safety"></a>

| 课程 | 提供方 | 费用 | 值得信赖的原因 |
|--------|----------|------|-----------------|
| **[Red Teaming LLM Applications](https://www.deeplearning.ai/short-courses/red-teaming-llm-applications/)** | DeepLearning.AI + Giskard | 免费 | 动手实战红队测试（Red Teaming）、提示词注入（Prompt Injection）、越狱检测（Jailbreak Detection）与偏见测试。 |
| **[AI Alignment](https://bluedot.org/courses/alignment/)** | BlueDot Impact | 免费 | 最受认可的免费 AI 对齐与安全课程（原名 AI Safety Fundamentals），Anthropic 和 DeepMind 的从业者也在使用。 |
| **[NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails)** | NVIDIA | 免费 | 使用 NeMo Guardrails 构建生产级护栏（Guardrails）的动手 Notebook 教程。 |

---

## 编程智能体与开发者 AI 工具 <a name="coding-agents"></a>

| 课程 | 提供方 | 费用 | 值得信赖的原因 |
|--------|----------|------|-----------------|
| **[Claude Code: Official Docs](https://code.claude.com/docs/en/overview)** | Anthropic | 免费 | Claude Code 的权威入门指南。涵盖 `CLAUDE.md`（以及读取现有的 `AGENTS.md`）、技能（Skills）、钩子（Hooks）、子智能体（Subagents）、Agent SDK 以及权限控制。 |
| **[Claude Code in Action](https://academy.claude.com/courses/claude-code-in-action)** | Anthropic (Claude Academy) | 免费 | 简短的自学课程（9 节课，约 1 小时），聚焦长时间无人工干预会话：过程引导（Steering）、配置、自动化以及验证无人值守运行结果。 |
| **[Building Code Agents (Hugging Face)](https://huggingface.co/learn/agents-course/unit1/introduction)** | Hugging Face | 免费 | Hugging Face 官方智能体课程，其中包含一个专门单元讲解如何使用 smolagents 构建代码执行智能体。 |
| **[OpenHands Documentation](https://docs.openhands.dev/)** | OpenHands | 免费 | OpenHands 自主编程智能体的官方文档：涵盖浏览器画布、CLI 以及 Software Agent SDK。 |

> 📖 另请参阅本仓库指南：[Claude Code 指南](09-frameworks-and-tools/09-claude-code.md) 与 [OpenCoder 生态全景](09-frameworks-and-tools/10-opencoderguide.md)

---

## 面向产品经理与非工程师 <a name="pm-track"></a>

不需要任何 Python 经验：

| 课程 | 提供方 | 费用 | 推荐理由 |
|--------|----------|------|--------------|
| **[AI for Everyone](https://www.coursera.org/learn/ai-for-everyone)** | DeepLearning.AI (Coursera) | 免费 | 吴恩达面向非技术角色的课程，涵盖 AI 的能力边界与项目领导力。 |
| **[Prompt Engineering for Everyone](https://learnprompting.org/)** | Learn Prompting | 免费 | 面向非工程师的通俗易懂 Prompt 工程指南。 |
| **[AI Evals For Engineers & PMs (Maven)](https://maven.com/parlance-labs/evals)** | Hamel Husain & Shreya Shankar | 付费 | 尽管课程中包含代码，但它是专门为产品经理（PM）和 QA 工程师设计的，而不仅仅是开发工程师。强烈推荐。 |
| **[AI Product Manager: Real Role or Buzzword?](https://productschool.com/blog/artificial-intelligence/guide-ai-product-manager)** | Product School | 免费（博客） | 实用指南，解析 AI 产品经理的实际职责、与“使用 AI 工具的产品经理”之间的区别，以及需要培养的核心技能。 |
| **[Google: Introduction to Generative AI](https://cloud.google.com/learn/training/machinelearning-ai)** | Google Cloud Skills Boost | 免费 | 生成式 AI、LLM 与负责任 AI（Responsible AI）的无代码入门课程。 |

---

## YouTube 频道与免费内容 <a name="free"></a>

| 频道 / 资源 | 聚焦方向 | 推荐关注理由 |
|-------------------|-------|------------|
| **[Andrej Karpathy](https://www.youtube.com/@AndrejKarpathy)** | 基础理论、Transformer | 关于 LLM 实际工作原理的最佳讲解 |
| **[Yannic Kilcher](https://www.youtube.com/@YannicKilcher)** | 论文精读 | 清晰梳理最新机器学习研究论文 |
| **[Aleksa Gordić - The AI Epiphany](https://www.youtube.com/@TheAIEpiphany)** | 论文精读 | 深度技术论文拆解 |
| **[AI Jason](https://www.youtube.com/@AIJasonZ)** | 智能体、LangChain、实战应用 | 极佳的智能体框架入门视频 |
| **[Sam Witteveen](https://www.youtube.com/@samwitteveenai)** | Gemini、RAG、智能体 | 最优秀的实战派 AI YouTube 博主之一 |
| **[Matt Wolfe](https://www.youtube.com/@mreflow)** | AI 资讯、产品演示 | 最适合跟进最新 AI 动态与工具 |
| **[Hamel Husain (blog)](https://hamel.dev/)** | Eval、生产级 AI、LLM | 来自 Maven Eval 课程作者的一线生产实践洞察 |
| **[Simon Willison (blog)](https://simonwillison.net/)** | LLM 资讯、工具、编程 | 最值得信赖的每日 AI 资讯来源 |
| **[The Latent Space podcast](https://www.latent.space/)** | AI 技术访谈 | 顶尖的 AI 技术播客，包含与一线研究员的深度对谈 |
| **[Lex Fridman Podcast](https://lexfridman.com/podcast/)** | 泛 AI/ML 访谈 | 与顶尖 AI 研究员的深度长访谈 |

---

## 学习路径建议 <a name="paths"></a>

### 🛤️ 路径：“我是 AI 新手，想快速做出可用产品”

```
第 1 周：Prompt Engineering for Developers (DeepLearning.AI)：免费，2 小时
第 2 周：Building Systems with ChatGPT API (DeepLearning.AI)：免费，2 小时
第 3 周：Building and Evaluating Advanced RAG (DeepLearning.AI)：免费，2 小时
第 4 周：AI Agents in LangGraph (DeepLearning.AI)：免费，4 小时
第 2 个月：选择一个真实项目，将本指南作为参考手册
```

### 🛤️ 路径：“我想深入理解 LLM 底层原理”

```
第 1-3 周：Neural Networks: Zero to Hero (Karpathy)：免费，12+ 小时
第 4-6 周：CS324 Stanford LLMs：免费，30+ 小时
第 2 个月：Generative AI with LLMs (Coursera DeepLearning.AI)
第 3 个月：CS294 LLM Agents (Berkeley)
```

### 🛤️ 路径：“我想构建生产就绪的 AI 评测体系”

```
第 1 周：Evaluating and Debugging Generative AI (DeepLearning.AI + W&B)：免费
第 2 周：本仓库的 Eval 指南 (Phoenix/Langfuse)：免费  ← 从这里开始
第 3-4 周：Quality and Safety for LLM Applications (DeepLearning.AI)
第 2 个月：AI Evals For Engineers & PMs (Maven, Hamel + Shreya)：付费，物有所值
```

### 🛤️ 路径：“我是产品经理，想学习如何提升 AI 产品质量”

```
第 1 周：AI for Everyone (Coursera)：免费
第 2 周：Prompt Engineering for Everyone (learnprompting.org)：免费
第 3 周：本仓库中的 AI Eval 指南：免费（重点阅读第 1-3 章的错误分析部分）
第 2 个月：AI Evals For Engineers & PMs (Maven)：付费，设有 PM 专属方向
```

### 🛤️ 路径：“我想在团队中部署编程智能体”

```
第 1 天：Claude Code 官方文档 (code.claude.com)：免费
第 1 周：本仓库的 Claude Code 指南 + OpenCoder 生态全景指南
第 2 周：Claude Code in Action (Claude Academy) + Building Code Agents (Hugging Face)：免费
第 1 个月：在 CI 中的真实项目上运行 Claude Code
```

---

## 如何跟进前沿动态

AI 技术发展日新月异。除了课程之外，以下习惯也能帮助你保持技术前沿性：

1. **关注 Simon Willison 的博客**：每日更新且值得信赖的 AI 资讯摘要
2. **阅读 Anthropic + OpenAI 官方发布说明**：一手信源远胜过二手总结
3. **收听 Latent Space 播客**：兼具极佳的技术深度
4. **参与开源贡献**（OpenHands、LlamaIndex、DSPy）：真正的成长往往发生在提 PR 的过程中
5. **给本仓库点亮 Star**：我们会随着技术版图的演变持续更新内容 ⭐

---

*由 [Om Bharatiya](https://github.com/ombharatiya) 维护。欢迎提交 PR 补充新课程！*
