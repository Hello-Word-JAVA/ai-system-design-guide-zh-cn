# 面向长时运行智能体的持久化执行

智能体运行（Agent Run）并不是一次简单的请求/响应处理。它会调用工具、读取文档、触发操作、等待审批，并在可能持续数分钟、数小时乃至数天的多个步骤间保持状态。这与常规基础设施的运行特性存在直接冲突：进程可能被终止、节点可能被回收、部署更新会滚动重启 Pod。将状态保存在内存中的朴素智能体循环会在上述任何事件发生时丢失全部进度，而朴素的重试则会重复执行副作用操作。**持久化执行（Durable Execution）**正是让长时运行智能体能够熬过所有这些故障的工程学科。本章将介绍持久化执行模型、相关工具、它如何映射到智能体循环上，以及何时值得引入这一复杂度。

## 目录

- [为什么智能体会打破常规故障模型](#why-agents-break-the-normal-failure-model)
- [持久化执行模型](#the-durable-execution-model)
- [工具生态](#tools)
- [将持久化执行映射到智能体循环](#mapping-durable-execution-onto-agent-loops)
- [托管智能体运行时：租用持久化循环](#managed-agent-runtimes-renting-the-durable-loop)
- [何时需要持久化执行](#when-you-need-it)
- [你是否需要持久化执行？](#do-you-need-durable-execution)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 为什么智能体会打破常规故障模型 <a id="why-agents-break-the-normal-failure-model"></a>

智能体是长时运行、有状态且会产生副作用的进程，这打破了传统服务的三项核心假设：

- **精确一次（Exactly-Once）的副作用。** 如果一次工具调用已经成功，但智能体在记录该结果之前崩溃，恢复后的运行可能会重试该调用，从而导致重复扣款、重复创建工单或重复部署。核心的歧义在于：当活动（Activity）执行到一半发生崩溃后，你无法判断副作用是已经提交成功，还是仅仅丢失了确认回执，因此朴素重试会将其发送两次。
- **可跨越重启的人在回路（Human-in-the-Loop）暂停。** 智能体可能需要阻塞等待人工审批数小时甚至一天，同时既不能丢失进度，也不能白白消耗算力。保存在进程内存中的暂停状态会在下一次部署时直接消失。
- **可记录的非确定性（Nondeterminism）。** 你不能直接重放一次 LLM 调用并假装它还是同一个事件；相同的 Prompt 可能会生成不同的响应。输出结果必须在首次执行时记录下来，并在恢复期间直接复用。

朴素的重试会重新执行副作用；仅在步骤之间保存状态的朴素检查点（Checkpoint），在“执行副作用”与“记录其结果”之间仍然留有一个不安全的窗口。需要明确区分的核心概念是：**检查点捕获的是状态，而持久化执行捕获的是步骤日志（Journal of Steps）**，你无法仅凭状态快照安全地从副作用执行的中途恢复。

---

## 持久化执行模型 <a id="the-durable-execution-model"></a>

其核心模式是：**工作流即代码（Workflows-as-Code） + 仅追加事件历史（Append-Only Event History） + 确定性重放（Deterministic Replay）**。像 Temporal 这样的系统会为每个工作流记录不可变的事件历史；如果某个 Worker 在 10 个步骤中的第 5 步崩溃，另一个 Worker 会重放该历史记录以重建内存状态，并从第 6 步继续执行。

确定性约束的来源是这里最关键的承重概念：恢复是*通过重放*实现的，因此在重放过程中，执行所经历的步骤必须与日志中的步骤严格匹配，否则系统无法保证正确恢复。这意味着**工作流代码本身必须是确定性的**：不能直接调用当前系统时间、不能直接生成随机数或 UUID、不能在工作流代码内部直接发起网络调用，也不能存在非确定性的线程交错。所有的非确定性和副作用都被下推到**活动（Activities）**（即具体步骤）中，其执行结果会被记录一次，此后在重放时直接从日志中读取。

核心构建块包括：
- **活动（Activities）**：唯一允许存在副作用与非确定性的地方；每个活动都可以独立重试。
- **精确一次活动（Exactly-Once Activities）**：使用幂等键（Idempotency Key，通常由工作流 ID 和步骤 ID 派生），从而确保被重试的工具调用不会重复执行。
- **持久化定时器（Durable Timers）**：会被持久化存储，能够跨过 Worker 重启和发布部署存活下来，因此工作流可以等待数天而无需长期占用一个运行中的进程。
- **信号（Signals）**用于向运行中的工作流推送外部事件（如审批通过、取消请求）；与之配对的**查询（Queries）**则在不修改状态的前提下读取其当前状态（如状态查看、监控）。当工作流等待信号或定时器时，Worker 会处于空闲状态且不消耗计算资源，直到事件到达时才重放历史并恢复执行。

基于重放的确定性所带来的代价是**版本管理（Versioning）**：由于长时运行的工作流需要重放旧的历史记录，如果不谨慎进行版本控制，修改工作流代码可能会破坏重放并引发生产故障。这是实践中最常被提及的运维风险。

---

## 工具生态 <a id="tools"></a>

| 工具 | 状态存储位置 | 部署体量（Footprint） | 特点说明 |
|------|-------------------|-----------|-------|
| **Temporal**（参考基准） | 独立集群（或 Temporal Cloud） | 高 | 事件历史 + 确定性重放；支持多种语言；经过超大规模验证；拥有最深度的智能体框架集成。 |
| **Restate** | 轻量级引擎、Sidecar 或嵌入式 | 低 | 为每一步记录日志；提供虚拟对象（Virtual Objects，按用户/会话建键的有状态会话，内置自动并发控制）。 |
| **DBOS** | Postgres 数据行 | 最低 | 作为代码库直接引入；工作流状态与事务性副作用可共享同一个 Postgres 事务，在数据库步骤上实现精确一次语义；无需独立集群。 |
| **Inngest** | 托管式、事件驱动 | 低 | 支持独立重试的步骤，内置面向 AI 的原语以及针对 LLM 速率限制的并发与限流控制。 |
| **AWS Step Functions** | AWS 全托管 | 托管 | 将工作流定义为声明式状态机（而非通用代码）；近期新增了智能体运行时集成。 |

这些方案的差异在于它们将“持久化边界”划在哪里。Temporal 以运维开销换取大规模扩展能力；DBOS 将持久化能力收敛到你现有的数据库中；Restate 原生面向 HTTP/gRPC 并提供持久化会话；Inngest 主打事件驱动与 TypeScript 优先；Step Functions 深度原生集成于 AWS，但采用声明式状态机而非通用编程语言代码。

---

## 将持久化执行映射到智能体循环 <a id="mapping-durable-execution-onto-agent-loops"></a>

核心映射关系非常直接：**智能体循环成为一个工作流（Workflow），而每一次模型调用和工具调用都成为一个持久化活动（Durable Activity）**。一旦发生崩溃，已完成的模型调用和工具调用会从日志中重放，而不是重新执行，从而避免重复支付 Token 费用或重复触发副作用；你甚至可以在修复代码 Bug 后直接恢复正在运行的任务。

2026 年的生态集成格局：
- **Temporal 的框架集成于 2026 年 10 月 30 日正式 GA**，涵盖 Google ADK（Python、Go、TypeScript）、TypeScript 版 OpenAI Agents SDK（Python 版已于 2026 年初 GA）、AWS Strands Agents（Python、TypeScript）、LangGraph（Python）、LangSmith（Python、TypeScript）、Vercel AI SDK 以及 Gemini SDK，它们均将智能体调用和工具调用封装为持久化活动。Pydantic AI、Mastra 和 Braintrust 拥有合作伙伴构建的集成；Claude Agent SDK 暂不在列表之中。ADK 封装尤为值得注意，因为它只需极少的代码改动（会自动检测当前是否运行在工作流内部，否则回退到直接执行）。
- **LangGraph** 也通过**检查点器（Checkpointers）**提供了更轻量的框架原生持久化能力，在每个超级步（Super-Step）将图状态保存到持久化存储中，并支持可选的持久化模式（退出时保存检查点、异步保存或在每步之前同步保存）。其设计建议与确定性原则一脉相承：保持工作流确定性与幂等性，并将副作用封装在任务（Tasks）中。
- **DBOS 与 Restate** 在代码库层面与智能体框架集成，将智能体运行与子智能体调用封装为持久化工作流与子工作流。
- **Temporal + Amazon Bedrock AgentCore Runtime** 于 2026 年 9 月 21 日进入预发布（Prerelease）阶段：由 Temporal 工作流运行持久化智能体循环，模型和工具调用作为带重试策略的活动运行，Strands Agents 提供编程模型，而 AgentCore Runtime 则作为 Temporal Serverless Workers 背后的算力底座。

需要向读者坦诚指出的核心权衡是：**框架原生的检查点机制恢复的是*状态*；而完整的持久化执行引擎还能额外提供跨部署的精确一次副作用、持久化定时器、信号机制以及重放语义**。当工具调用具有不可逆的外部副作用时，这种差距最为关键。对于主要以 LLM 推理为主、且工具本身可恢复且幂等的智能体而言，框架检查点机制加上在少数非幂等工具上配置幂等键通常就已经足够。

将这一切串联起来的经典模式是：当智能体提议执行高风险操作时，工作流暂停并通过信号等待人工审批，在等待期间不消耗任何计算资源，随后再持久化地恢复执行——这正是经过防崩溃加固的[人在回路（Human-in-the-Loop）](08-human-in-the-loop-patterns.md)审批闸门。

---

## 托管智能体运行时：租用持久化循环 <a id="managed-agent-runtimes-renting-the-durable-loop"></a>

截至 2026 年 9 月，Anthropic 和 OpenAI 均已开始将智能体框架调度层（Agent Harness）本身作为内置持久化会话的托管运行时对外提供服务（OpenAI 的 Agents API 于 9 月 10 日上线，与 Claude Managed Agents 并肩），而 AWS 则在其自家云内提供 OpenAI 的托管运行时。这在“框架检查点”和“自建运行持久化执行引擎”之外增加了第三种选择：**直接租用循环（Rent the Loop）**。截至 2026 年 11 月初，下表中三家厂商托管的智能体运行时（Claude Managed Agents、OpenAI Agents API、Bedrock Managed Agents）均尚未达到 GA 阶段，因此应将其 API、定价与合规条款视为 Beta 测试条款。唯一的例外是 AWS 自家的 **Bedrock AgentCore 托管调度层（Managed Harness）**，它已于 2026 年 6 月 17 日在所有运行 AgentCore 的商业区域正式 GA：它负责运行编排循环、执行工具、管理上下文、持久化状态，允许你自由选择任意模型并在会话中途切换模型提供商，并支持导出为基于 Strands 的代码（Claude Agent SDK 导出功能“即将推出”），这直接回应了业界对厂商锁定的担忧。AgentCore CLI 1.0（`@aws/agentcore` 1.0.0）已于 10 月 28 日正式 GA，并提供用于迁移现有项目的 `agentcore migrate` 命令。

| 平台 | 状态（2026 年 11 月 2 日） | 持久化与控制特性 | 需核查的限制条件 |
|----------|--------------------------|---------------------------------|----------------------|
| **Claude Managed Agents** | Beta（请求头 `managed-agents-2026-04-01`），支持 Claude API、AWS 上的 Claude Platform，以及自 10 月 22 日起支持的 Google Cloud 上的 Claude | 持久化会话；触发 `budget_reached` 即暂停的硬性会话预算上限（8 月 7 日上线）；基于 Cron 的定时调度部署（6 月 9 日起支持）；通过 `ant apply` 配合已提交的 `claude-lock.json` 实现智能体即代码（Agents-as-Code）（ant CLI 1.30.0，9 月 3 日）；服务端评估的自动权限策略与实时终端挂载（9 月 10 日） | 除 Token 费用外，按实际运行时长每会话小时加收 $0.08（空闲时间免费）；不享受 Batch 批处理折扣 |
| **OpenAI Agents API** | 自 9 月 10 日起公开 Beta；尚未公布 GA 时间 | 托管 Codex 调度层：持久化会话、上下文压缩（Compaction）、故障恢复、子智能体委派、基于 HTTP 的 MCP 服务器、运行中途引导（Mid-Run Steering）；支持 OpenAI 托管或自托管沙盒；支持托管浏览器 Computer Use（9 月 29 日） | 发布初期仅支持美国数据驻留且不提供零数据保留（Zero Data Retention）；按模型、工具与容器费率计费（托管容器每 20 分钟会话 $0.03（1 GB）至 $1.92（64 GB），按分钟计费且最低计费 5 分钟）。自 10 月 9 日起，OpenAI 托管沙盒算力仅在活跃轮次期间计费，因此轮次间的空闲等待（如等待人工审批）不再消耗沙盒计费时间，与 Claude 的运行时长计费对齐 |
| **Amazon Bedrock Managed Agents**（由 OpenAI 驱动） | 自 9 月 29 日起公开预览（Public Preview） | 运行在 AWS 内部的定制版 OpenAI Agents API：每个智能体独立 IAM 角色、CloudTrail 日志审计、持久化会话、高影响操作前的人工审批 | 仅限 `us-east-1`、`us-east-2` 和 `us-west-2` 区域；预览期间不收取额外费用 |
| **AWS AgentCore Runtime V2** | 9 月 18 日发布 | 从已初始化智能体的快照恢复每个实例；P75 冷启动时间约为 2 秒，而原版运行时约为 5.4 秒至 30 秒（AWS 官方披露数据） | 需通过 `platformVersion` V2 显式启用；单价更高但消耗的 GB-小时数大幅减少 |
| **Microsoft Foundry Agent Service** | Routines 功能已 GA（9 月 24 日） | 为已发布智能体提供周期性、一次性定时器及基于事件的触发器 | 网络出口控制（Network Egress Controls）仍处于预览阶段 |

租用托管循环能够买到的是：无需自行运维集群即可获得崩溃恢复、上下文压缩、触发器、预算控制与审批机制。但它**买不到针对你自己带副作用工具的精确一次语义**。托管运行时可以恢复会话，但它无法得知你的支付 API 在崩溃前是否已经提交成功，因此非幂等工具依然需要幂等键，而对于多步骤的副作用操作，在工具接口背后依然需要你自己的持久化工作流。另外两项成本则是调度层（Harness Layer）的厂商锁定（Agents-as-Code 配置文件、会话语义和事件格式均与特定厂商绑定）以及数据驻留或数据保留合规缺口——对于受监管的数据而言，这些限制往往在任何技术对比开始之前就已一票否决了某个平台。Bedrock Managed Agents 在 AWS 内部运行 OpenAI 的调度层，清晰地表明“智能体调度层（Harness）”而非单纯的模型端点，正在成为新的核心集成单元。

---

## 何时需要持久化执行 <a id="when-you-need-it"></a>

持久化执行正在成为*生产级*智能体可靠性的主流答案，2026 年的市场增长数据也印证了这一点：Temporal 在早前的 D 轮融资之后，又于 2026 年 9 月 14 日以 125.5 亿美元估值完成了 5.5 亿美元的 E 轮融资；公司披露 8 月份可计费动作（Billable Actions）达到 1.9 万亿次（同比增长超过 350%），付费客户超过 4,300 家，且 OpenAI 对 Temporal 的使用量在不到一年内增长了 60 倍（上述为公司披露数据）。一份被广泛引用的厂商案例研究描述了一个深度研究智能体（Deep-Research Agent），它在遭遇竞态条件、脆弱的自定义重试逻辑以及维护成本高昂的陈旧状态 Bug 后，**从框架原型迁移到了持久化执行引擎**（注：该案例由厂商发布，因此应将其迁移方向视为真实趋势，同时理性看待其叙事视角）。

但这本质上是一项经过深思熟虑的复杂度权衡。其引入的约束（确定性要求、版本管理风险、全新的测试与监控模型）是真实存在的；对于主要以只读为主、生命周期短或单次执行的智能体，**框架原生的检查点机制或“队列 + 幂等键”往往已经足够**，且运维成本要低得多。与部署完整集群相比，DBOS 和 Restate 显著降低了准入门槛，因此如果你的顾虑主要在于运维开销，基于“代码库 + Postgres”的方案往往能以极低成本获得大部分核心价值。

---

## 你是否需要持久化执行？ <a id="do-you-need-durable-execution"></a>

请按以下顺序逐项排查：

1. **是否有任何工具调用会产生不可逆的外部副作用**（如支付、发送邮件、发布部署、创建工单、跨系统写入）？如果没有：框架检查点或重试/消息队列大概率足够。如果有：继续下一步。
2. **单次运行是否可能超过进程或发布周期的存活时间，或者必须在跨越重启的情况下暂停等待人工审批？** 如果不需要：内存状态加上任务完成时的检查点通常即可满足。如果需要：你需要持久化定时器和持久化暂停能力。
3. **在崩溃时从头重跑整个智能体是否不可接受**（包括成本过高、产生重复副作用或丢失数小时的进度）？如果是：你需要重放与精确一次语义，因此引入持久化执行是合理且必要的。
4. **选择合适量级的方案：** 如果副作用主要是写入你自己的 Postgres 数据库且你希望保持单体部署，选 **DBOS**；如果需要低运维、HTTP 原生且支持有状态会话，选 **Restate**；如果是事件驱动、TypeScript 优先且需要 AI 原生限流控制，选 **Inngest**；如果全面押注 AWS 且能接受声明式状态机，选 **Step Functions**；如果需要支撑大规模、复杂的长时运行流程以及最完善的智能体框架集成，选 **Temporal**；如果某款托管智能体运行时（Claude Managed Agents、OpenAI Agents API、Bedrock Managed Agents）在数据驻留、数据保留与定价上符合要求且你更愿意租用循环而非自建运维，直接选用托管运行时；而当智能体主要做推理且工具均可恢复时，留在框架原生持久化方案（如 LangGraph 检查点器）并配合幂等键即可。

对于简单的 CRUD、亚毫秒级热路径、纯高吞吐流式处理，或者一个带死信队列（Dead-Letter Handler）的消息队列就能满足需求的小型团队而言，持久化执行属于过度设计。

---

## 面试题 <a id="interview-questions"></a>

### 问：为什么朴素的重试和检查点机制不足以支撑带有副作用的生产级智能体？

**高分回答：**
因为智能体崩溃会制造一种单纯靠重试无法安全消解的歧义。如果智能体调用了一个扣款工具后随即崩溃，仅凭状态快照你无法判断扣款是在崩溃前已经提交成功，还是仅仅丢失了成功回执，因此朴素重试极易导致重复扣款。在步骤之间保存状态的普通检查点，在“执行副作用”与“记录该副作用已发生”之间仍然存在一个不安全的窗口。持久化执行通过捕获完整的步骤日志（而非仅仅最新状态）来堵住这个漏洞：每一个产生副作用的步骤都是一个带有幂等键的已记录活动，因此在重放时，已完成的活动会直接返回先前记录的结果而不会重新执行。这既赋予了副作用精确一次（Exactly-Once）的语义，又让工作流能够从精确的故障点恢复，而非从头重跑。

### 问：什么时候使用持久化执行属于过度设计？你会用什么方案替代？

**高分回答：**
当智能体没有不可逆的副作用、单次运行时间足够短以至于能完全落在单次进程与部署周期之内、且失败后直接重跑也能接受时（例如只读型研究智能体或使用幂等工具的文本摘要智能体），持久化执行就属于过度设计。在这种场景下，我会采用框架原生的持久化能力（例如 LangGraph 检查点器）来恢复状态，在极少数非幂等调用上补充幂等键，再配合带死信队列的重试队列。像 Temporal 这类完整引擎所带来的确定性约束和版本管理风险是实打实的研发与运维成本，因此只有在智能体存在不可逆副作用、必须跨重启等待人工审批、或运行时间长到崩溃重跑不可接受时，我才会引入它。如果团队面临的主要阻碍是运维复杂度但仍需要持久化能力，像 DBOS 这样直接复用现有 Postgres 数据库的代码库方案，可以在无需维护独立集群的情况下获得大部分核心收益。

### 问：你会选择基于 Temporal 自建智能体，还是租用 OpenAI Agents API 或 Claude Managed Agents 这样的托管智能体运行时？

**高分回答：**
我会把“智能体循环”和“副作用执行”拆开来看。租用循环很有吸引力：无需搭建和维护集群就能直接获得持久化会话、上下文压缩、触发器、会话预算上限以及基于策略评估的审批机制，而且模型厂商还会针对自家模型专门调优其调度层。但我会先核查三件事。第一是合规性：OpenAI Agents API 发布初期仅支持美国数据驻留且不提供零数据保留（Zero Data Retention），对于受监管的数据这可能直接一票否决。第二是语义保证：托管运行时只能恢复会话状态，无法为我的支付或工单工具提供精确一次保证，因此这些工具在接口背后依然需要幂等键或自建的持久化工作流。第三是厂商锁定：Agents-as-Code 配置文件、事件格式和会话语义都与特定厂商深度绑定，未来迁移几乎等于重写，而且模型选择往往会与调度层选择耦合。我通常推荐的方案是混合架构：对于以推理和幂等工具为主的智能体，直接租用托管循环；而将不可逆的多步骤操作（如退款、资源开通）保留在由我完全掌控的 Temporal 或 DBOS 工作流中，并将其作为单个工具暴露给智能体，从而把必须保证精确一次的核心部分牢牢掌握在自己手里。

---

## 参考资料 <a id="references"></a>

- Resonate, ["From where do deterministic constraints come?"](https://journal.resonatehq.io/p/from-where-do-deterministic-constraints)
- Restate, ["What is durable execution?"](https://www.restate.dev/what-is-durable-execution)
- Temporal, [OpenAI Agents SDK integration](https://temporal.io/blog/announcing-openai-agents-sdk-integration), [Series D announcement](https://temporal.io/news/temporal-raises-300M-to-make-agentic-ai-real-for-companies), and [Series E announcement](https://temporal.io/news/temporal-raises-550m-at-a-12-55b-valuation)
- OpenAI, [Agents API overview](https://developers.openai.com/api/docs/guides/agents-api/overview)
- Anthropic, [Claude Platform release notes (Managed Agents)](https://platform.claude.com/docs/en/release-notes/overview)
- Temporal, [prototype to production-ready agentic AI: a Grid Dynamics case study](https://temporal.io/blog/prototype-to-prod-ready-agentic-ai-grid-dynamics)
- Google ADK, [Temporal integration](https://adk.dev/integrations/temporal/)
- LangChain, [durable execution in LangGraph](https://docs.langchain.com/oss/python/langgraph/durable-execution)
- Diagrid, ["Checkpoints are not durable execution"](https://www.diagrid.io/blog/checkpoints-are-not-durable-execution-why-langgraph-crewai-google-adk-and-others-fall-short-for-production-agent-workflows)

---

*下一篇：[循环工程（Loop Engineering）](12-loop-engineering.md)*
