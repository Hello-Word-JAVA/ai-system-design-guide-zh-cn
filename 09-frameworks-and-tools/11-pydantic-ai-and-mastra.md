# Pydantic AI 与 Mastra：强类型智能体框架（2026）

关于智能体框架的争论已经不再局限于“选 LangGraph 还是 LlamaIndex”。对于那些将类型安全（Type Safety）置于生态广度之上的团队而言，两个后起之秀如今已在生产环境中占据了可观的份额：Python 生态中的 **Pydantic AI**（截至 2026 年 11 月 1 日的 30 天内 PyPI 下载量约 540 万次）和 TypeScript 生态中的 **Mastra**（2026 年 10 月 `@mastra/core` 的 npm 下载量约 820 万次）。两者都摒弃了早期框架所接受的“字符串进、字符串出”的粗糙接口，并且都坚信：一个全链路强类型的智能体，比一个设计巧妙但缺乏类型约束的智能体更易于测试、评测和运维。

## 目录

- [这些框架是什么](#what-these-frameworks-are)
- [Pydantic AI：Python 中的强类型智能体](#pydantic-ai-typed-agents-in-python)
- [Mastra：TypeScript 优先的智能体框架](#mastra-typescript-first-agents)
- [与 LangGraph 的对比](#comparison-with-langgraph)
- [如何选择框架](#choosing-a-framework)
- [生产参考](#production-references)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 这些框架是什么 <a id="what-these-frameworks-are"></a>

Pydantic AI 与 Mastra 都源自开发者对框架锁定和无类型提示词拼接的不满。它们聚焦于同一组核心理念：

- 智能体循环（Agent Loop）**由代码定义**，而非 YAML / JSON 图配置。
- 工具调用、结构化输出（Structured Outputs）以及人机协同（Human-in-the-Loop, HITL）检查点全部在**函数签名层面进行强类型约束**。
- 模型提供商的可移植性是硬性要求：只需修改一行代码即可在 Anthropic、OpenAI 和 Google 之间切换。
- 评测（Evals）、链路追踪（Tracing）和部署是一等公民，而非事后拼凑的附加功能。

两者的差异主要源于技术栈形态：一个面向已经使用 Pydantic 做 HTTP 参数校验的 Python 服务；另一个面向追求 Vercel 风格开发体验（DX）的 Next.js / Node 团队。

---

## Pydantic AI：Python 中的强类型智能体 <a id="pydantic-ai-typed-agents-in-python"></a>

### 当前状态

[Pydantic AI](https://ai.pydantic.dev/) 于 2025 年 9 月发布 v1.0，并在经历了七个 Beta 版本（v2 Beta 从 v1.100.0 分支演进）后，于 **2026 年 6 月 23 日发布 v2.0.0 稳定版**；到 **2026 年 11 月 4 日已迭代至 2.66.0**，同时 1.x 分支仍在继续发布补丁版本（同日发布 1.107.10）（参见 [PyPI 发布历史](https://pypi.org/project/pydantic-ai/#history)）。请将 2.66.0 / 1.107.10 视为最低安全基线：它们修复了两个高危安全公告——GHSA-m5vj-8mcw-82qx（`web_fetch_tool` 的本地回退逻辑会在应用内容长度限制前先在事件循环上对 JSON 重新缩进，导致下载限制内的嵌套文档可能膨胀数百倍并阻塞事件循环）和 GHSA-mfx5-pc32-32m8（Pydantic AI Harness 密钥脱敏中的 `private_key` 正则模式存在指数级回溯；已在 `pydantic-ai-harness` 0.66.0 中修复）——以及多个中危问题，包括遗漏腾讯云 169.254.0.23 地址的 SSRF 云元数据黑名单。同日披露的另一项安全公告 GHSA-mgmv-r532-pg36（已在 2.60.0 中修复）允许 MCP 服务器 URL 路径中的凭据通过 MCP Apps 事件泄露给聊天前端，因此务必将 MCP 凭据放在请求头（Headers）中，切勿放在 URL 里。进程内的抓取与脱敏辅助工具与任何其他工具一样属于攻击面。次要版本每周会发布数次且可能改变默认行为：例如 2.62.0（10 月 27 日）默认会为托管 MCP 能力（Capabilities）的工具名称加上服务前缀（可通过 `tool_prefix` 配置），这会破坏基于旧工具名配置的白名单和评测集。该库由 Pydantic 原班团队开发，该团队同时运营着 [Pydantic Logfire](https://pydantic.dev/logfire)。项目基于 MIT 协议开源。

V2 采用**框架底座优先（Harness-first）**的设计：*能力（Capability）*是一个可组合的单元，它将工具、生命周期钩子、指令和模型设置打包在一起，而官方一等扩展库 Pydantic AI Harness 提供了更多此类能力，包括用于保存和恢复的 `StepPersistence`。从 1.x 升级时需要检查的破坏性变更与行为变化包括：

- `openai:` 模型前缀字符串现在默认使用 **Responses API**；如需继续使用 Chat Completions，请改用 `openai-chat:`。
- `end_strategy` 默认为 `'graceful'`，且基础安装包的默认捆绑提供商扩展（extras）有所精简。
- `builtin_tools` 重命名为 `native_tools`，`grok:` 前缀变更为 `xai:`。
- 移除了 Outlines 集成和 FastMCP 向后兼容垫片，取消了独立的 `vertexai` extra（Vertex AI 现通过 `google` extra 提供），A2A 支持已向上游迁移至 `fasta2a` 包。
- 默认遥测埋点（Instrumentation）升级至 v5，使用 `gen_ai.aggregated_usage` 属性，因此基于旧属性名构建的监控看板需要同步更新。

核心接口能力：

- 按输出类型和强类型工具列表参数化的 `Agent` 类。
- 覆盖 Anthropic、OpenAI、Google、xAI、Mistral、Groq、Cohere、Ollama 以及任何兼容 OpenAI 接口端点的提供商适配器。
- 原生 OpenTelemetry 链路追踪，支持导出至 Logfire 或任何 OTLP 收集器。
- `pydantic_evals`，用于声明式构建包含 LLM-as-a-Judge 和代码判分器（Code-graded Scorers）的评测套件。
- 当简单的 `Agent` 循环不足以应对需求时，提供用于构建显式状态机的 `Graph` API。

### 团队选择它的原因

```python
from dataclasses import dataclass
from pydantic import BaseModel, Field
from pydantic_ai import Agent, RunContext

class RefundDecision(BaseModel):
    approved: bool
    amount_cents: int = Field(ge=0)
    reason: str

@dataclass
class Deps:
    orders: OrdersRepo  # 你的数据访问层

agent = Agent(
    "anthropic:claude-sonnet-5-5",
    deps_type=Deps,
    output_type=RefundDecision,
    instructions="You are a refund analyst. Approve only if policy allows.",
)

@agent.tool
async def lookup_order(ctx: RunContext[Deps], order_id: str) -> dict:
    """Look up an order by id."""
    return await ctx.deps.orders.get(order_id)

result = await agent.run("Refund order 1234", deps=Deps(orders=db))
assert isinstance(result.output, RefundDecision)
```

三个特性使其在生产环境中极具吸引力：

1. **返回类型强制保证。** `result.output` 要么是合法的 `RefundDecision` 实例，要么调用直接失败，不存在静默的字符串格式漂移。
2. **工具是函数，而非字典。** Schema 在注册时直接从 Python 函数签名和文档字符串（docstring）生成，因此不可能意外出现面向 LLM 的 Schema 与实际实现不一致的情况。
3. **显式的依赖注入（Dependency Injection）。** `ctx.deps` 是一个强类型容器，使得智能体极易通过 Mock 对象进行单元测试。

[Pydantic AI 评测文档](https://ai.pydantic.dev/evals/)展示了一个典型闭环：生产环境 Schema 所使用的同一个 Pydantic 模型，同时被用作 LLM 的输出类型以及评测判分器的 `expected_output`。

**最新模型上的结构化输出**：Claude Fable 5.1、Opus 5.5 和 Sonnet 5.5 拒绝强制工具选择（Forced Tool Choice），而 GPT-6 Astra 需要使用 Responses API 才能调用工具。任何基于强制工具调用构建的框架输出模式都必须做出适配，因此在升级模型后，务必检查你当前使用的版本采用了哪种输出模式。Pydantic AI 2.52.0 为这些 Claude 模型标记了 `supports_forced_tool_choice=False`：对于输出工具（如上例所示）推断出的强制选择会回退为 `auto`，而显式传入 `tool_choice='required'` 则会抛出 `UserError`。Pydantic AI 的 `NativeOutput` 标记则会请求提供商原生的 JSON-Schema 输出模式，而非通过工具调用来实现。

### 适合选择 Pydantic AI 的场景

- 服务基于 **Python** 构建，且已经使用 Pydantic 进行 HTTP 参数校验（FastAPI 是最典型的场景）。
- 你希望实现端到端的**严格 Schema 约束**：贯通 HTTP 边界、LLM 工具调用、LLM 输出和数据库行。
- 你希望无需自行编写适配层即可获得**模型提供商可移植性**。
- 你乐于用命令式（Imperative）Python 代码编写智能体循环，而不是声明式地定义图结构。

### 不适合的场景

- 你需要用**声明式图（Declarative Graph）**来实现带有主管模式（Supervisor Patterns）的多智能体协作。虽然它提供了 `Graph` API，但比 LangGraph 要简陋得多。（对于长周期运行的单智能体，v2 的 `StepPersistence` 缩小了这一差距。）
- 你需要具备“从任意节点分支回溯”语义的**时间旅行调试（Time-Travel Debugging）**。
- 你高度依赖 LangChain 庞大的集成生态（向量数据库、文档加载器等）。

---

## Mastra：TypeScript 优先的智能体框架 <a id="mastra-typescript-first-agents"></a>

### 当前状态

[Mastra](https://mastra.ai/) 由 Gatsby 原班团队创立（毕业于 YC W25），于 2025 年 10 月 8 日宣布获得来自 Y Combinator、Paul Graham、Gradient 以及 120 多位投资人的 **1300 万美元种子轮融资**（[Mastra 官方公告](https://mastra.ai/blog/seed-round)），并于 **2026 年 1 月 20 日发布 v1.0**。截至 **2026 年 10 月 30 日，`@mastra/core` 已迭代至 1.81.0**，拥有约 **2.93 万 GitHub Stars**，并在 2026 年 10 月取得了约 **820 万次 npm 下载量**（[mastra-ai/mastra](https://github.com/mastra-ai/mastra)）。

**开源协议**：Mastra 于 2025 年 7 月 9 日从 Elastic License v2 迁移至 **Apache 2.0**。`ee/` 目录之外的所有代码均采用 Apache 2.0 协议；`ee/` 目录下的代码则受源码可见（Source-available）的 Mastra Enterprise Edition License 约束。在将 Mastra 嵌入商业产品前，请检查你所引入的包路径。

核心接口能力：

- `Agent`、`Workflow` 和 `Tool` 原语，全部使用具有完整类型推断的 TypeScript 定义。
- 内置**本地开发服务器**（`mastra dev`），配备演练场（Playground）UI、评测运行器和链路追踪查看器。
- 与 Vercel **AI SDK** 深度集成，用于流式输出、多步工具调用和模型提供商切换。
- 开箱即用的记忆（Memory）与 RAG 支持，内置 `libsql` / `pgvector` 适配器。
- 一键部署至 **Mastra Cloud**、Vercel、Cloudflare Workers 或标准 Node 服务器。

### 团队选择它的原因

```typescript
import { Agent } from "@mastra/core/agent";
import { createTool } from "@mastra/core/tools";
import { anthropic } from "@ai-sdk/anthropic";
import { z } from "zod";

const lookupOrder = createTool({
  id: "lookup-order",
  description: "Look up an order by id",
  inputSchema: z.object({ orderId: z.string() }),
  outputSchema: z.object({ status: z.string(), totalCents: z.number() }),
  execute: async ({ orderId }) => ordersDb.get(orderId),
});

export const refundAgent = new Agent({
  name: "refund-agent",
  model: anthropic("claude-sonnet-5-5"),
  instructions: "You are a refund analyst. Approve only if policy allows.",
  tools: { lookupOrder },
});
```

三个特性使其备受青睐：

1. **端到端类型推断。** Zod Schema 同时驱动工具的运行时校验、面向 LLM 的 JSON Schema，以及 `execute` 函数所接收输入参数的 TypeScript 类型——真正做到单一数据源（Single Source of Truth）。（注意：Mastra 1.x 将校验后的输入作为第一个参数传入；而 0.x 版本的教程则是解构 `{ context }`，这是复制粘贴代码时常见的踩坑点。）
2. **`mastra dev` 是杀手级特性。** 它可以启动一个本地 UI，让你无需编写前端页面即可调用任意智能体、回放任意执行轨迹、运行任意评测以及检查任意工具的输入/输出。
3. **一等工作流（First-class Workflows）。** `createWorkflow` 用于定义一个由步骤（每个步骤可以是 Mastra 工具或智能体）组成的强类型有向图，原生支持分支跳转、挂起/恢复（Suspend / Resume）以及人机协同（HITL），且全程受类型检查保护。

这篇 [Generative.inc Mastra 指南](https://generative.inc/blog/mastra-typescript-agent-framework)详细介绍了当团队的技术栈本身已经是 TypeScript 时，如何用 Mastra 完全替代 Python 编排层。

### 适合选择 Mastra 的场景

- 团队以 **TypeScript 为先**，应用的其余部分基于 Next.js / Node / Bun / Cloudflare Workers 构建。
- 你追求 **Vercel 风格的开发体验（DX）**：单一 CLI、本地演练场、开箱即用的规范化部署。
- 流式 UI 体验至关重要，你希望依托 AI SDK 的 `useChat` 和 `streamText` 原语快速开发。
- 你需要默认内置人工审批步骤的**可挂起/恢复工作流**。

### 不适合的场景

- 你需要**庞大的预置智能体库**或现成的社区集成。与 LangChain 相比，它的生态规模仍然较小。
- 你的团队以及大部分 AI 工具链都在 **Python** 中。通过 HTTP 层跨语言桥接 TS 与 Python 服务虽然可行，但会引入额外的网络延迟。
- 你需要**学术研究级**的定制化推理行为（如自定义解码策略等）——这种场景请留在 Python 生态。

---

## 与 LangGraph 的对比 <a id="comparison-with-langgraph"></a>

| 对比维度 | Pydantic AI 2.x | Mastra 1.x | LangGraph 1.x |
|---|---|---|---|
| 编程语言 | Python | TypeScript | Python 与 TypeScript |
| 开源协议 | MIT | Apache 2.0（`ee/` 目录为源码可见协议） | MIT |
| 核心抽象单元 | 带 `output_type`、由能力（Capabilities）组合而成的强类型 `Agent` | 强类型 `Agent` 与 `Workflow` | 基于强类型状态（State）的节点图（Graph） |
| Schema 来源 | Pydantic v2 | Zod | JSON Schema（支持 Pydantic、Zod、Valibot、ArkType） |
| 提供商中立性 | 内置适配器 | 通过 Vercel AI SDK | 通过 LangChain 合作伙伴包 |
| 多智能体协作 | 手动编排或 `Graph` API | `Workflow` + 智能体即工具（Agent-as-tool） | `create_supervisor`、Swarm、自定义图 |
| 状态持久化 | `pydantic_graph` 检查点；Harness `StepPersistence`（v2） | 工作流快照 + 存储适配器 | 一等检查点存储（Postgres、Redis、SQLite、内存） |
| 时间旅行调试 | 不支持 | 在本地演练场中回放 | 支持，可从任意检查点分支回溯 |
| 评测框架 | `pydantic_evals` | Mastra Evals（内置） | LangSmith 或外部工具 |
| 链路追踪 | OTLP / Logfire | OTLP / Mastra Cloud | LangSmith 或 OTLP |
| 生态耦合度 | 不耦合 LangChain | 不耦合 LangChain | 与 LangChain 生态紧密耦合 |
| 生态规模 | 较小但处于增长中 | 较小但处于增长中 | 庞大（丰富的 LangChain 集成） |

```mermaid
flowchart TD
    A["选择智能体框架"] --> B{"主要语言是什么？"}
    B -->|Python| C{"是否需要带时间旅行调试的复杂多智能体图？"}
    B -->|TypeScript| D{"是否需要托管式开发演练场和 Vercel 风格部署？"}
    B -->|混合语言| E["将智能体代码保留在单一语言中，通过 HTTP/MCP 暴露给另一端"]

    C -->|是| F["LangGraph"]
    C -->|"否，强类型的单智能体"| G["Pydantic AI"]
    C -->|是且需要 LangChain 集成| F

    D -->|是| H["Mastra"]
    D -->|"否，追求无框架约束的最大提供商中立性"| I["直接使用 Vercel AI SDK"]
    D -->|还需要与 Python 端保持一致| J["LangGraph TS"]

    G --> K["接口面最小，与 FastAPI 无缝契合"]
    H --> L["mastra dev 演练场、工作流、部署适配器"]
    F --> M["成熟的检查点、主管模式、庞大的生态体系"]
```

---

## 如何选择框架 <a id="choosing-a-framework"></a>

按权重排序的三个决策驱动因素：

1. **现有服务的编程语言。** Python 服务选 Pydantic AI 或 LangGraph（Python）；TypeScript 服务选 Mastra 或 LangGraph TS。跨语言边界调用几乎总是比选对同语言阵营更糟糕的权衡。
2. **系统复杂度的形态。** 如果你的智能体本质上是“LLM + 几个工具 + 严格的输出类型”，Pydantic AI 或 Mastra 不仅完全够用，而且运维成本更低。如果你拥有大量需要分支跳转、重试和人工审批的协作智能体，LangGraph 的图状态机 + 检查点模型则更具优势。
3. **生态耦合度。** 选择 LangGraph 可以换取现成的 LangChain 集成、LangSmith 评测以及整套周边能力；选择 Pydantic AI 和 Mastra 则换取更纯粹的类型保证和更轻快的冷启动路径，但你需要自己对接各类外部集成。

一个实用的经验法则：**如果设计文档中篇幅最长的是工具列表，就选 Pydantic AI 或 Mastra；如果篇幅最长的是状态机，就选 LangGraph。**

---

## 生产参考 <a id="production-references"></a>

截至 2026 年 11 月初的社区采用信号与公开案例：

- **Pydantic AI**
  - 截至 2026 年 11 月 1 日的 30 天内 PyPI 下载量约 540 万次，大致与 DSPy 持平，约为 CrewAI 的两倍（下载量会受 CI 流水线和传递依赖安装的影响而偏高，请将其视为相对信号）。
  - 最常见的落地路径是 FastAPI 技术团队，因为同一个 Pydantic 模型可以同时服务于 HTTP 接口边界和 LLM 输出类型。
- **Mastra**
  - 2026 年 10 月 `@mastra/core` 的 npm 下载量约 820 万次，目前已超过 `@openai/agents`（750 万次），但仍远低于其底层所依赖的 Vercel AI SDK 本身（`ai`，1.154 亿次）。
- **LangGraph**（作为参照）
  - [LinkedIn 的 SQL Bot](https://www.linkedin.com/blog/engineering/ai/practical-text-to-sql-for-data-analytics)、[Uber 的编码助手](https://www.uber.com/en-IN/blog/genie-uber-genai-on-call-copilot/)、[Klarna](https://www.klarna.com/)、[Elastic](https://www.elastic.co/) AI Assistant、[Replit](https://replit.com/)，以及 [LangChain 客户案例页](https://www.langchain.com/built-with-langgraph)上的数十家其他企业。

---

## 面试题 <a id="interview-questions"></a>

### Q：对于一个 Python 服务，什么时候你会选择 Pydantic AI 而不是 LangGraph？

**高质量回答：**
当智能体本质上是一个带有强类型输出和若干工具的单一 LLM，且服务的其余部分已经采用 Pydantic 体系（例如 FastAPI、SQLModel 等）时，我会选择 Pydantic AI。最大的收益在于：同一个 Pydantic 模型同时定义了 HTTP 响应、LLM 输出以及评测判分器的预期结构，从而彻底消除了模式漂移（Schema Drift）。而当我需要一个带有基于检查点的时间旅行调试、主管模式（Supervisor Patterns）或高度依赖 LangChain 集成生态的真正多智能体图时，LangGraph 较重的接口开销才物有所值。我用来做决策的核心问题是：架构设计中最复杂的部分究竟是“工具列表”还是“状态机”？如果是工具列表，选 Pydantic AI；如果是状态机，选 LangGraph。

### Q：Mastra 是 Vercel AI SDK 的替代品吗？

**高质量回答：**
不是，尽管两者现在的重叠度有所增加。Mastra 在底层的模型提供商调用和流式传输上正是构建在 Vercel AI SDK 之上的。AI SDK 本身如今也具备了智能体能力：AI SDK 6 新增了 `ToolLoopAgent` 和工具审批机制，而 AI SDK 7（2026 年 6 月 25 日）新增了能在服务重启、重新部署和延迟审批期间存活的持久化 `WorkflowAgent`，以及用于在统一 API 后运行 Claude Code 或 Codex 的实验性 `HarnessAgent`。在此基础上，Mastra 额外补充了**记忆（Memory）**、**RAG**、**评测（Evals）**、支持挂起/恢复的强类型 **工作流（Workflows）**，以及 **`mastra dev` 本地演练场**。如果你只需要在 Next.js 应用中跑一个持久化的工具调用循环，单靠 AI SDK 现在就已经足够了；但如果你想要全套开箱即用的组件和本地演练场，又不想自己从头造轮子，Mastra 就是补齐这些能力的上层框架。

### Q：Pydantic AI 2.0 改变了 `openai:` 模型前缀的含义。为什么资深工程师（Staff Engineer）会关心这样一个单行默认值的变化？

**高质量回答：**
因为我的业务代码一行未改，但底层的传输协议（Wire Protocol）却变了。在 v2 中，`openai:gpt-6.1-sol` 会走 Responses API 而非 Chat Completions（`openai-chat:` 保留了旧路径）。这可能会改变工具调用的序列化格式、推理条目（Reasoning Items）与缓存的行为方式、接口所接受的参数集合，以及链路追踪所记录的数据内容；此外，v2 还将默认遥测埋点切换到了新的 `gen_ai` 属性，可能导致现有的监控看板静默变空。这与 SDK 悄悄更改默认模型属于同一类破坏性变更。应对它的防御策略也是一致的：锁定框架版本号，在每次升级时运行完整的评测套件和链路追踪结构（Trace-shape）检查，并显式设置决定核心行为的配置项，而不是隐式继承默认值。

### Q：“强类型智能体框架（Typed Agent Framework）”在生产环境中究竟能为你带来什么？

**高质量回答：**
主要带来三点收益。第一，**大幅减少脏数据的穿透**。面向 LLM 的 Schema 直接派生自运行时校验所用的同一个 Pydantic / Zod 定义，因此一旦 LLM 幻觉出非法字段，解析阶段就会在任何下游业务代码执行之前将其拦截拒绝。第二，**干净利落的单元测试**。一个强类型工具本质上就是一个带有 Pydantic / Zod 边界的普通函数，因此我可以完全脱离 LLM 在环（LLM in the loop）的情况下对它进行单元测试。第三，**Schema 感知的评测（Schema-aware Evals）**。评测框架可以逐字段比对两个强类型对象，而不是去做脆性的字符串 Diff，从而能够精准捕获诸如某个字段退化为可选（Optional）或枚举类型新增了未预期值之类的细微回归问题。

---

## 参考资料 <a id="references"></a>

- Pydantic AI v2.0.0 发布说明（2026 年 6 月 23 日）：https://github.com/pydantic/pydantic-ai/releases/tag/v2.0.0
- Pydantic AI 官方文档：https://ai.pydantic.dev/
- Pydantic AI 评测文档：https://ai.pydantic.dev/evals/
- Mastra 代码仓库：https://github.com/mastra-ai/mastra
- Mastra 官方博客，协议从 ELv2 变更为 Apache 2.0（2025 年 7 月）：https://mastra.ai/blog/apache-license
- Mastra 官方文档：https://mastra.ai/
- Mastra："Announcing our $13m seed round from YC, pg, Gradient, Amjad, Guillermo, Balaji, and 120+ others"（2025 年 10 月 8 日）：https://mastra.ai/blog/seed-round
- Generative.inc Mastra 指南：https://generative.inc/blog/mastra-typescript-agent-framework
- LangGraph 1.x 文档：https://docs.langchain.com/oss/python/langgraph/
- LangChain "Built with LangGraph" 客户列表：https://www.langchain.com/built-with-langgraph
- Vercel AI SDK：https://ai-sdk.dev/
- Vercel："AI SDK 7"（2026 年 6 月）：https://vercel.com/blog/ai-sdk-7
- AIMultiple "Agentic AI frameworks compared"（2026）：https://research.aimultiple.com/agentic-ai-frameworks/

---

*下一篇：请参阅[框架选型指南](08-framework-selection-guide.md)了解跨框架的选型标准。*
