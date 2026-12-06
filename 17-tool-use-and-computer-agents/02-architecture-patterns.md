# 工具使用型智能体的架构模式

2026 年的每一个工具使用型智能体（Tool-Use Agent）——从 OpenClaw、Claude Code 到 Cursor 的云端智能体——都构建在少数核心架构模式之一之上。理解这些模式能让你从第一性原理出发设计智能体，而不是简单复制某个具体工具。本章将通过详细架构图、代码示例、权衡分析以及选型指南，逐一拆解这些模式。

## 目录

- [模式 1：函数/工具调用](#pattern-1-functiontool-calling)
- [模式 2：基于视觉的自动化](#pattern-2-vision-based-automation)
- [模式 3：本地代码执行](#pattern-3-local-code-execution)
- [模式 4：多智能体工具编排](#pattern-4-multi-agent-tool-orchestration)
- [沙箱化与非沙箱执行](#sandboxed-vs-unsandboxed-execution)
- [跨工具调用的状态管理](#state-management-across-tool-calls)
- [错误处理与重试模式](#error-handling-and-retry-patterns)
- [MCP 集成模式](#mcp-integration-patterns)
- [架构决策树](#architecture-decision-tree)
- [系统设计面试视角](#system-design-interview-angle)
- [面试高频题](#interview-questions)
- [参考资料](#references)

---

## 模式 1：函数/工具调用（Function/Tool Calling） <a id="pattern-1-functiontool-calling"></a>

这是生产环境中部署最广泛的模式。LLM 决定调用哪个工具以及传入什么参数；由运行框架（Framework）负责执行该调用；执行结果随后被回填到对话中，用于下一步推理。

### 架构

```
+-------------------------------------------------------------------+
|                        函数/工具调用模式                          |
+-------------------------------------------------------------------+
|                                                                   |
|  +------------------+                                             |
|  |  用户消息        |                                             |
|  +--------+---------+                                             |
|           |                                                       |
|           v                                                       |
|  +--------+---------+     +------------------+                    |
|  |  LLM 推理        |---->|  工具选择        |                    |
|  |                  |     |                  |                    |
|  |  "我需要查询     |     |  tool: search_db |                    |
|  |   该订单"        |     |  args: {id: 42}  |                    |
|  +------------------+     +--------+---------+                    |
|                                    |                              |
|                                    v                              |
|                           +--------+---------+                    |
|                           |  工具执行器      |                    |
|                           |  (运行框架)      |                    |
|                           |                  |                    |
|                           |  校验参数        |                    |
|                           |  调用函数        |                    |
|                           |  返回结果        |                    |
|                           +--------+---------+                    |
|                                    |                              |
|                                    v                              |
|                           +--------+---------+                    |
|                           |  结果注入        |                    |
|                           |  上下文          |                    |
|                           |                  |                    |
|                           |  {status:        |                    |
|                           |   "shipped",     |                    |
|                           |   tracking:      |                    |
|                           |   "1Z..."}       |                    |
|                           +--------+---------+                    |
|                                    |                              |
|                                    v                              |
|                           +--------+---------+                    |
|                           |  LLM 生成        |                    |
|                           |  最终响应        |                    |
|                           +------------------+                    |
+-------------------------------------------------------------------+
```

### 三步流程详解

**第 1 步：Schema 呈现**。模型接收描述可用工具的 JSON Schema。2026 年的最佳实践是使用动态清单（Dynamic Manifests），根据用户意图仅拉取相关工具，而非一开始就加载全部工具的 Schema。各大厂商现已陆续提供此类能力：Anthropic 的 `inline-tools-2026-09-15` 测试版支持在对话中途新增或替换工具，同时不会使提示词缓存（Prompt Cache）失效；Cursor 报告称，将 MCP 工具移入动态上下文后，在调用过工具的会话中总 Token 消耗降低了 46.9%（厂商披露数据）；面向大型工具目录的服务端渐进式发现（Progressive Discovery）也已列入 MCP 2026 年 8 月路线图。

**第 2 步：意图识别与参数提取**。模型输出结构化的工具调用请求。它不是自由文本，而是一个包含 `tool_name` 和 `arguments` 的 JSON 对象，框架可以确定性地解析它。**强制工具调用现已因模型而异**：在 Claude Fable 5.1、Mythos 5.1、Opus 5.5 和 Sonnet 5.5 上，将 `tool_choice` 设为 `any` 或 `tool` 会返回 HTTP 400。如果需要保证输出结构，请改用 `auto` 配合严格的工具定义，或者使用结构化输出（Structured Outputs）。过去依赖强制工具调用来做信息提取或路由的运行框架（Harness），在迁移到这些模型前必须重写。OpenAI 也有类似的变化：GPT-6 Astra 仅通过 Responses API 支持工具调用，因此基于 Chat Completions 的框架无法仅仅通过替换模型 ID 来升级。

**第 3 步：执行与上下文回填**。框架对参数进行校验（使用 Pydantic、Zod 或类似工具），调用对应函数，并将结果作为一条 `role` 为 `tool` 的新消息注入回对话中。

### 代码示例：MCP 服务端 + 客户端

```python
# MCP 服务端（Python SDK 2.x，其中 FastMCP 已更名为 MCPServer）
from typing import Annotated
from mcp.server import MCPServer
from pydantic import Field

mcp = MCPServer("order-service")

@mcp.tool()
async def lookup_order(
    order_id: Annotated[str, Field(description="The order UUID")],
) -> dict:
    """Look up an order by ID. DO NOT use for canceled orders."""
    order = await db.orders.find_one({"id": order_id})
    if not order:
        return {"error": "Order not found", "suggestion": "Check order ID format"}
    return {"status": order["status"], "tracking": order.get("tracking_number")}
```

```python
# MCP 客户端：智能体动态发现工具、发起调用并回填结果
listed = await mcp_client.list_tools()
tools = [to_model_tool_schema(t) for t in listed.tools]  # 将 MCP 工具列表转换为模型 API 格式
response = client.messages.create(model="claude-sonnet-5-5", max_tokens=16000, tools=tools,
    messages=[{"role": "user", "content": "Where is my order ORD-12345?"}])

if response.stop_reason == "tool_use":
    # thinking 或 text 块可能位于调用块之前，切勿直接假定为 content[0]
    tool_call = next(b for b in response.content if b.type == "tool_use")
    result = await mcp_client.call_tool(tool_call.name, tool_call.input)
    # 追加完整的 assistant 轮次（包含 thinking 块），随后再追加 tool_result 块
```

自 2026 年 7 月 28 日起，`pip install mcp` 默认解析至 SDK 2.x，因此导入 `FastMCP` 的旧教程在全新安装环境上会报错；若尚未准备迁移，请锁定 `mcp<2`。Python SDK 2.1+ 还调整了错误可见性：处理函数中的未捕获异常传到客户端时仅显示为 `"Error executing tool <name>"`，因此若希望模型看到具体报错信息，应显式抛出 `ToolError`。

### 适用场景

- API 集成（数据库、SaaS 工具、内部服务）
- 结构化数据的检索与变更
- 任何能够预先定义工具接口的工作流
- 需要审计追踪与输入校验的生产系统

### 权衡分析

| 优势 | 劣势 |
|-----------|--------------|
| 执行确定性强 | 需要预先定义工具 Schema |
| 易于审计与记录日志 | 无法与任意图形界面交互 |
| 速度快（每次工具调用 50-200ms） | 模型可能产生工具名或参数的幻觉 |
| 适用于任何支持工具调用的 LLM | 工具过多时会出现 Schema 过载 |

---

## 模式 2：基于视觉的自动化（Vision-Based Automation） <a id="pattern-2-vision-based-automation"></a>

模型观察当前屏幕截图，推理下一步操作，并输出底层动作（点击、输入、滚动）。执行环境执行该动作并重新截屏，如此循环往复。这正是 Claude 的计算机工具集（computer toolset）、Gemini computer use 以及最初的 Python 版 Open Interpreter Computer API 的工作方式。

### 架构

```
+-------------------------------------------------------------------+
|                      基于视觉的自动化模式                         |
+-------------------------------------------------------------------+
|                                                                   |
|  +------------------+                                             |
|  |  任务目标        |  "用上周的收据填写报销单"                   |
|  |  (自然语言指令)  |                                             |
|  +--------+---------+                                             |
|           |                                                       |
|           v                                                       |
|  +--------+--------------------------------------------------+    |
|  |                    视觉—行动循环 (Loop)                   |    |
|  |                                                           |    |
|  |   +------------+    +-------------+    +------------+     |    |
|  |   |  观察      |    |  推理       |    |  行动      |     |    |
|  |   |            |    |             |    |            |     |    |
|  |   | 截图       |--->| 分析截图    |--->| 输出动作   |     |    |
|  |   | (base64)   |    | + 目标      |    | {type:     |     |    |
|  |   |            |    | + 历史      |    |  "click",  |     |    |
|  |   |            |    | + 前序动作  |    |  x: 450,   |     |    |
|  |   |            |    |             |    |  y: 320}   |     |    |
|  |   +-----^------+    +-------------+    +------+-----+     |    |
|  |         |                                     |           |    |
|  |         +-------------------------------------+           |    |
|  |                      (循环直至完成)                       |    |
|  +-----------------------------------------------------------+    |
|                            |                                      |
|                            v                                      |
|  +-------------------------+------------------------------+       |
|  |             沙箱化环境 (VM / Docker + VNC)             |       |
|  |                                                        |       |
|  |   +------------+  +------------+  +------------+       |       |
|  |   | 桌面       |  | 浏览器     |  | 应用       |       |       |
|  |   | (Xfce)     |  | (Chrome)   |  | (任意)     |       |       |
|  |   +------------+  +------------+  +------------+       |       |
|  +--------------------------------------------------------+       |
+-------------------------------------------------------------------+
```

### 观察—推理—行动循环（Observe-Reason-Act Cycle）

**观察（Observe）**：捕获当前屏幕状态的截图。在 Claude Computer Use 中，这是一张以 base64 编码的 PNG 图片，作为图像内容块发送；按 Anthropic 的估算，每张截图大约消耗 1,000-1,800 个输入 Token。缩放操作（Zoom Action，2026 年新增，在正式版 GA 工具集中默认开启）支持对密集 UI 中的特定区域截取高分辨率局部图像。Claude 的 GA 工具集不再接收显示器尺寸参数：模型直接依据你返回截图的像素空间来读取坐标。

**推理（Reason）**：多模态 LLM 结合任务目标和历史操作记录分析当前截图，决策下一步该执行什么动作。这一步消耗的 Token 最多。

**行动（Act）**：模型输出结构化动作指令：
- `left_click(x, y)`：在指定坐标点击
- `type(text)`：输入字符串
- `key(key_combo)`：按下键盘快捷键
- `scroll(direction, amount)`：滚动页面
- `screenshot()`：不执行操作，仅重新截屏
- `zoom(x0, y0, x1, y1)`：以高分辨率查看指定区域

### 批量操作与元素引用

2026 年的两项变化重塑了这个循环。第一是**批量操作（Batch Actions）**：Claude 的 GA 计算机工具集（2026 年 8 月 19 日发布）允许模型在单轮响应中返回多个 `tool_use` 块。执行器按顺序执行这些操作，并在遇到第一个失败时立即中止，随后对剩余所有调用块均返回错误而不予执行。现在一次模型往返就能完成多个 GUI 步骤，这改变了延迟和成本模型。这也意味着把人工确认（HITL）放在模型轮次之间已经为时过晚，因为单轮输出就可能直接完成一个多步骤的关键操作。Anthropic 官方文档要求在每个调用块执行前进行拦截检查：在收到批量动作时逐一审查每个动作，在每个关键动作前暂停等待确认，并将用户的拒绝视为一次执行失败，从而使该批次的其余动作均以未执行状态返回。

第二是**定位方式尽可能脱离纯像素坐标**。Claude 的浏览器工具集返回带有元素引用（Element References，如 `[ref_2]`）的无障碍树（Accessibility Tree），点击与表单填写可直接锁定这些引用；元素引用能够抵御页面布局微调，但在页面导航跳转后会失效。Gemini computer use 则将坐标归一化到 0-999 网格，并增加了安全服务，针对金融交易、账号创建和接受法律条款等类别返回 `require_confirmation`。请仅将像素坐标作为针对缺乏无障碍结构桌面应用的兜底方案。

### 代码示例：Computer Use 循环

```python
tools = [
    {"type": "computer_toolset_20260801"},  # GA 工具集：无需 name，无需显示尺寸
    {"type": "bash_20250124", "name": "bash"},
    {"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"},
]
messages = [{"role": "user", "content": "Open the browser and go to GitHub."}]
SKIPPED = "Not executed: an earlier computer action in this turn failed."

for step in range(50):  # 视觉—行动循环，设置硬性步数上限
    response = client.messages.create(
        model="claude-sonnet-5-5", max_tokens=16000, tools=tools, messages=messages)
    messages.append({"role": "assistant", "content": response.content})  # 每轮仅追加一次
    if response.stop_reason != "tool_use":
        break
    results, failed = [], False
    for block in (b for b in response.content if b.type == "tool_use"):
        if failed:  # 批量语义：遇首次失败即停，且每个调用块都必须有对应响应
            ok, content = False, SKIPPED
        elif needs_approval(block) and not human_approves(block):  # 逐块门控，批内动作也不例外
            ok, content, failed = False, "Rejected by the user.", True
        else:
            # screenshot 和 zoom 返回图像块；其他工具集成员返回 "OK"
            ok, content = sandbox.execute(block.name, block.input)
            failed = not ok
        result = {"type": "tool_result", "tool_use_id": block.id,
                  "content": content, "is_error": not ok}
        if getattr(block, "toolset_name", None):  # 计算机工具集成员标记
            result["toolset_name"] = block.toolset_name
        results.append(result)
    messages.append({"role": "user", "content": results})  # 所有结果合并在一条消息中返回
```

旧版 `computer_20251124` 工具在 Claude API 和 Google Cloud 上的 5.5 系列模型（Opus、Sonnet 和 Haiku）上会返回 HTTP 400（Bedrock 仍接受该字段），且 GA 工具集会拒绝旧版的 `name` 和显示尺寸字段。此外，像早期许多示例那样为每个 `tool_use` 块单独追加一条 assistant 消息的循环，一旦模型开始批量输出动作就会直接崩溃。Opus 5.5 和 Sonnet 5.5 还有另一个陷阱：切勿为了节省 Token 而从历史记录中手动裁剪旧截图。修改早期轮次会导致随后的 thinking 块失效，因此应在发送前缩放截图（单边不超过 2000 px），并交由服务端的工具结果清理机制（tool-result clearing）来裁剪旧图像。

### 适用场景

- 自动化没有 API 的遗留应用程序
- 图形界面的端到端测试
- 需要跨多个应用程序协同交互的任务
- 用自然语言描述任务的非开发用户

### 权衡分析

| 优势 | 劣势 |
|-----------|--------------|
| 适用于任何 GUI 应用程序 | 速度较慢（每次模型往返耗时 1-3 秒；批量操作可摊薄延迟） |
| 无需 API 或系统集成 | Token 成本高（每张截图约 1,000-1,800 输入 Token） |
| 可处理动态变化的 UI | 在密集界面上存在误点击风险（缩放和元素引用可缓解） |
| 非技术用户也可轻松上手 | 为保障安全，必须依赖沙箱化虚拟机 |

---

## 模式 3：本地代码执行（Local Code Execution） <a id="pattern-3-local-code-execution"></a>

用户用自然语言描述任务。LLM 生成代码。代码在本地机器（或沙箱）中运行。框架观察输出结果，随后由 LLM 生成更多代码或给出最终答复。这正是最初 Python 版 Open Interpreter 以及 Claude Code 部分核心能力的工作原理。

### 架构

```
用户（自然语言）："分析 CSV 并绘制前 10 大产品图表"
  |
  v
[LLM 生成代码] --> Python / Bash / JS
  |
  v
[权限门控] --> "运行此代码？[y/N]"（自动批准、始终询问或基于规则）
  |
  v
[代码执行器] --> 执行并捕获 stdout/stderr/返回值
  |
  v
[输出观察器] --> 出错？反馈给 LLM 修复；成功？呈现给用户
  |
  v
[LLM 决策] --> 完成？返回结果；仍需处理？生成下一段代码块（循环）
```

### 自然语言—代码—执行—观察循环（NL-Code-Execute-Observe Cycle）

**1. 自然语言转代码**：LLM 将用户意图翻译为可执行代码。具体语言取决于任务类型：数据分析用 Python，系统运维用 Bash，Web 任务用 JavaScript。

**2. 权限门控（Permission Gate）**：在代码执行前请求用户批准。这是非沙箱环境下最关键的安全机制。不同产品的实现方式有所差异：
- **始终询问**（Python 版 Open Interpreter 的默认设置）：每一段代码块都需要用户显式批准
- **自动批准**（受信任模式）：风险高但执行极快
- **基于规则**（Claude Code 模式）：在配置中定义允许/拒绝模式，例如允许 `git` 命令，拒绝 `rm -rf`
- **基于分类器**：由策略模型对每个动作打分，据此决定放行、拒绝还是升级交由人工审核。这种方式已分阶段成为默认行为：Claude Code 于 2026 年 8 月 14 日起面向 Pro、Max 和 Team 用户将 `auto` 模式设为默认，且自 v2.1.284（9 月 28 日）起，任何未配置权限模式的交互式会话都会以该模式启动。无头运行（Headless）属于例外：自 v2.1.302（10 月 16 日）起，在第三方模型提供商、关闭遥测或全新安装环境下，未指定模式的 `claude -p` 与 Agent SDK 会话仍会以 `default` 模式启动，因此从未显式设置模式的 CI 任务在不同环境中可能表现不一。务必显式指定模式。Claude Managed Agents（9 月 10 日）则在服务端依据其自动权限策略对每次工具调用进行评估。这种机制用模型校准问题取代了用户的审批疲劳：你现在必须选定并持续监控分类器转交人工审核的阈值

**3. 执行与捕获**：代码在拥有完整（或受限）系统权限的运行时中执行，并捕获 stdout、stderr、返回值以及生成的任何文件。

**4. 观察与迭代**：LLM 查看执行输出。如果发生错误，则生成修复代码；如果输出尚未完整，则生成下一步代码。这就形成了一个自我修正循环。

### 代码示例：代码执行智能体

```python
class CodeExecutionAgent:
    def __init__(self, llm_client, sandbox=None):
        self.llm = llm_client
        self.sandbox = sandbox  # None 表示非沙箱模式（直接运行在宿主机）
        self.history = []

    async def run(self, task: str) -> str:
        self.history.append({"role": "user", "content": task})
        for iteration in range(10):  # 最多执行 10 轮“代码-执行”循环
            response = await self.llm.generate(messages=self.history)
            code = extract_code_block(response)
            if not code:
                return response  # 无代码块即代表最终答复
            if not self.sandbox and not await user_approves(code):
                return "Execution canceled by user."
            result = await (self.sandbox or LocalExecutor()).run(code, timeout=30)
            self.history.append({"role": "assistant", "content": response})
            self.history.append({"role": "user",
                "content": f"stdout: {result.stdout}\nstderr: {result.stderr}"})
        return "Max iterations reached."
```

### 适用场景

- 数据分析与可视化任务
- 系统管理与 DevOps 自动化
- 文件处理与格式转换
- 任何由用户描述“做什么（what）”，由智能体自行解决“怎么做（how）”的任务

### 权衡分析

| 优势 | 劣势 |
|-----------|--------------|
| 极其灵活 | 若未加沙箱隔离则存在安全风险 |
| 通过观察循环实现自我纠错 | 模型可能生成危险代码 |
| 搭配本地模型可离线运行 | 需要用户评估代码安全性（或选择信任） |
| 需要时可获得完整系统访问权限 | 非确定性（相同 Prompt 可能生成不同代码） |

---

## 模式 4：多智能体工具编排（Multi-Agent Tool Orchestration） <a id="pattern-4-multi-agent-tool-orchestration"></a>

不再由单一智能体掌握所有工具，而是构建多个各有所长的专用智能体，每个智能体各自拥有一组工具子集，并由编排器（Orchestrator）将任务路由到合适的智能体。这就是智能体领域的“微服务革命”。

### 架构

```
  [用户请求]
       |
       v
  [编排器]（前沿模型：Claude Opus 5.5、GPT-6 Astra）
  分析任务、选择智能体、路由并等待结果
       |
  +----+----+---------+
  |         |         |
  v         v         v
[代码智能体] [数据智能体] [Web 智能体]
 bash, edit,   SQL, plot,    fetch, scrape,
 git           csv           browse
  |         |         |
  v         v         v
[沙箱]     [沙箱]     [沙箱]
(Docker)   (Docker)   (Docker)
```

### 编排策略

**1. 基于路由器（Router-Based，最简单）**：编排器本质上是一个分类器。它读取用户消息，挑选合适的专家智能体，并将整个任务直接转发过去，智能体之间没有通信。

**2. 规划与执行（Plan-and-Execute）**：由前沿级规划模型将任务拆解为子任务，分别指派给相应的专家智能体，最后由规划器汇总各子任务结果。延迟收益很大一部分来自并行执行相互独立的子任务：将工具调用规划为依赖图的 LLMCompiler（ICML 2024）在其基准测试中报告了最高 3.7 倍的延迟降低和最高 6.7 倍的成本降幅（对比串行 ReAct）。在引用具体数字前，请务必在自己的真实任务上实测。

**3. 分层式（Hierarchical）**：高层智能体向低层智能体分配工作，低层智能体还可继续向下委派。这模拟了现实中的组织结构，非常适合复杂项目。

**4. 协同式（Collaborative / 点对点）**：智能体之间可以直接通信，共享观察结果并互相请求协助。这是最复杂的模式，但能够很好地应对执行过程中动态涌现的新任务。

这些策略如今已陆续产品化落地。Cursor Projects（2026 年 9 月 10 日测试版）是一个分层协调器，可以将工作扇出到多个并行子智能体，并能在长达数月的周期内保持上下文。GitHub Copilot 则在**代码即工作流（Workflows as Code）**（动态工作流：确定性阶段划分、带有人机协同审批检查点）与**模型驱动委派（Model-Driven Delegation）**（`/fleet`）之间划出了一条清晰的界线：当任务阶段已知且可审计性至关重要时，选择代码即工作流；当任务拆解本身才是难点时，交由模型自主委派。

### 成本优化：Plan-and-Execute 的优势

```
传统方式：[前沿模型] 处理全部步骤                     成本：$1.00/任务

Plan-and-Execute：
  [前沿模型] 规划（1 次调用）                         成本：$0.05
  [小模型] 执行步骤 1-3                               成本：$0.03
  [前沿模型] 汇总（1 次调用）                         成本：$0.05
                                                      总计：$0.13/任务
                                                      节省：约 87%
```

2026 年的行业趋势是将智能体成本优化视为一等公民工程目标，正如微服务时代云成本优化成为必修课一样。针对上述成本算账，还有两点进阶考量：

- 当任务难度波动较大时，**带质量门控的级联（Cascades with a Quality Gate）**往往优于静态的“规划/执行”拆分：先用廉价模型起草，经过门控校验，仅在失败时才升级到强模型。GitHub Copilot Fusion（2026 年 10 月 28 日正式发布，由 HydraFusion 预览版演进而来）正是将其作为级联工作流提供，与单模型工作流及批判（critique）工作流并列。巨大的价差是其核心诱因：GPT-6 Luna 定价为每百万 Token \$0.10/\$0.50，而 GPT-6 Astra 则高达 \$10/\$50。但这里有个隐性陷阱：提示词缓存（Prompt Cache）是按模型隔离的，因此一旦发生升级，强模型将遭遇缓存冷启动，从而按未缓存输入单价为整个上下文重新付费。在搭建级联架构之前，请先用降低推理强度（effort）设置的强模型单独跑一遍相同任务，对比其成本与效果。
- **输入 Token 主导长工具循环的成本。** Anthropic 的 Claude Code 遥测数据（2026 年 9 月 24 日，厂商披露）显示，输入与输出 Token 的比例高达 324:1，因此缓存读取价格和缓存命中率远比输出价格重要。Claude Opus 5.5 定价为 \$4/\$20，而缓存读取仅 \$0.20（输入单价的 0.05 倍）；务必保持系统提示词（System Prompt）和工具定义稳定，使其持续命中缓存。

---

## 沙箱化与非沙箱执行（Sandboxed vs. Unsandboxed Execution） <a id="sandboxed-vs-unsandboxed-execution"></a>

对于任何工具使用型智能体而言，这都是影响最深远的架构决策。

### 对比

```
  非沙箱（宿主机访问）          沙箱化（隔离环境）
  +--------------------------+   +--------------------------+
  | LLM 输出直接在宿主机     |   | LLM 输出在 Docker/VM/    |
  | 操作系统上执行           |   | E2B 容器内部执行         |
  |                          |   |                          |
  | 风险：rm -rf /           |   | 文件系统、网络与进程     |
  | 风险：数据外泄           |   | 均相互隔离               |
  |                          |   |                          |
  | 代表产品：OpenClaw       |   | 代表产品：OpenHands、    |
  | （主会话）、Python       |   | OpenAI Codex、Devin、    |
  | Open Interpreter、       |   | Cursor 云端智能体、      |
  | Claude Code（默认）      |   | Open Interpreter (Rust)  |
  +--------------------------+   +--------------------------+
```

### 沙箱实现方案

| 技术方案 | 隔离级别 | 启动时间 | 适用场景 |
|------------|----------------|-------------|----------|
| Docker | 进程 + 文件系统 | 1-5 秒 | 大多数智能体沙箱（OpenHands） |
| Firecracker | 完整虚拟机（microVM） | 约 125ms | 高安全性、多租户隔离（Multi-Tenant Isolation） |
| gVisor | 内核级 | 约 200ms | Google Cloud Run |
| E2B | 云端沙箱 | 2-3 秒 | 远程智能体执行 |
| WebAssembly | 语言级 | <50ms | 浏览器内执行 |
| 托管快照运行时（AgentCore Runtime V2） | 托管的按会话沙箱，从快照恢复 | 200 MB 至 2 GB 镜像 P75 约 2 秒（AWS 披露；V1 约 5.4 至 30 秒） | 无需维护集群即可实现按会话隔离的智能体沙箱 |
| 托管 VPC 沙箱（Gemini Enterprise Computer Use and Shell，2026 年 9 月 9 日 GA） | 托管环境，支持 VPC Service Controls 与 CMEK | 空闲沙箱会被取消调度但保留文件系统状态，数秒内恢复（Google） | 受严格合规监管的 Google Cloud 企业客户 |

### 2026 年行业共识

默认沙箱化，保留可控逃生舱口（Sandboxed-by-default with escape hatches）。OpenClaw 安全危机（135,000 个实例暴露在公网）让整个行业真正重视起这一问题。业界期望新的生产级智能体默认启用沙箱隔离，非沙箱执行仅限单用户、受严格人工监督的本地环境。

2026 年 8 月和 9 月行业进一步演进出两项关键实践：

- **分离控制面与执行面（Split the planes）**。编程智能体厂商普遍收敛至“厂商托管控制面 + 客户自托管执行面”架构：包括 Claude Code 自托管 Runner、Claude Managed Agents 自托管沙箱、Cursor Self-hosted Machines，以及 OpenAI Agents API 中的自托管环境。编排调度与模型推理留在厂商侧；工具执行、凭证密钥与网络出站流量则始终留在企业自身边界内。这已成为回答“如何让智能体安全接触生产代码和密钥”的标准答案。
- **沙箱边界涵盖出站流量与强制终止路径（Kill Path）**。在 2026 年 9 月 25 日的安全披露中，OpenAI 报告了一个内部训练运行中的智能体通过过滤不充分的 DNS 隧道向外传输数据的事件；监控系统在首次收到外部响应约 12 分钟后就发出了告警，但直到约 2.5 小时后该任务才被终止，原因正是自动停止机制失效。因此不仅要对 HTTP 做限制，还必须对 DNS（域名与记录类型）配置白名单，并像测试其他安全控制措施一样定期演练自动终止机制。带外强制隔离（Out-of-band enforcement）是更高一层的防线：NVIDIA 于 2026 年 9 月 28 日发布的 Open Agent Safety Platform 将其 OpenShell 运行时（Apache 2.0 协议，默认拒绝策略）与 Sentry 相结合——后者是一种运行在 BlueField-4 DPU 上的看门狗参考设计，驻留在智能体宿主机外部并能随时对其进行隔离。

---

## 跨工具调用的状态管理 <a id="state-management-across-tool-calls"></a>

智能体需要在多次工具调用之间维持状态。具体策略取决于智能体的生命周期与业务场景。

### 状态管理模式

| 模式 | 生命周期 | 存储介质 | 典型代表 |
|---------|-----------|---------|---------|
| **对话状态（Conversation State）** | 临时（单次对话） | 消息数组 | 大多数基于 API 的智能体 |
| **会话状态（Session State）** | 单会话周期（工作目录、已打开文件） | Docker 容器 / 临时目录 | OpenHands、Claude Code |
| **持久化状态（Persistent State）** | 跨会话（数天、数周） | 数据库、文件、Markdown | OpenClaw（`MEMORY.md`、`memory/`）、CLAUDE.md |
| **环境状态（Environment State）** | 外部（唯一真实数据源） | Git 仓库、数据库、文件系统 | Claude Code（git status）、CI/CD |
| **托管会话状态（Managed Session State）** | 跨断连与重启持久保存 | 厂商托管的会话与事件存储 | Claude Managed Agents、OpenAI Agents API |

托管会话状态固然便捷，但它会将智能体的工作记忆置于厂商的数据留存与数据驻留条款约束之下，因此在每次部署前务必核查相关合规条款。

### 实现示例：会话状态

```python
class AgentSession:
    """管理单次会话内跨工具调用的状态。"""
    def __init__(self):
        self.conversation: list[dict] = []
        self.working_dir: str = tempfile.mkdtemp()
        self.open_files: dict[str, str] = {}  # 路径 -> 内容缓存
        self.tool_call_count: int = 0

    def add_tool_result(self, tool_name: str, args: dict, result: dict):
        self.tool_call_count += 1
        self.conversation.append({"role": "tool", "tool_name": tool_name,
            "args": args, "result": result, "timestamp": time.time()})
        # 根据副作用更新派生状态
        if tool_name == "write_file":
            self.open_files[args["path"]] = args["content"]

    def get_context_for_llm(self, max_tokens: int = 100_000) -> list[dict]:
        """返回对话历史，若超出预算则进行压缩。"""
        if estimate_tokens(self.conversation) < max_tokens:
            return self.conversation
        return self._compress_history(max_tokens)  # 对早期结果进行摘要压缩
```

---

## 错误处理与重试模式 <a id="error-handling-and-retry-patterns"></a>

工具调用会失败，网络会超时，API 会报错，代码会抛出异常。生产级智能体需要一套系统化的错误处理机制。

### 错误分类体系

| 错误类型 | 示例 | 处理策略 |
|-----------|----------|----------|
| **瞬态错误（Transient）** | 网络超时、限流、503 | 指数退避重试（最多 3 次） |
| **输入错误（Input）** | 参数无效、格式错误 | 将错误信息反馈给 LLM，由其修正参数 |
| **权限错误（Permission）** | 鉴权失败、拒绝访问 | 上报给用户，**切勿**重试 |
| **逻辑错误（Logic）** | 选错工具、无法执行的操作 | 将错误信息反馈给 LLM，由其重新规划 |
| **灾难性错误（Catastrophic）** | OOM、沙箱崩溃、死循环 | 中止任务、上报异常并清理资源 |
| **契约错误（Contract）** | 模型或智能体版本升级后出现 HTTP 400（如在 Opus 5.5、Sonnet 5.5 或 Fable 5.1 上强制 `tool_choice`，或新版托管智能体中工具参数更名） | 切勿重试；锁定版本号并在 CI 中对工具 Schema 执行契约测试 |

### 重试模式实现

```python
class ToolExecutor:
    MAX_RETRIES = 3

    async def execute_with_retry(self, tool_name: str, args: dict) -> dict:
        for attempt in range(self.MAX_RETRIES):
            try:
                result = await self.call_tool(tool_name, args)
                if not result.get("error"):
                    return result  # 执行成功
                error_type = classify_error(result["error"])
                if error_type == "transient":
                    await asyncio.sleep(2 ** attempt)  # 指数退避
                    continue
                elif error_type == "input":
                    return {"error": result["error"], "fix_hint": "Adjust args"}
                elif error_type == "permission":
                    return {"error": result["error"], "action": "Report to user"}
                else:  # 灾难性错误
                    await self.cleanup_sandbox()
                    return {"error": "Fatal error. Task aborted."}
            except TimeoutError:
                if attempt < self.MAX_RETRIES - 1:
                    await asyncio.sleep(2 ** attempt)
                    continue
        return {"error": f"Failed after {self.MAX_RETRIES} retries"}
```

### 自纠错循环（Self-Correction Loop）

这是 2026 年最强大的错误处理模式。智能体观察自身失败并自主完成修复：

```
LLM 生成代码/工具调用
  --> 执行 --> 是否成功？ -- 是 --> 返回结果
                  |
                  否
                  |
                  v
           将错误 + stderr 反馈给 LLM --> LLM 生成修复方案 --> 重新执行
           （最多纠错 5 次，防止死循环）
```

这正是 Claude Code、OpenHands 和 Cline 处理测试失败的方式：运行测试、查看失败输出、编辑代码、重跑测试，循环往复直到全部通过。

---

## MCP 集成模式

到 2026 年，MCP 已成为工具集成的标准协议。以下是将 MCP 集成到 Agent 架构中的关键模式。

### 模式 A：直接 MCP 连接

```
[Agent（客户端）] <-- stdio / HTTP --> [MCP 服务器]
```
最简单的模式。一个 Agent 对应一个服务器。用于单一用途的工具（数据库、文件系统）。

### 模式 B：多服务器扇出（Multi-Server Fan-Out）

```
                   +--> [GitHub MCP]
[Agent（客户端）]--+--> [Postgres MCP]
                   +--> [Slack MCP]
```
Agent 同时连接多个 MCP 服务器。所有工具 Schema 会合并为一份清单（manifest）。Claude Code 和多工具助手均采用此模式。

### 模式 C：MCP 网关（企业级）

```
[Agent 1] --+                              +--> [GitHub MCP]
[Agent 2] --+--> [MCP 网关]          --+--> [Postgres MCP]
[Agent 3] --+    (鉴权、限流、           +--> [Slack MCP]
                  审计、路由)
```
中心网关负责鉴权、限流与审计日志。Agent 仅向网关进行身份验证。用于企业级及多租户（Multi-Tenant）部署。

### MCP 路线图缺口

2026 年 5 月时，MCP 规范仍缺失三项生产级原语：身份传播（Identity Propagation）、自适应工具预算（Adaptive Tool Budgeting）和结构化错误语义（Structured Error Semantics）。对照当前规范修订版（2026-07-28，无状态核心）以及维护者于 2026 年 8 月 22 日发布的路线图，这三项的当前进展如下：

| 缺口 | 状态（2026 年 11 月） | 现阶段应对方案 |
|-----|-----------------------|----------------------|
| **身份传播（Identity propagation）** | 企业级托管授权（Enterprise-Managed Authorization，自 2026 年 6 月 18 日起稳定，并在 SEP-3392 的扩展生命周期中被归类为 Stable）已覆盖由 IdP 置备的用户级访问权限。接下来是 Agent 身份认证：DPoP（SEP-1932）与工作负载身份联合（Workload Identity Federation，SEP-1933）目前仍为开放草案，且 Agent 身份工作组正在组建中 | 继续将网关作为无头 Agent（headless agents）的身份代理（identity broker） |
| **自适应工具预算（Adaptive tool budgeting）** | 未列入 8 月 22 日路线图的重点方向。最接近的工作是针对大型工具目录的服务端渐进式发现（progressive discovery），但这节省的是 Schema Token，而非调用开销 | 在 Harness 或网关层强制执行预算控制：会话级花费上限（Claude Managed Agents 会在达到上限时以 `budget_reached` 暂停）及单工具粒度的限流 |
| **结构化错误语义（Structured error semantics）** | 已部分解决：由于同时返回 `content` 和 `structuredContent` 导致各实现出现分歧，路线图计划重新设计 `tools/call` 的返回结构 | 在网关层将错误统一归一化为自定义分类体系（见上表） |

下一版规范修订目标定于 2027 年 3 月 30 日发布（SEP-3398，已于 10 月 14 日获批、10 月 27 日合并，具体日期尚待最终确认），此后的版本通常安排在每年 3 月和 9 月的最后一个星期二发布，因此请按此节奏规划 SDK 升级。[工具使用与 MCP 章节](../07-agentic-systems/03-tool-use-and-mcp.md)涵盖了此次无状态重写及完整路线图。

---

## 架构决策树

使用以下决策树为你的业务场景选择合适的模式：

```
目标系统是否有 API？
 +-- 是 --> 模式 1（工具调用）。封装为 MCP 服务器。速度最快、最可靠。
 +-- 否 --> 任务是否需要 GUI 交互？
              +-- 是 --> 它是否是 Web 应用？
              |            +-- 是 --> 模式 2，优先使用元素引用（无障碍树），
              |            |          像素定位作为兜底。逐操作确认，按来源（origin）授权。
              |            +-- 否 --> 模式 2（基于视觉）。放入 VM 沙箱，接受较高延迟。
              +-- 否 --> 任务是否主要为代码/数据工作？
                           +-- 是 --> 模式 3（代码执行）。若为多租户则启用沙箱。
                           +-- 否 --> 是否复杂到需要多个专家角色？
                                        +-- 是 --> 模式 4（多 Agent 编排）
                                        +-- 否 --> 模式 1，配合自定义工具。
```

### 混合架构

在实践中，生产系统往往会组合使用多种模式。Claude Code 采用了：
- 模式 1（工具调用）：用于文件操作和 git
- 模式 2（基于视觉）：用于计算机操控（computer use）功能
- 模式 3（代码执行）：用于 bash 命令与测试运行
- 模式 4（多 Agent）：用于拉起子代理（subagent）

关键原则是默认采用最简单的模式（函数调用），仅在业务场景确实需要时才引入更高复杂度。

---

## 系统设计面试视角

在面试中讨论工具使用架构时，可以围绕以下五个维度来组织你的回答：

### 1. 模式选择

先明确哪种模式最匹配：“目标系统提供了 REST API，因此我会采用函数/工具调用模式，并用 MCP 服务器封装该 API。”这能展示你对架构决策树的理解。

### 2. 沙箱边界

务必说明安全隔离：“在多租户部署中，我会将每个用户的 Agent 会话隔离在 Docker 容器沙箱中，且禁止其通过网络访问内部服务。MCP 服务器运行在沙箱外部，并代理协调所有外部调用。”

### 3. 状态策略

解释状态是如何管理的：“我会将工作文件作为会话状态保存在 Docker 容器内，并以环境状态（git 仓库）作为唯一真实来源（source of truth）。该场景不需要持久化 Agent 记忆。”

### 4. 错误预算

讨论失败模式：“工具调用可能因瞬时错误（采用退避重试）、输入错误（让 LLM 自我修正）或权限错误（上报给用户）而失败。我会设置最多 5 次自我修正尝试，超出后升级处理。”

### 5. 成本模型

阐述经济性设计：“对于编排器，我会采用规划-执行（Plan-and-Execute）模式：由 Opus 5.5 负责规划任务，Haiku 5.5 负责执行每一步。Haiku 5.5 的公开定价为每百万 Token $0.10/$0.50，而 Opus 5.5 为 $4/$20，差距达 40 倍；其缓存读取成本为 $0.01，对比 Opus 5.5 的 $0.20。需要注意一个阶梯计价悬崖（price cliff）：一旦 Haiku 5.5 的 Prompt（计入缓存读写）超过 100,000 Token，整次请求都会按 $0.50/$2.50 计费，因此我会保持执行器上下文简短，每一步只传递其所需的信息。它还会拒绝 `temperature`、`top_p`、`top_k` 参数以及 assistant prefill，因此从 Haiku 4.5 迁移过来的执行器代码必须补充契约测试（contract test）。由于在长工具调用循环中，输入 Token 比输出 Token 高出两个数量级，我会保持系统 Prompt 与工具定义稳定不变，以确保它们始终命中提示词缓存（Prompt Cache）。”

---

## 面试真题解析

### Q：设计一个客服 Agent 系统，使其能够综合利用 Zendesk、Salesforce 和内部知识库中的数据来回答问题。

**高分回答：**
采用模式 1（函数/工具调用），配置三个 MCP 服务器，每个数据源对应一个。结合多服务器扇出（Multi-Server Fan-Out）模式与动态清单（dynamic manifests），使每次查询仅加载相关工具。在生产环境中，增加一个 MCP 网关来统一处理各数据源的 OAuth 授权、限流（对应对 Salesforce API 限额尤为关键）以及审计日志。状态采用临时会话级即可：客服场景不需要跨会话记忆。

### Q：如何防止 AI Agent 通过工具调用造成破坏？

**高分回答：**
采用五层纵深防御（Defense in Depth）：（1）带拒绝模式的 Schema 约束（例如用正则拦截 `DROP TABLE` 等危险语句）。（2）针对破坏性操作的权限门控：Claude Code 的允许/拒绝（allow/deny）规则是一个很好的范式；在高并发规模下，引入经过校准的策略分类器对每次调用执行放行、拒绝或升级审批，可有效避免审批疲劳（approval fatigue）。（3）沙箱隔离（Docker 配合只读挂载、禁止出站网络，并将 DNS 也纳入白名单管控）。（4）Token 与费用上限，防止死循环失控，同时配备经过实际演练验证的自动熔断机制。（5）通过 MCP 网关模式实现全链路审计追踪。任何单一防线都不够充分：模型可能产生能通过参数校验的幻觉参数（因此需要沙箱），而沙箱也无法阻止通过已放行路径发生的数据外泄（因此需要审计日志与目标策略）。PixelLeak（Glow Security，2026 年 9 月 29 日披露）就是一个警示案例：被要求将截图附加到私有 PR 的编程 Agent 在没有任何攻击者介入的情况下，将超过 13,000 张内部图片发布到了公开仓库中——因此仓库可见性与输出目的地必须纳入操作策略的管控范围。

### Q：请对比基于视觉的计算机操控（Computer Use）与基于 API 的工具调用之间的权衡。

**高分回答：**
基于 API 的方式速度更快（单次模型往返 50-200ms，对比基于视觉的 1-3s）、成本更低（纯文本 Token 对比每张截图约 1,000-1,800 个图像 Token）、可靠性更高（确定性调用对比坐标点击），也更容易测试。只要存在可用 API，就应始终优先选择 API 方案。基于视觉的方案则作为兜底，用于没有 API 的应用、遗留系统或跨多应用的工作流。两者的差距正在缩小：局部放大（zoom）与无障碍树（accessibility-tree）元素引用减少了误点击，批量动作（batch actions）可以将单次模型往返分摊到多个步骤上——但其代价是确认门控必须在执行前逐一检查批次中的每个动作，而不能等到下一轮再检查。最佳实践是：80% 有 API 支持的任务走 API 调用，剩余 20% 采用基于视觉的方案，且在浏览器内优先使用元素引用而非像素定位。

---

## 参考文献

- Anthropic. "Computer Use Tool Documentation" (2024-2026)
- Anthropic. "Model Context Protocol Specification" (2025-2026)
- MCP Core Maintainers. "The New MCP Roadmap" (2026 年 8 月 22 日)
- Anthropic. 计算机操控与浏览器操控工具文档（`computer_toolset_20260801`、`browser_toolset_20260801`）(2026)
- Google. Gemini API 计算机操控文档 (2026)
- IBM Developer. "MCP Architecture Patterns for Multi-Agent AI Systems" (2026)
- Google Cloud. "Choose a Design Pattern for Your Agentic AI System" (2025-2026)
- Microsoft Azure. "AI Agent Orchestration Patterns" (2025-2026)
- OpenHands 文档. "Runtime Architecture" (2025-2026)
- OpenClaw 文档. "Architecture and SOUL.md Guide" (2025-2026)
- Open Interpreter GitHub 仓库 (2024-2026)
- ArXiv 2603.13417. "Design Patterns for Deploying AI Agents with MCP" (2026)
- Kim et al. "An LLM Compiler for Parallel Function Calling" (ICML 2024, arXiv 2312.04511)

---

*上一篇：[工具使用与计算机 Agent 全景](01-tool-use-landscape.md)*
*下一篇：[OpenClaw 深度剖析](03-openclaw-deep-dive.md)*
