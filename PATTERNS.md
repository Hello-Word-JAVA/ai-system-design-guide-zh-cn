# AI 设计模式速查指南

常见设计模式的快速查阅手册。详细实现请参阅各独立章节。

---

## 检索模式（Retrieval Patterns）

| 模式 | 适用场景 | 核心权衡 |
|------|----------|----------|
| **基础 RAG（Basic RAG）** | 基于文档的简单问答 | 易于实现，准确率有限 |
| **混合检索（Hybrid Search）** | 结合语义检索与关键词检索 | 召回率更高，系统复杂度增加 |
| **重排（Reranking）** | 高精度检索场景 | 准确率 vs 延迟 |
| **查询扩展（Query Expansion）** | 歧义或模糊查询 | 召回率更高，消耗更多 Token |
| **HyDE（假设性文档嵌入）** | 预期无直接字面匹配的场景 | 具有创造性，但可能产生幻觉 |
| **父子分块（Parent-Child Chunking）** | 需要完整上下文语境的场景 | 带来额外内存开销 |

```
查询 → 向量化 → 向量检索 → 重排 → Top-K → 生成
                  ↓
              BM25 检索 ──┘ (混合检索)
```

---

## 生成模式（Generation Patterns）

| 模式 | 适用场景 | 核心权衡 |
|------|----------|----------|
| **零样本（Zero-Shot）** | 简单任务 | 响应快，可靠性较低 |
| **少样本（Few-Shot）** | 需要格式控制的场景 | 增加 Token 成本 |
| **思维链（Chain-of-Thought，CoT）** | 推理类任务 | 增加延迟，可展示推理过程 |
| **自洽性（Self-Consistency）** | 高风险或高要求答案 | 成本增加 3-5 倍 |
| **结构化输出（Structured Output）** | API 响应输出 | 限制生成创造性 |

---

## 智能体模式（Agent Patterns）

| 模式 | 适用场景 | 复杂度 |
|------|----------|--------|
| **ReAct** | 使用工具的智能体 | 中 |
| **规划与执行（Plan-and-Execute）** | 多步骤复杂任务 | 高 |
| **多智能体辩论（Multi-Agent Debate）** | 结果交叉验证 | 高 |
| **人在回路（Human-in-the-Loop，HITL）** | 高风险操作确认 | 中 |
| **集群 / 交接（Swarm / Handoff）** | 专业化分工的子智能体 | 高 |
| **顾问 / 执行器（Advisor / Executor）** | 低成本模型跑主循环，强模型在关键决策点提供建议 | 中 |
| **编排器 + 隔离式子智能体（Orchestrator + Isolated Subagents）** | 无上下文竞争的并行任务执行 | 高 |
| **托管运行框架（Managed Harness，租用循环）** | 无需自行运维的持久化会话与故障恢复 | 构建成本低；数据驻留与留存限制是决定因素 |

**顾问 / 执行器（Advisor / Executor）**是 2026 年新增的值得掌握的成本-质量杠杆：由一个低成本执行器驱动智能体循环，并在关键决策点调用更强的顾问模型，传入执行记录（transcript）并获取规划或纠偏指令。它本质上是一个成本优化主张而非单纯的质量主张：将低推理强度的执行器与更强的顾问模型配对，可以超越该执行器仅靠提升自身推理强度所画出的成本-质量曲线，不过最高分数段依然属于不计成本的最高推理强度方案。已公布的数据均为厂商基准测试结果，因此务必在你自己的任务上实测。需要重点监控的指标是咨询率（consult rate）：如果执行器几乎每一步都去请教顾问，那就相当于你花了高价买了个昂贵模型，还平白多了一层额外延迟。

