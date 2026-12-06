# 应对框架快速更迭（Navigating Framework Churn）

AI 编排框架的变化速度超过了教学内容的更新速度。LlamaIndex 和 LangChain 各自在 2024 年重构了整个包目录结构，并在一年内移除了各自最初的核心招牌抽象；Haystack 也在 2026 年 7 月的 3.0 版本中做出了同样调整。结果就是：十二个月前录制的课程往往在第一行 `import` 时就报错。本文探讨这一问题的成因、演进现状，以及如何学习和构建系统，让你的知识体系和代码能够经受住框架更迭的考验。

一句话总结：**框架是你本季度用来交付的工具；原语（Primitives）才是你长期沉淀的资产。锁定前者，学透后者。**

## 目录

- [触发原因：为什么刚装好环境的课程代码就会报错](#the-trigger-why-a-course-breaks-on-a-fresh-install)
- [究竟发生了哪些变化](#what-actually-changed)
  - [2026 年 11 月现状快照](#the-november-2026-snapshot)
- [为什么课程与教程会过时](#why-courses-and-tutorials-go-stale)
- [这份教程还不过时吗？30 秒快速检查](#is-this-tutorial-current-a-30-second-check)
- [应对更迭：固定版本、锁定依赖、隔离环境](#surviving-churn-pin-lock-isolate)
- [框架 vs 原生 SDK vs 薄封装层](#framework-vs-raw-sdk-vs-thin-layer)
- [哪些能力可以跨版本迁移](#what-transfers-across-versions)
- [必须升级时的迁移策略](#migrating-when-you-must-upgrade)
- [持久学习实战手册](#a-durable-learning-playbook)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 触发原因：为什么刚装好环境的课程代码就会报错 <a id="the-trigger-why-a-course-breaks-on-a-fresh-install"></a>

一个常见且真实的例子：学习者开始学习一门口碑不错的 LlamaIndex 视频课程，复制第一个代码单元格运行，结果遇到：

```
ImportError: cannot import name 'SimpleDirectoryReader' from 'llama_index'
```

或者，稍晚一点遇到：

```
TypeError: Can't instantiate abstract class OpenAI with abstract method _prepare_chat_with_tools
```

问题既不出在学习者身上，也不出在当年录制的课程质量上。课程的 Notebook 环境固定了旧版本（一门热门 LlamaIndex 课程附带的 `requirements.txt` 中写着 `llama-index==0.10.30` 和 `llama-index-llms-openai==0.1.26`），而视频正是基于这些版本录制的。今天当你全新执行 `pip install llama-index` 时，安装的是几个次版本之后的新版本，其导入路径和类继承层级已经发生了变化。第一个错误是因为导入路径被迁移了；第二个错误则是*部分*版本不匹配所致——核心包和集成包没有同步升级，基类中新增了一个抽象方法，而旧版集成包从未实现过该方法。

这既不是 LlamaIndex 特有的问题，也不是课程质量问题，而是快速演进的框架与版本固化的录制教学内容碰撞下的必然结果。理解背后的机制，才能让你在几秒钟内解决问题，而不是直接放弃。

---

## 究竟发生了哪些变化 <a id="what-actually-changed"></a>

### 2026 年 11 月现状快照 <a id="the-november-2026-snapshot"></a>

版本更迭不仅会让教程失效，还会在你未改动一行代码的情况下下线整个产品接口或改变运行时行为。以下两份整理自 2026 年 8 月至 10 月的变更清单，值得提前记入日程表，而不是等到线上运行时才踩坑。

**已下线/即将下线的接口与截止日期**

| 变更项 | 日期 | 实际影响 |
|---|---|---|
| **OpenAI Assistants API 下线** | 2026 年 8 月 26 日（已执行） | `/v1/assistants`、threads 和 runs 在 OpenAI 和 Azure OpenAI 上现已全部报错。替代方案是 Responses API 加上 Conversations API，且 Threads **没有自动化迁移工具**。向量存储得以保留：Responses 的 `file_search` 接收 `vector_store_ids` 参数，因此团队重写的是编排逻辑而非索引。任何仍在使用 Assistants、Threads 和 Runs 的教程都在讲解一个已经消亡的 API |
| **OpenAI Evals、Agent Builder 与 Reusable Prompts 下线** | 三者均于 2026 年 11 月 30 日下线（Evals 指南还宣布自 10 月 31 日起进入只读阶段） | OpenAI 的迁移指南将 Evals 用户指引至 Promptfoo——后者现已归入 OpenAI 旗下，且仍保持 MIT 开源协议（0.125.1，10 月 25 日发布）。这属于整合至 OpenAI 自有工具，而非退出评测领域。Agent Builder 用户则迁移至 Agents SDK 或 ChatGPT Workspace Agents。颇具讽刺意味的是：Reusable Prompts（在 OpenAI 自家迁移指南中本是 Assistants 的映射目标对象）将在 2026 年 11 月 30 日下线，距离 Assistants 下线仅约三个月 |
| **OpenAI 自助微调服务逐步关停** | 自 2027 年 1 月 6 日起不再为现有客户接收新微调任务 | “先把闭源模型用起来，以后再微调”在 OpenAI 平台上已不再可行。定制化路线转向开源权重微调（例如通过 Fireworks 或 Baseten 使用 LangSmith Fine-Tuning），或转向 Prompt 与上下文工程（Context Engineering）方法 |
| **模型快照退场** | OpenAI 历史批次已于 2026 年 10 月 23 日按期关停（4 月 22 日公告）：`gpt-4o-2024-05-13`、`gpt-4-turbo`、`gpt-4-0613`、`gpt-4-1106-preview`、`gpt-3.5-turbo-0125`、`gpt-4.1-nano`、`o1`、`o1-pro`、`o3-mini`、`o4-mini` 及 `gpt-image-1`。后续日程：Claude Sonnet 4.5 于 2026 年 11 月 30 日退役（Claude API 与 Foundry）；`gpt-5-2025-08-07`、`o3-2025-04-16` 及同系快照于 2026 年 12 月 11 日退役；10 月 14 日公告的 `gpt-4o-2024-08-06`、`gpt-4o-2024-11-20`、`gpt-4o-mini-2024-07-18`、`gpt-4.1-2025-04-14` 和 `gpt-4.1-mini-2025-04-14` **及其微调版本** 将于 2027 年 1 月 14 日退役 | 绑定在 2023 至 2025 年间快照上的系统面临硬性截止日期。10 月 14 日的公告仅留出约三个月缓冲期，且其替代模型 `gpt-6-luna` 不支持微调，因此 GPT-4o 或 GPT-4.1 的微调模型在 OpenAI 上没有一对一的平替方案。10 月 23 日批次还一并关停了裸别名 `gpt-4` 和 `gpt-3.5-turbo`，以及 GPT-3.5 Turbo、GPT-4、GPT-4.1-nano、o4-mini、`babbage-002` 和 `davinci-002` 的微调模型；OpenAI 列出的替代模型为 `gpt-5.6-sol`、`gpt-5.6-terra` 或 `gpt-5.6-luna`，图像模型为 `gpt-image-2.5-sunburst` 或 `gpt-image-2.5-flare`。`gpt-5.4-cyber` 于 10 月 1 日仅提前约三周通知便被移除，远短于 OpenAI 声明的专用模型三个月通知期 |
| **同一模型，不同云平台生命周期各异** | 持续进行中 | Claude Opus 4.1 已于 2026 年 8 月 5 日从 Claude API 下线，但在 Bedrock 上可继续运行至 2027 年 1 月 8 日（自 10 月 8 日起按更高的延长访问价格计费）。Claude Sonnet 4.5 则正好相反：它将于 2026 年 11 月 30 日退出 Claude API，而 Bedrock 在 10 月 8 日将其移入 Legacy 状态，2027 年 1 月 8 日起进入延长访问期，最终生命周期结束日期为 2027 年 4 月 8 日。自 2026 年 9 月 7 日起在 Bedrock 上线的模型会标注“不早于（no sooner than）”的 EOL 日期，Legacy 周期为 6 个月或仅 45 天；而 Google Cloud 上由 Anthropic 托管的 Claude（10 月 22 日）则遵循 Anthropic 官方日期。必须按 `(model, platform)` 二元组而非单纯按模型名追踪生命周期 |
| **厂商所有权变更** | Dynatrace 于 2026 年 10 月 1 日完成对 Arize 的收购（8 月 13 日达成协议，交易额 9.15 亿美元）；Promptfoo 现已归属 OpenAI（仍采用 MIT 许可）；NVIDIA 确认收购 Hugging Face（9 月 3 日宣布，129.3 亿美元，尚未披露交割日期） | 选择数据可导出的可观测性（Observability）工具，并对关键依赖的模型与数据集做好镜像备份，不要理所当然地认为托管中心永远保持中立 |

**静默行为变更**

| 变更项 | 日期 | 为什么你的代码里没有任何报错预警 |
|---|---|---|
| **默认模型静默替换** | 2026 年 8 月 11 日至 9 月 29 日 | OpenAI Agents SDK 0.20.0 将 `gpt-5.6-luna` 设为隐式默认模型；Claude Code 将 Opus 5.5（2.1.280）和 Sonnet 5.5（2.1.284）设为默认模型；Codex CLI rust-v0.159.1 切换至 GPT-6.1 Sol；Strands 工具链包迁移至 Claude Opus 5。所有未显式指定模型的调用方都在不知情下换成了新模型。Azure Foundry 也将于 2026 年 12 月 9 日把 `gpt-4o` 2024-05-13 Standard 部署自动升级为 `gpt-5.6-sol` |
| **10 月默认模型与别名指向迁移** | 2026 年 10 月 | Claude Code 2.1.293 将 Haiku 5.5 设为 Anthropic API 的默认 Haiku 模型；Gemini API 开始将 `gemini-3.7-flash` 路由至 `gemini-3.8-flash`，并将 `gemini-3.5-flash` 路由至 `gemini-3.6-flash`（10 月 8 日），导致模型字符串依然可用，背后的实际模型却已替换；xAI 将 `grok-voice-latest` 指向 `grok-voice-3.0`；OpenAI Agents SDK 0.23 系列（10 月 2 日在 PyPI 首发 0.23.1）将 `gpt-transcribe` 设为默认语音转文本模型 |
| **无头模式（Headless）默认权限变更** | Claude Code 2.1.302（10 月 16 日） | 未指定权限模式的 `claude -p` 和 Agent SDK 会话，在第三方模型提供方、关闭遥测或全新安装环境下现在默认以 `default` 模式启动，而交互式会话仍以 auto 模式启动。同一个 CI 任务可能在某套环境中卡在权限提示上，在另一套环境中却无人值守运行；务必显式传入 `--permission-mode` |
| **遥测与流式数据结构变更** | 2026 年 10 月 | ADK Python 2.13.0（10 月 23 日）默认采用 OpenTelemetry GenAI 语义约定（semconv）1.44 Schema，并移除了 `call_llm` Span；OpenAI Agents SDK 0.23 在默认 Trace 导出中省略了推理过程，并对默认工具失败详情进行脱敏；`langchain-core` 1.7.0（10 月 22 日）和 `@langchain/core` 1.3.0 将工具调用参数流式输出从快照改为 `tool-call-delta` 增量切片；Pydantic AI 2.62.0（10 月 27 日）为托管的 MCP 工具名称加上了服务前缀。监控面板变空白、按名称匹配的放行名单失效，全程却不会抛出任何异常 |
| **小版本中的遥测变更与调用次数上限** | ADK Go v2.7.0（11 月 2 日） | Trace 切换至 OpenTelemetry GenAI 语义约定 v2（每次模型调用对应一个 `gen_ai.client.inference.operation.details` 事件，新增 `invoke_workflow` 父级 Span），且单次调用默认上限为 500 次模型调用，超出后以 `agent.ErrLLMCallsLimitExceeded` 终止。过去能跑完的长耗时 Agent 如今会在任务中途停机；设置 `ADK_MAX_LLM_CALLS=-1` 可移除上限，且与 adk-python 不同，设为 0 表示使用默认值 |
| **失效开放（Fail-Open）的 Hook** | Claude Agent SDK，截至 2026 年 11 月 | 抛出异常或返回 `None` 的 Hook 回调会被视作“无决策”，受保护的操作仍会继续执行。Claude Code 2.1.317（11 月 2 日）新增了可选的 `onFailure: "block"`（Python 为 `on_failure`，见 `claude-agent-sdk` 0.2.177）；但默认行为依然是 `"continue"` |
| **提供方 SDK 底层传输库替换** | OpenAI Python SDK 3.0.0（8 月 12 日）与 Anthropic Python SDK 1.0.0（8 月 20 日） | 两者均迁移至 `httpx2`。OpenTelemetry 的 HTTPX 埋点、Sentry、`respx`、`pytest-httpx` 和 `vcrpy` 可能会在无声无息中漏掉 SDK 请求，除非在任何模块导入 `httpx` 之前先运行 `httpx2.alias_httpx()`（参见 Anthropic 迁移指南）。丢失的 Span 和未被 Mock 拦截的真实线上请求都不会抛出错误 |
| **采样参数被移除** | Gemini API（7 月 21 日）、Anthropic SDK 1.0（8 月 20 日）、GPT-6 Astra（9 月 3 日）、Anthropic API 版本 `2026-10-21`（10 月 21 日） | `temperature`、`top_p` 和 `top_k` 在 Gemini API 中已被弃用，在 Astra 上不受支持，并在 Anthropic Python SDK 1.x 的方法签名中被直接移除（调用即触发 `TypeError`）。在 API 版本 `2026-10-21` 下——所有八个全新主版本的 Anthropic SDK 与 CLI（Python 2.0.0、TypeScript 1.0.0、C# 13.0.0、Go 2.0.0、Java 3.0.0、PHP 1.0.0、Ruby 2.0.0 以及 `ant` CLI 2.0.0）均默认发送该版本——Claude API 会对这三个参数**全模型返回 400 错误，哪怕传入的是默认值**，同时还会拒绝助手消息中的 `document` 块和用户文本块上的 `citations`；在 Bedrock 上该版本仅适用于 Claude 4.7 及更高版本。推理力度（Effort）或思考等级（Thinking Level）已成为新的控制面 |
| **SDK 开源协议变更** | Anthropic SDK 与 CLI 主版本（10 月 21 日） | 全部八个新主版本（包括 Java、C#、PHP、Ruby 和 `ant` CLI）均改为 Apache 2.0 协议，而不再是 MIT（早期版本仍为 MIT）。运行时不会有任何报错，但一次常规的 lockfile 升级就会悄悄改变法务部门原先审批通过的开源协议 |
| **强制工具选择被拒绝** | Claude Fable 5.1（9 月 1 日）、Opus 5.5（9 月 22 日）、Sonnet 5.5（9 月 28 日） | 类型为 `any` 或 `tool` 的 `tool_choice` 会返回 400 错误，导致框架中依赖强制工具调用的结构化输出（Structured Outputs）路径失效，直到合作方集成包跟进适配（如 `langchain-anthropic` 1.7.3 和 1.7.5） |
| **MCP Python SDK 2.0** | 2026 年 7 月 28 日 | `pip install mcp` 现已默认解析到 2.x 版本，`FastMCP` 更名为 `MCPServer`，各框架在数周内陆续跟进（OpenAI Agents SDK 0.20.0、DSPy 3.3.1、LangChain 1.4.0）。在完成代码迁移前请先锁定 `mcp<2` |

由此沉淀下来的持久教训，与本章在包导入问题上的核心观点完全一致：**锁定你所依赖的一切——包括模型 ID——并订阅关键路径上每一家厂商和云平台的弃用公告源**。Assistants 下线提前整整一年就已公告，这意味着被它打断的团队都是从未关注过公告的团队。而静默变更则更加棘手：只有评测套件（Eval Harness）和遥测检查才能把它们抓出来。

三次架构重构定义了当代的框架更迭潮。下方的版本号均附带发布日期；请仅将其视为时间快照，因为它们仍会持续演进。

### LlamaIndex

- **v0.10（2024 年 2 月）：大拆分。** 单体包 `llama-index` 被拆分为 `llama-index-core`（仅包含核心抽象）以及数百个独立版本化的集成包（`llama-index-llms-openai`、`llama-index-embeddings-*`、`llama-index-vector-stores-*`、`llama-index-readers-*`）。原本独立的 `llama-hub` 也被合并进来。导入路径同时在两个方向上发生变化，这也是旧 Notebook 立即报错的原因：
  - 顶层模块迁至 core：`from llama_index import VectorStoreIndex` 变为 `from llama_index.core import VectorStoreIndex`
  - 集成模块拆入各自独立包：`from llama_index.llms import OpenAI` 变为 `from llama_index.llms.openai import OpenAI`
- **v0.11（2024 年 8 月）：核心招牌抽象被移除。** `ServiceContext`（在 0.10 之前几乎所有教程都用它来串联 LLM、Embedding 模型和解析器）在 0.10 中被弃用，在 0.11 中被*彻底移除*。其替代者是全局 `Settings` 对象。同一版本还将代码库迁移到了 Pydantic v2。
  ```python
  # 旧版（0.10 之前，0.11 中移除）
  from llama_index import ServiceContext, set_global_service_context
  service_context = ServiceContext.from_defaults(llm=llm, embed_model=embed)
  set_global_service_context(service_context)

  # 当前版本
  from llama_index.core import Settings
  Settings.llm = llm
  Settings.embed_model = embed
  ```
- **Workflows（2025 年 6 月发布 1.0，现已进入 2.x）：新的应用开发界面。** 事件驱动、强类型状态的 Agent 编排层，被抽离成独立的 `llama-index-workflows` 包。需要注意许多二手总结都会弄错的一点：进入 1.0 和 2.x 的是 *Workflows*（`llama-index-workflows` 2.26.1，2026 年 10 月 21 日）；核心框架本身仍停留在 0.x 系列（`llama-index` 0.14.25，2026 年 9 月 21 日），而并非所谓的“1.x”系列。该公司在 2026 年 9 月表示其当前首要重心是解析与信息抽取产品，核心框架的发布节奏也随之放缓：10 月份没有发布任何核心版本。
- **代码自动迁移工具（Codemod）：** `llamaindex-cli upgrade <dir>` 可自动重写旧的导入语句。

### LangChain

- **包拆分。** `langchain-core`（Runnables、消息体、基础接口，也是唯一提供向后兼容性保证的包）、`langchain-community`（第三方集成）、`langchain`（Chains 和 Agents）以及各厂商专属的合作集成包（`langchain-openai`、`langchain-anthropic` 等）。LCEL（基于 `|` 管道符的组合模型）取代了旧的 `Chain` 子类。
- **v0.3（2024 年 9 月）：Pydantic v1 迁移至 v2。** 传入 Pydantic v1 模型的用户代码全部失效。
- **v1.0（2025 年 10 月）：基于 LangGraph 构建 Agent。** 官方钦定的 Agent 构建方式变更为 `create_agent`，运行在配备中间件系统的 LangGraph 运行时之上。传统链（`LLMChain`、`RetrievalQA`、`AgentExecutor`、`initialize_agent`）被移入 `langchain-classic`，处于弃用但未删除状态。`langchain` 目前处于 1.4.9（2026 年 11 月 4 日），当前要求 Python 3.10+：1.4.8 和 `langchain-core` 1.7.4（11 月 2 日）已发出警告，由于 Python 3.10 已于 2026 年 10 月 1 日结束生命周期，对 Python 3.10 的支持将在 `langchain-core` 1.8.0 和 `langchain` 1.5.0 中终止，而 Semantic Kernel Python 1.47.0（11 月 5 日）已经要求 3.11，因此请在下一个次版本发布前将 Agent 服务升级到 Python 3.11+；1.4.0（9 月 3 日）已将 MCP 适配器迁入核心包。`langchain-core` 1.7.0（10 月 22 日）改变了流式数据格式（而非 API 签名）：工具调用参数现在以 `tool-call-delta` 增量切片的形式到达，而不再是截至当前的完整参数快照，因此直接读取调用过程中原始流事件的代码必须修改（或锁定 `langchain-core<1.7`），而 `.tool_calls` 及最终组装好的输出保持不变。LangChain 0.3 和 LangGraph 0.4 仅在 2026 年 12 月前接收安全补丁与关键修复。
- **弃用映射表：** `LLMChain` 迁移至 LCEL 管道（`prompt | llm | parser`）；`RetrievalQA` 迁移至 `create_retrieval_chain`；`AgentExecutor` / `initialize_agent` 迁移至 `create_agent`；传统 `Memory` 类迁移至 LangGraph 检查点器（Checkpointers）。

### Haystack

- **3.0（2026 年 7 月 20 日）：Agent 接管一切。** 独立的 `ToolInvoker` 被移除；`Agent` 端到端全权掌控工具执行，并提供生命周期 Hook（`before_run`、`before_llm`、`before_tool`、`after_tool`、`on_exit`、`after_run`）、支持渐进式披露（Progressive Disclosure）的 `SkillToolset`、以 `ConfirmationHook` 形式实现的人机协同（HITL），以及用于处理大体积工具输出的 `ToolResultOffloadHook`。
- **Pipeline 合并，集成组件拆分。** `Pipeline` 与 `AsyncPipeline` 合并为单一类，旧版生成器被移除，30 个组件（包括 Sentence Transformers、Hugging Face、Whisper 以及 OpenTelemetry 和 Datadog 追踪器等）被拆出至独立发布的集成包。该系列当前版本为 3.4.1（2026 年 10 月 21 日）。

更深入的技术细节可参阅 [LangChain 深度解析](01-langchain-deep-dive.md) 和 [LlamaIndex 章节](04-llamaindex.md)。此处真正值得关注的是一种*演进规律*：单体包拆分为核心包加插件包，最初图省事的便捷抽象被移除，Agent 层迁移至能力更丰富的运行时之上。三大框架大约相隔一年走完了同一条轨迹，而如今模型实验室自研的 SDK 也踏上了同一条加速履带：OpenAI 的 0.x Agents SDK 在 2026 年 8 月短短八天内接连发布了默认模型变更和破坏性客户端变更；DSPy 3.4 则移除了 3.3 在不到八周前刚引入的实验性 API。下一轮实验室 SDK 重写已经进入预览阶段：OpenAI 的 `openai-agents-python` v0.24.0-alpha.6 与 `openai-agents-js` v0.22.0-alpha.1（2026 年 11 月 3 日，仅发布于 GitHub Releases）用 `Agent.run()` 取代了 `Runner`，将 Agent 声明改为不可变对象，并内嵌原生运行时与 Codex 工具链（详见 [Agent SDK 格局](07-autogen-crewai.md#openai-agents-sdk)）。

---

## 为什么课程与教程会过时 <a id="why-courses-and-tutorials-go-stale"></a>

录播课程与技术博客捕捉的是某一刻的*静态快照*：视频内容，以及通常配套的锁定版 `requirements.txt` 或托管 Notebook 环境，都在录制那一刻被定格了。但线上的软件包索引并没有停滞。当学习者全新安装依赖时，包解析器会拉取已经越过当年锁定版本的最新版，录制好的代码自然就与本地安装的 API 对不上号了。

其故障模式高度可预测：

- **导入路径迁移**（`cannot import name ... from 'llama_index'`）：符号被迁移到了 `.core` 或合作方集成包中。
- **符号被彻底移除**（`ImportError: ServiceContext`，以及对 `LLMChain` / `RetrievalQA` 的引用）：该抽象不只是换了位置，而是被直接删除了。
- **部分升级不匹配**（`Can't instantiate abstract class ...`）：核心包与集成包的版本步调脱节；常见修复方式是将*整套相关包*一起升级（`pip install -U llama-index llama-index-llms-openai`）。
- **模型名称弃用**（`gpt-3.5-turbo-0301` 不再可用；2023 年代教程中常见的 `gpt-3.5-turbo` 与 `gpt-4` 别名已于 2026 年 10 月 23 日停服；`claude-sonnet-4-5-20250929` 将于 2026 年 11 月 30 日退役）：教程写死了一个已被服务商退役的模型 ID。这同样是版本更迭，只是发生在更底层。
- **参数被移除**（Anthropic Python SDK 1.x 中出现 `TypeError: ... unexpected keyword argument 'temperature'`；Anthropic API 版本 `2026-10-21` 下传入任何 `temperature`、`top_p` 或 `top_k` 均返回 400；Opus 5.5、Sonnet 5.5 和 Fable 5.1 上强制指定 `tool_choice` 返回 400）：框架底层的 API 接口契约发生了变动。
- **静默变更**（完全不报错）：默认模型被替换，或者在 SDK 切换至 `httpx2` 后链路追踪数据突然中断。这类问题只能靠评测（Eval）和监控面板发现，堆栈跟踪抓不到它们。

绝大多数教学平台仅通过捆绑的 lockfile 或冻结的托管环境来隐式约定版本，而不会在页面上挂出醒目的“本课程基于 X 版本录制”横幅。因此，内容过时在代码真正跑崩之前往往是隐形的。

---

## 这份教程还不过时吗？30 秒快速检查 <a id="is-this-tutorial-current-a-30-second-check"></a>

在向任何课程、文章或 Notebook 投入数小时之前，先做这四步检查：

1. **对照框架发布节奏核对发布日期。** 从架构演进来看，2024 年的 LlamaIndex 或 LangChain 教程至少落后了一次完整的架构重构。
2. **打开随附的 `requirements.txt` 或 lockfile，将锁定版本与当前最新版本比对。** 如果看到锁定了 `llama-index==0.10.x` 而当前已是 `0.14.x`，或者看到任何 `langchain<1.0`，基本可以断定直接跑会报错。
3. **在代码中检索已知被移除的符号。** 一旦出现以下符号，就能立刻判断资料的年代：
   - LlamaIndex：`ServiceContext`、`LLMPredictor`、`set_global_service_context`，或是不带 `.core` 的 `from llama_index import`。
   - LangChain：`LLMChain`、`RetrievalQA`、`initialize_agent`、`AgentExecutor`。
   - OpenAI：`client.beta.assistants`、`threads`、`runs`（Assistants API 已于 2026 年 8 月 26 日关停）。
   - MCP：`from mcp.server.fastmcp import FastMCP`（在 MCP Python SDK 2.0 中已重命名为 `MCPServer`）。
   - DSPy：`dspy.Assert`、`dspy.Suggest`（3.x 中已移除）。Semantic Kernel：Stepwise 或 Handlebars 规划器（已移除）。
   - Anthropic SDK：向 `messages.create` 传入 `temperature=` 或 `top_p=`（1.0 版本已从函数签名中移除；而在 SDK 2.0 起默认使用的 API 版本 `2026-10-21` 下，所有模型都会对其返回 400 拒绝）。
4. **以项目官方当前的快速入门（Quickstart）作为代码事实来源**，把第三方课程当作理解*概念*的素材，而非直接复制粘贴代码的模板。

---

## 应对更迭：固定版本、锁定依赖、隔离环境 <a id="surviving-churn-pin-lock-isolate"></a>

能够杜绝“昨天还能跑、今天突然挂掉”的工程纪律如下：

- **固定精确版本号。** 写一个宽松、不带版本号的 `llama-index` 是引发意外崩溃的最大单一诱因。最起码要使用 `==` 精确固定你的直接依赖。
- **使用真正的 lockfile**，把传递依赖（Transitive Dependencies）也一并锁定。[`uv`](https://docs.astral.sh/uv/)（`uv.lock`、`uv sync`）是 2026 年发展迅猛的首选工具；Poetry（`poetry.lock`）与 pip-tools（`pip-compile`）也已相当成熟。新兴的跨工具标准则是 `pylock.toml`（PEP 751）。把 `pyproject.toml` 当作“声明意图”，把 lockfile 当作“运行时现实”，并将 lockfile 提交到代码仓库。
- **将拆分的关联包成组锁定。** 对于 LlamaIndex 和 LangChain，`core` 与每一个集成包必须保持步调一致。“abstract class”报错的本质就是部分升级。升级时要升级整套组合，而不是单个包。
- **为每个项目隔离环境**，使用独立的虚拟环境（virtualenv）或容器。绝不要把依赖装进系统 Python。把 Python 基础镜像和 lockfile 一并锁死在容器里，这正是托管课程 Notebook 能够稳定运行的底层做法，也是本地学习者最常跳过的步骤。
- **把弃用警告（Deprecation Warnings）当成倒计时，而不是噪音。** 运行时保持警告可见；每一条警告都会告诉你替代方案，往往还会标明正式移除的版本号。把警告屏蔽掉，正是原本正常的应用程序在下一次常规升级中突然瘫痪的原因。
- **不仅锁定包版本，还要锁定模型 ID。** 在每一次 SDK 和 Agent 工具链调用中显式指定模型，因为一次包升级就可能夹带默认模型替换。按 `(model, platform)` 二元组追踪生命周期，因为同一个模型在厂商原生 API、Bedrock、Google Cloud 和 Foundry 上的退役日期各不相同。
- **每次升级后验证遥测数据。** 检查 Span、Token 计数和单元测试 Mock 是否仍然能够捕获模型提供方调用；一次底层传输库变更就可能在零报错的情况下让监控变成“盲区”。

---

## 框架 vs 原生 SDK vs 薄封装层 <a id="framework-vs-raw-sdk-vs-thin-layer"></a>

这是 2026 年一个非常现实的架构抉择，因为框架最初存在的理由已经部分消失。当年 LangChain 和 LlamaIndex 刚出现时，各家模型提供方的 API 五花八门，一个统一的适配层物超所值。而如今，工具/函数调用（Tool/Function Calling）和结构化输出已经在各大主流提供方 SDK 中收敛为原生且高度相似的能力，这使得框架的抽象价值不断萎缩，但其版本更迭成本却丝毫未减。

| 抽象层级 | 适用场景 | 代价 |
|----------|----------|------|
| **原生提供方 SDK**（`anthropic`、`openai`） | 只发起少量模型调用、追求最稳定的接口与最清晰的堆栈跟踪，或正在编写基础类库代码 | 需要自己实现检索、Agent 循环和重试逻辑 |
| **编排框架**（LangChain、LlamaIndex） | 需要广泛的生态集成（数十种向量数据库、文档加载器），或需要开箱即用的 RAG/Agent 脚手架以快速推进 | 依赖膨胀、深层调用栈、频繁的版本更迭 |
| **薄封装层**（在 SDK 之上封装你自己的接口） | 希望在不改动业务调用点的前提下灵活切换模型或框架的生产系统 | 需要少量的前期接口设计 |

对于生产环境而言，薄封装层往往是最佳甜点区：仅依赖提供方 SDK（或仅依赖 `langchain-core`），用自己的一层极简接口将其包装起来，并将框架特有的逻辑隔离在单个可替换模块中。原生 SDK 也并非完全免于更迭（两大主流 Python SDK 都在 2026 年 8 月更换了 HTTP 传输库，Anthropic 移除了采样参数，其 10 月主版本又更改了默认 API 版本与开源协议），但它的变动频率低得多，集中记录在单一文档中，且影响面也局限在你自己的那一个模块里。关于抽象泄漏（Abstraction Leakage）的经验法则是：一个封装层把你排查问题时必须理解的细节（检索排序、Token 预算、工具调用循环）隐藏得越深，它的风险就越高。正是泄漏严重的 Agent 抽象，当年逼出了 LangChain 去构建 LangGraph。深入的选型对比请参阅 [框架选型指南](08-framework-selection-guide.md)。

---

## 哪些能力可以跨版本迁移 <a id="what-transfers-across-versions"></a>

这正是实现持久学习的核心所在。框架 *API* 的半衰期大约只有一年，而其*底层概念*的半衰期则几乎等同于整个领域本身的寿命。请据此分配你的学习投入。

**可迁移的能力（值得深入学习）：**
- **RAG 核心机制：** 分块与切分策略、Embedding 与相似度检索、召回（Retrieval）、重排序（Re-ranking），以及上下文相关性 / 忠实度（Groundedness）/ 答案相关性这组评测三元组。无论 `VectorStoreIndex` 改多少次名字，这些原理始终有效。
- **Agent 循环：** 模型调用、工具选择、工具执行、观测（Observation）、循环迭代，加上状态管理、记忆（Memory）与人机协同（HITL）。不管外层叫 `AgentExecutor`、`create_agent`，还是手写的 `while` 循环，本质都是同一个循环。
- **提供方原生原语：** 工具/函数调用、结构化输出、流式传输、Token 与上下文预算控制。这些能力现已在各厂商间实现标准化，因此是最具耐久度的一层。
- **工程纪律：** Lockfile 管理、可复现环境、阅读变更日志（Changelog）、构建评测套件。具备纯粹的跨代迁移价值。

**不可迁移的知识（不要过度投入）：** 精确的导入路径、类名、构造函数签名、当月流行的全局配置对象（`ServiceContext` 还是 `Settings`），以及本季度官方力推的链式辅助函数（`LLMChain` 还是 LCEL 还是 `create_agent`）。死记硬背这些东西，无异于背诵一项正在贬值的资产。

---

## 必须升级时的迁移策略 <a id="migrating-when-you-must-upgrade"></a>

当你的真实代码库确实需要向前升级时：

1. **在独立分支中升级，lockfile 先行**，每次只跨一个大步（如从 0.10 升到 0.11 再到 0.12），不要一次性跨多个大版本跳跃升级。
2. **在官方提供自动化代码迁移工具时优先运行它**（如 `llamaindex-cli upgrade`），然后利用弃用警告和导入报错来生成待办修复清单。
3. **借助过渡桥接包**（`langchain-classic`、`llama-index-legacy`）让应用在渐进式迁移期间保持运行，而不是搞高风险的“推倒重来式”大爆炸升级。升级框架的合作方集成包时，必须连同对应的提供方 SDK 及其所要支持的模型 ID 一起升级，切忌逐个零散升级。
4. **用评测套件验证实际行为**，而不仅仅是看导入是否通过。一次能够编译通过、却悄然改变了检索质量或 Agent 成功率的迁移，就是你必须在上线前拦截下来的性能回归。参见 [LLM 评测](../14-evaluation-and-observability/01-llm-evaluation.md)。

---

## 持久学习实战手册 <a id="a-durable-learning-playbook"></a>

1. **用原生 SDK 从零搭一遍核心循环**，不借助任何框架，彻底看清框架究竟帮你自动化了哪些环节。此后你在排查框架故障时速度会快得多。
2. **再引入框架**以换取生态广度和开发速度，但把框架 API 视为可随时替换的细节，隔离在薄接口之后。
3. **锁定所有依赖、提交 lockfile，并始终保持弃用警告可见。**
4. **靠推导，不靠死记。** 当框架把东西改名时，把新 API 映射回它所实现的底层原语（例如“`create_agent` 本质上就是跑在 LangGraph 上的 Agent 循环”），而不是从头重新学一遍。
5. **投入时间前先验证教程时效性**，用上文的 30 秒检查法筛选资料。用过时课程学概念，用项目当前官方文档写代码。

如需经过时效性核验的精选课程清单，请参阅 [COURSES.md](../COURSES.md)。该文件之所以标注日期并定期重新校验，正是因为本文所描述的框架更迭现象。

---

## 面试题 <a id="interview-questions"></a>

### Q: 一位同事照着半年前的 LlamaIndex 教程操作，结果在 import 时就报错了。请梳理一下发生了什么，以及你会如何修复。

**参考高分回答：**
教程录制时绑定了旧版本依赖，而全新安装拉取了新版，新版调整了整个包结构。自 v0.10 起，LlamaIndex 拆分为 `llama-index-core` 加上独立发布的集成包，因此过去顶层的 `from llama_index import SimpleDirectoryReader` 现在必须写成 `from llama_index.core import SimpleDirectoryReader`，并且 `ServiceContext` 在 v0.11 中已被移除，取而代之的是全局 `Settings` 对象。如果报错信息是 `"can't instantiate abstract class OpenAI"`，则说明出现了部分升级——核心包与 OpenAI 集成包版本脱节，修复方法是把它们放在一起同步升级。治本的做法是提交锁定版本的 lockfile 以保证环境可复现，并依据官方迁移指南排查，而不是盲目试错。从长远来看，我会建议同事直接参考项目当前的官方 Quickstart 来编写代码，仅把旧教程当作概念参考。

### Q: 考虑到这些框架更迭如此之快，你如何决定到底要不要使用框架？

**参考高分回答：**
我会先评估框架究竟为我带来了什么收益。它最初的价值是抹平各家模型提供方 API 的差异，但如今工具调用和结构化输出已在主流 SDK 间趋于一致，这部分价值已经大幅缩水。如果我需要丰富的生态集成或开箱即用的脚手架来快速验证与交付，框架依然物有所值；但如果只是发起少量模型调用或编写基础类库代码，原生提供方 SDK 更加稳定且易于排障。在生产环境中，我通常会把 SDK 封装在自己定义的一层薄接口之后，这样未来切换框架或模型时只需改动一个模块。无论选择哪条路线，我都会固定并锁定所有版本，将框架专属代码隔离起来——因为我始终预设：这个季度官方力推的 API 很快就会被弃用。

### Q: 某个 Agent 的单任务成本一夜之间飙升了 40%，输出语气也变了，但你们这边没有改动任何代码或依赖。发生了什么？下次如何确保绝不会漏掉这类变化？

**参考高分回答：**
“我们这边没有改动”通常意味着“没有*被我们锁定*的改动”。我会优先排查三点：第一，是否存在隐式解析模型的地方（SDK 或工具链的默认模型、`-latest` 别名，或是云平台自动升级，例如 Foundry 将 `gpt-4o` 2024-05-13 部署自动升级至 `gpt-5.6-sol`）；第二，CI 环境或开发者本地机器上的浮动工具版本是否自动更新了（Claude Code 和 Codex CLI 都在 2026 年 9 月更换过默认模型，Claude Code 还在 10 月修改了无头模式的默认权限模式）；第三，服务商是否在服务端做了变更，例如将已退役的模型快照重定向。只要 Trace 里记录了每次调用实际解析到的模型 ID，就能很快定位真相——这也是为什么我总是记录服务商返回的真实模型名，而非我请求时传入的字符串。预防靠三个习惯：所有调用处全部显式写死模型 ID；锁定每一个 SDK 和 Agent CLI 的版本，所有升级必须经过评测关卡；对单任务成本、单任务 Token 消耗和缓存命中率配置告警，这样静默替换在当天就会以指标异常的形式暴露出来。

### Q: 请设计一个能够应对跨厂商、跨云平台差异化弃用日程的模型注册中心（Model Registry）。

**参考高分回答：**
核心在于记录粒度的设计：必须按 `(model, platform, region)` 维度记录生命周期，而不能按模型名来记，因为同一个模型如今在厂商原生 API、Bedrock、Google Cloud 和 Foundry 上的退役日期各不相同（例如 Claude Opus 4.1 在 2026 年 8 月退出 Claude API，但在 Bedrock 上可运行至 2027 年 1 月）。每条记录应包含：锁定的精确模型 ID、“不早于（not sooner than）”下限日期、已公告的关停日期、厂商的通知政策（OpenAI 规定 GA 模型提前 6 个月、专用变体 3 个月、预览版最短仅 2 周；Anthropic 为 60 天；自 2026 年 9 月 7 日起在 Bedrock 上线的模型为 6 个月或 45 天），以及通过评测验证的替代模型。后台每天运行定时任务抓取各平台的弃用公告页与变更日志，并与注册中心做 Diff 比对。在退役前 90 天、60 天和 30 天分别触发分级告警，且容灾切换路线（Failover Route）只有在目标模型的退役时间晚于主模型时才被视为有效。此外，Bedrock 的 Legacy 规则还增加了一项检查：一旦模型进入 Legacy 状态，现有客户若连续 15 天无调用就可能失去访问权限，因此指向 Legacy 模型的容灾路径需要配置合成心跳请求——或者更稳妥地，直接更换为新模型。

---

## 参考资料

- LlamaIndex v0.10 迁移指南：https://developers.llamaindex.ai/python/framework/getting_started/v0_10_0_migration/
- LlamaIndex ServiceContext 迁移至 Settings 指南：https://developers.llamaindex.ai/python/framework/module_guides/supporting_modules/service_context_migration/
- LlamaIndex Workflows 1.0 发布公告（2025 年 6 月）：https://www.llamaindex.ai/blog/announcing-workflows-1-0-a-lightweight-framework-for-agentic-systems
- LangChain 与 LangGraph 1.0（2025 年 10 月）：https://www.langchain.com/blog/langchain-langgraph-1dot0
- LangChain v0.3 迁移指南（Pydantic v2）：https://docs.langchain.com
- `uv`（锁文件与可复现环境）：https://docs.astral.sh/uv/
- PEP 751（`pylock.toml`，标准锁文件格式）：https://peps.python.org/pep-0751/
- LangChain 发布策略：https://docs.langchain.com/oss/python/release-policy
- Haystack 3.0.0 发布说明（2026 年 7 月）：https://github.com/deepset-ai/haystack/releases/tag/v3.0.0
- OpenAI 弃用说明：https://developers.openai.com/api/docs/deprecations
- Anthropic 模型弃用说明：https://platform.claude.com/docs/en/about-claude/model-deprecations
- Amazon Bedrock 模型生命周期：https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html
- OpenAI Python SDK `httpx2` 说明：https://github.com/openai/openai-python/blob/main/httpx2.md
- Promptfoo：《Promptfoo 加入 OpenAI》（2026 年 3 月）：https://www.promptfoo.dev/blog/promptfoo-joining-openai/
- Anthropic：API 版本 `2026-10-21` 迁移指南：https://platform.claude.com/docs/en/api/migration-2026-10-21
- `langchain-core` 1.7.0 发布说明（2026 年 10 月 22 日）：https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.7.0

---

*下一章：[文档处理](../10-document-processing/01-ocr-and-layout.md)*
