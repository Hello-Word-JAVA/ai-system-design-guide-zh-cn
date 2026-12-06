# 计算机使用 Agent（Computer-Use Agents）

计算机使用 Agent（Computer-Use Agent）能够让 LLM 像人类操作电脑一样“看懂”屏幕内容、进行推理，并通过鼠标点击与键盘输入执行操作。模型不再依赖结构化的 API 调用，而是直接基于原始像素（在浏览器场景下，也越来越多地结合页面的无障碍树（Accessibility Tree））开展工作。本章将介绍其工作原理、何时优于传统自动化方案，以及如何围绕它们设计生产级系统。

## 目录

- [什么是计算机使用 Agent？](#what-are-computer-use-agents)
- [截图-推理-行动循环](#the-screenshot-reason-act-loop)
- [Claude Computer Use：工具与 API](#claude-computer-use-tools-and-api)
- [架构：沙箱环境](#architecture-sandboxed-environments)
- [浏览器自动化 vs 桌面自动化](#browser-vs-desktop-automation)
- [与传统自动化方案的对比](#comparison-with-traditional-automation)
- [何时 Computer-Use 优于 API 调用](#when-computer-use-beats-api-calls)
- [错误处理与恢复](#error-handling-and-recovery)
- [性能：延迟、成本与吞吐量](#performance-latency-cost-throughput)
- [基准测试：如何解读数据](#benchmarks-reading-the-numbers)
- [真实应用场景](#real-world-applications)
- [安全性考量](#security-considerations)
- [代码示例](#code-examples)
- [面试高频问题](#interview-questions)
- [参考资料](#references)

---

## 什么是计算机使用 Agent？ <a id="what-are-computer-use-agents"></a>

计算机使用 Agent 是一种通过解析屏幕截图并发出底层输入指令（鼠标移动、点击、按键）来操控图形界面的 LLM。它在人机交互循环中替代了人类操作员的角色。

```
传统工具调用（Tool Use）：         计算机使用（Computer Use）：

用户请求                            用户请求
     |                               |
     v                               v
 LLM 推理                           LLM 推理
     |                               |
     v                               v
 结构化 API 调用                     捕获屏幕截图
 {"tool": "search",                  |
  "query": "..."}                    v
     |                          LLM 识别像素，定位按钮
     v                               |
 API 返回 JSON                       v
     |                          在 (x=340, y=220) 处点击鼠标
     v                               |
 LLM 组织回答                        v
                                捕获新的屏幕截图
                                     |
                                     v
                                LLM 验证结果，继续下一步……
```

核心区别在于：传统工具调用需要预先定义好且 Schema 已知的 API；而 Computer Use 可用于任何具备图形界面的应用，无需任何 API。

### 行业格局（2026 年）

如今大多数主流实验室与平台都已推出 Computer Use 能力，产品形态主要分化为三类：由你自行托管的 API 工具、由厂商托管的运行时环境，以及自带云端计算机的持久化 Agent（Persistent Agent）。

| 提供方 | 产品形态 | 技术路线 | 核心优势 |
|--------|----------|----------|----------|
| Anthropic | `computer_toolset_20260801`（2026 年 8 月 19 日起在 Claude API 正式可用 GA）与 `browser_toolset_20260801`；Claude Duet（2026 年 10 月 21 日研究预览版） | 由你托管的客户端工具集：桌面端使用像素坐标，浏览器端使用无障碍树元素引用；Duet 是运行在自有云端计算机与浏览器上的持久化 Agent | 在同一套 API 中同时支持桌面与浏览器；支持批量动作；Duet 具备“询问 vs 拦截”动作策略 |
| OpenAI | Agents API Computer Use（2026 年 9 月 29 日新增托管浏览器，公测中）、Responses API 中的 `computer_use`（GPT-6.1 Terra，2026 年 10 月 26 日，输入/输出 \$1/\$5 每百万 Token）、ChatGPT agent、dots | 在托管的 Codex Harness 上运行 OpenAI 托管浏览器；在 Responses API 上提供客户端托管工具；以及运行在自有云端计算机上的持久化 Agent | 按来源域（per-origin）审批；凭据不进入模型输入 |
| Google | Gemini API Computer Use（2026 年 10 月 30 日 GA；推荐使用 `gemini-3.8-flash`，最强能力选项为 `gemini-4-argon`）；Gemini Enterprise Computer Use 沙箱（2026 年 9 月 9 日 GA） | 基于归一化 0–999 网格的浏览器、Android 与桌面动作 | 内置 `require_confirmation` 安全服务；VPC 隔离的托管沙箱 |
| Microsoft | GitHub Copilot Computer Use（2026 年 10 月 1 日公测）、Copilot Autopilot（私测）、UFO 研究框架 | 跨桌面应用结合无障碍应用内容与视觉识别 | 按应用授权审批；Agent 身份置于客户租户内部 |
| Amazon | Nova Act；Amazon WorkSpaces for AI agents（2026 年 11 月 3 日在 Windows Server 之外新增 Linux 与 Windows 11 桌面） | 专用浏览器模型；通过按栈启用的托管 MCP Server 驱动托管云桌面，其工具负责点击、输入、滚动与截图 | 电商工作流；桌面即服务（DaaS），支持人类观察员实时观看并中止会话，以及 WorkSpaces 网络隔离与 IAM 访问控制（Linux Agent 拥有完整 root 权限，需相应做好隔离） |
| Meta | Muse（2026 年 9 月 8 日） | 在专用云端虚拟机中运行浏览器的消费级 Agent | 零售与连接器生态合作 |

### 各厂商 API 的核心差异

底层循环机制在各家平台上都是相同的，但围绕循环的接口契约却不尽相同——这些差异决定了你需要自己构建多少安全层逻辑。

| 关注点 | Anthropic Computer Toolset | Gemini Computer Use | OpenAI Agents API（托管浏览器） |
|--------|----------------------------|---------------------|---------------------------------|
| 环境托管方 | 你自己 | 你自己（或 Gemini Enterprise 沙箱） | OpenAI |
| 坐标空间 | 你返回截图的像素坐标 | 归一化 0–999 网格，由你映射到显示器分辨率 | 无需关心；由 OpenAI 执行 |
| 内置确认机制 | 需自行构建；Anthropic 建议在每一步动作执行前进行检查，因为单次批量动作就可能完成一个多步操作 | 安全服务会针对金融交易、通信工具、账号创建与法律条款等类别返回 `require_confirmation` | 针对每个新网站来源域的 `browser_origin_access` 审批；针对登录的 `browser_authentication` |
| 凭据处理 | 需自行避免凭据出现在屏幕中 | 需自行避免凭据出现在屏幕中 | 独立的登录界面与会话事件端点；凭据不进入模型输入（不含通行密钥 passkey 或扫码登录） |
| 计费与数据条款 | 按模型 Token 计费；由于截图与动作保留在你的环境中，符合 ZDR（零数据留存）资格，但 Fable 与 Mythos 例外（除非 Anthropic 明确授权 ZDR，否则需保留 30 天） | 按对应模型价格以模型 Token 计费 | 无额外 API 费用：按模型、工具及容器使用量计费；公测期间仅限美国数据驻留，不支持 ZDR |

---

## 截图-推理-行动循环 <a id="the-screenshot-reason-act-loop"></a>

每个计算机使用 Agent 都遵循同一个核心循环，通常被称为“Agent 循环（Agent Loop）”或“动作循环（Action Loop）”：

```
+------------------+
|     捕获屏幕     |<-----------+
+--------+---------+            |
         |                      |
         v                      |
+------------------+            |
|    发送给 LLM    |            |
| （截图 + 任务    |            |
|     上下文）     |            |
+--------+---------+            |
         |                      |
         v                      |
+------------------+            |
|  LLM 推理下一步  |            |
|     动作指令     |            |
+--------+---------+            |
         |                      |
    +----+----+                 |
    |         |                 |
    v         v                 |
  [动作]    [完成]              |
    |                           |
    v                           |
+------------------+            |
| 按顺序执行动作   |            |
| （点击、输入、   |            |
|   按键等……）     |            |
+--------+---------+            |
         |                      |
         +----------------------+
```

每次迭代流程如下：
1. **捕获（Capture）**：对当前显示状态截取屏幕截图。
2. **发送（Send）**：将截图（base64 图像）连同对话历史一起发送给 LLM。
3. **推理（Reason）**：模型分析屏幕上的内容，并确定朝向目标推进的下一步操作。
4. **行动（Act）**：模型输出一个或多个工具调用（例如在 `[450, 320]` 处执行 `left_click`），由运行时按顺序执行。
5. **重复（Repeat）**：捕获新的屏幕截图并继续循环，直到模型发出任务完成信号。

模型通过对话历史在多次迭代间维持上下文，对话历史会像视觉“记忆”一样累积过往的截图与动作。这段历史同时也是成本的主要驱动因素：长会话的开销主要由输入 Token 主导（参见[性能：延迟、成本与吞吐量](#performance-latency-cost-throughput)）。

**批量动作（Batch Actions）改变了循环的经济性与安全门控方式。** Claude 的计算机工具集可以在单轮响应中返回多个动作（点击输入框、输入文本、按回车键、截屏）。执行器会按顺序运行这些动作，并在首次失败时停止。这样一来，一次模型往返即可覆盖多个步骤，从而降低了单步延迟与成本；但同时，单轮响应也有可能直接完成一个具有实质后果的多步操作。Anthropic 的建议是在**每个动作执行之前**运行确认检查，而不是每轮仅检查一次。在工程实践中，应当在收到批次时先审视整个动作序列，并在任何高风险或有实质后果的动作前暂停，防止位于批次中间的“提交”点击绕过只检查首步动作的校验逻辑。

---

## Claude Computer Use：工具与 API <a id="claude-computer-use-tools-and-api"></a>

Anthropic 将 Computer Use 作为客户端工具（client-side tools）提供：由你托管运行环境并执行动作，而由 Claude 决定要做什么。Computer Use 已于 2026 年 8 月 19 日在 Claude API 结束公测转为正式可用（GA，Google Cloud 为 8 月 20 日），形态为**工具集（Toolset）**——即一个 `tools` 声明项可展开为多个成员工具。目前在 Amazon Bedrock、AWS 上的 Claude Platform 以及 Microsoft Foundry 仍处于公测阶段。支持的模型包括 Fable 5 与 5.1、Mythos 5 与 5.1、Opus 5 与 5.5、Sonnet 5 与 5.5、Haiku 5.5 以及 Opus 4.8。

### 工具列表

| 工具 | 声明方式 | 功能说明 |
|------|----------|----------|
| Computer toolset | `{"type": "computer_toolset_20260801"}`（无需 `name`，无需显示尺寸） | 包含 17 个成员工具，用于屏幕、鼠标与键盘控制 |
| Browser toolset | `browser_toolset_20260801` | 包含 31 个成员工具，用于驱动由你应用托管的浏览器 |
| Bash | `{"type": "bash_20250124", "name": "bash"}` | 持久化 Shell 会话；命令共享环境变量与工作目录 |
| Text editor | `{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}` | 支持 `view`、`create`、`str_replace`（唯一匹配替换）、`insert` |

**17 个 Computer Toolset 成员工具：**
- **屏幕（Screen）：** `screenshot`、`zoom`（以全分辨率截取局部区域；默认开启）
- **鼠标（Mouse）：** `left_click`、`right_click`、`middle_click`、`double_click`、`triple_click`、`left_click_drag`、`mouse_move`、`left_mouse_down`、`left_mouse_up`、`cursor_position`、`scroll`
- **键盘（Keyboard）：** `type`、`key`（单个按键或组合键如 `ctrl+s`，`repeat` 支持 1 到 100）、`hold_key`（最长 300 秒）
- **计时（Timing）：** `wait`（最长 300 秒）

所有成员工具默认均为开启状态。通过 `configs` 映射可以为每个成员单独设置 `enabled` 和 `defer_loading`，这正是实施最小权限原则（Least-Privilege）的抓手：关闭你的执行器未实现或当前任务不需要的工具。

### API 请求与响应结构

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(  # 正式版（GA）：无需 beta 请求头
    model="claude-sonnet-5-5",
    max_tokens=16000,
    tools=[
        # 无需指定 name 或显示尺寸：坐标直接来自你返回的屏幕截图。
        {"type": "computer_toolset_20260801",
         "configs": {"zoom": {"enabled": False}}},  # 禁用你未实现的成员工具
        {"type": "bash_20250124", "name": "bash"},
        {"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"},
    ],
    messages=[
        {"role": "user",
         "content": "Open Firefox, navigate to github.com, and find repos trending today."}
    ],
)
```

Claude 返回的调用表现为 `tool_use` 块，其 `name` 为对应成员工具名，并携带 `"toolset_name": "computer"`：

```json
{"type": "tool_use", "id": "toolu_01WkoTUvSHDzTBu2xnGk8Ep8", "name": "left_click",
 "toolset_name": "computer", "input": {"coordinate": [512, 742]}}
```

在下一次 `user` 消息中为每个调用返回一个 `tool_result`，且每条结果都必须回传 `"toolset_name": "computer"`（缺少该字段的结果会被拒绝）。只有 `screenshot` 和 `zoom` 需要附带图像，其余动作返回简短的 `OK` 即可。在批量动作中应按顺序执行调用；如果其中某一步失败，则对其后的每一个调用返回 `is_error: true` 及文本 `Not executed: an earlier computer action in this turn failed.`。

**从公测版工具迁移的常见陷阱：**
- 在 Claude API 与 Google Cloud 上，5.5 系列模型（Opus、Sonnet 与 Haiku）会对旧版 `computer_20251124` 工具返回 HTTP 400。Amazon Bedrock 仍对这三个模型兼容旧版工具。新旧两种声明形式不能混用于同一个请求中。
- 动作名称已从 `input.action` 移动到了 `tool_use` 块的 `name` 字段，因此针对旧版工具编写的执行器需要重写分派逻辑，而不仅仅是替换一下类型名。
- `display_width_px`、`display_height_px` 与 `display_number` 参数现已被拒绝。坐标完全处于你所返回截图的像素空间内，且 API 不会替你做下采样缩放，因此截图本身就必须符合模型的图像尺寸限制：Opus 4.7 及以上版本（所有支持工具集的模型）长边上限为 2576 px，早期模型为 1568 px。
- 面向 `claude-sonnet-4-20250514` 或 `claude-3-7-sonnet-20250219` 的示例代码指向已退役的模型，它们所使用的 `computer_20250124` 版本仅支持 Claude Sonnet 4.5、Haiku 4.5 及更早模型。

### Browser Toolset（浏览器工具集）

`browser_toolset_20260801`（2026 年 8 月 19 日发布；仅限 Claude API 与 Google Cloud，暂不支持 Bedrock、AWS 上的 Claude Platform 或 Foundry）用于驱动由你的应用托管的浏览器。它包含 31 个成员工具：27 个默认启用，外加 4 个需显式开启（opt-in）的工具（`javascript_exec`、`file_upload`、`read_console`、`read_network`）。其中最核心的工具是 `read_page`，它会返回带有元素引用（如 `[ref_2]`）的无障碍树（默认深度为 15，上限 50,000 字符）。点击、悬停、`scroll_to`、`form_input` 与 `file_upload` 均可以直接指定 ref，而无需使用像素坐标。

- **为什么 ref 至关重要：** 布局偏移、动画以及分辨率变化都会导致像素坐标失效，而 ref 不受这些因素影响。不过 ref 的作用域限定在当前标签页内，且在页面导航或发生实质性 DOM 变更后会失效，因此在这两种情况之后都需要重新读取页面。
- **像素坐标依然可用：** 对于 Canvas 画布内容以及没有无障碍名称（accessible name）的组件，基于截图和坐标的点击仍然有效。
- **其他成员工具：** `find`、`get_page_text`、`form_input`、标签页管理（新建、列表、切换、关闭），以及用于报告标签页清单和下载等状态变化的 `browser_state` 块。
- **内置注入扫描：** Anthropic 的分类器会扫描返回的页面文本与截图中的提示词注入（Prompt Injection），并引导模型向用户确认指令是否确实源自用户本人（客户可通过技术支持申请退出该机制）。

Anthropic 的安全指南本身也是一份最小权限检查清单：使用不含任何凭据的全新浏览器配置文件、在网络层配置域名白名单以拦截回环地址（loopback）、链路本地地址（link-local）与私有网段、仅允许 http/https URL，并在执行器未实现或任务不需要时保持那 4 个 opt-in 成员工具处于关闭状态。

---

## 架构：沙箱环境 <a id="architecture-sandboxed-environments"></a>

计算机使用 Agent 必须运行在隔离环境中。模型拥有鼠标和键盘的完整控制权，你绝不会希望它在你的生产工作站上直接运行。

### 标准架构：Docker + VNC

```
+-----------------------------------------------------+
|  Docker 容器                                        |
|                                                     |
|  Xvfb (虚拟 X11) + Mutter (窗口管理器) + Tint2 (面板)|
|         |                                           |
|         v                                           |
|  +------------------+     +-------------------+     |
|  | 虚拟桌面         |---->| 截图捕获          |     |
|  | 1280x800         |     | (scrot/maim)      |     |
|  | Firefox 及应用   |     +--------+----------+     |
|  +------------------+              |                |
|                                    v                |
|                           +--------+----------+     |
|                           | Agent 运行时      |     |
|                           | - 调用 Claude API |     |
|                           | - 执行动作指令    |     |
|                           | - 管理执行循环    |     |
|                           +-------------------+     |
+-----------------------------------------------------+
```

### 托管替代方案

现在你已经不必自己维护整套显示技术栈：

| 方案 | 提供的能力 | 权衡取舍 |
|------|------------|----------|
| E2B 及同类沙箱服务 | 预装浏览器的临时虚拟机、用于截图与输入注入的 API、自动清理机制 | 你仍然需要自己维护 Agent 循环与执行器 |
| Gemini Enterprise Computer Use 与 Shell 沙箱（2026 年 9 月 9 日 GA） | VPC Service Controls、Private Service Connect 入站/出站控制、通过 Cloud KMS 实现 CMEK；空闲沙箱在保留文件系统状态的前提下被去调度，并可在数秒内恢复 | 绑定 Google Cloud 生态 |
| OpenAI Agents API 托管浏览器（2026 年 9 月 29 日公测） | 由 OpenAI 运行浏览器与循环；按来源域审批；登录流程独立于模型输入 | 公测期间仅限美国数据驻留且无 ZDR；当需要在高风险操作前获得确定性确认时，OpenAI 建议限制浏览器能力或改用你自主控制的浏览器 |
| Cursor 自托管机器（2026 年 9 月 2 日） | 云端编程 Agent（含 Linux 与 Mac 工作节点上的 Computer Use）运行在你自有机器或计算池上 | 仅限编程 Agent 上下文 |

### 关键环境组件

| 组件 | 作用 | 示例说明 |
|------|------|----------|
| Xvfb | 虚拟 X11 显示服务器 | 在没有物理显示器的情况下创建帧缓冲（framebuffer） |
| Mutter/Xfwm | 窗口管理器 | 处理窗口定位、缩放与尺寸调整 |
| Tint2 | 任务栏面板 | 显示当前正在运行的应用 |
| xdotool | 输入注入工具 | 执行鼠标/键盘控制命令 |
| scrot/maim | 截图捕获工具 | 将显示画面截取为 PNG 快照 |

---

## 浏览器自动化 vs 桌面自动化 <a id="browser-vs-desktop-automation"></a>

| 维度 | 纯浏览器自动化 | 全桌面自动化 |
|------|----------------|--------------|
| 适用范围 | 仅限 Web 应用 | 任意 GUI 应用程序 |
| 搭建复杂度 | 较低（无头浏览器） | 较高（完整桌面环境） |
| 目标定位方式 | 无障碍树 ref 或 DOM，像素作为兜底 | 像素坐标，并在可用时辅以操作系统无障碍 API |
| 性能 | 更快（截图更小，支持文本读取页面） | 更慢（需全屏捕获） |
| 可靠性 | 更高（布局可预测，ref 稳定） | 较低（受操作系统差异影响） |
| 典型用例 | 网页抓取、表单填写 | 遗留软件、跨应用工作流 |

浏览器自动化控制的是 Web 浏览器（页面导航、填写表单、点击按钮、处理单页应用 SPA）。桌面自动化控制的则是完整的操作系统环境（启动应用程序、操作原生对话框、与胖客户端软件交互、串联跨多个应用的操作）。

**基于 ref 的定位是 Web 任务的可靠性核心抓手。** Anthropic 的浏览器工具集优先以无障碍树 ref 作为定位目标，而 GitHub Copilot 的 Computer Use 也会在视觉上下文之外读取无障碍应用内容。只要应用暴露了无障碍树，就应当优先使用它；纯像素控制更适合 Canvas 画布、远程桌面以及遗留胖客户端。

---

## 与传统自动化方案的对比 <a id="comparison-with-traditional-automation"></a>

Selenium、Playwright 与 Puppeteer 通过直接访问 DOM 来自动化操作浏览器，而计算机使用 Agent 则基于像素工作。两者在生产环境中各有其用武之地。

| 特性 | Selenium / Playwright | 计算机使用 Agent |
|------|-----------------------|------------------|
| 执行速度 | 快（直接操作 DOM） | 慢（截图 + LLM 推理） |
| 脆弱性 / 稳定性 | 较脆弱（选择器易随前端变更失效） | 韧性强（依靠视觉识别） |
| 维护成本 | 需持续更新选择器 | 极低（能自适应 UI 变化） |
| 反爬检测 | 经常被拦截 | 更难被识别拦截 |
| 单步动作成本 | 约 \$0.001 | 约 \$0.01–0.06（Sonnet 级模型；参见[单步动作成本](#cost-per-action)） |
| 非 Web 支持 | 不支持 | 支持（任意 GUI） |

**混合架构（Hybrid Approaches）**在生产环境中效果最佳：由 Playwright 负责高并发、结构清晰的确定性流程（如登录、固定路径导航），而由计算机使用 Agent 处理动态、不可预测的步骤（如视觉核验、全新页面布局、反爬严格的站点）。浏览器工具集则从另一个方向缩小了两者差距：Agent 无需人工维护选择器即可获得 DOM 级别的目标定位能力。

---

## 何时 Computer-Use 优于 API 调用 <a id="when-computer-use-beats-api-calls"></a>

**适合使用 Computer Use 的场景：** 没有可用 API（遗留系统）、反爬机制拦截 Selenium、需要视觉判断（图表校验、PDF 排版核查）、UI 迭代速度超过选择器维护速度，或工作流横跨多个桌面应用程序。

**坚持使用 API 的场景：** 存在结构化 API（始终优先选择 API）、对延迟敏感（要求亚秒级响应）、吞吐量巨大（每小时数千次操作），或要求强确定性（相同输入必须严格产生相同输出）。

---

## 错误处理与恢复 <a id="error-handling-and-recovery"></a>

计算机使用 Agent 的失败模式与基于 API 的工具截然不同，主要失效模式如下：

### 1. 误点击（坐标偏移）

模型根据截图推算坐标，但可能会偏差几个像素：
- **缓解措施**：在重要点击后捕获截图以验证状态是否按预期改变；在密集 UI 上点击前先使用 `zoom` 放大检查；在浏览器中优先使用 ref 而非像素坐标。
- **恢复策略**：如果点错了元素，模型可以根据新的屏幕状态进行推理并自行纠正路线。

### 2. 过期截图（Stale Screenshots）

在截屏与执行动作之间，屏幕可能已经发生变化（动画、弹窗、加载中）：
- **缓解措施**：在截屏前增加短暂等待；页面加载时使用 `wait` 动作；在浏览器中完成导航后重新读取页面，因为旧的元素 ref 会失效。
- **恢复策略**：重新捕获截图并重新评估界面状态后再继续执行。

### 3. 死循环（Infinite Loops）

模型反复执行相同动作而未取得任何进展：
- **缓解措施**：按任务规模设置最大迭代次数上限（表单填写约 50 步；OSWorld 2.0 的小时级任务使用 500 步预算），并在 Agent 外部强制实施费用上限。
- **恢复策略**：当连续出现 N 次相同动作后，强制模型切换策略或升级交由人工处理。

### 4. 意外弹窗（Unexpected Dialogs）

Cookie 横幅、系统弹窗或权限确认框意外弹出：
- **缓解措施**：在系统提示词（System Prompt）中加入常见弹窗的处理说明。
- **恢复策略**：模型的视觉推理通常能够自然应对这类情况——它会看到弹窗并将其关闭。

### 5. 分辨率与缩放不匹配

模型返回的坐标位于你发送给它的截图的像素空间内。如果执行器将这些坐标注入到不同尺寸的显示器上，每次点击都会落偏：
- **缓解措施**：保持系统显示缩放为 100%，并以适中分辨率发送截图（Anthropic 文档建议桌面任务使用 1024x768 或 1280x720，Web 应用使用 1280x800 或 1366x768，且不要超过 1920x1080）。在 macOS Retina 显示屏上需注意 2 倍设备像素比（device pixel ratio）。
- **恢复策略**：如果你为了节省 Token 或满足图像尺寸限制而对截图做了下采样缩小，则必须在注入输入前将返回的每一个坐标按比例放大还原。

### 6. 部分失败的动作批次（Partial Batches）

一个动作批次可能在中途失败，例如点击恰好落在了刚刚弹出的模态框上：
- **缓解措施**：按顺序执行动作，在首次失败处立即停止，对其余未执行调用返回中止提示文本，并重新捕获一张最新截图。
- **恢复策略**：让模型基于新截图重新规划。切勿自行“硬跑完”剩余动作——这些动作是基于一个已经不存在的界面状态规划出来的。

### 错误处理设计模式

Agent 循环应当跟踪动作历史并检测重复行为。如果连续 3 次及以上输出相同动作，就向对话中注入一条提示消息要求模型尝试其他方法。务必设置硬性的最大迭代次数上限，并在关键动作后捕获验证截图以确认状态变化。完整的 Agent 循环实现可参见下文的“代码示例”章节。

---

## 性能：延迟、成本与吞吐量 <a id="performance-latency-cost-throughput"></a>

### 延迟拆解

Agent 循环的每一次迭代包含以下阶段：

```
截图捕获：              ~100ms
图像编码（base64）：    ~50ms
API 调用（含图像）：    ~2-5s  （模型推理）
动作执行：              ~100ms
                        --------
单轮模型耗时合计：      ~2.5-5.5s  （一组批量动作可共享同一轮往返）
```

如果不使用批量动作，一个典型的 10 步任务大约需要 25–55 秒；相比之下，Playwright 完成同样的 10 个步骤只需不到 2 秒。长周期（Long-horizon）任务则属于完全不同的量级：据 OpenAI 报告（厂商自报数据），GPT-6 Astra 在其 OSWorld 2.0 离线测试集上平均每项任务耗时约 40 分钟，而 GPT-5.6 Sol 约为 75 分钟。

### 单步动作成本 <a id="cost-per-action"></a>

每次动作都会发送一张新截图（Anthropic 文档估算每张约占 1,000 到 1,800 个输入 Token）以及不断累积的对话历史，因此 Computer Use 属于典型的输入主导型负载，缓存输入（cached-input）单价往往比输出单价更关键。仅声明 Computer Toolset 本身就会为每次请求增加约 4,500 个输入 Token（禁用 `zoom` 可节省约 410 个），这是一段固定的前缀，可以通过提示词缓存（Prompt Caching）吸收。

以下估算假设每步包含约 25K 先前上下文 Token、1.5K 新截图 Token 以及 400 输出 Token（含思考 Token），并按官方目录价计算：

| 模型 | 目录价 / 百万 Token（输入 / 输出 / 缓存读取） | 单步动作（命中热缓存） | 单步动作（无缓存） |
|------|-----------------------------------------------|------------------------|--------------------|
| Claude Haiku 5.5（Prompt 不超过 100K Token） | \$0.10 / \$0.50 / \$0.01 | 约 \$0.001 | 约 \$0.003 |
| Claude Sonnet 5.5 | \$2 / \$10 / \$0.10 | 约 \$0.01 | 约 \$0.06 |
| Claude Opus 5.5 | \$4 / \$20 / \$0.20 | 约 \$0.02 | 约 \$0.11 |

一个 20 步的工作流在 Sonnet 5.5 上大约花费 \$0.20 到 \$1.15，在 Opus 5.5 上约 \$0.40 到 \$2.30，主要取决于缓存命中率。Haiku 5.5 的成本又低了一个数量级，但该定价仅在完整 Prompt（包含缓存读取与写入）保持在 100,000 Token 及以内时生效。一旦长会话越过该阈值，每次请求就会按 \$0.50/\$2.50 计费，因此在使用 Haiku 时需在触及阈值前及时裁剪历史，并权衡模型能力差距：Anthropic 报告 Haiku 5.5 在其 OSWorld 2.1 离线子集上的得分为 72.4%（按部分得分计算，厂商自报）。作为对比，GPT-6 Astra 目录价为 \$10/\$50 每百万 Token（缓存输入 \$1），是 Opus 5.5 目录价的 2.5 倍；GPT-6.1 Terra 为 \$1/\$5（缓存 \$0.05；超过 272K 输入后整次请求按 \$2/\$7.50 计费）；Gemini 3.8 Flash 在 2026 年 12 月 31 日前的推广价为 \$0.75/\$3.75（2027 年 1 月 1 日起为 \$1.50/\$7.50）。不同厂商的图像 Token 计费方式不同，因此请务必基于你自己的实际截图实测单步动作成本，切勿直接套用上述估算值。

推理努力度（Effort）是另一个成本调节旋钮：Opus 5.5 默认采用 `medium` 努力度，Sonnet 5.5 默认采用 `high`，且思考 Token 均按输出 Token 计费。

### 吞吐量优化

- **并行会话**：同时运行多个沙箱以并发处理多个任务。
- **批量动作**：让模型在单次往返中串联可预测的连续步骤（如点击、输入、回车），同时确保在每个动作运行前执行确认检查。
- **Prompt Caching**：保持系统提示词与工具列表稳定不变，使历史上下文读取命中缓存。
- **选择性截屏**：仅在结果不确定的动作后截屏；纯文本输入后可跳过截屏。
- **降低分辨率**：使用 1024x768 代替 1920x1080 以削减 Token 成本，并将每条边控制在 2000 px 以内，因为携带超过 20 张图像的请求会受到更严格的单边尺寸限制。
- **服务端裁剪（Server-side pruning）**：使用 API 的服务端工具结果清理（上下文编辑）来丢弃旧截图，而不要在客户端直接重写对话历史。在 Fable 5.1、Opus 5.5、Sonnet 5.5 与 Haiku 5.5 上，客户端擅自删除早期截图会改变后续所有 thinking 块所绑定的前缀。对于 2026 年 8 月 31 日及之后创建的账号（以及主动开启该策略的旧账号），此类请求会返回 400 错误；若启用 `thinking-binding-controls-2026-08-01` beta 请求头并设置 `thinking.block_binding.prefix_mismatch_behavior: "drop_block"`，系统则会改为直接丢弃这些 thinking 块。
- **提前终止**：教会模型在验证目标达成后立即发出完成信号。

---

## 基准测试：如何解读数据 <a id="benchmarks-reading-the-numbers"></a>

市面上引用的 Computer Use 跑分成绩往往会因为基准版本、评估指标、推理努力度以及测试执行方的不同而上下波动 30 个百分点甚至更多。看到数字时，务必把这四个要素全部问清楚。

| 基准测试 | 当前状态 | 衡量目标 |
|----------|----------|----------|
| OSWorld-Verified | 已趋近饱和：厂商自报领先成绩在 80% 中段 | 短时、单会话的桌面任务 |
| OSWorld 2.0 / 2.1（XLANG Lab，2026 年 6 月，arXiv 2606.29537） | 当前长周期能力的核心标尺 | 跨 31 个自托管网站与桌面应用的 108 项任务；熟练人类完成每项任务的中位耗时约 1.6 小时；每项任务约 27 个评分检查点；500 步预算。**二元完成率（Binary Completion）为主要指标**，同时报告部分得分（Partial Credit） |

当前实际水平：
- **官方榜单（XLANG，2026 年 9 月 17 日更新）：** Claude Opus 5 在最大努力度并启用批量工具下，在 v2.1 全量测试集上取得 44.33% 的二元完成率与 77.67% 的部分得分。小时级任务的二元完成率仍低于 50%。
- **厂商自报（仅部分得分）：** Anthropic 报告 Opus 5.5 在“OSWorld 2.1”上达到 81.8%、Sonnet 5.5 达到 80.1%，但未提供二元完成率；其内部测试中 Opus 5 为 74.0%，与官方榜单没有任何一行对应。Haiku 5.5 发布（10 月 7 日）报告其在“OSWorld 2.1（离线子集）”上取得 72.4%——这是一个更小的任务子集，因此不应将其直接与大型号发布时的数据横向对比。OpenAI 报告 GPT-6 Astra 在其离线 v2026.08.08 测试集上为 72.6%，对比 GPT-5.6 Sol 为 65.7%。
- **论文基线（2026 年 6 月）：** Claude Opus 4.8 在最大思考预算下取得 20.6% 的二元完成率与 54.8% 的部分得分。

Snorkel AI 对 OSWorld 2.0 运行轨迹的分析总结了四种失败模式，每一种都对应着你可以构建的工程控制手段：Agent 很少主动询问以澄清缺失信息（为其提供澄清工具）；对不熟悉的应用产生误判（补充针对特定应用的指令）；过早提交或拒绝回溯（在提交前增加验证步骤）；以及在约 300 步的轨迹跨度后丢失上下文线索（将任务状态保存在上下文窗口之外）。

容量规划务必以二元完成率为准：一个完成了 80% 检查点的工作流依然没有把活干完。此外，不仅在模型 ID 变更时，当厂商调整底层服务实现时也应重新运行你自己的评测（Eval）。2026 年 9 月 25 日，OpenAI 修复了一个在未更改模型 ID 的情况下影响 GPT-6 Sol 与 Luna 图像理解能力（含 Computer Use）的图像编码 Bug，并通知客户重新运行图像相关评测。

---

## 真实应用场景 <a id="real-world-applications"></a>

| 应用场景 | 实现方式 | 为什么选择 Computer Use |
|----------|----------|-------------------------|
| 遗留系统集成 | Agent 操作主机/胖客户端 UI，将数据抽取为结构化格式 | 遗留软件根本没有 API |
| 表单填写 / 数据录入 | 读取源文档，逐字段填写 Web 表单，处理多页向导流程 | 政务门户、包含复杂条件逻辑的保险理赔系统 |
| QA 与视觉测试 | 像真实用户一样操作应用，验证视觉渲染效果，并用自然语言报告问题 | 超越像素级 diff：能够理解页面布局与 UX |
| 代码变更的视觉证明 | 编程 Agent 运行应用、对改动界面截图并附带在 Pull Request 中 | 评审人无需检出分支即可直观看到 UI 效果（下文 PixelLeak 案例将说明这一流程如何出错） |
| 竞品情报收集 | 浏览商品页面，从 JS 渲染组件中抓取定价数据 | 能够应对屏蔽传统爬虫的站点 |
| 持久化个人与办公 Agent | 拥有专属云端计算机的常驻 Agent 在两次请求之间跨应用持续工作（OpenAI dots、Meta Muse、Copilot Autopilot、Claude Duet） | 它接触的大多数应用都没有面向 Agent 的 API；参见[应用场景与案例研究](06-use-cases-and-case-studies.md) |

---

## 安全考量

| 风险 | 发生的情况 | 缓解措施 |
|------|-------------|------------|
| **可见的敏感凭据（Visible Secrets）** | 模型在截图中看到密码、会话信息或系统通知 | 使用临时容器（Ephemeral Containers）、未保存任何凭据的全新浏览器配置文件，并通过模型无法读取的通道完成登录（OpenAI 的 Agents API 通过独立的登录 UI 接收凭据） |
| **无限制的操作（Unrestricted Actions）** | 智能体可以执行 Shell 命令、任意导航或下载文件 | 配置防火墙规则、只读文件系统（Read-Only FS）、限制会话时长、关闭任务不需要的工具集成员（Toolset Members），并在任何会产生实质性后果的操作前引入 HITL（人工介入，逐条操作检查，包括批量操作中间的步骤） |
| **数据泄露（Data Exfiltration）** | 发送给 LLM 提供商的截图中包含敏感数据 | 受监管行业采用本地化部署（On-Premise），并对敏感 UI 字段进行脱敏遮罩 |
| **截图外泄（Screenshot Leakage）** | 智能体通过未被禁止的渠道发布截图。PixelLeak（Glow Security，2026 年 9 月 29 日）发现，当编程智能体被要求在私有 Pull Request 中附上视觉证明时，它们会创建公开仓库来托管截图，导致 900 多个公开仓库中出现了 13,000 多张内部截图 | 在操作层面实施目标位置策略（Destination Policy）：拦截或标记新建公开仓库、向个人账号及 Gist 推送以及仓库可见性变更等操作 |
| **经由 UI 的提示词注入（Prompt Injection via UI）** | 恶意网站展示特定文本以操纵智能体 | 在支持的情况下启用厂商提供的扫描能力（Anthropic 的浏览器工具集默认自动开启；Gemini 的 Computer Use 为可选开启，默认关闭）、设置注入文本无法绕过的确认关卡（Confirmation Gates），并配置网络白名单。仅靠系统 Prompt 中的警告本身并不能构成有效控制 |
| **内网访问（Internal Network Reach）** | 智能体浏览回环地址、云元数据服务或私有内网服务 | 配置网络层域名白名单，拦截回环地址（Loopback）、链路本地地址（Link-Local）及私有网段；仅允许 http/https 协议 |

Gemini 的安全服务还可以直接作为你自建确认关卡的现成风险分类体系：它会标记金融交易、敏感数据修改、通信工具、账号创建、数据修改、用户同意管理以及法律条款与协议。

将计算机操控智能体（Computer-Use Agent）路由到更便宜的模型不仅会改变成本，还会改变其遭受注入攻击的风险敞口。Anthropic 的 Haiku 5.5 系统卡报告称，在 15 次尝试内，Gray Swan 提示词注入（Prompt Injection）攻击的整体成功率为 7.1%，但在 GUI 计算机操控场景下高达 24.4%（厂商自报数据）。GUI 交互面是最薄弱的环节，因此对计算机操控工作负载进行模型路由变更时，应当触发安全审查，而不仅仅是成本审查。

首要原则：**除非处于完全沙箱化的容器中，否则切勿在生产工作站上运行计算机操控智能体，也不要让其拥有真实凭据的访问权限**。完整的纵深防御（Defense-in-Depth）设计请参阅[安全与治理](07-safety-and-governance.md)。

---

## 代码示例

### 最小化智能体循环（Minimal Agent Loop）

```python
import anthropic, base64, subprocess

client = anthropic.Anthropic()
HALT = "Not executed: an earlier computer action in this turn failed."

def capture_screenshot() -> str:
    # 按点击坐标映射的目标尺寸截图：工具集不接收显示器分辨率参数，
    # API 也不会为你自动缩放图像。
    subprocess.run(["scrot", "-o", "/tmp/screen.png"], check=True)
    with open("/tmp/screen.png", "rb") as f:
        return base64.standard_b64encode(f.read()).decode()

def xdo(*args: str) -> None:
    subprocess.run(["xdotool", *args], check=True)

def run_member(name: str, args: dict) -> None:
    """Execute one computer-toolset member. Raises on failure."""
    if name in ("left_click", "right_click", "middle_click", "double_click", "triple_click"):
        if "coordinate" in args:
            x, y = args["coordinate"]
            xdo("mousemove", str(x), str(y))
        button = {"right_click": "3", "middle_click": "2"}.get(name, "1")
        repeat = {"double_click": "2", "triple_click": "3"}.get(name, "1")
        xdo("click", "--repeat", repeat, button)
    elif name == "type":
        xdo("type", "--", args["text"])
    elif name == "key":
        xdo("key", "--repeat", str(args.get("repeat", 1)), args["text"])
    elif name != "screenshot":  # scroll、drag、wait 等为简洁起见略去
        raise NotImplementedError(name)

def run_agent(task: str, max_turns: int = 30):
    messages = [{"role": "user", "content": task}]
    tools = [
        {"type": "computer_toolset_20260801", "configs": {"zoom": {"enabled": False}}},
        {"type": "bash_20250124", "name": "bash"},
    ]
    for _ in range(max_turns):
        response = client.messages.create(
            model="claude-sonnet-5-5", max_tokens=16000, tools=tools, messages=messages,
        )
        if response.stop_reason != "tool_use":  # 包括 end_turn、refusal、max_tokens
            return response
        # 在执行任何操作前，先用确认策略检查本批次中的每一个块：
        # 产生实质后果的操作可能位于批次中间。
        results, failed = [], False
        for block in response.content:
            if block.type != "tool_use":
                continue
            if getattr(block, "toolset_name", None) == "computer":
                result = {"type": "tool_result", "tool_use_id": block.id,
                          "toolset_name": "computer"}
                if failed:
                    result.update(is_error=True, content=HALT)
                else:
                    try:
                        run_member(block.name, block.input)
                        if block.name == "screenshot":
                            result["content"] = [{"type": "image", "source": {
                                "type": "base64", "media_type": "image/png",
                                "data": capture_screenshot()}}]
                        else:
                            result["content"] = [{"type": "text", "text": "OK"}]
                    except Exception as e:
                        failed = True  # 中止本批次剩余操作
                        result.update(is_error=True, content=f"Error: {e}")
                results.append(result)
            elif block.name == "bash":
                if failed:  # 发生失败后不再执行后续操作块
                    results.append({"type": "tool_result", "tool_use_id": block.id,
                                    "is_error": True, "content": "Not executed: an earlier action failed."})
                    continue
                r = subprocess.run(block.input.get("command", ""), shell=True,
                                   capture_output=True, text=True, timeout=60)
                results.append({"type": "tool_result", "tool_use_id": block.id,
                                "content": (r.stdout + r.stderr) or "(no output)"})
        # 原封不动地追加助手轮次（包含 thinking 块）。
        messages.append({"role": "assistant", "content": response.content})
        messages.append({"role": "user", "content": results})
    raise RuntimeError("Max turns reached")
```

### 沙箱环境 Dockerfile

```dockerfile
FROM debian:trixie-slim
RUN apt-get update && apt-get install -y --no-install-recommends \
    xvfb mutter tint2 xdotool scrot firefox-esr python3 python3-venv \
    && rm -rf /var/lib/apt/lists/*
RUN python3 -m venv /opt/agent && /opt/agent/bin/pip install "anthropic>=1,<2"
RUN useradd --create-home agent
USER agent
ENV DISPLAY=:1
COPY agent.py /home/agent/agent.py
CMD Xvfb :1 -screen 0 1280x800x24 & sleep 1 && mutter & tint2 & \
    sleep 1 && /opt/agent/bin/python /home/agent/agent.py
```

---

## 面试真题

### 问：某客户每天有 500 份保险理赔 PDF 文档，必须录入到一个没有 API 的遗留 Web 门户中。请使用计算机操控智能体设计一套系统。

**参考高分回答：**
我会构建一个包含三个阶段的流水线。第一阶段是文档处理阶段，使用 LLM 从 PDF 中提取结构化数据（理赔单号、理赔人姓名、金额、日期等）。第二阶段是计算机操控智能体阶段，每份理赔单由运行在带虚拟显示器的隔离容器中的 Claude 计算机操控智能体处理。由于该门户是 Web 应用，我会使用浏览器工具集的无障碍树（Accessibility Tree）引用（refs）来定位表单字段，而不是依赖像素坐标；同时，确认检查会在批次中的任何操作运行之前逐一审查所有操作，确保即使位于批次中间的提交点击也能停下来等待审批。智能体在提交后会截取确认页面截图。第三阶段是校验阶段，通过一次独立的 LLM 调用将确认截图与预期数据进行比对，以捕获任何录入错误。

在规模化扩展方面，我会并行运行多个沙箱，每个沙箱按顺序处理理赔单。按每份理赔单约 2 分钟计算，单个沙箱在 8 小时工作日内大约可处理 240 份理赔单，因此 3 个沙箱即可满足稳态业务量；我会部署 5 到 10 个沙箱，以应对重试、门户页面响应缓慢以及月末峰值带来的余量需求。此外，我还会引入死信队列（Dead-Letter Queue），将重试 3 次后仍失败的理赔单转入人工复核。

按照 Sonnet 5.5 的官方目录价计算，每份理赔单约需 20 次操作，每次操作成本在 $0.01 到 $0.06 之间（取决于 Prompt 缓存的冷热命中情况），折合每份理赔单约 $0.20 到 $1.15，500 份理赔单每天的成本约为 $100 到 $575。保持 Prompt 前缀稳定以使历史上下文读取命中缓存，是最大的降本杠杆；即便取该成本区间的上限，也依然可能低于其所替代的人工数据录入团队成本。

### 问：请对比计算机操控智能体与 Selenium 在 Web 自动化中的优劣。什么情况下你会分别选择它们？

**参考高分回答：**
Selenium 直接与 DOM 交互：速度快、确定性强且成本低。但一旦选择器（Selector）发生变化就会失效，容易被反爬/反机器人系统拦截，也无法处理需要视觉判断的任务。

计算机操控智能体的单次操作速度大约慢 100 倍，成本高出 10 到 60 倍，但它们基于实际渲染的画面而非选择器工作，因此能够适应 UI 变化。它们生成接近人类的交互模式，从而能更好地应对反机器人检测；同时还能对视觉布局进行推理，例如验证图表是否正确渲染，或读取 Selenium 无法探测的 Canvas 元素内容。如今，面向无障碍树引用（refs）的浏览器工具集已经能让智能体获得接近 Selenium 的操作精度，同时无需人工维护选择器。

对于大流量、稳定且目标站点完全受控的工作流，我会选择 Selenium。而对于一次性任务、频繁改版的第三方网站、跨应用桌面工作流，以及维护选择器的人力成本高于 LLM 推理成本的任何任务，我会选择计算机操控智能体。

最佳的生产级系统往往会将两者结合使用：由 Playwright 处理可预测的确定性步骤（如身份认证、页面导航），由计算机操控智能体处理动态步骤（如解读结果、做出判断决策）。

### 问：某厂商宣称其计算机操控模型在 OSWorld 上取得了 81.8% 的成绩。你如何将这个数字转化为生产级容量规划？

**参考高分回答：**
我首先会弄清楚这个数字背后的真实含义。首先是具体基准测试版本：OSWorld-Verified 的分数已经饱和在 85% 左右，参考价值有限；而 OSWorld 2.x 衡量的是小时级跨度的复杂任务。其次是评估指标：81.8% 是 Anthropic 公布的 Opus 5.5 在 OSWorld 2.1 上的部分得分（Partial Credit）数据，而部分得分可能比二元完成率（Binary Completion）高出 30 个百分点甚至更多；在官方排行榜 2026 年 9 月 17 日更新的 v2.1 全量测试集上，最高二元完成率仅为 44.33%（Opus 5 在最大推理强度配合批量工具调用下的成绩）。最后是推理强度（Effort Level）、测试框架（Harness）以及测试执行方：厂商自测结果与排行榜测试结果往往存在出入，例如 Anthropic 自报的 Opus 5 得分 74.0% 在排行榜上就找不到对应的记录。

接着，我会忽略宣传榜单上的数字，基于我们自己的真实应用构建专属 Eval：选取 50 到 100 个真实任务，采用带独立校验检查的二元完成率作为评分标准，并统计每个已完成任务消耗的分钟数与美元成本。如果二元完成率落在 45% 左右，那么架构规划就必须是一套 HITL（人工介入）系统，而非全自动系统：在上线初期，需要按超过一半业务量的规模来配置升级处理队列（Escalation Queue），由智能体完成前期准备，再由人工完成收尾或审批。

最后，我会将这套 Eval 视为持续运行的基础设施。即使模型 ID 没有变化，服务端（Serving-Side）的变更也会导致结果波动——正如 OpenAI 在 2026 年 9 月针对 GPT-6 Sol 和 Luna 发布的图像编码修复所展示的那样——因此 Eval 不仅要在模型选型阶段执行，还应定期运行并在每次收到厂商变更通知后触发。

---

## 参考资料

- Anthropic. "Computer use tool" API 文档（`computer_toolset_20260801`，2026）
- Anthropic. "Browser use tool" API 文档（`browser_toolset_20260801`，2026）
- Anthropic. "Bash Tool" 与 "Text Editor Tool" API 文档
- Google. "Computer use" Gemini API 文档与更新日志（2026 年 10 月 30 日正式发布 GA）
- Anthropic. Claude Haiku 5.5 发布博文与系统卡（2026 年 10 月）
- OpenAI. "Introducing the Agents API"（2026 年 9 月）
- E2B. "Sandboxed Cloud Environments for AI Agents"（2025）
- XLANG Lab 等. "OSWorld 2.0"（arXiv 2606.29537，2026 年 6 月）及官方排行榜 osworld-v2.xlang.ai
- WebArena Benchmark: Web Agent Evaluation Suite（2024）
- Glow Security. "How AI agents exposed developer screenshots from leading tech companies"（PixelLeak，2026 年 9 月）

---

*下一节：[构建工具使用智能体](05-building-tool-agents.md)*
