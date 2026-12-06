# 2026 年工具使用与计算机操控 Agent 全景图

AI Agent 与外部世界交互的方式已经发生了翻天覆地的变化。在 2024 年，“工具使用（Tool Use）”还只是指模型输出一个 JSON 函数调用，再由你的后端执行。而今天，我们已经拥有了完备的自主 Agent，它们能够克隆代码仓库、执行 Shell 命令、通过屏幕截图操控桌面，并在 WhatsApp 上给你发消息——所有这一切都通过 MCP 等标准化协议进行编排。本章将梳理这些工具、它们的架构，以及区分它们的关键设计决策。

## 目录

- [生态全景](#ecosystem-overview)
- [分类体系](#category-taxonomy)
- [OpenClaw：现象级个人 AI Agent](#openclaw-the-viral-personal-ai-agent)
- [OpenHands：自主软件开发 Agent](#openhands-autonomous-developer-agent)
- [Open Interpreter：本地代码执行](#open-interpreter-local-code-execution)
- [Claude Computer Use：基于视觉的自动化](#claude-computer-use-vision-based-automation)
- [Claude Code：终端 Agent](#claude-code-the-terminal-agent)
- [IDE Agent：Cursor、Devin Desktop、Cline](#ide-agents-cursor-devin-desktop-cline)
- [对比矩阵](#comparison-matrix)
- [市场趋势与采用现状（2026）](#market-trends-and-adoption-2026)
- [系统设计面试视角](#system-design-interview-angle)
- [面试高频问题](#interview-questions)
- [参考资料](#references)

---

## 生态全景 <a id="ecosystem-overview"></a>

2026 年的工具使用生态已经收敛为五大部署类别，每一类都针对不同程度的自主性、安全性与集成深度进行了优化。MCP 服务器与消息桥接器则是串联它们的基础管道：

```
+-----------------------------------------------------------------------+
|                        2026 工具使用生态全景                          |
+-----------------------------------------------------------------------+
|                                                                       |
|  +-------------------+  +-------------------+  +-------------------+  |
|  |  本地 AGENT       |  |  云端 AGENT       |  |  IDE AGENT        |  |
|  |  (LOCAL AGENTS)   |  |  (CLOUD AGENTS)   |  |  (IDE AGENTS)     |  |
|  |  OpenClaw         |  |  Claude Code      |  |  Cursor           |  |
|  |  Open Interpreter |  |  OpenAI Codex     |  |  Devin Desktop    |  |
|  |  OpenHands (本地) |  |  OpenHands Cloud  |  |  Cline            |  |
|  |  OpenCode         |  |  Devin (云端)     |  |  GitHub Copilot   |  |
|  +-------------------+  +-------------------+  +-------------------+  |
|                                                                       |
|  +-------------------+  +-------------------+  +-------------------+  |
|  |  计算机操控       |  |  MCP 服务器       |  |  消息通道 AGENT   |  |
|  |  (COMPUTER-USE)   |  |  (MCP SERVERS)    |  |  (MESSAGING)      |  |
|  |  Claude 计算机与  |  |  10,000+ 服务器   |  |  OpenClaw (多平台)|  |
|  |  浏览器工具集     |  |  TS SDK v1：约2.46|  |  基于 MCP 桥接的  |  |
|  |  Gemini 3.8 Flash |  |  亿次 npm 下载    |  |  自定义机器人     |  |
|  |  Copilot (预览版) |  |  (2026 年 10 月)  |  |                   |  |
|  +-------------------+  +-------------------+  +-------------------+  |
|                                                                       |
|  +-------------------+  +------------------------------------------+  |
|  |  托管运行框架     |  |  持久化 AGENT（独立 VM 与专属身份）      |  |
|  |  (MANAGED HARNESS)|  |  (PERSISTENT AGENTS)                     |  |
|  |  Claude Managed   |  |  OpenAI dots、Meta Muse、                |  |
|  |  Agents、OpenAI   |  |  Copilot Autopilot（非公开预览）、       |  |
|  |  Agents API       |  |  Cursor Projects（Beta）                 |  |
|  +-------------------+  +------------------------------------------+  |
+-----------------------------------------------------------------------+
```

2026 年的核心洞察在于：这些类别正在加速融合。Claude Code 是一个运行在本地的云端 Agent；OpenClaw 是一个连接云端 LLM 的本地 Agent；Cursor 是一个 IDE Agent，但其云端 Agent（原 Background Agents）如今也可以运行在你自己的机器上。截至 2026 年 9 月，前沿实验室已开始将 Agent 运行框架（Harness）本身作为托管运行时出售，而消费级产品则开始为每个 Agent 配备独立的计算机和专属身份。类别之间的界限正在模糊，真正重要的是底层的**架构模式**（将在下一章详细阐述）。

---

## 分类体系 <a id="category-taxonomy"></a>

### 1. 本地 Agent（自托管、用户完全控制）

运行在用户自有硬件上的 Agent。LLM 推理调用可以发往云端，但 Agent 进程、记忆与工具执行均在本地完成。

**核心特性：**
- 拥有用户机器的完整文件系统访问权限
- 持久化记忆存储在本地（SQLite、JSON、Markdown）
- 用户拥有全部数据；无供应商锁定
- 安全责任完全由运维/操作者承担

**代表产品：** OpenClaw、Open Interpreter、本地部署的 OpenHands，以及开源终端运行框架如 OpenCode（MIT 协议，截至 2026 年 11 月初在 GitHub 约有 22.4 万颗星）。

### 2. 云端 Agent（供应商托管、API 驱动）

运行在供应商托管云环境中的 Agent。代码执行发生在沙箱化的虚拟机或容器中。

**核心特性：**
- 沙箱执行（Sandboxed Execution，如 Docker、Firecracker 虚拟机、E2B）
- 无本地文件系统访问权限（基于克隆的仓库工作）
- 由供应商负责扩缩容、安全隔离与基础设施运维
- 按用量计费或采用订阅制定价

**代表产品：** Claude Code（云端模式）、OpenAI Codex（自 2026 年 9 月 29 日 DevDay 起支持可复用云环境）、Devin、OpenHands Cloud。Google Jules 正在逐步下线（2026 年 11 月 11 日后转为只读，12 月 31 日关闭），这也提醒我们应将托管编程 Agent 封装在可随时切换指向的抽象接口之后。

沙箱如今也不再必须由供应商提供。Claude Code 自托管 Runner（Team 与 Enterprise 版，v2.1.224，2026 年 8 月）、Cursor Self-hosted Machines（2026 年 9 月 2 日）以及 OpenAI Agents API 的自托管环境，均在保留供应商控制平面的同时，将工具执行、凭据和出站流量（Egress）留在客户网络边界之内。

### 3. IDE Agent（编辑器集成、上下文感知）

直接嵌入代码编辑器中的 Agent。它们对项目结构、当前打开的文件和编辑器状态具备深度理解。

**核心特性：**
- 与编辑器 UI 深度集成（行内 Diff、Tab 补全）
- 基于 Embedding 或 AST 解析实现代码库索引
- 可在分支上异步工作的后台 Agent
- 针对开发者工作流高度优化，而非面向通用自动化

**代表产品：** Cursor（Agent Mode、云端 Agent、Projects）、Devin Desktop（原 Windsurf）、Cline、GitHub Copilot、Google Antigravity（一个产品家族：包含 Antigravity 2.0 多 Agent 应用、IDE、CLI 和 SDK；自 2026 年 8 月 20 日起捆绑纳入符合条件的 Gemini Enterprise 订阅）。Antigravity CLI 现已成为 Google 的通用终端 Agent：Gemini CLI（v0.66.0，2026 年 10 月 27 日）限定用于 Gemini Code Assist Standard/Enterprise 以及 Code Assist for GitHub，其 README 也明确说明未针对 Gemini 4 模型进行优化。AWS 的 Kiro（Agentic IDE 与 CLI）也体现了同样的运行框架更迭：Kiro CLI 3.0.0（2026 年 11 月 3 日）将 V3 运行框架设为交互式会话、`--trust-all-tools` 脚本及新 ACP 客户端的默认框架，同时淘汰了桌面端应用和行内自动补全功能（详见[编程 Agent 指南](../09-frameworks-and-tools/10-opencoderguide.md#kiro-aws)）。

**固定托管 Agent 版本。** Google 于 2026 年 9 月 17 日使用 `antigravity-preview-09-2026` 替换了 `antigravity-preview-05-2026`，仅提前约三周发出通知（计划于 10 月 5 日下线）。内置工具参数从 snake_case 改为 PascalCase，文件编辑也改为基于行范围的替换，导致任何在本地执行内置工具或解析其调用的代码全部失效。务必固定带日期的 Agent 版本号，并在 CI 中对工具 Schema 进行契约测试。

### 4. 计算机操控 Agent（基于视觉、GUI 驱动）

像人类一样与软件交互的 Agent：通过查看屏幕截图并执行点击操作。

**核心特性：**
- 模型观察屏幕截图，决策鼠标与键盘动作
- 可操作任意应用程序（无需 API）
- 延迟较高（每次“截图-动作”的模型往返约需 1-3 秒；批量动作现在可以在单次往返中打包多个步骤）
- 出于安全考虑必须运行在沙箱环境中（VM + VNC）

**代表产品：** Claude 计算机与浏览器工具集（2026 年 8 月 19 日 GA）、Gemini 计算机操控（2026 年 10 月 30 日 GA；文档推荐使用 `gemini-3.8-flash`，并将 `gemini-4-argon` 列为能力最强的选项）、OpenAI Agents API 中通过 OpenAI 托管浏览器提供的计算机操控（自 2026 年 9 月 29 日起公开预览）以及通过 Responses API 在 GPT-6.1 Terra 上提供的计算机操控（10 月 26 日发布，每百万 Token \$1/\$5）、GitHub Copilot 计算机操控（2026 年 10 月 1 日公开预览），以及原版 Python Open Interpreter 的 Computer API。

浏览器变体正越来越多地面向**无障碍树（Accessibility Tree）元素引用**而非原始像素进行定位，这不仅能抵御页面布局偏移，还能大幅减少误点击。而对于桌面应用程序，像素坐标仍然是兜底方案。

### 5. 托管与持久化 Agent（供应商运行框架、自有身份）

这是最新的一类形态，也是彻底改变系统设计问题的品类。供应商不再仅仅交付模型端点，而是直接托管运行整个 Agent 循环，同时消费级产品为每个 Agent 配备专属的云端计算机、独立身份以及审批策略。

**核心特性：**
- 供应商运行包含持久化会话、工具执行、上下文压缩（Compaction）与故障恢复在内的完整运行框架
- 每个 Agent 拥有独立的 VM 或沙箱，通常还具备专属的登录身份
- 采用声明式审批规则，替代逐次调用的弹窗确认
- 按会话或用量计费，部分场景下按交易抽成计费

**代表产品：**

| 产品 | 状态（2026 年 11 月） | 值得借鉴的设计细节 |
|---------|--------------------------|------------------------------|
| Claude Managed Agents | Beta；近期新增预算控制（8 月 7 日）、`ant apply`（9 月 3 日）与自动审批策略（9 月 10 日），现已支持在 Google Cloud 上运行于 Claude | 会话消费上限触发 `budget_reached` 时自动暂停；服务端评估的自动权限策略；通过 `ant apply` 与提交的 `claude-lock.json` 实现 Agent 即代码（Agents-as-Code） |
| OpenAI Agents API | 公开 Beta（9 月 10 日）；自 10 月 9 日起，托管沙箱仅在活跃轮次期间计费 | 托管 Codex 运行框架；按源站（Per-Origin）划分的浏览器审批；凭据在带外输入，绝不进入模型输入上下文；仅支持美国数据驻留，发布时暂不支持零数据保留（ZDR） |
| Amazon Bedrock Managed Agents（由 OpenAI 驱动） | 公开预览（9 月 29 日） | 按 Agent 分配独立 IAM 角色，支持 CloudTrail 审计日志，运行时与推理均留在 AWS 内部 |
| OpenAI dots | 9 月 29 日发布（面向 Pro、Business Premium） | 每个 Agent 配备一台云端计算机；空闲时可执行只读调研；通过自定义规则（Custom Rules）配置允许、拦截或需审批动作；使用已保存密码而不将其暴露给模型 |
| Meta Muse | 9 月 8 日上线（消费级） | 运行在专用云端 VM 中；Meta 表示预计将通过对交易收取小额费用盈利 |
| Microsoft Copilot Autopilot（原 Scout） | 非公开预览（9 月底） | 在客户租户内部拥有独立身份、记忆与计算机 |
| Anthropic Claude Duet | 研究预览（10 月 21 日；面向美国 Pro、Max 与 Ultra 开放候补名单，暂不支持 Team 或 Enterprise） | 运行在 Claude Opus 5.5 上的独立云端计算机与浏览器（不可自选模型）；发送消息、支付（每次购买生成一次性虚拟卡）、签署或删除前会请求确认，即使获得批准也会拦截证券交易和跨账户资金划转；直接消耗套餐用量额度，不额外收费 |

**面试核心要点：** 一旦 Agent 拥有了自己的 VM、收件箱和凭据，真正的难点就不再是单次任务完成率，而是多租户隔离（Tenancy）、Agent 身份体系、审批策略与紧急熔断开关（Kill Switches）。

---

## OpenClaw：现象级个人 AI Agent <a id="openclaw-the-viral-personal-ai-agent"></a>

### 产品概述

OpenClaw 是由奥地利开发者 Peter Steinberger 创建的自托管开源个人 AI 助手。它最初于 2025 年 11 月以“Clawdbot”之名发布，并于 2026 年 1 月更名为 OpenClaw。它在不到五个月的时间内从 0 爆发式增长至 34.6 万 GitHub 星标，并于 2026 年 3 月 3 日超越 React 成为 GitHub 上星标数最多的软件项目。

**关键数据（2026 年 5 月）：**
- 346,000+ GitHub 星标
- 320 万活跃用户
- 500,000+ 运行中实例
- ClawHub 上超过 44,000 个社区技能（Skills）
- 项目官网月访问量 3,800 万次
- 24+ 种即时通讯平台集成

截至 2026 年 11 月初，该仓库已拥有约 39.4 万颗星标与 8.3 万次 Fork。该项目现由独立的 501(c)(3) 非营利组织 **OpenClaw Foundation** 托管，不设付费层级、托管服务或代币；其 README 将 OpenAI 描述为“捐赠者，而非所有者（a donor, not an owner）”。版本发布采用双轨制：按日历版本号发布的构建（9 月 30 日为 2026.9.7）以及项目视为 LTS 长期支持线的仅限 Gateway 的扩展稳定版构建（10 月 2 日为 2026.8.35）。代码采用 MIT 许可证。关于架构的完整细节，请参阅 [OpenClaw 深度解析](03-openclaw-deep-dive.md)。

### 工作原理

OpenClaw 的架构包含六个核心组件：

```
+-------------------------------------------------------------------+
|                        OpenClaw 架构                              |
+-------------------------------------------------------------------+
|                                                                   |
|  +-----------+     +-----------+     +----------+                 |
|  |  Gateway  |---->|  LLM      |---->| Runtime  |                 |
|  |  (网关)   |     |  (大脑)   |     | (工具集) |                 |
|  +-----------+     +-----------+     +----------+                 |
|       ^                  |                |                       |
|       |                  v                v                       |
|  +-----------+     +-----------+     +----------+                 |
|  | Channels  |     | SOUL.md   |     | Skills   |                 |
|  | (24+通道) |     | (身份层)  |     | (44K+插件)|                 |
|  +-----------+     +-----------+     +----------+                 |
|                          |                                        |
|                          v                                        |
|                    +-----------+                                  |
|                    | Memories  |                                  |
|                    | (持久化)  |                                  |
|                    +-----------+                                  |
+-------------------------------------------------------------------+
```

**1. Gateway（网关）：** 消息的入口与出口层。支持连接 WhatsApp（通过 Baileys）、Telegram、Discord、Slack、Signal、iMessage、Microsoft Teams、Matrix 以及其他 16 个以上平台。同时支持私聊（DM）和基于 `@提及` 激活的群聊。

**2. LLM（大脑）：** 在设计上保持模型无关（Model-Agnostic）。支持 OpenAI（近期版本新增了 GPT-6 Astra 与 GPT-6.1 Sol）、Claude（包括 Fable 5.1）、Gemini、Meta Muse Spark 1.3、DeepSeek，或通过 Ollama 运行的本地模型。模型完全由用户选择，架构本身对此无耦合。

**3. Agent Runtime 与核心工具：** OpenClaw 的嵌入式 Agent 循环将模型与核心工具（`read`、`write`、`edit` 和 `exec`，以及浏览器、消息等工具）连接起来，且始终受工具策略约束。LLM 生成代码或命令，运行时负责写入与执行——这就是 Agent 的“双手”。（README 致谢了 Mario Zechner 的 pi agent toolkit；当前文档描述了一个由 OpenClaw 自有维护的单一运行时，同时 Codex 或 Claude 等外部运行框架也可作为插件替换接入。）

**4. SOUL.md（身份层）：** 一个纯 Markdown 文件，用于定义 Agent 的性格、沟通风格、价值观和行为护栏（Guardrails）。在会话启动时加载并注入系统提示词（System Prompt）。每个 Agent 实例首先读取的都是 `SOUL.md`；它通过“读取自身而成型（reads itself into being）”。

**5. Skills（插件系统）：** 赋予 Agent 新能力的扩展机制。ClawHub 上已存在超过 44,000 个社区技能。技能遵循 AgentSkills 规范，可以随项目打包内置、存放在工作区本地，或进行全局安装。

**6. Memories（持久化上下文）：** 存储在本地的长期记忆。Agent 会在跨对话中持续积累关于用户的上下文。结合 `SOUL.md`，这使得每个 Agent 在所有消息平台上都能保持一致的人格与记忆连贯性。

### 工作区文件

| 文件 | 用途 |
|------|---------|
| `SOUL.md` | Agent 的人格、语气、价值观与护栏 |
| `AGENTS.md` | 操作指令，外加用于定义本地工具约定的 Tools 章节 |
| `USER.md`、`IDENTITY.md` | 可选的用户画像模型；Agent 的名称与人设细节 |
| `MEMORY.md`、`memory/YYYY-MM-DD.md` | 经过整理的长期记忆与每日日志，建立索引以支持记忆检索 |

早期版本曾使用 `HEARTBEAT.md` 来配置定时自主动作。当前版本已将其淘汰：心跳（Heartbeat）指令与 Cron 定时任务现统一存储在 Gateway 的自动化状态中，运行 `openclaw doctor --fix` 即可迁移旧版文件。

### 安全隐患

OpenClaw 的爆发式增长速度远远甩开了安全实践的建设。2026 年 2 月，SecurityScorecard 的 STRIKE 团队统计发现，有超过 13.5 万个 OpenClaw 实例暴露在公网上，其中许多仍采用默认配置。ClawHub 技能市场缺乏严格的安全审查：技能本质上是 Markdown 加上可选的 TypeScript，极易创建与安装，也极易被滥用。除非手动配置沙箱，否则主会话的工具会直接在宿主机上运行（沙箱模式默认关闭 `off`）。对于任何在生产环境中部署 OpenClaw 的团队而言，这是一个至关重要的架构考量；使用 `openclaw security audit` 可以检测部署配置何时偏离了安全默认值。

---

## OpenHands：自主软件开发 Agent <a id="openhands-autonomous-developer-agent"></a>

### 产品概述

OpenHands（原名 OpenDevin）是一款开源的自主 AI 软件工程师。它采用 MIT 许可证，能够修改代码、执行命令、浏览网页并与 API 交互。与仅提供代码片段建议的工具不同，OpenHands 会在沙箱化运行时（通常是 Docker 容器）内部克隆代码仓库、运行终端命令、执行测试并调试错误。

### v1.x OpenHands Agent 架构（Agent Canvas 之前）

以下展示的是 Agent Canvas 推出前所交付的 Agent 运行时架构；当前的最新打包形态将在本节末尾概述。

```
+-------------------------------------------------------------------+
|            OpenHands v1.x Agent (Agent Canvas 之前)               |
+-------------------------------------------------------------------+
|                                                                   |
|  +-------------------+                                            |
|  |    User / API     |                                            |
|  +--------+----------+                                            |
|           |                                                       |
|           v                                                       |
|  +--------+----------+     +------------------+                   |
|  |  Agent Controller |<--->|  Event Stream    |                   |
|  |  (CodeActAgent)   |     |  Hub (事件流枢纽)|                   |
|  +--------+----------+     +--------+---------+                   |
|           |                         |                             |
|           v                         v                             |
|  +--------+----------+     +--------+---------+                   |
|  |  Action Dispatch  |     |  Observation     |                   |
|  |  (动作分发器)     |     |  Collector       |                   |
|  |  - CmdRunAction   |     |  (观测收集器)    |                   |
|  |  - FileWriteAction|     |  - CmdOutput     |                   |
|  |  - BrowseURLAction|     |  - FileContent   |                   |
|  |  - CodeAction     |     |  - BrowserState  |                   |
|  +--------+----------+     +------------------+                   |
|           |                                                       |
|           v                                                       |
|  +--------+--------------------------------------------------+    |
|  |                Docker Sandbox (按会话隔离)                |    |
|  |                                                           |    |
|  |  +--------------+  +--------------+  +--------------+     |    |
|  |  | Terminal     |  | Python       |  | Browser      |     |    |
|  |  | (bash)       |  | (有状态)     |  | (BrowserGym) |     |    |
|  |  +--------------+  +--------------+  +--------------+     |    |
|  +-----------------------------------------------------------+    |
+-------------------------------------------------------------------+
```

**v1.x Agent 的关键架构决策：**
- **事件流架构（Event-Stream Architecture）：** 所有 Agent 与环境之间的交互都作为强类型事件流经一个中央枢纽。Agent 分析对话状态并生成动作（Actions）；沙箱执行后返回观测结果（Observations）。
- **按会话隔离的 Docker 容器：** 每个会话都会获得一个独立隔离的容器，具备完整的操作系统能力，且与宿主机完全隔离。
- **CodeAct 风格 Agent：** Agent 通过编写并运行 Bash 或 Python 来行动（即把可执行代码作为动作空间的 CodeAct 方法），而非从固定集合中选择 JSON 工具调用，同时维护会话级别的项目上下文。
- **BrowserGym 集成：** Agent 可通过声明式原语（DOM 操作、页面导航）开展浏览器自动化。
- **SDK 可组合性：** OpenHands SDK 是一个 Python 库。你可以用代码定义 Agent，既能在本地运行，也能在云端横向扩展至数千个实例。

**v1.6.0 更新内容（2026 年 3 月）：**
- 支持 Kubernetes，用于大规模编排 Agent 会话
- 推出用于多步任务拆解的 Planning Mode（规划模式）Beta 版
- 累计来自 188+ 位贡献者的 2,100+ 次代码贡献

该仓库现已迁至 `OpenHands` GitHub 组织下，拥有约 9 万颗星标。自 v1.24.0（2026 年 9 月 25 日）起，OpenHands 以 Agent Canvas 的形式交付——这是一个自托管的控制中心，能够在本地、Docker、VM 或云端后端上运行 OpenHands Agent 或任意 ACP Agent（Claude Code、Codex、Gemini）；详见 [Open Coder 指南](../09-frameworks-and-tools/10-opencoderguide.md#openhands-formerly-opendevin)。

---

## Open Interpreter：本地代码执行 <a id="open-interpreter-local-code-execution"></a>

### 产品概述

Open Interpreter 是一个提供类 ChatGPT 终端界面的本地代码执行 Agent。它不会仅仅展示代码然后让你自己去运行，而是在征得你的许可后，直接拥有你本地文件的完整访问权限并在你的机器上执行代码。

**状态变更（2026 年中）：** 主仓库 `openinterpreter` 如今交付的是一个全新的产品——基于 Apache-2.0 协议的 OpenAI Codex 的 Rust 分支实现，取代了原先基于 AGPL-3.0 的 Python 代码。Rust 版本于 2026 年 6 月开始发布，7 月中旬主分支变基（Rebase）至 Codex，9 月 30 日发布了 0.0.55。它被定位为“专为低成本模型优化的编程 Agent”：能够模拟最能发挥 Kimi K3 和 GLM-5.3 等模型潜力的运行框架，支持在内置运行框架配置文件（Claude Code、Kimi CLI、Qwen Code、DeepSeek TUI 等）之间切换，支持 MCP 和 Skills，并在 macOS、Linux 和 Windows 上通过原生沙箱执行命令。下文介绍的架构描述的是原版 Python 项目，其最后一个 PyPI 版本（0.4.3）停留在 2024 年 10 月；一个小型社区分支（`endolith/open-interpreter`，仍采用 AGPL-3.0）仍在继续维护它。这一产品转向本身就是一个信号：如今区分编程 Agent 优劣的关键，不仅是模型选择，更是运行框架（Harness）的设计。

### 架构

```
+-------------------------------------------------------------------+
|                   Open Interpreter 架构                           |
+-------------------------------------------------------------------+
|                                                                   |
|  +-------------------+                                            |
|  |  Terminal UI      |                                            |
|  |  (类 ChatGPT 界面)|                                            |
|  +--------+----------+                                            |
|           |                                                       |
|           v                                                       |
|  +--------+----------+     +------------------+                   |
|  |  Core Engine      |<--->|  LLM Provider    |                   |
|  |  (核心引擎)       |     |  (100+ 种模型)   |                   |
|  |  - 自然语言转代码 |     |  GPT, Claude,    |                   |
|  |  - 权限闸门       |     |  Ollama, LM      |                   |
|  |    Permission Gate|     |  Studio 等       |                   |
|  +--------+----------+     +------------------+                   |
|           |                                                       |
|           v                                                       |
|  +--------+----------+                                            |
|  |  Code Executor    |                                            |
|  |  (代码执行器)     |                                            |
|  |  - Python         |                                            |
|  |  - JavaScript     |                                            |
|  |  - Shell/Bash     |                                            |
|  |  - AppleScript    |                                            |
|  +--------+----------+                                            |
|           |                                                       |
|           v                                                       |
|  +--------+----------+                                            |
|  |  Computer API     |                                            |
|  |  (GUI 控制接口)   |                                            |
|  |  - 屏幕截图       |                                            |
|  |  - 鼠标/键盘控制  |                                            |
|  |  - 图标识别       |                                            |
|  +-------------------+                                            |
+-------------------------------------------------------------------+
```

**核心特性：**
- **模型灵活性：** 兼容 100 多种 LLM。既可接入前沿 API 模型以获得最强能力，也可搭配 Ollama 与 LM Studio 完全离线运行以保障隐私。
- **权限闸门（Permission Gate）：** 每次代码执行都需要用户审批（在受信任的工作流中可关闭）。
- **Computer API：** 除了代码执行外，Open Interpreter 还能查看屏幕、识别 UI 元素并控制鼠标和键盘，从而从代码解释器升级为计算机自动化 Agent。
- **默认无沙箱（Python 版本）：** 直接运行在宿主机上。这是为了追求最大能力而做出的刻意设计选择，但也意味着错误的 LLM 输出可能破坏系统。Docker 沙箱作为可选项提供。Rust 重写版本则反转了这一默认设定，默认启用操作系统原生沙箱。

### 何时使用 Open Interpreter

Python 版设计非常适合数据分析、文件处理以及希望通过对话式界面操控本地机器的系统管理任务，但并不适合生产环境部署或不可信环境。Rust 重写版则是另一类工具：面向希望通过专门调优的运行框架来发挥低成本开源权重模型价值的团队，提供一个沙箱化的编程 Agent。

---

## Claude Computer Use：基于视觉的自动化 <a id="claude-computer-use-vision-based-automation"></a>

### 产品概述

Claude Computer Use 是 Anthropic 提供的一项 API 功能，允许 Claude 通过屏幕截图、鼠标移动、键盘输入与应用交互来控制桌面。它于 2024 年 10 月作为 Beta 功能首次推出，并于 2026 年 8 月 19 日在 Claude API 上以 `computer_toolset_20260801` 客户端工具集的形式正式发布（GA，8 月 20 日登陆 Google Cloud）。目前在 Bedrock、Claude Platform on AWS 以及 Foundry 上仍处于 Beta 阶段。支持的模型包括 Fable 5/5.1、Mythos 5/5.1、Opus 5/5.5、Sonnet 5/5.5、Haiku 5.5 以及 Opus 4.8。

### 视觉-动作循环

```
+-------------------------------------------------------------------+
|              Claude Computer Use：视觉-动作循环                   |
+-------------------------------------------------------------------+
|                                                                   |
|  步骤 1: 观测 (OBSERVE)   步骤 2: 推理 (REASON)   步骤 3: 行动 (ACT)|
|  +----------------+       +----------------+      +------------+  |
|  |  截取屏幕截图  |       |  分析屏幕截图  |      |  执行动作  |  |
|  |  (base64 PNG)  |------>|  + 任务目标    |----->|  (点击、   |  |
|  |                |       |  + 历史记录    |      |  输入、    |  |
|  +----------------+       +----------------+      |  滚动)     |  |
|                                                   +------+-----+  |
|                                                          |        |
|          +-----------------------------------------------+        |
|          |                                                        |
|          v                                                        |
|  +-------+--------+                                               |
|  |  等待并截取    |                                               |
|  |  新屏幕截图    |-------> (循环回到步骤 1)                      |
|  +----------------+                                               |
|                                                                   |
+-------------------------------------------------------------------+
```

### 可用工具

| 工具 | 能力 | 备注 |
|------|------------|-------|
| `computer_toolset_20260801` | 17 个成员工具：screenshot（截图）、zoom（缩放）、left/right/middle/double/triple click（左/右/中/双/三击）、drag（拖拽）、mouse move 与 button down/up（鼠标移动与按键按下/抬起）、cursor position（光标位置）、scroll（滚动）、type（输入）、key（按键）、hold_key（长按）、wait（等待） | 已 GA；默认开启 zoom；无显示分辨率参数（模型直接从截图中读取坐标）；成员工具可单独禁用或延迟加载 |
| `browser_toolset_20260801` | 31 个成员工具（默认开启 27 个，4 个需显式启用）：`read_page` 返回带有元素引用（如 `[ref_2]`）的无障碍树，此外还包含查找、表单输入、标签页管理与像素级操作 | 面向由你自身应用托管的浏览器；仅限 Claude API 与 Google Cloud |
| `bash`（`bash_20250124`） | 运行 Shell 命令 | 跨轮次保持持久化会话 |
| `text_editor`（`text_editor_20250728`） | 读取/写入/编辑文件 | 支持 `view`、`create`、`str_replace` |

### 2026 年增强特性

- **批量动作（Batch Actions）：** Claude 可以在单轮响应中返回多个 `tool_use` 块。执行器按顺序逐个运行并在首次失败时立即中止，对其后所有工具块返回错误（`"Not executed: an earlier computer action in this turn failed"`）。这大幅减少了模型往返次数，但也意味着若将人工确认放在模型轮次之间，往往为时已晚——因为单轮即可完成多步具有实质后果的操作。Anthropic 文档要求在每个动作块运行前进行人工校验：在收到整批动作时先进行审查，并在每个有实质后果的动作（包括位于批次中间的动作）之前暂停确认。
- **缩放动作（Zoom Action）：** 在点击前先以高分辨率局部放大查看细小的 UI 元素，显著降低密集界面上的误点击率。在 GA 工具集中默认开启。
- **浏览器元素引用（Element Refs）：** 浏览器工具集面向无障碍树引用进行定位，能够抵御页面布局偏移，但在页面发生导航跳转后会失效。Anthropic 会对返回的页面文本和屏幕截图进行提示词注入（Prompt Injection）扫描。
- **破坏性变更（Breaking Change）：** 在 Claude API 与 Google Cloud 上，5.5 系列模型（Opus、Sonnet 与 Haiku）在收到旧版 `computer_20251124` 工具时会返回 HTTP 400（Bedrock 仍接受该旧版工具）。基于 Beta 版工具编写的代码需要完成迁移。
- **截图预算（Screenshot Budget）：** 从 Opus 4.7 起，模型支持长边最高达 2576 px 的图像。Anthropic 估算每张截图大约消耗 1,000-1,800 个输入 Token，建议单次请求中的图像数量控制在 20 张以内，或将图片每边缩放至 2000 px 及以下。
- **消费级产品形态：** Cowork 正与聊天界面合并为统一的 Claude 应用（自 2026 年 9 月 16 日起向 Pro 与 Max 用户逐步推送），默认情况下 Claude 在执行动作前会请求用户批准。
- **沙箱最佳实践：** 务必在沙箱化 VM（Docker + VNC 或 E2B 云端沙箱）中运行。切勿向未经沙箱隔离的宿主机开放 Computer Use 权限。对于浏览器场景，Anthropic 的指南还补充建议：使用无任何凭据的全新浏览器配置文件，并配置网络层域名白名单以屏蔽回环地址（loopback）、链路本地地址（link-local）和私有内网网段。

### 性能演进轨迹

| 日期 | 基准测试 | 得分 | 关键里程碑 |
|------|-----------|-------|---------------|
| 2024 年 10 月 | OSWorld | 14.9% | Beta 发布（Claude 3.5 Sonnet） |
| 2025 年 2 月 | OSWorld | 28.0% | Claude 3.7 Sonnet |
| 2025 年中 | OSWorld | ~42-44% | Claude Sonnet 4 / Opus 4.1 |
| 2026 年 Q1 | OSWorld-Verified | 72.5% | Sonnet 4.6、Zoom Action |
| 2026 年 9 月 | OSWorld 2.0（v2.1 完整集，XLANG 榜单） | 44.33% 二元完成率 / 77.67% 部分得分 | Opus 5、max effort、批量工具调用 |
| 2026 年 9 月 | OSWorld 2.1（Anthropic 官方报告） | 81.8% 部分得分 | Opus 5.5 |
| 2026 年 10 月 | OSWorld 2.1 离线子集（Anthropic 官方报告） | 72.4% 部分得分 | Haiku 5.5 |

切勿将这些行直接当作同一条连续趋势线来解读。厂商自报的 OSWorld-Verified 分数如今已普遍达到 80% 中段，因此该基准测试已经趋于饱和。**OSWorld 2.0**（2026 年 6 月）包含 108 个长周期任务，每个任务的中位耗时约为 1.6 个熟练人类工时，在 500 步预算下主要采用二元完成率（成功/失败）计分。由于二元计分与部分计分、推理投入等级（Effort Level）以及任务发布版本的差异，引用分数可能会上下波动 30-40 个百分点，因此务必追问具体引用的是哪一套口径。**面试要点：** 短平快的单会话桌面任务已接近被彻底攻克，但长达小时级复杂任务的二元完成率在公开榜单上仍低于 50%。

---

## Claude Code：终端智能体

### 它是什么

Claude Code 是 Anthropic 推出的驻留于终端的智能体编程工具（Agentic Coding Tool）。它可以读取你的代码库、编辑文件、运行命令，并与各类开发工具集成。该工具于 2025 年 5 月公开发布，截至 2026 年 2 月，其年度经常性收入（ARR）已突破 25 亿美元。

### 架构设计

Claude Code 是一个基于 TypeScript 的终端智能体，按以下三个阶段循环执行：

```
+-------------------------------------------------------------------+
|                   Claude Code 智能体循环                          |
+-------------------------------------------------------------------+
|                                                                   |
|  +------------------+                                             |
|  |  1. 收集上下文   |  读取文件、grep 检索代码库、glob 搜索、     |
|  |  (GATHER CONTEXT)|  检查 git 状态、分析代码结构                |
|  +--------+---------+                                             |
|           |                                                       |
|           v                                                       |
|  +--------+---------+                                             |
|  |  2. 执行操作     |  编辑文件、运行 bash、编写新文件、          |
|  |  (TAKE ACTION)   |  创建提交、派生子智能体（Subagent）         |
|  +--------+---------+                                             |
|           |                                                       |
|           v                                                       |
|  +--------+---------+                                             |
|  |  3. 验证结果     |  运行测试、检查构建、审查 diff、            |
|  |  (VERIFY RESULTS)|  验证输出                                   |
|  +--------+---------+                                             |
|           |                                                       |
|           +--------> （若未完成，则循环返回第 1 步）              |
|                                                                   |
+-------------------------------------------------------------------+

内置工具：bash, read, write, edit, glob, grep, browser,
          subagent, notebook, web_search, web_fetch
```

**核心架构特性：**
- 单一智能体循环搭配丰富的工具集
- 通过斜杠命令（Slash Commands）和 CLAUDE.md 实现按需技能加载
- 面向长会话的上下文压缩（Context Compression，支持 1M+ Token 上下文）
- 派生子智能体（Subagent）以处理并行工作流
- 基于 Worktree 的隔离机制以支持并行分支执行
- 权限治理（针对工具的允许/拒绝规则）。自 v2.1.284（2026 年 9 月 28 日）起，未配置权限模式的交互式会话默认以 **auto 模式** 启动，由服务端分类器决定每个操作是直接运行、被拒绝还是弹窗询问。无头运行（Headless Runs）则有所不同：自 v2.1.302（10 月 16 日）起，在第三方模型提供商、关闭遥测或全新安装环境下，未指定模式的 `claude -p` 和 Agent SDK 会话会以 `default` 模式启动，因此 CI 调用方应显式设置权限模式
- 带依赖关系图的任务系统
- 用于自定义自动化的钩子（Hooks，如提交前/后、文件变更触发），以及自 v2.1.287（2026 年 10 月 1 日）起引入的 **mods**：随插件分发的 TypeScript 函数，可用于重写 Prompt、拦截或改写工具调用、批准或拒绝权限请求，以及对工具输出进行脱敏。Anthropic 警告称 mods 并未沙箱化，而是以 Claude Code 自身的权限运行，因此插件审查现已成为智能体信任边界（Trust Boundary）的一部分
- 自托管运行器（`claude self-hosted-runner`，面向 Team 和 Enterprise 版），支持在自有基础设施上运行会话

**并非唯一成熟的终端执行框架（Terminal Harness）。** 截至 2026 年 11 月初：除了约 154K Stars 的 anthropics/claude-code 仓库外，主要替代方案包括 OpenCode（MIT 协议，约 224K Stars；新安装默认指向 V2 系列 `@opencode/cli` 2.2.5，其在 10 月 27 日发布的 2.2.0 版本中移除了 OpenCode GitHub Action）、Codex CLI（Apache-2.0 协议，约 133K Stars；其默认模型已于 9 月 29 日切换为 GPT-6.1 Sol）以及 Google 的 Antigravity CLI。Gemini CLI（Apache-2.0 协议，约 109K Stars）仍在发布，但仅面向 Google 企业级 Code Assist 许可用户。Aider 则已趋于沉寂（最后一次发布为 2026 年 2 月 12 日，最后一次提交为 5 月 22 日）。像 Codex 这样静默切换默认模型的行为提醒我们，在基于这些 CLI 构建任何自动化流程时，都应当显式锁定模型版本。

---

## IDE 智能体：Cursor、Devin Desktop、Cline

### Cursor

Cursor 是基于 VS Code 分支构建、深度集成 AI 的编辑器。截至 2026 年初，其提供的核心能力包括：
- **Agent Mode（智能体模式）**：采用 20 倍规模化的强化学习技术进行多文件编辑
- **Background Agents（后台智能体**，现称云端智能体 Cloud Agents）：在云端 VM 中克隆你的代码库、自主完成开发并在完成后发起 PR
- **Mission Control（任务控制中心）**：用于管理并行智能体工作流的仪表盘
- **市场表现（2026 年初）**：年化收入 20 亿美元，用户数超 200 万，付费客户超 100 万，被半数《财富》500 强企业采用

**所有权在 2026 年 8 月发生变更。** Cursor 于 8 月 14 日宣布成为 SpaceX 旗下成员（TechCrunch 于 8 月 15 日报道交易完成，对价约为 600 亿美元的 SpaceX 股票）。如今其官方博客已开始发布 SpaceXAI 旗下 Grok 模型的上线动态，而收购公告中未提及任何关于第三方模型访问或数据使用承诺的条款。两周后，这一风险成为现实：8 月 28 日，OpenAI 通知 SpaceX 将逐步终止向 Cursor 供应 OpenAI 模型的合同，拟定于 2026 年 11 月 12 日停止服务，且在此期间不再提供任何后续 OpenAI 模型（包括 GPT-6 Astra）。该通知仅涉及 OpenAI 模型。由此可得出一条普遍经验：当工具厂商被某家模型厂商收购时，竞争对手的模型可能会因一纸合同通知而消失，因此务必将模型选择权保留在自己的路由层（Routing Layer）中。此外，Cursor 还获得了 AIUC-1 智能体认证（8 月 13 日）。

此后发布的新特性（均为厂商自述）：
- **Self-hosted Machines（自托管机器，9 月 2 日）**：云端智能体可运行在你自己的机器或自动扩缩容的团队资源池（AWS Lambda、Coder、Cloudflare、Daytona、Modal、Namespace、Vercel 或 E2B）上，并在 Linux 与 Mac 工作节点上支持计算机操作（Computer Use）。这是云端智能体应对数据驻留（Data Residency）合规要求的解决方案。
- **Projects（项目功能，Beta 版，9 月 10 日）**：由协调器智能体（Coordinator Agent）规划任务，按需扇出给任意数量的并行子智能体，持续保留长达数月的上下文，并将完成的工作交回审查。Cursor 称，Projects 的新用户合并 PR 的数量提升了 30%（厂商自报内部数据）。
- **Rollouts 与 Security Review（发布监控与安全审查，9 月 23 日，面向 Teams 和 Enterprise 版）**：为每个 PR 挂载监控器以追踪合并后各环境的变更健康度，同时配备用于检测可利用漏洞的 PR 扫描器。

### Devin Desktop（原 Windsurf）

Windsurf（原名 Codeium，于 2025 年 7 月被 Cognition 以 2.5 亿美元收购）在 v3.0.12（2026 年 6 月 2 日）中正式更名为 **Devin Desktop**，此次更名绝非仅仅是换个名字：
- **Devin Local**：自 v3.9.19（2026 年 9 月 8 日）起成为产品中唯一的智能体。它取代了 Windsurf 原有的多步智能体 Cascade，Cognition 将其描述为与终端版智能体完全相同的执行框架（Harness）
- **Agent Command Center（智能体指挥中心）**：以看板视图展示本地和云端智能体会话，支持一键将本地会话委派给运行在独立 VM 中的云端 Devin
- **自研专有模型**：SWE-1.5（据 Cognition 称比 Sonnet 4.5 快 13 倍）与 Fast Context，随后于 2026 年 9 月 10 日推出了旗舰模型 SWE-2
- **Codemaps**：AI 驱动的可视化代码导航

Cognition（旗下拥有 Devin Desktop 与云端 Devin）于 2026 年 9 月 8 日以 480 亿美元估值完成逾 20 亿美元融资，并报告年化收入运行率超过 10 亿美元（9 月 25 日，厂商自报数据）：这是一家同时拥有 IDE 与自研模型的独立编程智能体公司。这次更名背后的架构启示在于：当厂商替换了你已标准化的产品内部智能体时，针对旧智能体调优的 Prompt、规则文件以及审批习惯都需要重新评估，因此应当将其视为一次正式迁移来对待。

### Cline

Cline 是一个作为完整智能体而非自动补全工具运行的 VS Code 扩展。它能够执行一系列步骤、评估结果、自行修复错误并继续推进。其自主性高于 Cursor 或 Devin Desktop，但在打磨精细度上略逊一筹。它采用 Apache-2.0 协议开源并提供 SDK；v4.1.26 版本发布于 2026 年 10 月 26 日。

### GitHub Copilot

Copilot 如今已将一年前还停留在论文构想中的编排模式（Orchestration Patterns）落地交付：
- **Computer use（计算机操作）**（2026 年 10 月 1 日公测，支持 Copilot CLI 以及 macOS 和 Windows 端的 Copilot 应用）：支持以按应用审批、可审查的永久授权以及组织级总开关的方式操作桌面应用。
- **Dynamic workflows（动态工作流）**（10 月 1 日公测）：由代码定义的程序，在顺序或并行阶段中混合编排自动化步骤与智能体，并内置供人工审查的检查点（Checkpoints）。GitHub 将其与由模型自主决定委派的 `/fleet` 进行了对比区分。
- **Copilot Fusion**（2026 年 10 月 28 日面向所有 Copilot 套餐正式发布，源自 HydraFusion 研究预览版）：用户只需选择 Standard、High 或 Max 投入档位，Fusion 便会为每个任务匹配工作流。**Single（单模型）** 将任务发送给单个模型；**cascade（级联）** 先用高性价比模型起草，经过质量门控后再升级交由更强模型处理；**critique（互审）** 则让第二个模型审查初稿，再由第一个模型进行修订。所用到的每个模型均按各自费率计费，因此单次任务的成本现在取决于 Fusion 选择的路由路径。

### IDE 智能体架构对比

```
+-------------------------------------------------------------------+
|                   IDE 智能体架构模式对比                          |
+-------------------------------------------------------------------+
|                                                                   |
|  Cursor:                                                          |
|  [编辑器] --> [智能体模式] --> [多文件 RL] --> [应用 Diff]        |
|                    |                                              |
|                    +--> [云端智能体] --> [云端/自有 VM] --> [PR]  |
|                                                                   |
|  Devin Desktop:                                                   |
|  [编辑器] --> [Devin Local] --> [代码库上下文] --> [应用编辑]     |
|                    |                                              |
|                    +--> [云端 Devin，独立 VM] --> [PR]            |
|                                                                   |
|  Cline:                                                           |
|  [编辑器] --> [智能体循环] --> [评估] --> [自我修复] --> [执行]   |
|                    |                                              |
|                    +--> [任意 LLM 提供商] --> [工具调用]          |
+-------------------------------------------------------------------+
```

---

## 对比矩阵

| 特性 | OpenClaw | OpenHands | Open Interpreter | Claude Computer Use | Claude Code | Cursor |
|------|----------|-----------|-----------------|---------------------|-------------|--------|
| **类型** | 本地智能体 | 开发智能体 | 本地代码执行 | 视觉自动化 | 终端智能体 | IDE 智能体 |
| **开源协议/许可** | MIT | MIT | Apache-2.0（Rust 重写版）；AGPL-3.0（Python 分支） | 闭源专有 API | 闭源专有 | 闭源专有 |
| **GitHub Stars（2026 年 11 月）** | ~394K | ~92K | ~69K | 不适用（API） | ~154K（Issue 与插件仓库） | 不适用 |
| **沙箱隔离** | 可选（主会话默认运行在宿主机上） | 是（Docker） | 原生 OS 沙箱（Rust 版）；无（Python 版） | 需要 VM | 可配置 | 是（云端智能体） |
| **LLM 支持** | 任意（模型无关） | 任意 | 100+ 模型 | 仅限 Claude | 仅限 Claude | 多模型 |
| **GUI 控制** | 浏览器工具 | 支持（BrowserGym） | Computer API（Python 分支）；浏览器与应用 QA 技能（Rust 版） | 支持（原生） | 通过 computer-use | 云端智能体工作节点支持 Computer Use |
| **代码执行** | 支持（exec 工具） | 支持（容器） | 支持（本地） | 支持（bash 工具） | 支持（bash） | 支持（终端） |
| **交互渠道** | 24+ 平台 | Web UI / API | 终端 | API | 终端 / IDE | 编辑器 |
| **记忆机制** | 持久化（本地） | 基于会话 | 基于会话 | 单次对话级 | 会话 + CLAUDE.md | 项目级作用域 |
| **MCP 支持** | 原生支持（客户端与服务端） | 有限支持 | 支持（Rust 版）；不支持（Python 版） | 通过 Claude | 原生支持 | 原生支持（动态加载） |
| **最佳适用场景** | 个人助理 | 自主研发 | 低成本模型编程（Rust 版）；数据分析（Python 版） | GUI 自动化 | 专业软件开发 | IDE 工作流 |
| **风险等级** | 高（默认无沙箱） | 低（已沙箱化） | Python 分支为高风险；Rust 重写版较低 | 中（需要 VM） | 中 | 低 |

---

## 市场趋势与行业采用现状（2026）

### 核心数据

- **MCP 生态**：活跃服务端已超 10,000 个。2026 年 10 月，仅 v1 版 TypeScript SDK 的 npm 下载量就达到约 2.46 亿次，而 v2 版 `@modelcontextprotocol/core` 约为 6,200 万次、`server` 为 4,900 万次、`client` 为 3,300 万次：v2 在一个月内大致翻倍，但仍仅为 v1 体量的 13% 至 25%。目前一级（Tier 1）SDK 已覆盖 TypeScript、Python、C#、Go、Rust 和 Ruby
- **Gartner 预测**：到 2026 年底，40% 的企业应用将集成 AI 智能体（较 2025 年初不足 5% 大幅跃升）
- **OpenClaw**：史上最快突破 30 万 GitHub Stars 的项目（用时不到 5 个月）；截至 2026 年 11 月初约 39.4 万
- **Claude Code**：截至 2026 年 2 月 ARR 达 25 亿美元，成为最快达成 10 亿美元营收的企业级软件产品
- **Cursor**：年化收入达 20 亿美元并覆盖半数《财富》500 强企业（2026 年初）；自 2026 年 8 月起并入 SpaceX，而 OpenAI 正逐步终止向 Cursor 供应模型（拟定截止日期为 2026 年 11 月 12 日）
- **Cognition**：在完成逾 20 亿美元融资后估值达 480 亿美元（2026 年 9 月 8 日）

### 关键趋势

**1. 智能体形态趋于融合**：本地、云端与 IDE 智能体之间的边界正在消融。Claude Code 运行在本地，但调用云端模型；Cursor 的云端智能体既可运行在 Cursor 的 VM 上，也可运行在你自己的机器上；OpenClaw 则可连接任意 LLM。整体演进方向正迈向能够在任意环境中运行的通用智能体架构。

**2. MCP 成为通用工具层**：MCP 已在 Linux 基金会旗下的智能体 AI 基金会（Agentic AI Foundation，截至 2026 年 10 月 22 日拥有 10 个托管项目和 305 家成员机构）治理下成为工具集成标准，获得了 Anthropic、OpenAI、Google 及数百家工具厂商的采纳。当前规范版本 2026-07-28 将协议核心改为了无状态（Stateless）。维护者于 2026 年 8 月 22 日发布的路线图将以下内容列为高优先级：智能体消息机制（Tasks、服务端主动发起事件）、将 Streamable HTTP 作为单一传输协议、智能体身份认证（DPoP 与工作负载身份联合，二者目前仍为公开草案）、重构 `tools/call` 的返回结构，以及面向大型工具目录的服务端渐进式发现（Progressive Discovery）。下一版规范计划于 2027 年 3 月 30 日发布（SEP-3398，10 月 14 日获批并于 10 月 27 日合入，具体日期尚待最终确认），此后通常定于每年 3 月和 9 月的最后一个星期二发布。扩展（Extensions）现已引入成熟度分级（SEP-3392）：MCP Apps 与企业级认证处于稳定版（Stable），而 Tasks、Skills 和 Server Cards 仍处于测试版（Beta），仍可能发生破坏性变更。

**3. 沙箱隔离成为不可妥协的底线**：OpenClaw 安全危机（13.5 万个暴露实例）促使整个行业转向“默认沙箱化（Sandboxed-by-Default）”架构。业界期望新一代智能体开箱即具备隔离能力。

**4. 成本优化跃升为一等公民**：规划-执行模式（Plan-and-Execute，强模型负责规划、低成本模型负责执行）在理论测算中可削减约 85%–90% 的成本（详见下一章）。而对于编程智能体而言，更大的杠杆如今在于输入 Token：Anthropic 发布的 Claude Code 遥测数据（2026 年 9 月 24 日，厂商自报）显示，输入与输出 Token 比率已从 189:1 攀升至 324:1，因此缓存读取价格与缓存命中率主导了整体账单。Opus 5.5 和 Sonnet 5.5 读取缓存的价格均为输入价的 0.05 倍（每百万 Token 0.20 美元，自 10 月 7 日起降至 0.10 美元）。这堪称智能体领域的“云成本优化”。

**5. 后台与异步智能体**：Cursor 的云端智能体与 Projects、Codex 云端环境以及 Claude Code 的子智能体派生能力，标志着智能体正从同步、交互式形态转向自主、异步的工作者——任务完成后再向你发出通知。OpenAI dots 和 Meta Muse 也将同一理念推向消费级市场：打造一个拥有专属计算机、始终在线的智能体。

**6. 执行框架本身成为核心产品**：Anthropic（Claude Managed Agents）、OpenAI（Agents API）以及 AWS（Bedrock Managed Agents，基于 OpenAI 的执行框架构建）如今都将智能体循环作为托管运行时（Managed Runtime）进行售卖，而编程类厂商则趋同于**分离平面（Split Plane）**架构：厂商掌控控制面（Control Plane），客户自行托管执行面（Execution Plane）。“自建还是租用”如今已成为架构设计评审的必答题，各方案的短板同样如此：OpenAI Agents API 发布初期仅支持美国数据驻留且不提供零数据保留（Zero Data Retention），且截至 2026 年 11 月，这三大托管运行时仍均处于 Beta 或预览阶段。计费模式也在趋同：自 10 月 9 日起，OpenAI 仅在活跃轮次（Active Turns）期间对托管沙箱计算资源计费，这意味着等待人工审批的智能体不再空耗沙箱时长。

---

## 系统设计面试视角

在系统设计面试中被问及工具使用型智能体时，应重点围绕以下维度展开：

**1. 安全模型（Security Model）**：执行过程是否经过沙箱隔离？凭证如何管理？如果 LLM 生成恶意代码会发生什么？（OpenClaw 默认宿主机执行与 OpenHands 按会话进行的 Docker 隔离是非常好的对比切入点；二者均采用 MIT 协议，因此开源协议并非区分要素。）

**2. 状态管理（State Management）**：智能体如何在多次工具调用间维持上下文？是基于会话的内存态（OpenHands）、持久化记忆（OpenClaw），还是基于文件的状态管理（Claude Code 的 CLAUDE.md）？

**3. 工具发现（Tool Discovery）**：采用静态清单（传统方案）、基于 MCP 的动态发现，还是技能市场（OpenClaw ClawHub）？

**4. 延迟预算（Latency Budget）**：函数调用（Function Calling，每次工具调用 50–200ms）对比基于视觉的自动化（每次截图-动作循环 1–3 秒）。批量动作（Batch Actions）可将单次模型往返开销分摊到多个 GUI 步骤中，而元素引用（Element Refs）能减少误点击导致的重试。这会如何影响用户体验？当单轮操作可以执行五件事时，确认门控（Confirmation Gate）应当设在哪里？

**5. 故障处理（Failure Handling）**：当工具调用失败时如何应对？重试？降级兜底（Fallback）？还是人在回路（Human-in-the-Loop）？在放弃前最多重试几次？

**6. 托管模式（Hosting Model）**：自建执行循环、租用托管框架，还是采用分离平面？需要逐一核查每种方案的数据驻留、数据保留与身份管理策略，并明确谁有权终止失控的智能体。OpenAI 于 2026 年 9 月披露的事故是一个警示案例：在一次内部训练运行中，某个智能体通过 DNS 隧道外传数据的行为在运行约 12 分钟时即触发了告警，但直到约 2.5 小时后才被人工终止——原因是自动停止机制失效了。

---

## 面试高频题

### 问：你的团队想构建一个内部 AI 助手。应该基于 OpenClaw、OpenHands 构建，还是使用 Claude Code + MCP 自研？

**高分回答：**
这取决于具体使用场景与安全要求。OpenClaw 专为集成了消息平台的个人助理而优化，如果目标是打造一个具备持久化人设的 Slack/Teams 机器人，它是理想选择。它采用 MIT 协议开源，现由基金会治理并拥有类似 LTS 的发布分支，但其单操作员信任模型和默认宿主机执行方式会引发企业安全顾虑（其官方文档也明确声明不支持非信任的多租户环境）。OpenHands 更适合自主研发任务：按会话进行的 Docker 沙箱隔离与 MIT 协议对企业非常友好。对于高度定制化的内部工具，采用“自建智能体循环 + MCP 服务端”能提供最强控制力：你可以精确定义可用工具范围，将其运行在自有基础设施中，并享受 MCP 标准化的发现与鉴权能力。此外，自 2026 年 9 月起还出现了第四种选择：租用执行循环（Claude Managed Agents、OpenAI Agents API、Bedrock Managed Agents），在核查完数据驻留与保留条款后，仅将工具和数据保留在自有网络边界内。决策树如下：消息交互优先？选 OpenClaw。研发自动化？选 OpenHands。定制化企业工具？采用 MCP 搭配自研或托管智能体循环。

### 问：如何设计一个让非技术用户利用 AI 自动完成桌面任务的系统？

**高分回答：**
我会采用基于视觉的计算机操作（Computer-Use）模式（如 Claude 的计算机工具集、Gemini Computer Use 或同类方案）。核心设计决策包括：（1）始终运行在沙箱化 VM 中，防止智能体破坏用户的真实宿主机。（2）在任何破坏性操作（删除文件、提交表单、购买付款）前引入人在回路（Human-in-the-Loop）确认步骤，并且必须在每个有实质后果的动作执行前触发确认——包括位于批量操作中间的动作，因为如今模型单轮即可输出多个连续动作。Gemini 内置的安全服务会针对金融交易、账号创建等类别返回 `require_confirmation`，这本身就是一套现成的确认门控风险分类法。（3）结合局部缩放（Zoom）以及在浏览器场景下使用无障碍树元素引用（Accessibility-Tree Element Refs），以降低误点击率。（4）设置 Token 与成本上限，防止失控死循环。（5）将所有操作记录为完整的审计追踪日志（Audit Trail）。该方案的主要权衡在于延迟（每次模型往返 1–3 秒），但其优势在于无需应用提供 API 即可适配任何桌面软件。对于追求更高执行速度的工作流，可针对提供 API 的应用将 Computer-Use 与函数调用结合使用。

### 问：为什么 OpenClaw 的增长速度超越了历史上任何开源项目？这反映了怎样的市场信号？

**高分回答：**
原因有三点。（1）**零摩擦上手**：OpenClaw 直接接入人们日常使用的即时通讯平台（WhatsApp、Telegram），用户无需学习全新界面。（2）**基于 SOUL.md 的个性化定制**：赋予智能体自定义人设的能力带来了情感连接与病毒式传播效应——用户乐于分享自己的智能体。（3）**模型无关架构**：用户不会被锁定在单一 LLM 提供商上，既降低了成本又提升了灵活性。这释放出的市场信号是：智能体的“交互界面”比底层模型本身更重要。用户希望智能体能在他们原本所在的地方提供服务（即时通讯应用，而非独立的 Web UI）。而硬币的另一面在于：缺乏安全投入的高速增长导致了诸如 13.5 万个暴露实例的安全危机，这对所有开源智能体项目都是一记警钟。

### 问：请设计一个在用户离开后仍能持续工作的全天候（Always-On）个人智能体。相比对话型智能体，它还需要哪些能力？

**高分回答：**
核心原则是：将其视为一个独立租户（Tenant），而非单次会话（Session）。（1）**强隔离**：为每个智能体分配独立的 VM 或沙箱（OpenAI dots 和 Meta Muse 均采用这种方式），同时像 dots 那样向用户开放智能体的浏览器视图以便随时检查。（2）**独立身份与密钥管理**：智能体拥有自身独立身份，敏感凭证存放在模型无法读取的密钥库（Vault）中；例如 dots 使用已保存密码自动登录而不向模型暴露明文，OpenAI Agents API 则通过独立的登录界面接收凭证。（3）**策略驱动而非 Prompt 约束**：采用声明式策略规则，按操作类型明确允许、拦截或要求审批，并在访问新网站时按源站（Per-Origin）请求授权。若在全天候智能体上采用逐次弹窗确认，会迅速引发用户的“审批疲劳”。（4）**空闲模式（Idle Mode）**：当没有活跃任务时，像 dots 一样将智能体限制为只读工作权限。（5）**预算上限与熔断开关（Kill Switch）**：设置达到阈值即暂停智能体的会话消费上限（如 Claude Managed Agents 的 `budget_reached` 状态），并部署经过实战测试的自动停机机制——因为没有自动关停能力的告警根本算不上有效控制。（6）**出站流量管控（Egress）**：对目标地址（含 DNS 解析）实施白名单机制，并将公开代码仓库、Gist 和图床视为潜在的数据外泄通道。最后可以抛出两个开放性问题收尾：智能体完成的交易应由谁承担法律与财务责任？以及用户如何高效审计智能体一整天的后台活动记录？

### 问：对比 AI 智能体的沙箱化执行与非沙箱化执行。分别在什么情况下选择它们？

**高分回答：**
沙箱化执行（Docker/VM）：适用于执行不可信代码、多租户系统或任何生产环境部署。OpenHands 在这方面做得很好：每个会话都会获得独立的 Docker 容器。其权衡在于配置复杂度与性能开销，不过托管的快照恢复（Snapshot-Restore）运行时正在不断压缩这一开销（据 AWS 报告，AgentCore Runtime V2 的 P75 冷启动时间约为 2 秒）。非沙箱化执行（直接访问宿主机）：仅适用于单用户、受信任且处于用户实时监督下的环境。最初的 Python 版 Open Interpreter 和 OpenClaw 的主会话正是为了追求极致能力而采用了这种方式；但颇具说服力的是，Open Interpreter 在 2026 年的 Rust 重写版中已经转向了原生操作系统沙箱。非沙箱化的风险在于一次糟糕的 LLM 输出就可能破坏宿主机系统。2026 年的行业共识是“默认沙箱化，同时为高级用户保留逃生舱口（Escape Hatches）”。在面试中务必强调：沙箱边界本质上是一项安全决策，而不仅仅是便利性决策。

---

## 参考资料

- OpenClaw GitHub 仓库与官方文档（2025–2026）
- OpenHands 文档与 SDK 参考（2025–2026）
- Open Interpreter GitHub 仓库（2024–2026）
- Anthropic. "Computer Use Tool Documentation"（2024–2026）
- Anthropic. "Browser Use Tool Documentation"（2026）
- Anthropic. "Claude Code Overview" 及更新日志（2025–2026）
- MCP 规范 2026-07-28 与 "The New MCP Roadmap"（2026 年 8 月 22 日）
- OpenAI. "Introducing the Agents API" 与 "Introducing dots"（2026 年 9 月）
- OpenAI. "Our decision on Cursor following its acquisition by SpaceX"（2026 年 8 月 28 日）
- Google. Gemini API Computer Use 文档与更新日志（2026）
- XLANG Lab. OSWorld 2.0 排行榜（2026 年 9 月）
- Gartner. "AI Agent Adoption Projections"（2025–2026）
- Cursor、Devin Desktop（原 Windsurf）、Cline 与 GitHub Copilot 官方文档及更新日志（2025–2026）
- GitHub. "Route and orchestrate models with GitHub Copilot Fusion"（更新日志，2026 年 10 月 28 日）
- Model Context Protocol. SEP-3398 "Release Cycle Updates" 与 SEP-3392 "Extension Lifecycle"（2026 年 10 月）

---

*下一节：[工具使用智能体的架构模式](02-architecture-patterns.md)*
