# FinOps 与 Token 经济学

本章聚焦大规模运行 LLM 时的**经济性与工程纪律**：如何对 AI 支出进行建模、归因、预算控制以及结构性降本。本章不会重复探讨推理引擎底层机制；有关量化（Quantization）、批处理（Batching）、投机解码（Speculative Decoding）和 KV Cache 等战术级优化手段，请参阅[成本优化实战手册](../04-inference-optimization/07-cost-optimization-playbook.md)及[推理优化章节](../04-inference-optimization/01-inference-fundamentals.md)。

贯穿全章的核心洞察来自 Datadog《2026 年 AI 工程现状报告》（2026 State of AI Engineering）：**系统提示词（System Prompt）约占输入 Token 的 69%，但仅有约 28% 的调用使用了提示词缓存（Prompt Caching）。** 在大多数生产技术栈中，这单一且门槛最低的最大降本杠杆正处于闲置状态。此外，AI 产品本质上是按“销货成本（Cost of Goods）”驱动的业务，而非零边际成本的传统 SaaS，因此利润率思维如今已成为一项核心工程关切。

## 目录

- [成本模型](#the-cost-model)
- [缓存：头号成本杠杆](#caching-the-top-cost-lever)
- [批处理与异步经济性](#batch-and-async-economics)
- [FinOps 工程实践规范](#the-finops-discipline)
- [结构性成本决策](#structural-cost-decisions)
- [成本反模式](#cost-anti-patterns)
- [面试高频问题](#interview-questions)
- [参考资料](#references)

---

## 成本模型 <a id="the-cost-model"></a>

模型定价通常按每百万 Token 报价，并区分输入与输出；**输出成本显著高于输入成本**，通常为输入的 3–5 倍甚至更高，因为生成阶段是自回归且受限于计算带宽的（Compute-bound），而输入阶段则是一次性并行的预填充（Prefill）计算。（当前各模型的具体价格请参阅[定价与成本](../02-model-landscape/03-pricing-and-costs.md)；价格贬值极快，因此应当对*成本结构*而非具体的分厘单价建模。）

每一次请求都可拆解为多层叠加的支出。将每一层单独建模，才能让成本变得可预测、可归因：

| 成本层 | 驱动因素 | 成本特征 | 核心优化杠杆 |
|-------|---------|---------|-------------|
| 系统提示词 / 指令 | 固定脚手架、工具定义、Few-shot 示例 | 约占输入 Token 的 69%；若未缓存则每次调用都需重复付费 | Prompt Caching（提示词缓存） |
| 检索 / 上下文 Token | RAG 分块（Chunks）、注入文档、长上下文 | 随 k 值与分块大小线性增长；可能淹没其余所有成本 | RAG 对比长上下文；分块预算控制 |
| 对话 / 记忆 | 聊天历史、Agent 草稿本（Scratchpad） | 若无摘要机制则会无限增长 | 滑动窗口、摘要压缩（Summarization）、上下文紧缩（Compaction） |
| 模型层级 | 前沿旗舰模型 vs 中档模型 vs 小模型/自托管 | 不同层级间存在 10–100 倍价差 | 规格匹配（Right-sizing）、级联（Cascades）、路由（Routing） |
| 输出长度 | 冗长程度、输出格式、`max_tokens` | 按更高的输出费率计费 | `max_tokens` 上限、精简输出契约 |
| 推理 / 思考 Token | 扩展思考（Extended-thinking）模式 | 按输出费率计费，但在最终响应中不可见 | 按任务复杂度门控思考开关 |
| 重试 / 额外开销 | 瞬时错误、Guardrails 拦截重跑 | 失败时成倍放大成本 | 有界重试、熔断器（Circuit Breakers） |
| Agent 多步循环 | 规划-行动-观察（Plan-act-observe）循环、子 Agent | 每一步都对整个成本栈形成乘数效应 | 步数上限、单次运行预算 |

**推理模型（Reasoning Models）与 Agent 是两大成本倍增器，而且因其“不可见性”而最为棘手。** 扩展思考 Token 按输出费率计费，却不会出现在最终返回内容中，因此一次看似“简短”的调用，其实际开销可能比可见输出所暗示的高出一个数量级；据分析报告显示，视任务不同，该倍增系数通常在约 3 倍到约 15 倍之间。此外，关闭思考模式也比过去更加困难：Claude Opus 5.5 无法禁用思考，而 Sonnet 5.5 即便在最低档位下仍会在工具调用之间输出思考 Token，因此“推理工作量（Reasoning Effort）”才是需要纳入预算的控制旋钮。Agent 则会在每一步对*整个* Token 成本栈产生乘数放大，因此正确的度量单位应当是**单任务成本（Cost per Task），而非单次调用成本（Cost per Call）**。根据行业报告区间：单轮对话通常花费数美分，而一个多步 Agent 任务的花费可从数十美分飙升至数美元。

**Agent 以输入占主导，因此缓存读取价格决定了最终账单。** Anthropic 于 2026 年 9 月 24 日公布的 Claude Code 遥测数据（厂商披露）显示，3 月至 9 月期间其输入与输出 Token 比例从 189:1 上升至 324:1，单次请求的上下文长度增长了 2.6 倍。在如此悬殊的比例下，输出单价几乎无关紧要；真正决定单任务成本的是缓存读取费率与缓存命中率。运行框架（Harness）本身就是关键杠杆：Anthropic 表示其 Harness 改进将未命中缓存的输入减少了超过一半；Cursor 也报告称（同样为厂商披露），通过精简约 66% 的系统提示词、按需加载内置工具以及显式设置缓存断点（Cache Breakpoints），用户的 Token 成本降低了 7%。

一个可用于教学与建模的单次请求成本公式如下：

```
cost = uncached_input × in_rate + cached_input × cache_read_rate + cache_write_tokens × write_rate
       + (output_tokens + reasoning_tokens) × out_rate
cost_per_task = cost_per_request × expected_steps × (1 + retry_rate) + runtime_meters
```

其中 `runtime_meters` 涵盖所有按时间而非 Token 计费的项目（托管 Agent 会话、沙箱、实时语音分钟数），且上述每一项费率首先都需乘以下文所述的服务等级（Service Tier）、数据驻留（Residency）以及长上下文倍率因子。

### 超越单 Token 费率的定价结构 <a id="price-structure-beyond-the-per-token-rate"></a>

官方标价只是成本模型的起点，而非终点。如今真正决定实际账单的是以下各类乘数：

| 乘数项 | 适用范围 | 影响效果 | 架构应对策略 |
|-------|---------|---------|------------|
| 长上下文悬崖（Long-context cliff） | OpenAI 超过 272K 输入（整次请求）；Claude Haiku 5.5 超过 100K Token 提示词，含缓存读写（整次请求）；xAI 在 200K+ 提示词时（全部 Token 翻倍）；Gemini 3.1 Pro Preview 超过 200K | GPT-6 Sol 从每百万 $2/$10 跳涨至 $4/$15，因此 273K 的提示词支付的输入成本约为 272K 的两倍；Haiku 5.5 从 $0.10/$0.50 跳涨至 $0.50/$2.50，暴增 5 倍 | 控制在阈值以下或改用检索方案；其他 Anthropic 模型（Claude 4.6 及更新版本）在 1M 内均为平价计费 |
| 服务等级（Service tier） | 所有主流厂商 | Batch 与 Flex 为 0.5x；OpenAI Fast 为 2x（GPT-5.5 为 2.5x），Ultrafast 为 6x（GPT-6 Astra、GPT-6.1 Sol）；Gemini Priority 约 1.8x；Bedrock Priority 为 1.75x；Opus 5.5 的 Claude Fast 模式为 $8/$40（对比标准 $4/$20） | 按工作负载类别制定分级策略（见[批处理与异步经济性](#batch-and-async-economics)） |
| 数据驻留（Data residency） | Anthropic `inference_geo: "us"`（Claude 4.6 及更新版本为 1.1x）、OpenAI 驻留端点、Bedrock 与 Google Cloud 区域端点、Mistral EU | 每个 Token 约增加 10% 费用 | 仅对有合规强制要求的租户固定地理区域 |
| 推广期定价（Introductory pricing） | Gemini 4 Argon 在 2026 年 11 月 30 日前为 $2/$10，之后恢复 $4/$20；Gemini 3.8 Flash 在 2026 年 12 月 31 日前为 $0.75/$3.75，之后恢复 $1.50/$7.50；GPT-5.6 Sol 促销价 $4/$20 声明有效期至 2026 年 11 月 30 日，未公布促销后价格（从官方宣称降幅推算原牌价约为 $5/$30，但未正式发布） | 基于促销价制定的预算会被低估高达 2 倍 | 一律按标准牌价（List Price）做预算预测 |
| 拒绝响应计费（Billed refusals） | Anthropic：自 2026 年 9 月 24 日起，`bio`、`frontier_llm` 与 `reasoning_extraction` 领域的输出前拒绝（Pre-output refusals）开始计费 | 探测这些领域的红队测试与 Eval 套件会产生真实费用 | 按 `stop_details.category` 拆分统计支出 |
| 运行时计量（Runtime meters） | Claude Managed Agents：每运行会话小时 $0.08 外加 Token 费用，无 Batch 折扣；OpenAI Agents API：托管沙箱算力，自 10 月 9 日起仅在活跃轮次计费；gpt-live-1：每会话分钟 $0.05 外加后端 Token | 除 Token 之外的第二套计量仪表 | 在单任务成本中对空闲与运行时行为建模 |

---

## 缓存：头号成本杠杆 <a id="caching-the-top-cost-lever"></a>

之所以将缓存列为头号成本杠杆，正是源自前文的基准统计：占输入 Token 约 69% 的层级（系统提示词）是静态且极度适合缓存的，但目前只有约 28% 的调用启用了缓存。理论潜力与实际落地之间的落差，构成了当前规模最大、成本最低的省钱空间。

**云厂商前缀缓存（Provider Prefix Caching）** 会在写入前缀时收取小幅溢价，并在后续读取时提供大幅折扣。截至 2026 年底，各主流厂商已趋于一致，将缓存读取定价收敛至输入单价的约 0.1x，最新款模型甚至更低：

| 厂商 | 缓存写入（Cache Write） | 缓存读取（Cache Read） | TTL 与机制 |
|-----|------------------------|-----------------------|-----------|
| OpenAI（GPT-5.6 及更新版本） | 1.25x 输入（30 分钟 TTL）或 2.5x（12 小时 TTL，10 月 20 日起） | 0.1x（GPT-6.1 Sol 与 GPT-6.1 Terra 为 0.05x） | 超过 1,024 Token 自动触发 |
| Anthropic | 1.25x（5 分钟）或 2x（1 小时） | 0.1x；Opus 5.5 与 Sonnet 5.5 为 0.05x；Fable 5.1 为 0.025x | 需显式配置 `cache_control` 断点；在 Haiku 5.5 上，缓存 Token 会计入 100K Token 计价阈值 |
| Google（Gemini 3.8 Flash） | 存储费每百万 Token 每小时 $0.50（推广期价；2027 年 1 月 1 日起为 $1.00） | $0.075 对比输入 $0.75（0.1x，推广期价至 2026 年 12 月 31 日；2027 年 1 月 1 日起为 $0.15 对比 $1.50） | 只要缓存存活即按存储计费；Gemini 4 Argon 仅支持隐式缓存，因此显式缓存代码不适用于该模型 |

由于读取折扣极深，1.25x 的写入成本在第一次缓存命中时即可回本，而 2x 的 1 小时写入成本从第二次命中起便开始净赚（盈亏平衡点约为 1.1 次读取）。OpenAI 的 12 小时写入（2.5x）同样从第二次命中起开始盈利（在 0.1x 读取费率下盈亏平衡点约为 1.7 次读取）。过去教学常说“OpenAI 缓存大约五折且无写入费”，这一认知对当前 OpenAI 旗舰模型已经过时：GPT-5.6 及更新版本均收取 1.25x 写入费，甚至连不收写入费的 GPT-5.5 与 GPT-5.4，其读取费率也已降至 0.1x。讲解缓存经济性时必须明确两个前提：宣传的折扣幅度**仅适用于已缓存的前缀部分**，而非整张账单；此外，同一厂商内部不同模型的缓存读取费率已出现高达 4 倍的差异，因此必须按具体模型逐一计算单任务的缓存成本，而不能套用单一乘数。

如何在工程中真正落袋这些收益（核心纪律）：
- **提示词严格按“静态到动态”排序。** 将系统指令、工具定义和 Few-shot 示例放在最前面（构成稳定前缀），将用户查询放在最后。精确前缀匹配（Exact-prefix Matching）意味着靠前位置的任何微小改动都会使整个下游缓存失效。
- **保持前缀高度稳定。** 严禁在缓存区域内出现时间戳、请求 ID 或单次调用随机数（Nonce）；固定工具定义的排列顺序。当会话中途必须动态插入工具时，Anthropic 的 `inline-tools-2026-09-15` 测试版特性允许在对话中段的系统消息中追加工具，而不会破坏已缓存的前缀。
- **关注 TTL 经济性。** 如果前缀的复用频率低于其 TTL，缓存就永远无法命中。如今两大厂商都以更高的写入价格提供更长的 TTL：Anthropic 提供 2x 价格的 1 小时缓存，OpenAI 除 30 分钟选项外，还于 10 月 20 日推出了 2.5x 价格的 12 小时缓存。对于在 30 分钟内很少复用、但在 12 小时内至少会被复用两次的前缀（例如按客户隔离的知识包），12 小时选项才划算；而突发且低复用的流量可能完全无法从缓存中获益。
- **将单次调用的缓存命中率作为一级监控指标进行埋点。** 提示词改写、模型版本升级和字段重排都会在无声无息中拉低命中率。目前两家厂商均已开放观测能力：OpenAI 上线了 Prompt Caching 监控面板（2026 年 8 月 20 日）并在 Responses API 中推出了 Prompt Cache Diagnostics（9 月 8 日正式发布 GA），Anthropic 的缓存诊断功能也已于 9 月 23 日正式发布（GA）。

与前缀缓存不同，**精确匹配缓存（Exact-Match Caching）与语义缓存（Semantic Caching）** 针对重复*查询*直接返回整段响应。精确匹配以字面请求作为键（成本极低、零误报）；语义缓存则将查询向量化，并为相似查询直接返回缓存响应（在自然语言流量上命中率更高，但存在需要防范的误命中风险）。建议采用分层缓存架构：先精确匹配，再语义缓存，最后前缀缓存，并分别度量每一层的命中率。从概念上讲，这正是对[KV Cache 与上下文缓存](../04-inference-optimization/02-kv-cache-and-context-caching.md)所述底层 KV 复用能力在计费层的商业变现。

---

## 批处理与异步经济性 <a id="batch-and-async-economics"></a>

OpenAI、Anthropic、Google 和 Bedrock 均针对**异步工作负载提供约 50% 的折扣**（同时涵盖输入与输出）：包括完成时间上限约为 24 小时的 Batch API，以及 OpenAI、Google 和 Bedrock 为容忍延迟的同步调用提供的同样按 0.5x 计费的 Flex 等级。OpenRouter 也于 2026 年 9 月 22 日推出了跨厂商 Batch API（涵盖 70 余款模型，通常为五折；OpenRouter 披露其测试期间中位批次完成时间为 7 分钟，90% 的批次在 1 小时内完成）。决策原则非常简单：**只要没有人类或实时系统在等待这个 Token，就一律使用批处理。** 高价值的批处理负载包括：评测与回归测试集（Eval and Regression Suites）、批量分类与标注、全库级摘要与文档处理、提示词或模型变更后的数据回填（Backfills），以及提示词变体的 A/B 测试。对于产品中所有的离线任务层，不用批处理就等于白白浪费了一半预算。

第三条通道是**预置/预留吞吐量（Provisioned / Reserved Throughput）**（AWS Bedrock Provisioned Throughput 提供 1 个月或 6 个月承诺期，Bedrock Reserved 等级提供 1 个月或 3 个月容量预留，Azure OpenAI PTUs）：无论实际使用与否均按小时计费预留容量，据称在持续稳定负载下可节省约 15–70%，但仅在利用率高且可预测时才具经济性。Anthropic 已不再出售 Priority Tier 容量承诺（现有合同执行至期满），因此获取有保障的 Claude 容量现需通过定制协议，或借助各大云厂商的预留与优先等级。其心智模型与传统云计算一脉相承：突发或不确定需求使用按 Token 付费（含 Batch），当利用率达到高位且保持稳定时再转向预留容量。

第四条通道是**花钱买速度**：包括 OpenAI 的 Fast 等级（2x；2026 年 7 月 30 日由 Priority 更名而来）和 Ultrafast 等级（6x；GPT-6 Astra 自 9 月 29 日起 GA，GPT-6.1 Sol 自 10 月 8 日起面向全体 API 用户 GA）、Gemini Priority（约 1.8x）、Bedrock Priority（1.75x）以及 Claude fast 模式（Opus 5.5 为 2x；自 10 月 15 日起结束研究预览，上线 Claude API、Google Cloud 上的 Anthropic 托管 Claude 模型及 Foundry 的 Azure 托管部署）。仅靠服务等级，同一款模型就能跨越 0.5x 到 6x 高达 12 倍的价格区间，因此成本模型必须针对不同工作负载类别制定明确的分级策略：

| 工作负载 | 谁在等待 | 选用等级 |
|---------|---------|---------|
| 评测（Evals）、数据回填、批量标注 | 无人等待 | Batch（0.5x） |
| 后台 Agent、异步信息丰富（Enrichment） | 后端系统；可接受分钟级延迟 | Flex（0.5x，若厂商支持） |
| 对话、交互式 Agent | 人类用户；秒级响应 | Standard（标准等级） |
| 实时语音与严苛延迟 SLO | 人类用户；亚秒级响应 | Fast 或 Priority（1.75–2x）；仅在可量化 SLO 能收回成本时才启用 Ultrafast（6x） |

---

## FinOps 工程实践规范 <a id="the-finops-discipline"></a>

FinOps 基金会的定位指出：在众多部署实践中，**推理（Inference）占到 GenAI 总支出的 80–90%**，因此 FinOps 的核心围绕单次请求的推理经济学展开，而非模型训练。其运营核心包含以下要素：

- **成本归因（Attribution）。** 为每一次调用打上团队、功能模块、客户/租户、模型、路由以及环境标签。技术上的关键支撑是在 API 前方部署 Token 代理或[网关](03-ai-gateways-and-model-routing.md)，以识别每次调用的来源。没有归因，就无法核算单位经济效益，也无法分辨哪些业务场景真正赚回了成本。
- **先展示分摊（Showback），再执行计费（Chargeback）。** 先从可视化看板起步（按厂商、按模型、按团队、按租户统计，配备每日预测与突增告警），待标签体系经过验证且足够可信后，再推进至内部按部门计费。
- **单位经济效益（Unit Economics）。** 持续追踪单用户成本、单轮对话成本、每解决一张工单或案例的成本，以及 AI 成本占营收和毛利的比例。像管理按销货成本计价的实体业务一样经营 AI 产品。
- **毛利率现实（Margin Reality）。** 行业快照数据显示，由于每次请求都伴随着可变 Token 成本，AI 产品的毛利率通常比传统 SaaS（80–90%）低约 25–30 个百分点。这正是**按结果定价（Outcome-based Pricing）**（按已解决工单、按已完成任务计费）兴起的原因，例如业内常见的按每解决一张客服工单收取固定费用。工程上的铁律是：在按结果向客户定价之前，必须先摸清自己解决单个问题的真实成本。
- **故障关闭型预算（Budgets that Fail Closed）。** 云厂商层面的额度上限往往过于粗放。Anthropic 的使用等级（Start、Build、Scale）设有每月 $500、$1,000 和 $200,000 的消费上限；一旦触顶，整个组织都会收到带 `enforced_spend_limit_reached` 的 HTTP 429 响应，且在次月 1 日 00:00 UTC 前不会返回 `retry-after`。Claude Managed Agents 会话预算（2026 年 8 月 7 日发布）则会以 `budget_reached` 精准暂停单个会话，这才是工程上真正需要的粒度。务必在远低于厂商总上限的位置设置自己的分功能、分会话预算，确保失控的单个功能只会触发内部告警，而不至于连累全线产品被厂商断供。预算同时也是防盗刷的止损上限：Google 威胁情报团队与 Mandiant 在 2026 年 11 月 3 日的报告中披露，其处置的 LLM 劫持（LLMjacking）事件曾在单日内产生超过 $100,000 的欺诈账单，并在访问权限被吊销前累计造成高达 $100 万的损失，攻击者甚至开启了受害者从未启用过的 LLM 服务。务必对任何未主动开启的模型或服务产生的消费立即告警。
- **工具链选型。** AI 网关提供实时单次请求控制与消费封顶；FinOps 平台（Helicone、Vantage、Finout、Amnic 及云原生成本工具）则提供跨云分摊与计费能力。成熟的技术栈往往两者并用。在确定某款工具作为技术标准前，务必核实其当前状态；该赛道整合洗牌频繁（例如 Helicone 已于 2026 年 3 月被 Mintlify 收购），因此请务必确保成本数据能够导出至自有数据仓库。

---

## 结构性成本决策 <a id="structural-cost-decisions"></a>

以下架构级选择能带来 2–50 倍的成本量级变化，影响力远超单次调用调优：

- **规格匹配（Right-sizing）、级联与路由。** 将请求优先路由至能达到质量门槛的最便宜模型，仅在置信度不足时才升级至高阶模型。据研究与实践披露，该策略在保持约 95% 质量的同时可节省 45–85% 的成本（FrugalGPT 是该领域的经典参考文献），而升级率（Escalation Rate）则是其中的动态成本变量。参阅[AI 网关与模型路由](03-ai-gateways-and-model-routing.md)。
- **自托管与 API 的盈亏平衡点。** 相对于前沿闭源 API，自托管的理论盈亏平衡点通常在每月数千万至数亿 Token 量级，但必须警惕一个关键的隐藏成本：裸 GPU 租赁费用仅占真实总成本的 30–40%，因此实际计算时需乘以约 2.5–3 倍的系数，且工程人力成本往往高于基础设施本身。2026 年的趋势进一步把平衡点推向了托管 API：GPU 租金持续上涨（Silicon Data 的 B200 指数截至 9 月初年内累计上涨 27.6%，随后从 10 月初的每 GPU 小时 $5.86 涨至 11 月 1 日的 $6.50），与此同时 API 价格却不断下探（GPT-6 Luna 与 Claude Haiku 5.5 每百万 Token 仅 $0.10/$0.50，在路由与分类层级的成本上已低于绝大多数自托管开源权重推理）。对大多数团队而言，只要把全栈隐性成本算齐，托管 API 反而更便宜；自托管仅在规模庞大、负载稳定可预测且利用率极高，或因数据驻留合规硬性要求时才胜出。参阅[LLM 基础设施](01-llm-infrastructure.md)。
- **RAG 对比长上下文。** 每次查询采用检索方案的成本远低于直接塞入超长上下文，因为你只需为少数相关分块付费，而不必为整段庞大提示词买单。对于规模较小且静态的文档集合，长上下文更具优势；而对于规模庞大或频繁变更的语料库以及高并发查询场景，RAG 完胜。参阅[RAG 基础](../06-retrieval-systems/01-rag-fundamentals.md)。
- **知识蒸馏（Distillation）。** 在锁定的评测集（Eval）上将小模型微调至与前沿模型相差仅数个百分点以内，据实践报告可带来 5–40 倍的单 Token 降本，在高流量场景下数周至数月即可回本；该策略适合窄领域、高并发任务，而在开放式长尾任务上则会失效。同时需提前规划学生模型的托管归宿：OpenAI 正在逐步关停其微调平台，现有客户自 2027 年 1 月 6 日起已无法新建微调任务，其 10 月 14 日发布的公告还将于 2027 年 1 月 14 日关停 GPT-4o、GPT-4o mini、GPT-4.1、GPT-4.1 mini 快照及基于它们的微调模型，并引导用户迁移至不支持微调的 GPT-6 Luna。选择开源权重模型或第三方平台是更稳妥的长期归宿。参阅[知识蒸馏](../03-training-and-adaptation/05-knowledge-distillation.md)以及[蒸馏案例研究](../16-case-studies/19-customer-distillation-pipeline.md)。
- **输出与提示词工程。** 采用精简输出契约、设置 `max_tokens` 上限、使用结构化输出，并在模型表现稳定后删减 Few-shot 示例，据报告可在几乎不损失质量的前提下减少 20–40% 的 Token 消耗。
- **推理账单由谁承担。** 一种新模式正在浮现：Sign in with ChatGPT（于 2026 年 9 月 29 日 OpenAI DevDay 发布，目前面向选定合作伙伴小范围试用）允许符合条件的 Responses API 请求直接消耗终端用户自己的 ChatGPT 订阅额度，而非开发者的 API 账户。如果该模式全面开放，将能把部分推理成本从你的损益表（P&L）中剥离，但代价是将用户身份体系与 AI 计费深度绑定至单一厂商。

---

## 成本反模式 <a id="cost-anti-patterns"></a>

| 反模式 | 致病机理 | 修复方案 |
|-------|---------|---------|
| 无缓存 | 每次调用都对静态系统提示词（约占输入的 69%）重复付费 | 构建稳定前缀并启用厂商前缀缓存 |
| 模型选型过大 | 用前沿旗舰模型处理小模型即可胜任的任务 | 规格匹配（Right-size）、级联与路由 |
| 无上限输出 | 未设 `max_tokens`，输出格式冗长 | 设置上限并制定精简输出契约 |
| 默认开启推理思考 | 对简单任务启用扩展思考模式 | 按任务复杂度门控思考开关 |
| 重试风暴 | 瞬时错误触发无界重试 | 实施有界重试与熔断器 |
| 失控的 Agent 循环 | 规划-行动循环永不终止；将工具报错误读为“继续重试” | 在循环内部设置步数、Token 与重试的硬性上限 |
| 无界记忆 | 对话历史未经摘要压缩持续累积 | 引入窗口截断与摘要压缩 |
| 长上下文硬塞 | 将巨型上下文作为默认检索方式 | 针对大规模或动态变化语料库采用 RAG |
| 缺乏归因 | 共享账户支出未打标签 | 部署带标签的网关 Token 代理 |
| 用实时接口跑离线任务 | 用同步 API 运行评测、回填与标注 | 迁移至 Batch API 或 Flex 等级 |
| 提示词刚过长上下文阈值 | OpenAI 在超过 272K 输入时按长上下文费率对整次请求计费；Claude Haiku 5.5 在超过 100K Token 提示词时费率翻 5 倍 | 精简上下文或改用检索方案以压在阈值下，或路由至平价计费模型 |
| 全量开启数据驻留 | 为不需要合规驻留的租户多付约 1.1x 的全部 Token 费用 | 在网关层按租户精细绑定地理区域 |
| 按促销价做预算 | 推广期费率会到期（Gemini 4 Argon 于 12 月 1 日翻倍，Gemini 3.8 Flash 于 2027 年 1 月 1 日翻倍） | 统一按官方牌价（List Price）进行预测 |
| 盲目重试限额 429 错误 | 消费上限在次月 1 日前不会重置 | 按错误码分支处理；执行故障转移并触发告警寻呼 |

真实的线上事故印证了“失控 Agent 循环”这一条的凶险：失控的 Agent 曾在无人察觉的情况下，仅用一个周末就烧掉了数万美元。真正的防线在于循环内部的硬性上限，而非事后告警；如今托管运行时（Managed Runtimes）已开始原生提供这类保护（如 Claude Managed Agents 会话预算）。

---

## 面试高频问题 <a id="interview-questions"></a>

### Q：在流量平稳的情况下，你的 LLM 账单环比翻倍了。你会如何定位并解决？

**参考高分回答：**
首先是**归因**：如果并非所有调用都经过网关或代理按功能、团队、模型和路由打好标签，那么这就是最先要补齐的基础设施，因为你无法调试看不见的东西。有了归因数据后，我会将支出拆解到各个 Token 成本层，逐一排查常见元凶：是否某次提示词修改破坏了缓存命中率（系统提示词占输入 Token 的约 69%，缓存退化带来的冲击极大）；是否为简单任务开启了扩展思考模式（按输出费率计费且响应不可见）；是否某个 Agent 循环的步数悄然攀升；是否存在无上限输出或对话历史膨胀；或者是否发生了重试风暴。接着排查流量平稳时容易被掩盖的定价结构问题：提示词长度是否越过了长上下文阈值（超过 272K 输入时 OpenAI 会对整次请求按高阶费率计费；Claude Haiku 5.5 的分界线是 100K Token 提示词，跳涨幅度达 5 倍）；流量是否漂移到了 Fast 或固定数据驻留等级；是否切换过缓存读取费率不同的模型；或者某项推广期优惠恰好到期。投资回报率最高的修复手段几乎总是优先恢复 Prompt Caching，其次是模型规格匹配与输出封顶。同时，我还会把所有离线任务（评测、回填）迁移到 Batch API 或 Flex 等级以省下约一半费用，并设置分功能预算与突增告警，确保下次再出现翻倍苗头时第一天就能触发值班寻呼。

### Q：为什么 AI 产品的毛利率低于传统 SaaS，工程师又能为此做些什么？

**参考高分回答：**
因为每一次请求都伴随可变的 Token 成本，所以 AI 产品的商业本质更接近按“销货成本”运转的业务，而非零边际成本软件；行业披露的毛利率通常比典型 SaaS 低约 25–30 个百分点。工程师可以从两个维度切入破局。**结构层面**：缓存静态提示词前缀、对模型做规格匹配与级联路由、优先用 RAG 替代长上下文硬塞、将高并发窄任务蒸馏到小模型上，并将离线任务层全部批处理化。**运营层面**：围绕单位经济效益（单轮对话成本、每解决一个结果的成本）建立可观测性埋点，从而支持产品定价向按结果收费的模式演进——只有摸清解决单个问题的成本，这种定价模式才能跑通。控制成本杠杆是实打实的工程职责，而不仅仅是财务部门的事。

### Q：团队打算将一项 300K Token 上下文的工作负载从 Claude Sonnet 5.5 迁移到 GPT-6 Sol，理由是两者牌价同为 $2/$10。你会检查哪些点？

**参考高分回答：**
官方牌价相同反而是最不具备决策价值的信息。**第一，长上下文悬崖**：超过 272K 输入 Token 时，OpenAI 会对整次 GPT-6 Sol 请求按 $4/$15 计费，而 Sonnet 5.5 在 1M 以内始终维持平价计费（Anthropic 家族中的例外是 Haiku 5.5，其悬崖线在 100K）。在未命中缓存的情况下，一次 300K 输入、2K 输出的调用在 Sonnet 5.5 上花费约 $0.62（输入 $0.60 加输出 $0.02），而在 GPT-6 Sol 上则高达约 $1.23，因此除非能把上下文裁减至 272K 以下或改用检索方案，否则这次所谓“平价”迁移反而会让单次调用成本直接翻倍。如果团队仍倾向 OpenAI 生态，GPT-6.1 Terra（$1/$5，超过 272K 后调价至 $2/$7.50）在同一次调用上的成本约为 $0.62，此时决策就回归到各自在评测集上的质量表现。**第二，缓存机制**：自 10 月 7 日起，Sonnet 5.5 的缓存读取价格为 $0.10，仅为 GPT-6 Sol（$0.20）的一半，因此在重度依赖缓存的多轮循环中 Sonnet 的优势会进一步扩大。两者的 TTL 策略也不尽相同：Anthropic 提供 1.25x（5 分钟）和 2x（1 小时）写入，OpenAI 提供 1.25x（30 分钟）和 2.5x（12 小时）写入，我会根据该负载的实际复用间隔来匹配方案。**第三，推理思考开销**：Sonnet 5.5 默认采用高推理工作量且无法彻底关闭思考，因此我会基于真实调用链路（Traces）对比两者的总计费输出 Token，而不是只看可见输出。**第四，其他乘数项**：例如数据驻留（双方一旦固定地理区域均约加收 10%）以及服务等级。**最后，质量与接口契约**：跑一遍我们的核心 Eval 套件，并核查强制工具选择（Forced Tool Choice）等请求结构差异。最终我会依据实测的**单任务成本（Cost per Task）**而非价格表来做决定。

---

## 参考资料 <a id="references"></a>

- Datadog，[State of AI Engineering 2026](https://www.datadoghq.com/state-of-ai-engineering/)
- FinOps Foundation，[Optimizing GenAI Usage](https://www.finops.org/wg/optimizing-genai-usage/) 与 [FinOps for AI](https://www.finops.org/wg/finops-for-ai-overview/)
- Anthropic，[prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)；OpenAI，[prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- Anthropic，[pricing](https://platform.claude.com/docs/en/about-claude/pricing)、[service tiers](https://platform.claude.com/docs/en/api/service-tiers) 与 [rate limits](https://platform.claude.com/docs/en/api/rate-limits)；OpenAI，[pricing](https://developers.openai.com/api/docs/pricing)
- Anthropic，[Message Batches API](https://docs.anthropic.com/en/docs/build-with-claude/batch-processing)；OpenAI，[Batch API](https://platform.openai.com/docs/guides/batch)
- Anthropic，[Claude Opus 5.5 and coding-session telemetry](https://claude.com/blog/claude-opus-5-5-built-for-coding-sessions-that-use-more-context)
- Chen et al.，"FrugalGPT" arXiv:2305.05176
- Bessemer，[the AI pricing and monetization playbook](https://www.bvp.com/atlas/the-ai-pricing-and-monetization-playbook)

---

*上一章：[AI 网关与模型路由](03-ai-gateways-and-model-routing.md)*
