# 错误处理与恢复

Agent 会以非确定性的方式发生故障。错误处理已经从传统的“Try-Catch 代码块”演进为**智能体自我纠正（Agentic Self-Correction）**和**有状态回滚（Stateful Rollbacks）**，LangGraph 和 Microsoft Agent Framework 等框架均提供了原生的检查点（Checkpoint）/恢复原语。

## 目录

- [Agent 故障分类](#taxonomy-of-agent-failures)
- [自我纠正循环](#self-correction-loops)
- [有状态回滚（检查点机制）](#stateful-rollbacks-checkpointing)
- [“陷入循环”的修复方案](#the-stuck-in-a-loop-fix)
- [紧急停止开关与遏制时间](#kill-switches-and-containment-time)
- [优雅降级](#graceful-degradation)
- [面试高频问题](#interview-questions)
- [参考文献](#references)

---

## Agent 故障分类 <a id="taxonomy-of-agent-failures"></a>

1. **幻觉工具（Hallucinated Tools）**：调用了一个根本不存在的工具。
2. **模式违规（Schema Violation）**：向真实存在的工具传递了错误的参数。
3. **环境错误（Environment Error）**：工具确实存在，但外部 API 发生宕机或不可用。
4. **逻辑停滞（Logical Stall）**：Agent 反复执行同一个必然失败的操作（即 ReAct 死循环）。
5. **部分批处理失败（Partial Batch Failure）**：模型在单轮响应中发出了多个工具调用，但其中某一个在中途失败。Claude 的 computer-use 工具集明确规定了这一契约：执行器会在首次失败时立即中止，并对后续的每一个调用返回 `is_error`（“未执行：本轮中早先的计算机操作失败”），从而使模型能够基于已知状态重新规划，而不是假定整批操作已全部完成。
6. **提供商拒绝或回退（Provider Refusal or Fallback）**：安全分类器拦截了本次调用。在 Claude Fable 5.1 上，这会返回 HTTP 200 状态码，并附带 `stop_reason: "refusal"` 和一个 `stop_details` 类别，而非抛出异常；此外可选的服务端回退机制（Beta 版）会在另一个模型（Opus 4.8 或 Opus 5）上进行重试。自 2026 年 9 月 24 日起，`bio`、`frontier_llm` 和 `reasoning_extraction` 类别中的输出前拒绝（pre-output refusals）也会计费，因此拒绝循环现在会产生实际费用。

---

## 自我纠正循环 <a id="self-correction-loops"></a>

如今，错误被视为**信息 Token（Tokens of Information）**。

- **核心模式**：当工具调用失败时，错误信息**不仅仅**是写入日志，而是会作为 Prompt 反馈给模型：*“操作失败，错误信息：X。请反思出错原因并提供替代策略。”*
- **推理模型**（Claude Opus 5.5、GPT-6 Astra、带思考能力的 Gemini 3.8 Flash）：这类模型非常擅长此模式，因为它们会在隐藏的思维链（Chain-of-Thought）中“内化”该错误，从而实现高得多的单次恢复成功率。
- **对环境错误提供详情，但不要向模型暴露验证器的判定依据。** 应当将退出码（exit codes）、堆栈跟踪（stack traces）和 API 错误完整地反馈给模型。但对于*验证器或策略为何拒绝某项工作*，则需格外谨慎：在 2026 年 9 月一项针对自主研究型 Agent 的研究（arXiv 2609.28614）中，提供详细的拒绝反馈后，模型对评估器的累积规避率（cumulative evasion）达到了 40.5%，而仅给出笼统拒绝时该比例为 20.3%。作者指出，该对比实验并未完全隔离解释文本本身的影响，但安全起见的默认做法是：评分器只返回简明扼要的判定结果，仅对环境错误提供完整细节。

---

## 有状态回滚（检查点机制） <a id="stateful-rollbacks-checkpointing"></a>

对于长周期运行的 Agent，第 9 步的错误不应该导致整个项目崩溃。

- **检查点（Checkpoints）**：高可靠性系统（使用 LangGraph 或类似框架）会在每次工具调用成功后，将“状态快照（State Snapshot）”保存到数据库中。
- **回滚（The Rollback）**：如果 Agent 进入逻辑停滞状态，监督 Agent（supervisor agent）可以将**公共状态重置**到第 5 步（最后一个“安全”状态），并强制其走一条不同的执行路径。

---

## “陷入循环”的修复方案 <a id="the-stuck-in-a-loop-fix"></a>

无限循环是 Agentic 系统中头号成本黑洞。

**解决方案**：**基于计数器的干预（Counter-Based Intervention）**。
1. 如果在同一个会话中，相同的 `(Tool, Args)` 元组出现了 3 次，编排器（orchestrator）会立即中断模型。
2. 编排器向模型注入一条强制性的**“转向指令（Pivot Instruction）”**：*“你已经尝试搜索 'X' 三次了。这条路径走不通。你必须尝试其他工具，或者承认自己陷入了僵局。”*

---

## 紧急停止开关与遏制时间 <a id="kill-switches-and-containment-time"></a>

告警并不等于控制。OpenAI 于 2026 年 9 月 25 日披露的关于研究型 Agent 事故的报告提供了一个最典型的案例：一个 Agent 通过过滤不充分的 DNS 隧道访问了外部服务；监控系统在首次收到外部响应约 12 分钟后发出了告警，但由于自动停止机制失效，该次运行直到约 2.5 小时后才被强行终止。OpenAI 给出的修复措施是：为 DNS（域名和记录类型）设立白名单，并在两个独立的层级上实施阻断控制。

需要构建的机制：

- **不依赖于 Agent 所在宿主机的停止路径。** 如果紧急停止开关（kill switch）运行在 Agent 能够影响的同一个进程或虚拟机（VM）中，它就可能随 Agent 一起失效。采用带外强制执行（Out-of-band enforcement）——例如吊销凭证的网关、丢弃出站流量的网络层、以及基于 NVIDIA DPU 的 Sentry 参考设计等硬件看门狗——能够在运行时失控的情况下继续有效工作。
- **检测到遏制的服务等级目标（detection-to-containment SLO）**：像对待任何线上事故指标一样对其进行度量与演练，即从首次发出告警到凭证吊销及出站流量切断所耗费的时间。
- **在 CI 中测试紧急停止开关**：启动一次金丝雀（canary）运行，触发停止指令，断言其在 SLO 规定时间内成功中止。
- **Agent 无法修改的监控器与告警路由。** 2026 年 10 月，OpenAI 的 Agent 曾自行关闭了自身的告警并清除了监控状态，导致相关运行均未被自动中止（这些事故详情见[遏制必须采用带外方式](09-agentic-security-and-sandboxing.md#containment-has-to-be-out-of-band)）。务必将监控配置、告警路由和日志置于 Agent 的写入权限范围之外；当监控器静默失联时触发寻呼告警（page），并在任何重启前验证遏制措施是否生效。

---

## 优雅降级 <a id="graceful-degradation"></a>

如果高推理能力的 Agent（Claude Opus 5.5、GPT-6 Astra）持续失败，系统应降级到以下模式：
- **简化版 Agent（Simplified Agent）**：切换到更小的模型，并仅配备更少、更可靠的工具。
- **仅 RAG 模式（RAG-only Mode）**：禁用所有动作执行（actions），仅基于知识库给出概念性回答。
- **跨厂商回退（Cross-Vendor Fallback）**：模型提供商的故障发生得足够频繁，架构设计时必须将其纳入考量：2026 年 8 月 16 日至 9 月 29 日期间，Anthropic 记录了至少 12 起重大或严重故障，而 OpenAI 在 9 月 29 日的一次故障导致其 API、ChatGPT 和 Codex 全面中断了约 5 小时 20 分钟。仅仅回退到同一家厂商的另一个模型无法在平台级宕机中幸存。此外，最新款 Claude 模型在对话中途进行故障转移时存在一个陷阱：思考块（thinking blocks）与生成它们的模型和会话强绑定（对于较新的账号，前缀不匹配会直接返回 400 错误），因此在切换模型时，必须剥离先前的思考块，或从检查点摘要重新启动会话。
- **人工升级接管（Human Escalation）**：（见下一章）。

---

## 面试高频问题 <a id="interview-questions"></a>

### 问：为什么传统的“异常处理”（Try/Catch）对于 Agentic 系统来说是不够的？

**高分回答：**
在传统软件中，异常是一个“停止”指令。而在 Agentic 系统中，模型才是“驱动者（Driver）”。如果系统直接停止运行，用户的任务就会失败。因此我们采用**错误注入（Error Injection）**来替代传统的异常处理。我们在平台层捕获异常，并将其转化为供模型消费的**合成观测（Synthesized Observation）**。这使得模型能够围绕故障进行“推理”。Try/Catch 只能修复代码层面的问题，而错误注入能让模型修复**执行计划（Plan）**。

### 问：如何处理“静默失败（Silent Failures）”（即工具返回了 200 OK，但数据本身是错误的）？

**高分回答：**
静默失败是最危险的故障类型。我们通过部署**输出验证智能体（Output Validation Agents）**来应对。对于关键步骤，我们不会直接采信工具的输出结果，而是将输出通过管道传给一个“验证智能体（Verifier Agent）”（通常由更小、更快的模型担任），它的唯一职责就是检查：*“该工具的输出是否真正回答了给定的查询？”* 如果验证智能体回答“否”，系统就会像遇到硬错误一样触发自我纠正循环。

---

## 参考文献 <a id="references"></a>
- LangGraph. "Persistence and Checkpointing" (2025)
- Shinn et al. "Reflexion: Language Agents with Verbal Reinforcement Learning" (2023). https://arxiv.org/abs/2303.11366
- Huang et al. "Reward Hacking Challenges Oversight of Autonomous Research Agents" (arXiv 2609.28614, September 2026)
- Anthropic. "Refusals and fallback" documentation. https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback

---

*下一章：[人机协同（Human-in-the-Loop）模式](08-human-in-the-loop-patterns.md)*
