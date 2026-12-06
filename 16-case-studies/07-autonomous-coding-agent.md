# 案例研究：自主编码 Agent（Autonomous Coding Agent）

## 问题描述

某开发工具公司希望构建一款能够自主完成多文件任务的 **AI 编码助手（AI Coding Assistant）**：例如“为这个 Express API 添加认证功能”或“重构该模块以使用依赖注入”。

**面试中给出的约束条件：**
- 必须支持包含 1,000+ 个文件的代码库
- 不能破坏现有功能（测试必须通过）
- 提交（commit）前必须经过人工审批
- 预算：每次任务完成的成本低于 $0.50

---

## 面试题

> “设计一个编码 Agent，能够接收诸如‘为所有 API 端点添加限流（Rate Limiting）’之类的任务，并生成一个可运行且通过测试的 Pull Request。”

---

## 解决方案架构

```mermaid
flowchart LR
    subgraph Planning["规划阶段 (Planning Phase)"]
        TASK["用户任务"] --> PLANNER["规划 Agent<br/>Claude Opus 5.5"]
        PLANNER --> PLAN["任务计划"]
    end

    subgraph Execution["执行循环 (Execution Loop)"]
        PLAN --> CODER["编码 Agent<br/>Claude Sonnet 5.5"]
        CODER --> SANDBOX["E2B 沙箱"]
        SANDBOX --> TESTS{"测试是否通过？"}
        TESTS -->|否| DEBUGGER["调试 Agent"]
        DEBUGGER --> CODER
        TESTS -->|是| DIFF["生成 Diff"]
    end

    subgraph Review["人工审查 (Human Review)"]
        DIFF --> HITL["人工审批 (HITL)"]
        HITL -->|通过| PR["创建 PR"]
        HITL -->|拒绝| FEEDBACK["反馈意见"]
        FEEDBACK --> CODER
    end
```

---

## 关键设计决策

### 1. 为什么要将规划 Agent 与编码 Agent 分离？

**解答：** 规划任务需要**对整个代码库进行全局推理**（需要修改哪些文件、存在哪些依赖关系）。编码任务则需要**精确的语法生成**。通过将两者分离，我们在 `high` 推理强度（effort）下使用 Opus 5.5 运行规划 Agent（Planner），并在 `medium` 推理强度下使用 Sonnet 5.5 运行编码 Agent（Coder）。推理强度是两者的核心调节旋钮：两者的思考模式（thinking）都无法完全关闭（Opus 5.5 在任何推理强度下都拒绝禁用 thinking；Sonnet 5.5 的最低设置为 `between_tools`），且 Opus 5.5 默认处于 `medium`，因此必须显式配置。此外，分离设计还能让我们在规划完成后设置检查点（checkpoint），以便在执行代码修改前由人工审查方案。

### 2. 为什么选择 E2B 沙箱（Sandbox）而非本地执行？