**编排器加隔离式子智能体（Orchestrator + Isolated Subagents）**是单智能体与多智能体之争最终收束的架构形态。子智能体各自拥有独立的上下文，并仅向上返回摘要，彼此之间没有点对点（peer-to-peer）通信通道。这里被隔离的是上下文，而不是状态：托管平台通常会在整个成员列表之间共享同一个沙盒、文件系统和凭据集合。各大厂商平台会在实践中通过硬性限制来确保这套机制稳定运转，通常仅允许一层委派并对并发子智能体数量设上限（OpenAI 的 Agents API 将 `max_concurrent_subagents` 默认设为 6），即使你的自研框架不强制限制，这也是一个很好的默认配置。

**托管运行框架（Managed Harness）**的可选方案在 2026 年 9 月迅速丰富起来：OpenAI 的 Agents API（公测版）以及基于其构建的 Amazon Bedrock Managed Agents（预览版）相继推出，与 Claude Managed Agents（测试版）形成并立之势。Amazon Bedrock AgentCore 的托管智能体运行框架自 2026 年 6 月 17 日起已正式全面可用（GA），支持任意模型并提供导出为基于 Strands 代码的路径，从而回应了供应商锁定的顾虑。这些托管框架都会替你运行持久化会话和崩溃恢复。真正的淘汰项通常不是功能缺失，而是数据处理合规要求（例如 Agents API 推出初期仅支持美国数据驻留且不提供零数据留存），并且没有任何托管运行时能为你自己带有副作用的工具提供精确一次（exactly-once）语义保证。请参阅[持久化执行（Durable Execution）](07-agentic-systems/11-durable-execution.md#managed-agent-runtimes-renting-the-durable-loop)。

```
┌─────────────────────────────────────────┐
│               ReAct 循环                │
│                                         │
│  观察 → 思考 → 行动 → 观察 → ...        │
│           ↓                             │
│      [工具调用]                         │
│           ↓                             │
│      [返回结果]                         │
└─────────────────────────────────────────┘
```

---

## 智能体编程模式（Agentic Coding Patterns，2026）

| 模式 | 适用场景 | 核心工具 |
|------|----------|----------|
| **搭建脚手架 → 实现 → 验证（Scaffold → Implement → Verify）** | 完整功能开发 | Claude Code / OpenHands |
| **读取-规划-编辑（Read-Plan-Edit）** | 存量代码重构 | Claude Code text_editor |
| **测试驱动智能体（Test-Driven Agent）** | 高可靠性代码开发 | 智能体先编写测试 |
| **影子评审（Shadow Review）** | PR 质量门禁 | 智能体在合并前审查代码差异（diff） |
| **AGENTS.md / CLAUDE.md 清单** | 项目上下文注入 | AGENTS.md 跨工具通用；当不存在 CLAUDE.md 时 Claude Code 会读取它 |
| **子智能体并行（Sub-Agent Parallelism）** | 大型代码库改造 | 按模块分配多个智能体 |

```
┌────────────────────────────────────────────────────────┐
│                  智能体编程循环                        │
│                                                        │
│  理解 → 规划 → 实现 → 运行测试 → 修复                  │
│   ↑         (bash + text_editor 工具)     │            │
│   └─────────── 迭代直至测试通过 ──────────┘            │
│                                                        │
│  [AGENTS.md / CLAUDE.md 注入内容：编码风格、           │
│   测试命令、禁用模式、架构决策]                        │
└────────────────────────────────────────────────────────┘
```

**何时选用哪种工具：**
```
需要完全自主 + CLI → Claude Code / Codex CLI
需要开源 + 任意 LLM → OpenHands / Cline / OpenCode
需要深度 IDE 集成 → Cursor / Devin Desktop（原 Windsurf）
需要可复现流水线 → Docker CI 中的 OpenHands
需要无需自行运维的运行框架 → OpenAI Agents API / Claude Managed Agents
```

---

## 可靠性模式（Reliability Patterns）

| 模式 | 解决的问题 | 实现方式 |
|------|------------|----------|
| **退避重试（Retry with Backoff）** | 瞬时故障 | 指数退避（Exponential backoff） |
| **熔断器（Circuit Breaker）** | 级联故障 | 达到阈值后快速失败 |
| **降级备选模型（Fallback Model）** | 主模型不可用 | 切换至备选模型 |
| **超时控制（Timeout）** | 响应过慢 | 取消请求并触发降级 |
| **舱壁隔离（Bulkhead）** | 资源隔离 | 划分独立资源池 |
| **拒答感知路由（Refusal-Aware Routing）** | 安全拒答被当作成功响应返回 | 根据 `stop_reason` 分流，而非仅看 HTTP 状态码 |

```python
# 可靠性技术栈
@circuit_breaker(failure_threshold=5)
@retry(max_attempts=3, backoff=exponential)
@timeout(seconds=30)
@fallback(model="claude-sonnet-5-5")  # 与主模型不同的供应商
async def generate(prompt):
    return await primary_model.generate(prompt)
```

降级备选模型必须跨供应商部署，因为单次故障可能会同时波及同一供应商旗下的所有服务（2026 年 9 月 29 日 OpenAI 的一次故障同时导致 API、ChatGPT 和 Codex 服务降级持续了约 5 小时 20 分钟）。此外，降级不仅改变了调用端点，还会改变模型行为：Claude 的思考块（thinking blocks）与其生成的具体模型绑定，无法原样重放给另一个模型；同时 Claude 的安全拒答会以 HTTP 200 状态码返回并携带 `stop_reason: "refusal"`，因此仅靠状态码检查永远无法捕获此类拒答。请参阅[设计模式](15-ai-design-patterns/01-design-patterns.md#pattern-retry-with-fallback)。

---

## 缓存模式（Caching Patterns）

| 模式 | 命中率 | 适用场景 |
|------|--------|----------|
| **精确匹配（Exact Match）** | 低 | 完全相同的查询 |
| **语义缓存（Semantic Cache）** | 中 | 语义相似的查询 |
| **Prompt（前缀）缓存** | 在智能体循环中极高 | 稳定前缀（系统提示词、工具定义、历史记录）；厂商缓存读取按输入价的 0.025x 至 0.1x 计费，自托管引擎（vLLM、SGLang）则直接复用 KV Cache |
| **响应缓存（Response Cache）** | 视场景而定 | 确定性输出 |

---

## 安全模式（Security Patterns）

| 模式 | 应对威胁 | 实现方式 |
|------|----------|----------|
| **输入校验（Input Validation）** | 提示词注入（Prompt Injection） | 输入清洗与注入检测 |
| **输出过滤（Output Filtering）** | 数据泄露 | PII 检测、黑名单拦截 |
| **租户隔离（Tenant Isolation）** | 跨租户越权访问 | 查询时强制按租户过滤 |
| **速率限制（Rate Limiting）** | 资源滥用 | 按用户 / 租户维度限流 |
| **出站白名单（Egress Allowlist）** | 数据外泄、评测逃逸（eval breakouts） | 默认拒绝所有出站网络，涵盖 DNS、包管理代理与发布端点 |
| **绑定式审批（Bound Approvals）** | 审批洗白（Approval laundering） | 将审批与具体操作哈希绑定，并在实际执行时重新校验 |
| **Skill 版本固定（Skill Pinning）** | 指令被静默篡改 | 校验 Skill 清单摘要（digest）；任何变更均须重新审批 |
| **运行框架隔离（Harness Isolation）** | 仓库配置在沙盒外执行代码（GitSpawn） | 将智能体运行框架本身置于沙盒内运行；将 `.git/config` 与智能体配置文件视同代码严格管控 |
| **监控与终止（Monitor-and-Kill）** | 告警发出却无人及时处置 | 将监控直接接入自动停机机制，并像容灾演练一样定期测试；OpenAI 曾有一次训练任务在运行约 12 分钟后触发告警，但因自动停机失效，直到约 2.5 小时后才被人工终止 |

```
输入 → 校验 → 清洗 → LLM → 过滤 → 校验 → 输出
```

---

## 评测模式（Evaluation Patterns）

| 模式 | 适用场景 | 核心指标 |
|------|----------|----------|
| **黄金数据集（Golden Set）** | 回归测试 | 通过率（Pass rate） |
| **LLM-as-Judge（以 LLM 作为裁判）** | 质量评分 | 针对每项标准给出二元通过/不通过判定，并与人工标注校准 |
| **人工评测（Human Eval）** | 基准真值（Ground truth）标定 | 评估一致率（Agreement rate） |
| **A/B 测试** | 线上生产环境对比 | 用户业务指标 |

---

## 成本优化模式（Cost Optimization Patterns）

| 模式 | 成本节省幅度 | 权衡代价 |
|------|--------------|----------|
| **模型路由（Model Routing）** | 50-70% | 路由与系统复杂度增加 |
| **Prompt（前缀）缓存** | 已缓存输入 Token 节省 90-97.5% | 缓存写入溢价（1.25x；Anthropic 的 1 小时缓存为 2x）；TTL 生命周期管理 |
| **响应 / 语义缓存** | 20-40% | 数据时效性滞后风险 |
| **Prompt 压缩（Prompt Compression）** | 10-30% | 输出质量下降风险 |
| **批处理 / 弹性层级（Batch / Flex Tier）** | 50% | 延迟增加（异步或尽最大努力交付） |

```
查询 → 分类 → 路由 → [小模型] 或 [大模型]
                ↓
        [低成本: 80%]  [高成本: 20%]
```

---

## 需要规避的反模式（Anti-Patterns to Avoid）

| 反模式 | 存在的问题 | 更优方案 |
|--------|------------|----------|
| **上下文堆砌（Context Stuffing）** | Token 严重浪费 | 仅检索并注入相关内容 |
| **无限重试（Retry Forever）** | 系统资源耗尽 | 引入熔断器 |
| **盲信所有输出（Trust All Output）** | 模型幻觉风险 | 执行校验与事实依据对齐（grounding） |
| **单一模型依赖（Single Model）** | 单点故障风险 | 多供应商冗余架构 |
| **缺乏可观测性（No Observability）** | 盲人摸象式排查 | 全链路追踪记录（Trace everything） |
| **无限智能体循环（Infinite Agentic Loop）** | 智能体原地空转无进展 | 设置最大轮次上限 + 评论家智能体（Critic agent） |
| **过度信任 Computer-Use** | 智能体误点击错误 UI 元素 | 截图校验 + 人在回路（HITL） |
| **缺少 AGENTS.md / 清单文件** | 智能体缺乏项目上下文 | 始终提供编程规范清单 |
| **全链路最高推理强度（Max Effort Everywhere）** | 成本暴增 3-10 倍却无收益 | 按路由层级固定推理强度（effort）；部分模型（如 Opus 5.5、Sonnet 5.5）已无法关闭思考模式，因此 effort 成为仅剩的调控杠杆 |
| **浮动模型默认值（Floating Model Defaults）** | 工具或 SDK 切换默认模型时导致行为静默变化 | 显式固定模型 ID 与推理强度；每次变更均重跑评测 |

---

## 模式选型指南（Pattern Selection Guide）

**开启新项目？**
1. 从基础 RAG 起步
2. 当准确率至关重要时引入重排（reranking）
3. 针对关键词密集型内容补充混合检索（hybrid search）

**需要高可靠性？**
1. 从重试 + 超时控制起步
2. 为外部调用添加熔断器
3. 为核心关键路径配置跨供应商的降级备选模型

**关注成本控制？**
1. 为稳定前缀开启供应商侧的 Prompt 缓存，随后针对高频重复问题叠加语义缓存
2. 基于查询复杂度引入模型路由，并按路由层级固定推理强度（reasoning effort）
3. 在延迟允许的场景下采用批处理模式

---

*详细实现请参阅 [15-ai-design-patterns/](15-ai-design-patterns/)*
