# 状态管理模式

AI 系统中的状态管理已经从简单的“会话（sessions）”演进为**有状态 Agent 图（Stateful Agent Graphs）**。管理 Agent“思维”的流转与持久化，其重要性丝毫不亚于 LLM 本身：这也是 LangGraph（1.2.19，发布于 2026 年 10 月 30 日）成为基于 LangChain 构建的 Agent 的默认控制流运行时的主要原因之一。到了 2026 年，除了“如何组织状态结构？”，又出现了一个新问题：**由谁来持有状态**——是你自己的检查点器（checkpointer）、持久化工作流引擎，还是托管 Agent 平台。

## 目录

- [状态对象](#the-state-object)
- [状态机（LangGraph）](#state-machines-langgraph)
- [检查点与恢复](#checkpointing-and-resume)
- [状态的存储位置](#where-state-lives)
- [并行状态（Fork/Join）](#parallel-state-forkjoin)
- [时间旅行（状态重写）](#time-travel-state-rewriting)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## 状态对象 <a id="the-state-object"></a>

“状态（State）”是 Agent 会话的**单一事实来源（Single Source of Truth）**。
```python
from typing import Annotated, Any, TypedDict

from langchain_core.messages import AnyMessage
from langgraph.graph.message import add_messages


class AgentState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
    plan: list[str]
    current_task: str
    tool_results: dict[str, Any]
    user_context: dict[str, Any]
    iteration_count: int
```
**最佳实践**：状态应尽可能做到**严格类型化（Strictly Typed）**且**仅追加（Append-Only）**，以防止在长周期循环执行过程中丢失数据。如今，仅追加特性对模型本身也至关重要：最新的 Claude 模型会在早期消息发生变化时使思考块（thinking blocks）失效，因此，若状态归约器（state reducer）原地重写了 `messages`，就会悄无声息地让你损失推理的连续性。

---

## 状态机（LangGraph） <a id="state-machines-langgraph"></a>

业界已收敛到**循环图（Cyclic Graphs）**（即**状态机（State Machines）**）。
- **节点（Nodes）**：接收状态并返回状态更新的函数。
- **边（Edges）**：根据状态值决定下一个节点的条件逻辑（例如 `if state['error'] -> goto 'recovery_node'`）。

LangGraph 的领先优势已经有所缩小：CrewAI 在 1.14 版本中加入了检查点（Checkpointing）功能，Microsoft Agent Framework 提供了工作流检查点与可重连的后台响应，Google ADK 2.x 也加入了图工作流。参见 [LangGraph 编排](../09-frameworks-and-tools/02-langgraph-orchestration.md)。

---

## 检查点与恢复 <a id="checkpointing-and-resume"></a>

在生产环境中，Agent 可能会持续运行数分钟乃至数小时。
- **持久层（Persistence Layer）**：每一次状态更新都会保存到数据库（Postgres/Redis）中。
- **弹性恢复（Resiliency）**：如果服务器崩溃，编排器会检索最近一次的 `checkpoint_id`，并从中断处精确恢复执行。
- **副作用（Side effects）**：恢复执行会从上一个检查点重放，因此检查点之后的任何工具调用都可能运行两次。请为具有副作用的工具配置幂等键（Idempotency Keys），或者在推进检查点之前先记录它们的执行结果。
- **用户体验（UX）**：这使得**异步 Agent（Asynchronous Agents）**成为可能——用户先收到一条“我正在处理中”的消息，10 分钟后当状态变为“已完成（Complete）”时再收到通知。

---

## 状态的存储位置 <a id="where-state-lives"></a>

| 方案 | 由谁持有状态 | 优势 | 成本与代价 |
|------|--------------|------|------------|
| **图检查点器**（LangGraph + Postgres） | 由你持有，按超步（super-step）保存 | 完全可控、状态可检视、支持时间旅行（Time-Travel） | 需要自行实现重试、超时和幂等性保障 |
| **持久化工作流引擎**（Temporal、Durable Functions） | 引擎的事件历史（event history） | 原生支持重试、定时器（timers）和精确一次（exactly-once）的工作流逻辑；模型调用和工具调用会成为带有重试策略的活动（activities） | 工作流代码必须遵守确定性（determinism）规则；需要额外运维一套系统 |
| **托管 Agent 平台**（Claude Managed Agents、OpenAI Agents API、处于预览阶段的 Bedrock Managed Agents） | 平台提供商的会话 | 无需运维循环或状态存储；内置版本化 Agent 配置；支持会话预算控制 | 数据驻留（data residency）与保留策略受限于厂商（自 2026 年 9 月 10 日起处于公测阶段的 OpenAI Agents API 仅支持美国数据驻留且无 ZDR）；存在厂商锁定 |

前沿实验室也使用持久化执行（Durable Execution）（Temporal 报告称 OpenAI 的使用量在不到一年内增长了 60 倍），同时托管运行时也在着力解决冷启动问题：AWS 于 2026 年 9 月 18 日发布了 AgentCore Runtime V2，据其报告，P75 冷启动时间约为 2 秒，而初代运行时约为 5.4 到 30 秒，虽然单位费率更高，但消耗的 GB-小时数大幅减少（厂商报告数据）。关于自建与租用之间的权衡以及相关面试题，参见[持久化执行](../07-agentic-systems/11-durable-execution.md#managed-agent-runtimes-renting-the-durable-loop)。

---

## 并行状态（Fork/Join） <a id="parallel-state-forkjoin"></a>

对于复杂任务，我们会**分叉（Fork）**状态。
1. **扇出（Fan-out）**：将状态发送给 3 个子 Agent（例如 Researcher A、B 和 C）。
2. **扇入（Fan-in / Join）**：由一个“管理者（Manager）”Agent 接收三者的输出，并将其合并回主状态对象。

应通过归约器（reducer，按字段采用追加、并集或最后写入胜出策略）来定义合并逻辑，而不是任由各个分支直接覆盖共享键，同时要限制扇出并发数：例如，OpenAI 的 Agents API 默认将 `max_concurrent_subagents` 设为 6。

---

## 时间旅行（状态重写） <a id="time-travel-state-rewriting"></a>

正如[人在回路模式](../07-agentic-systems/08-human-in-the-loop-patterns.md)中所介绍的，状态管理支持**人工干预（Human Intervention）**。
- 开发者可以浏览会话历史，定位某个“出错的轮次（bad turn）”，编辑该特定时间戳对应的状态对象，然后从该时间点**重新运行（Re-run）**图。
- **将重写视为分叉，而非原地编辑。**在 Claude Fable 5.1、Opus 5.5 和 Sonnet 5.5 上，思考块（thinking blocks）与生成它们的精确前缀绑定。在 2026 年 8 月 31 日或之后创建的账号上，如果携带旧的思考块从编辑后的检查点重新运行，API 会返回 400 错误（或者在启用 `drop_block` 测试版选项时丢弃这些思考块）。应当从编辑点开始使用全新的模型调用进行重放，并保留原始分支以供审计。

---

## 面试问题 <a id="interview-questions"></a>

### 问：为什么为 Agent 选择“基于图的”状态机（LangGraph），而不是简单的“While 循环”？

**高质量回答：**
While 循环是**不透明且脆弱的（Opaque and Brittle）**。你很难直观地可视化其逻辑，而且错误处理很快会演变成一团嵌套的 if 语句。而基于图的方法是**可观测且模块化的（Observable and Modular）**。你可以将整个流程可视化（例如输出为 Mermaid 图表），对单个节点进行单元测试，并且只需添加新的边就能实现“回溯（Backtracking）”或“并行执行（Parallel execution）”等复杂特性。此外，它还让**状态持久化（State Persistence）**变得极其简单，因为框架会自动处理节点间的保存与加载。不过客观地说，对于只包含单个工具循环的单 Agent 场景，一个 while 循环加上持久化检查点往往就够用了；当你拥有分支流转、人工中断或并行子 Agent 时，图结构所带来的复杂度才真正物有所值。

### 问：如何防止长周期运行的 Agent 会话出现“状态膨胀（State Bloat）”？

**高质量回答：**
我们采用**状态剪枝（State Pruning）**和**消息摘要（Message Summarization）**。我们不会让整个 `tool_results` 字典贯穿整个图始终，而是在子任务完成后将其裁剪，仅保留指向存储中完整输出的引用。对于 `messages` 列表，当其超过 Token 阈值时会对历史记录进行压缩——最好使用模型提供商原生的压缩能力（它可以保持前缀缓存（Prefix Caching）和思考块持续有效），而不是用自制的摘要器去重写早期轮次。同时，摘要结果被视为不可信输出：我们会保留原始对话记录，并校验摘要是否引入了原文中并不存在的指令。

### 问：你的团队在 LangGraph 中编辑了一个出错的轮次并从该检查点重放。切换到 Claude Opus 5.5 后，重放开始报 400 错误。发生了什么？

**高质量回答：**
Opus 5.5 会将每个思考块绑定到对应的模型以及生成它的精确对话前缀。编辑早期轮次改变了前缀，因此当重放请求把旧的思考块重新发回去时，API 会检测到不匹配，并在 2026 年 8 月 31 日或之后创建的账号上返回 400 错误。解决办法是将时间旅行视为一次分叉：剥离编辑点之后的思考块，让模型重新进行推理；或者在迁移期间使用绑定控制测试版（binding-controls beta）下的 `drop_block` 行为。我还会让主执行路径保持仅追加（append-only），使用会话中途的系统消息来进行纠偏，而不是直接编辑历史，从而只有刻意进行的调试会话才会承担这种开销。

---

## 参考资料 <a id="references"></a>
- [LangGraph 持久化与检查点文档](https://docs.langchain.com/oss/python/langgraph/persistence)
- [Temporal：Amazon Bedrock AgentCore 与 Temporal 无服务器 Workers（2026 年 9 月）](https://temporal.io/blog/amazon-bedrock-agentcore-with-temporal-serverless-workers)
- [AWS：全新的 AgentCore Runtime（2026 年 9 月）](https://aws.amazon.com/blogs/machine-learning/the-new-agentcore-runtime-elastic-optimized-and-consistently-fast-starts/)
- [Anthropic：保留思考（思考块绑定）](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking)

---

*下一章：[第 09 节：框架与工具](../09-frameworks-and-tools/01-langchain-deep-dive.md)*
