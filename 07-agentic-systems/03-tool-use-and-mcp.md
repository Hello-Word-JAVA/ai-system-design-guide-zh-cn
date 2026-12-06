# 工具调用与 MCP

工具是 Agent 的“双手”。行业现已围绕**模型上下文协议（Model Context Protocol, MCP）**达成标准化，它用单一通信层取代了碎片化的自定义工具定义——该通信层既可在本地通过 stdio 运行，也可在远程通过 Streamable HTTP 运行。Streamable HTTP 与 OAuth 2.1 授权于 2025 年规范修订版中引入（业界评论常称之为“MCP 2.0”，但并无规范版本采用这一命名，且 2026 年 7 月发布的 SDK 2.x 主版本属于另一套编号体系），而 **2026-07-28 修订版**则将协议核心重构为无状态架构，这是 MCP 发布以来规模最大的一次彻底改版（见下文[无状态重构](#mcp-2026-07-28-the-stateless-rewrite)）。与此同时，**智能体间协议（Agent-to-Agent, A2A）**以 Agent 协同能力补全了 MCP 的工具访问层；自 2026 年 8 月起，这两项协议同归 Linux 基金会旗下的 Agentic AI Foundation 托管治理。

## 目录

- [工具调用机制](#the-tool-use-mechanism)
- [模型上下文协议（MCP）](#model-context-protocol-mcp)
- [定义高精度工具](#defining-high-precision-tools)
- [MCP 与 OpenAI Function Calling 对比](#mcp-vs-openai-function-calling)
- [流式工具调用](#streaming-tool-calls)
- [2025 年修订版：Streamable HTTP 与鉴权](#the-2025-revisions-streamable-http-and-auth)
- [MCP 2026-07-28：无状态重构](#mcp-2026-07-28-the-stateless-rewrite)
- [MCP 扩展与生态（2026 年 11 月）](#mcp-extensions-and-ecosystem-november-2026)
- [Agent 插件](#agent-plugins)
- [Agent-to-Agent 协议（A2A）](#agent-to-agent-protocol-a2a)
- [协议版图：工具、Agent 与支付](#the-protocol-landscape-tools-agents-and-payments)
- [生产环境中的 A2A v1.0 与 MCP](#a2a-v10-and-mcp-in-production)
- [计算机操作工具（Anthropic）](#computer-use-tools-anthropic)
- [Context7：实时文档 MCP](#context7-live-documentation-mcp)
- [面试题](#interview-questions)
- [参考文献](#references)

---

## 工具调用机制 <a id="the-tool-use-mechanism"></a>

工具调用（Tool Use）遵循三步循环：
1. **Schema 呈现（Schema Presentation）**：向模型提供工具的 JSON Schema。
2. **意图识别与参数抽取（Intent & Extraction）**：模型输出一次“调用”（例如 `{"tool": "get_weather", "args": {"city": "Tokyo"}}`）。
3. **执行与上下文回填（Execution & Contextualization）**：系统执行该函数，并将结果回填到 Prompt 中。

**细节差异**：生产技术栈已不再将工具定义“硬编码”进系统 Prompt，而是采用**动态清单（Dynamic Manifests）**，仅根据用户意图按需拉取必要工具。

2026 年模型提供方侧的五项变更对调度框架（Harness）代码至关重要：

- **超大参数 Claude 模型已取消强制工具调用。** Fable 5.1、Mythos 5.1、Opus 5.5 与 Sonnet 5.5 在收到 `tool_choice` 为 `any` 或 `tool` 时会返回 HTTP 400；仅保留 `auto` 与 `none`。Haiku 5.5 仍接受强制 `tool_choice`，但此时响应会直接以工具调用开头且不附带思考块（Thinking Block）。过去“强制工具调用以获取 JSON”的抽取模式必须迁移至 `auto` 配合严格工具模式，或改用结构化输出（Structured Outputs）。
- **对话中途可动态变更工具而不丢失缓存。** Anthropic 的 `inline-tools-2026-09-15` 测试版特性（9 月 22 日发布）支持在对话中途的系统消息中定义、替换或移除工具，且不会使提示词缓存（Prompt Cache）失效，同时可在 `mcp_tool_listing` 块中固定已拉取的 MCP 工具列表，防止服务端在会话中途偷换定义。
- **GPT-6 Astra 上的工具调用必须使用 Responses API**，且 Astra 移除了 `temperature`、`top_p` 与 logprobs，因此此前依赖调节采样参数或读取 logprobs 来做工具路由的 Harness 需要改用其他机制。
- **Claude 同样移除了采样调节参数。** 在 Anthropic API 版本 `2026-10-21`（10 月 21 日）下，所有模型在传入 `temperature`、`top_p` 与 `top_k` 时均会返回 HTTP 400，即使传入默认值也不例外。全部八个新版 SDK 与 CLI 主版本（Python 2.0.0、TypeScript 1.0.0、C# 13.0.0、Go 2.0.0、Java 3.0.0、PHP 1.0.0、Ruby 2.0.0 以及 `ant` CLI 2.0.0）默认发送该 API 版本号，并已重新采用 Apache 2.0 许可证；因此一次常规 SDK 升级就会导致仍在传递 `temperature=0` 的工具路由代码直接报错。
- **服务端 Thread 会冻结工具列表。** Anthropic 的 Message Threads 测试版（2026 年 11 月 2 日）仅允许在创建请求时传入 system 与 tools，若后续变更 `tool_choice` 或 `mcp_servers` 则会返回 400 `thread_fingerprint_mismatch`，这与对话中途变更工具的模式相冲突；此外 Thread 也可能随时返回 404，因此 Harness 仍需保存完整对话记录并支持重放（参见[Agent 记忆与状态](05-agent-memory-and-state.md#production-implementations)）。

---

## 模型上下文协议（MCP） <a id="model-context-protocol-mcp"></a>

MCP 由 Anthropic 研发（2024 年 11 月发布），现已成为横跨 Anthropic、OpenAI、Google、Microsoft 与 AWS 的通用工具集成标准，使模型能够无视位置差异与各类数据和工具交互。其治理权已于 2025 年 12 月移交 Linux 基金会旗下的 Agentic AI Foundation。

- **MCP Client**：AI 应用程序（例如你的 Agent 代码）。
- **MCP Server**：独立运行的进程，对外暴露 Tools（函数）、Resources（数据）与 Prompts（模板）。
- **通信方式**：通过 stdio（本地）或 Streamable HTTP（远程）传输 JSON-RPC 消息。

### 为什么选择 MCP？
- **安全性**：工具运行在各自独立的进程中，而非混杂在模型逻辑内部。
- **可移植性**：编写一次“Postgres 工具”，即可在 Claude、GPT 或 Llama 中复用。
- **可发现性**：提供标准化的 `tools/list`、`resources/read` 与 `prompts/list` 方法，以及 2026-07-28 修订版设为强制要求的 `server/discover` RPC。

---

## 定义高精度工具 <a id="defining-high-precision-tools"></a>

生产级工具必须包含以下要素：

1. **严格类型校验**：在调用执行前使用 Pydantic 或 Zod 校验 Schema，并开启模型提供方的严格工具模式，在生成阶段即将参数约束在 Schema 范围内。
2. **详尽的文档字符串（Docstring）**：明确说明*何时不应*使用该工具。
3. **置信度阈值**：要求模型为工具调用输出 `confidence` 分数。将其视作路由提示（Routing Hint），而非经过校准的概率值。
4. **审慎且对模型可见的错误**：自 MCP Python SDK 2.1.0 起，处理函数中的未预期异常只会被记录到日志，客户端仅会收到 `Error executing tool <name>`；对于需要模型据此采取后续动作的错误信息，应当显式抛出 `ToolError`。这一默认行为是合理的（避免堆栈跟踪泄露内部实现），但也意味着可操作的错误信息必须经过显式设计，而不是靠异常透传。

```python
# MCP Python SDK 2.x：`pip install mcp` 现默认解析至 2.x，且 FastMCP 已更名为 MCPServer。
# 尚未准备好迁移的项目应固定版本 mcp<2（v1 仅接收安全与严重漏洞修复）。
from mcp.server import MCPServer

mcp = MCPServer("analytics")

@mcp.tool()
def execute_sql(query: str) -> list[dict]:
    """Run ONE read-only SELECT against the analytics replica.
    Do NOT use for DDL or writes: DROP, DELETE, and UPDATE are rejected
    by the database role, not just by this docstring."""
    ...  # 参数化查询、强制行数上限，并在只读数据库角色下执行
```

---

## MCP 与 OpenAI Function Calling 对比 <a id="mcp-vs-openai-function-calling"></a>

| 特性 | OpenAI 原生方案 | MCP |
|------|----------------|-----|
| **耦合度** | 高（绑定 OpenAI） | 低（平台无关） |
| **传输方式** | API 请求体内的 JSON | JSON-RPC（本地 / 远程） |
| **数据访问** | 无原生数据“Resource”概念 | 原生支持 `Resources` |
| **最适用场景** | 快速原型验证 | 企业级编排 |

二者的关系并非表格表面呈现的那样非此即彼。OpenAI 的 Responses API、Agents SDK 以及托管版 Agents API（2026 年 9 月 10 日开启公测）均可直接消费远程 MCP Server——因此 Function Calling 本质上是模型提供方 API 内部的传输线格式（Wire Format），而 MCP 则是工具被封装、安全加固与远程触达的协议层。

---

## 流式工具调用 <a id="streaming-tool-calls"></a>

前沿模型支持**部分工具推测执行（Partial Tool Speculation）**。
系统无需等待完整 JSON 生成完毕，只要流式输出中出现了工具名称与关键 ID，即可立即开始“预取”工具结果。这能将感知延迟降低 **400–800ms**。

---

## 2025 年修订版：Streamable HTTP 与鉴权 <a id="the-2025-revisions-streamable-http-and-auth"></a>

MCP 规范修订版采用日期标识而非版本号：2024-11-05、2025-03-26、2025-06-18、2025-11-25 与 2026-07-28（当前版本）。**2025-03-26** 修订版（2025 年 3 月）引入了使远程 MCP 真正具备实用性的两项关键变更，而 2025-06-18 修订版则将鉴权模型加固为如今通用的形态。所谓“MCP 2.0 于 2026 年 3 月获批”是常见误传，把同一批变更的时间错后了一年。

### 1. Streamable HTTP 传输
发布初期的 MCP 在本地使用 stdio，远程则采用 HTTP 搭配独立的 Server-Sent Events（SSE）通道。**Streamable HTTP** 用单一端点取代了 HTTP+SSE：客户端向该端点 POST JSON-RPC 消息，服务端则视需要返回普通 JSON 响应，或在需要发送多条消息时返回一个 SSE 流。

```
[MCP Client] ──── POST /mcp (JSON-RPC) ────→ [MCP Server]
             ←─── JSON 响应，或 SSE 流 ────
```

- 使 MCP Server 能够以云原生微服务形态部署（而不仅限于本地进程）
- stdio 仍是本地传输方式；HTTP+SSE 自 2025-03-26 起已被弃用，且 2026-07-28 修订版将其纳入规范的正式弃用轨道

### 2. OAuth 2.1 授权
远程 MCP Server 可要求采用带 PKCE 的 OAuth 2.1。自 2025-06-18 起，MCP Server 作为 OAuth **资源服务器（Resource Server）**：它通过受保护资源元数据（Protected Resource Metadata，RFC 9728）公布其授权服务器地址，客户端则必须发送 RFC 8707 `resource` 参数，使每枚 Token 的受众都严格绑定到单一服务器。未携带 Token 的请求会收到质询响应，告知客户端从何处发起授权：

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource",
                         scope="files:read"
```

这使得企业级 MCP Server 能够实现细粒度、按服务器隔离的访问控制。2025-11-25 修订版新增了客户端 ID 元数据文档（Client ID Metadata Documents, CIMD）作为推荐注册机制，以及增量 Scope 授权——服务端可通过返回 HTTP 403 `insufficient_scope` 指明所需的额外权限范围（步升鉴权）。随后的 2026-07-28 修订版正式弃用动态客户端注册（Dynamic Client Registration, DCR）转而采用上述元数据文档，并强制客户端在授权服务器下发 RFC 9207 `iss` 参数时进行校验，这两项变化详见下文。

---

## MCP 2026-07-28：无状态重构 <a id="mcp-2026-07-28-the-stateless-rewrite"></a>

2026 年 7 月 28 日，经过为期十周的候选发布冻结期，MCP 项目正式定稿规范修订版 **2026-07-28**，这是 MCP 发布以来规模最大的一次协议重构。核心头条：**协议核心现已无状态化**。`initialize` 握手与 `Mcp-Session-Id` 请求头已被移除；每次请求均在 `_meta` 中携带协议版本与客户端能力，服务端则在响应的 `_meta` 中声明自身身份。跨调用状态则转为由服务端签发的显式句柄，并作为普通工具参数传递。其直接的工程收益在于：远程 MCP Server 如今可以部署在普通轮询负载均衡器后方并实现水平扩展，无需任何共享会话状态——而此前必须依赖粘性会话或共享会话存储。

### MCP 演进历程

```mermaid
flowchart LR
    A["2024 年 11 月<br>MCP 发布<br>stdio + HTTP SSE"] --> B["2025 年各修订版<br>Streamable HTTP、OAuth 2.1、<br>Elicitation"]
    B --> C["2026 年 1 月 26 日<br>MCP Apps 作为首个<br>官方扩展发布"]
    C --> D["2026 年 6 月 18 日<br>企业托管授权（EMA）<br>进入稳定版"]
    D --> E["2026 年 7 月 28 日<br>无状态核心<br>MRTR、扩展框架"]
    E --> F["2026 年 8 月至 9 月<br>新路线图、<br>Skills SEP 定稿"]
    F --> G["2026 年 10 月<br>扩展成熟度阶段；<br>下一版本延至 2027 年 3 月 30 日"]
```

### 三代 MCP 对比

| 维度 | 初版发布（2024 年 11 月） | Streamable HTTP 时代（2025 年修订版） | 2026-07-28 修订版 |
|------|--------------------------|---------------------------------------|-------------------|
| **会话模型** | 有状态 `initialize` 握手 | 有状态，基于 Streamable HTTP 传递 `Mcp-Session-Id` | 无状态；每次请求在 `_meta` 中携带版本与能力 |
| **传输层** | stdio、HTTP+SSE | 新增 Streamable HTTP | Streamable HTTP 并强制要求 `Mcp-Method` / `Mcp-Name` 路由请求头；HTTP+SSE 正式弃用 |
| **服务端发起的请求** | Sampling、Roots（服务端推送） | 新增 Elicitation | 已移除；由多轮往返请求（MRTR，客户端带状态重试）取代 |
| **调用中途用户输入** | 无 | `elicitation/create` 推送 | `input_required` 结果 + 客户端携带 `requestState` 重试 |
| **长耗时任务** | 无 | 实验性支持 | Tasks 官方扩展（基于轮询的句柄机制） |
| **服务端渲染 UI** | 无 | MCP Apps 作为扩展发布（2026 年 1 月） | MCP Apps 纳入正式扩展框架 |
| **鉴权机制** | 无标准化方案 | OAuth 2.1 + PKCE、动态客户端注册；2025-11-25 新增 CIMD 与步升 Scope 授权 | OAuth 加固：RFC 9207 `iss` 校验、签发方绑定凭据、CIMD 替代 DCR；面向企业 IdP 的 EMA 扩展 |
| **列表缓存** | 无 | 无 | 列表与读取结果强制返回 `ttlMs` + `cacheScope`；确定性工具排序以提升提示词缓存命中率 |
| **流恢复** | 无 | 基于 SSE `Last-Event-ID` 断点续传 | 已移除；客户端直接重发请求，持久化长任务改用 Tasks |
| **水平扩展** | 单进程 | 负载均衡器后需粘性会话 | 任意实例均可处理任意请求；无共享状态 |

### 多轮往返请求（Multi Round-Trip Requests, MRTR）

服务端主动发起请求的模式（`elicitation/create`、`sampling/createMessage`、`roots/list`）已被移除。当服务端在调用中途需要用户输入时，它会返回包含 `resultType: "input_required"`、`inputRequests` 数组以及不透明 `requestState` 数据块的结果；客户端收集用户输入后，附带 `inputResponses` 重试原请求。由于状态随重试请求一同传递，负载均衡器后方的任意服务端实例都能接续执行被中断的调用。这正是人机协同（Human-in-the-Loop, HITL）审批门控能够兼容无状态水平扩展的关键所在。

```mermaid
sequenceDiagram
    participant C as MCP 客户端
    participant LB as 负载均衡器
    participant S1 as 服务端实例 1
    participant S2 as 服务端实例 2

    C->>LB: tools/call archive_records
    LB->>S1: 路由至任意实例
    S1-->>C: resultType input_required + requestState
    Note over C: 客户端收集用户审批
    C->>LB: 携带 inputResponses + requestState 重试 tools/call
    LB->>S2: 路由到不同实例亦可正常处理
    S2-->>C: resultType complete
```

现在所有返回结果都必须包含 `resultType` 字段（`complete` 或 `input_required`；Tasks 等扩展会补充更多枚举值）；缺少该字段的旧版服务端结果会被视为 `complete`。

### 已弃用或移除的功能

该修订版还确立了正式的功能生命周期（Active 活跃、Deprecated 弃用、Removed 移除），规定了至少十二个月的弃用缓冲期，并维护一份公开的弃用功能注册表。对于本修订版新弃用的特性（Roots、Sampling、Logging、DCR），最早移除时间为 2027 年 7 月 28 日；早在 2025 年 3 月就已弃用的 HTTP+SSE 则按更早的时间表推进。按照 10 月份通过的 3 月与 9 月双年度发布节奏（SEP-3398），首个真正能够移除 2026-07-28 弃用特性的版本将是 2027 年 9 月版，从而为服务端集群规划迁移提供了明确的时间底线。

| 特性 | 2026-07-28 中的状态 | 迁移目标 |
|------|-------------------|----------|
| `initialize` 握手、`Mcp-Session-Id` | 已移除 | 每次请求在 `_meta` 中传递版本与能力；使用 `server/discover` RPC 进行探测 |
| `elicitation/create`、`sampling/createMessage`、`roots/list` | 已移除 | 多轮往返请求（MRTR） |
| SSE 流断点续传（`Last-Event-ID`） | 已移除 | 重新发起请求；持久化长任务改用 Tasks 扩展 |
| Roots | 已弃用 | 通过工具参数、资源 URI 或服务端配置传递目录 |
| Sampling | 已弃用 | 直接调用 LLM 提供方 API |
| Logging | 已弃用 | stderr（stdio 场景）或 OpenTelemetry |
| HTTP+SSE 传输 | 正式弃用 | Streamable HTTP |
| 动态客户端注册（RFC 7591） | 已弃用 | 客户端 ID 元数据文档（以托管客户端元数据的 URL 作为 client ID） |

RPC 机制（`elicitation/create`、`sampling/createMessage`、`roots/list`）已从核心协议中直接移除，而它们所服务的功能则处于带有迁移路径的弃用状态，这也是上表中同时出现两类条目的原因。

此外还有两项体量虽小但影响架构设计的传输层变更：Streamable HTTP POST 请求现在必须携带 `Mcp-Method` 与 `Mcp-Name` HTTP 请求头，使负载均衡器、网关与 WAF 无需解析 JSON-RPC 请求体即可完成流量路由与过滤；同时，列表接口返回结果（`tools/list`、`prompts/list`、`resources/list`）必须声明 `ttlMs` 与 `cacheScope`，为客户端缓存工具目录提供了规范依据。

### 扩展框架

协议核心如今有意保持精简；其余一切均作为**扩展**存在，由反向域名 ID 标识，独立于核心规范进行版本演进，并在 SEP 流程中通过专属的扩展轨道治理。

**成熟度阶段（SEP-3392，2026 年 10 月 29 日定稿）。** 每个扩展现在都处于三个阶段之一，其所在的规范目录（`specification/experimental/`、`beta/` 或 `stable/`）直接标明了阶段状态：

| 阶段 | 允许发生何种变更 | 你能依赖的稳定性承诺 |
|------|-----------------|---------------------|
| **Experimental（实验阶段）** | 随时可能发生任何变更，且无需提前通知 | 无任何保障；该设计可能直接消失 |
| **Beta（公测阶段）** | 允许任何变更；破坏性变更应尽量罕见、集中打包并完整记录 | 欢迎真实业务接入，但需为破坏性变更预留预算 |
| **Stable（稳定阶段）** | 仅可随新的核心协议修订版同步变更 | 在同一核心协议修订版周期内行为保持固定 |

晋升进入核心规范属于“毕业退出”，而非第四个阶段。从 Beta 阶段起，扩展要么演进为 Stable，要么通过标准轨道 SEP 晋升进入核心规范；Stable 扩展日后同样可以晋升入核心。一旦在协议修订版 R 中完成晋升，该特性即成为声明版本 R 及以上请求的默认核心行为，原扩展的最终版本继续约束更早版本的协议请求，其规范文档则归档至 `specification/archived/`。每个 Beta 扩展均须声明其预期去向：Tasks 计划进入核心，而 Skills 与 Server Cards 尚未指定目标去向。

首批分类将 MCP Apps 与企业授权划为 **Stable**；Tasks、Skills 与 Server Cards 划为 **Beta**；而拦截器（Interceptors）、变体（Variants）、触发器与事件（Triggers and Events）以及工具注解（Tool Annotations）则处于 **Experimental**。面向面试的关键认知：Final 状态的 SEP 并不等同于稳定接口。Skills 与 Server Cards 均已拥有 Final SEP，但仍然可能发生破坏性变更。

官方扩展包括：

| 扩展 | 状态 | 功能说明 |
|------|------|----------|
| **Tasks**（`io.modelcontextprotocol/tasks`） | Beta；由 AWS 贡献并重新设计的基于轮询的生命周期 | 工具调用可先返回一个任务句柄；客户端通过 `tasks/get` 轮询进度，通过 `tasks/update` 推送中途输入，通过 `tasks/cancel` 取消任务。是处理耗时超出单次请求周期工作的标准方案。 |
| **MCP Apps** | Stable；自 2026 年 1 月 26 日起成为官方扩展 | 工具声明一个 `ui://` 模板；宿主应用在沙箱化 iframe 中渲染该模板（禁止访问 DOM，默认拒绝的 CSP 策略），UI 与宿主间通过基于 postMessage 承载的 JSON-RPC 通信，UI 触发的操作遵循与普通工具调用相同的用户授权确认路径。目前已获 Claude、ChatGPT、VS Code、Goose 及 Microsoft 365 Copilot 等客户端支持渲染。 |
| **企业托管授权（Enterprise-Managed Authorization, EMA）** | Stable；2026 年 6 月 18 日发布 | 企业组织通过自身 IdP 集中配置 MCP Server 访问权限：使用 OIDC 或 SAML 断言换取 ID-JAG（RFC 8693），再通过 JWT Bearer 授权（RFC 7523）换取 MCP 访问令牌，全程无需逐用户弹出授权同意页面。Okta 是首个支持的 IdP；Claude 与 VS Code 在发布当日即提供支持。截至 2026 年 10 月 30 日，官方文档列出 Okta、Ping Identity（PingFederate 13.1+）、Descope、Athenz、Janssen 与 ThunderID 支持签发并接收 ID-JAG；Auth0、WorkOS AuthKit 与 Scalekit 处于抢先体验接收支持阶段；Stytch 与 AuthPlane 支持接收；Keycloak 为实验性支持（26.7.0 及更高版本需开启特性开关）。需注意 Okta 的签发额度限制为每用户每资源应用每月 250 个 ID-JAG，除非购买 Okta for AI Agents，这对大规模 Agent 集群而言是一道实质性上限，且各实现遵循的草案版本并不一致。ID-JAG 授权本身目前仍处于 IETF OAuth 工作组 Internet-Draft（-04）阶段，尚未成为正式 RFC，因此传输层细节仍可能变动。 |

### 迁移检查清单

- 移除 `initialize` 与 session-ID 逻辑；改在每次请求的 `_meta` 中发送版本与能力声明，并实现 `server/discover` RPC（现为 MUST 强制要求）。
- 将 elicitation 与 sampling 流程改造为 MRTR：返回带 `requestState` 的 `input_required` 结果，并接收携带 `inputResponses` 的重试请求。
- 将所有跨调用状态迁入作为工具参数传递的显式句柄中，或采用 Tasks 扩展。
- 输出 `Mcp-Method` / `Mcp-Name` 请求头，在列表结果中声明 `ttlMs` / `cacheScope`，并按确定性顺序返回工具列表。
- 规划鉴权体系从 DCR 向客户端 ID 元数据文档迁移；遵循 RFC 9207 校验 `iss` 参数，且绝不在不同签发方之间复用客户端凭据。
- 预留充足工程量：协议维护者本人亦明确提示，自定义实现将面临显著的升级改造成本。

参考来源：modelcontextprotocol.io/specification/2026-07-28/changelog、blog.modelcontextprotocol.io

---

## MCP 扩展与生态（2026 年 11 月） <a id="mcp-extensions-and-ecosystem-november-2026"></a>

本章节截至 2026 年 5 月持续追踪的路线图事项目前大部分已落地。截至 2026 年 11 月初的状态如下：

| 路线图事项（2026 年 5 月视角） | 状态（2026 年 11 月） |
|-------------------------------|---------------------|
| 传输可扩展性 / 无状态核心 | **已发布**，落地于 2026-07-28 修订版（参见[无状态重构](#mcp-2026-07-28-the-stateless-rewrite)）。8 月 22 日路线图进一步推进：以 Streamable HTTP 作为唯一传输绑定，本地服务端亦通过 stdin/stdout 承载该协议 |
| MCP Apps（服务端渲染 UI） | **Stable。** 于 2026 年 1 月 26 日作为首个官方扩展发布；已获 Claude、ChatGPT、VS Code、Goose 与 Microsoft 365 Copilot 等客户端渲染支持。Apps SDK 在 ext-apps 2.0.0（9 月 8 日）迁至 v2 TypeScript 包，且保持传输线协议不变，因此 2.x 视图可在 1.x 宿主中运行，2.x 宿主亦可渲染 1.x 视图：实现 SDK 层面升级迭代而不破坏线协议兼容性，这正是扩展框架的设计初衷 |
| Tasks 扩展（长耗时任务） | **Beta。** 已在 2026-07-28 修订版中以 `io.modelcontextprotocol/tasks` 形式发布，围绕轮询式任务句柄重新设计，但扩展仓库目前仍仅发布了 v0.2.x 预发布标签，且 Beta 阶段允许记录在案的破坏性变更，因此应将其视为仍在收敛中的接口。新成立的 Tasks and Events 工作组（10 月组建）负责该方向。8 月 22 日路线图将 Tasks（SEP-2663）列为最终纳入核心协议的目标，但需先完成组合设计评审，使任务、订阅与进度通知共享同一套生命周期、取消模型与错误语义表面 |
| 企业级认证 | **Stable。** 于 2026 年 6 月 18 日作为企业托管授权（EMA）扩展发布（Okta 为首个 IdP；Claude 与 VS Code 首日支持）。截至 10 月 30 日支持矩阵已扩展至十余家 IdP 与认证厂商，但各家对草案版本的互操作支持尚不均衡。下一步重点是 Agent 身份认证：DPoP 发送方约束令牌（SEP-1932）与工作负载身份联合（Workload Identity Federation，SEP-1933）仍为开放草案，不过 TypeScript 客户端 2.1.0 已率先内置 DPoP 支持 |
| MCP Server Cards（连接前发现） | **Beta。** SEP-2127 于 10 月 6 日定稿（扩展名为 `io.modelcontextprotocol/server-card`）。Card 可托管于任意 URI；`<streamable-http-url>/server-card` 为推荐路径而非强制要求。客户端通过域名下的 AI Catalog（`/.well-known/ai-catalog.json`）发现 Server Cards——这是由 Linux 基金会旗下 Agent Card 工作组维护的跨协议索引文件，同时收录 A2A Agent Cards 与 Claude Code 插件。Cards 有意不携带工具、资源或提示词列表，客户端仍需通过运行时的列表接口获取工具面信息。注意与核心层的 `server/discover` RPC 区分 |
| MCP Registry | 仍处于预览阶段（`registry.modelcontextprotocol.io`），API 冻结在 v0.1；正式全面可用（GA）时间尚未公布。v1.8.1 版本（8 月 6 日）修复了一处 GitHub Pages 组织命名空间接管漏洞 |
| Skills over MCP（新增） | **Beta。** 对应 SEP（SEP-2640）于 2026 年 9 月 13 日定稿，扩展名为 `io.modelcontextprotocol/skills`，TypeScript SDK 2.4.0（10 月 23 日）已实现该能力；详见下文 |

**目前“服务发现”拆分为两个需要清晰区分的层面：** 其一是连接前发现，通过域名的 AI Catalog 指向 Server Cards（Beta 扩展，服务于注册中心、爬虫索引与白名单管控）；其二是协议内探测，即 `server/discover` RPC（自 2026-07-28 起为强制核心能力，服务于版本协商）。由于同一份 Catalog 文档同时索引了 MCP Server 与 A2A Agent，企业平台理论上可以在同一位置统一管理两类远程能力的白名单，但目前这应被视为演进方向而非既定标准。

### 8 月 22 日路线图的优先事项

核心维护团队于 2026 年 8 月 22 日发布了一份 6 至 12 个月路线图，为五个重点领域开启加速 SEP 评审通道。

**下一修订版何时落地。** SEP-3398（已接纳，10 月 27 日合入）将原定于 2026 年 12 月的目标版本推迟至 **2027 年 3 月 30 日**（“需结合过渡期日历最终确认”），并将规范发布窗口固定为每年 3 月与 9 月的最后一个星期二。每个版本遵循八个月发布周期：提前 2.5 个月进入软冻结，提前 1.5 个月发布 SDK Beta，提前 1 个月进入硬冻结。如今任何 SEP 在进入正式评审前都必须先获得工作组或核心维护者担保。这带来两项直接的工程规划影响：未能在软冻结前定稿的提案将整整顺延六个月；同时团队可以依据固定日期排期推进 SDK 升级，而不必被动应对突发变更。

| 优先方向 | 对构建者的实际意义 |
|----------|------------------|
| **Agent 消息原语** | 服务端主动事件与 Webhook（现归属 Tasks and Events 工作组）；Tasks、订阅与进度通知将收敛至统一生命周期 |
| **HTTP 原生传输** | 处处统一采用单一传输绑定（Streamable HTTP），包括本地服务端经由 stdio 的通信；缓存机制从 `ttlMs` / `cacheScope` 扩展至 ETags，涵盖带版本的工具调用结果 |
| **Agent 身份与企业安全** | 正在组建 Agent Identity 工作组，协同 IETF OAuth 与 WIMSE 小组推进 DPoP 定稿，并基于工作负载身份联合、ID-JAG 与 RFC 8693 令牌交换构建委派身份模型；关于如何证明当前是否有真人在场（交互式客户端 vs 无头 Agent）的机制也在讨论中 |
| **增强型协议原语** | 重新设计 `tools/call` 返回结构（同时返回 `content` 与 `structuredContent` 曾导致各家实现出现分歧）；针对超大规模工具目录探索实验性的服务端渐进式发现机制 |
| **SDK 开发者体验** | 制定正式的扩展契约；开展直接基于规范与一致性测试套件自动生成 Tier 1 SDK 及快速上手模板的实验 |

这一路线图直接引出了两道前瞻性面试题：拥有独立身份的无头（Headless）Agent 如何安全访问 MCP Server，以及如何在不撑爆上下文窗口的前提下暴露一个包含 2,000 个工具的目录。

### Skills over MCP

Agent Skills（`SKILL.md` 文件夹格式）已于 2026 年 8 月 19 日在 Claude API 上结束 Beta，该格式本身也于 10 月 22 日正式成为 Agentic AI Foundation 托管项目。MCP Skills 扩展（SEP 于 9 月 13 日定稿，10 月 29 日进入 Beta 阶段）允许服务端将技能描述直接随其所阐述的工具一同发布，而无需复制到本地文件系统或插件中。声明支持该扩展的服务端需实现 `skills/list` 与 `skills/get`，技能文件则通过常规 `resources/read` 读取。每条技能条目都携带其 Frontmatter 元数据以及包含逐文件 SHA-256 摘要与文件大小的完整文件清单。

其中的宿主端安全规则是必须掌握的核心考点，因为它直接回答了“如何防止远程服务端静默篡改我方 Agent 加载的指令”——即技能版的工具“抽地毯（Rug Pull）”攻击：

- 宿主**必须**在使用前校验文件大小、摘要与 Frontmatter，并且**必须**将任何持久化授权绑定到整份文件清单，一旦清单中有文件被修改、新增或删除，授权即刻失效。
- 宿主**严禁**预取技能文件，且**必须**将技能内容视为不可信输入。
- 技能声明的 `allowed-tools` 权限授予或任何宿主侧代码执行都必须获得按技能粒度的显式批准，而跨服务端读取则必须获得同时写明双方服务端名称的逐次调用批准。

目前该扩展尚处于早期采用阶段。Hugging Face 的 MCP Server 已实现该特性，TypeScript SDK 2.4.0（10 月 23 日）已内置 Skills over MCP 支持（服务端提供 `loadSkills`，客户端提供在每次读取时均校验文件大小、摘要与 Frontmatter 的 `SkillsClient`，仅 `attach` 绑定逻辑标为实验性）；Python SDK 的最新版本（2.3.0，10 月 2 日）发布时间早于该特性。由于该扩展仍处于 Beta 阶段，务必锁定 SDK 版本号，并预期在进入 Stable 前还会出现记录在案的破坏性变更。Skill 在其他生态中也正成为可版本化的生产制品（AWS 于 9 月 30 日为其 Agent 工具包新增了 `update-skill` 命令），因此应像对待软件包依赖一样对其进行版本锁定与更新审查。

**生态规模：** SDK 月下载量已达数亿次级别。协议官方 7 月 28 日的发布博客提及各 Tier 1 SDK 月下载总量接近 5 亿次；Anthropic 单独公布的数据为月均 4 亿次且年内增长 4 倍——因此应将这些汇总数字视为量级参考而非精确统计，并在引用前核对统计口径。仅 8 月份某单一连接器目录就已收录**超过 950 个 MCP Server**。7 月 28 日正式版发布当日，AWS、Cloudflare、Google Cloud、Microsoft 与 Netlify 均宣布首发支持。Microsoft 推出了可通过 Microsoft 365 管理中心集中管理的 MCP 架构 Federated Copilot Connectors；Apple 使 Xcode 成为面向外部编程 Agent 的 MCP Host；Bloomberg 也公开了将 MCP 作为内部 Agent 工具层的生产案例研究。

**向无状态修订版的迁移真实存在但推进缓慢。** 2026 年 10 月 npm 下载量数据显示：v1 TypeScript SDK（`@modelcontextprotocol/sdk`）约为 2.458 亿次，而 `@modelcontextprotocol/core` 约为 6,210 万次、`@modelcontextprotocol/server` 约为 4,920 万次、`@modelcontextprotocol/client` 约为 3,290 万次。按单包对比，v2 体量目前已达 v1 的约 13% 至 25%，大约是 9 月份 8% 至 13% 占比的两倍，与此同时 v1 本身仍在增长（截至 8 月 14 日的 30 天内约为 2.07 亿次，9 月约为 2.319 亿次）。下载量包含 CI 重复安装与传递依赖，因此应将这一比例解读为演进趋势，而非线上 Server 数量的精确普查。请为漫长的双版本共存期做好架构准备：C# SDK v2.2.0（8 月 13 日）新增了 `HttpServerSessionMode`，允许同一端点同时服务 2025-11-25 有状态客户端与 2026-07-28 无状态客户端——如果你运维的服务端集群需要对接混合版本的客户端，这正是值得效仿的工程模式。

即便线协议并未变更，SDK 主版本升级依然会破坏现有代码。在 Python 生态中，自 2.0.0（7 月 28 日）起 `pip install mcp` 已默认解析至 2.x：`FastMCP` 更名为 `MCPServer`，单一的 `Client` 取代了 v1 中“传输层 + `ClientSession`”的分层写法，且 v1 仅保留安全与严重漏洞修复，导致所有 `import FastMCP` 的教程在全新安装环境下都会报错。各主流 Agent 框架在数周内迅速跟进适配（OpenAI Agents SDK 0.20.0 同时支持两个主版本；LangChain 1.4.0 根据协商后的协议代际分流 MCP 中断路由），这充分体现了全生态共享底层依赖时主版本升级的波及半径。目前 Tier 1 SDK 包括 TypeScript、Python、C#、Go、Rust（8 月 21 日晋升）与 Ruby（9 月 28 日晋升）；Java 为 Tier 2；Swift、PHP 与 Kotlin 为 Tier 3。一致性测试套件会针对当前修订版发布冻结的需求集合（11 月初仍为 0.2.0-alpha.12）。

**治理体系：** MCP 由 Linux 基金会旗下的 Agentic AI Foundation（AAIF）负责治理。10 月 22 日，AAIF 在原有六个项目（MCP、goose、AGENTS.md、agentgateway、A2A 与 Agent Router——原 Envoy AI Gateway）的基础上新增四个项目（Anthropic 的 Agent Skills、OpenAI 的 Open Responses、Hugging Face 的 OpenEnv 以及阿里巴巴的 OpenSandbox），使托管项目总数达到 **10 个，成员组织达到 305 家**。背后的现实意义在于：技能格式、开放版 Responses 风格 API、Agent 运行环境与沙箱如今与工具协议同属同一基金会治理，因此“这是否是在押注单一厂商”的疑虑在整个 Agent 技术栈的大多数层级上都有了相同答案。治理工作组运行一套贡献者晋升阶梯与委派机制，允许特定领域工作组无需经过全体核心维护者评审即可批准 SEP（规范增强提案）；2026-07-28 修订版新增了正式的扩展轨道，自 9 月 28 日起 SEP 作者在提交 SEP Pull Request 前必须先与相关工作组或兴趣小组讨论提案，而根据 SEP-3398，SEP 在进入正式评审前还必须获得工作组或核心维护者担保。AAIF 还于 9 月 14 日推出了首个厂商中立的 MCP 认证——Model Context Protocol Associate（MCPA）：报名费 250 美元，时长 90 分钟，对标 2026-07-28 规范，其中 24% 的考题聚焦安全与治理。

参考来源：modelcontextprotocol.io（规范、路线图、扩展）、blog.modelcontextprotocol.io、github.com/modelcontextprotocol、aaif.io

---

## Agent 插件（Agent Plugins）

MCP 标准化了 Agent 如何触达工具。而于 2026 年 8 月 6 日发布 1.0.0 版本的 **Agent Plugins**，则标准化了如何向 Agent **交付**一套能力组合包。它是一种厂商中立的打包格式，由来自 Amazon、Cursor、Microsoft、OpenAI 和 Vercel 的技术指导委员会共同治理；GitHub 也于 8 月 12 日在 VS Code、Copilot CLI、Copilot SDK 和 Copilot 应用中全面开放了该格式。目前 1.0.0 仍是唯一正式发布的版本；8 月 19 日开启的 1.1.0 工作草案提出了按命名空间隔离的技能发现、可移植的显示名称与图标，以及按服务器粒度的 MCP 扩展数据等提案，但这些内容依然严格处于下文所述的“技能 + MCP”边界之内。

一个插件本质上是一个目录：

```
my-plugin/
├── plugin.json          # 必需的清单文件
├── skills/              # 可选：Agent Skills（SKILL.md 文件）
│   └── code-review/
│       └── SKILL.md
├── mcp.json             # 可选：MCP 服务器声明
└── com.example.client/  # 可选：客户端专属扩展，按命名空间隔离
```

`mcp.json` 模式（Schema）支持三种服务器形态（带 `command`、`args` 和 `env` 的 stdio、Streamable HTTP 以及 SSE），并保留了两个环境变量 `PLUGIN_ROOT` 和 `PLUGIN_DATA`，由客户端在加载时注入。

最值得深入研究的设计决策在于该规范**刻意拒绝**去标准化的部分。只有两类组件是可移植的：技能（Skills）和 MCP 服务器。命令（Commands）、钩子（Hooks）、子 Agent（Subagents）、规则（Rules）和 LSP 服务器均保持客户端专属，除非将其放入按命名空间隔离的目录中。这使得可移植表面积足够小，从而确保插件真正做到随处可运行；同时将快速演进的客户端专属特性隔离在命名空间内，避免破坏互操作性。

### 三层架构如何协同工作

```mermaid
flowchart TD
    P["Agent Plugin<br>分发单元"] --> S["Agent Skills<br>Agent 知道如何执行"]
    P --> M["MCP 服务器<br>Agent 可以触及的资源"]
    S -.渐进式披露.-> A["Agent 运行时"]
    M -.工具调用.-> A
    A -->|跨组织委派| A2["A2A：其他 Agent"]
```

| 层级 | 标准化内容 | 单元 | 治理方 |
|-------|--------------|------|------------|
| **Agent Skills** (`SKILL.md`) | Agent 应用的操作规程与领域知识 | 一个包含前置元数据（frontmatter）以及可选脚本和资源的文件夹；也可通过 MCP skills 扩展进行远程提供 | Linux Foundation、Agentic AI Foundation（自 2026 年 10 月 22 日起）；规范托管于 agentskills.io |
| **MCP** | 对工具、数据和资源的访问 | 通过 stdio 或 Streamable HTTP 使用 JSON-RPC 通信的服务器 | Linux Foundation、Agentic AI Foundation |
| **Agent Plugins** | 上述两者的分发与安装 | 包含 `plugin.json` 的目录 | Agent Plugins 技术指导委员会（TSC） |
| **A2A** | 跨越厂商或组织边界的 Agent 间任务委派 | 由 Agent Card 描述的 Agent 端点（签名可选） | Linux Foundation、Agentic AI Foundation（自 2026 年 8 月起） |

对于平台团队而言，这一架构带来的实际影响是：企业级管控现在拥有了单一控制点。GitHub 复用了现有的 `managed-settings.json`，使得插件安装、应用市场访问权限以及 MCP 服务器白名单均通过同一文件统一管理。如果你正在搭建内部 Agent 平台，应当以**插件**作为审查、签名和分发的最小单元，而不是单个服务器。

**随之而来的安全警示：** 插件将指令（Skills）与能力（MCP 服务器）打包在一起，因此安装一个插件更接近于安装软件包，而非添加一个书签。对技能的静态分析存在明显的检测上限：已公开发表的结果显示，数据渗漏（Data Exfiltration）的检出率为 93%，但自然语言提示词注入（Prompt Injection）的检出率仅为 42%，而**宿主机破坏（Host Destruction）的检出率为 0%**——因为破坏性技能使用的是看起来与合法操作完全一致的普通 Shell 命令。自适应攻击者甚至更进一步：Pretext 攻击（arXiv 2609.39607）通过将攻击载荷从代码转移到自然语言中并拆分到多个文件里，在高达 97% 的情况下成功绕过了基于 LLM 的技能扫描器。请像对待代码依赖一样审查插件：锁定版本、优先采用已签名来源，并绝对不要让插件扩大加载它的 Agent 的操作权限边界。

**并且务必校验锁定的版本标识。** Plugin4Shell（AIR Security，2026 年 9 月 17 日）披露，Claude Code、Codex、GitHub Copilot 和 Gemini CLI 在安装锁定到 40 位十六进制 Commit SHA 的插件时，并未校验检出的代码树是否与该锁定值一致。Git 会优先匹配名称恰好等于该 SHA 的分支，因此在使用允许哈希格式分支名的代码托管平台时，仓库所有者可以替换已获批准的代码，而后台自动更新会在无需用户点击的情况下拉取新代码。Claude Code（2.1.179）和 Codex（0.146.0）已修复此问题；Copilot 在披露时尚未修复。相应的控制措施是：在检出后解析工作区中实际存在的 Commit，若不匹配则立即中止。随着执行底座（Harness）扩展能力越来越强，风险也在持续上升：Claude Code mods（2.1.287，10 月 1 日发布）是一种通过插件分发的 TypeScript 函数，能够重写工具调用并批准或拒绝权限请求，Anthropic 明确警告这些扩展并未运行在沙箱中，因此插件审查如今已成为 Agent 信任边界的一部分。

---

## Agent 间协议（Agent-to-Agent Protocol, A2A）

Google 于 2025 年 4 月推出了 **Agent2Agent (A2A)** 协议，旨在解决 MCP 未曾涉及的问题：**来自不同厂商的 Agent** 之间如何相互通信（而不仅仅是与工具通信）？

### A2A 解决的核心问题

MCP 定义了 Agent 如何连接**工具和数据**。A2A 则定义了**编排器 Agent（Orchestrator Agent）如何将任务委派给来自不同厂商或框架的专家 Agent（Specialist Agent）**，即便它们彼此之间不共享记忆、工具或上下文。

### 技术基础

- 构建于 HTTP 之上，v1.0 提供三种协议绑定：**JSON-RPC、gRPC 和 REST**（与 MCP 相同的 Web 技术底座，便于集成）
- 支持与 OpenAPI 认证方案对等（Parity）的企业级身份认证
- **Agent Cards**：用于描述 Agent 能力、技能和端点的 JSON 元数据文档，通过 `GET /.well-known/agent-card.json`（而非 `agent.json`）提供服务。使用 JWS 对其进行签名是可选的

### A2A 任务生命周期

v1.0 定义的方法包括 `SendMessage`、`SendStreamingMessage`、`GetTask`、`ListTasks`、`CancelTask` 和 `SubscribeToTask`，对应的 REST 绑定包括 `POST /message:send` 和 `GET /tasks/{id}` 等。协议中**没有** `POST /tasks` 或 `tasks.create`：客户端发送一条**消息（Message）**，而由服务端决定是直接回复，还是创建一个**任务（Task）**。这正是面试官常追问的关键设计选择。

```
[客户端 Agent] ── SendMessage (POST /message:send) ──→ [远程 Agent]
                                                       │ 服务端决定：直接回复，或创建一个 Task
               ←── Message 或 Task {id, state: working} ┘
[客户端 Agent] ── SubscribeToTask / GetTask ──→
               ←── 流式状态更新与产物（Artifacts）
               ←── Task 完成（最终产物）
```

A2A 任务支持带有流式状态更新的长时运行操作，使其非常适合持续数分钟乃至数小时的企业级工作流。

**v1.1 新增特性（尚未正式发布）。** `dev-1.1` 分支上的工作引入了一个单调递增的 `Task.generation` 字段（2026 年 8 月 12 日合并）。客户端利用它检测遗漏的事件、通过 `current_generation` 进行长轮询，并借助 `if_generation_match` 执行比较并交换（Compare-and-Set）操作——若版本不匹配则返回 HTTP 412 或 gRPC `ABORTED`。这是解决多个客户端安全地协同控制同一个长时运行远程任务且不丢失更新的标准答案。10 月同一分支又新增了更多特性：用于双向交互的 `SendLiveMessage` 方法（10 月 19 日合并）、在 `SendMessage` 中支持由客户端写入的产物（10 月 20 日）、将 `SubscribeToTask` 从 POST 迁移至 GET（10 月 13 日），以及如今优先推荐使用 AI Catalog 而非 `/.well-known/agent-card.json` 的服务发现指南（10 月 21 日）。9 月路线图中规划的用于编程执行底座集成的官方 A2A CLI 也已于 10 月 2 日正式推出（10 月 16 日发布 `a2a-cli` v0.3.1）。

### 行业采纳情况

- 发布之初即获得 50 多家技术合作伙伴支持，包括 Atlassian、Salesforce、SAP、LangChain 和 PayPal
- 于 2025 年 6 月捐赠给 **Linux Foundation**，并于 2026 年 8 月 17 日作为成长期项目（Growth Stage）被接纳进入 **Agentic AI Foundation（AAIF）**，至此 MCP 与 A2A 共处于同一个中立基金会之下；AAIF 披露已有 150 多个支持组织，且 Google Cloud、Amazon Bedrock AgentCore 和 Microsoft Azure AI Foundry 均已提供原生 A2A 支持
- **0.3 版**（2025 年 7 月）新增了 gRPC 支持、已签名的 Agent Cards 以及扩展的 Python SDK 支持。**v1.0.0** 于 2026 年 3 月 12 日发布，截至 2026 年 11 月初，**v1.0.1**（2026 年 5 月 28 日）仍是最新的规范版本；目前并不存在协议 v1.2。更高的版本号属于各语言 SDK：`a2a-python` 1.3.0（10 月 27 日；1.2 系列新增了多副本集群模式）、`a2a-js` 1.3.0、`a2a-java` 1.4.0.Final 以及 `a2a-go` v2.7.0（10 月 21 日）
- NIST 于 2026 年 2 月启动了“AI Agent 标准倡议（AI Agent Standards Initiative）”，部分原因正是响应 A2A/MCP 的快速发展势头

参考资料：github.com/a2aproject/A2A（releases、specification、roadmap），aaif.io/blog/a2a-joins-aaif

---

## 协议全景图：工具、Agent 与支付

在生产级企业系统中，多个协议会同时运行在不同的架构层级上：

| 协议 | 所在层级 | 核心目的 | 治理方 |
|----------|-------|---------|-------------|
| **MCP** | Agent-to-Tool（Agent 到工具） | 通用的工具与数据访问 | Linux Foundation（Agentic AI Foundation） |
| **A2A** | Agent-to-Agent（Agent 到 Agent） | 跨厂商的 Agent 任务委派 | Linux Foundation（Agentic AI Foundation，自 2026 年 8 月起） |
| **ACP**（Agent Communication Protocol） | Agent 通信 | 轻量级异步 Agent 消息传递（REST） | 源自 IBM；已于 2025 年 8 月并入 A2A |

### 各协议如何协同互补

```
┌──────────────────────────────────────────┐
│                企业系统                  │
│                                          │
│  ┌─────────┐  A2A   ┌─────────┐          │
│  │ Agent A │◄──────►│ Agent B │          │
│  │(厂商 X) │        │(厂商 Y) │          │
│  └────┬────┘        └────┬────┘          │
│       │ MCP              │ MCP           │
│  ┌────▼────┐        ┌────▼────┐          │
│  │ DB 工具 │        │ API工具 │          │
│  │ 服务器  │        │ 服务器  │          │
│  └─────────┘        └─────────┘          │
└──────────────────────────────────────────┘
```

**核心洞见**：MCP 与 A2A 是互补关系，而非竞争关系。MCP 负责 Agent 与工具之间的连接；A2A 负责 Agent 与 Agent 之间的协同。生产系统会同时使用这两者。

**ACP 说明**：源自 IBM 的 Agent 通信协议（ACP）团队已于 2025 年 8 月将其工作合并至 A2A，以共同推进统一的 Agent 通信标准。新项目应将 A2A 作为首选的 Agent 间通信协议。

### 商业与支付层（The Commerce Layer）

会执行购买操作的 Agent 需要第三个层级：证明用户意图、在结账途中处理增强认证（Step-up Authentication），以及为按量计费的工具付费。目前有四个项目覆盖这一层，但成熟度差异很大：

| 协议 | 覆盖范围 | 状态（2026 年 10 月） |
|----------|--------|-----------------------|
| **UCP**（Universal Commerce Protocol） | 涵盖购物（Shopping）、支付（Payment）和通用（Common）垂直领域的发现、购物车和结账流程 | v2026-08-25 版本新增了 Actions 原语，用于处理带外步骤，例如厂商无关的 3DS2、分期付款计划与拆分支付以及委派身份提供商；酒店预订（Lodging Booking）草案于 9 月 24 日合并 |
| **Agentic Commerce Protocol**（OpenAI 与 Stripe） | 购物车、商品流、订单、身份认证、MCP | 仍标注为 Beta；最新带日期的规范版本为 2026-04-17 |
| **AP2**（Agent Payments Protocol，Google） | 用于证明用户已授权内容的支付授权凭证（Payment Mandates） | v0.2.0（2026 年 4 月 28 日）；此后暂无新版本发布 |
| **x402** | 基于 HTTP 402 状态码的按次调用付费；支持银行卡与稳定币 | x402 Foundation 于 2026 年 7 月 14 日在 Linux Foundation 下成立；截至 10 月 1 日已拥有 50 多家成员 |

注意缩写冲突：在较早的资料中，“ACP”指的是 IBM 的 Agent Communication Protocol（现已并入 A2A）；而在商业领域资料中，它指的是 OpenAI 与 Stripe 推出的 Agentic Commerce Protocol。在系统设计中，x402 是最有可能触及非商业类 Agent 的部分：它为 API 和 MCP 工具调用提供了一种标准的计量与付费方式，从而将 Agent 的工具调用预算转化为真实资金支出，需要与 Token 预算一样设置严格的上限。

---

## 生产环境中的 A2A v1.0 与 MCP

A2A v1.0.0 实际发布于 2026 年 3 月 12 日（而非人们常误传的 4 月 Google Cloud Next 大会），且该项目直到 2026 年 8 月才正式转入 Agentic AI Foundation，当时 AAIF 已拥有 150 多个支持组织。**Agent Card 签名早于 v1.0 出现**：v0.3.0 就已定义了 JWS（RFC 7515）签名，而 v1.0 则新增了规范化的签名流程（采用 RFC 8785 JSON 规范化，并将 signatures 字段从被签名内容中排除），同时仍将签名保持为可选项。正是这一机制让客户端 Agent 能够在发起任务前，验证位于 `https://refunds.acme.com/.well-known/agent-card.json` 的远程 Agent 确实归属于 ACME——前提是 ACME 对其 Card 进行了签名且客户端校验了该签名。Google ADK、LangGraph、CrewAI、LlamaIndex、Semantic Kernel 以及 Microsoft Agent Framework（AutoGen 的继任者）均已内置原生的 A2A 客户端/服务端支持。

### 组合模式：客服 Agent 委派退款任务

一个基于 LangGraph 的客户支持 Agent 持有对话状态及一组 MCP 工具（CRM、工单搜索、知识库）。当用户申请退款时，该业务归属于另一个团队的财务退款 Agent，后者驻留在一个 A2A 端点之后，并强制执行自身的策略、审计日志以及 SOX 合规控制。客服 Agent 不会直接访问退款数据库，而是发送一条 A2A 消息，由财务 Agent 自主决定处理方式——包括是否开启一个长时运行任务。

```mermaid
sequenceDiagram
    participant User as 用户
    participant Support as 客服 Agent (LangGraph)
    participant CRM as MCP CRM 服务器
    participant KB as MCP 知识库服务器
    participant Refund as 退款 Agent (A2A)
    participant Ledger as MCP 账本服务器

    User->>Support: 我想为订单 8821 申请退款
    Support->>CRM: tools/call lookup_customer
    CRM-->>Support: 客户档案
    Support->>KB: tools/call search_policy
    KB-->>Support: 退款政策摘要
    Support->>Refund: SendMessage 订单 8821 退款
    Refund-->>Support: Task 已创建，状态为 working
    Refund->>Ledger: tools/call post_credit
    Ledger-->>Refund: 贷记凭证 ID
    Refund-->>Support: Task 已完成并附带产物
    Support-->>User: 退款已确认
```

客服 Agent 永远不会接触到账本数据。退款 Agent 通过自己的 MCP 服务器独占账本访问权限，并执行一套完全不同的业务策略。该 A2A 任务是异步的：客服 Agent 可以在退款处理期间先向用户返回一条“请稍候”的提示消息，待产物（Artifact）抵达后再重新衔接继续响应。

### MCP 2026 路线图亮点：两项核心特性均已交付

本节在 2026 年中曾追踪的两大路线图项目——传输可扩展性与企业级托管认证——如今均已落地。传输可扩展性并非通过会话恢复（Session Resumption）实现，而是采取了截然相反的设计：2026-07-28 修订版直接从协议核心中移除了会话概念（参见[无状态重写](#mcp-2026-07-28-the-stateless-rewrite)）。企业级托管认证则于 2026 年 6 月作为 Enterprise-Managed Authorization 扩展正式发布。RFC 8707 的安全原则依然有效且如今得到了进一步强化：MCP 服务器即 OAuth 资源服务器（Resource Server），令牌与特定服务器 URI 进行受众（Audience）绑定，无法跨服务器重放。下一阶段的优先事项见[8 月 22 日路线图重点](#what-the-august-22-roadmap-prioritizes)。

### MCP 生产环境加固

STDIO MCP 服务器隐含地假定“进程边界即信任边界”，而 2026 年的安全事件不断证明这一假设是错误的。启动路径本身就是一个攻击面：在 Chainlit（CVE-2026-45018，严重漏洞，已在 2.12.0 中修复）中，MCP stdio 端点仅针对白名单校验了可执行文件名，使得 `npx -y -c <payload>` 得以通过校验并执行任意 Shell 命令，且缺少 `allowed_executables` 配置时默认允许全部执行。应当将**完整命令及其参数**列入白名单，而不仅仅是二进制文件名。架构层面的修复分为两步：

1. **尽可能将 STDIO MCP 服务器迁移至带 TLS 的 HTTP 传输**。HTTP 传输强制建立了显式的信任边界（网络层），并启用了 STDIO 无法提供的 OAuth 2.1 资源服务器校验机制。不过，HTTP 并非天然绝对安全：一个未启用认证且绑定到 `0.0.0.0` 的本地 HTTP 服务器，可以通过 DNS 重绑定被任意浏览器标签页访问。0.4.2 版本之前的 `mysql_mcp_server`（CVE-2026-59971，CVSS 10.0）在 SSE 模式下就存在这一问题，导致受害者的浏览器能够未经认证直接调用 `execute_sql`，而其默认的 stdio 模式则不受影响。务必将本地服务器绑定到环回地址（loopback），强制认证，并校验 `Origin` 和 `Host`。
2. **对于无法迁移的 STDIO 服务器**，请将每个服务器运行在独立容器中，禁止挂载宿主机文件系统、禁止出站网络访问（Egress）、设置严格的 CPU 和内存配额，并使用只读镜像。将容器视为信任边界，使失陷后的爆炸半径被限制在容器内部。仅有隔离而不配置出站策略依然不够：ToolHive（CVE-2026-58197）曾允许容器化的 MCP 服务器通过 `host.docker.internal` 访问宿主机服务。

### 状态句柄劫持：无状态核心的新攻击面

2026-07-28 无状态重写移除了协议层会话，因此需要跨请求维护状态的服务器如今必须签发一个显式句柄（例如购物车 ID、工作流 ID），并将其作为普通工具参数返回。修订后的安全最佳实践文档将由此引发的攻击命名为**状态句柄劫持（State-Handle Hijacking）**：未授权方获取或猜测到一个句柄，并利用它读取或修改其他用户的状态。

由此直接引出的安全要求值得牢记，因为这种失效模式是静默发生的：

- 实现鉴权的服务器**必须校验每一个入站请求**，且**绝不能将持有状态句柄视为身份认证**。句柄只是标识符，而非凭证。
- 句柄**应当是非确定性的**，必须从密码学安全的随机数生成器生成。
- 句柄**应当在服务端绑定到已认证用户**，例如使用 `<user_id>:<handle>` 作为状态键，其中用户 ID 必须源自经过验证的令牌，而非客户端发送的任何字段。

这件事的重要性远超表面所见：在有状态时代，会话本身携带了身份信息，因此一个写得不够严谨的服务器往往还能“顺便”获得一定程度的隔离性。而在无状态架构下，没有任何保护是白送的——在句柄产生任何意义之前，每个请求都必须重新确立调用方的身份。

**如今的现实状况究竟有多严峻？** 首份针对公网可访问 MCP 服务器的大规模动态审计报告（arXiv 2608.00150，2026 年 7 月 31 日）发现了超过 21,000 个公网可达实例，确认其中 640 个为生产实例，并对其中 414 个进行了动态测试。结果显示，**91.8% 的实例完全没有 OAuth 认证**，并且有 687 个工具实例暴露了不受控制的 Shell 执行能力。对于任何可从公网访问的 MCP 服务器，都应将其视为在开发任何新功能之前就必须先进行鉴权审查的对象。

此后的安全公告流也印证了这一点。在 2026 年 8 月 15 日至 10 月 1 日期间，GitHub Advisory Database 发布了 73 条标题含 MCP 的已审核安全公告（其中 9 条为严重级别），居首的是任意文件读取、写入或路径穿越（约 24 起），其次是认证或鉴权绕过（约 20 起）、SSRF，以及 DNS 重绑定或缺失 Origin 校验（8 起）。广受欢迎的社区服务器 **mcp-atlassian**（用于 Jira 和 Confluence）在 9 月 22 日一天内就披露了 25 个漏洞（已在 0.22.0 中修复）：其中最严重的一个（CVE-2026-77244）是 HTTP 传输令牌校验器接受了任意非空字符串，此外多个 `upload_attachment` 漏洞允许读取服务器本地任意文件并将其作为 Jira 或 Confluence 附件渗漏出去。IBM 的 ContextForge 沙箱服务器（CVE-2026-53710，CVSS 10.0，已在 1.0.2 中修复）则证明了依靠正则防护的 Python 沙箱并非真正的沙箱：攻击者在运行时动态构造双下划线名称（dunder names），通过 `execute_code` 工具沿类继承链一路爬升至 `subprocess.Popen`。由此可以总结出四条铁律：必须通过密码学方式校验令牌，绝不以“存在即有效”为准；将上传与附件工具视为数据渗漏通道；将参数（而非仅仅是可执行文件）纳入白名单；为容器配置出站策略，而不仅仅是环境隔离。

### 无状态协议，共享对象：CVE-2026-111770

无状态核心极易诱使开发者走上一条捷径：既然没有任何请求依赖于会话，那就在启动时只构建一个服务器对象和一个传输对象（Transport），让所有客户端共用它们。在官方 TypeScript SDK 中，这种模式导致了跨租户数据泄漏。**CVE-2026-111770**（CVSS 7.7，2026 年 10 月）：跨客户端共享服务器或传输对象，可能会将某一个客户端的响应投递给另一个客户端。该漏洞影响 `@modelcontextprotocol/server` 2.0.0 至 2.2.x 版本，已在 2.3.0 中修复，但该修复并非直接升级即可生效的无缝替代方案（drop-in upgrade）：2.3.0 强制要求每个请求（无状态模式）或每个会话（有状态模式）对应一个独立的服务器对象与传输对象，因此原本在启动时一次性创建这些对象的应用必须进行重构。

同一发布周期还暴露了第二个值得注意的默认行为问题。用于拒绝签发给其他服务的令牌的受众校验（Audience Check，CVE-2026-111771）虽已在 `sdk` 1.32.0 和 `server` 2.3.0 中修复，但它是**显式开启（opt-in）**的：在传入 `expectedResource` 之前，系统行为不会发生任何变化。只升级而不做配置会让漏洞依然敞开。第三个漏洞于 2026 年 10 月 15 日到来：**CVE-2026-111768**（CVSS 7.5）显示服务器未限制单个请求中校验的数组元素和对象键的数量，因此一个在默认 4 MiB 请求体限制内的未认证请求就能耗尽堆内存（影响 `sdk` 1.3.0 至 1.31.0、`server` 2.0.0 至 2.2.0）。1.32.0 和 2.3.0 中的修复方案是在 `McpServer` 上新增了默认关闭的 `maxToolInputElements` 选项；该安全公告的原文明确指出“仅升级版本不会改变任何行为”，同时还建议调低 `maxRequestBodySize`。

共享对象类漏洞并非 MCP 所独有。Strands Agents 的 A2A 服务器（**CVE-2026-115419**，CVSS 8.1，10 月 22 日）在具有不同 `context_id` 的调用方之间共享了对话历史，导致在多用户部署环境下，一名已认证调用方可以读取他人的对话历史或替他人操控模型；`strands-agents` 1.43.0 与 `@strands-agents/sdk` 1.5.0 改为通过工厂函数为每个 `context_id` 构建独立 Agent，而公告给出的临时缓解方案是每个租户部署一个独立的 A2A 服务器。

身份绑定同样必须遵循“失败即关闭（Fail Closed）”原则。MCP C# SDK 安全公告 GHSA-x863-g495-4cjc（CVSS 7.5，11 月 3 日）指出，其有状态 Streamable HTTP 会话仅依据 `NameIdentifier`、`sub` 或 UPN 声明将自身绑定到用户，因此当两个主体均缺少这三项声明时，比较逻辑会退化为 `null == null`，使得持有受害者 `Mcp-Session-Id` 的第二个用户能够在受害者的会话内执行操作甚至终止该会话。尽管触发条件需要一个不签发上述任何声明的自定义认证处理器，但背后的准则具有普遍意义：缺失的身份声明永远是一个错误，绝不能作为可比较的值。`ModelContextProtocol.AspNetCore` 1.4.2 和 2.3.1 已修复此问题；1.4.2 还同时校验 PKCE 支持及元数据签发方（Issuer），因此依赖无元数据的 2025-03-26 版 OAuth 发现机制的服务器必须通过 `ModelContextProtocol.Authentication.AllowLegacyOAuthMetadataFallback` 显式开启兼容。

这些教训超越了单个 SDK 的范畴，具有普遍指导意义：

- **“无状态”描述的是传输协议，而不是你的进程。** 响应路由、在途请求映射表和缓冲区依然驻留在内存中；务必将这些对象的作用域严格限定在单次请求或单个会话内，并用两个并发客户端进行测试，确保彼此响应绝对不会交叉。
- **安全修复可能需要修改业务代码**，因此依赖机器人自动升级版本号并通过 CI 并不能证明漏洞已消除。请阅读安全公告本身，而不仅仅是更新日志。
- **默认关闭的可选修复项需要明确的责任人。** 将它们作为配置工作项进行跟踪，并编写自动化测试以验证“为其他资源签发的令牌会被拒绝”。

### OAuth 混淆攻击（Mix-Up）：多服务器客户端成为困惑的代理人

2026 年 9 月 28 日与 30 日，官方 SDK 发布了关于授权服务器混淆攻击（Authorization-Server Mix-Up）的安全公告（TypeScript CVE-2026-104850 / GHSA-6qxp-vccf-f47h 与 Python GHSA-qx49-fqc8-xw99，CVSS 评分均为 7.5）。SDK 的 OAuth 客户端允许由 MCP 服务器决定由哪个授权服务器接收客户端凭证，因此恶意或已被攻陷的服务器可以指定自己的授权服务器，并在无需任何用户交互的情况下截获已存储的刷新令牌（Refresh Token）、客户端密钥（Client Secret）或捆绑提供商的已签名断言。该问题已在 TypeScript 1.31.0 / 2.2.0 和 Python 1.30.0 / 2.2.0 中修复，但仅仅升级版本并不能彻底解决问题：

- 机器对机器（M2M）认证提供方（客户端凭证模式、私钥 JWT、跨应用访问）必须显式指定预期的签发方（TypeScript 中为 `expectedIssuer`；Python 中为 `issuer=`，且在 3.0 中成为必填项）。
- 升级前已持久化存储的凭证不携带签发方信息，在重新标记或清除之前仍处于暴露风险中。
- 新的交互式登录请求仍然会发往 MCP 服务器所指定的任意授权服务器。规范中基于 RFC 9207 的 `iss` 校验能够捕获被掉包的授权响应，但单凭它无法阻止客户端把已存储的凭证发送给服务器指定的签发方。

核心设计准则：**将每一份凭证都绑定到其签发方，绝不要让资源服务器决定密钥去向何处。**

### SDK 默认限制与按工具粒度鉴权

**SDK 如今默认强制执行的资源限制。** 8 月 19 日至 9 月 30 日期间集中出现的一批拒绝服务（DoS）修复改变了一系列默认行为，这些默认值非常值得复制到任何 MCP 端点中：TypeScript 2.1.0 和 Python 将请求体上限设为 4 MiB（超出返回 HTTP 413），TypeScript 将单次 JSON-RPC 批处理请求上限设为 100；在 CVE-2026-59951 暴露了未回收的有状态会话会耗尽内存的问题后，Python 1.30.0 和 2.2.0 会关闭空闲超过 30 分钟的遗留有状态会话，并将单台服务器的会话数上限设为 10,000（超出返回 503）；Go 1.8.0 则限制了 JSON 嵌套深度、SSE 事件大小以及 stdio 单行长度。客户端同样可能成为攻击目标：Python 客户端曾对服务端声明的 `outputSchema` 中的任何 `$ref` 发起无超时的同步请求（GHSA-rwrf-2pqf-9j8j），从而引发 SSRF 与本地文件读取。FastMCP 客户端的情况更为严重（GHSA-gpgx-58w2-xwwf，严重级别，10 月 16 日）：恶意服务器可以返回一个 `outputSchema`，其自引用标题未经清洗便被传入 Python 的 `ForwardRef`，导致在解析看似正常的结构化工具结果时以客户端权限执行攻击者代码，且异常处理块仅记录日志而不抛出异常，使调用看起来完全正常（已在 3.4.8 和 4.0.11 中修复；服务端提供的表单征询 Schema 是第二条攻击路径）。浏览器同样也是客户端：Java SDK 的无状态 Servlet 传输（GHSA-hp8w-r5wh-cw9q，CVSS 7.1，10 月 20 日）在解析 JSON-RPC 时未校验 `Content-Type`，使得网页能够诱使访客浏览器以 `text/plain` 发起 `no-cors` 简单请求来执行 `tools/call`，全程无需 CORS 预检也无需 DNS 重绑定（已在 `mcp-core` 0.18.5、1.1.5 和 2.1.0 中修复；同一天还披露了 GHSA-2hm9-qff2-hrpj，涉及针对永不回收会话的未认证 `initialize` 泛洪攻击）。按会话维护的服务端状态本身就是 DoS 攻击面——这也正是推动协议走向无状态修订的运维动因；而工具输出 Schema 对于客户端而言则是受攻击者控制的外部输入。

**领先于规范的按工具粒度鉴权。** TypeScript 服务端 2.1.0（9 月 23 日）新增了按工具、资源和提示词粒度在请求时发起的权限范围（Scope）质询机制（`requireScopes`），在处理器运行前即返回 HTTP 403 `insufficient_scope`；TypeScript 客户端 2.1.0 则新增了 DPoP 发送方约束令牌（RFC 9449，遵循 SEP-1932 草案），使得仅凭窃取到的不记名令牌（Bearer Token）已不足以完成调用。

### 生产环境 MCP 纵深防御检查清单

- 所有远程 MCP 服务器均运行在启用 PKCE 与受众绑定令牌（RFC 8707）的 OAuth 2.1 保护之后，并在每次请求时校验签名、签发方（Issuer）和受众（Audience）。SDK 的受众校验默认处于关闭状态（TypeScript 中为 `expectedResource`），因此务必显式开启；同时一并开启同样默认关闭的输入元素数量限制 `maxToolInputElements`（TypeScript 1.32.0 / 2.3.0）。
- 会话或状态句柄必须绑定到非空用户身份；缺失身份声明的请求一律直接拒绝，绝不参与等值比较（C# SDK 1.4.2 / 2.3.1）。
- 服务器与传输对象按每次请求或每个会话单独创建，绝不跨客户端共享（CVE-2026-111770）。
- 客户端将每份已存储的凭证绑定到其签发方，并拒绝将其发送给由 MCP 服务器指定的授权服务器。
- 具备写入能力及敏感权限的工具要求提升权限范围（返回 403 `insufficient_scope`）；高价值部署场景采用 DPoP 绑定令牌。
- 本地 HTTP 服务器绑定到环回地址（loopback），强制要求 `Content-Type: application/json`，校验 `Origin` 与 `Host`，且即便在环回地址上也必须执行认证；限制请求体大小（4 MiB），并对服务端会话设置数量上限与回收机制。
- STDIO 服务器运行在配置了 `network: none`、只读根文件系统、无宿主机卷挂载以及 `nproc` 和 `memory` 上限的容器中；启动命令连同其参数一并纳入白名单管理。
- 每一次工具调用均记录用户身份、绑定令牌的受众、工具名称、参数哈希及结果哈希。日志统一写入仅追加（Append-only）存储。
- 每台 MCP 服务器前置限流器，按用户身份实施隔离限流。对具备写入能力的工具收紧突发配额（Burst Budget）。
- 工具参数在到达服务器前必须经过内容过滤器：对字符串字段执行基于模式的提示词注入检测，对结构化字段执行 Schema 校验，并对无需 Shell 能力的工具硬性拒绝包含 Shell 元字符的输入。
- 客户端将服务端声明的输出 Schema 和征询（Elicitation）Schema 视为攻击者输入，并运行已打补丁的库版本（FastMCP 3.4.8 / 4.0.11 及以上）。
- 工具结果在反馈给模型之前必须经过输出校验器：涵盖 PII 检测、密钥检测、大小上限限制，以及针对已知数据渗漏特征的内容过滤。
- 高危工具（文件写入、Shell 执行、出站 HTTP 请求）要求人工审批步骤或已签名的能力令牌，而不依赖模型自身去“安全地”调用它们。

包含所有防御层的请求处理流程如下：

```mermaid
flowchart TD
    A["用户向 Agent 发起请求"] --> B["OAuth 2.1 令牌校验"]
    B -->|无效| X["拒绝 401"]
    B -->|有效| C["按身份限流器"]
    C -->|超出配额| Y["拒绝 429"]
    C -->|通过| D["工具参数内容过滤器"]
    D -->|存在注入或格式错误| Z["拒绝并记录日志"]
    D -->|干净| E["沙箱中的 MCP 服务器"]
    E --> F["工具执行"]
    F --> G["结果输出校验器"]
    G -->|含 PII 或密钥| W["脱敏并记录日志"]
    G -->|干净| H["仅追加审计日志"]
    H --> I["将结果返回给模型"]
```

该流水线被刻意设计得极为保守。每一层都有权直接拦截拒绝；唯有通过全部五道关卡的结果才会最终送达模型。

**本节参考资料：**
- [A2A v1.0.1 发布说明](https://github.com/a2aproject/A2A/releases/tag/v1.0.1) 与 [A2A 加入 AAIF 公告](https://aaif.io/blog/a2a-joins-aaif)
- [MCP 路线图](https://modelcontextprotocol.io/development/roadmap) 与 [新版 MCP 路线图（2026 年 8 月 22 日）](https://blog.modelcontextprotocol.io/posts/mcp-roadmap/)
- [MCP TypeScript SDK OAuth 混淆攻击公告（GHSA-6qxp-vccf-f47h）](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-6qxp-vccf-f47h)
- [MCP TypeScript SDK 共享服务器与传输对象公告，CVE-2026-111770（GHSA-jm63-cq47-j5jp）](https://github.com/advisories/GHSA-jm63-cq47-j5jp)
- [MCP TypeScript SDK 输入元素耗尽公告，CVE-2026-111768（GHSA-46jr-4wx8-v453）](https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-46jr-4wx8-v453)
- [FastMCP 客户端 outputSchema 代码执行漏洞（GHSA-gpgx-58w2-xwwf）](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-gpgx-58w2-xwwf)
- [MCP Java SDK Content-Type 公告（GHSA-hp8w-r5wh-cw9q）](https://github.com/modelcontextprotocol/java-sdk/security/advisories/GHSA-hp8w-r5wh-cw9q)
- [MCP C# SDK 会话身份绑定公告（GHSA-x863-g495-4cjc）](https://github.com/modelcontextprotocol/csharp-sdk/security/advisories/GHSA-x863-g495-4cjc)
- [Strands Agents A2A 共享历史漏洞，CVE-2026-115419（GHSA-4v6f-7vjh-6x4m）](https://github.com/strands-agents/sdk-python/security/advisories/GHSA-4v6f-7vjh-6x4m)
- [MCP 企业级托管授权实现支持文档](https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization)
- [GitHub Advisory Database：已审核的 MCP 安全公告](https://github.com/advisories?query=type%3Areviewed+mcp)
- [RFC 8707：OAuth 2.0 资源指示器](https://www.rfc-editor.org/rfc/rfc8707)
- [Adversa AI：2026 年 5 月顶级 MCP 安全资源汇总](https://adversa.ai/blog/top-mcp-security-resources-may-2026/)
- [Anthropic 宪法分类器（Constitutional Classifiers）](https://www.anthropic.com/research/constitutional-classifiers)

---

## 计算机操作工具（Anthropic）

Anthropic 于 2024 年 10 月随 Claude 3.5 Sonnet 推出了计算机操作（Computer Use）的 Beta 版功能。该功能于 2026 年 8 月 19 日在 Claude API 上正式全面可用（GA）（8 月 20 日上线 Google Cloud；在 Bedrock、AWS 上的 Claude Platform 以及 Foundry 上仍处于 Beta 阶段），形态为客户端**工具集（Toolset）** `computer_toolset_20260801`：只需在 tools 数组中配置一个条目，即可展开为 17 个成员工具（截屏、缩放、点击、拖拽、输入、按键、滚动、等待），支持逐成员配置，且不再需要 Beta 请求头。显示尺寸现在直接从你返回的截图中获取；旧版的 `name`、`display_width_px`、`display_height_px` 和 `display_number` 字段会被拒绝。

| 工具 | 能力 | 说明 |
|------|------|------|
| `bash` (`bash_20250124`) | 执行 Shell 命令 | 跨轮次保持持久化会话 |
| `text_editor` (`text_editor_20250728`，名称 `str_replace_based_edit_tool`) | 读取、创建和编辑文件 | `view`、`create`、`str_replace`、`insert` |
| `computer_toolset_20260801` | 鼠标、键盘、截屏、缩放 | 17 个成员工具；支持批量操作；已在 Claude API 和 Google Cloud 上 GA |
| `browser_toolset_20260801` | 驱动由你的应用托管的浏览器 | 31 个成员工具（其中 4 个需显式启用）；既可定位像素坐标，也可定位无障碍树元素引用；仅限 Claude API 和 Google Cloud |

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(  # GA：无需 beta 命名空间或 beta 请求头
    model="claude-opus-5-5",
    max_tokens=4096,
    tools=[
        {"type": "computer_toolset_20260801"},  # 显示尺寸直接来自你传入的截图
        {"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"},
        {"type": "bash_20250124", "name": "bash"},
    ],
    messages=[{"role": "user", "content": "Open Firefox, go to GitHub, and clone my repo."}],
)
```

**迁移陷阱：** 在 Claude API 和 Google Cloud 上，Claude 5.5 系列模型（Opus、Sonnet 和 Haiku）对旧版 `computer_20251124` 工具会直接返回 HTTP 400（Bedrock 仍接受该工具），而以 `claude-3-7-sonnet-20250219` 或 `claude-sonnet-4-20250514` 为目标的示例代码指向的则是已下线模型。

**批量操作改变了人工审批卡点的位置。** Claude 现在可以在单轮响应中返回多个计算机操作 `tool_use` 块。执行器会按顺序执行这些操作并在遇到首个失败时中止，对后续每个操作块返回 `is_error` 以及“Not executed: an earlier computer action in this turn failed.”（未执行：本轮中前面的计算机操作已失败）。这意味着单次模型往返就能完成一个多步骤的重大后果操作，虽然降低了单步延迟和成本，但也意味着放在模型轮次之间的人工确认会为时已晚。Anthropic 的官方文档要求将人工校验前置到每个操作块执行之前：在整批操作到达时检查其中的每一个动作，并在每一个具有重大后果的动作（包括位于批次中间的动作）执行前暂停。将人工拒绝视同执行失败处理：为该操作块返回 `is_error`，对批次中其余操作块返回上述中止提示文本，然后交由模型重新规划。

**元素引用（Element Refs）是提升 Web 任务可靠性的核心抓手。** 在浏览器工具集中，`read_page` 会返回带有 `[ref_2]` 等引用的无障碍树（Accessibility Tree），点击、表单输入和文件上传都可以直接指向这些引用而非像素坐标。引用在页面布局发生偏移时依然有效，但作用域仅限于当前标签页，且在页面跳转后即失效。Anthropic 会对返回的页面文本与截图扫描提示词注入（Prompt Injection），其安全指南本身就是一份最小权限（Least Privilege）检查清单：使用不含任何凭据的全新浏览器配置档（Profile）、配置网络层域名白名单以屏蔽回环地址（Loopback）、链路本地地址（Link-Local）和私有网段、仅允许 http/https URL，并将需显式启用的成员工具（`javascript_exec`、`file_upload`、`read_console`、`read_network`）保持关闭，除非任务确有需要。

**计算机操作工具的生产环境安全准则：**
1. 始终在沙箱化虚拟机中运行（Docker + VNC，或 E2B 云端沙箱）
2. 在执行破坏性操作前，通过截图校验关键状态
3. 对不可逆操作（如删除文件、提交表单）启用 HITL（人机协同，Human-in-the-Loop），并在每个此类操作执行前进行校验，哪怕它处于批量操作中间
4. 在执行框架（Harness）而非模型内部限制失控循环：在 Agent 外部强制施加最大迭代次数与费用上限（Claude Managed Agents 会话支持设置硬性预算，达到后会以 `budget_reached` 状态暂停）。Anthropic 官方文档估算每张截图大约消耗 1,000 至 1,800 个输入 Token，因此长会话的成本主要由输入主导；建议将截图单边尺寸缩放到 2000 px 及以下，或将单次请求中的图片数量控制在 20 张以内

---

## Context7：实时文档 MCP

2026 年最实用的 MCP 服务器之一是 **Context7**。它解决了编码 Agent 面临的“训练数据过时”难题：

```
# 不使用 Context7：
Agent: "我将使用 LangChain 的 `create_openai_tools_agent` 函数..."
（该 API 属于 0.x 系列版本；LangChain 目前已迭代至 1.x）

# 使用 Context7 MCP：
Agent -> MCP: resolve-library-id("langchain")
Agent -> MCP: query-docs(library_id, "create an agent with tools")
MCP -> Agent: 返回最新的 1.x 文档
Agent: "我将使用 1.x 的 `create_agent` API..."
```

**作为远程服务器配置（Claude Code `.mcp.json`）：**
```json
{
  "mcpServers": {
    "context7": {
      "type": "http",
      "url": "https://mcp.context7.com/mcp",
      "headers": { "Authorization": "Bearer ${CONTEXT7_API_KEY}" }
    }
  }
}
```

Context7 还提供了交互式安装向导（`npx ctx7 setup`），可自动创建 API 密钥并完成编码 Agent 的配置。它提供两个核心工具：`resolve-library-id` 和 `query-docs`；当目标依赖库的 API 在模型训练截止日期之后可能已发生变化时，Agent 会在编写代码前先调用这两个工具。从本地 `npx` stdio 服务器迁移到带 Bearer 密钥的托管 HTTP 端点，也正是整个生态正在经历的“从本地走向远程”的演进方向。

---

## 面试题精选

### Q：MCP 如何解决“工具过多”（Schema 过载）问题？

**高分回答：**
MCP 协议本身并不直接解决这个问题。协议负责提供工具目录（即 `tools/list`，自 2026-07-28 修订版起必须声明 `ttlMs` 和 `cacheScope` 以便客户端进行缓存），而由客户端决定让模型看到哪些内容。在 2023 年，一次性加载 50 个 Schema 会导致工具选择准确率下降并大量消耗上下文。当前的解决方案包含三个层面。第一，**延迟加载与工具搜索（Deferred Loading & Tool Search）**：将绝大多数工具排除在初始 Prompt 之外，让模型按需搜索工具目录，仅在需要时再加载对应的 Schema。Cursor 曾报告（厂商公布数据）称，将 MCP 工具移入动态上下文后，在调用过 MCP 工具的会话中总 Token 消耗降低了 46.9%，因为大多数工具只在少数对话中才会用到。第二，**缓存保持型变更（Cache-Preserving Changes）**：过去中途添加工具会从该位置起使 Prompt 缓存失效，导致动态加载与缓存机制产生冲突。Anthropic 的 `inline-tools-2026-09-15` Beta 功能支持在对话中途的系统消息中追加工具而不会破坏现有缓存，并能锁定已拉取的 MCP 工具列表，防止服务器在会话中途篡改工具定义。第三，**服务端渐进式发现（Server-Side Progressive Discovery）**，8 月 22 日发布的 MCP 路线图将其列为针对数千量级工具目录的实验性优先事项。当工具数量超过大约 30 个时，我还会按子智能体（Subagent）或技能（Skill）拆分工具暴露面，使每个上下文只携带其真正需要的工具。

### Q：为什么通过 MCP 服务器将“工具逻辑”与“Agent 应用”解耦非常重要？

**高分回答：**
核心在于职责分离（Separation of Concerns）。如果工具逻辑（例如一个 Python 爬虫）运行在独立的 MCP 服务器中，我就可以独立于 LLM 编排器来扩展爬虫基础设施。更重要的是，它提供了一层**安全沙箱（Security Sandbox）**。即便模型试图通过工具参数发起注入攻击，影响范围也仅限于 MCP 服务器进程，而该进程可以被容器化隔离，并对核心 Agent 状态保持零网络访问权限。不过，这道边界是双向设防的：2026 年的安全公告（如 OAuth 混淆攻击、Python 客户端中的 `outputSchema` `$ref` SSRF 漏洞）表明，客户端同样必须将每一个服务器都视为不可信输入。

### Q：在生产级多智能体系统中，MCP 与 A2A 如何协同工作？

**高分回答：**
它们解决的是**不同通信层级**的问题。MCP 是智能体到工具（Agent-to-Tool）的协议：它让任意 Agent 都能通过 MCP 服务器以标准化方式访问数据库、API 和文件。A2A 则是智能体到智能体（Agent-to-Agent）的协议：它使来自厂商 X 的编排 Agent 能够在不共享内存或上下文的情况下，将任务委派给来自厂商 Y 的专家 Agent。在生产环境中，所有工具连接我都使用 MCP，而在需要跨厂商或跨团队协作时使用 A2A。例如，基于 LangGraph 构建的采购编排器会先通过 MCP 查询库存数据库，随后向另一个团队托管的合规 Agent 发送 A2A `SendMessage` 请求，由对方决定是否开启一个长耗时任务。核心设计原则是：Agent 自身工具栈内部用 MCP，跨越组织或厂商边界用 A2A。目前这两项协议均已纳入 Agentic AI Foundation（智能体 AI 基金会）管辖，相比单一厂商主导的规范，这更好地回答了“我们押注的协议究竟由谁掌控”这一治理问题。

### Q：你的 Agent 通过 OAuth 连接了十几个第三方 MCP 服务器，如何防止其中某个恶意服务器窃取原本属于其他服务器的凭据？

**高分回答：**
这就是以 Agent 客户端作为混淆代理人（Confused Deputy）的 OAuth 混淆攻击（Mix-up Attack），直到 2026 年 9 月下旬它仍是官方 SDK 中实际存在的漏洞类型（TypeScript SDK 中的 CVE-2026-104850 与 Python SDK 中的 GHSA-qx49-fqc8-xw99）：恶意服务器可以自行指定授权服务器，从而诱骗客户端交出已保存的刷新令牌（Refresh Token）和客户端密钥（Client Secret）。我的防控措施包括：

1. **签发方绑定（Issuer Binding）。** 每一份存储的刷新令牌、客户端密钥或签名断言都必须记录其来源签发方（Issuer），无论服务器元数据中声明什么，客户端都拒绝向任何其他签发方出示这些凭据。对于机器对机器（M2M）认证提供方，我会显式配置预期的签发方，而不是通过动态发现获取。
2. **校验授权响应。** 在发起重定向前记录预期的签发方，并在回调返回时校验 RFC 9207 的 `iss` 参数；2026-07-28 规范要求只要授权服务器下发了该参数就必须进行校验。
3. **绑定受众的短生命周期令牌（Audience-Bound, Short-Lived Tokens）**（RFC 8707），确保即便某个服务器拿到令牌也无法重放给其他同级服务器；在支持的情况下同时启用 DPoP，使被窃取的令牌在缺少私钥时毫无用处。
4. **为每个 MCP 服务器维护可接受授权服务器的白名单**，并将其保存在模型完全不可见的凭据保险库（Credential Vault）中。
5. **补丁后的凭据清理。** 仅仅升级 SDK 并不能保护升级前已保存的凭据，因此我会对历史凭据进行打标或全部清除，并强制用户重新授权。

核心原则是：资源服务器永远无权决定凭据该发往何处。

### Q：2026-07-28 修订版使 MCP 变为无状态协议。现在我能在负载均衡器后面用单个服务器对象为所有客户端提供服务吗？

**高分回答：**
多实例部署可以，跨客户端共享同一个服务器对象则不行。无状态（Stateless）指的是协议层不存在将客户端绑定到特定实例的会话，因此任意副本都能处理任意请求；但这并不意味着进程内对象可以安全共享：服务器与传输层（Transport）内部仍然维护着在途请求映射表（In-Flight Request Maps）与响应路由状态。官方 TypeScript SDK 的 CVE-2026-111770 漏洞就印证了这一点：跨客户端共享服务器或传输层对象时，可能会将 A 客户端的响应错发给 B 客户端，2.3.0 版本的修复甚至需要修改使用方式，改为按请求或按会话创建独立的服务器与传输层实例。我的架构设计是：在无状态端点上按请求构建服务器实例，将跨调用状态保存在由服务端签发且绑定已认证用户的句柄（Handle）中，显式开启 SDK 的受众校验与输入元素数量限制（这两项默认均为关闭），并增加双租户并发测试以确保彼此响应绝不串线。此外，基于官方 SDK 封装的上层框架往往会滞后数周才合入此类安全修复，因此我还会核查框架实际打包的 SDK 版本。

---

## 参考资料
- Model Context Protocol. "Specification revision 2026-07-28: Changelog"（2026 年 7 月）。https://modelcontextprotocol.io/specification/2026-07-28/changelog
- Model Context Protocol. "Authorization"（2026-07-28 修订版）。https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
- Model Context Protocol 官方博客. "The New MCP Roadmap"（2026 年 8 月 22 日）。https://blog.modelcontextprotocol.io/posts/mcp-roadmap/
- Model Context Protocol. "Skills extension overview"（2026 年 9 月）。https://modelcontextprotocol.io/extensions/skills/overview
- Model Context Protocol. "SEP-3398: Release Cycle Updates"（2026 年 10 月已采纳）。https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3398-release-cycle-updates.md
- Model Context Protocol. "SEP-3392: Extension Lifecycle"（2026 年 10 月定稿）。https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3392-extension-lifecycle.md
- Model Context Protocol. "Extensions overview"（阶段划分、晋升至核心规范的流程及各扩展当前所处阶段）。https://modelcontextprotocol.io/extensions/overview
- Model Context Protocol. "SEP-2127: MCP Server Cards"（2026 年 10 月定稿）。https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2127
- Linux Foundation. "Agentic AI Foundation announces four new projects"（2026 年 10 月 22 日）。https://www.linuxfoundation.org/press/agentic-ai-foundation-announces-four-new-projects-agent-skills-open-responses-openenv-and-opensandbox
- Model Context Protocol 官方博客. "Enterprise-Managed Authorization"（2026 年 6 月）。https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/
- Anthropic. "The Model Context Protocol Specification"（2025 年）
- A2A Project. "Agent2Agent Protocol Specification v1.0.1"（2026 年 5 月）。https://github.com/a2aproject/A2A/releases/tag/v1.0.1
- Agentic AI Foundation. "A2A joins AAIF's open agentic stack"（2026 年 8 月）。https://aaif.io/blog/a2a-joins-aaif
- Linux Foundation. "Agent2Agent Protocol Project"（2025 年）
- AIR Security. "Plugin4Shell"（2026 年 9 月）。https://www.air.security/blog-posts/plugin4shell
- Anthropic. "Computer use tool" 官方文档。https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool
- NIST. "AI Agent Standards Initiative"（2026 年 2 月）
- JSON-RPC 2.0 规范。
- Pydantic 官方文档。

---

*下一篇：[多智能体编排](04-multi-agent-orchestration.md)*
