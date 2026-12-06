# 构建工具使用 Agent（Tool-Use Agents）

本章介绍工具使用 Agent（Tool-Use Agents）的工程实践：设计能让 LLM 可靠调用的工具模式（Tool Schema）、构建托管这些工具的 MCP 服务器、将工具编排进工作流，以及对整套系统进行测试。正是这些工程模式，拉开了演示原型（Demo）与生产级部署之间的差距。

## 目录

- [为 LLM 设计工具模式](#designing-tool-schemas-for-llms)
- [创建 MCP 服务器](#mcp-server-creation)
- [工具注册与发现](#tool-registration-and-discovery)
- [输入校验与输出格式化](#input-validation-and-output-formatting)
- [工具组合：链式调用工具](#tool-composition-chaining-tools)
- [构建自定义 Agent 技能](#building-custom-agent-skills)
- [创建函数调用端点](#creating-function-calling-endpoints)
- [测试工具使用 Agent](#testing-tool-use-agents)
- [工具使用的可观测性](#observability-for-tool-use)
- [常见错误与反模式](#common-mistakes-and-anti-patterns)
- [工具版本控制与向后兼容性](#tool-versioning-and-backwards-compatibility)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 为 LLM 设计工具模式 <a id="designing-tool-schemas-for-llms"></a>

工具模式（Tool Schema）是 LLM 与系统之间的契约。设计良好的模式能减少参数幻觉、防止误用，并提升模型选择工具的可靠性。

### 优质工具定义的剖析

```json
{
  "name": "search_customers",
  "description": "Search for customers by name, email, or account ID. Returns up to 10 matching customer records. Use this when the user asks about a specific customer. Do NOT use this for aggregate queries like 'how many customers do we have'.",
  "input_schema": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "Search term: customer name, email address, or account ID (e.g., 'john@acme.com' or 'ACC-12345')"
      },
      "limit": {
        "type": "integer",
        "description": "Max results to return (1-10). Default: 5",
        "default": 5,
        "minimum": 1,
        "maximum": 10
      }
    },
    "required": ["query"]
  }
}
```

### 模式设计原则

**1. 精准命名**：采用 `动宾结构（verb_noun）` 命名格式。例如使用 `search_customers`，而不是 `search` 或 `customer_tool`。

**2. 说明何时不应使用**：模型需要反例引导。说明“不要用于聚合查询（Do NOT use for aggregate queries）”，比只罗列合法用途更能有效防止误用。

**3. 提供参数示例**：在描述字符串中包含示例值。模型会利用这些示例来校准其输出格式。

**4. 约束取值范围**：使用 `minimum`、`maximum`、`enum` 和 `pattern` 来说明并约束合法参数。在工具处理函数（handler）中也必须保留相同的检查：严格模式（strict mode）并不会强制校验所有关键字（见规则 6）。

**5. 保持工具原子性**：一个工具只做一件事。避免设计一个集创建、读取、更新、删除于一体的 `manage_customer` 工具，而应将其拆分为四个独立工具。

**6. 启用 `strict: true`**：Anthropic 的严格模式（Strict Mode）可保证工具输入符合模式定义。在生产环境中应启用该模式，并为每个对象设置 `additionalProperties: false` 和 `required` 列表。但它不涵盖数值约束（`minimum`、`maximum`、`multipleOf`）、字符串长度或递归模式；Python 和 TypeScript SDK 的模式辅助工具会在发送请求前剥离这些约束并在客户端侧进行校验，这也是为什么必须在处理函数端再做一次校验的又一原因。

**7. 不要通过强制工具调用来获取 JSON**：在 Claude Fable 5.1、Mythos 5.1、Opus 5.5 和 Sonnet 5.5 上，`any` 或 `tool` 类型的 `tool_choice` 会返回 HTTP 400（`auto` 和 `none` 仍然可用）。应改用 `auto` 配合在 Prompt 中明确指定工具名称以及 `strict: true` 来保证参数符合模式，并在之后检查模型是否确实发起了调用。如果强制调用最初只是为了提取结构化数据，请改用结构化输出（Structured Outputs，即 `output_config.format`）。强制工具调用如今已是过时做法，主流框架也已跟进：`langchain-anthropic` 现在会在这些模型上将 `with_structured_output` 路由到 JSON-schema 输出（1.7.3 版本支持 Fable 和 Opus 5.5，1.7.5 版本支持 Sonnet 5.5）。

```
良好的工具设计：                     糟糕的工具设计：

+-------------------+                +-------------------+
| search_customers  |                | customer_tool     |
| - query (string)  |                | - action (string) |
| - limit (int 1-10)|                | - data (object)   |
+-------------------+                | - options (any)   |
| create_customer   |                +-------------------+
| - name (string)   |                "action" 取值可以是
| - email (string)  |                "search"、"create"、
+-------------------+                "update"、"delete"
| update_customer   |                => 模型容易混淆，
| - id (string)     |                   模式过于宽松，
| - fields (object) |                   难以进行校验
+-------------------+
```

---

## 创建 MCP 服务器 <a id="mcp-server-creation"></a>

MCP 服务器是一个独立进程，用于向任何兼容 MCP 的客户端（Claude、GPT、基于 Llama 的 Agent）暴露工具、资源和提示词。你只需编写一次服务器，任何 LLM 都能使用它。

当前的规范修订版为 **2026-07-28**，它将核心协议改为了无状态（stateless）：没有 `initialize` 握手，也没有协议级别的会话 ID，因此远程服务器可以直接部署在普通负载均衡器之后。下一修订版计划于 2027 年 3 月 30 日发布（SEP-3398，尚待最终确认），此后版本将遵循每年 3 月和 9 月的发布节奏。基于早期 2025-11-25 有状态修订版的客户端仍然很常见，因此需要为漫长的双版本共存期做好规划（迁移详情参见[工具使用与 MCP](../07-agentic-systems/03-tool-use-and-mcp.md)）。

### MCP 架构

```
+-------------------+           JSON-RPC            +-------------------+
|                   |  ==========================>  |                   |
|    MCP 客户端     |                               |    MCP 服务器     |
|     (AI 应用)     |  <==========================  |   (你的服务代码)  |
|                   |                               |                   |
|  - Claude Code    |  传输层 (Transport):          |  暴露能力:        |
|  - 自定义 Agent   |  - stdio (本地)               |  - Tools (工具)   |
|  - IDE 插件       |  - Streamable HTTP (远程)     |  - Resources(资源)|
|                   |                               |  - Prompts(提示词)|
+-------------------+                               +-------------------+
```

### TypeScript MCP 服务器（SDK v2）

```typescript
import { McpServer } from "@modelcontextprotocol/server";
import { StdioServerTransport } from "@modelcontextprotocol/server/stdio";
import * as z from "zod/v4";

const server = new McpServer({ name: "customer-service", version: "1.0.0" });

server.registerTool(
  "search_customers",
  {
    description: "Search customers by name, email, or ID. Returns up to 10 matches.",
    inputSchema: z.object({
      query: z.string().describe("Search term: name, email, or account ID"),
      limit: z.number().min(1).max(10).default(5).describe("Max results"),
    }),
  },
  async ({ query, limit }) => ({
    content: [{ type: "text",
      text: JSON.stringify(await db.customers.search(query, limit), null, 2) }],
  })
);

await server.connect(new StdioServerTransport());
```

v2 版本的 TypeScript SDK 拆分为 `@modelcontextprotocol/server`、`@modelcontextprotocol/client` 和 `@modelcontextprotocol/core`。v1 包（`@modelcontextprotocol/sdk`）已进入维护模式（仅提供安全修复和关键缺陷修复），但在安装量上仍占主导地位（2026 年 10 月 npm 下载量约为 2.46 亿次，而 v2 的 `core` 约为 6200 万次、`server` 约为 4900 万次、`client` 约为 3300 万次），因此你需要做好同时阅读两种代码风格的准备。

### Python MCP 服务器（SDK v2，MCPServer）

```python
import json
from mcp.server import MCPServer  # v2 将 FastMCP 重命名为 MCPServer；如需停留在 v1 请固定 mcp<2

mcp = MCPServer("customer-service")

@mcp.tool()
async def search_customers(query: str, limit: int = 5) -> str:
    """Search customers by name, email, or ID. Returns up to 10 matches.
    Args:
        query: Search term - customer name, email, or account ID
        limit: Max results to return (1-10, default 5)
    """
    return json.dumps(await db.customers.search(query, limit), indent=2)

if __name__ == "__main__":
    mcp.run()  # 默认使用 stdio；远程部署可使用 mcp.run(transport="streamable-http")
```

自 MCP Python SDK 2.0.0（2026 年 7 月 28 日）起，`pip install mcp` 默认安装 2.x 版本线，旧教程中导入 `mcp.server.fastmcp` 的代码在全新安装环境下会直接报错。两个语言的 SDK 遵循相同的模式：创建服务器、用强类型模式注册工具、连接传输层。TypeScript SDK 使用 Zod 进行校验；Python 则使用类型注解（type hints）和文档字符串（docstrings）。

### 部署模式

| 模式 | 传输方式 | 适用场景 |
|------|----------|----------|
| 本地（stdio） | stdin/stdout 管道 | 桌面端工具、IDE 插件 |
| 远程（Streamable HTTP） | 向单一端点发送 HTTP POST；响应为 JSON 或流 | 云服务、共享服务器 |
| 混合模式 | 两者兼顾 | 本地开发、远程部署 |

远程服务器本质上是一个网络服务，也会像普通网络服务一样遭受攻击。2026 年 8 月 15 日至 10 月 1 日期间，GitHub 安全公告数据库（GitHub Advisory Database）共发布了 73 条标题包含 MCP 的安全公告（其中 9 条为严重级别），高居榜首的是流行服务器 `mcp-atlassian` 的 25 条公告——其 HTTP Token 校验器会放行任何非空字符串（CVE-2026-77244，已在 0.22.0 版本修复）。务必向签发方（issuer）验证 Token，而不是仅检查其是否存在；本地 HTTP 服务器应绑定到回环地址（loopback）并开启 DNS 重绑定保护（DNS-rebinding protection）；同时将文件上传或附件类工具视为潜在的数据渗漏（exfiltration）通道。

官方 SDK 本身也在攻击面之内。2026 年 9 月下旬，两个官方 SDK 均发布了关于 OAuth 混淆攻击（OAuth mix-up）的安全公告（TypeScript 为 CVE-2026-104850，Python 为 GHSA-qx49-fqc8-xw99，CVSS 评分 7.5）：恶意 MCP 服务器可以指定自己的授权服务器，从而骗取客户端存储的刷新令牌（refresh tokens）和客户端密钥（client secrets）。修复该漏洞的最低版本要求为 TypeScript 1.31.0 或 2.2.0，以及 Python 1.30.0 或 2.2.0；但仅仅升级版本并不完整：机器对机器（machine-to-machine）凭据提供方还必须配置预期的签发方（expected issuer），且在升级前保存的凭据在被标记或清除之前依然处于暴露状态。任何多服务器客户端都应遵循以下设计原则：将每个凭据绑定到其签发方，绝不允许服务器决定密钥的去向。

10 月份又新增了两项 TypeScript 安全公告，同样不是升级版本就能高枕无忧。在 CVE-2026-111770（CVSS 7.7）中，跨客户端共享服务器或传输层会导致一个客户端的响应泄漏给另一个客户端。该漏洞影响 `@modelcontextprotocol/server` 2.0.0 至 2.2.x 版本，并在 2.3.0 中修复，但修复需要修改代码：必须为每个请求或会话创建一个独立的服务器和传输实例。模块级单例（module-level singleton）虽然写起来方便，却正是漏洞根源（前文示例中的 stdio 服务器只服务单个客户端，因此不受此问题影响）。CVE-2026-111771 允许接收为其他服务签发的 Token，已在 `sdk` 1.32.0 和 `server` 2.3.0 中修复，但受众检查（audience check）默认关闭，需要显式开启（`expectedResource`），因此务必配置该选项。对任何 SDK 而言，经验教训都是：不仅要看版本号升级，更要通读安全公告，因为安全行为往往需要手动开启对应配置。

近期版本还收紧了服务器的默认配置，生产环境应保留这些默认限制而非随意放宽：TypeScript 2.1.0 及以上版本与最新的 Python 版本都将请求体上限限制为 4 MiB；Python 1.30.0 和 2.2.0 会将空闲超过 30 分钟的旧版有状态会话关闭，且每台服务器最多保留 10,000 个会话。

---

## 工具注册与发现 <a id="tool-registration-and-discovery"></a>

在生产环境中，Agent 需要动态发现（Dynamic Discovery）可用工具，而不是将工具硬编码进去。

### 静态注册

在配置文件（例如 `claude_desktop_config.json`）中声明 MCP 服务器。每条配置将服务器名称映射到启动命令、参数以及可选的环境变量。这种方式简单但缺乏灵活性：无论是否相关，所有服务器都会在启动时加载。

### 动态发现（工具搜索）

Anthropic 的工具搜索（Tool Search，2025）解决了模式过载（schema overload）问题。你无需将 200 个工具模式全部塞入上下文（这会削弱模型推理能力），而是将大多数工具标记为 `defer_loading: true`，并提供一个搜索工具（`tool_search_tool_regex_20251119` 或 `tool_search_tool_bm25_20251119`）；模型通过搜索仅获取 3-5 个最相关的工具模式。被发现的模式会追加到请求末尾而非替换原有内容，因此提示词缓存（Prompt Cache）得以保留。至少有一个工具（即搜索工具本身）必须保持非延迟加载状态。

### 在不丢失缓存的情况下于会话中变更工具

编辑顶层 `tools` 数组会改变 Prompt 的前缀，导致整个缓存失效，这在长周期的 Agent 会话中代价高昂。Anthropic 的 `inline-tools-2026-09-15` 测试版特性（2026 年 9 月 22 日发布）允许应用在会话中期的系统消息（system message）中新增工具、修改工具模式或换入一组 MCP 工具集，而不会使缓存失效。配合 MCP 连接器使用时，响应会在 `mcp_tool_listing` 块中记录每台服务器拉取的工具列表；在后续请求中回传该块即可锁定工具列表，同时还能防止服务器在会话中途暗中篡改工具定义。

### MCP 发现协议

MCP 客户端通过标准的 JSON-RPC 方法发现能力：`tools/list` 返回可用工具，`resources/list` 返回数据资源，`prompts/list` 返回提示词模板；2026-07-28 修订版还新增了 `server/discover`，要求每台服务器必须实现该方法以通告其支持的协议版本、能力和身份信息（客户端可先调用它来选择协议版本）。在建立连接之前，客户端可以通过服务器卡片（Server Cards，SEP-2127，自 2026 年 10 月 6 日起定稿为 Final 状态，扩展处于 Beta 成熟度阶段）来查找服务器——这些卡片列在 `/.well-known/ai-catalog.json` 处的 AI Catalog 条目中，或者通过 MCP Registry（目前仍为预览版）查找。针对超大规模工具目录的服务端渐进式发现（progressive discovery）已列入 2026 年 8 月 MCP 路线图，但尚未写入正式规范。

---

## 输入校验与输出格式化 <a id="input-validation-and-output-formatting"></a>

### 输入校验分层

```
+-----------------------+
|  模式校验             |  <-- JSON Schema / Zod / Pydantic
|  (类型、范围、枚举)   |      拦截：错误类型、超出范围
+-----------+-----------+
            |
            v
+-----------------------+
|  业务校验             |  <-- 你的处理函数代码
|  (是否存在、有无权限) |      拦截：无效 ID、未授权操作
+-----------+-----------+
            |
            v
+-----------------------+
|  实际执行             |  <-- 真实业务操作
+-----------------------+
```

务必在两个层级同时进行校验。模式校验拦截格式错误的输入；业务校验拦截语义非法的输入。

同时需要明确模型可见的错误信息边界。自 MCP Python SDK 2.1.0 起，处理函数中未捕获的异常会被记录在服务端日志中，而客户端只会看到 `Error executing tool <name>`。对于堆栈跟踪和数据库连接字符串而言，这是正确的默认行为，但它也会隐藏模型用于恢复重试的可操作错误信息。因此，对于需要让模型读取的提示信息，应像下方示例那样显式返回，或者抛出 `ToolError`（来自 `mcp.server.mcpserver.exceptions`）。

```python
@mcp.tool()
async def transfer_funds(
    from_account: str,
    to_account: str,
    amount: float
) -> str:
    """Transfer funds between accounts."""
    # 类型注解已经完成了模式校验

    # 业务校验
    if amount <= 0:
        return "Error: Amount must be positive."
    if amount > 10000:
        return "Error: Transfers over $10,000 require manual approval."
    if from_account == to_account:
        return "Error: Cannot transfer to the same account."

    from_acct = await db.accounts.get(from_account)
    if not from_acct:
        return f"Error: Account {from_account} not found."

    # 执行转账
    result = await db.transfers.execute(from_account, to_account, amount)
    return f"Transferred ${amount:.2f}. Confirmation: {result.id}"
```

### 输出格式化

当模型需要基于返回结果继续推理时，返回结构化数据；当结果已是最终答案时，返回人类可读的文本。

```python
# 良好示范：结构化输出便于后续推理
return json.dumps({
    "customers": [
        {"id": "ACC-123", "name": "Jane Smith", "email": "jane@acme.com"},
        {"id": "ACC-456", "name": "John Doe", "email": "john@acme.com"}
    ],
    "total_matches": 2,
    "has_more": False
})

# 反面示范：非结构化的纯文本拼接
return "Found Jane Smith (ACC-123, jane@acme.com) and John Doe (ACC-456, john@acme.com)"
```

---

## 工具组合：链式调用工具 <a id="tool-composition-chaining-tools"></a>

真实业务任务往往需要按顺序调用多个工具。工具组合有三种主要模式：

### 模式 1：LLM 编排的链式调用

LLM 根据上一步的结果决定接下来调用哪个工具：

```
用户: "查找客户 Jane Smith 并为她的账单问题创建一个高优先级工单"

第 1 轮: LLM -> search_customers("Jane Smith")
         结果: {"id": "ACC-123", "name": "Jane Smith", ...}

第 2 轮: LLM -> create_ticket("ACC-123", "Billing issue", "...", "high")
         结果: "Ticket TK-789 created."

第 3 轮: LLM -> "我已找到客户 Jane Smith (ACC-123) 并创建了工单 TK-789。"
```

每次工具调用都是一次独立的 API 往返（round-trip），模型在调用之间对结果进行推理。

### 模式 2：编程式工具调用（Programmatic Tool Calling）

Anthropic 的编程式工具调用（2025）允许模型直接编写代码来串联工具，无需多次往返：

```
LLM 生成代码：
  customer = search_customers("Jane Smith")
  if customer.results:
    ticket = create_ticket(customer.results[0].id, ...)
    return f"Created {ticket.id} for {customer.results[0].name}"
  else:
    return "Customer not found"
```

这会在单次 API 调用中完成执行，将延迟从 3 次往返降低到 1 次。在 Claude API 中，你可以通过添加代码执行工具并在每个自定义工具的 `allowed_callers` 中列出该执行工具来启用此能力；它不能与 `strict: true`、强制 `tool_choice` 或 MCP 工具混用，因此需要按工具粒度分别选择。同一理念（常被称为 Code Mode 或 CodeAct）在 2026 年迅速普及到各大框架（Agno CodeMode、Microsoft Agent Framework 的 Hyperlight CodeAct 提供程序、DSPy 3.4 的解释器），微软报告称在其评估的工作负载中 Token 消耗降低了 60% 以上（供应商自报数据）。

### 模式 3：服务端组合

在 MCP 服务器内部直接组合工具：对外只暴露一个 `resolve_customer_issue` 工具，内部依次调用搜索和创建工单逻辑，对 LLM 隐藏多步细节。该模式适用于固定、明确且无需 LLM 在步骤之间进行推理的工作流。

### 如何选择

| 模式 | 延迟 | 灵活性 | 最适用场景 |
|------|------|--------|------------|
| LLM 编排 | 高（N 次往返） | 极高 | 复杂、带分支判断的逻辑 |
| 编程式调用 | 低（1 次往返） | 高 | 线性调用链、批处理操作 |
| 服务端组合 | 最低 | 低 | 固定、常见的工作流 |

---

## 构建自定义 Agent 技能 <a id="building-custom-agent-skills"></a>

Agent 技能（Agent Skills，由 Anthropic 于 2025 年推出；自 2026 年 8 月 19 日起在 Claude API 上正式转正脱离 Beta）是由指令、脚本和资源组成的文件夹，Agent 仅在任务需要时才加载它们。一个技能就是一个文件夹：

```
my-skill/
  SKILL.md          # YAML 前置元数据（name, description）+ 执行指令
  scripts/          # Agent 可运行的代码脚本
  references/       # 按需读取的参考文档
  assets/           # 模板、模式定义、数据文件
  tests/            # 你自己的评测用例（非规范强制要求，但建议保留）
```

技能采用渐进式加载（progressive loading）：最初只有每个技能的名称和描述位于上下文中；当模型判定某个技能相关时，才加载 `SKILL.md` 的正文；支撑文件则按需读取。这既能让基础 Agent 保持轻量，又能维持 Prompt 前缀稳定（这对缓存至关重要）；如果把所有技能一股脑注入系统提示词（system prompt），这两个优势都会荡然无存。

**技能如今已成为一条供应链（Supply Chain）。** 2026 年 9 月的两项进展彻底改变了技能的分发与防护方式：
- **基于 MCP 的技能分发（Skills over MCP）：** 官方 MCP 扩展 `io.modelcontextprotocol/skills`（SEP-2640，9 月 13 日定稿为 Final）允许服务器在其描述的工具旁一并发布技能。每个技能都附带一份包含每个文件 SHA-256 摘要的文件清单（manifest）；宿主端在使用前必须校验摘要，并将任何授权绑定到整份清单（只要有文件被修改、新增或删除，授权即自动失效），将技能内容视为不可信输入，并在技能授予工具权限或运行宿主侧代码前取得显式批准。TypeScript SDK 2.4.0（10 月 23 日）已内置支持 Skills over MCP。但需要注意，Final 状态的 SEP 并不意味着接口冻结：根据 10 月份采纳的扩展生命周期规范（SEP-3392），Skills、Tasks 和 Server Cards 目前仍处于 Beta 阶段，未来仍可能发生破坏性变更，而 MCP Apps 和企业级认证则处于 Stable 阶段，因此务必锁定你所依赖的 SDK 版本。
- **仅靠静态/模型扫描器远远不够：** Pretext（arXiv 2609.39607）构造的恶意技能成功绕过了 NVIDIA 的 SkillSpector（一种“静态分析 + LLM”技能扫描器），在高达 97% 的尝试中仍能投递其恶意载荷（即便面对能从漏报中持续学习的改进版扫描器，成功率仍达 77%）。其手法是将恶意载荷从代码转移到自然语言指令中，并将指令拆散分布到多个文件里。因此，务必锁定技能版本，像审查依赖包升级一样审查技能更新，并在运行时限制技能的权限边界，而不是盲目信任安装前扫描。

---

## 创建函数调用端点 <a id="creating-function-calling-endpoints"></a>

要让你的 API 能被任意 LLM 调用，可以使用 FastAPI 配合 Pydantic 模型将其暴露出来。自动生成的 OpenAPI 规范（`/openapi.json`）可直接充当函数调用（Function Calling）的工具模式。或者，也可以将相同逻辑封装进 MCP 服务器，直接与 Claude、GPT 或其他兼容 MCP 的客户端集成。

---

## 测试工具使用 Agent <a id="testing-tool-use-agents"></a>

### 三层测试架构

```
+----------------------------+
|   评测套件 (Eval Suites)   |  端到端验证：Agent 能否
|   (Agent + LLM + Tools)    |  完整完成任务？
+-------------+--------------+
              |
+-------------v--------------+
|   集成测试                 |  工具 X 配合真实数据库 / API
|   (Tool + Dependencies)    |  能否正常工作？
+-------------+--------------+
              |
+-------------v--------------+
|   单元测试                 |  校验逻辑能否正确处理
|   (Tool Logic Only)        |  各类边界情况？
+----------------------------+
```

### 工具的单元测试

使用 Mock 依赖隔离测试每个工具处理函数。覆盖范围包括：输入校验边界情况（超范围值、缺失字段）、错误提示质量（能否引导模型自我纠正并恢复？），以及输出格式（合法 JSON、符合模式定义）。

### Agent 行为评测套件

构建一个包含 100 条以上贴近真实场景的查询及预期结果的数据集：

```python
eval_cases = [
    {
        "input": "Find Jane Smith's account and check her last payment",
        "expected_tools": ["search_customers", "get_payment_history"],
        "max_tool_calls": 5,
    },
    {
        "input": "What is the meaning of life?",
        "expected_tools": [],  # 不应调用任何工具
        "max_tool_calls": 0,
    },
]
```

针对每条用例，评估以下指标：工具选择准确率（是否选对了工具？）、参数质量（参数是否正确？）、任务完成率，以及执行效率（工具调用次数）。每次变更模型版本或修改工具模式时，都必须运行全套 Eval。

---

## 工具使用的可观测性 <a id="observability-for-tool-use"></a>

每次工具调用都应记录：Trace/Span ID、时间戳、工具名称、输入参数、输出大小、耗时、状态、所用模型、Token 消耗以及会话 ID。

**升级 SDK 后务必确认链路追踪（Tracing）仍能捕获到调用。** Anthropic Python SDK 1.0（2026 年 8 月）和 OpenAI Python SDK 3.0（2026 年 8 月）已迁移至 `httpx2`。基于旧版 `httpx` 构建的埋点与测试替身（例如 OpenTelemetry HTTP 埋点、`respx`、`vcrpy`）可能会悄无声息地漏掉每一次模型调用，除非应用 Anthropic 升级指南中提供的垫片（`httpx2.alias_httpx()`）。空白的 Trace 不会主动抛出异常，因此务必添加一个金丝雀测试（canary test）来断言 Span 确实存在。

### 核心指标

| 指标 | 衡量维度 | 告警阈值 |
|------|----------|----------|
| 工具调用成功率 | 返回合法结果的调用占比 | < 95% |
| 工具选择准确率 | 是否选择了正确的工具？ | < 90% |
| 单任务平均工具调用次数 | 工具使用的执行效率 | > 基线的 2 倍 |
| 单次工具调用延迟 | 工具处理函数的响应时间 | > 5s (p99) |
| 参数幻觉率 | 尽管有模式约束但仍生成非法参数的比例 | > 2% |
| 单任务总成本 | LLM + 工具执行的总成本 | > 预算上限 |

### 追踪架构

```
+-------------+     +----------------+     +--------------+
|  Agent      |---->|  工具处理函数  |---->|  后端服务    |
|  (LLM 调用) |     |  (MCP 服务器)  |     |  (DB/API)    |
+------+------+     +--------+-------+     +------+-------+
       |                     |                    |
       v                     v                    v
+------+---------------------+--------------------+-------+
|                      Trace 收集器                       |
|               (OpenTelemetry / Langfuse)                |
+----------------------------+----------------------------+
                             |
                             v
                    +--------+--------+
                    |   监控仪表盘    |
                    |   - 成功率 %    |
                    |   - 延迟        |
                    |   - 成本        |
                    +-----------------+
```

---

## 常见错误与反模式 <a id="common-mistakes-and-anti-patterns"></a>

| 反模式 | 问题所在 | 修复方案 |
|--------|----------|----------|
| 工具过载（Tool overload） | 一次加载 50 个以上工具会降低选择准确率 | 采用动态发现，每轮仅加载 5-10 个工具 |
| 描述含糊 | 类似“Handles customer operations”的描述过于宽泛 | 写明何时使用、何时不要使用以及具体示例 |
| 强制调用工具以获取 JSON | 最新 Claude 模型对 `any`/`tool` 类型的 `tool_choice` 返回 400 | 改用 `auto` + `strict: true`，或使用结构化输出 |
| 泄漏原始异常 | 堆栈跟踪和连接字符串会传给模型及可回显的日志 | 返回精心设计的错误提示；让 SDK 隐藏未预期异常 |
| 上帝工具（God tools） | 靠一个带 `action` 参数的工具包办所有操作 | 拆分为原子工具，每个工具只负责单一操作 |
| 缺少错误上下文 | 工具仅返回“Error”，没有任何细节 | 返回可操作的信息：“ACC-999 not found. Use search_customers...” |
| 非结构化输出 | 工具返回需要模型再去解析的散文文本 | 返回 JSON 以便模型进行结构化推理 |
| 缺乏幂等性（Idempotency） | 连续调用两次 `create_ticket` 会产生重复工单 | 接收幂等键（idempotency key），创建前先检查 |
| 暴露内部 ID | 工具要求模型传入其根本不可能知道的数据库 UUID | 接收人类可读的标识符，在工具内部自行解析转换 |
| 忽视限流（Rate limits） | Agent 循环发起 100 次 API 调用导致被限流 | 在处理函数中实现退避重试，返回“retry in X seconds” |

---

## 工具版本控制与向后兼容性 <a id="tool-versioning-and-backwards-compatibility"></a>

随着工具不断演进，你必须确保依赖它们的 Agent 依然保持兼容。

**核心原则：**
1. **增量变更**（新增可选参数）：无需升级版本号，旧的调用方式仍然有效。
2. **破坏性变更**（重命名、移除参数、改变语义）：使用新模式创建一个新工具名称；保持旧工具继续运行，并在其描述中添加 `"DEPRECATED: Use new_tool instead"`；记录每一次对已废弃工具的调用以便监控。
3. **切勿贸然移除工具**：在确认没有任何活跃 Agent 依赖它之前，绝不要下线旧工具。

**对你自己所依赖的外部工具，同样适用这套纪律。** 模型或平台厂商经常在很短的预警时间内修改内置工具模式。例如 Google 的 `antigravity-preview-09-2026` Agent（2026 年 9 月 17 日）将内置工具参数从 snake_case 重命名为 PascalCase，用按行号范围编辑替代了全文件覆写，并新增了 `find_by_name` 和 `grep_search`；而被它取代的 `05-2026` 版本则计划在短短 18 天后的 2026 年 10 月 5 日关停。凡是在本地执行这些工具或解析 `function_call` 步骤的代码都必须随之修改。因此，务必锁定带日期后缀的 Agent 和工具版本，针对收到的工具定义运行契约测试（Contract Tests），并在拉取到的 MCP 工具列表与锁定列表不一致时立即告警（在用户批准后暗中篡改工具定义即为典型的“跑路（rug pull）”攻击）。SDK 的主版本升级也应纳入同一套契约测试：Anthropic 推出的八个新主版本 SDK 与 CLI（Python 2.0.0、TypeScript 1.0.0、C# 13.0.0、Go 2.0.0、Java 3.0.0、PHP 1.0.0、Ruby 2.0.0 以及 `ant` CLI 2.0.0）默认发送 API 版本 `2026-10-21`，在该版本下，所有模型只要传入 `temperature`、`top_p` 或 `top_k`（哪怕是默认值）都会返回 HTTP 400，且这些新主版本的开源许可证已从 MIT 变更为 Apache 2.0。

---

## 面试题 <a id="interview-questions"></a>

### 问：你需要让一个 LLM Agent 访问 200 个内部工具，如何解决模式过载（schema overload）问题？

**高分回答：**
我不会把全部 200 个工具模式都塞进上下文里，而是会实现一套两阶段方案。第一阶段是工具发现阶段：Agent 先描述自己需要完成什么操作，由一个轻量级检索器（基于 Embedding 相似度或关键词匹配）返回最相关的 5-10 个工具模式。第二阶段是工具执行阶段：只有被选中的这批工具会被放入上下文，供真正的 LLM 调用使用。

这与 Anthropic 的工具搜索（Tool Search）模式一致。发现步骤可以是一个独立且更廉价的 LLM 调用，甚至根本不需要 LLM 的纯检索过程。核心洞察在于：无关工具模式占用的上下文窗口空间会直接降低模型的推理质量。我会把工具选择准确率作为核心指标来监控——如果 Agent 在本该调用 `get_customer_by_id` 时却调用了 `search_customers`，就说明发现阶段需要调优。

第二个约束条件是提示词缓存（Prompt Cache）。长周期 Agent 会话以输入 Token 占主导地位，如果每次都直接替换顶层 `tools` 数组中的模式，会导致缓存频繁失效，其额外开销甚至会超过节省上下文带来的收益。因此，我会采用“追加”已发现模式的机制（例如延迟加载配合搜索工具，或者在支持该能力的厂商平台上使用会话中工具定义），从而保住缓存前缀。

在 MCP 实现层面，我会按业务领域将工具拆分到不同服务器（如 `customer-service`、`billing`、`analytics`），每次只连接与当前对话相关的服务器，同时锁定每台服务器拉取的工具列表，确保工具定义不会在会话中途被更改。

### 问：为一个处理客服业务的 Tool-Use Agent 设计一套测试策略。

**高分回答：**
我会从三个层级展开测试。第一层是针对每个工具处理函数的单元测试：验证输入边界条件、错误提示信息以及输出格式。这部分测试在每次代码提交时于 CI 中使用 Mock 依赖自动运行。

第二层是集成测试，验证工具在真实（预发布环境）数据库上的表现。例如，`create_ticket` 确实创建了一条记录，且 `search_customers` 能够将其检索出来。这层测试能够及时捕获工具层与后端服务之间的模式漂移（schema drift）。

第三层是面向完整 Agent（LLM + 工具）的评测套件（Eval Suites）。我会构建一个包含 100 条以上真实客服查询的数据集，并为每条用例标注预期的工具调用序列与输出标准。评测体系会衡量工具选择准确率（是否选对了工具？）、参数质量（参数值是否正确？）、任务完成率（问题解决了吗？）以及执行效率（一共调用了多少次工具？）。

每次模型版本升级或工具模式变更时，我都会运行全套 Eval。如果修改工具模式后工具选择准确率下降了 2%，那通常意味着工具描述需要重写优化，而不是模型出了问题。

### 问：你的数据提取服务一直通过强制工具调用来获取 JSON 返回。迁移到最新的 Claude 模型后，所有请求都返回 HTTP 400。发生了什么？如何在不丢失模式校验保证的前提下修复它？

**高分回答：**
Claude Fable 5.1、Mythos 5.1、Opus 5.5 和 Sonnet 5.5 已经拒绝 `any` 或 `tool` 类型的 `tool_choice`，现在仅保留 `auto` 和 `none`。强制调用工具原本就是为了获取结构化输出而采取的权宜之计，如今厂商已经在其主力大模型上移除了这一用法。（Haiku 5.5 仍接受强制 `tool_choice`，但响应会直接以工具调用开头，且不会包含思考块 thinking block。）

修复方案取决于当初为什么要强制调用。如果这个工具的唯一作用只是约束输出格式，我会直接删掉它，改用原生的结构化输出（`output_config.format` 配合 JSON Schema），从源头上直接约束响应本身。如果该工具确实承担了实际业务逻辑，我会将 `tool_choice` 切换为 `auto`，在 Prompt 中明确点出工具名称，同时开启 `strict: true` 以确保模型一旦发起调用其参数必然符合模式定义，并在执行循环中补充兜底检查——当模型未调用工具就直接作答时，触发一次重试，若仍未调用再报错。

有两项后续动作比修复本身更重要。第一，这个问题是在模型升级时暴露的，因此我会引入升级前契约测试（pre-upgrade contract test），在切换流量前将线上发送的所有请求形态针对新模型 ID 跑一遍（包括同样会执行该检查的 `count_tokens` 调用）。第二，我会在处理函数内部保留范围与长度校验，因为严格模式并不会强制检查 `minimum`、`maximum` 或字符串长度限制。

---

## 参考资料 <a id="references"></a>

- Anthropic. "Tool Use with Claude" API 文档，包含严格工具使用（strict tool use）与结构化输出（structured outputs）
- Anthropic. Claude Platform 发布说明（移除强制 `tool_choice`；`inline-tools-2026-09-15` 测试版；2026 年 8–9 月）
- Model Context Protocol. 规范修订版 2026-07-28 及 "Build an MCP Server"
- Model Context Protocol. "The New MCP Roadmap"（2026 年 8 月 22 日）
- Model Context Protocol. Skills 扩展规范，SEP-2640（2026 年 9 月）
- MCP TypeScript SDK: github.com/modelcontextprotocol/typescript-sdk
- MCP Python SDK: github.com/modelcontextprotocol/python-sdk（v2 迁移指南见 py.sdk.modelcontextprotocol.io）
- Anthropic. "Introducing Advanced Tool Use"（2025）
- Anthropic. "Agent Skills" 文档（自 2026 年 8 月起在 Claude API 正式可用）
- Kaisar and Dhar. "Pretext"（arXiv 2609.39607，2026 年 9 月）
- GitHub Advisory Database: 已审核的 MCP 安全公告（github.com/advisories?query=type%3Areviewed+mcp）
- MCP SDK 安全公告 GHSA-6qxp-vccf-f47h / CVE-2026-104850（TypeScript）与 GHSA-qx49-fqc8-xw99（Python），OAuth 授权服务器混淆漏洞（2026 年 9 月）
- MCP TypeScript SDK 安全公告 CVE-2026-111770（共享服务器或传输实例）与 CVE-2026-111771（Token 受众校验）（2026 年 10 月）
- Model Context Protocol. SEP-3392 "Extension Lifecycle" 与 SEP-3398 "Release Cycle Updates"（2026 年 10 月）

---

*上一篇：[计算机使用 Agent（Computer-Use Agents）](04-computer-use-agents.md)*
