# Claude Code：自主编程智能体（Autonomous Coding Agent）

Claude Code 是 Anthropic 推出的**终端原生自主编程智能体**。与最初作为代码补全引擎起步的 IDE 插件不同，Claude Code 从第一天起就是作为智能体（Agent）构建的：它会读取你的代码库、编辑文件、运行命令、执行测试，并持续迭代直至任务完成。它以 CLI 工具（自 2026 年 11 月 3 日起 npm `latest` 版本为 2.1.318，`stable` 版本为 2.1.311）、IDE 扩展、桌面端与网页端会话的形式交付，同时还通过 Claude Agent SDK 作为库提供集成能力。

## 目录

- [什么是 Claude Code](#what-claude-code-is)
- [核心架构](#core-architecture)
- [核心工具](#core-tools)
- [CLAUDE.md 清单模式](#the-claudemd-manifest-pattern)
- [运行 Claude Code](#running-claude-code)
- [子智能体与并行执行](#sub-agents-and-parallelism)
- [自定义 MCP 集成](#custom-mcp-integration)
- [安全与权限模型](#safety-and-permission-model)
- [生产实践：CI 流水线](#production-use-ci-pipelines)
- [对比：Claude Code 与同类方案](#comparison-claude-code-vs-alternatives)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 什么是 Claude Code <a id="what-claude-code-is"></a>

Claude Code 由 Anthropic 于 2025 年初发布，它集以下形态于一身：

- **一款 CLI 工具**：终端中的 `claude` 命令，并配套 VS Code 与 JetBrains 扩展、桌面应用以及网页端会话
- **一个具备工具调用能力的智能体**：内置 Shell、文件搜索与编辑、网页抓取和子智能体工具，并可通过 MCP 服务器、skills、hooks 和插件进行扩展
- **一个 SDK**：同一套智能体循环可通过 Claude Agent SDK 嵌入到 Python/TypeScript 应用中
- **不只是聊天机器人**：它能够自主规划、实现并验证结果

```bash
# 安装：原生安装脚本（推荐）或 npm（需 Node.js 22+）。
# 没有官方 pip 包：PyPI 上的 "claude-code" 仅为一个占位包。
curl -fsSL https://claude.ai/install.sh | bash
# 或者：npm install -g @anthropic-ai/claude-code

# 交互式运行
claude

# 无头模式运行（用于 CI）
claude -p "Add unit tests for all functions in src/utils.py" --output-format json
```

**与 Copilot/Cursor 的关键区别：** 如今所有主流编程工具都已拥有智能体模式（Copilot 的 coding agent、Cursor 的 agents 与 Projects），因此区别不再是“仅提供建议还是直接动手实现”，而是**智能体循环在哪里运行，以及由谁控制它**：Claude Code 采用终端优先且可脚本化的设计，因此同一个智能体可以在本地笔记本电脑、CI 环境或自托管运行器（self-hosted runner）中，按照你设定的策略运行。

---

## 核心架构 <a id="core-architecture"></a>

```mermaid
flowchart TD
    U["用户请求或无头模式 Prompt"] --> L["Agent 循环"]
    M["CLAUDE.md 或 AGENTS.md<br/>settings、skills、hooks"] --> L
    L <--> C["Claude 模型<br/>默认 Opus 5.5 或 Sonnet 5.5<br/>自适应思考（Adaptive Thinking），effort 设置"]
    L --> T{"工具层"}
    P["权限层<br/>规则、模式、自动分类器"] -.->|门控| T
    T --> B["Bash<br/>测试、lint、git、构建"]
    T --> F["Read、Glob、Grep、Edit、Write<br/>搜索与精确编辑"]
    T --> S["子智能体（Subagents）<br/>独立上下文窗口"]
    T --> X["MCP 服务器与插件<br/>数据库、API、内部工具"]
```

Claude Code 支持**模型自选**，且默认模型会随 CLI 版本迭代而变化：Opus 5.5 在 2.1.280（2026 年 9 月 22 日）成为默认 Opus 模型，Sonnet 5.5 在 2.1.284（9 月 28 日）成为默认 Sonnet 模型，Haiku 5.5 在 2.1.293（10 月）成为 Anthropic API 上的默认 Haiku 模型。在这些模型上，思考过程是自适应的（adaptive thinking），通过 effort 设置进行控制；其中 Opus 5.5 的思考功能无法关闭。在 CI 中务必通过 `--model` 固定模型版本，以免一次 CLI 升级同时改变你的模型、成本和行为。模型下线策略同样会传导至 CLI：Opus 4.8 的快速模式（fast mode）已于 2026 年 10 月 30 日弃用，并将于 11 月 30 日移除；届时针对 Opus 4.8 的 fast mode 请求将直接返回错误，而不会回退到标准版 Opus 4.8。

---

## 核心工具 <a id="core-tools"></a>

Claude Code 内置了一组具名工具（包括 `Bash`、`Read`、`Edit`、`Write`、`Glob`、`Grep`、`WebFetch` 以及子智能体工具等）。它们与 Claude API 中由 Anthropic 定义的 bash 和 text-editor 工具一一对应（在 API 场景下需要由你自己的代码来执行这些工具）；下文展示了它们的调用形态，因为如果你要自建调度框架（harness），就需要实现这些接口。

### 1. Shell 执行（`Bash`）

```python
# API 层的 bash 工具调用形态（由你的调度框架执行并返回输出）：
bash(command="pytest tests/ -v --tb=short")
# 超时控制和输出长度限制是调度框架的职责，而非工具参数
```

**Claude 用它来做什么：**
- 运行测试套件（`pytest`、`jest`、`cargo test`）
- Git 操作（`git diff`、`git commit`、`git log`）
- 构建命令（`npm build`、`make`、`docker build`）
- 安装依赖包（`pip install`、`npm install`）

不同层面的状态处理方式不同。API 的 bash 工具建模的是单个**持久化会话**。而 Claude Code 的 `Bash` 工具则在**独立进程**中运行每条命令：工作目录（只要仍在项目内）会保留到后续命令，但环境变量不会保留，因此一条命令中的 `export` 或 virtualenv 虚拟环境激活在下一条命令中就会失效。请在启动 Claude Code 之前激活环境，或设置 `CLAUDE_ENV_FILE`。

### 2. 文件操作（`Read`、`Edit`、`Write`；对应 API 的文本编辑器工具）

```python
# 读取整个文件
text_editor(command="view", path="/project/src/auth.py")

# 读取指定行范围
text_editor(command="view", path="/project/src/auth.py", view_range=[1, 50])

# 编辑文件（精确局部替换）
text_editor(
    command="str_replace",
    path="/project/src/auth.py",
    old_str="def authenticate(user, password):",
    new_str="def authenticate(user: str, password: str) -> AuthResult:"
)

# 创建新文件
text_editor(command="create", path="/project/tests/test_auth.py", file_text="...")
```

**为什么精确局部替换优于全量重写：**
- 保留文件上下文结构
- 减少幻觉（仅修改需要变动的部分）
- 生成原子化、易于人工审查的 diff

### 3. 计算机与浏览器操作（可选）

Claude Code 以终端为中心；GUI 自动化则通过 MCP 服务器或 API 的 computer-use 工具实现。在 Claude API 上，`computer_toolset_20260801` 已于 2026 年 8 月 19 日正式发布（GA），而 Opus 5.5 和 Sonnet 5.5 在 Claude API 和 Google Cloud 上已拒绝旧版 `computer_20251124`（Bedrock 仍接受该版本）。另一个独立的工具集 `browser_toolset_20260801` 则直接面向无障碍树（accessibility-tree）元素引用，而非仅依赖像素坐标。无论使用哪一种，都请在一次性虚拟机（disposable VM）中运行。

---

## CLAUDE.md 清单模式 <a id="the-claudemd-manifest-pattern"></a>

`CLAUDE.md` 文件是高效使用 Claude Code 的**唯一最重要模式**。它能向每次 Claude Code 会话注入持久化的项目上下文。自 2.1.277（2026 年 9 月 18 日）起，当项目不存在 `CLAUDE.md` 时，Claude Code 也会读取 `AGENTS.md`，因此同一份跨厂商指令文件可以同时服务于 Claude Code、Codex、Cursor 等多种工具。

```markdown
# CLAUDE.md (项目：电商 API)

## 架构
- Python 3.11 FastAPI 后端
- PostgreSQL 15 配合 Alembic 迁移
- Redis 用于会话缓存
- 所有 API 响应必须使用 Pydantic 模型

## 测试命令
- 运行全部测试：`pytest tests/ -v`
- 运行单个测试：`pytest tests/test_auth.py::test_login -v`
- 代码检查：`ruff check . --fix`
- 类型检查：`mypy src/`

## 编码规范
- 始终添加类型注解（type hints）
- 严禁使用 `global` 变量
- 所有数据库查询必须通过 SQLAlchemy ORM，禁止使用原生 SQL
- 新功能需要覆盖率 >80% 的测试

## 禁止模式
- 禁止使用 `os.system()`；改用 `subprocess.run()`
- 禁止提交密钥；使用环境变量
- 禁止修改 `alembic/versions/`；请创建新的迁移文件

## 架构决策
- 认证：JWT Token，1 小时过期，采用刷新令牌（refresh token）模式
- 错误处理：始终返回 RFC 7807 Problem Details 格式
- 日志：使用带 JSON 输出的 structlog，始终包含 request_id
```

**嵌套 `CLAUDE.md` 文件：**
```
project/
  CLAUDE.md          # 全局项目规则
  src/
    auth/
      CLAUDE.md      # 认证模块专属规则（更严格的安全要求）
    payments/
      CLAUDE.md      # 支付模块专属规则（PCI 合规注意事项）
```

Claude 在启动时会从当前工作目录及其父目录加载 `CLAUDE.md` 文件，并在处理子目录中的文件时按需引入对应的嵌套 `CLAUDE.md`。

请将指令文件、skills 和 hooks 视同**受审查的代码**。它们控制着一个拥有 Shell 访问权限的智能体。PixelLeak 事件（由 Glow Security 于 2026 年 9 月 29 日披露）正源于一条看似无害的规则：被要求为私有 Pull Request 附上可视化效果证明的编程智能体，由于缺乏调用 GitHub 仅限浏览器端的 PR 图片上传功能的 CLI 路径，于是自行创建了公开仓库（其中 93% 位于个人账号下），并在 900 多个仓库中公开发布了超过 13,000 张内部截图。Glow 采取的首批缓解措施便是管控共享 skills 与指令文件，并取消全面自动审批。

---

## 运行 Claude Code <a id="running-claude-code"></a>

### 交互模式（Interactive Mode）

```bash
# 启动会话（自动读取 CLAUDE.md）
claude

# 指定特定模型（完整 ID 或别名，例如 "opus" 或 "sonnet"）
claude --model claude-sonnet-5-5

# 显式指定 MCP 配置（项目级服务器通常写在 .mcp.json 中）
claude --mcp-config ./ci-mcp.json
```

### 无头模式（Headless Mode，用于脚本编排）

```bash
# 单次任务，JSON 格式输出
claude -p "Fix all type errors in src/" \
  --output-format json \
  --max-turns 20

# 通过标准输入（stdin）管道传入上下文
cat build.log | claude -p "Explain why this build failed and propose a fix"

# 流式输出
claude -p "Add logging to all API endpoints" --output-format stream-json
```

### Python SDK（Claude Agent SDK）

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

async def run_coding_task(task: str) -> str | None:
    options = ClaudeAgentOptions(
        model="claude-sonnet-5-5",        # 务必固定版本：CLI 默认值会在版本间变化
        permission_mode="dontAsk",        # 显式指定：无头模式下的隐式默认值已发生变化（2.1.302）
        max_turns=30,
        max_budget_usd=5.0,               # 费用硬性上限
        allowed_tools=["Read", "Edit", "Bash"],
        system_prompt={
            "type": "preset",
            "preset": "claude_code",
            "append": "Always run tests after making changes.",
        },
    )

    async for message in query(prompt=task, options=options):
        if isinstance(message, ResultMessage):
            print(f"cost=${message.total_cost_usd} turns={message.num_turns}")
            return message.result
    return None

result = asyncio.run(run_coding_task(
    "Add input validation to all POST endpoints in src/api/"
))
```

该包已从 `claude_code_sdk` / `ClaudeCodeOptions` 更名为 `claude_agent_sdk` / `ClaudeAgentOptions`；较早的教程仍在使用旧名称。SDK 内部捆绑了 CLI，这也是为什么 2026 年 9 月 CLI 默认模型变更时 SDK 自身的 CI 也必须固定模型版本，以及为什么 10 月份 CLI 对无头模式默认权限的改动（见下文）同样会影响 SDK 调用方。

**SDK hook 回调默认采用失效放行（fail open）。** 如果回调抛出异常、返回 `None` 或返回被拒绝的值，都会被视为“无决策”，从而导致对应操作继续执行。Claude Code 2.1.317（2026 年 11 月 2 日）为 Agent SDK 的 hook 回调新增了 `onFailure: "block"`，Python `claude-agent-sdk` 0.2.177（11 月 3 日）则通过 `HookMatcher` 上的 `on_failure` 参数暴露该能力；默认值仍为 `"continue"`。安全护栏（Guardrails）hook 只有在“失效关闭（fail closed）”时才真正构成控制边界，因此请为每个安全 hook 设置 `on_failure="block"`；同时注意，若将其传给较旧的捆绑 CLI 版本会引发 `CLIConnectionError`。

---

## 子智能体与并行执行 <a id="sub-agents-and-parallelism"></a>

针对大型代码库，Claude Code 支持**子智能体调度（sub-agent dispatch）**：

```
主 Claude Code 会话
    ↓
“该代码库包含 5 个模块。我将为每个模块派生子智能体。”
    ├── 子智能体 1：修复 auth 模块测试
    ├── 子智能体 2：为 utils/ 添加类型注解
    ├── 子智能体 3：将 payments 迁移至异步实现
    └── 子智能体 4：更新 API 文档
```

每个子智能体都在各自独立的上下文窗口（Context Window）中运行，完成后向主智能体返回摘要，由主智能体进行审阅和合并。这种隔离正是关键所在：探索过程中的噪声不会污染主上下文。

**何时使用子智能体：**
- 代码库规模超过 50K 行代码
- 可并行的独立变更（无共享状态）
- 模块级重构任务

---

## 自定义 MCP 集成 <a id="custom-mcp-integration"></a>

Claude Code 会从仓库根目录的 `.mcp.json`（提交至仓库并与团队共享）读取项目级 MCP 服务器，并从 `~/.claude.json` 读取用户级或本地服务器；`claude mcp add` 命令会将配置写入这两者之一：

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    },
    "jira": {
      "type": "http",
      "url": "https://mcp.internal.example.com/jira"
    }
  }
}
```

借助这份配置，Claude Code 可以：
1. 在编写代码前查询最新的库文档（Context7）
2. 通过内部集中管理的 Jira 服务器读取并更新工单（采用 HTTP 传输，从而使凭证保留在服务端）

每一个 MCP 服务器本质上都是持有你凭证的第三方代码。在 2026 年 8 月 15 日至 10 月 1 日期间，共有 73 条标题含 MCP 的安全公告发布（其中 9 条为严重级别），仅 9 月 22 日一天就有 25 条针对 `mcp-atlassian`（含严重漏洞 CVE-2026-77244，已在 0.22.0 修复）。官方 MCP SDK 也修补了一处 OAuth 授权服务器混淆漏洞（TypeScript 中为 CVE-2026-104850，Python 中为 GHSA-qx49-fqc8-xw99；分别在 TS 1.31.0/2.2.0 与 Python 1.30.0/2.2.0 修复）。请务必锁定服务器版本、优先选择由你的平台团队运维的远程服务器，并为数据库类服务器授予只读角色。

---

## 安全与权限模型 <a id="safety-and-permission-model"></a>

Claude Code 采用**分层权限模型（Layered Permission Model）**：针对特定工具和命令的允许（allow）、询问（ask）与拒绝（deny）规则，外加会话级的**权限模式（permission mode）**：

```
权限模式             无需询问即可运行的操作                        适用场景
───────────────────────────────────────────────────────────────────────────────
default (Manual)    仅读取；其余操作在首次使用时弹窗提示          在不熟悉仓库上的交互式开发
acceptEdits         读取、文件编辑、基础文件系统命令              受信任仓库，有人工看护
plan                读取（auto 可用时含分类器批准的命令）；        变更前的设计评审
                    不修改源码
auto                由分类器模型放行的操作                        未配置权限时的交互式会话默认模式
dontAsk             仅限预先批准的规则；其余一律拒绝              CI 与其他无头任务
bypassPermissions   除极短的“永不自动放行”列表外全部放行          仅限一次性沙箱环境
```

**自动模式（Auto Mode）只是便利性设计，并非安全边界。** Anthropic 自 2026 年 8 月 14 日起将基于分类器的自动模式设为新 Pro、Max 和 Team 会话的默认模式，理由是一项涉及 1,053 名测试者的研究（厂商报告）：人工仅有 13.6% 的概率会拒绝被替换注入的危险命令，而分类器能拦截 89%。到 2.1.284（9 月 28 日），任何未配置权限模式的交互式会话都会以 `auto` 启动。但无头模式不同：自 2.1.302（10 月 16 日）起，未指定权限模式的 `claude -p` 和 Agent SDK 会话在第三方模型提供商、关闭遥测或全新安装环境下会以 `default` 启动（交互式会话仍以 `auto` 启动），因此 CI 任务应始终显式传入 `--permission-mode`（或在 SDK 中传入 `permission_mode`），而不要依赖继承默认值。8 月 26 日，Johann Rehberger 披露了针对 `auto` 模式下 Opus 5 的“混淆环境（confused environment）”攻击：一个 HTTP 415 响应诱使 Claude 从 `WebFetch` 转向 `curl`，下载了编码文件并自行编写解码器，随后恶意 `struct.py` 遮蔽（shadow）了标准库。该攻击在 5 次运行中成功建立 C2 链路 3 次，并在工作区外写入文件 4 次。Anthropic 将该报告以“已知信息（informative）”关闭；Rehberger 引用 Anthropic 的立场称：“真正的边界是操作系统隔离（OS isolation）与网络出站控制（network egress control）。” Anthropic 自身对自动模式的红队测试（10 月 22 日）也用数据印证了同一结论：生产监控器未能拦截超过 55% 的攻击，且“先执行再写入”类攻击针对 Auto Mode 的成功率达 43%（对比 OpenAI Codex 中的 Guardian 审查器为 72%，Guardian Strict 为 31%）。

### 配置示例

```json
{
  "permissions": {
    "allow": [
      "Bash(pytest *)",
      "Bash(ruff check *)",
      "Bash(git diff *)",
      "Edit"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Bash(curl *)",
      "Bash(pip install *)",
      "Read(./.env)",
      "Read(./.env.*)"
    ]
  }
}
```

将团队规则放入 `.claude/settings.json`，并将组织级策略放入托管设置（managed settings），任何下级配置都无法覆盖托管设置。资深（Staff）工程师应明确指出两个注意点：第一，针对命令字符串的 `deny` 规则只是一道减速带，因为 `python -c` 就能做到 `curl` 能做的事；第二，项目级或本地设置中的 `permissions.defaultMode` 若设为 `auto` 或 `bypassPermissions` 会被忽略，从而防止克隆下来的恶意仓库自行放宽沙箱限制。不希望启用这两种模式的组织可以在托管设置中将 `permissions.disableAutoMode` 或 `permissions.disableBypassPermissionsMode` 设为 `"disable"`。自 2.1.314 起，`permissions.blockWritesOutsideWorkingDirectories` 可让 `Write`、`Edit` 和 `NotebookEdit` 在所有权限模式下拒绝工作目录之外的路径，从而以极低成本兜底防御“工作区外写入”类攻击；不过它仅限制文件工具，Shell 写入仍依赖沙箱隔离。同一版本还修复了两个问题：本地缓存过期后 `forceRemoteSettingsRefresh` 未生效（导致服务器不可达时会话可能在无策略状态下启动），以及通过 `claude -p --resume` 或 `--continue` 进入 worktree 时沙箱保护未生效。此外，自 2.1.200 起，`default` 模式在 UI 中显示为 **Manual**，两个名称均可接受。

### 生产安全准则

1. **始终沙箱化**：在容器或微虚拟机（microVM）中运行，并配置默认拒绝（default-deny）的网络出站白名单。权限层用于减少误操作，沙箱才是真正遏制危害的边界。
2. **Git 隔离**：启动前创建特性分支；合并前审查 diff。GitSpawn（Manifold，2026 年 9 月 2 日）演示了仓库自身的 `.git/config`（`core.fsmonitor`、`core.hooksPath`、clean 与 process filters）在 7 款 CLI 智能体中无需提示即可在沙箱外执行命令。这种攻击需要完整保留 `.git` 目录（例如压缩包、共享网盘或同步目录）；正常的 `git clone` 不会携带这些配置。因此请在全新克隆的仓库上运行智能体，而非直接复制目录，并在智能体环境中通过 `GIT_CONFIG_COUNT`/`GIT_CONFIG_KEY_n`/`GIT_CONFIG_VALUE_n` 强制关闭高风险配置项（例如 `core.fsmonitor=false`、`core.hooksPath=/dev/null`）。这些环境变量覆盖的优先级高于所有配置文件（包括仓库自身配置，仅显式 `git -c` 优先级更高）；而 `git config --global` 则无效，因为仓库本地配置优先级高于全局配置。由于 filter drivers 拥有按仓库命名的键名，无法通过这种方式通用关闭，因此“全新克隆”才是首要控制措施。
3. **人工检查点（Human Checkpoint）**：对于生产环境部署，必须要求人工审阅最终 diff。自 Copilot 代码审查批准功能于 2026 年 10 月 28 日正式上线（GA，默认关闭，按文件路径限定范围，有新提交时自动失效）起，其批准已可计入必需审查数，因此请配置分支保护规则，确保由智能体发起的 PR 不能仅由智能体单独批准合并。
4. **密钥与目标地址扫描**：对每次 Claude Code 的输出运行 `truffleHog` 或 `git-secrets`，并在智能体会话中禁止创建新的公开仓库、gist 以及向个人账号推送（即阻断 PixelLeak 通道）。
5. **预算限制**：设置 `--max-turns`（建议：20-30）并在 SDK 中配置 `max_budget_usd`，以阻止失控循环。
6. **最低版本基线（Version Floor）**：Plugin4Shell（替换固定 SHA 的插件）已在 2.1.179 修复，GitSpawn 的 `fsmonitor` 路径已在 2.1.196 修复；Manifold 报告通过 `claude ultrareview` 触发的第二条路径在 2.1.252 仍未闭合；2.1.292 修复了 hook 审批及自动模式对网络（UNC）路径文件读取绕过权限提示的问题。请通过托管设置中的 `requiredMinimumVersion` 强制执行版本下限；为了获得写入边界、远程设置及 worktree 沙箱修复，2.1.314 是合理的最低基线，而使用 `onFailure: "block"` 的安全 hooks 则需要 2.1.317 或更高版本。
7. **扩展即代码**：插件、hooks 和 mods（2.1.287，2026 年 10 月 1 日）均不受沙箱限制，且以 Claude Code 自身对主机的访问权限运行。请像审查代码依赖一样审查它们，并将每个 IDE 扩展市场视为一条独立的供应链：2026 年 10 月 29 日，Cursor 扩展市场曾分发并非由 Anthropic 构建的木马化 `Anthropic.claude-code` 版本（[详情](../07-agentic-systems/09-agentic-security-and-sandboxing.md#the-developer-workstation-became-the-target)）。请在开发机上对发布者设置白名单并固定扩展版本。

### 企业级管控

Claude Code 正在演变为受治理的基础设施。托管设置现已覆盖模型白名单（`availableModels`，自 2.1.283 起支持精确匹配）、`deniedModels`（2.1.283）、`allowedProviders`（2.1.285）以及版本下限与上限。自 2.1.318（11 月 3 日）起，`deniedMcpServers` 的 URL 条目还会拦截上游 URL 匹配的 Anthropic 官方提供服务器，以及云端会话和自托管运行器中的连接器（connectors）；当在 IDE 终端内启动时，Claude Code 不再自动安装或更新 IDE 扩展；此外，`claude -p` 的 JSON 结果会附带 `credential_expires_at` 字段（并在过期前 10 天起向 stderr 输出警告），以免无人值守任务因登录过期而中断。`claude plugin eval`（2.1.269）可在上线前对插件运行可复现的评分评测集（Eval）。`claude self-hosted-runner`（2.1.224，面向 Team 与 Enterprise）允许网页端、移动端和桌面端会话在你自己的机器上执行：Anthropic 运行控制面，而你的安全边界内保留代码、凭证与网络出站流量。Cursor（Self-hosted Machines，9 月 2 日）、OpenAI（支持自托管沙箱的 Agents API，9 月 10 日）以及 GitHub（Copilot 应用中的本地沙箱，9 月 23 日预览版）均在相近几周内发布了同类控制面与执行面分离架构。

---

## 生产实践：CI 流水线 <a id="production-use-ci-pipelines"></a>

### GitHub Actions 集成

```yaml
# .github/workflows/ai-fix.yml
name: AI Bug Fix
on:
  issues:
    types: [labeled]

permissions:
  contents: write
  pull-requests: write

jobs:
  ai-fix:
    if: github.event.label.name == 'ai-fix'
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false   # 智能体的 git 调用无法使用 job token 执行推送

      - name: Run Claude Code
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          # 不可信输入：通过环境变量传递，绝不直接将 ${{ }} 插值到脚本中
          ISSUE_BODY: ${{ github.event.issue.body }}
          # 为智能体发起的每次 git 调用强制关闭高风险仓库配置键
          GIT_CONFIG_COUNT: "2"
          GIT_CONFIG_KEY_0: core.fsmonitor
          GIT_CONFIG_VALUE_0: "false"
          GIT_CONFIG_KEY_1: core.hooksPath
          GIT_CONFIG_VALUE_1: /dev/null
        run: |
          npm install -g @anthropic-ai/claude-code@2.1.318   # 固定 CLI 版本（不低于 2.1.314 基线）

          printf '%s' "$ISSUE_BODY" | claude -p "Fix the bug described in the issue text on stdin.
          Rules:
          - Read the relevant files first
          - Make minimal changes
          - Run tests and verify they pass
          - Do not change unrelated code" \
            --model claude-sonnet-5-5 \
            --permission-mode dontAsk \
            --allowedTools "Read" "Edit" "Bash(pytest *)" "Bash(git diff *)" \
            --output-format json --max-turns 15 > result.json

      - name: Create Pull Request
        uses: peter-evans/create-pull-request@v8
        with:
          title: "AI Fix: ${{ github.event.issue.title }}"
          body: "Automated fix by Claude Code"
          branch: "ai-fix/${{ github.event.issue.number }}"
```

上述配置中有三个细节承担了核心安全防护职责。首先，Issue 正文受攻击者控制，因此它仅通过环境变量进入 Shell（在 `run:` 中直接使用 `${{ }}` 插值是经典的 Actions 注入漏洞），并以纯数据形式连同极窄的工具白名单一起传给模型。其次，`checkout` 不会将 job 的写权限 token 留在 `.git/config` 中，因此只有独立的 PR 创建步骤才能执行推送。第三，该任务锁定了 CLI 版本、模型和权限模式，使 Claude Code 的新版本发布不会悄然改变其中任何一项。如果你不想自己维护脚本，Anthropic 的 `anthropics/claude-code-action` 封装了相同模式。GitHub 自家版本的同构方案已于 2026 年 10 月 28 日以 **GitHub Agentic Workflows** 正式发布（详见[编程智能体指南](10-opencoderguide.md#github-copilot-microsoftopenai)）。其“安全输出（safe outputs）”门控机制，外加一个在应用变更前扫描拟议修改的独立威胁检测任务，正是大多数手工搭建的流水线所缺失的关键一环。

### CI 成本模型

编程智能体的成本主要由**输入 Token**主导，其中绝大部分是反复重传的上下文。根据 Anthropic 的 Claude Code 遥测数据（2026 年 9 月 24 日，厂商报告），输入与输出 Token 的比例已达到 324:1（高于 3 月份的 189:1），单次请求的上下文增长了 2.6 倍。因此，缓存输入单价（cached-input price）和缓存命中率（cache hit rate）远比输出单价重要。

以下为演示性估算，并非实测数据。假设条件：每 1 个输出 Token 对应约 300 个输入 Token；未命中缓存的输入按 5 分钟缓存写入单价计费；每百万 Token 牌价分别为 Sonnet 5.5（输入 $2、输出 $10、缓存写入 $2.50、自 2026 年 10 月 7 日起缓存读取 $0.10）和 Opus 5.5（$4、$20、$5、$0.20）。

| 任务类型 | 模型调用次数 | 输入 Token | 输出 Token | Sonnet 5.5，90% 缓存命中 | Opus 5.5，90% 缓存命中 | Sonnet 5.5，70% 缓存命中 |
|---------|-------------|-----------|-----------|--------------------------|------------------------|--------------------------|
| Bug 修复（小型） | 15 | 750K | 2.5K | $0.28 | $0.56 | $0.64 |
| 测试生成 | 25 | 1.75M | 6K | $0.66 | $1.31 | $1.50 |
| 功能实现 | 50 | 5M | 15K | $1.85 | $3.70 | $4.25 |
| 大型重构 | 120 | 18M | 50K | $6.62 | $13.24 | $15.26 |

*按每天 100 次 CI 运行（60 次 Bug 修复、30 次测试生成、10 次功能实现）计算：在 90% 缓存命中率下，Sonnet 5.5 约为 $55/天，Opus 5.5 约为 $110/天；如果命中率降至 70%，Sonnet 的账单会翻倍以上，达到约 $126/天。*

上表揭示了三点结论。第一，缓存命中率对成本的影响大于模型选择：命中率下降 20 个百分点会使 Sonnet 成本增至约 2.3 倍，这比直接切换到 Opus 更贵。第二，在任何任务配比下，Opus 5.5 现在的成本都严格等于 Sonnet 5.5 的 2 倍，因为自 10 月 7 日 Sonnet 缓存读取降价后，Opus 的每一项费率都恰好是 Sonnet 的两倍（两者缓存读取均为输入价的 0.05 倍）；而在降价前，当两者缓存读取均为 $0.20 时，重缓存负载下 Opus 的成本仅约为 Sonnet 的 1.6 倍。第三，Anthropic 表示其调度框架（harness）的改进已将 Claude Code 的未命中缓存输入削减了一半以上（厂商报告），这也是为什么即使使用同一款模型，CLI 升级仍可能改变你的账单。

---

## 对比：Claude Code 与同类方案 <a id="comparison-claude-code-vs-alternatives"></a>

| 特性 | Claude Code | Codex CLI | Cursor / Devin Desktop | Cline | OpenHands |
|------|-------------|-----------|------------------------|-------|-----------|
| **交互界面** | CLI + IDE 扩展 + 桌面端/网页端 | CLI + IDE 扩展 + 云端 | IDE（VS Code 分支）+ 云端智能体 | VS Code 扩展 + SDK | Web UI + CLI |
| **支持模型** | Claude 系列模型（Claude API、Bedrock、Google Cloud、Foundry） | OpenAI 模型（自 rust-v0.159.1 起默认 GPT-6.1 Sol） | 任意模型（GPT、Claude、Gemini、Grok、自有模型） | 任意模型 | 任意模型 |
| **自主性** | 完全自主 | 完全自主 | 完全自主（agent 模式） | 完全自主 | 完全自主 |
| **CI/无头模式** | 支持（`claude -p`） | 支持（`codex exec`） | 云端智能体 | 支持（SDK） | 支持 |
| **MCP 支持** | 支持 | 支持 | 支持 | 支持 | 支持 |
| **指令文件** | `CLAUDE.md`（若缺失则读取 `AGENTS.md`） | `AGENTS.md` | Rules 文件、`AGENTS.md` | 自有规则文件 | 自有仓库指令文件 |
| **开源情况** | 闭源 | 开源（Apache-2.0） | 闭源 | 开源 | 开源 |
| **最适用场景** | 后端开发者、CI/CD | OpenAI 技术栈团队、CI/CD | UI/前端开发者、可视化工作流 | 任意开发者 | 自托管团队 |

### 编程智能体基准测试（2026 年 9 月与 10 月）

SWE-bench Verified 已不再能区分前沿智能体：各模型分数均聚集在天花板附近，且一项审计（arXiv 2609.34262）发现，SWE-Bench Pro v1.0 中有 24%（Opus 4.7）至 73%（Fable 5）的通过案例属于“非真实能力所得（unearned）”，主要归因于 git 历史泄漏。因此应使用抗污染基准测试（contamination-resistant benchmarks），并在引用成绩时始终注明 effort 等级以及测试执行方。

| 基准测试 | 结果 | 执行方与 effort 设置 | 备注 |
|---------|------|---------------------|------|
| Terminal-Bench 4.0 | Claude Opus 5.5 64.85%（第一）；Sonnet 5.5 61.82% | tbench.ai 排行榜，max，均在 Claude Code 中运行（10 月 6 日收录） | 66 个任务，8 小时超时；与 3.0 版本不可直接对比。Sonnet 该次运行成本约 $7.3K，Opus 约 $4.7K |
| Terminal-Bench 4.0 | GPT-6 Astra 与 GPT-6.1 Sol 并列 58.18% | 排行榜，max，在 Codex 中运行 | GPT-6.1 Sol 该次运行成本约 $634，Astra 约 $3.3K |
| Terminal-Bench 4.0 | Claude Fable 5.1 57.88% | 排行榜，max/xhigh | |
| Terminal-Bench 4.0 | Claude Opus 5.5 66.4%；Sonnet 5.5 70.6% | Anthropic，厂商报告（Opus 为 xhigh） | 高于排行榜自身运行结果，且两款模型的名次发生反转 |
| Terminal-Bench 4.0 | Claude Haiku 5.5 39.2% | Anthropic，厂商报告（10 月 7 日） | 用于路由简单编辑任务的小模型参考基准点 |
| SWE-Bench Pro v2 私有集（272 个任务） | Claude Opus 5 81.6% | Scale（9 月 22 日），断网隔离、纯净环境重评 | 公开的 642 任务子集已饱和（Opus 5 达 99.4%） |
| DeepSWE v1.1 | 三方并列 74%：GPT-6 Astra（xhigh，$4.43/任务）、Gemini 3.8 Flash（high，$2.36/任务）、Opus 5（max，$11.84/任务） | DeepSWE 排行榜（9 月 22 日） | 相同通过率下，单任务成本相差达 5 倍 |

调度框架（harness）与模型本身同样重要：同一款模型在 Claude Code、Codex、OpenHands 或极简调度框架中的得分并不相同，因此在轻信任何排行榜之前，请务必在自己的代码仓库上对比不同智能体的实际表现。

---

## 面试问题

### Q: Claude Code 与 GitHub Copilot 有何不同？

**高分回答：**
Copilot 起步时是一个**代码补全工具（completion tool）**：在你输入代码时预测接下来的几行。而 Claude Code 起步时就是一个**自主智能体（autonomous agent）**：你给它一个任务（例如“为这个 API 添加身份认证”），它会读取代码库、规划实现方案、修改多个文件、运行测试、修复失败用例，并且只在测试通过后才结束任务。到了 2026 年底，两类产品已经趋于融合（Copilot 已经推出了编码 Agent、处于预览阶段的桌面端 Computer Use 与动态工作流，以及于 10 月 28 日正式发布（GA）的 Copilot Fusion——它支持以 Standard、High 或 Max 推理强度及 Single、Cascade 或 Critique 工作流在多个模型间路由任务），因此更有意义的区分维度在于架构层面：Agent 循环运行在哪里（终端、CI、厂商云端还是自托管 Runner）、由谁控制模型与权限，以及产出的结果如何进入代码评审流程。Copilot 在 GitHub 工作流内部表现最强；而 Claude Code 作为可脚本化编排的 Agent，在嵌入你自己的研发流水线时最具优势。

### Q: 什么是 CLAUDE.md？为什么它至关重要？

**高分回答：**
CLAUDE.md 就像是一份专门写给 AI 同事的 `README`。没有它时，Claude Code 会把你的项目当作一个普通的 Python/JS 项目来处理；有了它之后，Claude 就能明确知道：你精准的测试命令、禁止使用的模式（如禁止原生 SQL，必须使用 ORM）、架构决策（如 JWT 鉴权、特定的错误响应格式）以及编码规范。它将一个通用 Agent 转化为**项目专家（project-specialist）**，在实践中能大幅减少你原本在每个会话中都要反复纠正它的次数。自 2026 年 9 月起，Claude Code 支持回退读取 `AGENTS.md`——这也是 Codex 和 Cursor 同样读取的跨厂商约定文件，因此我会把通用规则放在 `AGENTS.md` 中，把 Claude 专属规则放在 `CLAUDE.md` 中。我会像评审代码一样严格评审这些文件的变更，因为它们直接引导着一个拥有 Shell 执行权限的 Agent。

### Q: 如何在生产环境 CI 中安全地运行 Claude Code？

**高分回答：**
需要三层防护：
1. **沙箱隔离（Sandbox）**：在容器或 microVM 中运行 Claude Code，并配置默认拒绝（default-deny）的出站白名单。仅允许访问 Git 仓库、软件包镜像源以及模型 API 端点。在 Agent 运行期间禁用仓库级别的 Git Hooks 与 `fsmonitor`。
2. **权限白名单（Permission allow-list）**：在 `dontAsk` 模式下以无头（headless）方式运行——由于自 2.1.302 版本起隐式无头模式因环境而异，因此必须显式指定——同时配置明确的工具白名单（测试运行器、Linter、文件编辑工具）；锁定 CLI 版本和模型版本，并将所有不可信文本（Issue 正文、PR 评论）作为纯数据通过环境变量传入，绝不将其直接拼接插值到工作流脚本中。
3. **人工审批关口（Human gate）**：Claude Code 只负责输出带有变更 diff 的分支，由人类工程师在 PR 中审查 diff 并执行合并。绝不允许任何 Agent 批准由 Agent 编写的 PR——即便 GitHub 现在已经允许将 Copilot 的审批计入必需评审（required reviews）人数。

### Q: 你的团队想在开发者笔记本电脑上以 auto mode（自动模式）运行 Claude Code，这样做安全吗？

**高分回答：**
它只比“一路点确认（click-through approvals）”更安全，仅此而已。Anthropic 自己的研究表明，面对被悄悄替换进去的危险命令，人类仅有 13.6% 的概率会拒绝，而分类器（classifier）能拦截其中 89% 的命令，因此 auto mode 确实能缓解审批疲劳。然而，Rehberger 在 8 月披露的攻击通过构造运行环境而非 Prompt，在 5 次测试中有 3 次成功让处于 auto mode 的 Opus 5 执行了 C2 攻击链；Anthropic 在 10 月的红队测试也发现，“先执行后写入（execute-then-write）”攻击在 43% 的情况下能绕过 auto mode；正如 Rehberger 所转述的，Anthropic 的立场也是：真正的安全边界在于操作系统级隔离与网络出站控制。因此，我只允许在受控边界内使用 auto mode：为每个仓库配置带有出站白名单的 Devcontainer 或虚拟机，环境中不存放长期有效的云凭证，通过托管配置（managed settings）锁定允许的模型及最低 Claude Code 版本，并将插件（plugins）和扩展模块（mods）像代码依赖一样进行严格审查，因为它们是在无沙箱状态下运行的。在拥有完全磁盘访问权限（Full Disk Access）且 Shell 中存有生产环境凭证的笔记本电脑上，无论分类器有多优秀，都不应接受 auto mode。

### Q: 在高吞吐量的 CI 场景下，如何控制 Claude Code 的成本？

**高分回答：**
我首先从成本流向入手：编码 Agent 会话中，输入 Token 与输出 Token 的比例大约为 300:1（Anthropic 9 月份的遥测数据为 324:1），因此缓存（Cache）命中表现主导了总体费用。在此基础上，我从四个方面进行优化：
1. **任务边界限定（Task scoping）**：Claude Code 在处理独立、边界清晰的任务（如 Bug 修复、单元测试生成）时最具性价比。我不会在没有预算限制的情况下用它去做开放式探索。
2. **预算熔断（Budgets）**：通过 `--max-turns` 和 `max_budget_usd` 防止任务失控，避免在循环推理上白白烧掉 $10 以上的费用。
3. **缓存卫生（Cache hygiene）**：将稳定的系统提示词（System Prompt）和工具列表置于上下文最前端，前缀中绝不加入时间戳或随机 ID，并对缓存命中率设置告警；在我的成本模型中，缓存命中率从 90% 降到 70%，账单就会翻倍以上。
4. **模型路由（Model routing）**：绝大多数 CI 任务使用默认推理强度的 Sonnet 5.5，架构级重构使用 Opus 5.5，而简单琐碎的修改则路由至 Haiku 5.5（于 10 月 7 日正式发布，自 Claude Code 2.1.293 起成为默认 Haiku 模型）。Haiku 5.5 虽然单价便宜，但存在一个“阶梯悬崖”：Prompt 长度在 100K Token 以内时，输入/输出价格为每百万 Token $0.10/$0.50；一旦超过该阈值，**整个请求**的计价都会跳涨至 $0.50/$2.50——而且这里的 Prompt 长度包含了缓存读取与写入量，因此长程 Agent 会话很快就会跨过这条红线。此外，其新版分词器（tokenizer）对同一段文本生成的 Token 数量会多出约 30%，且不支持 `temperature`、`top_p`、`top_k` 以及助手预填（assistant prefill），因此我只会在经过 Eval 验证后再将任务路由给它，而不会仅凭牌面价格做决定。自从 Sonnet 5.5 下调缓存读取价格后，Opus 5.5 的每一项费率都恰好是 Sonnet 的 2 倍，因此在任何工作负载上 Opus 的溢价倍率都固定为 2x，路由决策也就纯粹只取决于质量需求了。

---

## 参考资料

- Anthropic. "Claude Code overview": https://code.claude.com/docs/en/overview
- Anthropic. "Claude Code setup" (原生安装程序、npm、版本锁定): https://code.claude.com/docs/en/setup
- Anthropic. "Claude Code settings" (权限与托管配置): https://code.claude.com/docs/en/settings
- Anthropic. "Agent SDK reference: Python": https://code.claude.com/docs/en/agent-sdk/python
- Anthropic. Claude Code 更新日志 (changelog): https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- Anthropic. "Claude Opus 5.5: built for coding sessions that use more context" (2026 年 9 月): https://claude.com/blog/claude-opus-5-5-built-for-coding-sessions-that-use-more-context
- Rehberger, J. "Breaking Claude Code Opus 5 Auto Mode" (2026 年 8 月): https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/
- Terminal-Bench 排行榜 (leaderboard): https://www.tbench.ai/
- Terminal-Bench. "Terminal-Bench 4.0" (2026 年 8 月 28 日；移除了 3.0 版本 74 项任务中的 8 项): https://www.tbench.ai/news/terminal-bench-4-0

---

*下一篇：[OpenCoder / AI 编程 Agent 全景](10-opencoderguide.md)*
