# Microsoft Agent Framework、CrewAI 与 Agent SDK 全景图

过去一年中，多智能体框架领域经历了整合与洗牌。微软将 AutoGen 和 Semantic Kernel 合并为 **Microsoft Agent Framework（MAF）**，并于 2026 年 4 月 2 日发布 GA（1.0）版本；AutoGen 现已进入维护模式并交由社区管理。CrewAI 更新至 1.15.35 版本（2026 年 11 月 3 日），新增了检查点机制（Checkpointing）和声明式 Flows；据其披露，已有超过 60% 的财富 500 强企业在使用该框架（厂商自述数据）。各大主流 AI 实验室也纷纷推出了自家的 Agent SDK：Anthropic 的 Claude Agent SDK、OpenAI 的 Agents SDK、Google 的 ADK 以及 AWS 的 Strands Agents。到了 2026 年，各大实验室还开始将智能体循环（Agent Loop）本身作为托管服务对外出租：包括 Claude Managed Agents、OpenAI Agents API（2026 年 9 月 10 日开启公测）以及 Bedrock Managed Agents（2026 年 9 月 29 日开启预览）。截至 2026 年 11 月，这三者均尚未达到正式可用（GA）阶段，不过 AWS 自家的 Bedrock AgentCore 托管运行框架（Managed Harness）已于 2026 年 6 月 17 日正式发布 GA（参见[托管智能体运行时](#managed-agent-runtimes)）。

由于这些 SDK 每隔一两周就会发布新版本，本章中的版本号均附带发布日期，请务必在生产环境中锁定版本。

## 目录

- [CrewAI：管理者视角](#crewai-the-manager-perspective)
- [Microsoft Agent Framework（AutoGen 的继任者）](#microsoft-agent-framework-autogens-successor)
- [Agent SDK 全景图](#the-agent-sdk-landscape)
- [托管智能体运行时（Managed Agent Runtimes）](#managed-agent-runtimes)
- [蜂群模式与点对点通信](#swarms-and-p2p)
- [框架对比矩阵](#framework-comparison-matrix)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## CrewAI：管理者视角 <a id="crewai-the-manager-perspective"></a>

CrewAI 围绕**流程（Process）**这一核心概念构建：
- **角色型智能体（Role-Based Agents）**：你可以定义“研究员（Researcher）”、“撰稿人（Writer）”和“管理者（Manager）”等角色。
- **任务（Tasks）**：具有明确目标与特定输出要求的工作单元。
- **流程编排（Process Orchestration）**：支持顺序执行（Sequential）或层级管理（Hierarchical，由管理者智能体进行任务委派与结果校验）。CrewAI 文档中长期将基于共识（Consensus-based）的流程列为规划中特性，因此切勿围绕该特性进行架构设计。

### CrewAI Flows

CrewAI **Flows** 在经典的 Crew 模式之上增加了一层**状态机（State-Machine）**：

```python
from crewai.flow.flow import Flow, listen, start

class ContentFlow(Flow):
    @start()
    def research_topic(self):
        # 返回研究输出结果
        return research_crew.kickoff({"topic": self.state["topic"]})
    
    @listen(research_topic)
    def write_article(self, research):
        # 研究完成后触发
        return writing_crew.kickoff({"research": research})
    
    @listen(write_article)
    def publish(self, article):
        # 最终步骤
        return publisher.publish(article)
```

### CrewAI 1.14 与 1.15：在持久化能力上展开竞争

| 版本 | 发布日期 | 变更内容 |
|---|---|---|
| 1.14.0 | 2026 年 4 月 7 日 | 运行时状态**检查点机制（Checkpointing）**（`CheckpointConfig`、`SqliteProvider`）、事件系统与执行器重构、RAG 工具中的 SSRF 防护与路径/URL 校验。**破坏性变更**：移除了 `CodeInterpreterTool` |
| 1.15.0 | 2026 年 6 月 25 日 | **声明式 Flow 加载**（支持搭配 Crew 动作的 `FlowDefinition`）、DMN 模式、跨所有 LLM 调用的 Token 用量聚合 |
| 1.15.22 / 1.15.23 | 2026 年 9 月 16 日 / 9 月 28 日 | 链路追踪中新增人工反馈与暂停事件、连接别名、OpenRouter Embeddings、原生 Gemini 3.8 Flash 支持 |
| 1.15.24 至 1.15.35 | 2026 年 10 月 7 日至 11 月 3 日 | 不到四周内同一分支连续发布 12 个补丁版本；目前尚无 1.16 或 2.0 版本。请务必锁定精确版本号并逐一阅读更新日志 |

1.13 系列（2026 年春季）新增了至今仍然至关重要的企业级特性：文档化的单点登录（SSO）、RBAC 权限矩阵、A2A 任务委派，以及针对部分移除 `stop` 参数的 OpenAI 模型的兼容性修复。

**适用场景**：CrewAI + Flows 非常适合结构清晰的**业务流程自动化**（如内容生成流水线、数据分析工作流）。据 CrewAI 披露，其已支撑约 20 亿次智能体执行（厂商公布数据）。随着检查点机制和声明式 Flows 的引入，过去“追求速度选 CrewAI，需要状态管理选 LangGraph”这一经验法则的界限已不再像以前那样泾渭分明；目前 CrewAI 仍存在的差距主要在于调试深度（例如从检查点分支进行时间旅行调试）以及生态系统的广度。

---

## Microsoft Agent Framework（AutoGen 的继任者） <a id="microsoft-agent-framework-autogens-successor"></a>

### 合并：AutoGen + Semantic Kernel = Agent Framework

微软由原班团队打造了 **Microsoft Agent Framework（MAF）**，作为 AutoGen 和 Semantic Kernel 的直接继任者。MAF 1.0 于 2026 年 4 月 2 日面向 .NET 和 Python 发布 GA 版本（微软官方公告日期为 4 月 3 日），定位为提供长期支持（LTS）的稳定 API。其发布频率大约为每周一次：2026 年 10 月 30 日发布了 Python 1.24.0 和 .NET 1.27.0。“带 LTS 的稳定版”并不意味着可以忽略更新日志：Python 1.22.0（10 月 15 日）写入的持久化记录无法被 1.22 之前的运行时读取，因此切勿让不同版本的 Worker 混用同一个存储，也不要在升级后进行降级；此外，Python 1.23.0（10 月 22 日）包含了三项标记为破坏性的变更（基于 MCP 2.x 底座、强制要求 AG-UI 授权作用域，以及 Docker Shell 的 `extra_run_args` 重命名为 `unsafe_extra_run_args`）。Go SDK 目前处于公测阶段。

**此次合并融合了双方的核心优势：**
- **来自 AutoGen**：针对单智能体与多智能体对话模式（群聊、轮询调度、移交）的简洁抽象。
- **来自 Semantic Kernel**：企业级会话管理、类型安全、过滤器、遥测（Telemetry）以及广泛的模型与 Embedding 支持。

### 迁移路径

AutoGen 的 README 现已挂出**维护模式（Maintenance Mode）**横幅：不再新增特性，“后续由社区维护”，并引导新用户转向 MAF。`autogen-agentchat` 的最后一个版本是 0.7.5（2025 年 9 月 30 日）。微软同时发布了从 AutoGen 和 Semantic Kernel 迁移的官方指南。如果是启动全新项目，请直接使用 MAF。

### 核心能力

```python
# Microsoft Agent Framework (Python 1.x)：带审批关卡的移交工作流
import os
from typing import Annotated

from agent_framework import FileCheckpointStorage, tool
from agent_framework.foundry import FoundryChatClient
from agent_framework.orchestrations import HandoffBuilder
from azure.identity import AzureCliCredential

client = FoundryChatClient(
    project_endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
    model=os.environ["FOUNDRY_MODEL"],
    credential=AzureCliCredential(),
)

@tool(approval_mode="always_require")  # 运行此工具前工作流会暂停以等待人工审批
def process_refund(order_number: Annotated[str, "Order number"]) -> str:
    """Process a refund for an order."""
    return f"Refund queued for {order_number}"

triage = client.as_agent(name="triage_agent", instructions="Route the customer to a specialist.")
refunds = client.as_agent(name="refund_agent", instructions="Handle refunds.", tools=[process_refund])

workflow = (
    HandoffBuilder(
        name="support",
        participants=[triage, refunds],
        checkpoint_storage=FileCheckpointStorage(storage_path="./checkpoints"),  # 重启后恢复执行
    )
    .with_start_agent(triage)
    .build()
)
```

**框架亮点：**
- **统一的 .NET 与 Python 体验**：双语言采用一致的编程模型（Go 处于预览阶段）。
- **工作流（Workflows）**：支持顺序、并发、移交（Handoff）和群聊（Group Chat）等多种编排模式，以及函数式与图结构工作流，内置检查点与可重连的后台响应机制。
- **Harness Agent**：一款为长周期、多步骤任务设计的强约束智能体（Opinionated Agent），内置任务规划与待办事项追踪、上下文压缩（Context Compaction）、文件访问与记忆、工具审批以及可观测性。
- **2026 年 9 月新增特性**（微软 9 月 24 日更新）：AG-UI 托管（Python 稳定版，.NET 预览版）、Foundry 与 Cosmos DB 记忆提供程序（Python 预览版）、通过 `HyperlightCodeActProvider` 在 Hyperlight 微虚拟机中运行模型生成代码的 CodeAct 能力（微软报告称在其评估工作负载上延迟降低约 50%，Token 消耗减少超过 60%）、面向 OpenAI Responses、Telegram、A2A 和 MCP 的通道支持，以及 Durable Azure Functions 扩展。
- **协议支持**：1.x 版本原生同时支持 MCP 和 A2A 互操作协议。
- **多模型提供商支持**：提供 Foundry、Azure OpenAI、OpenAI、Anthropic、Bedrock、Gemini 和 Ollama 的第一方连接器。

---

## Agent SDK 全景图 <a id="the-agent-sdk-landscape"></a>

如今，所有主流 AI 实验室都推出了自己的智能体框架。2026 年第三季度呈现出一致的演进模式：以运行框架为先（Harness-first）的 API、持久化状态（Durable State），以及内置的沙箱代码执行（Sandboxed Code Execution）。

### Claude Agent SDK (Anthropic)

Claude Agent SDK（由 Claude Code SDK 更名而来）将驱动 Claude Code 的同款工具、智能体循环和上下文管理能力封装为程序库，提供 Python（`claude-agent-sdk` 0.2.178，2026 年 11 月 4 日）和 TypeScript（`@anthropic-ai/claude-agent-sdk` 0.3.318，2026 年 11 月 3 日）版本。

- **内置工具**：文件读取、命令执行、代码编辑，无需自行实现自定义工具即可让智能体工作。
- **子智能体（Subagents）**：支持命名子智能体定义，并为其配置独立的上下文和工具白名单。
- **控制参数**：支持 `max_turns`、`max_budget_usd`、`effort`，以及包含基于分类器的 `auto` 和 `dontAsk` 在内的多种权限模式。
- **部署平台**：支持 Claude API、Amazon Bedrock、Google Cloud（Vertex AI）和 Microsoft Foundry。
- **常见陷阱（Gotcha）**：该 SDK 捆绑了 Claude Code CLI，因此 CLI 的发布可能会在无感知的情况下改变默认行为。当 Claude Code 将 Opus 5.5（2.1.280，9 月 22 日）和 Sonnet 5.5（2.1.284，9 月 28 日）设为默认模型时，SDK 自身的 CI 都因此中断，不得不显式锁定模型。自 2.1.302（10 月 16 日）起，在第三方模型提供商上、关闭遥测或全新安装环境下，未指定权限模式的 SDK 会话会以 `default` 模式启动。请务必显式传入 `model=` 和 `permission_mode=`。
- **Hook 默认采用故障开放（Fail Open）策略**：如果 Hook 回调函数抛出异常或返回 `None`，对应操作仍会被放行执行；请务必为每个安全 Hook 设置 `on_failure="block"`（要求 Python `claude-agent-sdk` 0.2.177 及以上版本、Claude Code 2.1.317 及以上版本）。详见 [Claude Code](09-claude-code.md)。

### OpenAI Agents SDK

OpenAI 推出的轻量级框架，使用原生 Python/TypeScript 语法结构构建多智能体工作流。Python 包 `openai-agents` 当前版本为 0.24.0（2026 年 10 月 15 日）；0.23.0 从未发布至 PyPI，因此 0.23.1（10 月 2 日）承载了其全部变更。JS 包 `@openai/agents` 当前版本为 0.21.0（10 月 20 日）。

一套重构后的 SDK 正在预览中。2026 年 11 月 3 日，OpenAI 发布了 `openai-agents-python` v0.24.0-alpha.6（仅通过 GitHub Releases 分发而未上架 PyPI，其 wheel 包“包含原生运行时”），以及 `openai-agents-js` v0.22.0-alpha.1（“引入了嵌入式 Codex 运行框架”）。Python 预览版用 `Agent.run()` / `Agent.run_sync()` 取代了 `Runner`（移除了 `Runner` 别名），将智能体声明改为不可变对象，新增了 `Session` 和 `Turn` 对象（`Turn.get_result()`、`Turn.cancel()`），禁止会话扩大其初始权限范围，为原生命令增加了 `NetworkPolicy`，并提供了可选的 MCP Tasks 适配器。其演进方向与 Anthropic 如出一辙：厂商自研的生产级运行框架正在直接演变为 SDK。如果该版本转正稳定，基于 `Runner` 的现有代码将需要迁移，因此建议将智能体构建逻辑封装在统一的工厂函数中。

- **基于移交（Handoff-based）**：智能体之间通过移交直接委派任务，无需中央监督者。
- **护栏（Guardrails）**：提供输入与输出护栏；0.22.1（9 月 8 日）新增了 MCP 服务器级全局护栏。
- **MCP 集成**：0.20.0 同时支持 MCP Python SDK v1 和 v2（带有自定义 MCP HTTP 鉴权的应用必须使用已安装主版本的对应类型，或锁定 `mcp<2`）。
- **沙箱智能体（Sandbox Agents）**（自 0.14.0 起，2026 年 4 月）：提供 `SandboxAgent`、清单文件（Manifests）、快照及托管沙箱客户端。
- **测试工具集**（0.21.0，8 月 15 日）：提供厂商中立的 `agents.testing`，以及实时与语音测试模块；需要 OpenAI Python SDK 3.0+。
- **需提前规划应对的频繁变更**：0.20.0（8 月 11 日）将 `gpt-5.6-luna` 设为隐式默认模型；0.22.0（8 月 19 日）破坏了同时传入显式客户端与 `organization` 或 `project` 参数的应用。0.23 系列一次性更改了四项默认行为：`gpt-transcribe` 成为默认语音转文字模型、会话历史强制要求加密信封、默认工具失败详情会被脱敏隐藏，且默认链路追踪导出中不再包含推理过程（Reasoning）。
- **实时智能体（Realtime Agents）**：自 0.18.0（2026 年 7 月 7 日）起，`gpt-realtime-2.1` 成为实时智能体的默认模型。截至 0.22.3 版本，仍不支持全双工的 `gpt-live-1`（9 月 10 日发布 GA）；在规划使用前请先核对最新发行说明。初代 `gpt-realtime` 和 `gpt-realtime-mini` 模型将于 2027 年 1 月 20 日下线，请务必锁定 2.1 系列模型。

### OpenAI AgentKit（部分功能关停中）

AgentKit（2025 年 10 月推出）围绕 Responses API 和 Agents SDK 打包了可视化 **Agent Builder**、**ChatKit**（可嵌入、支持主题定制的聊天 UI）、**Connector Registry**（集中管理各 OpenAI 产品如何连接数据源与工具的治理中心）以及 **Evals**。其中两项组件即将关停：

- **Agent Builder** 将于 2026 年 11 月 30 日关闭（已于 2026 年 6 月 3 日宣布弃用）。OpenAI 引导用户转向 Agents SDK 或 ChatGPT Workspace Agents。
- **Evals** 平台将于 2026 年 11 月 30 日关闭（OpenAI 指南同时宣布自 10 月 31 日起进入只读状态），并提供迁移至 Promptfoo 的指南。Promptfoo 现已成为 OpenAI 旗下项目，但仍保持 MIT 开源协议及多模型提供商支持。Reusable Prompts 同样将于 2026 年 11 月 30 日关闭。

**这意味着什么**：OpenAI 正在向光谱的两端收拢——代码优先（Agents SDK）和全托管（下文的 Agents API）。处于中间地带的可视化编排器在上线仅八个月后即被弃用。请将智能体定义保留在你自己掌控的代码中；画布导出的配置并不是可靠的单一事实来源（Source of Truth）。

### OpenAI Apps SDK

Apps SDK 扩展了 **Model Context Protocol（MCP）**，使 MCP 服务器能够在提供工具的同时附带一套交互式 UI。开发者同时定义业务逻辑与交互界面，应用即可在 ChatGPT 等客户端内部直接渲染。MCP 项目已将这一理念标准化为 **MCP Apps** 扩展，并在 2026 年 10 月 29 日采纳的扩展成熟度分级体系（SEP-3392）中被归类为稳定版（Stable）；其 SDK 已于 2026 年 9 月 8 日升至 2.0.0，全面迁移至 v2 TypeScript SDK 包但保持底层传输协议不变，因此 2.x 视图仍可在 1.x 宿主中正常渲染。详见[工具使用与 MCP](../07-agentic-systems/03-tool-use-and-mcp.md)。

### Google Agent Development Kit (ADK)

Google 推出的框架，针对 Google 生态深度优化但保持模型无关（Model-agnostic）：

- **版本情况**：Python 2.0 于 2026 年 5 月 19 日发布 GA，目前已至 2.13.0（10 月 23 日）；Go 2.0 于 6 月 30 日发布（`google.golang.org/adk/v2`），目前已至 v2.7.1（11 月 4 日）；TypeScript 2.0.0 于 8 月 21 日发布 GA，目前已至 2.4.0（10 月 28 日）；Java 仍处于 1.x 分支（1.14.0，11 月 2 日）。Python 1.x 分支仍在持续接收补丁更新。
- **2.13.0 中的遥测破坏性变更**：Python 2.13.0 默认采用 OpenTelemetry GenAI semconv 1.44 规范并移除了 `call_llm` span，导致依赖该指标的监控面板会无报错地失去数据；迁移期间可设置 `ADK_TELEMETRY_SCHEMA_VERSION_OPT_IN=otel_semconv_1_36` 以保留旧版格式。
- **Go v2.7.0（11 月 2 日）的两项默认变更**：链路追踪现遵循 OpenTelemetry GenAI 语义约定 v2（每次模型调用以一条 `gen_ai.client.inference.operation.details` 事件取代旧版日志事件，且 LLM 智能体根节点会新增一个 `invoke_workflow` 父 span；同样可通过 `otel_semconv_1_36` 开关恢复旧格式，至少支持至 2027 年 3 月 31 日）；此外，单次调用默认限制最多 500 次模型调用，超出后以 `agent.ErrLLMCallsLimitExceeded` 终止。可通过 `RunConfig.MaxLLMCalls` 或 `ADK_MAX_LLM_CALLS` 调高上限（设为 -1 表示不限制；与 adk-python 不同，设为 0 表示采用默认值）。该版本还要求 Go 1.26.10，并实验性增加了对 Claude 模型及大规模 MCP 目录的搜索门控工具发现（Search-gated Tool Discovery）支持。
- **图工作流（2.0）**：支持静态图与动态图、扇出与扇入（`JoinNode`）、节点级重试与超时、Schema 校验，以及人机协同（HITL）的暂停与恢复。ADK-TS 2.0 已弃用 `SequentialAgent`、`ParallelAgent` 和 `LoopAgent`（仍可运行，但会发出警告）。
- **原生 A2A 支持**：内置 Agent-to-Agent 协议支持，用于跨厂商智能体编排。
- **Vertex AI 集成**：可直接部署至 Agent Engine Runtime 实现全托管运行。

随着 ADK 2.0 的发布，Google 与微软（MAF 工作流）以及 LangGraph 站在了同一阵营，共同提供以智能体为节点的图工作流能力，这缩小了过去“复杂图编排用 LangGraph，简单循环用实验室 SDK”的分化。目前仍以单智能体循环搭配子智能体或移交机制为核心的，主要是 Claude Agent SDK 和 OpenAI Agents SDK。

### 其他 Agent SDK

AWS **Strands Agents** 是 PyPI 上下载量最高的实验室 SDK（截至 2026 年 11 月 1 日的 30 天内下载量约 3710 万次，与其他同类统计一样包含 CI 拉取的水分；`strands-agents` 于 10 月 30 日更新至 1.63.0）；其新版运行框架包已于 9 月 22 日将默认模型切换为 Claude Opus 5，又是一次静默变更默认值的案例。**Vercel AI SDK 7**（2026 年 6 月 25 日）新增了持久化的 `WorkflowAgent` 以及实验性的 `HarnessAgent`，可在统一 API 后方运行 Claude Code、Codex 等多种运行框架。关于 Pydantic AI 和 Mastra 请参见[Pydantic AI 与 Mastra](11-pydantic-ai-and-mastra.md)；关于 Haystack 3 和 Agno 3 请参见[框架选型指南](08-framework-selection-guide.md)。

---

## 托管智能体运行时（Managed Agent Runtimes） <a id="managed-agent-runtimes"></a>

在智能体循环的“自建还是租用（Build-versus-Rent）”光谱上，如今存在三个停靠点：使用原始模型 API 时，由你自行编写循环；使用进程内 SDK 时，循环运行在你自己的服务进程中；而使用托管运行时（Managed Runtime）时，循环本身、其状态以及沙箱环境通常都运行在厂商侧。

```mermaid
flowchart LR
    A["原始模型 API<br/>由你自行编写循环"] --> B["进程内 SDK<br/>Agents SDK、Claude Agent SDK、ADK"]
    B --> C["托管运行时<br/>Agents API、Claude Managed Agents"]
    A -.-> D["控制力最强，代码量最多"]
    C -.-> E["代码量最少；厂商托管状态；<br/>数据驻留与 ZDR 由厂商决定"]
```

| 运行时 | 当前状态 | 托管交出的控制权 | 计费方式 | 需核查的限制条件 |
|---|---|---|---|---|
| **Claude Managed Agents** | Beta（请求头 `managed-agents-2026-04-01`），支持 Claude API、AWS 上的 Claude Platform，以及自 10 月 22 日起支持 Google Cloud 上的 Claude | 会话；Anthropic 托管或自托管沙箱；记忆存储；Cron 定时部署（6 月 9 日）；服务端评估的 `auto` 权限策略（9 月 10 日）；通过 `ant apply` 与提交到仓库的 `claude-lock.json` 实现智能体即代码（ant CLI 1.30.0，9 月 3 日） | Token 费用 + 每小时运行时间 \$0.08/会话小时（空闲不计费）；硬性会话预算触发 `budget_reached` 停止（8 月 7 日）；无 Batch 折扣 | 仅支持 Claude 系列模型 |
| **OpenAI Agents API** | 2026 年 9 月 10 日起开启公测 | Codex 运行框架：持久化会话、压缩、故障恢复、子智能体（`max_concurrent_subagents` 默认为 6）；OpenAI 托管或自托管沙箱；托管浏览器 Computer Use（9 月 29 日） | 无额外 API 费用；按模型、工具和容器费率计费（1/4/16 GB 沙箱每 20 分钟会话分别为 \$0.03、\$0.12 或 \$0.48）；自 10 月 9 日起，托管沙箱计算仅在活跃轮次（Active Turns）期间计费 | 公测期间仅限美国数据驻留（US data residency），且不提供零数据保留（ZDR） |
| **Bedrock Managed Agents**（由 OpenAI 驱动） | 2026 年 9 月 29 日起开启公开预览 | 运行在 AWS 内部的定制版 Agents API，支持按智能体分配独立 IAM 角色、CloudTrail 审计日志以及重大操作前审批 | 预览期间无额外费用 | 仅限 us-east-1、us-east-2 和 us-west-2 区域 |
| **Bedrock AgentCore 托管运行框架** | 自 2026 年 6 月 17 日起在所有商业 AgentCore 区域 GA；AgentCore CLI 1.0（`@aws/agentcore` 1.0.0）于 10 月 28 日 GA | 编排循环、工具执行、上下文管理与持久化状态，支持任意模型并在会话中途切换模型提供商 | 按 AgentCore 费率计费（此处不展开） | 可导出为基于 Strands 的代码（Claude Agent SDK 导出“即将推出”）；提供 `agentcore migrate` 用于迁移现有项目 |
| **Foundry Agent Service** | Routines 功能于 2026 年 9 月 24 日 GA | 支持周期性、定时器和事件触发器的托管智能体 | 按 Azure 实际用量计费 | 网络出站（Egress）控制仍处于预览阶段 |

托管运行时在 Token 计费之上引入了**第二套计费表**（会话时长或沙箱时长），因此单任务成本模型必须将运行时长与空闲行为纳入考量。目前各家的计费口径正逐步向“活跃时间”收敛：Claude 仅按运行的会话小时计费，而 OpenAI 自 10 月 9 日起也改为仅在活跃轮次期间对托管沙箱计算计费，因此智能体在等待人工审批而挂起时，在这两家平台上都不会再白白消耗沙箱时长。此外，托管运行时也带来了风险集中：OpenAI 在 9 月 29 日发生的一次故障同时导致 Agents API、Responses、ChatGPT 和 Codex 服务降级长达约 5 小时 20 分钟，因此容灾降级方案必须跨厂商设计，而不能仅限于跨模型切换。

在“自己运行循环”和“租用整个循环”之间还存在一个中间选项：**为自己的循环提供托管运行环境**。AWS 的 AgentCore Runtime V2（2026 年 9 月 18 日发布，通过 `platformVersion V2` 启用）会从已初始化智能体的快照中恢复每一个新实例；据 AWS 报告，其 P75 冷启动时间约为 2 秒，而初代运行时约为 5.4 至 30 秒，尽管单价更高，但消耗的 GB-小时数大幅减少（厂商报告数据）。你自己的框架、你自己的循环，运行在云厂商的服务器上。

---

## 蜂群模式与点对点通信（Swarms and P2P） <a id="swarms-and-p2p"></a>

两大框架（以及更广泛的 SDK 生态）都已采纳了**蜂群模式（Swarm Patterns）**。
- **移交（The Handoff）**：无需中央监督者，智能体直接将对话“移交”给最相关的专家智能体。MAF 将移交实现为一个网状拓扑（Mesh），为每个智能体注入移交工具；OpenAI Agents SDK 也通过其移交原语实现了相同机制。
- **示例**：“销售智能体（Sales Agent）”发现用户提出了一个技术问题，于是将该对话线程移交给“技术支持智能体（Support Agent）”。
- **潜在陷阱**：移交本质上是一次工具调用，因此接收方智能体只能继承框架选择转发的那部分上下文。例如，MAF 会转发用户消息和智能体消息，但会过滤掉工具调用及其结果，因此切勿想当然地认为下一个智能体能看到上一个智能体的工具输出。

---

## 框架对比矩阵 <a id="framework-comparison-matrix"></a>

| 特性 | CrewAI | MS Agent Framework | LangGraph | Claude Agent SDK | OpenAI Agents SDK | Google ADK |
|---|---|---|---|---|---|---|
| **当前版本** | 1.15.35 (11 月 3 日) | py 1.24.0, .NET 1.27.0 (10 月 30 日) | 1.2.20 (11 月 5 日) | py 0.2.178 (11 月 4 日), TS 0.3.318 (11 月 3 日) | py 0.24.0 (10 月 15 日), JS 0.21.0 (10 月 20 日) | py 2.13.0 (10 月 23 日), TS 2.4.0 (10 月 28 日), Go 2.7.1 (11 月 4 日), Java 1.14.0 (11 月 2 日) |
| **核心抽象** | Task / Process / Flow | Workflow / Agent | State / Graph | Agent loop + subagents | Handoff / Agent | Agent + graph workflow |
| **架构形态** | 声明式 + 状态机 | 图工作流 | 有环状态图 | 层级树 | 蜂群移交 | 有向图 |
| **易用性** | 高 | 中 | 低 | 中 | 高 | 中 |
| **控制粒度** | 低-中 | 中-高 | 高 | 中 | 低-中 | 中-高 |
| **持久化状态** | 检查点机制（1.14+） | 工作流检查点 | 检查点、时间旅行调试 | 会话恢复与分支派生 | 会话、可序列化运行状态 | 会话、图暂停/恢复（2.0） |
| **最适用场景** | 业务流程自动化 | 企业级 .NET/Python 应用 | 复杂编排 | 编程/工具调用型智能体 | 快速构建多智能体 | Google Cloud AI |
| **多语言支持** | Python | .NET + Python（Go 预览） | Python + TS | Python + TS | Python + TS | Python, TS, Go, Java |
| **MCP 支持** | 支持 | 支持 | 支持（自 1.4.0 起内置于 `langchain` 核心） | 原生支持 | 支持（MCP SDK v1 与 v2） | 支持 |
| **A2A 支持** | 支持（1.13+） | 支持 | 通过工具集成 | 否（无直接支持） | 否（无直接支持） | 原生支持 |

---

## 面试题 <a id="interview-questions"></a>

### 问：什么时候你会选择 CrewAI 而不是 LangGraph？

**高分回答：**
这本质上是**开发速度与控制精度（Speed vs. Precision）**之间的权衡，只不过两者间的差距已比一年前缩小了许多。当我需要快速拉起一支智能体团队来跑标准流程（例如内容生成或数据分析）时，我会选择 **CrewAI**：它的角色与任务抽象以及 Flows 能用很少的代码快速落地，而且从 1.14 起它支持了状态检查点，从 1.15 起支持了声明式加载 Flows。当我需要对每一次状态转换进行**细粒度控制（Granular Control）**、支持从任意检查点分支的时间旅行调试、实现多轮人机协同中断，或者编写无法套入“角色扮演团队”隐喻的复杂错误恢复逻辑时，我会切换到 **LangGraph**。谈到技术选型与采纳度时，我会引用正确的指标：CrewAI 的 GitHub Star 数更高（2026 年 11 月约为 60.4K 对比 44.3K），但 LangGraph 的 PyPI 月下载量大约是前者的 18 倍（4480 万次对比 240 万次），因此真正有更多团队在生产中重度依赖的是 LangGraph。

### 问：微软将 AutoGen 转为维护模式并主推 Agent Framework，这对现有的 AutoGen 部署有何影响？

**高分回答：**
现有部署仍能继续运行，但 AutoGen 现已交由社区维护且不再新增特性，`autogen-agentchat` 的最终版本停留在 2025 年 9 月的 0.7.5。这使它不仅是一个功能迭代问题，更是一个安全补丁问题：我绝不希望一个长期持有凭证和工具访问权限的框架处于无人维护的状态。MAF 已于 2026 年 4 月 2 日发布带长期支持的 GA 版本，微软也提供了官方迁移指南：AutoGen 的 `AssistantAgent` 对应 MAF 的 `Agent`，`GroupChat` 对应其工作流编排器，同时 Semantic Kernel 的企业级能力（会话管理、遥测、过滤器）也已原生集成进来。在迁移策略上，我会先搭建一套评测框架（Eval Harness），对比迁移前后的任务成功率与工具调用轨迹，并优先从拥有最高权限的智能体开始逐步迁移。

### 问：如何防止智能体之间陷入不停对话却无法解决任务的“死循环（Infinite Loops）”？

**高分回答：**
我们会结合使用**终止条件（Termination Conditions）**和**最大对话轮次（Max Conversational Turns）**。同时还会引入一个“审查智能体（Critic Agent）”，它的唯一职责就是检测对话是否停滞不前。一旦 Critic 检测到循环停滞，就会触发用户代理（User Proxy）进行人工介入，或者强制群聊管理器切换到另一条推理路径。此外，我们还会监控 **Token 消耗速率（Token Velocity）**：如果一对智能体在 2 分钟内消耗了 10 万个 Token 却毫无进展，系统会自动终止该会话。如今主流平台也已将预算上限作为一等公民控制项：Claude Managed Agents 的会话预算会在超限时以 `budget_reached` 停止会话；Claude Agent SDK 接收 `max_budget_usd` 参数；MAF 的移交自主模式支持单智能体轮次限制；而 LangGraph 则具备递归深度限制与检查点机制，使得被强行终止的循环可以被事后排查并恢复执行，而非直接丢失状态。

### 问：在什么情况下，你会把智能体循环交给 OpenAI Agents API 或 Claude Managed Agents 这样的托管运行时？

**高分回答：**
当我自己构建那些难点基础设施（持久化会话、上下文压缩、崩溃恢复、沙箱生命周期管理、单次调用权限评估）的研发与运维成本高于厂商锁定（Lock-in）成本，并且该运行时的数据合规条款符合业务工作负载要求时。第二个条件往往具有决定性作用：OpenAI Agents API 公测期间仅支持美国数据驻留且不提供零数据保留（ZDR），这无论其功能多强，都会将其直接排除在许多受监管业务之外；而且目前三大托管运行时仍处于 Beta 或 Preview 阶段，因此我会将它们的 API 契约和定价视为临时性的。同时，我还会把第二套计费表（Token 之外的会话小时数或活跃沙箱时长）和故障爆炸半径纳入建模，因为一次厂商宕机如今会同时拖垮模型、运行框架和沙箱。我通常采用的架构形态是：保留一个由我方掌控的厂商中立编排器，将托管运行时作为抽象接口背后的叶子智能体（Leaf Agents）来调用，并将智能体定义作为代码保存在代码仓库中（`ant apply` 配合提交锁文件就是很正确的做法），从而确保运行时随时可替换。

---

## 参考资料 <a id="references"></a>
- CrewAI. 更新日志与发行版（1.14.0, 1.15.x）：https://github.com/crewAIInc/crewAI/releases
- Microsoft. 《Agent Framework 概览》（2026）：https://learn.microsoft.com/en-us/agent-framework/overview/
- Microsoft. 《Microsoft Agent Framework 1.0 版本发布》（2026 年 4 月）：https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-version-1-0/
- Microsoft Learn. 《AutoGen 至 Microsoft Agent Framework 迁移指南》：https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/
- Anthropic. 《Claude Agent SDK》（2026）：https://code.claude.com/docs/en/agent-sdk/python
- OpenAI. 《Agents SDK》发行版：https://github.com/openai/openai-agents-python/releases
- OpenAI. 《Agents API 概览》（公测，2026 年 9 月）：https://developers.openai.com/api/docs/guides/agents-api/overview
- OpenAI. 弃用公告（Agent Builder、Evals、Reusable Prompts）：https://developers.openai.com/api/docs/deprecations
- [OpenAI. 《推出 AgentKit》（2025）](https://openai.com/index/introducing-agentkit/)
- [OpenAI. 《Apps SDK》（2025）](https://developers.openai.com/apps-sdk)
- Google. 《Agent Development Kit》（2026）：https://google.github.io/adk-docs
- OpenAI. Swarm（教学性质的多智能体仓库，现已被 Agents SDK 取代）：https://github.com/openai/swarm

---

*下一章：[框架选型指南](08-framework-selection-guide.md)*
