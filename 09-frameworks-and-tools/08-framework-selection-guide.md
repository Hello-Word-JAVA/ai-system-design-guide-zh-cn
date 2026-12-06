# 框架选型指南

过去一年中，AI 框架的生态格局经历了显著的收敛与整合。如今，每家主流 AI 实验室都推出了自研的 Agent SDK，微软也将 AutoGen 与 Semantic Kernel 合并为统一的 Agent Framework（已于 2026 年 4 月正式发布 GA），各大实验室现在还以托管运行时（Managed Runtime）的形式对外出租 Agent 循环，而互操作协议（MCP、A2A）也已成为行业标配。本指南提供了**决策矩阵（Decision Matrix）**，帮助你根据生产环境需求、团队技术栈积累以及系统规模来选择最合适的技术选型。

## 目录

- [框架全景概览](#the-framework-landscape)
- [决策矩阵](#the-decision-matrix)
- [自研、采购与框架选型](#build-vs-buy-vs-framework)
- [应避免的反模式](#anti-patterns-to-avoid)
- [资深架构师（Staff-Level）推荐方案](#staff-level-recommendation)
- [面试高频问题](#interview-questions)

---

## 框架全景概览 <a id="the-framework-landscape"></a>

### 编排与 Agent 框架

| 框架 | 层级 | 核心价值 | 主要局限 |
|-----------|------|---------------|--------------|
| **LangGraph** | L1（核心层） | 精确的状态控制、基于图结构、检查点时间旅行（Checkpoint Time Travel） | 复杂度高、学习曲线陡峭 |
| **DSPy** | L1（核心层） | 可靠性与自动优化（MIPROv2、GEPA、Flex） | 前期成本高（需针对每个模型执行编译运行） |
| **LlamaIndex** | L2（数据层） | 高级检索（RAG）、数据摄取（Ingestion）、文档解析 | 逻辑编排灵活性有限；厂商重心已转向解析产品（2026 年 9 月） |
| **CrewAI** | L3（应用层） | 业务流程开发速度快、企业级 RBAC、检查点机制（Checkpointing，1.14+） | 容易掩盖底层失败 |
| **MS Agent Framework** | L1（企业级） | 统一支持 .NET 与 Python，取代 AutoGen + SK，提供 LTS 的 GA 版本（2026 年 4 月） | 以 Azure 为优先；每周快速迭代的发布节奏 |
| **Pydantic AI / Mastra** | L1（强类型） | 面向 Python（Pydantic AI 2.x）和 TypeScript（Mastra）的强类型 Agent | 生态规模较小；参见[第 11 节](11-pydantic-ai-and-mastra.md) |
| **Vercel AI SDK 7** | L2（TS 运行时） | 供应商中立的 TS 调用、持久化 `WorkflowAgent`、实验性 `HarnessAgent` | Agent 抽象层较其核心能力更新，尚处于早期演进阶段 |
| **Haystack 3** | L2（数据 + Agent） | 支持生命周期钩子（Lifecycle Hooks）、技能（Skills）、工具结果卸载（Tool-result offloading）（3.0，2026 年 7 月） | 3.0 移除了 `ToolInvoker`，并将 30 个组件拆分为独立包 |
| **Agno 3** | L2（Agent 层） | 工具结果卸载、CodeMode（使用单一沙箱解释器替代冗长的工具 Schema） | 3.0（2026 年 8 月）升级需要执行数据库迁移 |

### Agent SDK（实验室专属）

| 框架 | 层级 | 核心价值 | 主要局限 |
|-----------|------|---------------|--------------|
| **Claude Agent SDK** | L1（Agent 层） | 内置工具、生产级 Agent 循环、预算控制（Budgets） | 仅支持 Claude 模型 |
| **OpenAI Agents SDK** | L1（Agent 层） | 轻量级任务交接（Handoffs）、Guardrails、沙箱 Agent | 以 OpenAI 为中心；0.x 小版本更新仍可能改变行为 |
| **Google ADK** | L1（Agent 层） | 图工作流（2.0）、多语言支持、原生 A2A 与 Google Cloud 集成 | 偏向 Google 生态；Java 版本仍停留在 1.x |
| **AWS Strands Agents** | L1（Agent 层） | AWS 原生、模型无关、PyPI 上下载量最高的实验室 SDK | Harness 包在不同版本间会更改默认模型 |

### 托管 Agent 运行时（Managed Agent Runtimes）

| 运行时 | 层级 | 核心价值 | 主要局限 |
|-----------|------|---------------|--------------|
| **Claude Managed Agents** | L1（托管层） | 沙箱隔离、会话预算（Session Budgets）、服务端评估权限策略、Agent 即代码（Agents-as-Code，`ant apply`）；支持 Claude API、AWS 上的 Claude Platform 与 Google Cloud 上的 Claude | 处于 Beta 阶段；仅限 Claude 模型；存在第二项计费维度（每运行会话小时 $0.08） |
| **OpenAI Agents API** | L1（托管层） | 托管 Codex Harness：上下文压缩（Compaction）、故障恢复、子 Agent；托管沙箱仅在活跃轮次计费（自 10 月 9 日起） | 处于公测（Public Beta）阶段；仅支持美国数据驻留，无零数据留存（ZDR） |
| **Bedrock Managed Agents** | L1（托管层） | 运行在 AWS 内部的 Agents API，集成 IAM 与 CloudTrail | 处于公开预览（Public Preview）阶段；仅限三个美国区域 |

### 编程 Agent（Coding Agents）

| 框架 | 层级 | 核心价值 | 主要局限 |
|-----------|------|---------------|--------------|
| **Claude Code** | L1（编程层） | 自主 CLI 编程 Agent、插件体系、企业级托管配置 | 仅支持 Claude 模型；闭源 |
| **Codex CLI** | L1（编程层） | 开源（Apache-2.0）CLI、云端环境、代码审查 | 默认配置以 OpenAI 为中心 |
| **Cursor / Devin Desktop** | L2（IDE 层） | IDE 与 Agent 深度集成、云端 Agent | 基础设施闭源；Cursor 隶属于 SpaceX，Devin Desktop（2026 年 6 月前名为 Windsurf）归属于 Cognition |
| **GitHub Copilot** | L2（IDE + 平台） | GitHub 原生编程 Agent 与审查；Copilot Fusion（2026 年 10 月 28 日 GA）支持跨模型路由，提供 Standard、High 与 Max 推理投入档位 | 在 GitHub 生态内能力最强；Computer Use 与动态工作流已于 10 月 1 日开启公开预览 |
| **OpenCode / OpenHands** | L2（编程层） | 开源、支持任意模型 | 需要自行负责托管、沙箱隔离与版本升级 |

新项目选型清单中不再列出 Semantic Kernel：Microsoft Agent Framework 是其继任者，现有 SK 用户应着手规划迁移。

实际采用数据也印证了“叶子节点使用实验室 SDK，核心层保持中立编排器”这一建议。截至 2026 年 11 月 1 日的过去 30 天内，PyPI 下载量为：`langchain` 1.705 亿（170.5M）、`langgraph` 4,480 万（44.8M）、`strands-agents` 3,710 万（37.1M）、`claude-agent-sdk` 2,980 万（29.8M）、`openai-agents` 1,250 万（12.5M）、`google-adk` 1,010 万（10.1M）、`llama-index-core` 660 万（6.6M）、`pydantic-ai` 540 万（5.4M）、`dspy` 530 万（5.3M）、`crewai` 240 万（2.4M）、`agno` 180 万（1.8M）、`agent-framework-core` 100 万（1.0M）、`haystack-ai` 57 万（0.57M）、`autogen-agentchat` 38 万（0.38M）、`semantic-kernel` 30 万（0.30M）。10 月份 npm 下载量为：`ai`（Vercel AI SDK）1.154 亿（115.4M）、`@anthropic-ai/claude-agent-sdk` 4,640 万（46.4M）、`@langchain/langgraph` 1,400 万（14.0M）、`@mastra/core` 820 万（8.2M）、`@openai/agents` 750 万（7.5M，Mastra 本月超越了 OpenAI 的 TypeScript SDK）。头部排名数月未动。由于 CI 安装和传递依赖会放大这些数字，因此请将它们视为相对趋势信号。

---

## 决策矩阵 <a id="the-decision-matrix"></a>

**按照以下决策逻辑选择你的技术栈：**

### 核心编排层
1. **是否是纯 RAG 应用？** → **LlamaIndex**（将其封装在你自己的检索接口之后）。
2. **是否需要长时运行状态管理 / 人机协同（Human-in-the-loop，HITL）？** → **LangGraph**。
3. **是否对高可靠性（99%+）和跨模型可移植性有严苛要求？** → **DSPy**。
4. **是否是 C# / .NET 企业级技术团队？** → **Microsoft Agent Framework**（取代 Semantic Kernel + AutoGen）。
5. **是否为业务用户构建高层自动化流程？** → **CrewAI + Flows**。
6. **服务是否以 TypeScript 为优先语言？** → 模型调用选用 **Vercel AI SDK**，Agent 与工作流编排选用 **Mastra** 或 **LangGraph TS**。

### Agent SDK（根据你的主力模型供应商选择）
7. **基于 Claude / Anthropic API 构建 Agent？** → **Claude Agent SDK**（Python/TS，内置文件/代码/命令工具）。
8. **基于 OpenAI API 构建 Agent？** → **OpenAI Agents SDK**（轻量级任务交接、Guardrails、MCP 支持）。
9. **基于 Google Cloud / Gemini 构建 Agent？** → **Google ADK**（图工作流、原生 A2A、Vertex AI 部署、多语言支持）。
10. **需要跨厂商 Agent 通信？** → 在上述任意框架之上使用 **A2A 协议**。
11. **希望由厂商托管循环执行（上下文压缩、故障恢复、沙箱）？** → 选用**托管运行时**，但需先核查数据驻留要求、ZDR 条款以及会话时长计费规则。

### 编程 Agent
12. **是否执行文件系统级的自主编程任务？** → **Claude Code** 或 **Codex CLI**（终端环境），**Cline**（VS Code）。
13. **是否需要支持任意 LLM 的开源编程 Agent？** → **OpenCode**（MIT 协议）或 **OpenHands**（Docker）。
14. **追求最佳的 AI IDE 体验？** → **Cursor**（闭源，SpaceX）、**Devin Desktop**（Cognition，原 Windsurf），若深度依赖 GitHub 生态则选 **GitHub Copilot**。

---

## 自研、采购与框架选型 <a id="build-vs-buy-vs-framework"></a>

作为资深架构师（Staff Engineer），你必须警惕并抵制**框架臃肿（Framework Bloat）**。

- **使用框架**：当它解决的是**非平凡的计算机科学难题**时（例如：状态持久化、贝叶斯 Prompt 优化、向量-图谱关联）。
- **自研定制（薄封装层）**：当你只是对 LLM 进行简单调用时。对于单轮 Agent 而言，框架引入的延迟、版本升级折腾以及调试开销得不偿失。

**先看清设计模式，再选定具体框架。** 在 2026 年 6 月下旬至 9 月下旬之间，多个互不相关的框架不约而同地推出了相同的三大原语（Primitives）：

| 模式 | 作用 | 落地实现 |
|---|---|---|
| **Harness 优先 API（Harness-first APIs）** | 将 Agent 视为可配置的 Harness（将工具、钩子、指令和配置打包为能力集合），而非裸循环 | Pydantic AI 2 capabilities、AI SDK 7 `HarnessAgent`（实验性）、MAF Harness Agent、OpenAI Agents API（托管 Codex Harness） |
| **工具结果卸载（Tool-result offloading）** | 将大型工具输出写入文件或存储系统；上下文中仅保留指针以及读取/搜索工具 | Haystack 3.0 `ToolResultOffloadHook`、Agno 3.0（超过 16,000 字符的结果） |
| **代码模式工具（Code-mode tools）** | 让模型在沙箱解释器中编写代码来调用工具，而非每次工具调用生成一个 JSON 请求 | Agno CodeMode、MAF `HyperlightCodeActProvider`（微软报告在其工作负载上减少了 60% 以上的 Token 消耗）、DSPy 3.4 `LocalInterpreter` |

一份优秀的架构设计方案会先阐述这些核心机制，把具体框架视为可替换的实现细节。如果你当前的框架缺少其中某项能力，通常只需几百行代码即可自行补齐。

---

## 应避免的反模式 <a id="anti-patterns-to-avoid"></a>

1. **框架强套（Framework Tunneling）**：硬将复杂的逻辑流塞进并不支持它的框架中（例如：用纯 RAG 库去构建编程 Agent）。
2. **黄金锤陷阱（The Golden Hammer）**：仅仅因为 LangChain 流行就使用它，而实际上一个 50 行的 Python 脚本就能跑得更快、成本更低。
3. **忽视可观测性（Ignoring Observability）**：在没有任何 LLMOps 层（如 LangSmith、Langfuse、Phoenix）的情况下部署框架——理想情况下该层应支持接入 OpenTelemetry，以便导出你的链路追踪（Traces）。
4. **盲信默认配置（Trusting Defaults）**：放任框架替你决定模型或 Agent 权限。2026 年 8 月和 9 月期间，OpenAI Agents SDK（0.20.0）、Claude Code（2.1.280 与 2.1.284）、Codex CLI（rust-v0.159.1）以及 Strands Harness 包均更改了各自默认模型，导致所有未显式指定模型的调用方在成本、延迟与行为上悄然发生变化。10 月份，Claude Code 2.1.302 在第三方供应商、关闭遥测或全新安装的环境下，使未指定权限模式的无头模式（Headless）和 Agent SDK 会话以 `default` 模式启动，从而导致同一条 CI 任务在不同环境下表现不一致。

---

## 资深架构师（Staff-Level）推荐方案 <a id="staff-level-recommendation"></a>

面向现代化的生产级 Agentic 系统：
- **编排层**：LangGraph（用于状态与循环控制）或 Microsoft Agent Framework（面向 .NET 技术团队）。
- **Agent SDK**：与主力模型供应商保持一致：Claude Agent SDK（Anthropic）、Agents SDK（OpenAI）、ADK（Google）、Strands（AWS）。以上均支持通过 MCP 访问工具。
- **托管运行时**：仅用于叶子节点的 Agent，且前提是上下文压缩、故障恢复与沙箱隔离所节省的成本大于供应商锁定成本，同时数据驻留和 ZDR 条款满足合规要求。
- **优化层**：DSPy（面向不同量级模型编译优化 Prompt）。
- **检索层**：LlamaIndex（用于多阶段 RAG）。
- **可观测性**：选择兼容 OpenTelemetry 且支持数据导出的链路追踪工具（LangSmith、Langfuse、Phoenix）。
- **跨厂商 Agent**：使用 A2A 协议实现跨组织边界的 Agent 间协同。
- **自主编程**：文件级编辑任务选用 Claude Code 或 Codex CLI（终端）、Cline（VS Code）。
- **开源编程 Agent**：自托管或集成至 CI 流水线时选用 OpenCode 或 OpenHands。

**2026 年关键洞察：**
1. Agentic 编程工具（Claude Code、Codex、Cursor、OpenHands）并非编排框架的替代品。它们是一个**全新品类**，运行在文件系统层面，位于 LLM API 之上、应用逻辑之下。AI SDK 7 的 `HarnessAgent` 更进一步，将这些 Harness 直接视为可插拔的依赖项。
2. 协议层已趋于成熟：**Agent-to-Tool 的 MCP** 与 **Agent-to-Agent 的 A2A** 正在成为基础设施标准，而非可选插件。设计架构时应原生支持这两种协议。
3. 各大实验室纷纷推出自研 Agent SDK，如今又相继推出自研托管运行时，带来了显著的**供应商锁定（Vendor Lock-in）风险**。缓解策略是：使用 MCP 访问工具（跨 SDK 可移植）、使用 A2A 进行 Agent 协同（厂商中立），并将 Agent 定义以代码形式保存在自己的代码仓库中。
4. 各框架正在向相同的运行时原语收敛（Harness 优先 API、工具结果卸载、代码模式工具），因此真正持久的技术壁垒在于理解这些底层原语，而非死记具体类名。

---

## 面试高频问题 <a id="interview-questions"></a>

### Q：为什么我们会看到从“Prompt 工程（Prompting）”向“编程范式（Programming，如 DSPy）”演进的趋势？

**高分回答：**
**工业化（Industrialization）**。Prompt 工程更像是“炼金术”：效果不稳定且难以规模化。通过 DSPy 等框架以编程方式驱动 LLM，能让我们将 AI 视为一门**软件工程学科**。我们可以引入 CI/CD、单元测试（评测指标 Metrics）以及自动化优化。这使得 AI 从“不可控的黑盒魔法”转变为大型分布式系统中的**可预测组件**，而这正是任何关键任务型生产环境的基本要求。

### Q：如果你需要构建一个能同时跨 OpenAI、Anthropic 和本地开源权重模型运行的系统，你会如何设计架构？

**高分回答：**
我会在 Prompt 层采用 **DSPy**，在编排层采用 **LangGraph**。DSPy 的**签名（Signatures）**使我能够将任务定义与特定模型的行为特征解耦。随后我会引入**统一模型网关（Universal Model Gateway）**（例如 LiteLLM 或内部代理）来屏蔽不同 API 格式的差异。该网关持有所有供应商的密钥，因此属于安全关键型基础设施：仅在 2026 年，LiteLLM 就爆出了未授权远程代码执行漏洞（CVE-2026-37004，CVSS 9.8）、认证绕过漏洞（CVE-2026-49468）、默认配置下普通内部用户提权至代理管理员的路径（CVE-2026-114612，CVSS 9.9），以及三个遭供应链投毒的版本——1.82.7、1.82.8 和 10 月 21 日构建的 1.107.0（参见[网关安全加固](../11-infrastructure-and-mlops/03-ai-gateways-and-model-routing.md#securing-the-gateway)）。修复补丁是按分支版本线发布的（针对 CVE-2026-114612 分别为 1.100.4、1.101.3、1.102.2 和 1.103.1），因此简单的最低版本限制并不足够。我会从安全公告的已修复版本列表中精确锁定版本号，校验制品哈希值而非盲信 Tag，设置 `allow_client_side_credentials=false`，并将网关隔离在公网之外。网关还必须停止主动注入采样参数：GPT-6 Astra 会拒绝自定义 `temperature`，而在 Anthropic API `2026-10-21` 版本下，所有 Claude 模型对传入的 `temperature`、`top_p` 或 `top_k` 参数（即使是默认值）都会返回 400 错误。在工具访问方面，我会采用 **MCP**：它与模型无关，无论底层启用哪个 LLM 后端，同一套 MCP 服务器都能无缝运行。如果需要跨团队的 Agent 协同，我会在边界层引入 **A2A**。这套架构保证了当出于成本或延迟考量需要从 GPT-6.1 Sol 切换到 Claude Sonnet 5.5 时，我无需重写 50 条 Prompt；只需重新编译、重跑评测（Eval）套件并更新配置即可。

### Q：各大 AI 实验室都在推出自研 Agent SDK（Claude Agent SDK、OpenAI Agents SDK、Google ADK），你如何避免供应商锁定？

**高分回答：**
核心在于**将编排层与模型层分离**。我会使用框架中立的编排器（如 LangGraph）或轻量级自定义封装来实现核心工作流逻辑。特定模型的 SDK 非常适合快速原型验证或已明确绑定单一供应商的场景，但在生产级多供应商系统中，我会将模型交互置于抽象层（如 LiteLLM 网关或 DSPy 签名）之后。在工具访问上，**MCP** 提供了可移植性：同一个 MCP 服务器可兼容任意 SDK。在 Agent 协同上，**A2A** 提供了厂商中立的 Agent 间通信能力。一条实用的落地准则是：在叶子节点（单个 Agent 的具体实现）使用实验室专属 SDK 和托管运行时，但务必让编排图、Agent 定义以及评测套件保持厂商中立，并保存在自己的代码仓库中。锁定风险同样体现在生命周期上：同一个模型如今在不同云平台上的下线时间各不相同，因此我会按 `(model, platform)` 二元组来追踪生命周期，而非仅按模型维度追踪。

---

## 参考资料
- Gartner. "Gartner Predicts 40% of Enterprise Apps Will Feature Task-Specific AI Agents by 2026, Up from Less Than 5% in 2025" (新闻稿，2025 年 8 月 26 日): https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025
- Thoughtworks. Technology Radar (Vol. 34, 2026 年 4 月): https://www.thoughtworks.com/radar
- Microsoft. "Agent Framework Overview": https://learn.microsoft.com/en-us/agent-framework/overview/
- Anthropic. "Agent SDK reference: Python": https://code.claude.com/docs/en/agent-sdk/python
- Google. "Agent Development Kit": https://google.github.io/adk-docs
- OpenAI. Agents SDK releases: https://github.com/openai/openai-agents-python/releases
- OpenAI. "Agents API overview" (beta, 2026 年 9 月): https://developers.openai.com/api/docs/guides/agents-api/overview
- GitHub. "Route and orchestrate models with GitHub Copilot Fusion" (2026 年 10 月 28 日): https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/
- Vercel. "AI SDK 7" (2026 年 6 月): https://vercel.com/blog/ai-sdk-7
- deepset. Haystack 3.0 release notes (2026 年 7 月): https://github.com/deepset-ai/haystack/releases/tag/v3.0.0
- Agno 3.0 release notes (2026 年 8 月): https://github.com/agno-agi/agno/releases/tag/v3.0.0

---

*下一篇：[应对框架快速演进与更迭](12-navigating-framework-churn.md)*
