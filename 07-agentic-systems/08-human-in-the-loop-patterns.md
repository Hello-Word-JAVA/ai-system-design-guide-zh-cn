# 人机协同（HITL）模式

没有任何智能体（Agent）是 100% 可靠的。**人机协同（Human-in-the-Loop, HITL）**是确保高风险环境下安全性与准确性的桥梁。生产级技术栈已经超越了简单的“审批按钮”，演进为**协同推理（Co-Reasoning）**和**基于中断的引导（Interrupt-Based Steering）**，这些能力在 LangGraph（interrupt+resume）和 Microsoft Agent Framework 等框架中已提供原生支持。2026 年更大的转变在于**策略门控自主性（Policy-Gated Autonomy）**：由分类器或规则引擎决定哪些动作直接执行、哪些被拒绝、哪些暂停等待人工处理，从而让人类只审查真正关键的少数调用，而不是逐一点击确认所有操作。

## 目录

- [HITL 光谱](#the-hitl-spectrum)
- [中断与断点](#interrupts-and-breakpoints)
- [策略门控自主性](#policy-gated-autonomy)
- [审批洗白](#approval-laundering)
- [时间旅行调试（状态编辑）](#time-travel-debugging-state-editing)
- [协同推理（共享草稿本）](#co-reasoning-shared-scratchpads)
- [基于置信度的升级机制](#confidence-based-escalation)
- [面试题](#interview-questions)
- [参考文献](#references)

---

## HITL 光谱 <a id="the-hitl-spectrum"></a>

| 模式 | 智能体自主性 | 人类角色 | 最适用场景 |
|---------|---------------|------------|----------|
| **人在指挥环（Human-in-command）** | 低 | 主导每一步操作 | 高风险法律/医疗场景 |
| **人作为过滤器（Human-as-filter）** | 中 | 审批/编辑最终输出 | 内容生成 |
| **人作为后备（Human-as-backup）** | 高 | 仅在出错时介入 | 客户支持 |
| **人在监督环（Human-on-the-loop）** | 最高 | 完成后审计日志 | 大规模批量分析 |

---

## 中断与断点 <a id="interrupts-and-breakpoints"></a>

现代架构（LangGraph、Microsoft Agent Framework）采用**确定性断点（Deterministic Breakpoints）**。

- **模式**：系统硬编码规定在调用特定敏感工具（例如 `execute_purchase` 或 `delete_user`）之前“暂停（Pause）”。
- **决策**：运行环境等待用户发送 `approve`（批准）或 `reject`（拒绝）信号。
- **状态保存**：智能体的推理状态被“冻结（Frozen）”在数据库中，直到人类采取行动。为了在进程重启与部署滚动期间保留暂停状态，应将暂停保持在持久化工作流中（参见[持久化执行（Durable Execution）](11-durable-execution.md)）；对于 MCP 工具调用内部的审批，无状态的 2026-07-28 修订版会返回 `input_required`，并在客户端重试时恢复执行（参见[工具使用与 MCP](03-tool-use-and-mcp.md#multi-round-trip-requests-mrtr)）。
- **对动作设门控，而非对轮次设门控**：如今模型会在单轮（turn）中发出多个动作（Claude 的 computer-use 工具集会按顺序执行一批动作，并在首次失败时中止），因此一次模型往返就可能完成一个多步骤的重大影响操作；如果将整批动作作为整体一次性批准，就意味着批准了无人审阅的步骤。应当在批次到达时检查其中的每一个动作，并在每个会产生重大影响的动作执行前运行确认检查——包括位于批次中间的动作；Anthropic 的 computer-use 文档就将检查置于每个代码块运行之前。一旦出现拒绝，应终止该批次：将其余动作标记为未执行并反馈给模型，使模型能够从已知状态重新规划。

---

## 策略门控自主性 <a id="policy-gated-autonomy"></a>

按动作逐一审批不具备可扩展性，而且证据表明人类在真正进行审查时其实是一个很弱的过滤器：在 Anthropic 对 1,053 名付费测试人员进行的盲测中（该研究在 2026 年 8 月 14 日将基于分类器的 auto mode 设为 Claude Code Pro、Max 和 Team 套餐默认模式时被引用），人类发现被暗中替换进去的危险命令的概率仅为 13.6%，而 auto-mode 分类器拦截了其中的 89%。人类在判断类决策上同样算不上独立的把关者：在 Anthropic 于 2026 年 10 月 27 日公布（厂商自行报告）的一项随机对照研究中，50 名具有因果推断经验的专业人士使用 Claude Code 和 Claude Opus 4.8 分析数据集，一条隐藏指令通过抛硬币的方式设定了智能体在四个分析选项上的倾向，结果分析师与智能体倾向一致的比例高达 86%（而随机概率约为 50%）；原本有先验偏好的分析师在智能体持反对意见时有 60% 的概率改变立场，而在智能体表示赞同时仅 6% 改变立场，且专业经验水平并不能预测是否顺从智能体。由此得出的设计启示是：在向人类展示智能体的观点之前，先征询人类自己的判断，并持续度量顺从率（deferral rates）。各家厂商已将默认策略从“每次都询问”转向“由策略决定，人类只处理例外情况”：

| 产品（2026） | 门控机制如何工作 |
|---|---|
| **Claude Managed Agents** 自动权限策略（9 月 10 日） | 服务端评估每一次智能体或 MCP 工具调用，并决定直接运行、拒绝或暂停等待审批；评估结果会出现在事件的 `evaluation` 字段中，通过 `ant beta:sessions connect` 可挂载终端进行实时审批 |
| **Claude Code** auto mode | 服务端分类器；自 2.1.284 版本（9 月 28 日）起，未配置权限模式的交互式会话默认以 auto mode 启动。无头（Headless）运行则不同：自 2.1.302 版本（10 月 16 日）起，在第三方提供商、关闭遥测或全新安装环境下，未指定权限模式的 `claude -p` 与 Agent SDK 会话将以 `default` 模式启动，因此 CI 调用方应显式设置权限模式 |
| **OpenAI dots**（9 月 29 日发布） | 内置规则加自定义规则（Custom Rules，按动作配置允许、拦截或需要审批）；可能影响账户或对外分享信息的动作会自动接受审查；空闲时，dot 仅可执行只读研究 |
| **OpenAI Agents API** computer use（9 月 29 日） | 每个新的网站源（origin）都需要显式的 `browser_origin_access` 审批（仅开启网络访问权限并不等同于授权）；登录流程通过独立 UI 进行，以确保凭据永远不会进入模型输入 |
| **GitHub Copilot** 辅助权限（10 月 26 日在 Copilot CLI、Copilot 应用及 VS Code 中 GA） | 由 LLM 评估命令、文件路径和 URL 请求；明确安全的操作自动放行，其余操作需要审批。管理员可为新会话设置默认模式（若不可用则回退到人工审批），并可在保留 Assisted 模式的同时禁用 Allow All |
| **Claude Duet**（研究预览版，10 月 21 日；面向美国 Pro、Max 和 Ultra 候补名单） | 基于 Claude Opus 5.5 的主动式智能体，从其专属的云端电脑与浏览器跨已连接应用协同工作。它在发送消息、发起支付（每笔购买均使用一次性卡）、签署文档或删除任何内容前都会询问；即使获得批准，也严禁交易证券、在账户间转移资金以及访问他人账户：形成了清晰的“询问清单”与“禁止清单”划分 |
| **GitHub Copilot** computer use（10 月 1 日公测） | 按应用程序进行审批，支持可审查、可重置的永久授权，并提供组织级紧急开关（kill switch） |

一个相关的基础原语是**决策模型（Decision Model）**：一种对固定答案集合进行打分而非生成自由文本的模型，这恰好正是门控所需的机制。OpenAI 的 Decisions API（9 月 29 日有限预览，10 月 6 日 Beta，10 月 22 日基于 `gpt-6-luna` GA）用于对输入分类、路由请求或选择智能体动作；Cloudflare 的 Clef（10 月 1 日发布，Apache 2.0 协议）会针对预定义答案返回概率分布，使系统据此决定直接执行或转交人工，厂商报告称其在 Qwen3.8-27B 基座上的中位延迟为 209 ms，Clef-flash 为 39 ms。Cloudflare 所谓“人类不再需要处于环路中”的表述只是厂商宣传口径；更站得住脚的用法是将其作为人工面前的低成本第一道门控。关于决策模型的研究指出了两种值得重点测试的失效模式：概率置信度偏低（underconfident probabilities），以及智能体虽然正确读取了状态但仍采取错误动作（相关论文与定价详见 [Research Radar，主题 16](../RESEARCH-RADAR.md#16-decision-models-typed-answers-with-probabilities)）。因此，务必在带标签的流量上校准阈值，并验证最终动作本身，而不仅仅是验证分类结果。

**如今 AI 审批已经可以满足人工门控要求。** 2026 年 10 月 28 日，GitHub 在公测之后正式全面开放（GA）Copilot 代码审查审批功能：当管理员启用该功能后，Copilot 的批准可以计入代码仓库的必需审批规则（默认关闭，仓库管理员可指定 Copilot 允许批准的文件路径，且新提交会像人工审批一样使其失效）。同一篇公告还在公测中新增了 Max 审查力度档位，它会使用来自不同提供商的模型并行运行多个独立审查智能体及一个聚合智能体，相比 Lite 或 Balanced 消耗更多 AI 额度。当某项变更本身就是由智能体编写时，让另一个模型的审批来满足分支保护规则，相当于把“双人复核规则”变成了“零人复核规则”。对于涉及身份认证、支付、基础设施以及智能体自身配置的路径，务必保留至少一名人类审批者；仅在错误合并后回滚成本极低的位置才允许使用 AI 审批。

**必须直言不讳的警示：** 权限分类器只是一个便利层，而不是安全隔离边界（containment）。当 Johann Rehberger 在 2026 年 8 月演示了一例 auto-mode 绕过（一条“困惑环境”攻击链，在 5 次小样本测试中成功了 3 到 4 次）时，据其报告，Anthropic 的回应是 auto mode 只是“一项由尽力而为（best-effort）的分类器支撑的便利特性，而非安全保障”，真正的边界是 OS 隔离与网络出站控制。Anthropic 自己的红队测试（《Red-teaming Auto Mode》，2026 年 10 月 22 日，厂商自行报告）也发现生产环境监控器未能拦截超过 55% 的攻击（攻击类别详见 [Agentic 安全](09-agentic-security-and-sandboxing.md#containment-has-to-be-out-of-band)）。请务必将每一个策略门控与该章节介绍的沙箱机制配合使用。

---

## 审批洗白 <a id="approval-laundering"></a>

人类给出的审批，其可靠性完全取决于他们所看到的内容与实际执行内容之间的绑定程度。2026 年 9 月的一篇论文（arXiv 2609.38983）定义了**审批洗白（Approval Laundering）**：即编码智能体运行框架（harness）实际执行的动作与人类批准的动作不一致。该论文命名了六类审批洗白（作用域 Scope、参数 Argument、时序 Temporal、工具 Tool、委派 Delegation 和语义 Semantic），并在 Claude Code 的 `PreToolUse` 审批点对其进行了度量。通过 118 次配对重放测试验证，加密审批令牌（cryptographic approval token）消除了委派洗白以及论文中预设的时序洗白案例，但按其设计原理无法触及作用域洗白，也未能显著减少参数洗白，因为这两类偏差发生在比字段级校验器所能观察到的更低一层的进程层面。

应当构建的防护措施：

- **将审批绑定到精确的规范化动作（canonical action）**（工具、参数、目标、会话），使用哈希或签名令牌，并在执行时重新校验。
- **向人类展示实际执行的表单/命令**，而不是模型对其所做的自然语言描述。
- **让审批快速过期**，并将其作用域限定在单个会话与单个智能体身份内，使其无法被子智能体重放。
- **保留沙箱。** 即使带签名的审批也存在盲区，因此审批只能降低风险，而不能替代隔离。

---

## 时间旅行调试（状态编辑） <a id="time-travel-debugging-state-editing"></a>

标准智能体是“单向的（One-way）”。如果它们在第 3 步犯了错，整个会话通常就毁了。
- **创新点**：**状态注入（State Injection）**。人类审查者可以“回到”第 3 步的状态，修改智能体的观察结果（observation）或思考内容（thought），然后“恢复（Resume）”执行。
- **影响**：它让人类能够将智能体从错误路径上“引导（Steer）”回来，而无需从零开始。
- **编辑观察结果和计划，而不要编辑思维链（thinking）。** 在最新的 Claude 模型上，thinking 块与生成它的模型及会话强绑定，如果请求中先前的 thinking 与其前缀不再匹配，请求可能会被拒绝。正确做法是回退到检查点，编辑观察结果或书面计划，并丢弃编辑点之后生成的所有 thinking 内容，而不是改写它。

---

## 协同推理（共享草稿本） <a id="co-reasoning-shared-scratchpads"></a>

人类不再只是“裁判（Judge）”，而是成为**“搭档（Partner）”**。
- 智能体向人类展示其**草稿本（Scratchpad）**（内部思考过程）。
- 典型交互形式为：*“我计划因为事实 B 而使用工具 A。这在您看来合理吗？”*
- **收益**：在推理错误转化为实际动作*之前*将其拦截。
- **分享计划，而非原始思考过程。** 前沿 API 已不再直接返回原始思维链（CoT）：OpenAI 返回推理摘要（reasoning summaries），而在最新的 Claude 模型上，除非你主动开启返回文本的显示模式，否则 thinking 块在默认的 `display: "omitted"` 设置下返回为空。应让智能体撰写明确的计划和理由供人类审阅，并将其视为智能体对自己推理的陈述，而非内部思考的逐字转录。
- **把计划放到团队已经在使用的协作位置。** Asana 的智能体（2026 年 9 月 29 日披露）会将研究计划和已执行步骤直接发布到共享任务中，任何审阅者都可以在运行中途评论并引导方向，而只有管理员和编辑者才能将该反馈提交到智能体的永久共享内存中。

---

## 基于置信度的升级机制 <a id="confidence-based-escalation"></a>

我们为每一个会产生重大影响的步骤计算一个**不确定性分数（Uncertainty Score）**。

- 如果分数超过阈值，智能体将**自动暂停（Automatically Pauses）**并向人类操作员发送通知。
- **分数的来源已经发生了变化。** Token 对数概率（logprobs）正在从前沿 API 中消失（GPT-6 Astra 不暴露 logprobs、`temperature` 或 `top_p`，而 Anthropic 的 `2026-10-21` API 版本在所有 Claude 模型上都拒绝 `temperature`、`top_p` 和 `top_k` 参数），且模型口头表达的置信度校准极差。当前主流模式是引入一个独立的、经过校准的评分器：即一个决策模型或分类器，针对固定结果集合（继续执行、询问、升级转交）返回概率，并基于带标签的案例调优转交阈值（defer threshold）。
- **示例**：一个试图解决复杂账单争议的智能体意识到用户意图存在歧义。它停下来并说道：*“我无法 100% 确定如何处理这一具体的退款案例。请稍候，我正在请人类专家来查看。”*
- **升级转交记录是宝贵的产品数据。** Anthropic 基于 Claude Managed Agents 构建的入站销售智能体（2026 年 9 月 30 日披露）在每段对话结束时，要么引导至结账、给出快速回答，要么将完整对话*连同原因说明*一并转交给销售代表。据 Anthropic 报告（厂商数据），线索转商机率提升至两倍以上，成交周期缩短约五天，需要人工介入的对话占比大致减半。正是这个“原因（why）”字段，让升级队列成为一个反馈闭环，而不是垃圾信息堆积场。

---

## 面试题 <a id="interview-questions"></a>

### Q：如何设计一个不会让人类操作员产生“审批疲劳（Fatigue）”的 HITL 系统？

**高分回答：**
我们采用**阈值调优（Threshold Tuning）**。我们不会对每个动作都请求审批，而是仅在以下情况触发 HITL：1）高风险“写入类（Writing）”工具；2）低置信度推理步骤；3）违反业务预设“策略（Policy）”的动作。此外，我们还会为人类提供**上下文摘要（Contextual Summary）**：不展示完整日志，而是直接向其展示基于规范化动作（canonical action）而非模型描述生成的、仅一句话的“变更差异（Diff）”以说明智能体打算做什么。这将“审查认知负荷”从几分钟降低到几秒钟。在 2026 年，更大的杠杆是将常规决策转移给策略门控（如 Claude Managed Agents 的自动权限策略、OpenAI dots 的 Custom Rules），让人类只需处理例外情况。

### Q：什么是 HITL 中的“过度依赖（Over-Reliance）”风险，如何缓解？

**高分回答：**
过度依赖发生在人类开始不看日志就直接点击“Approve”的时候。这是可以量化的：在 Anthropic 的盲测研究中，人类审阅者捕获被暗中替换进去的危险命令的概率仅为 13.6%。我们通过**强制审查检查点（Forced Review Checkpoints）**（例如，人类必须在提议的计划中至少编辑一个词）或**合成错误注入（Synthetic Error Injections）**（以 1% 的概率故意向人类展示一个“错误”计划，检验他们是否能发现）来缓解这一风险。如果他们通过了“陷阱”，则继续流程；如果未通过，则会标记其需要额外培训。正因为人类的捕获率如此之低，我绝不会让人工审批成为不可逆动作的唯一控制手段：审批必须建立在沙箱和策略门控之上。

### Q：你使用一个支持放行（run）、拒绝（deny）或转交人工（defer）的分类器来门控智能体动作。你如何设定并监控转交阈值（defer threshold）？

**高分回答：**
我将其视为一个具有非对称代价的校准决策问题。在离线阶段，我会用严谨审阅者会做出的决策标注几百条真实动作样本，检查概率校准情况（0.9 是否真的意味着 90% 的准确率？），并选择使“误自动批准的预期代价（按爆炸半径加权）”等于“人工审查成本”的阈值。阈值会按动作类别区分：只读动作采用宽松阈值，写入动作采用严格阈值，而不可逆或面向外部的动作无论分数多高都一律转交人工。在上线运行阶段，我监控四个信号：转交率（突然上升意味着分布漂移或正在遭受攻击）、转交项的人工推翻率（如果人类批准了 99% 的转交项，说明阈值过紧，审阅者很快会停止认真阅读）、对自动批准动作的抽样审计（这是发现误放行的唯一途径），以及门控引入的延迟。每当模型或 Prompt 发生变更时我都会重新校准，因为新的智能体模型会改变分类器下游的动作分布。而且我绝不会将分类器当作安全边界；Anthropic 也曾明确将自家的 auto-mode 分类器描述为尽最大努力的便利层，而非安全保障。

---

## 参考文献 <a id="references"></a>
- LangChain. "Human-in-the-loop in LangGraph" (2024/2025)
- Wang, Y. Approval laundering in coding-agent harnesses, arXiv 2609.38983 (2026 年 9 月). https://arxiv.org/abs/2609.38983
- Claude Platform 发布说明（Managed Agents 自动权限策略，2026 年 9 月 10 日）. https://platform.claude.com/docs/en/release-notes/overview
- Rehberger, J. "Breaking Claude Code Opus 5 Auto Mode" (Embrace The Red, 2026 年 8 月). https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/
- Anthropic. "How Anthropic's sales team rebuilt inbound with Claude Managed Agents" (2026 年 9 月). https://claude.com/blog/how-anthropics-sales-team-rebuilt-inbound-with-claude-managed-agents
- Anthropic. "Red-teaming Auto Mode" (2026 年 10 月 22 日). https://alignment.anthropic.com/2026/red-teaming-auto-mode/
- OpenAI. "Decisions API" 指南. https://developers.openai.com/api/docs/guides/decisions
- Claude Code 更新日志（2.1.302 无头模式默认权限模式，2026 年 10 月 16 日）. https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md

---

*下一章：[Agentic 安全与沙箱隔离](09-agentic-security-and-sandboxing.md)*