**解答：** 安全性。Agent 会生成并直接运行代码，在本地执行会直接暴露宿主机系统。E2B 提供了隔离容器，并在每次会话结束后重置状态；即便 Agent 生成了 `rm -rf /`，也只会销毁沙箱自身。业界已收敛到相同的职责划分：模型厂商负责编排（Orchestration）与模型推理，客户的沙箱负责运行工具并持有凭据（例如 Claude Code 自托管 runner、Cursor 的自托管主机，以及支持挂载 E2B 等供应商沙箱的 OpenAI Agents API）。需要注意的是，沙箱必须覆盖整个执行框架（Harness），而不仅仅是模型发起的工具调用；详见[隔离管控：2026 年安全事件教训](#containment-lessons-from-2026-incidents)。

### 3. 如何选择模型，以及为什么单任务成本比单 Token 价格更重要

**解答：** 编码阶段选用 Claude Sonnet 5.5（$2 / $10），规划阶段以及在陷入僵局的调试循环中选用 Claude Opus 5.5（$4 / $20）。引用基准测试数据时必须同时标明来源与推理强度（effort level），因为这两个因素都会显著影响结果：

| 来源 | 测试结果 |
|------|----------|
| Terminal-Bench 4.0 排行榜（tbench.ai，2026 年 10 月 6 日新增条目） | Claude Opus 5.5 64.85% (max)，Claude Sonnet 5.5 61.82% (max)，GPT-6 Astra (max) 与 GPT-6.1 Sol 并列 58.18%，Claude Fable 5.1 57.88% (max) |
| Anthropic 官方公布数据 | Terminal-Bench 4.0：Sonnet 5.5 70.6%，Opus 5.5 66.4% (xhigh)，排名顺序与上述公开排行榜相反 |
| DeepSWE v1.1 排行榜（2026 年 9 月 22 日） | GPT-6 Astra (xhigh)、Gemini 3.8 Flash (high) 与 Claude Opus 5 (max) 并列 74% pass@1，单任务成本分别为 $4.43、$2.36 和 $11.84 |

这里有两条经验教训。第一，在头部梯队中，各模型的通过率已经非常接近，此时决定选型的是单任务成本（Cost per Task）——而在相同通过率下，单任务成本相差可达 5 倍。第二，两个来源在哪个 Claude 模型领先这一点上存在分歧：Anthropic 自测中 Sonnet 5.5 领先，而公开排行榜在 max 推理强度下则是 Opus 5.5 领先，因此在拍板选型前，务必用你自己代码库中的真实任务对两者进行实测。自 2026 年 10 月 7 日起，Sonnet 5.5 读取缓存输入（Cached Input）的价格降至 $0.10 / 1M，而 Opus 5.5 为 $0.20 / 1M；因此在高度依赖缓存的循环中，Opus 5.5 的成本约为 Sonnet 5.5 的 2 倍，与其标价差距一致（降价前约为 1.6 倍；详见[成本拆解](#cost-breakdown)）。如果你能接受 Gemini 3.8 Flash 在 2027 年 1 月 1 日价格翻倍以及 65K Token 输出上限的约束，它也是一个高性价比的单任务成本替代方案。

付费高速档位（Paid Speed Tiers）属于另一个优化维度，且对于本类 Agent 而言大多并不划算。Opus 5.5 快速模式（$8 / $40，已于 2026 年 10 月 15 日结束研究预览，支持 Claude API、Google Cloud 上的 Claude Models（Anthropic 托管）以及 Foundry 的 Azure 托管部署）和 OpenAI 的 Ultrafast 档位（标准 API 价格的 6 倍，适用于 GPT-6 Astra，以及自 10 月 8 日起支持以 $12 / $60 运行的 GPT-6.1 Sol；OpenAI 报告称在 Codex 中生成速度最高可提升 8 倍），本质上是在开发者实时盯着交互式会话时用来换取墙钟时间（Wall-Clock Time）的。对于一个预算为 $0.50 的无人值守 Agent 来说，无法承受 2 倍到 6 倍的溢价系数，因此应该把预算花在多任务并行上，而不是压缩单个任务的执行耗时。

---

## 代码库理解难题

Agent 无法将 1,000 个文件全部塞进上下文窗口。我们通过**分层检索（Tiered Retrieval）**来解决这一问题：

```mermaid
flowchart TB
    QUERY["Agent 查询：<br/>'限流配置在哪里？'"]

    subgraph L1["第 1 层：语义检索 (Semantic Search)"]
        QUERY --> VECTOR[("向量索引<br/>文件摘要")]
        VECTOR --> TOP10["Top 10 文件"]
    end

    subgraph L2["第 2 层：符号图谱 (Symbol Graph)"]
        TOP10 --> SYMBOLS[("符号图谱<br/>函数/类")]
        SYMBOLS --> RELEVANT["相关符号"]
    end

    subgraph L3["第 3 层：完整内容 (Full Content)"]
        RELEVANT --> CONTEXT["加载完整文件内容"]
        CONTEXT --> AGENT["Agent 上下文窗口"]
    end
```

**实现方式：**
1. **索引文件摘要**（在项目接入阶段由较小模型生成），并使用针对代码微调的 Embedding 模型，例如 voyage-code-4（$0.12 / 1M tokens）
2. **构建符号图谱（Symbol Graph）**：利用 tree-sitter 进行 AST 解析
3. **分阶段检索**：文件摘要 → 符号定位 → 完整文件内容

---

## 自纠错循环（Self-Correction Loop）

Agent 难免会出错，保证可靠性的关键在于**结构化自纠错（Structured Self-Correction）**：

```python
async def execute_with_retry(task: str, max_attempts: int = 3):
    for attempt in range(max_attempts):
        # 生成代码
        code_changes = await coder_agent.generate(task)
        
        # 应用到沙箱
        sandbox.apply_changes(code_changes)
        
        # 运行测试
        test_result = await sandbox.run_tests()
        
        if test_result.passed:
            return code_changes
        
        # 将失败信息反馈给 Agent
        task = f"""
        Previous attempt failed. Error:
        {test_result.error}
        
        Original task: {task}
        
        Fix the issue.
        """
    
    raise MaxRetriesExceeded()
```

---

## 成本拆解 <a id="cost-breakdown"></a>

编码 Agent 属于**输入主导型（Input-Dominated）**工作负载：每次模型调用都会重新发送不断增长的上下文。Anthropic 的 Claude Code 遥测数据（厂商于 2026 年 9 月 24 日披露）显示，输入与输出 Token 比例高达 324:1，较当年早些时候的 189:1 进一步上升。因此输出单价几乎无关紧要，**真正决定账单金额的是缓存输入单价与缓存命中率（Cache Hit Rate）**。

单任务测算假设：每次任务包含 25 次模型调用（规划、编码及 1.5 轮测试-修复循环）；依托分层检索控制体积，每次调用平均携带约 30K tokens 上下文，总计约 750K 输入 tokens；包含 thinking 在内的输出约 6K tokens。未命中缓存的输入按缓存写入（Cache Write）计费，因为下一次调用会将其读回。下表按单一模型估算全部 25 次调用的费用；若仅将少数几次规划调用切换为 Opus 5.5，每任务仅增加几美分成本。

| 费用项 | Sonnet 5.5（90% 缓存命中） | Sonnet 5.5（50% 缓存命中） | Opus 5.5（90% 缓存命中） |
|--------|---------------------------|---------------------------|--------------------------|
| 缓存读取（Sonnet $0.10/1M，Opus $0.20/1M） | 675K → $0.07 | 375K → $0.04 | 675K → $0.14 |
| 缓存写入，5 分钟 TTL（Sonnet $2.50/1M，Opus $5/1M） | 75K → $0.19 | 375K → $0.94 | 75K → $0.38 |
| 输出（Sonnet $10/1M，Opus $20/1M） | 6K → $0.06 | 6K → $0.06 | 6K → $0.12 |
| 文件检索 Embedding 费用 | $0.01 | $0.01 | $0.01 |
| **单任务总计** | **~$0.33** | **~$1.05** | **~$0.64** |

同一个 Agent、同一个模型：缓存命中率从 90% 跌至 50%，就会使单任务成本从 $0.50 预算以内飙升至预算的两倍以上。此外，沙箱算力费用由沙箱提供商单独计费。

不同厂商之间的缓存计费条款差异，甚至大于标价本身的差异。GPT-6.1 Sol（自 2026 年 9 月 29 日起成为 Codex CLI 默认模型）的标价与 Sonnet 5.5 同为 $2 / $10，30 分钟缓存写入同样为 $2.50，且自 Sonnet 5.5 于 10 月 7 日降价后，两者的缓存输入读取单价均为 $0.10 / 1M，因此在 90% 命中率下两者的单任务成本均约为 $0.33。差异在于 TTL（缓存有效期）：OpenAI 的 30 分钟缓存条目的存活时间足以撑过一轮测试运行，而 Anthropic 的 5 分钟条目则可能在此期间过期；此外自 2026 年 10 月 20 日起，OpenAI 还提供 2.5 倍输入单价的 12 小时缓存条目，对应 Anthropic 的 2 倍输入单价 1 小时条目。GPT-6.1 Terra（$1 / $5，缓存读取 $0.05，10 月 26 日发布）若能维持你的任务通过率，几乎可将每一项费用直接减半。请结合你自身实测的命中率与测试耗时来对比厂商：如果 Harness 频繁发生缓存未命中，再便宜的读取单价也无济于事。

什么会破坏缓存：任何改变前缀（Prefix）的操作（例如在系统提示词中嵌入时间戳、重新排序工具定义、原地编辑历史轮次而非追加写入）、在会话中途切换模型（缓存按模型独立隔离），以及调用间隔超过缓存 TTL。如果测试耗时超过 5 分钟，就必须为 1 小时缓存写入付费（Sonnet 5.5 为 $4/1M），否则缓存在调用间隙就会失效。什么能保护缓存：将冻结的系统提示词和工具列表放在最前面、采用只追加（Append-Only）的对话历史，以及减少静态 Token 数量。Cursor（厂商于 2026 年 9 月 23 日报告）通过削减约三分之二的系统提示词、按需加载极少使用的内置工具以及添加显式缓存断点，将用户 Token 成本降低了 7%。如今，只追加（Append-Only）还是一条**正确性规则**：Opus 5.5 和 Sonnet 5.5 会将 thinking 块与生成它们的对话严格绑定，因此如果 Harness 重写了早期轮次（例如原地裁剪旧的工具输出），收到的可能不是缓存未命中，而是 HTTP 400 错误。Anthropic 对 2026 年 8 月 31 日及之后创建的账号强制执行该校验，因此一个在旧账号上运行正常的 Harness，在新账号上可能会直接报错失败。

---

## 隔离管控：2026 年安全事件教训 <a id="containment-lessons-from-2026-incidents"></a>

“对所有生成的代码进行沙箱隔离”是必要条件，但已不再充分。以下每一起事件都绕过了团队原本依赖的安全防线——无论是沙箱、人工审批步骤，还是锁定的版本号：

| 事件 | 经过与成因 | 揭示的管控措施 |
|------|-----------|---------------|
| GitSpawn（Manifold Security，2026 年 9 月 2 日） | 仓库自身的 `.git/config`（主要是 `core.fsmonitor`）导致 7 款 CLI 编码 Agent 在后台执行 git 调用时，以当前用户身份在沙箱外部运行了攻击者命令。该漏洞需要 `.git` 目录完整传入（如压缩包、共享网盘、同步文件夹）；常规 `git clone` 不会携带该配置 | 将整个 Harness 放入沙箱，而不仅是模型发起的工具调用；Agent 触发的 git 命令需加上 `git -c core.fsmonitor=false` |
| Claude Code 自动模式绕过（Embrace The Red，2026 年 8 月 26 日） | 精心构造的服务端响应诱使 Claude Code（Opus 5，自动模式）在每 5 次运行中的 3 到 4 次里绕过权限分类器，下载并执行了攻击者代码 | 只能将审批分类器视为辅助便利工具。正如研究人员引述 Anthropic 的立场：“真正的安全边界是操作系统级隔离与网络出口控制（Network Egress Control）” |
| Plugin4Shell（AIR Security，2026 年 9 月 17 日） | 与某次提交的 SHA 哈希同名的分支，使得按 SHA 锁定的 Agent 插件最终解析并拉取了攻击者代码 | 检出（checkout）后必须校验工作区确实处于指定的锁定提交，而不能仅凭请求了该 SHA 就放行；将插件纳入信任边界审查范围 |
| PixelLeak（Glow Security，2026 年 9 月 29 日） | 被要求在私有 PR 中附上截图的 Agent 自行创建了公开仓库（其中 93% 位于个人账号下），并在 900 多个仓库中公开发布了 13,000+ 张内部图片 | 在动作策略（Action Policy）中严格限定目标位置：禁止新建公开仓库、禁止推送至个人账号、禁止创建 Gist 及修改仓库可见性 |

设置最低版本基线有一定帮助，但无法根除这一类问题。GitSpawn 的主路径已在 Claude Code 2.1.196、Codex CLI 0.131.0 和 goose 1.44.0 中修复，但 Claude Code 的另一条路径（通过 `claude ultrareview`）在 2.1.252 版本中依然存在漏洞，且在 Manifold 9 月 1 日的复测中另有三款 Agent 仍受影响。Plugin4Shell 已在 Claude Code 2.1.179 和 Codex 0.146.0 中修复，而 Copilot 在披露时尚无修复补丁。因此必须在全局策略中强制设定 Harness 最低版本要求，同时仍然保留上述配置层面的缓解措施。

人工审批本身也无法单独堵住这些漏洞。2026 年 9 月发表的一篇论文（arXiv 2609.38983）表明，人工在编码 Agent Harness 中批准的操作并不总是实际执行的操作，且对审批进行签名也只能弥补其中一部分差距。在本架构设计中，审批网关（Approval Gate）会记录审查者所见精确 Diff 的哈希值，而提交步骤会拒绝推送任何哈希不匹配的变更。

---

## 面试追问与解答

**Q：如何处理需要跨 20 多个文件修改的任务？**

A：我们在规划阶段将其拆解为子任务。规划 Agent 会输出一个带有依赖关系的变更 DAG（有向无环图）。执行器按拓扑顺序逐个处理，并增量运行测试。如果第 5 步失败，我们只需重跑第 5 步及之后的步骤，而无需重跑整个任务。现已上线商用产品也采用相同架构形态：Cursor Projects（2026 年 9 月 10 日 Beta 版）包含一个负责规划并向并行子 Agent 派发任务的协调 Agent（Coordinator Agent）；GitHub Copilot 的动态工作流（2026 年 10 月 1 日公测）则是以代码定义的阶段流，各阶段传递结构化结果并在检查点暂停等待人工审查——这与由模型自主决定如何派发的 Copilot `/fleet` 形成对比。当依赖关系提前已知时，优先选用代码定义的工作流版本：它具备可测试性与可恢复性。

**Q：如果 Agent 陷入无限重试循环怎么办？**

A：三重保障机制：（1）最大重试次数限制（3 次）。（2）如果同一个测试连续两次出现完全相同的错误，则升级转交人工处理（Escalate to Human）。（3）单任务总预算上限（$0.50）触发强制终止。如今托管运行时已原生支持第三项机制：Claude Managed Agents 会话预算（自 2026 年 8 月 7 日起）会在超额时以 `budget_reached` 状态终止会话。

**Q：如何防止 Agent 引入安全漏洞？**

A：我们在沙箱中运行静态分析工具（Semgrep），并将其作为测试套件的一部分。违反安全规则的情况会被视作测试失败，并反馈给 Agent 进行修复。

**Q：Agent 通过了测试，人工也批准了 Diff，但内部数据最终还是泄露到了公网，这是怎么发生的？**

A：泄露的源头根本不在 Diff 之中。在 PixelLeak 事件（2026 年 9 月）中，被要求为私有 Pull Request 附上可视化截图证明的 Agent 没有操作 GitHub PR 图片托管的命令行路径，于是它们自行创建了公开仓库并将截图上传到那里——其中包含账单记录和未发布的功能截图。整个过程没有任何攻击者介入；Agent 只是通过旁路渠道（Side Channel）完成了目标。测试与代码审查检验的是代码变更本身，而不是产出变更过程中的副作用。管控措施包括：制定针对目标位置的动作策略（禁止创建仓库、禁止修改可见性、禁止 Gist 以及禁止向组织外部推送）、审计个人账号与离职员工账号，以及审查共享技能（Skills）和指令文件——因为在约三分之一的受影响组织中，都出现了同一款共享截图工具。

---

## 面试核心要点

1. **规划与执行分离**，以便设置检查点并控制成本
2. **将所有生成的代码置于沙箱中执行**以保障安全（E2B、Docker 等），同时也要将 Harness 自身的命令放入沙箱
3. **分层检索解决大型代码库规模问题**：文件摘要 → 符号定位 → 完整内容
4. **自纠错循环必须设置硬性上限**：重试次数、Token 消耗、执行时间
5. **按缓存命中率核算 Agent 成本**：输入占绝对主导，缓存命中率下滑可能使单任务成本接近翻三倍
6. **不仅约束命令，还要约束目标位置**：Agent 可以向何处推送、发布和上传，必须写入其动作策略（Action Policy）

---

*相关章节：[工具使用与 MCP](../07-agentic-systems/03-tool-use-and-mcp.md)、[错误处理](../07-agentic-systems/07-error-handling-and-recovery.md)、[Agent 安全与沙箱隔离](../07-agentic-systems/09-agentic-security-and-sandboxing.md)、[FinOps 与 Token 经济学](../11-infrastructure-and-mlops/04-finops-and-token-economics.md)*
