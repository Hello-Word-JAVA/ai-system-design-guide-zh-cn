# LangChain 深度解析

LangChain 已不再只是一个“提示词库”。它已经演进为一个用于构建生产级 LLM 应用的**模块化生态系统（Modular Ecosystem）**。LangGraph（于 2025 年 10 月正式发布 v1.0，并且现已成为所有 LangChain 智能体的默认运行时）负责有状态编排（Stateful Orchestration）。**LCEL（LangChain Expression Language，LangChain 表达式语言）** 依然是构建可组合链（Chain）的最快方式。

版本快照（附带发布日期，因为这些版本号每月都在迭代）：`langchain` 1.4.9（2026 年 11 月 4 日）、`langchain-core` 1.7.6（2026 年 11 月 5 日；其中 1.7.5 标准化了模型拒绝（Refusal）内容块）、`langgraph` 1.2.20（2026 年 11 月 5 日）。在 JS 侧，则是 `langchain` 1.6.1、`@langchain/core` 1.3.4（11 月 3 日）和 `@langchain/langgraph` 1.7.0（11 月 5 日）。现在就应当规划 Python 版本升级：`langchain` 1.4.8 与 `langchain-core` 1.7.4（11 月 2 日）已发出警告，由于 Python 3.10 已于 2026 年 10 月 1 日结束生命周期，因此 `langchain-core` 1.8.0 与 `langchain` 1.5.0 将停止对 Python 3.10 的支持。

## 目录

