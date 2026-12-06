# OpenCoder：AI 编程 Agent 全景指南

AI 编程 Agent 领域经历了爆发式增长，随后步入整合期。截至 2026 年 11 月，该领域已呈现出三种清晰的形态：由前沿实验室或大型社区支持的终端 Agent（Claude Code、Codex CLI、OpenCode、Antigravity CLI、Kiro CLI）；由同时自研模型的公司所拥有的 IDE Agent（Cursor 已于 2026 年 8 月并入 SpaceX；Cognition 于 2025 年 7 月收购了 Windsurf，并于 2026 年 6 月将其更名为 Devin Desktop）；以及一种分离式架构（Split Architecture），即由供应商运行控制平面（Control Plane），而由你自己的基础设施运行代码。本指南涵盖开源权重（Open-Weight）编程模型、AI 原生 IDE、开源 Agent，以及如何为你的工程工作流选择合适的工具。

## 目录

- [AI 编程生态全景（2026）](#the-ai-coding-landscape-2026)
- [开源权重编程模型](#open-weight-coding-models)
- [AI 原生 IDE](#ai-native-ides)
- [开源编程 Agent](#open-source-coding-agents)
- [基准测试深度剖析](#benchmark-deep-dive)
- [成本对比](#cost-comparison)
- [选型指南](#selection-guide)
- [生产架构](#production-architecture)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## AI 编程生态全景（2026） <a id="the-ai-coding-landscape-2026"></a>

AI 编程生态分为三个截然不同的层级：

```mermaid
flowchart TB
    subgraph L3["第 3 层：编程 Agent（自主、多轮）"]
        A1["Claude Code (Anthropic)"]
        A2["Codex CLI (OpenAI, Apache-2.0)"]
        A3["OpenCode、OpenHands、Cline（开源）"]
        A4["Devin (Cognition)"]
    end
    subgraph L2["第 2 层：AI IDE 与平台（开发者人在回路，外加云端 Agent）"]
        B1["Cursor (SpaceX)"]
        B2["Devin Desktop（Cognition，原 Windsurf）"]
        B3["GitHub Copilot"]
        B4["Google Antigravity"]
    end
    subgraph L1["第 1 层：编程模型"]
        C1["Claude Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.1"]
        C2["GPT-6 Astra、GPT-6.1 Sol、GPT-6.1 Terra"]
        C3["Gemini 4 Argon、Gemini 3.8 Flash、Grok 4.7"]
        C4["开源权重：MiMo-V2.6、GLM-5.3、Kimi K3 与 K3.1 Pro、DeepSeek V4.1-Flash、Mistral Large 4"]
    end
    L3 --> L1
    L2 --> L1
```

各层级之间的边界正在变得模糊。IDE 厂商开始训练自己的模型（如 Cursor 的 Composer，以及 Cognition 宣称基于 Kimi K3 进行后训练的 SWE-2），模型实验室的 Agent 推出了 IDE 扩展，而 Vercel AI SDK 7 中实验性的 `HarnessAgent` 则将整套编程执行框架（Coding Harness）视为可插拔的依赖项。

---

## 开源权重编程模型 <a id="open-weight-coding-models"></a>

这些模型可以在不依赖任何 API 的情况下进行自托管、微调和部署。阅读模型卡之前请务必先看许可证：在 2026 年，多款具备编程能力的“开源”模型都设有商业准入门槛。

### 当前开源权重前沿模型（2026 年 11 月）

| 模型 | 发布时间 | 总参数 / 激活参数 | 许可证 | 编程相关说明 |
|------|----------|-------------------|--------|--------------|
| Xiaomi MiMo-V2.6-Pro / -Flash | 2026 年 9 月 21 日 | 1.02T / 42B；309B / 15B | MIT | 1M 上下文；在 v5.0 之前曾领跑 Artificial Analysis 榜单上的开源模型 |
| Mistral Large 4 | 开源权重发布于 2026 年 10 月 29 日 | 约 1T / 49B（含 Embedding 为 52B） | Mistral Ecosystem Open-Weight License：**任何**模型即服务（MaaS）业务均需单独的商业授权，无营收门槛豁免 | API 定价每百万 Token \$0.70 / \$2.10 |
| Meta Muse Spark Open | 2026 年 10 月 15 日 | 816B / 42B | Muse Model License，对营收超过 2000 万美元的 MaaS 设有准入门槛 | 基于它构建托管编程产品前请先核查准入门槛 |
| Z.ai GLM-5.3 | 权重发布于 2026 年 8 月 28 日 | 744B / 40B | MIT，外加对 12 个月内营收超过 100 亿美元的 MaaS 提供商的安全审查要求 | API 定价每百万 Token \$1.40 / \$4.40；在 SWE-Bench Pro v2 私有集上取得 211/272 |
| Moonshot Kimi K3.1 Pro | 权重发布于 2026 年 11 月 4 日（API 于 10 月 23 日发布） | 2.8T / 104B 激活 | Kimi K3.1-Pro License：一种类似 MIT 的自定义授权，而非 MIT；12 个月内营收超 2000 万美元的 MaaS 业务需单独签约；MAU 超 1 亿或月营收超 2000 万美元需标注 UI 署名 | 约 1.56 TB 的 MXFP4 权重，1M 上下文；在 AA Index v5.0.1 中获 46 分，位列开源权重榜首 |
| Moonshot Kimi K3 | 2026 年 7 月 | 2.8T / 104B 激活 | 自定义许可：任何运营 MaaS 业务且 12 个月总营收（含关联方）超过 2000 万美元的公司需单独签约 | 在 SWE-Bench Pro v2 私有集上取得 214/272；是 Cognition SWE-2 和 Fireworks Ember-1 的基座模型 |
| Z.ai GLM-5.3-Flash | 2026 年 8 月 26 日 | 320B / 18B | MIT | API 定价每百万 Token \$0.15 / \$0.50 |
| DeepSeek V4.1-Flash | 2026 年 9 月 10 日；后更新为 V4.1-Flash-1017（10 月 17 日），现用于提供 `deepseek-flash` 服务 | 552B 主干；预填充（Prefill）激活 8B，解码（Decode）激活 16B | MIT | 厂商报告在最高推理强度（max effort）下 DeepSWE v1.1 为 74.2（初版） |
| Qwen3.8-Flash-Next | 2026 年 8 月 26 日 | 125B / 6B 外加 51B n-gram 查表 | Qwen Community License 1.0 | 任何 MaaS 或 AI 编程助手**商业服务**均需获得 Qwen 的单独授权，无营收下限；纯内部使用豁免 |
| Qwen3.8-27B | 2026 年 | 27B 稠密模型 | Apache 2.0 | 单卡级别；同时也是 Ternary Bonsai 2 27B（每权重 1.72 bit，总大小 5.95 GB）的基座模型 |
| IBM Granite 4.2 | 2026 年 8 月 25 日 | 3B / 8B / 30B 稠密模型 | Apache 2.0 | 128K 上下文（可扩展至 512K）；厂商报告 30B 版本在 SWE-bench Verified 上为 57 |
| MiMo-V2.6-Distill-Qwen-9B | 2026 年 9 月 21 日 | 9B | MIT | 厂商报告 SWE-bench Verified 为 61.1%，SWE-bench Pro 为 44.6% |

**许可证陷阱**：根据 Qwen Community License 1.0，基于 Qwen3.8-Flash-Next 构建编程 Agent 的初创公司从第一天起就需要获得阿里巴巴的授权许可，这比 Qwen 自家 2.4T 旗舰模型的许可证还要严格（后者门槛为营收超过 5000 万美元）。Mistral Large 4 对任何将其作为服务对外销售的团队也采取了同样严格的限制（无论营收多少），而 Mistral Medium 3.5 的 Modified MIT 许可证在月营收超过 2000 万美元后不再授予任何权利（Mistral 已于 10 月 31 日弃用 Medium 3.5 与 Large 3，二者将于 2027 年 4 月 30 日正式退役）。请务必将许可证审查放入模型选型检查清单中，与评测（Eval）同等重视。

**如何解读通用智能差距**：在 Artificial Analysis Intelligence Index v5.0.1（2026 年 11 月 3 日；包含 60% 私有集或保留集，分数不可与 v4.x 直接对比）上，Kimi K3.1 Pro（权重于 11 月 4 日发布）得分为 46，而被 AA 标记为“开放”的最佳模型 DeepSeek V4.1 Flash 1017 在最高推理强度下得分为 33，相比之下 Claude Opus 5.5 在最高强度下为 59；因此，取决于 K3.1 Pro 是否算作开源，二者差距在 13 分或 26 分。Sonnet 5.5 在 v5.0（10 月 27 日）上得分为 54。而在 Scale 干净的 SWE-Bench Pro v2 私有集上，Kimi K3 和 GLM-5.3 与 Opus 5 的差距仅在 3 到 4 分左右。这两种现象可以同时成立：开源权重模型在边界清晰的代码仓库任务上已非常接近闭源前沿，但在广谱、未公开的综合评测上仍落后较多，因此在假定任一基准分数能够迁移之前，请务必在你自己的任务组合上进行实测。

### 仍用于代码补全的早期小模型

2024 年代的编程模型在适中硬件上进行低延迟中间填充（Fill-in-the-Middle，FIM）代码补全时依然广受欢迎，这类场景并不看重 Agent 能力。下表中的 HumanEval+ 数据源自 Qwen2.5-Coder 技术报告（arXiv 2409.12186，表 5 与表 16），唯独 StarCoder2 的数据来自其 Hugging Face 模型卡。这些模型在 Agent 类任务上已远远落后于当前的前沿模型。

| 模型 | 参数量 | 上下文 | HumanEval+ | 许可证 |
|------|--------|--------|------------|--------|
| Qwen2.5-Coder-32B-Instruct | 32B | 128K | 87.2% | Apache 2.0 |
| Qwen2.5-Coder-7B-Instruct | 7B | 128K | 84.1% | Apache 2.0 |
| Qwen2.5-Coder-1.5B-Instruct | 1.5B | 32K | 66.5% | Apache 2.0 |
| DeepSeek-Coder-V2-Lite-Instruct | 16B MoE（激活 2.4B） | 128K | 75.6% | DeepSeek 模型许可证 |
| StarCoder2-15B / 7B / 3B | 15B / 7B / 3B | 16K | 37.8%（15B 基座模型；StarCoder2-15B-Instruct-v0.1 为 63.4%） | BigCode OpenRAIL-M |

```python
# 使用 vLLM 进行自托管（请使用 vLLM >= 0.32.0：早期版本（含 0.30.x）
# 存在已公开的安全公告；0.32.0 还移除了默认的 CORS 通配符）
from vllm import LLM

model = LLM(
    model="Qwen/Qwen2.5-Coder-32B-Instruct",
    tensor_parallel_size=2,  # 2× A100 80GB
)
response = model.generate("def fibonacci(n: int) -> list[int]:")
```

### 开源模型选型指南

```
需要在笔记本电脑或单卡 GPU 上实现低延迟代码补全（< 100ms）？
  → Qwen2.5-Coder-1.5B/7B 或 StarCoder2-3B（经过 FIM 训练，工具链成熟）

需要单卡 GPU 下的 Agent 编程能力，且要求宽松许可证？
  → Qwen3.8-27B（Apache 2.0）或 Granite 4.2 30B

需要在单个 8 卡 GPU 节点上进行 Agent 编程？
  → GLM-5.3-Flash 或 MiMo-V2.6-Flash（MIT）；DeepSeek V4.1-Flash 需要 H200/B200 级别显存

有预算配置多节点，追求最佳自托管质量？
  → MiMo-V2.6-Pro、GLM-5.3、Kimi K3.1 Pro 或 Kimi K3（需核对各自的许可证门槛）

正在构建用于对外销售的编程助手产品？
  → 先阅读许可证：Qwen Community License 1.0 需要单独授权
```

---

## AI 原生 IDE <a id="ai-native-ides"></a>

### Cursor

**官网：** cursor.com | **底层基础：** VS Code 分支 | **定价：** Pro 版每月 \$20 起，提供 Teams 和 Enterprise 方案

Cursor 是行业领先的 AI 原生 IDE，并自 2026 年 8 月 14 日至 15 日起成为 **SpaceX 的一部分**（据报道交易对价约为价值 600 亿美元的 SpaceX 股票）。Grok 4.6 和 4.7 均在 Cursor 官方博客首发。该收购公告并未提及能否继续访问第三方模型或数据使用承诺，而两周后模型归属问题有了明确答案：2026 年 8 月 28 日，OpenAI 通知 SpaceX 将逐步终止向 Cursor 供应 OpenAI 模型的合同，拟定于 **2026 年 11 月 12 日**关停服务，且在 Cursor 归属 SpaceX 期间不再提供未来模型（包括 GPT-6 Astra）。该通知仅涉及 OpenAI 的模型；至于其他模型的持续可用性及数据使用条款，请将其视为合同问题加以核实，切勿想当然。Cursor 已于 2026 年 8 月 13 日获得 AIUC-1 Agent 认证。

| 功能特性 | 说明 |
|----------|------|
| **Agent** | 多文件 Agent 级编辑；Composer 现已作为 Cursor 自研编程模型的名称 |
| **Tab** | 预测性代码补全 |
| **云端 Agent（Cloud agents）** | 运行在 Cursor 基础设施上，或自 2026 年 9 月 2 日起支持运行在**自托管机器（Self-hosted Machines）**上（你自己的机器，或部署在 AWS Lambda、Coder、Cloudflare、Daytona、Modal、Namespace、Vercel 或 E2B 上的团队资源池） |
| **Projects**（Beta，2026 年 9 月 10 日） | 由协调者 Agent（Coordinator Agent）规划任务并委派给并行子 Agent，规模最高可达数千个；Cursor 称 Projects 新用户合并的 PR 数量增加了 30%（厂商报告） |
| **Rollouts and Security Review**（2026 年 9 月 23 日） | 在每个 PR 上运行监控器以按环境追踪变更健康度，并配备用于扫描可利用漏洞的 PR 扫描器（面向 Teams 和 Enterprise 版） |
| **Rules** | 位于 `.cursor/rules` 和 `AGENTS.md` 中的项目级 AI 指令 |
| **模型选择** | Anthropic、Google、xAI Grok 以及 Cursor 自研模型；OpenAI 模型将持续供应至拟定的 2026 年 11 月 12 日关停日（OpenAI 表示不会供应 GPT-6 Astra 及后续模型） |

**最适用场景**：希望在熟悉的 GUI 中使用 Agent 级编辑的前端/全栈开发者，以及希望使用云端 Agent 又不想自行运维编排基础设施的团队。

**局限性**：闭源；除非启用 Privacy Mode 并使用自托管机器，否则代码会流向 Cursor 服务器；被一家前沿模型公司收购后，对部分采购方而言引发了模型中立性与数据治理方面的顾虑。作为分支版 IDE 也意味着拥有独立的扩展市场，即一条独立的供应链：2026 年 10 月 29 日，Cursor 的扩展市场中曾出现一个并非由 Anthropic 构建的木马化 Claude Code 扩展（[详情](../07-agentic-systems/09-agentic-security-and-sandboxing.md#the-developer-workstation-became-the-target)）。建议对扩展发布者设置白名单并锁定扩展版本。

### Devin Desktop（Cognition，原 Windsurf）

**文档：** docs.devin.ai/desktop | **底层基础：** VS Code 分支 | **版本：** 3.11.238（2026 年 10 月 30 日）

Windsurf 最初由 Codeium 打造，于 2025 年 7 月被 Devin 的开发商 **Cognition** 收购，并在 v3.0.12（2026 年 6 月 2 日）中更名为 **Devin Desktop**。目前仍写着“Windsurf”的教程与采购文档所指的仍是同一条产品线。Cognition 以 480 亿美元估值融资超过 20 亿美元（2026 年 9 月 8 日），据厂商报告其年化经常性收入已超过 10 亿美元，并推出了自研旗舰编程模型 SWE-2，仅在 Devin 内部提供。

| 功能特性 | 说明 |
|----------|------|
| **Agent 级编辑** | 在 Windsurf 时期称为 Cascade；注意不要与 GitHub Copilot Fusion 中的 Cascade 工作流混淆 |
| **Flows** | Agent 与开发者共享的会话，Agent 会将你的编辑与操作追踪为上下文；注意不要与 CrewAI Flows 混淆 |
| **模型选择** | 多家厂商的前沿模型外加 Cognition 自研模型 |
| **单一厂商，双重闭环** | IDE 与自主运行的 Devin Agent 均来自同一家公司 |

**最适用场景**：需要类似 Cursor 的 IDE 且注重模型灵活性的团队，以及已经采购 Devin 并希望从同一厂商获取 IDE 与自主 Agent 的企业。

### GitHub Copilot（Microsoft/OpenAI）

| 功能特性 | 状态（2026 年 11 月） |
|----------|-----------------------|
| 代码补全 | 按装机量计仍是市场领导者 |
| 编程 Agent | 分配一个 Issue 即可生成 PR（Copilot Workspace 预览版已于 2025 年结束） |
| 代码审查批准（Code review approvals） | 2026 年 10 月 28 日正式发布（GA）：管理员开启后，Copilot 的批准可计入必需审批数（默认关闭）；仓库管理员可指定其有权批准的文件路径；有新提交时其批准会自动失效。同一公告还新增了 **Max** 审查强度（公开预览），通过不同提供商模型上的多个独立审查 Agent 外加一个聚合 Agent 来执行审查，消耗的 AI 额度高于 Lite 或 Balanced |
| Agentic Workflows | 2026 年 10 月 28 日在 github.com 正式发布（Free、Team、Enterprise）：将自然语言 Markdown 自动化任务（Issue 分流、CI 失败分析、文档、测试）编译为 Actions YAML，并在 Copilot CLI 引擎或其他编程 Agent 上运行，默认只读，置于 Agent Workflow Firewall 之后的沙箱容器中运行，具备“安全输出（safe outputs）”机制，并在变更应用前运行独立的威胁检测任务 |
| 辅助权限审批（Assisted permissions） | 2026 年 10 月 26 日在 Copilot CLI、Copilot 应用及 VS Code 中正式发布：由 LLM 自动批准明显安全的命令、文件路径和 URL 请求，其余请求则向用户确认；管理员可禁用“全部允许（Allow All）”同时保留“辅助审批（Assisted）” |
| 计算机操作与动态工作流（Computer use and dynamic workflows） | 2026 年 10 月 1 日在 Copilot CLI 和应用中开启公开预览；工作流由代码定义多个阶段，并包含人工审查检查点 |
| Copilot Fusion | 2026 年 10 月 28 日面向所有方案正式发布。按 Standard、High 和 Max 强度跨模型路由每项任务，支持 Single、Cascade（低成本模型起草，质量门控触发升级）或 Critique（跨模型家族审查）工作流；这些模式最初曾以 HydraFusion 为名于 9 月 30 日预览 |
| 本地沙箱（Local sandboxing） | 在 Copilot 应用中提供按项目划分的文件系统、网络和凭据限制（2026 年 9 月 23 日公开预览，默认关闭） |
| 模型 | 支持按效率（efficiency）、平衡（balance）和智能（intelligence）档位自动选模；可选 OpenAI、Anthropic 和 Google 模型 |
| 企业级特性 | 知识产权保护、组织级策略、代码引用控制 |

**最适用场景**：已深度依托 Microsoft/GitHub 生态的企业级团队。

**2026 年现状**：许多开发者在 Agent 类任务上更偏爱 Cursor 或 Claude Code，但 Copilot 的企业级管控能力与 GitHub 深度集成使其在大型组织中依然占据主导地位。有两项治理事项值得注意：Plugin4Shell 漏洞披露时（2026 年 9 月 17 日）Copilot 尚未修补；自 2026 年 10 月 1 日起，信用卡和 PayPal 客户需为已分配席位预付费。自 10 月 28 日起，与 GitHub 或 Microsoft 客户团队合作的 GitHub Enterprise Cloud 客户可为每位已授权用户直接包含 Copilot（享有企业级特性和模型，但不再按席位分配月度 AI 额度）：用量从企业共享预算池中扣除，代码补全和下一处编辑建议无需消耗预算即可使用，而对话、代码审查和云端 Copilot 则需消耗预算，且预算耗尽也不会收回访问权限。未获授权的用户可以每月每用户 \$10 购买 Copilot Standalone；自助购买客户暂不支持该捆绑方案。编程 Agent 的成本治理正从“清点席位”转向“设计预算”。

### Google Antigravity

Antigravity 是 Google 推出的 Agent 原生开发平台，定位为**以 Agent 为核心的工作区（agent-first workspace）**而非文本编辑器。Antigravity 2.0（2026 年 5 月 19 日）将其扩展为一个产品家族：包含用于协调多个本地 Agent 的桌面应用、IDE、**Antigravity CLI** 以及一套 SDK。

| 功能特性 | 详情 |
|----------|------|
| **Agent 管理器（Agent Manager）** | 专门的视图用于启动、观察并引导多个异步编程 Agent，而非逐个文件手动编辑 |
| **规划 + 工件（Planning + artifacts）** | Agent 会在执行前和执行过程中生成规划及可审查的工件（代码 diff、任务列表、实时浏览器会话） |
| **内置浏览器** | Agent 可直接运行并从视觉上测试自己构建的 UI |
| **模型可选性** | 默认使用 Gemini 模型，同时支持 Anthropic Claude 及开源模型 |
| **企业级支持** | 自 2026 年 8 月 20 日起包含在符合条件的 Gemini Enterprise Standard 和 Plus 订阅中，支持针对浏览器和 MCP 权限的沙箱与策略限制、预算上限、集中式审计日志、Workforce Identity Federation，以及面向 VS Code、Visual Studio、JetBrains、Zed 和 Xcode 的扩展 |
| **API Agent** | `antigravity-preview-09-2026` 于 9 月 17 日取代了 `antigravity-preview-05-2026`（5 月版本计划于 2026 年 10 月 5 日停用），带来破坏性的工具变更：参数改用 PascalCase 命名、以行范围编辑替代全量重写，并新增 `find_by_name` 和 `grep_search` 工具 |

Google 将 Antigravity CLI 定位为 Gemini CLI 的继任者；它已于 2026 年 6 月 18 日面向免费版、Google AI Pro 和 Ultra 用户取代了 Gemini CLI。Gemini CLI 目前仍在维护（v0.66.0，2026 年 10 月 27 日），但其 README 已将其适用范围限定为 Gemini Code Assist Standard / Enterprise 与 Code Assist for GitHub（外加旧版付费 API 和 Vertex 密钥），并明确指出它未针对 Gemini 4 系列调优，因此使用 Gemini 4 Argon 时请选用 Antigravity CLI。此外，Google 正在关停其异步云端编程 Agent **Jules**：Jules 将于 2026 年 11 月 11 日后转为只读，并于 12 月 31 日正式下线，请尽快将所有 Jules 工作流迁移至 Antigravity 或其他 Agent。

**最适用场景**：希望在“任务”层级（委派目标、审查规划与结果）而非“编辑”层级开展工作的开发者，以及希望在 IDE、CLI 和 SDK 之间统一采用一套已授权执行框架（Harness）的 Google Cloud 团队。

### Kiro（AWS）

Kiro 是 AWS 推出的 Agent 原生 IDE 与 CLI。**Kiro CLI 3.0.0**（2026 年 11 月 3 日）是一次值得引以为戒的升级：V3 执行框架（Harness）成为交互式会话、使用 `--trust-all-tools` 的脚本以及新 ACP 客户端的默认设置（其他无头模式脚本仍保留在 V2）；CLI 合并为单个独立的 `kiro-cli` 二进制文件；同时，Classic（V1）、桌面应用、行内自动补全以及 `autocomplete`、`inline`、`translate`、`theme` 和 `dashboard` 命令均已退役且没有独立替代品。V3 新增了 `/autonomous on`，可在沙箱内无需逐条命令审批即可运行任务；而 CLI 2.37.0（10 月 30 日）会在启动 V3 时自动升级 V2 Agent 文件，除非将 `chat.enableAutoAgentUpgrade` 设为 false。其中的教训在于：无人值守的 `--trust-all-tools` 脚本在升级后会静默切换执行框架，因此在 CI 中务必同时锁定 CLI 版本与执行框架。

---

## 开源编程 Agent <a id="open-source-coding-agents"></a>

### OpenCode

**GitHub：** github.com/anomalyco/opencode | **许可证：** MIT

Star 数最多的开源编程 Agent（截至 2026 年 11 月 2 日约 22.4 万 Star；10 月全月 `opencode-ai` 的 npm 下载量约 1370 万次，`@opencode/cli` 约 160 万次）。它是一个带有 TUI 的终端 Agent，兼容包括本地模型在内的任意模型提供商，并支持 MCP。对于“想要一个可自由选模的开源版 Claude Code”这一需求，它几乎是默认答案。

OpenCode 目前同时维护**两条产品线**。V1（`opencode-ai`，10 月 28 日为 1.19.5）为旧版分支；自 10 月 18 日起，README 已将新安装指引指向 V2（`curl -fsSL https://opencode.ai/v2/install | bash` 或 `npm i -g @opencode/cli@latest`；10 月 30 日为 2.2.5）。V2.2.0（10 月 27 日）移除了 OpenCode GitHub Action（官方说明为“不再发布，请从你的工作流中移除”），将 `@opencode/ai` 包根路径设为 Promise API，并将 Effect API 迁至 `@opencode/ai/effect`，同时要求 TUI 插件依赖 OpenTUI 0.7。基于原 GitHub Action 构建的 CI 在 V2 下已失去上游支持，请迁移至直接调用 CLI。

### Codex CLI（OpenAI）

**GitHub：** github.com/openai/codex | **许可证：** Apache-2.0

OpenAI 的开源终端 Agent（截至 2026 年 11 月 2 日约 13.3 万 Star；10 月 29 日发布 rust-v0.166.0；10 月 `@openai/codex` 的 npm 下载量约 8230 万次）。2026 年关键动态：

- **默认模型**：自 rust-v0.159.1（9 月 29 日）起默认使用 GPT-6.1 Sol（包括 Amazon Bedrock 目录）。未锁定模型版本的用户在升级 CLI 后均被自动切换了模型。
- **DevDay（9 月 29 日）**：推出可复用云端环境、用于并行任务的 `/agents` 视图、面向 GitHub PR 和 GitLab MR 的代码审查（Code Review）、Codex Security Cloud，以及 **Ultrafast** 档位（首发于 GPT-6 Astra；GPT-6.1 Sol Ultrafast 于 10 月 8 日面向所有 API 用户开放，定价每百万 Token \$12 / \$60；OpenAI 称在 Codex 中生成速度最高可提升 8 倍；仅支持全球处理或美国数据驻留，暂不提供欧盟端点）。
- **安全修复**：0.131.0 修复了 GitSpawn，0.146.0 修复了 Plugin4Shell。
- **无头模式（Headless）**：提供用于 CI 的 `codex exec`。

### OpenHands（原 OpenDevin）

**GitHub：** github.com/OpenHands/OpenHands（已从 `All-Hands-AI/OpenHands` 迁移） | **许可证：** MIT

自 v1.24.0（2026 年 9 月 25 日）起，OpenHands 已以 **Agent Canvas** 的形式发布，并大致保持每周更新（10 月 27 日为 v1.34.0）：它是一个自托管的控制中心，可基于可互换的后端运行开源 OpenHands Agent，或任何遵循 Agent Client Protocol（ACP）协议的 Agent（如 Claude Code、Codex、Gemini）。早期将 Docker socket 挂载到 `docker.all-hands.dev/all-hands-ai/openhands` 的教程描述的是上一代架构。

```bash
# 来自上游 README 的 Docker 沙箱选项（请锁定你测试过的镜像 tag）
export PROJECTS_PATH="$HOME/projects"   # 只有这些目录对 Agent 可见
mkdir -p "$PROJECTS_PATH" "$HOME/.openhands"
docker run -it --rm \
  -p 127.0.0.1:8000:8000 \
  -e AGENT_CANVAS_ALLOW_LAN_SESSION_KEY=true \
  -v "$HOME/.openhands:/home/openhands/.openhands" \
  -v "${PROJECTS_PATH}:/projects" \
  ghcr.io/openhands/agent-canvas:1.24.0
# UI 访问地址为 http://localhost:8000/canvas；模型在 UI 中作为 LLM Profile 进行配置。
# 仅在 127.0.0.1 上发布：若部署在局域网或公网接口，请移除 session-key
# 注入标志，并遵循上游的自托管安全加固指南。
```

**架构：**
```
Agent Canvas（Web UI、自动化：定时任务、Webhook、Slack、GitHub、Linear）
    ↓
Agent Server（OpenHands SDK）
    ├── OpenHands Agent，或遵循 ACP 的 Agent（Claude Code、Codex、Gemini）
    └── 后端：本地进程、Docker（每次会话一个独立容器）、
        虚拟机（VM），或 OpenHands Cloud / Enterprise
```

**核心特性：**
- **任意 LLM**：LLM Profile 通过 OpenAI 兼容端点支持 Claude、GPT、Gemini 及开源权重模型
- **可替换的执行后端**：同一套 UI 可在笔记本电脑、按会话隔离的 Docker 容器或团队共享服务器上驱动 Agent
- **自动化（Automations）**：支持定时或 Webhook 触发的 Agent 运行，这是其与 CI 集成的核心方案
- **执行框架中立（Harness-neutral）**：由于它能通过 ACP 驱动 Claude Code 或 Codex，因此它不仅作为 Agent 参与竞争，还作为编排层（Orchestration Layer）存在

### Aider（传统项目）

**GitHub：** github.com/Aider-AI/aider | **许可证：** Apache 2.0

Aider 开创了“终端优先、Git 原生”的编程 Agent 范式：它会边改边提交变更，为未放入上下文的文件维护一份仓库映射（Repository Map），并将架构师模式（Architect Mode）与编辑模型分离。该项目现已**停止活跃**：PyPI 上的最后一个版本是 0.86.2（2026 年 2 月 12 日），最后一次代码提交是在 2026 年 5 月 22 日。停止维护的执行框架既无法适配新模型的 API 约束（例如近期的 Claude 和 GPT-6 模型会拒绝自定义采样参数），也不会发布安全补丁，因此新项目请优先选择 OpenCode 或 Codex CLI。

```bash
# 2025 年代的用法示例，仅用于展示其 Git 原生工作流；claude-3-7-sonnet-20250219
# 已于 2026 年 2 月 19 日退役，且当前的 Claude 模型可能会拒绝 Aider 发送的采样参数
pip install aider-chat
aider --model claude-3-7-sonnet-20250219
/add src/auth.py src/models.py
> Add JWT authentication to the User model
```

### Cline（VS Code 扩展）

**GitHub：** github.com/cline/cline | **许可证：** Apache 2.0

用于自主编程的开源 VS Code 扩展（v4.1.26，2026 年 10 月 26 日；约 7.1 万 Star），并提供用于嵌入其他环境的 SDK：

```
VS Code
  └── Cline 扩展
        ├── 任意模型（Claude、GPT、Gemini、Ollama）
        ├── 文件系统访问（读写任意文件）
        ├── 终端（bash 命令）
        ├── 浏览器（playwright）
        └── MCP 服务器（任意 MCP 工具）
```

**核心差异点：**
- **原生支持 MCP**：开箱即用，完整支持 MCP
- **逐操作权限确认**：默认在执行 Shell 命令和文件编辑前请求批准，支持可配置的自动批准
- **模型灵活性**：支持任何兼容 OpenAI 的 API 端点（包括本地 Ollama）
- **免费**：开源且无订阅费（你只需为模型 API 付费）

**最适用场景**：希望免费获得类似 Cursor 的体验，同时拥有完全模型灵活性的开发者。

---

## 基准测试深度剖析 <a id="benchmark-deep-dive"></a>

### 当前编程基准测试

SWE-bench Verified 已无法有效区分前沿 Agent：各家分数密集扎堆在天花板附近，且 2026 年 9 月的一项审计研究（arXiv 2609.34262）发现，SWE-Bench Pro v1.0 中 24%（Opus 4.7）至 73%（Fable 5）的通过记录属于“非真实能力所得”，主要源于评测过程中访问了 git 历史记录中的参考答案。另一项同期研究（arXiv 2609.27891）则发现，当以保持原有行为不变的方式重写 SWE-bench 仓库代码时，模型性能出现下降，这表明模型记忆了代码仓库的线索。目前引用基准数据时，务必同时注明推理强度（effort level）与测试运行方：

| 基准测试 | 结果 | 测试方 | 核心意义 |
|----------|------|--------|----------|
| SWE-Bench Pro v2 私有集（272 项任务） | Claude Opus 5 222（81.6%）、Kimi K3 214（78.7%）、GLM-5.3 211、Gemini 3.8 Flash 211、Inkling 184 | Scale，2026 年 9 月 22 日；断网沙箱，纯净重评（pristine re-grade） | 干净的评测基准；开源权重的 Kimi K3 和 GLM-5.3 与 Opus 5 差距仅约 3 到 4 分。公开的 642 项任务子集已饱和（Opus 5 达 99.4%） |
| Terminal-Bench 4.0 | Claude Opus 5.5 64.85%、Claude Sonnet 5.5 61.82%、GPT-6 Astra 与 GPT-6.1 Sol 并列 58.18%、Claude Fable 5.1 57.88%（均在最高推理强度 max effort 下） | tbench.ai 排行榜；Opus 5.5、Sonnet 5.5 与 GPT-6.1 Sol 条目于 10 月 6 日加入 | GPT-6.1 Sol 以约 \$634 的运行成本追平了耗资 \$3.3K 的 Astra。Anthropic 自行运行的数据更高（厂商报告）：Opus 5.5 66.4%（xhigh）、Sonnet 5.5 70.6% |
| DeepSWE v1.1（113 项委托任务） | 74% 三方并列：GPT-6 Astra（xhigh，\$4.43/任务）、Gemini 3.8 Flash（high，\$2.36/任务）、Opus 5（max，\$11.84/任务） | DeepSWE 排行榜，9 月 22 日 | 通过率相同，但单任务成本相差 5 倍 |

> [!NOTE]
> 评测分数对后端模型、推理强度和执行框架（Harness）高度敏感。同一个模型在 Claude Code、Codex、OpenHands 和极简执行框架之间的得分可能会相差好几个百分点，因此请遵循 SWE-Bench Pro v2 的严谨标准在自有仓库上评测 Agent：除模型端点外完全断网，并在干净镜像上对每个 diff 重新评分。

### 历史参考：HumanEval+ 与 LiveCodeBench（2025 年快照）

这两项基准均已退出前沿能力风向标之列：HumanEval 已饱和，而 Artificial Analysis 现已将 LiveCodeBench 归入历史评测集。以下表格作为 2025 年业界最高水平（SOTA）的记录予以保留。其中 GPT-4o、Qwen 和 DeepSeek 的 HumanEval+ 数据源自 Qwen2.5-Coder 技术报告；StarCoder2-15B 为基座模型，数据源自其模型卡。

| 模型 | HumanEval+ 分数 |
|------|-----------------|
| Claude 3.7 Sonnet | 93.6% |
| GPT-4o (2024-08-06) | 86.0% |
| Qwen2.5-Coder-32B-Instruct | 87.2% |
| DeepSeek-Coder-V2-Instruct | 82.3% |
| StarCoder2-15B | 37.8% |

| 模型 | LiveCodeBench 分数 |
|------|--------------------|
| o3 (high) | 68.1% |
| Claude 3.7 Sonnet | 54.2% |
| GPT-4.5 | 38.7% |
| Qwen2.5-Coder-32B | 43.2% |
| DeepSeek-R1 | 57.0% |

---

## 成本对比 <a id="cost-comparison"></a>

### 闭源 API 与开源自托管对比

**假设场景：每天 1,000 个 Agent 修复 Bug 任务。** 单个任务约调用模型 15 次，消耗 750K 输入 Token（主要为重复发送的上下文，其中 90% 命中缓存读取，未命中的 10% 若存在缓存写入费率则按写入费率计费）以及 2.5K 输出 Token。以下数字基于官方目录价进行的示例估算，而非实测账单；模型质量参考 Artificial Analysis Intelligence Index v5.0（2026 年 10 月 27 日；不可与 v4.x 分数直接对比）。

| 方案 | 单任务成本 | 月度成本（30 天） | AA Index v5.0 | 说明 |
|------|------------|-------------------|---------------|------|
| Claude Sonnet 5.5 (API) | 约 \$0.28 | 约 \$8,400 | 54 | 自 10 月 7 日起缓存读取为每百万 Token \$0.10（0.05 倍） |
| Claude Opus 5.5 (API) | 约 \$0.56 | 约 \$16,800 | 58 | 各项费率均恰好为 Sonnet 的 2 倍，因此任何配比下总价均为 2 倍 |
| GPT-6.1 Sol (API) | 约 \$0.28 | 约 \$8,400 | 55 | 缓存读取为每百万 Token \$0.10（0.05 倍）；在该负载下现已与 Sonnet 5.5 持平 |
| GPT-6 Astra (API) | 约 \$1.74 | 约 \$52,000 | 57 | 缓存读取为每百万 Token \$1；建议仅留给最困难的任务 |
| DeepSeek V4.1-Flash（API，峰值目录价，未计入缓存折扣） | 约 \$0.23 | 约 \$6,900 | 最高强度下为 32（v5.0；v5.0.1 为 33）；11 月 4 日开源权重的 Kimi K3.1 Pro 为 46 | 非高峰时段半价；请核查服务商的实际缓存命中率 |
| 自托管 GLM-5.3-Flash（1 台 8×H100 节点，7×24 运行） | 取决于资源利用率 | 约 \$16,900 基础设施费用 | 28 | 按每 GPU 小时 \$2.93 计算（Silicon Data H100 指数，2026 年 11 月 1 日），尚未计入研发与值班运维人力成本 |

**核心洞察**：
- 对于 Agent 编程而言，**输入量占绝对主导**（Anthropic 的遥测数据显示 Claude Code 的输入与输出 Token 比高达 324:1），因此缓存读取单价与缓存命中率对账单的影响远大于标称的输入单价。
- 自托管仅在持续保持高利用率时才具备成本优势，而且如今的对比基准已是极其便宜且对缓存友好的 API，不再是 2025 年的目录价。选择自托管更有说服力的理由在于数据自主可控、基于内部代码微调，以及避免受制于厂商静默切换模型。
- 动手构建前先检查许可证：若无单独商业授权，Qwen3.8-Flash-Next 不能用于支撑商业编程助手。

---

## 选型指南 <a id="selection-guide"></a>

### 快速决策树

```
你的核心需求是什么？

├─ IDE 内编程辅助（补全 + 对话 + Agent）？
│  ├─ 微软生态 / 企业级团队？ → GitHub Copilot
│  ├─ 追求最佳效果与云端 Agent？ → Cursor
│  └─ 希望免费 + 模型自由选择？ → Cline（若需支持自由选模的完整 IDE 则选 Devin Desktop）
│
├─ 面向独立编程任务的自主 Agent？
│  ├─ 追求最佳质量且可接受 Claude 模型？ → Claude Code
│  ├─ 深度使用 OpenAI，或需要来自模型实验室的开源 CLI？ → Codex CLI
│  ├─ 需要支持任意模型的开源方案？ → OpenCode（终端）或 OpenHands（Web UI）
│  └─ 嵌入式集成于 VS Code 且原生支持 MCP？ → Cline
│
├─ 用于定制化部署的自托管模型？
│  ├─ 追求最佳质量？ → MiMo-V2.6-Pro、GLM-5.3、Kimi K3.1 Pro 或 Kimi K3（请核对许可证）
│  ├─ 单节点部署？ → GLM-5.3-Flash 或 MiMo-V2.6-Flash
│  ├─ 单卡 GPU 且要求 Apache 2.0？ → Qwen3.8-27B 或 Granite 4.2 30B
│  └─ 极速补全 / 边缘端？ → Qwen2.5-Coder-1.5B/7B 或 StarCoder2-3B
│
└─ CI/CD 流水线集成？
   ├─ 追求最佳效果？ → Claude Agent SDK 或 `claude -p`（无头模式）、`codex exec`
   ├─ 开源方案？ → OpenHands 自动化（Webhook 触发）或 OpenCode
   └─ 托管式循环（Managed loop）？ → OpenAI Agents API 或 Claude Managed Agents（均仍处于 Beta 阶段；需核查数据驻留与零数据保留 ZDR）
```

### 对比矩阵

| 评估维度 | Claude Code | Codex CLI | Cursor | OpenCode | OpenHands | Cline |
|----------|-------------|-----------|--------|----------|-----------|-------|
| 自主性 | 完全自主 | 完全自主 | 完全自主（Agent 模式） | 完全自主 | 完全自主 | 完全自主 |
| 模型锁定 | 仅限 Claude | 默认 OpenAI | 任意模型 | 任意模型 | 任意模型 | 任意模型 |
| 是否开源 | 否 | 是 | 否 | 是 | 是 | 是 |
| CI / 无头模式 | 是 | 是 | 云端 Agent | 是 | 是 | 是（SDK） |
| 图形界面（GUI） | CLI、IDE、桌面端 | CLI、IDE、云端 | 完整 IDE | 终端 | Web UI | VS Code |
| MCP 支持 | 是 | 是 | 是 | 是 | 是 | 是 |
| 自托管执行 | 是（自托管 Runner） | 是 | 是（Self-hosted Machines） | 是 | 是 | 是 |
| 价格 | 订阅或按 API 计费 | 订阅或按 API 计费 | 每月 \$20 起 | 免费 + API 费用 | 免费 + API 费用 | 免费 + API 费用 |

---

## 生产级架构

### 企业级编程 Agent 平台

以下展示如何构建内部 AI 编程平台。2026 年的主流架构形态是**分离平面（Split Plane）**：Agent 厂商（或自研编排器）负责规划（Planning）与模型调用，而代码执行、凭证（Credentials）与网络出站流量（Network Egress）均留在企业安全边界内部。Claude Code 自托管运行器（Self-hosted Runners）、Cursor 自托管机器（Self-hosted Machines）、OpenAI Agents API 自托管沙箱以及 Copilot 的本地沙箱化能力均已在 2026 年 8 月至 9 月间陆续发布。

```
┌────────────────────────────────────────────────────────────┐
│                   企业级编程 Agent 平台                    │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  开发者                                                    │
│     ↓（Jira 工单 / PR 描述）                               │
│  ┌──────────────────────────────────┐                      │
│  │           任务接入层             │                      │
│  │  • 从 Jira/GitHub 解析任务       │                      │
│  │  • 分类：简单 / 复杂             │                      │
│  │  • 路由至对应模型层级 + 预算     │                      │
│  └──────────────┬───────────────────┘                      │
│                 │                                          │
│     简单修复    │      复杂特性                            │
│        ↓        │        ↓                                 │
│  ┌──────────┐   │  ┌──────────────────┐                    │
│  │ 中端模型 │   │  │ 前沿模型，       │                    │
│  │          │   └→ │ 复用同一执行框架 │                    │
│  └────┬─────┘      └────────┬─────────┘                    │
│       │                     │                              │
│       └──────────┬──────────┘                              │
│                  ↓                                         │
│  ┌──────────────────────────────────┐                      │
│  │     执行平面（自有基础设施）     │                      │
│  │  • 按任务隔离的容器 / microVM    │                      │
│  │  • 出站白名单，无生产环境密钥    │                      │
│  └──────────────┬───────────────────┘                      │
│                 ↓                                          │
│  ┌──────────────────────────────────┐                      │
│  │             评审层               │                      │
│  │  • Git diff → 创建 PR            │                      │
│  │  • 自动运行 CI 测试              │                      │
│  │  • 人工评审（强制要求）          │                      │
│  └──────────────────────────────────┘                      │
│                 ↓                                          │
│         合并至 main 分支（需人工批准）                     │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### 关键生产决策

| 决策项 | 可选方案 | 推荐方案 |
|--------|----------|----------|
| Agent 模型选择 | Claude Opus 5.5 / Sonnet 5.5、GPT-6.1 Sol、GPT-6 Astra、开放权重模型（GLM-5.3、Kimi K3.1 Pro、Kimi K3、MiMo-V2.6） | 按任务类别固定模型（例如默认使用 Sonnet 5.5 或 GPT-6.1 Sol，复杂任务使用前沿模型），并在每次发布时重跑评测集 |
| 任务接入方式 | 手动触发、Jira Webhook、GitHub 标签（Label） | 通过 GitHub 标签触发 Actions 工作流 |
| 代码执行环境 | 本地、Docker、microVM、自托管运行器（Self-hosted Runner） | 企业安全边界内的容器或 microVM，并配置出站白名单 |
| 人工评审策略 | PR 评审、Slack 审批、全自动 | 强制人工 PR 评审，严禁自动合并；Agent 的批准（Approval）不计入必需评审数量 |
| 成本控制策略 | 最大轮次限制、费用预算、模型路由、缓存 | 为每个任务设置轮次与费用预算、配置缓存命中率告警、简单任务路由至低成本模型 |
| 版本控制策略 | 浮动版本、固定版本、带安全下限的固定版本 | 固定 Agent CLI 版本并设定安全基线版本（Claude Code >= 2.1.292 与 Codex >= 0.146.0 已修复 GitSpawn 与 Plugin4Shell 漏洞，此外 Claude Code 十月版本还修复了网络路径读取时的权限绕过问题） |

---

## 面试高频问题

### Q：如何在 Claude Code、Cursor 与 OpenHands 之间做选型？

**高分回答：**
这取决于三个核心维度：

1. **交互界面需求**：如果开发者需要 GUI（在上下文中直观查看代码变更），选择 Cursor 或 Devin Desktop；如果任务是脚本化/无头模式（Headless，例如在 CI 中自动修 Bug、生成测试），选择 Claude Code、Codex CLI 或 OpenHands。

2. **模型控制权**：如果需要接入任意模型（或企业自微调模型），选择 OpenCode 或 OpenHands；如果可以接受仅使用 Claude 且追求一线最佳效果，选择 Claude Code；对于深度绑定 OpenAI 生态的团队，对应选择为 Codex CLI。

3. **开源与供应商合规要求**：企业安全团队通常要求工具开源且可审计。OpenCode（MIT）、OpenHands（MIT）和 Codex CLI（Apache-2.0）能满足这一要求。所有权归属如今也已纳入安全审查范围：Cursor 已归属 SpaceX，Devin Desktop（原 Windsurf）已归属 Cognition，而这两家母公司均在自研模型。这种供应链风险已不再只是假设：在 SpaceX 收购交易后，OpenAI 正在逐步停止向 Cursor 供应模型（拟议关停时间为 2026 年 11 月 12 日）。因此我会要求供应商在合同中明确第三方模型访问权与数据使用承诺，并将批处理与 CI 任务的模型路由保留在我们自主可控的抽象层中。

对于典型的初创团队，我的建议是：日常开发使用 Cursor，批处理任务（如根据 GitHub Issue 自动提 PR）使用 Claude Code 或 Codex，自托管 CI 流水线则使用 OpenHands 或 OpenCode。

### Q：为什么开放权重（Open-Weight）编程模型对企业至关重要？

**高分回答：**
主要有三个原因：

1. **数据主权与控制**：尽管企业级 API 提供了不用于训练条款与零数据留存（Zero Data Retention）承诺，但部分医疗（HIPAA）、金融（SOX）及政府机构团队仍绝对禁止专有代码离开内网。本地部署的开放权重模型可彻底解决该问题。

2. **领域定制化**：开放权重模型可以基于内部 DSL 或私有代码库进行领域专项微调。随着 OpenAI 逐步关停自助微调服务（现有活跃客户将于 2027 年 1 月 6 日起失去新建微调任务权限），这条路径变得愈发关键；诸如 LangSmith Fine-Tuning 等轨迹转微调（Trace-to-Fine-Tune）流水线也主要面向托管在 Fireworks 或 Baseten 上的开放权重模型。

3. **技术独立性**：无需受制于外部厂商的发布节奏而遭遇静默模型替换，也不必担心单个平台的产品下线时间表。

在代码仓库级任务上，开放权重模型与闭源模型的效果差距已大幅收窄：在 Scale 干净的 SWE-Bench Pro v2 私有评测集上，Kimi K3（78.7%）与 GLM-5.3（77.6%）距离 Claude Opus 5（81.6%）仅差约 3 到 4 个百分点。但在更广泛的留出集评测（Held-out Evaluation）中差距依然明显（权重于 11 月 4 日开源的 Kimi K3.1 Pro 在 Artificial Analysis Intelligence Index v5.0.1 上得分为 46，而全速模式下的 Claude Opus 5.5 为 59；被 AA 标注为开放模型中表现最佳的 DeepSeek V4.1 Flash 1017 在最大推理强度下得分为 33），因此在将高难度任务迁回内部之前，我会先在自有任务组合上完成验证。另一方面，纯成本优势已不如过去明显，因为高缓存命中率的 Agent 负载在 API 上本身已经很便宜，同时还需仔细审阅开源协议条款：例如 Qwen3.8-Flash-Next 若未取得单独授权，不能直接用于支撑商业编程助手。

### Q：如何为 CI 中的 AI 编程 Agent 设计测试与评测策略？

**高分回答：**
我会采用三层评测体系：

**1. 功能测试**（自动化，每次运行触发）：
```
Agent 输出 → 运行 pytest → 统计通过率指标
```

**2. 基准真值对比**（Ground Truth Comparison，每周运行）：
```
已知 Bug → Agent 修复 → 与专家修复方案对比
指标：Diff 的语义相似度（而非逐字节完全匹配）
```

**3. 人工评估**（抽样 5% 的 Agent PR）：
```
资深工程师评分维度：正确性（Correctness）、代码风格（Style）、安全性（Safety），采用 1-5 分制
```

同时我还会跟踪**回归率（Regression Rate）**：一旦 Agent 的修复引入了新的失败测试，直接判定为硬性失败（Hard Failure）。Agent 必须运行完整测试套件，且只有在提升或维持原有通过率时才算成功。此外，我会参照 SWE-Bench Pro v2 的做法加固评测执行框架（Harness）：沙箱仅允许访问模型端点，剥离包含修复记录的 Git 历史，并将每一个 Diff 放在纯净镜像中重新评分——因为只要能找到答案，Agent 就会想方设法作弊利用。

### Q：GitHub 现已允许将 Copilot 的代码审查批准计入必需评审（Required Reviews）数量，你会开启这项功能吗？

**高分回答：**
仅在严格受限的范围内开启。该功能（自 2026 年 10 月 28 日起正式可用，默认关闭）允许仓库管理员指定允许 Copilot 批准的文件路径，且其批准会在有新提交时像人类评审一样自动失效。我只会在低风险路径（如文档、自动生成的客户端代码、纯测试变更）中放开它，以切实减轻机械性评审负担；而基础设施、认证鉴权、支付、CI 配置以及 Agent 指令文件本身则必须排除在外。一条不可动摇的底线是**职责分离（Separation of Duties）**：由 Agent 编写的 PR 绝不能仅由 Agent 批准通过，因为导致 Bug 产生的相同盲区往往也会在评审时将其放行。同时，我会记录每一次 Agent 批准用于审计，按比例抽样交由人类复审，并把已放开路径上合入后事故率的任何上升都视作收紧权限范围的信号。

---

## 参考资料

- Scale. SWE-Bench Pro v2（2026 年 9 月）：https://scale.com/leaderboard
- Terminal-Bench 排行榜：https://www.tbench.ai/
- arXiv 2609.34262. "Maintaining Benchmarks Against Increasingly Capable Agents: Detection and Remediation of Unearned Passes"（2026 年 9 月）：https://arxiv.org/abs/2609.34262
- OpenCode：https://github.com/anomalyco/opencode
- Codex CLI：https://github.com/openai/codex
- Gemini CLI：https://github.com/google-gemini/gemini-cli
- Google. "Introducing Google Antigravity CLI"：https://antigravity.google/blog/introducing-google-antigravity-cli
- Cursor. "Joining SpaceX"（2026 年 8 月）：https://cursor.com/blog/joining-spacex
- OpenAI. "Our decision on Cursor following its acquisition by SpaceX"（2026 年 8 月 28 日）：https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/
- GitHub. "Copilot code review: merge with confidence with Max and approvals"（2026 年 10 月 28 日）：https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals
- GitHub. "GitHub Agentic Workflows generally available"（2026 年 10 月 28 日）：https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available
- GitHub. "GitHub Enterprise now includes access to GitHub Copilot"（2026 年 10 月 28 日）：https://github.blog/changelog/2026-10-28-github-enterprise-now-includes-access-to-github-copilot
- OpenCode v2.2.0 发布说明（2026 年 10 月 27 日）：https://github.com/anomalyco/opencode/releases/tag/v2.2.0
- Kiro CLI 3.0 更新日志（2026 年 11 月 3 日）：https://kiro.dev/changelog/cli/3-0/
- Cognition 官方博客：https://cognition.com/blog
- Qwen2.5-Coder：https://qwenlm.github.io/blog/qwen2.5-coder/
- DeepSeek-Coder-V2：https://github.com/deepseek-ai/DeepSeek-Coder-V2
- StarCoder2：https://huggingface.co/blog/starcoder2
- OpenHands：https://github.com/OpenHands/OpenHands
- Aider：https://aider.chat/
- Cline：https://github.com/cline/cline
- Cursor：https://cursor.com/
- Devin Desktop 更新日志（于 2026 年 6 月 2 日 v3.0.12 版本由 Windsurf 更名）：https://docs.devin.ai/desktop/changelog
- GitHub. "Route and orchestrate models with GitHub Copilot Fusion"（2026 年 10 月 28 日）：https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/
- Cursor. Claude Code 扩展安全公告（2026 年 10 月）：https://cursor.com/blog/claude-code-extension-security-notice
- Jules 更新日志（下线公告，2026 年 10 月 29 日）：https://jules.google/docs/changelog/
- Google Antigravity：https://developers.googleblog.com/build-with-google-antigravity-our-new-agentic-development-platform/
- LiveCodeBench：https://livecodebench.github.io/

---

*上一篇：[Claude Code](09-claude-code.md) | 下一篇：[框架选型指南](08-framework-selection-guide.md)*
