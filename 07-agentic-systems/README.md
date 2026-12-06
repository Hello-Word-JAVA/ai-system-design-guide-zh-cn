# 智能体系统（Agentic Systems）

在 2026 年构建生产级 AI 智能体（Agent）：涵盖推理循环、MCP 工具使用、多智能体编排、记忆、规划、错误恢复、人机协同（Human-in-the-Loop, HITL）与系统评测。

智能体并非单一技术，而是由推理循环、工具层、记忆、规划器、错误处理器与评测器共同构成的复合系统。本文件夹中的 12 个章节将对每一层进行深入剖析，且章节编排循序渐进，前面章节建立的术语与概念将在后续章节中持续沿用。

## 章节顺序

```mermaid
flowchart TD
    A["01 智能体基础"] --> B["02 推理循环：ReAct"]
    B --> C["03 工具使用与 MCP"]
    C --> D["04 多智能体编排"]
    D --> E["05 记忆与状态"]
    E --> F["06 规划与任务分解"]
    F --> G["07 错误处理与恢复"]
    G --> H["08 人机协同（HITL）"]
    H --> I["09 安全与沙箱隔离"]
    I --> J["10 智能体系统评测"]
    J --> K["11 持久化执行"]
    K --> L["12 循环工程"]
```

## 参考架构

每一章的核心概念都对应已部署智能体中的一个组件。下图展示了各章内容在生产系统中的位置分布：

```mermaid
flowchart LR
    U["用户目标"] --> P["规划器（第 06 章）"]
    P --> R["推理循环（第 02 章）"]
    R --> T["工具执行（第 03 章）"]
    T --> S["沙箱（第 09 章）"]
    S --> M["记忆（第 05 章）"]
    M --> R
    R --> E["错误处理器（第 07 章）"]
    E --> R
    R --> H["人工门控（第 08 章）"]
    H --> R
    R --> EV["评测器（第 10 章）"]
    EV -.反馈.-> R
```

## 本文件夹文件目录

| 文件 | 涵盖内容 |
|------|----------|
| [01-agent-fundamentals.md](01-agent-fundamentals.md) | 什么使系统成为“智能体”；智能体与工作流（Workflow）的区别；各自适用场景的选型原则。 |
| [02-reasoning-loops-react-and-beyond.md](02-reasoning-loops-react-and-beyond.md) | ReAct、规划-执行（Plan-and-Execute）、Reflexion、思维树（Tree-of-Thought）等推理框架；循环设计模式。 |
| [03-tool-use-and-mcp.md](03-tool-use-and-mcp.md) | 函数调用（Function Calling）、模型上下文协议（Model Context Protocol, MCP）、2026-07-28 无状态重构、发布日历（下一修订版计划于 2027 年 3 月 30 日发布）与扩展成熟度阶段、技能（Skills）扩展、A2A v1.0、智能体商业协议（Agentic Commerce Protocols）、MCP 生产加固（安全公告潮、OAuth 混淆漏洞、共享服务端泄露），以及 Computer-Use 工具集。 |
| [04-multi-agent-orchestration.md](04-multi-agent-orchestration.md) | 多智能体何时有效、何时适得其反；监督者（Supervisor）、蜂群（Swarm）、流水线（Pipeline，即“工作流即代码”）与辩论（Debate）模式；托管协调器（Managed Coordinators）。 |
| [05-agent-memory-and-state.md](05-agent-memory-and-state.md) | L1–L4 记忆层级（工作记忆 Working、情景记忆 Episodic、语义记忆 Semantic、程序记忆 Procedural）及其权衡；写入时、休眠时与读取时的记忆整理（Curation）；记忆何时会让智能体表现变差。 |
| [06-planning-and-decomposition.md](06-planning-and-decomposition.md) | 任务分解、需求引导（Requirement Elicitation）、计划修正（Plan Revision）与长程规划（Long-Horizon Planning）。 |
| [07-error-handling-and-recovery.md](07-error-handling-and-recovery.md) | 工具调用失败、重试策略、循环守卫（Loop Guards）、紧急熔断开关（Kill Switches）与遏制时间（Containment Time）、跨厂商回退机制。 |
| [08-human-in-the-loop-patterns.md](08-human-in-the-loop-patterns.md) | 确认门控（Confirmation Gates）、策略门控自主性（Policy-Gated Autonomy）、审批洗白（Approval Laundering）、升级机制（Escalation）与监督式自主性（Supervised Autonomy）。 |
| [09-agentic-security-and-sandboxing.md](09-agentic-security-and-sandboxing.md) | 代码执行沙箱、能力门控（Capability Gating）、智能体中的提示词注入（Prompt Injection）、2026 年安全事件记录、带外遏制（Out-of-Band Containment）。 |
| [10-evaluating-agentic-systems.md](10-evaluating-agentic-systems.md) | 轨迹评测（Trajectory Evaluation）、当前主流智能体基准测试及其报告陷阱、评测完整性（Eval Integrity）、决策模型裁判（Decision-Model Judges）。 |
| [11-durable-execution.md](11-durable-execution.md) | 在长时运行智能体中抵御崩溃：事件历史（Event History）、重放（Replay）、精确一次（Exactly-Once）副作用保障、Temporal 与托管智能体运行时。 |
| [12-loop-engineering.md](12-loop-engineering.md) | 围绕智能体构建工程化循环：四个循环层级、递归自我改进（Recursive Self-Improvement）、终止与预算控制、上下文退化（Context Rot）、验证机制、诸如循环最大化（Loopmaxxing）的反模式，以及成熟度阶梯（Maturity Ladder）。 |

## 关联章节

- [工具使用与计算机操作智能体](../17-tool-use-and-computer-agents/) 使用 OpenClaw、Computer Use 及工具智能体生态全景拓展了本部分内容。
- [LangGraph 编排](../09-frameworks-and-tools/02-langgraph-orchestration.md) 是实现本部分各类设计模式最常用的工程框架。
- [Agentic RAG](../06-retrieval-systems/08-agentic-rag.md) 探讨智能体与检索系统的交叉融合。
- [可靠性与安全性](../13-reliability-and-safety/) 在第 09 章沙箱隔离的基础上，进一步延展探讨智能体系统的可靠性与安全性。

## 核心要点

- 智能体并非单一技术，而是由推理循环、工具层、记忆、规划器与评测器共同组成的系统。请优先阅读第 01 章。
- MCP 是 2026 年标准的工具互操作协议（当前规范版本为 2026-07-28，下一版本计划于 2027 年 3 月 30 日发布，与 A2A 共同由 Agentic AI Foundation 治理）；除非有充分理由，否则不要自研工具协议，并在依赖某项扩展前务必确认其成熟度阶段。
- 多智能体编排（第 04 章）目前存在过度使用的问题；在绝大多数场景下，配备优质工具的单智能体优于多智能体方案。
- 记忆（第 05 章）与错误恢复（第 07 章）是大多数生产级智能体缺陷的集中地；应在这两部分投入充足的评测（Eval）预算。
- 人机协同（HITL，第 08 章）不是兜底方案；务必为高风险操作刻意设计审批门控。审批与权限分类器能够降低风险，但真正的安全边界在于遏制机制（沙箱、出站流量策略以及带外熔断路径）（第 09 章）。
- 循环工程（Loop Engineering，第 12 章）如今已成为一门独立的工程学科：处于脆弱外围框架（Harness）中的强模型，往往不如处于精良外围框架中的中等模型。务必在外围框架中强制执行终止条件与预算限制，并将验证器（Verifier）与生成器（Producer）相互隔离。