- [LangChain 技术栈](#the-langchain-stack)
- [LCEL：使用管道编程](#lcel-programming-with-pipes)
- [标准抽象（Core）](#standard-abstractions)
- [复杂度管理（Community 与 Partner 包对比）](#managing-complexity)
- [LangChain 模块化推进](#langchain-modularity-push)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## LangChain 技术栈 <a id="the-langchain-stack"></a>

该生态系统目前划分为三个清晰的层级：
1. **LangChain Core**：针对 Prompt、输出解析器（Output Parser）和 Runnable 的最小化抽象（极低的依赖开销）。
2. **LangChain Community/Partner**：涵盖 500 多种数据库、模型与工具的集成。
3. **LangGraph**：有状态编排层（将在下一章详细介绍）。

---

## LCEL：使用管道编程 <a id="lcel-programming-with-pipes"></a>

LangChain 表达式语言（LCEL）使用 `|` 运算符来创建执行的**有向无环图（Directed Acyclic Graph, DAG）**。

```python
# 标准 RAG 链
chain = (
    {"context": retriever, "question": RunnablePassthrough()}
    | prompt
    | model.with_structured_output(Schema) 
)
```

**为什么选择 LCEL？**
- **默认异步（Async by Default）**：每条链都支持 `.ainvoke()` 和 `.astream()`。
- **自动并行（Parallelism）**：多个分支会自动并行执行。
- **可观测性（Observability）**：自动与 **LangSmith** 集成，提供完整链路追踪（Full-Trace）的可视化。

---

## 标准抽象 <a id="standard-abstractions"></a>

### 1. Runnables
LangChain 中一切组件的“基类”。Runnables 为 `.invoke`、`.batch` 和 `.stream` 提供了统一接口。

### 2. 工具与工具调用（Tools & Tool-Calling）
LangChain 对 **MCP（Model Context Protocol，模型上下文协议）** 提供一等公民级支持，并且自 `langchain` 1.4.0（2026 年 9 月 3 日）起，它直接内置于核心包中，而不再是独立的适配器。
- `langchain.mcp` 命名空间与 `MCPAdapter` 可将任意 MCP 服务器的工具转换为 LangChain 工具。
- MCP 征询（Elicitation）请求会根据服务器协商的协议时代进行路由（2025 时代的有状态会话对比 2026-07-28 修订版的无状态会话），因此单个智能体可以同时与新旧服务器通信。
- MCP Python SDK 2.0（2026 年 7 月 28 日）将 `FastMCP` 重命名为 `MCPServer`。教程中编写 `from mcp.server.fastmcp import FastMCP` 的代码在全新安装环境下会报错；请固定版本为 `mcp<2` 或进行迁移适配。

### 3. 输出解析器与结构化输出（Output Parsers and Structured Output）
早期系统往往依赖正则表达式，而现代代码普遍使用 `.with_structured_output()`，它正越来越多地直接映射到模型提供商的**原生 JSON Schema 结构化输出**，而不再依赖工具调用。过去那种强制单次工具调用以获取 JSON 的技巧正在被淘汰：
- Claude Fable 5.1、Opus 5.5 和 Sonnet 5.5 在遇到 `any` 或 `tool` 类型的 `tool_choice` 时会直接返回 HTTP 400。`langchain-anthropic` 1.7.3（2026 年 9 月 22 日）针对 Fable 和 Opus 5.5 将 `with_structured_output` 路由至 `method="json_schema"`，而 1.7.5（9 月 29 日）进一步加入了对 Sonnet 5.5 的支持。
- GPT-6 Astra 会拒绝自定义的 `temperature`、`top_p` 和 `logprobs`，且其工具调用要求使用 Responses API。`langchain-openai` 1.6.3（9 月 21 日）处理了这些约束并开放了自动推断的 Responses API 路由。

这一教训并非 LangChain 所独有：任何硬编码采样参数或强制工具调用的封装层，在面对最新一代前沿模型时都会崩溃，因此请在升级模型 ID 之前先升级合作伙伴（Partner）包。

---

## 复杂度管理 <a id="managing-complexity"></a>

> [!TIP]
> **生产最佳实践**：在关键路径上避免使用 `langchain-community`。应优先使用**合作伙伴包（Partner Packages）**（例如 `langchain-openai`、`langchain-pinecone`），以减少依赖地狱（Dependency Hell）并提升稳定性。

---

## LangChain 模块化推进 <a id="langchain-modularity-push"></a>

该生态系统已经完成了从单一的 `langchain` 导入向边界清晰的层级化结构的漫长迁移。这一拆分旨在让团队能够精确选取所需的功能面，而不必拖入 500 多个集成包。

### 已发布的包分层架构

| 包名 | 用途 | 直接依赖 |
|------|------|----------|
| `langchain-core` | Runnables、Prompts、输出解析器、工具抽象 | Pydantic、`tenacity`，几乎无其他依赖 |
| `langchain` | `create_agent`、中间件、参考检索器、MCP 适配器（`langchain.mcp`，自 1.4.0 起） | `langchain-core` |
| `langgraph` | 有状态图编排、检查点（Checkpointing）、时间旅行（Time-Travel） | `langchain-core` |
| `langchain-openai`、`langchain-anthropic`、`langchain-google-vertexai` 等 | 模型提供商合作伙伴包 | `langchain-core` + 对应提供商的 SDK |
| `langchain-community` | 长尾集成（保留可用，但不再推荐用于生产路径） | 极多 |
| `langchain-classic` | 遗留的 v0 链（Chains），仅作迁移保留 | `langchain-core` |

根据 v1 发布说明（[LangChain 博客：Building with LangChain 1.0](https://blog.langchain.com/langchain-1-0/)），`langchain-core` 是唯一提供稳定 API 接口面与向后兼容性保证的包。

### 跨验证库的标准 JSON Schema

对于应用代码而言，最大的单一变化在于：`with_structured_output()`、`bind_tools()` 和 `@tool` 现在可以接受任何兼容 [JSON Schema](https://json-schema.org/) 的对象。这包括：

- **Pydantic v2**（历史默认方案）
- 在 JavaScript / TypeScript LangChain 中直接传入 **[Zod 4](https://zod.dev/v4)** Schema（Zod 4 内置了 JSON Schema 导出功能）
- **[Valibot](https://valibot.dev/)**（函数式、支持 Tree-Shaking 的 TS 验证库）
- **[ArkType](https://arktype.io/)**（将 TypeScript 类型作为运行时 Schema）
- Python 中的普通 `dict` / `TypedDict`
- 手写的 JSON Schema 文档

该特性已记录在 [LangChain v1 结构化输出指南](https://docs.langchain.com/oss/python/langchain/structured-output) 和 [JS 结构化输出指南](https://js.langchain.com/docs/how_to/structured_output) 中。其实际收益是：框架选择不再绑架验证器选择，已经在 HTTP 层统一使用 Valibot 或 ArkType 的团队，可以直接将这些 Schema 复用为 LangChain 的工具定义。

```python
# Python：使用 TypedDict 定义工具 Schema，路径中无需引入 Pydantic
# 针对 Sonnet 5.5 需要 langchain-anthropic >= 1.7.5（强制 tool_choice 会返回 400）
from typing import TypedDict, Annotated
from langchain_anthropic import ChatAnthropic

class CreateInvoice(TypedDict):
    """Create an invoice for a customer."""
    customer_id: Annotated[str, ..., "Stripe customer id"]
    amount_cents: Annotated[int, ..., "Amount in cents, > 0"]

llm = ChatAnthropic(model="claude-sonnet-5-5")
structured = llm.with_structured_output(CreateInvoice)
```

```typescript
// TypeScript：将 Valibot Schema 同时复用于 HTTP 层与工具调用
import * as v from "valibot";
import { ChatAnthropic } from "@langchain/anthropic";
import { toJsonSchema } from "@valibot/to-json-schema";

const CreateInvoice = v.object({
  customer_id: v.pipe(v.string(), v.description("Stripe customer id")),
  amount_cents: v.pipe(v.number(), v.minValue(1)),
});

const llm = new ChatAnthropic({ model: "claude-sonnet-5-5" });
// 截至 1.5.12 版本，@langchain/anthropic 默认采用强制工具调用，这会导致
// Fable 5.1、Opus 5.5 和 Sonnet 5.5 返回 400 错误：需显式请求原生 JSON Schema 输出。
const structured = llm.withStructuredOutput(toJsonSchema(CreateInvoice), {
  method: "jsonSchema",
});
```

### 何时仅使用 `langchain-core` vs. 完整引入 LangChain

```mermaid
flowchart TD
    A["新建 Python 服务"] --> B{"是否需要智能体循环或有状态工作流？"}
    B -->|否，仅单次 LLM 调用| C["langchain-core + 合作伙伴包"]
    B -->|是，但仅为单一图| D["langchain-core + langgraph + 合作伙伴包"]
    B -->|是，且需要预置智能体与检索器| E["langchain-core + langgraph + langchain"]
    C --> F["最小依赖树，最快冷启动"]
    D --> G["类型化状态、检查点存储、持久化智能体"]
    E --> H["便捷辅助工具，更大的暴露面"]
```

推荐选型姿态：

- **库 / SDK 代码**：仅依赖 `langchain-core`。可复用构建块（向量存储、分块器、自定义工具）的开发者绝不应将 `langchain` 或合作伙伴包作为直接依赖引入。[LangChain 集成指南](https://docs.langchain.com/oss/python/integrations/providers) 将此列为 `langchain-community` 贡献者的硬性规定。
- **应用服务**：`langchain-core` + 实际调用的合作伙伴包 + `langgraph`（若包含多步工作流）。除非你显式使用了内置检索器或遗留链，否则请跳过 `langchain`（指代包名本身，而非整个品牌）。
- **Notebook 与原型开发**：出于便捷性考虑，使用 `langchain` 是完全可行的。

版本锁定至关重要。对于新代码，`langchain-core >= 1.0` 是受支持的最低基线。根据 LangChain 的发布策略，LangChain 0.3 与 LangGraph 0.4 将处于维护模式（仅提供安全补丁与关键修复）**直至 2026 年 12 月**，而 1.x 系列在 2.0 发布前将作为长期支持（LTS）版本。如果你的生产环境仍在运行 0.3，请立即排期迁移至 1.x：2026 年 12 月之后，连安全补丁也将停止供应。

### 现有代码迁移说明

- `LLMChain`、`RetrievalQA`、`ConversationalRetrievalChain` 以及 `AgentExecutor` 均位于 `langchain-classic` 中且已冻结。其替代方案是 LCEL 管道，或更常见的 `langgraph` 图（参见 [LangChain v1 迁移指南](https://docs.langchain.com/oss/python/migrate/langchain-v1)）。
- 工具装饰器应从 `langchain_core.tools` 导入，而非 `langchain.tools`。
- 依赖 Pydantic v1 的输出解析器必须进行迁移适配。`langchain-core` v1.0 已移除 v1 兼容垫片（参见[发布说明](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.0.0)）。
- `langchain-core` 1.6.4（2026 年 9 月 21 日）已弃用聊天消息历史记录（Chat Message History）相关类。对话状态应交由 LangGraph 检查点器（Checkpointer）管理。
- `langchain-core` 1.7.0（2026 年 10 月 22 日）与 `@langchain/core` 1.3.0 将工具调用参数的流式传输形式改为 `tool-call-delta` 增量切片，而不再是截至当前的完整参数快照。`.tool_calls` 属性及最终拼装的消息保持不变，但任何在调用中途读取原始流事件（Raw Stream Events）的逻辑——包括自定义流转换器和较旧的 LangGraph SDK 客户端——都必须先行更新；如需暂缓此变更，请锁定版本 `langchain-core<1.7`（或 `@langchain/core<1.3.0`）。
- 此前导入 `langchain-mcp-adapters` 的代码在 1.4+ 版本中可迁移至 `langchain.mcp`；在完成对自身服务器的征询（Elicitation）与鉴权流程测试前，请保持旧适配器版本锁定。

---

## 面试问题 <a id="interview-questions"></a>

### Q：相比传统的 Python“链（Chains）”（函数调用序列），LCEL 的主要优势是什么？

**高分回答：**
LCEL 提供了**自动流式传输与并行化能力**。在传统的 Python 链中，我必须手动编写 `asyncio.gather` 来处理并行步骤，并编写自定义生成器来实现流式输出。LCEL 的 `Runnable` 架构在底层自动处理了这些逻辑。如果我定义一个 `RunnableParallel` 代码块，LangChain 会同时执行其中的分支。更重要的是，LCEL 通过 `RunnableBranch` 提供了**动态路由（Dynamic Routing）**能力，使我们能够轻松构建复杂逻辑，而无需编写深层嵌套的 if/else 语句。

### Q：LangChain 常被批评“过于臃肿”。你如何基于它架构一个精简的生产系统？

**高分回答：**
关键在于**仅导入 Core**。我使用 `langchain-core` 获取基础抽象，并针对具体模型引入对应的**合作伙伴包（Partner Packages）**（例如 `langchain-anthropic`）。我会在生产代码中规避 `langchain-community` 以及实际上已被弃用的传统 `Chain` 类（如 `LLMChain` 或 `RetrievalQA`）。我基于 **Runnable** 原语构建业务逻辑，这既保持了极小的依赖树，也让执行路径保持透明。

### Q：某条结构化抽取链在 Claude Opus 5 上运行正常，但团队将模型 ID 切换为 Opus 5.5 后开始报 HTTP 400 错误。发生了什么，该如何修复？

**高分回答：**
这条链几乎可以肯定是通过**强制工具调用**（`tool_choice` 设为 `tool` 或 `any`）来获取结构化输出的——这在过去两年一直是主流框架的标准做法。Fable 5.1、Opus 5.5 和 Sonnet 5.5 会以 400 错误拒绝强制 `tool_choice`，此外 Opus 5.5 也无法关闭思考（Thinking）模式。最直接的修复方法是升级 `langchain-anthropic`（1.7.3 版本会针对 Fable 和 Opus 5.5 将 `with_structured_output` 重定向至原生 JSON Schema 输出；1.7.5 版本补充支持了 Sonnet 5.5），或者显式调用 `with_structured_output(..., method="json_schema")`。显式写法是更稳妥的工程习惯，因为并非所有集成包都会自动重定向：截至 1.5.12 版本，JS 端的 `@langchain/anthropic` 仍默认使用强制工具调用，因此在该环境下必须手动传入 `method: "jsonSchema"`。更重要的是流程层面的修复：模型 ID 本质上也是一种依赖项，因此切换模型必须经过与升级软件包同等级别的 Eval 门禁，并且应当在变更模型 ID 之前而非之后升级合作伙伴包。同时，我还会全局检索代码库中硬编码的 `temperature` 和 `tool_choice`，因为 GPT-6 Astra 会拒绝自定义采样参数，而在 Anthropic API `2026-10-21` 版本（10 月发布的各大 SDK 主版本的默认值）下，所有 Claude 模型只要传入了 `temperature`、`top_p` 或 `top_k`——哪怕传入的是默认值——都会返回 400 错误。

---

## 参考资料 <a id="references"></a>
- LangChain. `RunnableSequence` 参考文档（使用 `|` 运算符进行 LCEL 组合）：https://reference.langchain.com/python/langchain-core/runnables/base/RunnableSequence
- LangChain.《发布策略》（LangChain 0.3 与 LangGraph 0.4 维护至 2026 年 12 月）：https://docs.langchain.com/oss/python/release-policy
- LangChain. `langchain==1.4.0` 发布说明（MCP 纳入核心包，2026 年 9 月 3 日）：https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.0
- Anthropic.《Claude Sonnet 5.5 新特性》（强制 `tool_choice` 返回 400）：https://platform.claude.com/docs/en/models/sonnet-5-5/whats-new-sonnet-5-5
- LangChain.《LangChain 与 LangGraph 智能体框架达成 v1.0 里程碑》（2025 年 10 月 22 日）：https://www.langchain.com/blog/langchain-langgraph-1dot0

---

*下一篇：[LangGraph 编排](02-langgraph-orchestration.md)*
