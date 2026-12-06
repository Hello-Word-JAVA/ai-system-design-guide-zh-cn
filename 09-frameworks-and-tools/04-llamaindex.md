# LlamaIndex

如果说 LangChain 专注于“编排（Orchestration）”，那么 **LlamaIndex** 则是**以数据为中心的 AI（Data-Centric AI）**领域的大师。它已从一个 RAG 库演进为面向 **Workflows** 和**智能体数据操纵（Agentic Data Manipulation）**的框架，而其背后的公司此后已将商业重心收窄至文档解析与提取（参见[战略信号](#strategic-signal-the-company-is-betting-on-parsing)）。

## 目录

- [数据框架理念](#the-data-framework-philosophy)
- [LlamaIndex Workflows](#llamaindex-workflows)
- [高级索引：超越向量检索](#advanced-indexing)
- [LlamaCloud 与托管摄取](#llamacloud-and-managed-ingestion)
- [将智能体作为工具](#agents-as-tools)
- [LlamaIndex Workflows：事件驱动的应用框架](#llamaindex-workflows-event-driven-application-framework)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 数据框架理念 <a id="the-data-framework-philosophy"></a>

LlamaIndex 建立在这样一个信念之上：**数据比模型更重要**。
- **节点（The Node）**：每一块数据分片都是一个带有丰富元数据（关系、摘要以及父子链接）的“Node”。
- **检索器（The Retriever）**：LlamaIndex 提供了最多样化的检索器集合（摘要检索、知识图谱检索、树状检索和关键词检索）。

---

## LlamaIndex Workflows <a id="llamaindex-workflows"></a>

2024 年，LlamaIndex 推出了 **Workflows**，作为其对标 LangGraph 的方案。
- **事件驱动架构（Event-Driven Architecture）**：节点之间通过发送 `Events` 进行通信。
- **并发性（Concurrency）**：Workflows 原生支持异步，在处理大规模并行数据方面优于线性链（Linear Chains）。

```python
# 概念性 Workflow 示例
class RAGWorkflow(Workflow):
    @step
    async def ingest(self, ev: StartEvent) -> RetrievalEvent:
        # 自定义逻辑...
        return RetrievalEvent(results=nodes)
```

---

## 高级索引 <a id="advanced-indexing"></a>

1. **属性图（Property Graphs）**：将向量分片链接到图节点，用于 RAG 检索。
2. **上下文感知切分器（Context-Aware Splitters）**：按“语义”而非“Token 数量”对文本进行分组（使用较小的 LLM 寻找最佳切分断点）。
3. **动态路径选择（Dynamic Pathing）**：检索器根据问题的复杂度决定查询*哪一个*索引。

---

## LlamaCloud 与托管摄取 <a id="llamacloud-and-managed-ingestion"></a>

面向企业级规模，LlamaIndex 聚焦于 **LlamaCloud**。
- **托管摄取（Managed Ingestion）**：以服务的形式处理 PDF 解析、OCR 和表格提取。
- **模型即解析（Parsing as a Model）**：使用视觉语言模型“理解”文档版面布局，而非依赖基于规则的解析器。LlamaParse 和更新的 LiteParse 是该公司的解析产品，而 Extract 产品则将解析后的文档转化为强类型记录（Typed Records）。

### 战略信号：公司正在押注解析赛道 <a id="strategic-signal-the-company-is-betting-on-parsing"></a>

2026 年 9 月 11 日，CEO Jerry Liu 在 `llama_index` 的 README 中添加了一条说明（PR #23020），表示公司的主要重心已转向 LlamaParse、LiteParse 以及 ParseBench 和 ExtractBench 基准测试，而开源框架仍将作为一个开放工具包继续提供。发布节奏也印证了这一点：`llama-index` 在 0.14.22（5 月 14 日）、0.14.23（6 月 24 日）、0.14.24（8 月 19 日）和 0.14.25（9 月 21 日，2026 年，主要由跨集成包的安全性告警依赖修复主导）之后，核心库在 10 月完全没有发布新版本，而 `llama-index-workflows` 仍在持续推进（2026 年 10 月 21 日发布 2.26.1）。8 月和 9 月的博客内容几乎全部围绕数据提取：ExtractBench（8 月 11 日）、处于测试阶段的 Turbo 提取档位（9 月 3 日）、LiteParse 更新（9 月 22 日）以及 Extract v2.5（10 月 1 日）。

这对架构设计的启示是：将 LlamaIndex 用在它最擅长的领域（数据摄取、文档解析、检索原语），并将其封装在你自己的检索接口之后。不要让它成为一个预期长期运行多年的系统的通用智能体运行时（Agent Runtime）；开源迭代节奏的放缓意味着你所依赖的各类集成获得的修复会越来越少。

---

## 将智能体作为工具 <a id="agents-as-tools"></a>

LlamaIndex 将智能体视为**高级检索器（High-Level Retrievers）**。
- 你可以将一个复杂的 LlamaIndex 查询引擎“包装”成工具，交给 LangGraph 智能体调用。
- **收益**：智能体获得了“智能数据访问（Smart Data Access）”能力，而无需了解向量数据库或图谱 Schema 的技术细节。

---

## LlamaIndex Workflows：事件驱动的应用框架 <a id="llamaindex-workflows-event-driven-application-framework"></a>

2024 年的宣传口号是“Workflows 就是我们的 LangGraph”。如今的定位已经不同：Workflows 是一个面向任意 AI 应用的通用事件驱动框架，RAG 只是其中的一种可能用例。Workflows 目前独立在自己的 `llama-index-workflows` 包中，`llama-index-core` 依赖它并将其重导出为 `llama_index.core.workflow`；官方文档将其作为主要的应用层抽象，而索引和检索器则作为在步骤内部调用的构建块（[LlamaIndex Workflows 文档](https://developers.llamaindex.ai/python/framework/understanding/workflows/)）。有一个版本命名的细节值得明确：**Workflows** 包在 2025 年年中达到了 1.0 版本，如今作为独立包已经进入 2.x 系列（`llama-index-workflows` 2.26.1，2026 年 10 月 21 日），而核心 `llama-index` 框架本身仍停留在 0.x 系列（0.14.25，2026 年 9 月 21 日，直到 11 月初仍是最新版本）。关于这种版本更替如何导致教程失效以及如何应对，请参阅[应对框架迭代更替](12-navigating-framework-churn.md)。

### 架构上的变化

| 维度 | Workflows 之前的 LlamaIndex | Workflows 优先的 LlamaIndex |
|-----------|--------------------------|-----------------------------------|
| 核心抽象 | Query Engine（查询引擎）、Chat Engine（对话引擎） | 带有 `@step` 方法的 `Workflow` 类 |
| 控制流 | 线性；嵌套的查询引擎 | 各个步骤消费并发送强类型 `Event` 子类 |
| 状态管理 | 隐式存在于引擎实例中 | 带有可序列化状态的显式 `Context` |
| 并发性 | 通过异步查询引擎实现协作式并发 | 一等公民：同时发送多个事件、扇出（Fan Out）与汇聚（Join） |
| 持久化 | 无 | Context 可序列化为字典（`to_dict` / `from_dict`）以支持恢复 |
| 流式输出 | 按引擎单独支持 | 在任意步骤中调用 `ctx.write_event_to_stream()` |
| 人工介入（HITL） | 手动实现 | `InputRequiredEvent` / `HumanResponseEvent` 模式 |

### 事件驱动的心智模型

```python
from llama_index.core.workflow import (
    Workflow, step, Event, StartEvent, StopEvent, Context
)

class RetrievedEvent(Event):
    nodes: list

class JudgedEvent(Event):
    nodes: list
    keep: bool

class GraphRAG(Workflow):
    @step
    async def plan(self, ctx: Context, ev: StartEvent) -> RetrievedEvent:
        await ctx.store.set("query", ev.query)  # workflows 2.x：状态存储在 ctx.store 中
        nodes = await self.retriever.aretrieve(ev.query)
        return RetrievedEvent(nodes=nodes)

    @step
    async def judge(self, ctx: Context, ev: RetrievedEvent) -> JudgedEvent:
        keep = await self.relevance_judge(ev.nodes, await ctx.store.get("query"))
        return JudgedEvent(nodes=ev.nodes, keep=keep)

    @step
    async def answer(self, ctx: Context, ev: JudgedEvent) -> StopEvent:
        if not ev.keep:
            return StopEvent(result="No good evidence found.")
        return StopEvent(result=await self.llm.acomplete(...))
```

这一设计自然带来了两个特性：

1. 引擎纯粹根据**事件类型**进行调度，因此新增一条分支只需新增一个 `Event` 子类以及一个消费该事件的步骤即可，无需修改中心路由器。
2. **并发是数据驱动的**：一个步骤如果发送了三个 `RetrievedEvent`，会自动扇出（Fan Out）三次下游的 `judge` 调用，而汇聚步骤则通过 `ctx.collect_events` 收集它们的结果。

### Workflows vs LangGraph

```mermaid
flowchart LR
    A["需要有状态的多步 LLM 应用"] --> B{"主导复杂度是什么？"}
    B -->|"数据摄取、解析、检索、索引"| C["LlamaIndex Workflows"]
    B -->|"多智能体推理、监督者模式、HITL 审批"| D["LangGraph"]
    B -->|"两者权重相当"| E["两者结合：将 LlamaIndex 作为工具嵌入 LangGraph 中负责 RAG/数据侧"]
    C --> F["图抽象更轻量，原生集成 LlamaParse / LlamaCloud"]
    D --> G["强类型状态、时间旅行调试、成熟的检查点存储"]
```

| 维度 | LlamaIndex Workflows (2.x) | LangGraph (1.x) |
|-----------|----------------------------|-----------------|
| 控制流原语 | 事件调度 | 图节点与边，配合带归约器（Reducer）的强类型状态 |
| 状态模型 | 自由形式的 `Context`（类字典结构） | 带归约器的 Pydantic / TypedDict 状态 |
| 恢复 / 时间旅行 | 可序列化上下文，支持基础恢复 | 一等公民检查点（Checkpoints），可从任意节点分叉（[LangGraph 持久化文档](https://docs.langchain.com/oss/python/langgraph/persistence)） |
| 原生集成 | LlamaParse、LlamaCloud、所有 LlamaHub 加载器 | LangSmith Eval、所有 LangChain 集成 |
| 最契合的复杂度 | 数据形态：解析、Embedding、检索、精炼 | 逻辑形态：规划、执行、反思、委派 |
| 多智能体辅助工具 | `AgentWorkflow`、函数调用智能体（[LlamaIndex AgentWorkflow](https://developers.llamaindex.ai/python/framework/understanding/agent/multi_agent/)） | `create_agent`（LangChain 1.x）、supervisor 与 swarm 包、自定义图 |
| 流式 UI | `ctx.write_event_to_stream` + AG-UI 协议 | `astream_events` v2、AG-UI 协议 |

何时应当优先选择 LlamaIndex Workflows 而非 LangGraph：

- 难点在于**数据摄取**，而非推理。LlamaCloud、LlamaParse 以及属性图技术栈都是原生的，无需通过适配器桥接（[LlamaCloud 概览](https://www.llamaindex.ai/llamacloud)）。
- 你需要**文档驱动的并行处理**：解析 1000 份 PDF，针对每个分片扇出执行一次 Embedding 步骤，最后汇聚更新到同一个索引中。
- 你正在基于 LlamaIndex.TS 的 **TypeScript** 生态系统中构建应用（请先核对与 Python 核心库的功能覆盖差异；绝大部分研发投入集中在 Python 以及托管解析产品上）。

何时 LangGraph 更具优势：

- 难点在于**智能体控制循环（Agent Control Loop）**本身：大量智能体协作、监督者（Supervisor）模式、持久化中断（Durable Interrupts）、重放（Replay）。
- 你需要开箱即用的**时间旅行调试（Time-Travel Debugging）**。LlamaIndex 的恢复机制适合崩溃恢复，但不像 LangGraph 检查点那样支持从任意历史状态分叉。
- 你已经在使用 LangSmith Eval 技术栈，希望无需桥接即可获得 Trace 级别的集成。

### 真实生产环境中的架构姿态

许多资深架构会同时运行两者：用 LlamaIndex Workflows 负责数据平面（摄取、索引、混合检索、重排序（Reranking））并将其封装为工具，而在其上层用 LangGraph 负责智能体控制平面。这一模式在 [AIMultiple 框架对比](https://research.aimultiple.com/agentic-ai-frameworks/) 以及 LlamaIndex 官方的[混合集成指南](https://developers.llamaindex.ai/python/framework/understanding/workflows/)中都有明确提及。

如果你在一个全新的绿地项目（Greenfield App）中只能二选一，问题可以归结为：**你的团队会把更多时间花在数据管道搭建上，还是智能体编排上？** 答案将直接决定框架的选型。

---

## 面试题 <a id="interview-questions"></a>

### Q：LangChain 和 LlamaIndex 现在都具备“Graph / Workflow”特性，该如何选择？

**参考高分回答：**
对于**数据密集型（Data-Intensive）**任务，如果核心复杂度在于数据摄取、多模态解析和复杂检索，我会选择 **LlamaIndex Workflows**，因为它的事件驱动架构非常适合大规模并行数据处理。对于**逻辑密集型（Logic-Intensive）**多智能体系统，如果复杂度集中在“推理”和“人工介入（HITL）”逻辑，我会选择 **LangGraph**。在许多资深架构中，我们会**两者并用**：由 LlamaIndex 承担 RAG 引擎，由 LangGraph 承担整体的智能体监督者。同时我也会评估供应商的技术演进方向：LlamaIndex 在 2026 年 9 月明确表示其重心在于文档解析与数据提取，因此我会将它限定在数据平面并置于自有接口之后，而不会把控制平面押注在它上面。

### Q：LlamaIndex 中的“属性图（Property Graph）”是什么？为什么它优于基础的向量 RAG？

**参考高分回答：**
属性图将向量的**语义灵活性**与数据库的**结构精确性**结合在了一起。在基础 RAG 中，你可能检索到了关于“Project Alpha”的文本分片，却不知道它的负责人是谁。而在属性图中，向量分片是一个同时链接到 `User` 节点和 `Timeline` 节点的图节点。这使得系统能够进行**全局推理（Global Reasoning）**（例如：“找出 Tom 上个月撰写的关于 Project Alpha 的所有文档”）。基础 RAG 很可能会漏掉许多相关节点，因为这些文本中未必包含精确的关键词“Alpha”。

---

## 参考资料 <a id="references"></a>
- LlamaIndex. "Announcing Workflows 1.0: A Lightweight Framework for Agentic systems"（2025 年 6 月 30 日）：https://www.llamaindex.ai/blog/announcing-workflows-1-0-a-lightweight-framework-for-agentic-systems
- `llama_index` README 战略重心说明（PR #23020，2026 年 9 月 11 日）：https://github.com/run-llama/llama_index
- LlamaIndex. 集成目录（LlamaHub 已迁移至此）：https://developers.llamaindex.ai/python/framework/community/integrations

---

*下一篇：[DSPy：编程式语言模型](05-dspy.md)*
