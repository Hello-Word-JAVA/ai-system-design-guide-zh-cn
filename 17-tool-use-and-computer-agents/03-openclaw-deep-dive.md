# OpenClaw 深度解析：开源个人 AI 智能体

OpenClaw 是一款**开源、自托管（Self-Hosted）的个人 AI 智能体**，它以即时通讯平台作为主要交互界面，通过 LLM 执行各类任务。你可以通过 WhatsApp、Telegram、Slack、Discord 或 Signal 向它发送消息，而它则会通过运行 Shell 命令、控制浏览器、管理日历、处理邮件以及编排多步骤工作流来为你完成操作并回复结果。

## 目录

- [什么是 OpenClaw](#what-is-openclaw)
- [发展历史：从 Clawdbot 到 Moltbot 再到 OpenClaw](#history)
- [架构深度解析](#architecture)
- [AgentSkills 技能系统](#the-agentskills-system)
- [LLM 模型提供商配置](#llm-provider-configuration)
- [消息平台集成](#messaging-platform-integrations)
- [安全模型](#security-model)
- [部署模式](#deployment-patterns)
- [性能优化与扩展](#performance-optimization-and-scaling)
- [真实应用场景](#real-world-use-cases)
- [局限性与不适用场景](#limitations-and-when-not-to-use-openclaw)
- [2026 年 Anthropic 订阅政策事件](#the-2026-anthropic-subscription-policy-incident)
- [与其他替代方案的对比](#comparison-with-alternatives)
- [快速入门：安装配置指南](#getting-started)
- [系统设计面试视角](#system-design-interview-angle)
- [参考资料](#references)

---

## 什么是 OpenClaw <a id="what-is-openclaw"></a>

OpenClaw 具备以下核心特征：

- **个人 AI 智能体**：它不是普通的聊天机器人，而是能代表你自主采取行动的自治智能体（Autonomous Agent）
- **自托管**：运行在你自己的机器、VPS 或树莓派（Raspberry Pi）上，因此你可以完全掌控自己的数据
- **原生消息交互（Messaging-Native）**：直接驻留在你日常使用的聊天应用中（支持 WhatsApp、Telegram、Slack、Discord、Signal、iMessage、Teams 以及其他 20 多个平台）
- **LLM 无关（LLM-Agnostic）**：兼容 Claude、GPT、Gemini、Muse Spark、DeepSeek 或本地模型（近期版本新增支持 GPT-6.1 Sol、GPT-6 Astra、Fable 5.1 以及 Muse Spark 1.3）
- **技能可扩展（Skill-Extensible）**：内置约 50 个开箱即用的技能（Bundled Plugins 还会附带更多），拥有公共技能仓库（ClawHub），并采用极简格式编写自定义技能
- **完全开源**：采用 MIT 许可证，截至 2026 年 11 月初在 GitHub 上已获得约 39.4 万 Star 和 8.3 万 Fork
- **基金会治理**：由独立非营利组织 OpenClaw Foundation（501(c)(3)）托管，该基金会雇佣核心团队并对发布版本进行签名。项目没有付费层级、托管服务或代币（Token），README 中明确表示 OpenAI 是“捐赠方而非所有者”（Amazon、Red Hat、NVIDIA 和 GitHub 也在其他捐赠方及基础设施支持者之列）
- **双发布轨道（Two Release Trains）**：日历版本号构建（Calendar-versioned builds，如 2026 年 9 月 30 日发布的 2026.9.7）以及项目视为 LTS 长期支持线的纯网关扩展稳定版构建（Gateway-only extended-stable builds，如 10 月 2 日发布的 2026.8.35）。生产环境的网关建议锁定在扩展稳定版轨道

```
# 最简单的启动方式（macOS / Linux / WSL2）
curl -fsSL https://openclaw.ai/install.sh | bash

# 或者通过 npm 安装（需要 Node 24.16+ 或 26.1+；推荐使用 Node 26）
# --allow-scripts 需要 npm 11.16+；在较旧版本的 npm 上请省略该参数
npm install -g openclaw@latest --allow-scripts=openclaw
openclaw onboard --install-daemon
openclaw gateway status
```

**与传统聊天机器人的关键区别：**
- 普通聊天助手：你输入文字，它回复文字
- OpenClaw：你发送指令，它**付诸行动**：运行命令、编辑文件、发送邮件、控制智能家居设备、管理你的日程

云端聊天助手也正在从另一侧缩小这一差距。OpenAI dots（于 2026 年 9 月 29 日发布）和 Meta Muse（9 月 8 日）为托管助手配备了专属云端电脑；Anthropic 正在将 Cowork 集成到 Claude 应用中，由 Claude 在执行操作前请求用户批准；而 Anthropic 的 Claude Duet（研究预览版，2026 年 10 月 21 日）更进一步，作为一个拥有专属云端电脑和浏览器的主动式智能体，可跨已连接的应用协同工作（参见[持久化智能体对比表](01-tool-use-landscape.md)）。如今，OpenClaw 真正的差异化优势在于自托管、模型自由选择以及全渠道消息触达能力，而不再仅仅是“执行操作的能力”。

---

## 发展历史 <a id="history"></a>

### 命名演变时间线

| 日期 | 名称 | 事件 |
|------|------|------|
| 2025 年 11 月 | **Clawdbot** | Peter Steinberger 发布首个原型，耗时约一小时构建完成 |
| 2026 年 1 月 | 2,000 Stars | 早期尝鲜者发现并关注该项目 |
| 2026 年 1 月 27 日 | **Moltbot** | 因 Anthropic 商标投诉而更名（保留了龙虾主题形象） |
| 2026 年 1 月 30 日 | **OpenClaw** | 再次更名；Steinberger 觉得“Moltbot”读起来很拗口 |
| 2026 年 2 月 | 145,000+ Stars | 爆发式增长，超越众多老牌开源项目 |
| 2026 年 2 月 14 日 | （未更名） | Steinberger 加入 OpenAI，称此举是为了获取规模化发展所需的资源 |
| 2026 年 3 月 | 250,000+ Stars | 在 GitHub 上超越 React，成为史上增长最快的开源项目之一 |
| 2026 年 9 月 30 日 | ~391,000 Stars | 移交独立的 OpenClaw Foundation 托管；在日历发布版本之外并行提供扩展稳定版（等价于 LTS）网关构建 |

### 创建者

Peter Steinberger 是一位奥地利软件工程师，此前曾花费 13 年时间打造全球开发者广泛使用的 PDF 工具包 PSPDFKit，并于 2024 年出售了该公司。他自称为“氛围编程者（Vibe Coder）”，并曾直言自己会发布连自己都没读过的代码——这恰恰体现了 AI 优先（AI-first）开发的新理念：人类提供意图，AI 负责实现。

### 爆火的原因

OpenClaw 之所以引起广泛共鸣，是因为它解决了一个真实痛点：LLM 能力强大，却是无状态的（Stateless）。每次对话都必须从零开始。OpenClaw 为 LLM 赋予了**持久性（Persistence）**（跨会话记忆）、**自主能动性（Agency）**（行动能力，而不仅仅是对话）以及**触达能力（Reach）**（与你日常使用的应用无缝集成）。同时，它开源且支持自托管的特性意味着任何人都可以在不必将个人数据托付给第三方服务的情况下运行它。

---

## 架构设计 <a id="architecture"></a>

### 高层架构概览

```
                         OPENCLAW 系统架构
 ============================================================

     消息平台                        OpenClaw 网关               LLM 提供商
 ┌──────────────┐              ┌─────────────────────┐     ┌──────────────┐
 │  WhatsApp    │──┐           │                     │     │  Anthropic   │
 │  (Baileys)   │  │           │      GATEWAY        │     │  (Claude)    │
 ├──────────────┤  │   通道    │   ┌──────────────┐  │     ├──────────────┤
 │  Telegram    │──┼──适配器───┼──>│  Router 路由 │  │     │  OpenAI      │
 │  (grammY)    │  │           │   │  (会话与绑定) │  │     │  (GPT-6)     │
 ├──────────────┤  │           │   └──────┬───────┘  │     ├──────────────┤
 │  Slack       │──┤           │          │          │     │  Google      │
 │  (Bolt)      │  │           │   ┌──────▼───────┐  │     │  (Gemini)    │
 ├──────────────┤  │           │   │ Agent Runtime│──┼────>├──────────────┤
 │  Discord     │──┤           │   │ (AI 循环,    │  │     │  DeepSeek    │
 │  (discord.js)│  │           │   │  工具调用,   │  │     ├──────────────┤
 ├──────────────┤  │           │   │  记忆管理)   │  │     │  Local /     │
 │  Signal      │──┤           │   └──────┬───────┘  │     │  Ollama      │
 │  (signal-cli)│  │           │          │          │     └──────────────┘
 ├──────────────┤  │           │   ┌──────▼───────┐  │
 │  iMessage    │──┤           │   │  Tool Layer  │  │      工具与技能
 │  (imsg)      │  │           │   │  (技能,      │──┼────>┌──────────────┐
 ├──────────────┤  │           │   │   浏览器,    │  │     │ Shell 执行   │
 │  Teams       │──┘           │   │   文件, 定时)│  │     │ 浏览器控制   │
 │  IRC, Matrix │              │   └──────────────┘  │     │ 文件 I/O     │
 │  以及 20+... │              │                     │     │ 日历 / 邮件  │
 └──────────────┘              │   ┌──────────────┐  │     │ 100+ 更多... │
                               │   │  记忆与状态  │  │     └──────────────┘
                               │   │  (会话,      │──┼────>┌──────────────┐
                               │   │   工作区)    │  │     │ ~/.openclaw/ │
                               │   └──────────────┘  │     │ (状态, 记忆, │
                               └─────────────────────┘     │  配置文件)   │
                                                           └──────────────┘
                                localhost:18789
```

### 核心组件

**1. 网关（The Gateway）**

网关是一个长期运行的 WebSocket 服务器（默认地址：`localhost:18789`），作为会话、路由和通道连接的唯一真实数据源（Single Source of Truth）。它负责处理：

- 通过通道适配器接收来自所有消息平台的连接
- 将消息路由至正确的智能体
- 会话管理与状态持久化
- 身份认证与访问控制
- 配置变更的热重载（Hot-Reloading）

**2. 通道适配器（Channel Adapters）**

当消息从任意平台到达时，通道适配器会将其规范化（Normalize）为统一的标准内部格式。每个适配器内部都封装了对应平台的专用库：

| 平台 | 适配器库 | 协议 |
|------|----------|------|
| WhatsApp | Baileys | WebSocket（非官方协议） |
| Telegram | grammY | Bot API |
| Slack | Bolt | Events API |
| Discord | discord.js | Gateway API |
| Signal | signal-cli | signal-cli 守护进程（原生或容器化） |
| iMessage | imsg（官方插件；已移除对 BlueBubbles 的支持） | 基于 stdio 的 JSON-RPC |
| IRC | irc-framework | IRC 协议 |
| Matrix | matrix-js-sdk | Matrix 协议 |
| Microsoft Teams | Bot Framework | REST API |

**3. 智能体运行时（Agent Runtime）**

智能体运行时即核心的 AI 执行循环（AI Loop）。对于每条传入消息，它会执行以下步骤：

1. 从会话历史、工作区记忆和相关技能中组装上下文
2. 将组装好的 Prompt 发送给已配置的 LLM
3. 接收模型返回的工具调用（Tool Calls）指令
4. 调用系统能力执行工具操作
5. 将执行结果返回给模型，进入下一轮迭代
6. 持久化更新后的状态（记忆、文件、会话历史）

**4. 多智能体路由（Multi-Agent Routing）**

OpenClaw 支持在单个网关进程内运行多个智能体。每个智能体都拥有自己独立的工作区（`workspace`）、`agentDir`、会话和工具配置。智能体在 `agents.entries` 下声明，入站消息则通过顶层 `bindings` 按照通道（`channel`）、账号（`account`）或对端（`peer`）进行匹配路由：

```json5
{
  agents: {
    entries: {
      work: { workspace: "~/.openclaw/workspace-work" },
      home: { workspace: "~/.openclaw/workspace-home" },
      devops: { workspace: "~/.openclaw/workspace-devops" },
    },
  },
  bindings: [
    { agentId: "work", match: { channel: "slack", accountId: "*" } },
    { agentId: "home", match: { channel: "whatsapp", accountId: "personal" } },
    { agentId: "home", match: { channel: "telegram", accountId: "*" } },
    { agentId: "devops", match: { channel: "discord", accountId: "*" } },
  ],
}
```

运行 `openclaw agents list --bindings` 可以查看每条路由最终解析到哪个智能体。如果旧版配置使用了 `agents.list` 数组，可通过 `openclaw doctor --fix` 进行迁移。

这意味着你可以在一个网关内同时运行 Slack 上的工作助手、WhatsApp 上的个人助手以及 Discord 上的 DevOps 机器人，并且三者的记忆与权限完全隔离。

---

## AgentSkills 技能系统 <a id="the-agentskills-system"></a>

### 技能的工作原理

技能（Skills）是 OpenClaw 获得超越基础对话能力的扩展机制。每个技能本质上是一个目录，其中包含一个带有 YAML Frontmatter（元数据）和 Markdown 指令（行为定义）的 `SKILL.md` 文件。只有 `name` 和 `description` 是必填字段；可选的 `metadata.openclaw` 字段块则用于根据宿主机的实际环境条件来门控（Gate）该技能是否加载。

```
~/.openclaw/skills/
  weather/
    SKILL.md           # 必填：元数据 + 行为指令
    scripts/
      fetch_weather.py # 可选：可执行脚本
    references/
      api_docs.md      # 可选：补充参考文档

  email-manager/
    SKILL.md
    scripts/
      process_inbox.py
```

### SKILL.md 格式

```yaml
---
name: weather-lookup
description: >
  获取任意地点的当前天气和天气预报。当用户询问温度、降雨、风力
  或是否需要带伞时使用。
metadata: {"openclaw": {"requires": {"bins": ["curl"]}, "os": ["darwin", "linux"]}}
---

# 天气查询技能

当用户询问天气时：

1. 使用 web_search 工具查找当前天气状况
2. 提取温度、湿度、风速和天气预报
3. 以简洁易读的格式呈现
4. 同时包含公制和英制单位

## 示例回复格式

"旧金山当前气温 72F (22C)，局部多云。
天气预报：周四前晴朗，预计周五有雨。"
```

格式中没有单独的“触发关键词”字段。模型直接依据 `description` 来进行匹配，因此应当按照“它能做什么，以及何时使用它”来编写描述。

### 技能解析优先级

技能可以存放在多个位置。当发生同名冲突时，作用域越局部的副本优先级越高：

```
优先级（从高到低）：
  1. <workspace>/skills/             # 项目级专属技能
  2. <workspace>/.agents/skills/     # 项目级智能体技能
  3. ~/.agents/skills/               # 个人级智能体技能
  4. ~/.openclaw/skills/             # 托管/本地技能（位于状态目录中）
  5. Per-agent workshop skills       # 位于单个智能体目录下的工作坊技能
  6. Bundled skills                  # 随 OpenClaw 内置发布的技能
  7. skills.load.extraDirs, plugins  # 额外目录与插件提供的技能
```

如果为单个智能体配置了非空的白名单（`agents.entries.<id>.skills`），该列表将作为该智能体的最终技能集合；它会直接**替换** `agents.defaults.skills`，而不是与之合并。

### 选择性注入（Selective Injection）

OpenClaw **不会**将所有技能的完整指令都注入每一次 Prompt 中。系统首先会运行两层过滤：加载时门控（Load-time Gating）会剔除不满足 `metadata.openclaw` 环境要求的技能（如缺少二进制工具、环境变量、配置项或操作系统不匹配），随后智能体的技能白名单会过滤掉其余技能。符合条件的技能会以紧凑的 XML 列表形式（包含名称、描述和路径）放入系统提示词（System Prompt）中——官方文件估算每个技能约占用 24 个 Token 再加上这些字段本身的长度。完整的 `SKILL.md` 正文仅在需要时按需读取，同时系统还提供 `skills_search` 工具来查找未能装入 Prompt 预算的技能。这与其他地方的 Agent Skills 一样，采用了**渐进式披露（Progressive Disclosure）**设计：单个技能的开销很小，但每一轮对话都会产生这一开销。粗略估算：200 个符合条件的技能（每个带有一两句话的描述）就会在常驻 Prompt 中增加 10K-15K Token，这也是技能白名单机制至关重要的原因。

### 创建自定义技能

```bash
# 创建技能目录
mkdir -p ~/.openclaw/skills/deploy-checker
cd ~/.openclaw/skills/deploy-checker

# 创建 SKILL.md
cat > SKILL.md << 'EOF'
---
name: deploy-checker
description: >
  监控预发布（staging）和生产（production）环境的部署状态：健康检查端点、
  近期提交记录和 CI 状态。当被问及预发布或生产环境是否正常、
  或最近一次部署内容时使用。
metadata: {"openclaw": {"requires": {"bins": ["curl", "git"]}}}
---

# 部署状态检查器

当被问及部署状态时：

1. 运行 `curl -s https://staging.myapp.com/health` 检查预发布环境
2. 运行 `curl -s https://myapp.com/health` 检查生产环境
3. 查看近期 git 日志：`git log --oneline -5`
4. 以清晰的格式汇报状态

## 回复格式

Staging: [UP/DOWN] - version X.Y.Z - deployed 2h ago
Production: [UP/DOWN] - version X.Y.Z - deployed 1d ago
Last 3 commits: ...
EOF
```

### 社区技能生态

OpenClaw 的技能生态发展极为迅速，社区维护的技能合集已包含数千个技能，覆盖 DevOps、家庭自动化、内容创作、数据分析等众多领域。官方公共仓库为 ClawHub，可通过 `openclaw skills install @owner/<slug>` 从中安装技能。然而，这种开放性也伴随着风险：官方文档明确提示用户应将第三方技能视为不可信代码，在启用前务必先阅读源码并优先在沙箱中运行；早期的技能目录中确实曾出现过包含恶意脚本的安全事件。

---

## LLM 模型提供商配置 <a id="llm-provider-configuration"></a>

### 配置文件

OpenClaw 从 `~/.openclaw/openclaw.json` 读取配置（采用 JSON5 格式：允许注释和尾随逗号）。网关会监听该文件，并通过热重载自动应用更改。

官方提供商插件（Anthropic、OpenAI、Google、DeepSeek、Ollama 及其他许多厂商）通常只需要配置凭证，这些凭证可由 `openclaw onboard` 保存，也可以从 `ANTHROPIC_API_KEY`、`OPENAI_API_KEY` 和 `DEEPSEEK_API_KEY` 等环境变量中读取；少数插件（包括 DeepSeek）需要先运行一行 `openclaw plugins install`。模型引用统一使用 `provider/model` 格式。`models.providers` 配置块则用于自定义 Base URL、代理以及自托管的 OpenAI 兼容服务器：

```json5
{
  // 默认模型及跨厂商回退链（fallback chain）
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-5-5",
        fallbacks: ["openai/gpt-6-sol", "deepseek/deepseek-flash"],  // deepseek-flash = V4.1-Flash
      },
    },
  },

  // 自定义提供商：内部 OpenAI 兼容网关
  models: {
    mode: "merge",
    providers: {
      "corp-gateway": {
        baseUrl: "https://llm-gateway.internal.example.com/v1",
        apiKey: "${CORP_GATEWAY_KEY}",  // 环境变量替换
        api: "openai-completions",
        models: [{ id: "qwen3.8-27b", name: "Qwen3.8 27B", maxTokens: 4096 }],
      },
    },
  },
}
```

有两个容易踩坑的细节需要注意。首先，对于 Ollama，请务必使用原生 URL（`http://localhost:11434`），而不要使用 OpenAI 兼容的 `/v1` 路径：文档警告称 `/v1` 路径会破坏工具调用（Tool Calling），导致模型将原始工具调用 JSON 当作普通文本输出。其次，回退链（`fallbacks`）仅挂载在已配置的默认模型上；为单个智能体单独指定模型时是严格模式（无回退），除非该智能体自己的配置条目中显式列出了 `fallbacks`。

### 模型提供商选择策略

| 提供商 | 最适用场景 | 权衡与注意事项 |
|--------|------------|----------------|
| Anthropic (Claude) | 复杂推理、编程任务、长上下文（Sonnet 5.5 和 Opus 5.5 在 1M Token 内统一计费）；Haiku 5.5（在 100K Token 以内的 Prompt 定价为 $0.10/$0.50 每 1M Token）适合廉价的工具类与路由调用 | 顶级型号成本较高：Opus 5.5 挂牌价为 $4/$20 每 1M Token，Fable 5.1 高达 $10/$50。Opus 5.5 无法关闭思考模式（Thinking）。Haiku 5.5 一旦 Prompt 超过 100K Token（包含缓存读取和写入在内），整次请求将按 $0.50/$2.50 计费，长历史对话的智能体很容易在不知不觉中跨过该阈值 |
| OpenAI (GPT-6 系列) | 通用主力；GPT-6 Luna（$0.10/$0.50）适合低成本路由，GPT-6.1 Terra（$1/$5，10 月 26 日发布）定位中端，GPT-6 Sol 或 GPT-6.1 Sol（$2/$10）作为主力工作模型 | 超过 272K 输入 Token 的请求将全部按长上下文费率计费 |
| Google (Gemini) | 预算敏感型测试，免费额度慷慨；Gemini 3.8 Flash 在 2026 年 12 月 31 日前享受 $0.75/$3.75 推广价；Gemini 4 Argon（10 月 13 日正式发布）用于更难的任务，2026 年 11 月 30 日前为 $2/$10 | Flash 将于 2027 年 1 月 1 日翻倍至 $1.50/$7.50，Argon 将于 2026 年 12 月 1 日涨至 $4/$20；Argon 仅支持隐式缓存（Implicit Caching）；在 Artificial Analysis Intelligence Index v5.0 上得分为 50，而 Opus 5.5 为 58 |
| DeepSeek | 最便宜的托管方案：V4.1-Flash（`deepseek-flash`）高峰时段 $0.30/$1.20 每 1M Token，非高峰时段半价；V4-Pro 仍提供服务，高峰期 $1.32/$3.96；支持 1M 上下文；最适合高吞吐且缓存友好的工作负载 | 工作日高峰窗口期（01:00-04:00 及 06:00-10:00 UTC）价格翻倍；旧模型名称会由新模型提供服务，因此务必固定版本并验证；提供 MIT 权重，也可自托管 |
| 本地模型 (Ollama) | 隐私极度敏感、离线运行场景 | 需要较强的硬件配置，输出质量相对较低 |

### OpenClaw 内部的模型路由

你可以为不同的智能体配置不同的模型，从而实现成本优化：

```json5
{
  agents: {
    defaults: {
      model: "openai/gpt-6-luna",  // 低成本默认模型
    },
    entries: {
      coding: {
        workspace: "~/.openclaw/workspace-coding",
        // 编程使用高端模型，并配置专属回退链（否则单智能体模型为严格模式）
        model: { primary: "anthropic/claude-sonnet-5-5", fallbacks: ["openai/gpt-6.1-sol"] },
      },
      reminders: {
        workspace: "~/.openclaw/workspace-reminders",
        model: "google/gemini-3.8-flash",  // 简单任务使用低价模型
      },
    },
  },
  // 通过顶层 bindings 将通道或对端路由至这些智能体（见“多智能体路由”）
}
```

`agents.defaults.utilityModel` 用于封堵另一处成本漏洞：例如生成会话标题、进度播报等短小的内部调用。如果未设置该项，OpenClaw 会在主提供商存在声明的小型模型时自动使用它。

---

## 消息平台集成 <a id="messaging-platform-integrations"></a>

OpenClaw 通过其通道适配器架构支持 20 多个消息平台。Telegram 内置在核心安装中，也是官方文档推荐的第一个接入通道（只需一个 Bot Token，无需额外插件）。大多数其他通道作为官方插件按需安装（运行 `openclaw plugins install @openclaw/<id>`，或在 `openclaw onboard` 引导过程中安装），而少数通道（如微信）则在主仓库之外维护。每个插件都是直接运行在网关内部的代码，因此应当像审查技能一样审查插件代码。

### 支持的平台列表

| 平台 | 依赖库 | 状态 | 说明 |
|------|--------|------|------|
| WhatsApp | Baileys | 稳定 | 非官方 API；需要个人账号 |
| Telegram | grammY | 稳定 | 官方 Bot API；最可靠的通道 |
| Slack | Bolt | 稳定 | 需要安装工作区应用 |
| Discord | discord.js | 稳定 | 需要 Bot Token |
| Signal | signal-cli | 稳定 | 需要关联设备；支持原生守护进程或容器 |
| iMessage | imsg | 稳定 | 仅限 macOS；通过 JSON-RPC 运行的官方插件（已移除 BlueBubbles 支持） |
| Google Chat | Chat API | 稳定 | 需要工作区管理员审批 |
| Microsoft Teams | Bot Framework | 已支持 | 官方插件；2026 年初为 Beta 版，现已成为 README 中的主打通道之一 |
| IRC | irc-framework | 稳定 | 支持经典 IRC 协议 |
| Matrix | matrix-js-sdk | 稳定 | 联邦式架构，对自托管友好 |
| Mattermost | API | 稳定 | 可自托管的 Slack 替代方案 |
| LINE | Messaging API | 稳定 | 在日本及东南亚地区流行 |
| 飞书 (Feishu / Lark) | Open API | 稳定 | 在中国广泛使用 |
| Twitch | TMI.js | 稳定 | 仅支持聊天室消息 |
| 微信 (WeChat) | openclaw-weixin（外部插件） | Beta | 在 OpenClaw 主仓库之外维护 |
| Nostr | NIP-04 | Beta | 去中心化协议上的加密私信 |
| WebChat | 内置 | 稳定 | 基于浏览器的备用聊天界面 |
| A2A | A2A 1.0 JSON-RPC（内置插件） | 已支持 | 并非聊天应用：允许外部智能体向你的 OpenClaw 智能体发送消息，因此请像对待人类发送者一样对其应用白名单限制 |

### 跨通道的统一上下文

一项关键的架构决策在于：网关在所有通道之间维护着**统一的记忆系统**。如果你在 WhatsApp 上告诉智能体某件事，当你随后从 Slack 发消息时它依然记得。这意味着无论你通过哪个应用联系你的 AI 智能体，它都拥有一致的上下文。

```
          WhatsApp ──┐
          Telegram ──┤     ┌──────────────────────┐
          Slack    ──┼────>│     共享记忆池       │
          Discord  ──┤     │  (按智能体隔离的     │
          Signal   ──┘     │   跨通道会话记忆)    │
                           └──────────────────────┘
```

---

## 安全模型 <a id="security-model"></a>

### 安全设计理念

OpenClaw 的安全模型基于“个人助手”威胁模型：即存在一名受信任的操作者，以及可能运行的多个智能体。其优先级顺序为：

1. **身份优先（Identity first）**：谁被允许与机器人对话？
2. **作用域其次（Scope next）**：机器人被允许在哪里采取行动？
3. **模型最后（Model last）**：假设模型可能被操纵（Prompt Injection 等），必须限制爆炸半径（Blast Radius）

### 权限分层

```
 第 1 层：通道身份认证 (Channel Authentication)
 ────────────────────────────────────────────────
 谁可以向机器人发消息？
 按通道配置白名单（allowlists）。
 未知私信发送者默认只会收到一个配对码，而不会得到响应。

 第 2 层：智能体工具允许/拒绝 (Agent Tool Allow/Deny)
 ────────────────────────────────────────────────
 该智能体可以使用哪些工具？
 在 agents.entries.<id>.tools 中按智能体单独配置。

 第 3 层：沙箱工具策略 (Sandbox Tool Policy)
 ────────────────────────────────────────────────
 独立于智能体权限之外。
 即使智能体允许某个工具，沙箱策略仍可能将其拦截。

 第 4 层：提权访问 (Elevated Access)
 ────────────────────────────────────────────────
 部分工具需要宿主机级别（host-level）的访问权限。
 通过全局与单智能体的 allowFrom 列表双重门控；智能体
 门控只能收窄而不能放宽全局列表，发送者必须同时通过两层检查。
```

### 沙箱隔离（Sandbox Isolation）

沙箱机制**默认处于关闭状态**：除非你显式配置，否则主会话（main session）的工具会直接在宿主机上运行。建议至少为非主会话（子智能体、定时任务、隔离任务）开启沙箱，或者干脆为所有会话开启：

```json5
// ~/.openclaw/openclaw.json
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",          // "off"（默认）| "non-main" | "all"
        backend: "docker",
        scope: "session",          // 每个会话一个容器；"agent" 则每个智能体共享一个容器
        workspaceAccess: "none",   // 智能体工作区在沙箱内部不可见
        docker: {
          image: "openclaw-sandbox:bookworm-slim",
          network: "none",         // 禁止任何出站网络连接
          readOnlyRoot: true,
          capDrop: ["ALL"],
        },
      },
    },
  },
}
```

当配置 `network: "none"`（Docker 后端的默认值）时，处于沙箱中的子智能体即使运行了恶意代码，也无法发起出站请求、无法外泄数据，也无法访问外部服务。但需要注意其中的权衡：`non-main` 模式会让你的主对话——也就是拥有最多上下文和最高权限的那个会话——依然直接运行在宿主机上。

### 关键安全警告

**回环地址（Loopback）是第一道防线**：宿主机部署默认将网关绑定到回环地址（localhost），因此网络可达性本身承担了大部分安全防护工作。然而，如果网关部署在配置不当的反向代理之后，且该代理将所有外部请求都转发给 localhost，那么所有外部调用者在网关看来都来自回环地址，原本仅授予本地连接的权限就会瞬间暴露给整个互联网。容器镜像则会绑定到对外暴露的网卡接口，转而依赖自动生成的网关 Token 进行防护。远程部署时务必始终开启网关认证，并牢记该项目仅支持单网关单受信任操作者，而不适用于相互敌对的多租户隔离（Multi-Tenant Isolation）场景。

**技能供应链安全**：社区技能目录曾多次发生恶意软件包事件。安装任何第三方技能前务必仔细审查源码。锁定技能版本时，应当按内容哈希固定，而不是按 Git Ref 固定：Plugin4Shell（AIR Security，2026 年 9 月披露）的研究表明，当智能体安装通过 SHA 固定的插件时，仍可能解析到攻击者的代码——仓库所有者只需创建一个以该 SHA 值命名的分支并将其设为默认分支，而智能体从未校验实际检出的提交（Commit）是否匹配。MCP 技能扩展（`io.modelcontextprotocol/skills`；SEP 于 2026 年 9 月 13 日定稿，在新扩展生命周期下处于 Beta 阶段，并于 10 月 23 日随 TypeScript SDK 2.4.0 发布）采取了同样的安全思路：引入基于 SHA-256 的文件清单（Manifest），一旦有任何文件被修改、新增或删除，授权即自动失效。对于不完全信任的技能，请务必使用沙箱运行。

### 安全加固检查清单

```
[x] 每次修改配置后运行 `openclaw security audit`
[x] 将状态目录权限设置为 700
[x] 配置通道白名单（切勿完全敞开）
[x] 保持开启私信（DM）配对机制；显式批准发送者
[x] 为子智能体和定时任务启用沙箱（mode: "non-main" 或 "all"）
[x] 将网关版本锁定在扩展稳定版（extended-stable）发布轨道
[x] 使用环境变量存储 API 密钥，绝不硬编码
[x] 如需远程访问，将网关置于带身份认证的反向代理之后
[x] 安装所有第三方技能前进行代码审查
[x] 为异常工具调用建立监控告警
[x] 将提权工具（elevated tool）访问权限限制给特定用户
[x] 以非 root 用户身份运行网关
[x] 为 WebSocket 连接启用 TLS 加密
```

---

## 部署模式

### 方案 1：本地安装（最快上手）

```bash
# 安装 CLI，随后通过引导流程配置密钥、消息渠道与后台服务
npm install -g openclaw@latest --allow-scripts=openclaw
openclaw onboard --install-daemon
openclaw gateway status
openclaw security audit
```

**环境要求**：Node.js 24.16+ 或 26.1+（推荐 Node 26）、512MB 内存，支持 macOS、Linux 或 Windows（WSL2 或 PowerShell 安装程序）。

### 方案 2：Docker（生产环境推荐）

仓库中的 `./scripts/docker/setup.sh` 脚本会构建或拉取镜像、运行引导配置，并将网关 Token 写入 `.env`。如果你自行管理 compose，对应的最小服务配置如下：

```yaml
# docker-compose.yml
services:
  openclaw-gateway:
    image: ghcr.io/openclaw/openclaw:extended-stable  # 类似 LTS 的长期支持分支；:latest 跟踪稳定版
                                                      # 发布；-browser 变体镜像内置了 Chromium
    restart: unless-stopped
    ports:
      - "127.0.0.1:18789:18789"               # 避免将该端口暴露在公网网卡上
    volumes:
      - ./openclaw-state:/home/node/.openclaw # 配置、状态与记忆数据
    environment:
      - OPENCLAW_GATEWAY_TOKEN=${OPENCLAW_GATEWAY_TOKEN}  # 容器镜像会绑定到对外暴露的接口
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    mem_limit: 2g
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

```bash
docker compose up -d
docker compose logs -f openclaw-gateway  # 实时查看日志
```

### 方案 3：云端 VPS（全天候运行）

OpenClaw 非常轻量：任何具备 512MB 内存和 1 核 CPU 的机器即可运行。每月 \$4-6 美元的 VPS 就能满足需求。

**快速部署选项：**
- **DigitalOcean**：一键部署应用（1-Click App），内置安全加固配置
- **Railway**：GitHub README 提供的一键部署按钮（约 5 分钟完成）
- **Contabo**：为 VPS 套餐提供免费的一键 OpenClaw 附加组件
- **AWS Lightsail**：每月 \$3.50 美元的实例即可流畅运行
- **Raspberry Pi**：在配备 4GB 内存的树莓派 4 上运行良好

### 生产环境架构

```
                      生产环境部署架构
 ====================================================

  互联网 (Internet)
     │
     ▼
 ┌───────────────┐
 │  Cloudflare   │     SSL 卸载
 │  (CDN/WAF)    │     DDoS 防护
 └───────┬───────┘
         │
         ▼
 ┌───────────────┐
 │  Nginx        │     反向代理
 │  (带身份认证)  │     速率限制
 └───────┬───────┘     WebSocket 协议升级
         │
         ▼
 ┌───────────────────────────────────────┐
 │  Docker                               │
 │  ┌─────────────────────────────────┐  │
 │  │  openclaw-gateway               │  │
 │  │  (主进程)                        │  │
 │  └────────────┬────────────────────┘  │
 │               │                       │
 │  ┌────────────▼────────────────────┐  │
 │  │  openclaw-sandbox               │  │
 │  │  (隔离的子智能体)                 │  │
 │  │  network: none                  │  │
 │  └─────────────────────────────────┘  │
 │                                       │
 │  挂载卷: ./openclaw-state (700)       │
 └───────────────────────────────────────┘
         │
         ▼
    LLM API
    (Anthropic、OpenAI 等)
```

### 远程访问的 Nginx 配置

```nginx
# /etc/nginx/sites-available/openclaw
server {
    listen 443 ssl http2;
    server_name openclaw.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/openclaw.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/openclaw.yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:18789;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        # 为 Web 界面启用基础身份认证（Basic Auth）
        auth_basic "OpenClaw";
        auth_basic_user_file /etc/nginx/.htpasswd;
    }
}
```

---

## 性能优化与扩缩容

### 内存配置指南

| 部署场景 | 推荐内存 | 原因说明 |
|---------|---------|---------|
| 个人轻度使用 | 512MB - 1GB | 技能数量少，对话较短 |
| 个人日常使用 | 4GB | 中等数量的技能，包含浏览器自动化 |
| 团队或高频使用 | 8GB | 多智能体，并发会话 |
| 生产环境标准配置 | 16GB | 完整技能套件，重度自动化任务 |

### 上下文窗口管理

随着对话历史增长，有两项成本会随之攀升。注意力机制的计算量随上下文长度呈二次方增长，这在长 Prompt 下直接体现为推理延迟。账单费用同样如此：每一轮对话都会重新发送完整会话历史，因此除非稳定的前缀部分能够命中提示词缓存（Prompt Caching），否则单次对话消耗的输入 Token 总量大致会随对话轮次的平方增长。实用优化建议：

- **限制上下文窗口（Context Window）**：100K Token 已能满足绝大多数任务需求
- **适时开启新会话**：长对话历史会累积数百条消息，建议定期重启新对话
- **禁用未使用的技能**：每一个已加载的技能都会占用上下文预算
- **保持前缀可缓存**：将 `SOUL.md`、`AGENTS.md` 以及技能描述置于 Prompt 最前端，并在各轮对话间保持内容稳定。在大多数 Claude 模型上，缓存读取仅按输入单价的 0.1 倍计费（Opus 5.5 和 Sonnet 5.5 为 0.05 倍，Fable 5.1 为 0.025 倍），OpenAI 的 GPT-5.6 和 GPT-6 模型也为 0.1 倍（GPT-6.1 Sol 和 GPT-6.1 Terra 为 0.05 倍）。因此，预热后的稳定前缀几乎零成本，而未命中缓存的冷前缀则按全额输入价格计费

### 技能优化

```
 推荐：仅启用当前正在活跃使用的技能
 推荐：编写简明扼要的 SKILL.md 描述
 推荐：在描述中明确说明该技能的适用时机
 推荐：为每个智能体配置独立的技能白名单

 避免：抱着“以防万一”的心态启用全部技能
 避免：编写冗长啰嗦的技能指令
 避免：同时加载 50 个以上的技能
```

每一个启用的技能都会增加智能体在每一轮中必须评估的上下文负担。如果某个技能在过去一周内都未被使用过，请将其禁用。

### 延迟优化

1. **减少深度思考开销**：`thinkingDefault` 配置项用于控制内部推理过程。对于实时交互场景，跳过思维链（Chain-of-Thought）可以大幅缩短响应时间。最新的 Claude 模型不再允许彻底关闭思考模式（Opus 5.5 始终开启思考；Sonnet 5.5 的最低档位为 `between_tools`，传入 `disabled` 会返回 HTTP 400），因此改为调低思考投入等级，或将延迟敏感型智能体路由至支持关闭思考的模型
2. **使用更快的模型**：将简单任务（提醒、信息查询等）路由至更小的模型
3. **就近部署模型服务**：选择距离服务器地理位置更近的 LLM 提供商和区域节点
4. **通过 Docker 监控资源**：在网关容器上运行 `docker stats`，实时监测资源占用情况

---

## 真实应用场景

### 1. 开发工作流编排器

一个名为“Patch”的监督智能体通过 Telegram 协调 5-20 个并行的 Claude Code 实例。开发者通过手机发送高层指令，监督智能体随即拉起多个编程智能体、分配任务、审查产出、运行测试并合并代码。

```
开发者 (手机端)
     │
     ▼ Telegram 消息: "修复认证 Bug 并添加限流功能"
┌─────────────┐
│  Patch      │ (OpenClaw 监督智能体)
│  Agent      │
└──────┬──────┘
       │ 拉起并行工作智能体
       ├──> Claude Code 实例 1: 修复认证 Bug
       ├──> Claude Code 实例 2: 添加限流功能
       └──> Claude Code 实例 3: 更新测试用例
              │
              ▼
       结果合并完成，测试全部通过
       自动创建 PR
```

### 2. 大规模邮件分拣处理

一位开发者利用 himalaya CLI 集成，让 OpenClaw 接入了一个包含 15,000 封邮件的邮箱账户。该智能体处理了全部积压邮件：自动退订垃圾邮件、按紧急程度分类，并起草回复供人工审阅。

### 3. 智能家居自动化中枢

一个名为“Claudette”的智能体通过 Home Assistant 控制整套住宅，利用 ha-mcp 技能访问所有 Home Assistant 设备实体。它全部通过 WhatsApp 指令即可控制飞利浦 Hue 灯光、Elgato 设备，并根据天气预报调节锅炉参数。

### 4. 内容生产流水线

基于 Discord 并行工作节点的多智能体内容生产工作流：
- 智能体 1：调研并撰写大纲
- 智能体 2：撰写初稿
- 智能体 3：生成缩略图与社交媒体配图素材
- 监督智能体：审阅、编辑并发布

### 5. CI/CD 监控

一个全天候运行的智能体持续监控 GitHub Actions、GitLab CI 或 Jenkins，在构建失败、测试报错或部署完成时通过 Telegram 发送告警。它还能够自动对失败原因进行初步分诊并提交 Issue。

### 6. 自动化客户引导

当新客户签约时，智能体立即启动完整工作流：创建项目文件夹、发送欢迎邮件、安排启动会议，并在任务列表中加入后续跟进提醒。

---

## 局限性与不适用场景

### 已知局限性

**过度自主性（Over-autonomy）**：OpenClaw 的高度自主能力有时反而会成为隐患。你本想让它完成一件事，它却可能在推理循环中迷失方向、反复调用工具，或在执行中途自行曲解你的目标。产出结果仍需人工复核。

**配置复杂度**：想要把 OpenClaw 运行妥当，需要同时管理运行环境、权限边界、工具连接器以及执行沙箱（Sandbox）。许多用户反映花在配置上的时间甚至超过了实际使用系统的时间。

**记忆脆弱性**：如今会话历史保存在按智能体隔离的 SQLite 存储中，可在网关重启后保留，但模型跨会话仅能记住写入工作区记忆文件的内容。全新的 `/new` 会话会加载 `MEMORY.md` 以及今天和昨天的每日笔记；其余内容必须通过记忆检索才能找回，且一旦 `MEMORY.md` 超出引导预算，磁盘上的原文件虽保持完整，但注入上下文的副本会被截断。默认在后台运行的“做梦（dreaming）”整理任务会将每日笔记提炼写入 `MEMORY.md`，这虽然方便，但也同时构成了一条会写入未来所有 Prompt 的路径，因此一旦某条笔记被投毒，其影响将持续留存。

**资源消耗**：在加载大量技能时，容器可能会占用 2GB 以上的内存。冗长的对话历史会进一步加剧这一问题。

**非官方 API 风险**：WhatsApp 集成基于非官方库 Baileys。这可能会随着 WhatsApp 的更新而失效，并存在违反服务条款的风险。其他非官方适配器也存在类似隐患。

### 何时不应该使用 OpenClaw

| 场景 | 不适用原因 | 更优替代方案 |
|------|-----------|-------------|
| 多租户 SaaS 平台 | 并非针对恶意多用户隔离场景设计 | 具备严格租户边界的定制智能体框架 |
| 高风险关键业务自动化 | 执行路径不可预测，难以审计追踪 | 确定性工作流引擎（Temporal、Prefect） |
| 实时性要求极高的系统 | LLM 推理延迟（每轮 1-5 秒）过慢 | 事件驱动架构 |
| 强监管合规行业 | 缺乏合规认证，审计日志较为基础 | 具备 SOC2/HIPAA 认证的企业级 AI 平台 |
| 10 人以上团队协作 | 单一操作者信任模型无法横向扩展 | 具备完善 RBAC 权限体系的共享智能体平台 |
| 模糊开放的现实世界任务 | 最适合边界清晰、试错成本低的受控环境 | 人工操作员 |

---

## 2026 年 Anthropic 订阅政策事件

直到 2026 年 4 月，OpenClaw 借助 Claude Pro 和 Claude Max 订阅额度来驱动智能体工作一直被视为一种成本控制手段：用户可以直接使用现有的个人 Claude 订阅套餐来运行 OpenClaw，而无需按 API 费率付费。自 2026 年 4 月 4 日起，Anthropic 停止允许订阅套餐的使用额度覆盖 OpenClaw 等第三方工具框架。此类用法此后只能作为按 API 费率计费的“额外按量付费”继续运行；Anthropic 将此变更归因于算力容量压力，并指出部分第三方工具绕过了提示词缓存。对于重度智能体工作负载，实际成本瞬间飙升数倍：媒体估算该类用量此前通过订阅获得的折扣相比 API 费率高达 5 倍以上。

官方承诺的回退补偿方案至今仍未落定。5 月 13 日，Anthropic 宣布将于 6 月 15 日推出面向编程调用的月度 Agent SDK 额度：Pro 方案每月 \$20、Max 5x 方案每月 \$100、Max 20x 方案每月 \$200，覆盖 Agent SDK、`claude -p`、Claude Code GitHub Actions 以及通过 Agent SDK 认证的第三方应用；超出额度的部分仅在开启额外按量付费时才会按 API 费率计费。然而在 6 月 15 日原定生效当天，Anthropic 暂停了该计划，其帮助中心至今仍声明 Agent SDK、`claude -p` 和第三方应用的用量将从订阅额度中扣除。同一篇帮助文档在 10 月 7 日新增了另一项规则：Max、Ultra 和 Team 方案现已包含月度 API 额度，前提是这些工具使用该方案关联的 Claude Console 组织下的 API Key 运行；仅凭订阅账号登录不会触发该额度。OpenClaw 自身的 Anthropic 提供商文档也指出，在 Anthropic 修订期间该额度暂不可用。在实际使用中，OpenClaw 通过 Claude Code 自身的凭据（Claude CLI 后端或 `claude setup-token` 生成的 Token）接入 Pro 或 Max 套餐，该用量仍消耗套餐自身额度；而针对团队共享的生产级自动化场景，OpenClaw 官方文档建议直接使用按量付费的 Anthropic API Key。

### 事件时间线

```mermaid
gantt
    title 2026 年 Anthropic 订阅政策与 OpenClaw 事件时间线
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d
    section 政策动态
    订阅不再覆盖第三方工具框架 :milestone, a1, 2026-04-04, 0d
    公布 Agent SDK 额度方案      :milestone, a2, 2026-05-13, 0d
    额度方案在生效日当天暂停      :milestone, a3, 2026-06-15, 0d
    Max、Ultra 和 Team 方案新增月度 API 额度 :milestone, a4, 2026-10-07, 0d
```

### 架构层面的启示

这起事件并非安全事故，而是一次同时带来安全性与可靠性连锁反应的产品政策事件。由此可以总结出三条经验：

**供应商政策本身就是架构的一部分。** 在短短十周内，Anthropic 先是变更了订阅对第三方工具框架的覆盖范围，随后公布了替代方案，接着又在方案生效当天将其叫停。如果你的智能体平台经济模型高度依赖某家供应商的特定套餐，那么套餐覆盖范围一旦调整，就会在一夜之间造成价格冲击；若未启用备用计费通道，请求甚至会直接中断。供应商的政策团队正处于你的关键路径之上。请把他们的服务条款视为一项运行时依赖，而非一纸法律文件。

**多提供商抽象层是运维卫生基线，而非过度优化。** 为每个智能体配置了第二供应商的 OpenClaw 用户，在 Claude 计费规则生变时能够迅速切换路由。而在每个智能体定义中硬编码单一供应商的用户，则只能被迫接受新费率或停止服务。这套抽象层的构建成本极低，但它所兜底的故障模式却真实存在。常规服务中断也印证了同样的道理：2026 年 8 月 16 日至 9 月 29 日期间，Anthropic 记录了至少 12 起重大或严重故障；而 OpenAI 在 9 月 29 日也经历了覆盖 API、ChatGPT 和 Codex 的约 5 小时 20 分钟宕机。局限于单一厂商内部的降级备选方案，对上述两类风险均无法提供有效保障。

**对于处理个人数据的智能体，自托管兜底方案至关重要。** 至少保留一条任何厂商套餐条款都无法关停的备用路径——例如通过 Ollama 或 vLLM 部署的本地模型，并以可接受的输出质量降级来换取系统可用性。这里的重点并非证明本地模型能与前沿大模型匹敌，而是强调：拥有一条即使质量降级但依然可用的兜底路径，是严肃生产级部署的必备要素。

### 供应商风险核查清单

- 每个智能体的定义均通过提供商抽象层（Provider-Abstraction Layer）进行路由，禁止任何智能体硬编码单一供应商的模型名称。
- 配置中为每个智能体均明确记录了备用供应商，并配有经过验证的切换脚本。
- 对于涉及个人数据或核心营收的智能体，至少一条备用路径采用可自托管模型（Ollama、vLLM 或具备租户隔离的云端模型托管服务）。
- 部署运维手册将供应商的服务条款与可接受使用政策纳入持续监控文档，并订阅供应商的安全公告与政策变更邮件列表。
- 智能体配置中的成本预算基于现实最坏情况（按直接 API 费率）设定，而非乐观预期。
- 每周通过抽象层向各供应商发起一次金丝雀测试（Canary Test），并在出现 4xx 状态码变化时触发告警，从而在政策变动冲击生产流量前提前暴露问题。

**参考来源：**
- [Axios：Anthropic 封禁 OpenClaw 第三方智能体](https://www.axios.com/2026/04/06/anthropic-openclaw-subscription-openai)
- [VentureBeat：Agent SDK 额度公告（2026 年 5 月 13 日）](https://venturebeat.com/technology/anthropic-reinstates-openclaw-and-third-party-agent-usage-on-claude-subscriptions-with-a-catch)
- [Claude 帮助中心：在 Claude 方案中使用 Claude Agent SDK（2026 年 6 月 15 日暂停通知；2026 年 10 月 7 日 API 额度通知）](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)
- [OpenClaw 文档：Anthropic 提供商](https://docs.openclaw.ai/providers/anthropic)

---

## 同类方案对比

| 特性 | OpenClaw | Hermes Agent | Claude Code | Open Interpreter |
|------|----------|--------------|-------------|------------------|
| **主要交互界面** | 即时通讯应用 | 即时通讯应用 | 终端 / CLI | 终端 / CLI |
| **核心架构** | 网关 + 渠道适配器 | 学习循环 + 技能记忆 | 智能体化 CLI | 源自 Codex 的工具框架（2026 年 7 月 Rust 重写版）；原 Python REPL 作为社区分支继续维护 |
| **LLM 支持** | 任意模型（Claude、GPT、Gemini、本地模型） | 任意模型 | 仅限 Claude | 任意模型；针对低成本开源模型进行调优 |
| **消息平台支持** | 20+（WhatsApp、Telegram、Slack 等） | 通过单一网关进程支持 6 个平台（Telegram、Discord、Slack、WhatsApp、Signal、邮件）及 CLI | 终端优先；通过 Channels（研究预览版）支持 Telegram、Discord 和 iMessage，通过 Claude in Slack 支持 Slack | 无（仅支持终端） |
| **记忆机制** | 按助手维度跨会话持久化 | 多级记忆（会话级、持久级、技能级） | 用户编写的 CLAUDE.md 加上 Claude 按仓库生成的自动记忆（本地会话默认开启） | 仅限当前会话 |
| **技能/插件生态** | 约 50 个内置技能及插件附带技能；ClawHub 注册中心 | 自我学习型技能系统 | MCP 工具、技能、插件 | 技能系统（例如用于浏览器和应用测试的 QA 技能） |
| **自托管能力** | 是（必需） | 是（必需） | 本地运行；模型由 Anthropic 或云厂商托管；Team 和 Enterprise 版支持自托管 Runner | 是 |
| **GitHub Stars（2026 年 11 月）** | ~394K | ~260K | ~154K（Issues 与插件仓库；非开源） | ~69K |
| **最适用场景** | 多渠道个人 AI 助手 | 随使用持续学习的个人智能体 | 软件开发 | 基于低成本模型的编程任务 |
| **主要短板** | 可预测性、企业级场景支持 | 平台覆盖广度 | 非编程类任务 | 成熟度（重写仅数月） |

### 工具选型指南

```
需要多渠道即时通讯接入？              --> OpenClaw
需要在使用过程中持续学习的智能体？     --> Hermes Agent
专门用于自主软件编程任务？             --> Claude Code
需要在廉价模型上运行的编程智能体？     --> Open Interpreter（Rust 重写版）
需要免运维基础设施的常驻托管服务？     --> 托管持久化智能体（OpenAI dots、Meta Muse）
需要企业级高可靠性保障？               --> 定制方案或托管工具框架（Claude Managed Agents、
                                           OpenAI Agents API、Bedrock Managed Agents）
```

---

## 快速入门

### 极简搭建（5 分钟）

```bash
# 1. 克隆代码仓库
git clone https://github.com/openclaw/openclaw.git
cd openclaw

# 2. 使用预构建镜像（如需在本地构建为 openclaw:local 可跳过此步）
export OPENCLAW_IMAGE="ghcr.io/openclaw/openclaw:latest"

# 3. 执行初始化脚本：引导流程会提示输入你的 LLM API Key，
#    并自动生成网关 Token 写入 .env 文件
./scripts/docker/setup.sh

# 4. 查看运行日志
docker compose logs -f openclaw-gateway
```

### 接入你的第一个消息渠道（Telegram）

Telegram 是配置最简单的消息渠道：

```bash
# 最快配置方式：通过 CLI 直接将 Token 写入配置文件
# （如果使用 Docker 部署，请通过以下形式运行 CLI 命令：docker compose run --rm openclaw-cli <command>）
openclaw channels add --channel telegram --token <bot-token-from-BotFather>
```

或者手动编辑配置：

```json5
// ~/.openclaw/openclaw.json
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "${TELEGRAM_BOT_TOKEN}",  // 来自 @BotFather
      dmPolicy: "pairing",                // 陌生发送者将收到配对码，而非直接回复
    },
  },
  agents: {
    defaults: {
      model: "anthropic/claude-sonnet-5-5",  // 密钥来自 ANTHROPIC_API_KEY 或初始化引导配置
    },
  },
}
```

随后向机器人发送一条消息并批准自己的设备配对：先运行 `openclaw pairing list telegram`，再执行 `openclaw pairing approve telegram <CODE>`（配对码一小时后过期）。若需配置为严格锁定的私有机器人，可改用 `dmPolicy: "allowlist"` 并配合 `allowFrom: ["tg:<your-user-id>"]`。

### 安装你的第一个技能

```bash
# 从 ClawHub 安装社区技能（使用前请先阅读其 SKILL.md 与脚本内容）
openclaw skills install @owner/weather
openclaw skills update --all

# 或者自行创建技能（参见前文 AgentSkills 章节）
cd ~/.openclaw/skills
mkdir my-skill && cat > my-skill/SKILL.md << 'EOF'
---
name: my-first-skill
description: A simple greeting skill
---
When the user says hello, respond warmly and offer to help.
EOF
```

### 验证服务是否正常运行

```bash
# 打开 http://127.0.0.1:18789/ 访问控制台 UI，并使用 .env 中的 Token 登录
# （若通过 npm 安装，可使用：`openclaw gateway status` 和 `openclaw dashboard`）

# 检查日志是否存在报错
docker compose logs openclaw-gateway --tail 50

# 确认消息渠道处于在线状态
openclaw channels status --probe

# 完成配对后，通过 Telegram 向你的机器人发送一条测试消息
# 正常情况下它应在 2-5 秒内回复
```

---

## 系统设计面试视角

### 面试题：“设计一个类似 OpenClaw 的个人 AI 助手平台”

这是一道非常出色的系统设计面试题，因为它同时涵盖了消息系统、智能体编排、安全性、多租户隔离（Multi-Tenancy）以及实时通信等核心领域。

### 需求分析

**功能性需求：**
- 用户通过即时通讯平台（WhatsApp、Slack、Telegram）进行交互
- 智能体能够执行各类任务：运行命令、管理文件、发送邮件、控制智能设备
- 记忆能够跨会话和跨渠道持久化保存
- 支持为每位用户配置多个相互隔离的智能体
- 具备可扩展的技能/插件体系

**非功能性需求：**
- 低延迟（包含 LLM 推理在内的端到端响应时间 < 5 秒）
- 可自托管（用户完全掌控自身数据）
- 安全性（沙箱隔离执行、细粒度权限控制）
- 高可靠性（作为全天候常驻助手需保证 24/7 持续在线）

### 高层架构设计

```
                      系统架构设计

 ┌──────────────────────────────────────────────────────┐
 │                   API 网关 (API Gateway)              │
 │  ┌────────────┐  ┌────────────┐  ┌────────────┐      │
 │  │ WhatsApp   │  │ Telegram   │  │ Slack      │      │
 │  │ Webhook    │  │ Webhook    │  │ Events API │      │
 │  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘      │
 │        └───────────────┼───────────────┘              │
 │                        ▼                              │
 │              ┌─────────────────┐                      │
 │              │ 消息路由器       │                      │
 │              │ (用户查询,       │                      │
 │              │  智能体绑定)     │                      │
 │              └────────┬────────┘                      │
 └───────────────────────┼───────────────────────────────┘
                         │
          ┌──────────────▼──────────────┐
          │       智能体编排器            │
          │  ┌───────────────────────┐  │
          │  │ 上下文组装器           │  │
          │  │ (记忆 + 技能 +         │  │
          │  │  会话历史)             │  │
          │  └───────────┬───────────┘  │
          │              ▼              │
          │  ┌───────────────────────┐  │
          │  │ LLM 路由器            │  │
          │  │ (模型选择,             │  │
          │  │  降级容灾, 缓存)       │  │
          │  └───────────┬───────────┘  │
          │              ▼              │
          │  ┌───────────────────────┐  │
          │  │ 工具执行器             │  │
          │  │ (沙箱隔离, 权限门控,   │  │
          │  │  操作审计)             │  │
          │  └───────────────────────┘  │
          └─────────────────────────────┘
                         │
          ┌──────────────▼──────────────┐
          │       存储层                 │
          │  ┌──────┐ ┌──────┐ ┌─────┐  │
          │  │ 记忆  │ │ 状态 │ │ 审计 │  │
          │  │ 存储  │ │ 存储 │ │ 日志 │  │
          │  └──────┘ └──────┘ └─────┘  │
          └─────────────────────────────┘
```

### 关键设计决策

**1. 为什么采用单 Gateway 进程，而不是微服务架构？**

OpenClaw 以单进程运行，因为个人助手场景并不需要水平扩展。单用户对应单网关。这直接消除了分布式系统的固有复杂度（服务发现、服务间鉴权、最终一致性），并使部署轻量到足以在树莓派上运行。

**2. 为什么采用渠道适配器，而不是统一的消息 API？**

每个即时通讯平台都有其独特约束（消息长度上限、富媒体支持、正在输入状态指示器、已读回执等）。为每个平台构建一层薄适配器，既能保留平台原生特性，又能对核心消息格式进行归一化处理。这正是四人帮（Gang of Four）设计模式中的适配器模式（Adapter Pattern）。

**3. 如何保障工具执行的安全性？**

采用纵深防御（Defense-in-Depth）策略：(a) 智能体级工具白名单定义了智能体在理论上被允许使用的工具集合。(b) 沙箱级策略则独立门控哪些工具实际能够执行。(c) 提权操作要求按用户、按渠道分别授予权限。(d) 针对子智能体的 Docker 容器隔离确保了即便恶意 Prompt 诱导模型越权，其爆炸半径也能被严格限制。

**4. 如何在不引入独立向量数据库服务的情况下管理记忆？**

OpenClaw 将记忆以纯文本 Markdown 文件的形式保存在智能体工作区中（`MEMORY.md` 用于保存提炼后的事实，`memory/YYYY-MM-DD.md` 用于记录每日笔记），且这些文件本身即为唯一事实来源。默认记忆引擎会在嵌入式 SQLite 存储中为这些文件建立索引，并支持关键词、向量和混合检索，因此无需额外运维独立的向量数据库；LanceDB 和 Honcho 后端则作为可选插件提供。对于单用户智能体而言，数百份记忆文件完全可以轻松容纳在嵌入式索引中。面试中值得强调的设计亮点在于：人类可以直接阅读、比对（diff）和修正记忆内容，且索引随时可以基于这些文件重建。

**5. 如何实现跨渠道的会话连续性？**

所有渠道都经由同一个路由器（Router）接入，由其将各平台特有的用户 ID 映射为统一的内部用户身份。记忆存储以智能体（而非渠道）为主键，因此用户在对话中途从 WhatsApp 切换到 Slack 时，上下文依然能够无缝延续。这在概念上类似于 CRM 系统将邮件、电话和在线聊天关联到同一条客户档案上。

### 规模扩展探讨

| 规模 | 架构形态 | 说明 |
|------|---------|------|
| 1 名用户 | VPS 上的单进程 | OpenClaw 的默认设计 |
| 10 名用户 | 多网关实例，每人一个 | 每位用户自行托管各自的实例 |
| 1,000 名用户 | 托管多租户平台 | 需要彻底重构：严格的租户隔离、共享基础设施、计费系统 |
| 10 万+ 用户 | 基于智能体池的分布式系统 | 需要水平扩展、基于队列的调度分发、共享技能注册中心 |

从“个人助手”跃迁至“多租户平台”是一次巨大的架构跨越。OpenClaw 有意不跨越这条边界，这既是它的优势（极致简洁），也是它的局限（如果不经历大规模架构重塑，就无法直接扩展为 SaaS 产品）。

2026 年 9 月发布的一批托管型产品展示了该表格最远端的演进形态。OpenAI dots、Meta Muse 和 Microsoft Copilot Autopilot 都为每个智能体分配了独立的虚拟机（或客户租户内部的独立计算环境）以及专属身份，并用声明式规则替代了逐条消息人工审批：例如，dots 支持按具体操作维度配置允许、拦截或要求审批，对任何涉及账户操作或对外分享信息的行为自动触发审查，且在无活跃任务时自动降级为只读调研模式。所有凭据均保存在模型永远无法读取的密钥库中。在面试中，可以将这种架构与 OpenClaw 的单进程、单操作者设计形成对比：扩展到 10 万用户并不是网关层面的简单扩容练习，而是信任模型（Trust Model）的根本性转变。

### 面试官可能的追问

**问：如果要为长期记忆引入向量数据库，你会如何设计？**
对于单用户场景，通常完全没必要：嵌入式索引（OpenClaw 自带的 SQLite 引擎即支持混合检索）已经足够。到了平台级规模，可以引入 RAG 流水线：当智能体保存一条记忆时，将其向量化并存入按租户分区的向量数据库（如 Qdrant、Weaviate）；在每轮对话中检索 Top-K 条相关记忆并注入上下文。这里有两点需要注意：其一，保留人类可读的文件作为唯一事实来源，以便在更换 Embedding 模型后能够重建索引；其二，务必实测检索是否真的带来了正向收益——MemTrapBench（arXiv 2608.20202，2026 年 8 月发布，尚在完善中的预印本）构建了一类任务，在这类任务中，即使记忆内容被忠实存储且与当前问题相关，依然会扭曲模型的推理过程，且在所有被测任务上，其评估的每一种记忆策略（覆盖两个模型家族、五个框架）表现均劣于完全不使用记忆。因此需要对记忆写入加设门控机制，并持续以“无记忆基线（no-memory baseline）”为对照来评估召回效果。

**问：如何将其改造为支持多租户？**
在容器层进行隔离：为每位租户分配独立的 Gateway 容器，并配备各自隔离的存储卷、网络命名空间以及 API Key 配置。使用 Kubernetes 并按租户划分 Namespace，同时在前端增加一层路由层，将租户域名映射至对应的容器实例。

**问：如何通过限流机制控制 LLM 成本？**
分为三个层级：(a) 在网关层实施按用户维度的消息速率限制；(b) 在编排器中追踪按智能体维度的 Token 预算；(c) 通过模型路由将简单查询分发给更低成本的模型。当用户接近预算上限时发出预警，并支持可配置的日/月度消费封顶。当达到上限时应当直接暂停智能体，而不仅仅是发出告警（例如 Claude Managed Agents 的会话预算在触顶时会以 `budget_reached` 状态终止），同时预算应按未命中缓存的公开目录价来核算，因为对于拥有长对话历史的智能体而言，一旦提示词缓存失效，账单费用可能会成倍激增。

---

## 参考资料

- OpenClaw 官方文档：https://docs.openclaw.ai
- OpenClaw GitHub 仓库与发行版：https://github.com/openclaw/openclaw
- OpenClaw 维基百科：https://en.wikipedia.org/wiki/OpenClaw
- OpenClaw 技能文档：https://docs.openclaw.ai/tools/skills
- OpenClaw 安全架构：https://docs.openclaw.ai/gateway/security
- OpenClaw 配置参考：https://docs.openclaw.ai/gateway/configuration
- OpenClaw 多智能体路由：https://docs.openclaw.ai/concepts/multi-agent
- OpenClaw 沙箱机制：https://docs.openclaw.ai/gateway/sandboxing
- OpenClaw Docker 安装指南：https://docs.openclaw.ai/install/docker
- Milvus 博客：OpenClaw 完全指南：https://milvus.io/blog/openclaw-formerly-clawdbot-moltbot-explained-a-complete-guide-to-the-autonomous-ai-agent.md
- DigitalOcean：什么是 OpenClaw：https://www.digitalocean.com/resources/articles/what-is-openclaw
- awesome-openclaw-agents（社区技能集合）：https://github.com/mergisi/awesome-openclaw-agents

---

*下一节：[计算机操作智能体 (Computer-Use Agents)](04-computer-use-agents.md)。另见 [Claude Code 深度解析](../09-frameworks-and-tools/09-claude-code.md)，以对比 Anthropic 专注于编程的智能体实现路径。*
