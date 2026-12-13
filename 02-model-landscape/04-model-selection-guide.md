# 模型选型指南

一套结合能力、成本、延迟与运维因素，为业务场景选择合适 LLM 的实用框架。

## 目录

- [选型框架](#selection-framework)
- [能力对比](#capability-comparison)
- [场景映射](#use-case-mapping)
- [成本分析](#cost-analysis)
- [运维考量](#operational-considerations)
- [多模型策略](#multi-model-strategies)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## 选型框架 <a id="selection-framework"></a>

### 决策树（2026 年 11 月）

```mermaid
flowchart TD
    A["新工作负载"] --> B{"你的 Eval 显示高推理强度下的<br/>Opus 5.5 仍不达标吗？"}
    B -- 是 --> C["能力上限：<br/>GPT-6.3 Astra（$8 / $40）或<br/>Claude Fable 5.1（$10 / $50）"]
    B -- 否 --> D{"必须使用开源权重<br/>或部署在自建 VPC 内吗？"}
    D -- 是 --> E["DeepSeek V4.1-Flash-1017、GLM-5.3-Flash、<br/>MiMo-V2.6、Hy4 preview（检查许可证限制）"]
    D -- 否 --> F{"Agentic 编程或<br/>长周期（Long-Horizon）Agent？"}
    F -- 是 --> G["Claude Opus 5.5（$4 / $20）；<br/>大规模集群可选 Sonnet 5.5 或 GPT-6.2 Sol（$2 / $10）"]
    F -- 否 --> H{"Prompt 是否经常<br/>超过 100K Token？"}
    H -- 是 --> I["Sonnet 5.5 或 Opus 5.5（1M 内均一价格；勿选 Haiku 5.5）、<br/>272K 以下的 GPT-6 系列模型，或采用上下文压缩（Compaction）/ RAG"]
    H -- 否 --> J{"高并发、<br/>成本优先？"}
    J -- 是 --> K["GPT-6 Luna 或 Claude Haiku 5.5（$0.10 / $0.50）；<br/>Gemini 3.8 Flash（按 $1.50 / $7.50 做预算）"]
    J -- 否 --> L["默认首选：GPT-6.1 Terra（$1 / $5），<br/>或 Claude Sonnet 5.5 / GPT-6.2 Sol（$2 / $10）"]
```

2026 年 9 月有两项变化改变了这棵决策树。Anthropic 现建议客户直接从 **Opus 5.5** 起步——其价格仅为 Fable 5.1 的 40%，且在 Anthropic 自家发布表中的 Agentic 与编程基准测试（厂商公布数据）上全面超越后者，因此上限档位只作为升级兜底路径，而非起点。同时，$2 / $10 的中端档位（Sonnet 5.5、GPT-6 Sol、GPT-6.1 Sol）在厂商公布的 Agentic Eval 中已足够接近旗舰模型，大多数 Agent 流量可能并不需要 Opus 级别的定价；在将整个集群迁移过去之前，请务必在你自己的任务上加以验证。

10 月的动态又一次改变了格局。GPT-6.1 Terra（$1 / $5）和 Claude Haiku 5.5（$0.10 / $0.50）填补了中档与高速档位，至此两家厂商均提供了三档定价。此外，长 Prompt 分支的阈值也从 272K 下移到了 100K：一旦 Prompt（含缓存 Token）超过 100,000 个 Token，Haiku 5.5 就会对整次请求按 5 倍费率计费，因此对于长上下文任务，Anthropic 最便宜的模型反而是错误选择——而 Anthropic 的其他模型在此类场景下并不收取附加费。

### 核心选型因素

| 因素 | 权重 | 考量要点 |
|------|------|----------|
| **Agentic 可靠性** | 高 | 工具调用准确率、多步规划能力、任务二值完成率（Binary Task Completion） |
| **单任务成本** | 高 | 单任务消耗的 Token 数 × 单价，而非单纯的每 Token 价格。Agentic 循环会多消耗 5x–10x 的 Token，而不同模型在单任务 Token 消耗上可相差数倍 |
| **上下文召回与定价** | 高 | 1M 上下文下的召回率，以及厂商是否设置长上下文计费悬崖（Claude Haiku 5.5 超过 100K 按 5 倍计费，OpenAI 超过 272K 涨价，xAI 在 200K 涨价） |
| **速率限制上限** | 高 | **（架构师进阶要点）**：服务商能否在不触发 429 错误的情况下承载你的 P99 吞吐量，以及月度消费上限（Monthly Spend Cap）是否会硬性阻断流量？ |
| **数据处理与隐私** | 高 | 零数据留存（Zero Data Retention，ZDR）的可用性（Opus 5.5 与 Sonnet 5.5 支持；Fable 5.1 仅在明确授权后支持；OpenAI Agents API 不支持）以及约 10% 的数据驻留（Data Residency）溢价 |
| **生态成熟度** | 高 | 生产环境验证记录、SDK 支持与企业级 SLA。SDK 大版本升级可能改变 API 契约：Anthropic 的新版 SDK 默认发送 API 版本 `2026-10-21`，该版本会在所有模型上拒绝采样参数（Sampling Parameters） |
| **生命周期跨度** | 中 | 各平台的最低退役保障期与提前通知期（Opus 5.5、Sonnet 5.5、Fable 5.1：不早于 2027 年 9 月；Haiku 5.5：不早于 2027 年 10 月 7 日），以及厂商是否严格兑现其声明的通知期（OpenAI 为其 GA 版 GPT-4o 与 GPT-4.1 快照提供了约 3 个月的通知期） |

---

## 能力对比 <a id="capability-comparison"></a>

### 前沿模型对比（2026 年 11 月）

下文各项评分均已标注来源。“AA”指 10 月 27 日公布的 Artificial Analysis Intelligence Index v5.0（其中 Claude Opus、Sonnet 与 Fable 的条目标注为“带回退（with fallback）”），标注 v5.0.1 的除外：AA 于 11 月 3 日更新评测方法后，依据 CritPt v2 对所有模型重新评分，将 Opus 5.5 调整为 59，Gemini 4 Carbon 调整为 60。v4.x 的分数采用不同量表，不可直接横向比较。除非另有说明，所有分数均为最高推理强度（max effort）下的成绩。

| 模型 | 优势 | 劣势 | 上下文 | 最适用场景 |
|------|------|------|--------|------------|
| **Claude Opus 5.5** ($4 / $20) | Anthropic 推荐的默认模型。AA v5.0.1 得分 59（v5.0 为 58），在开发者可调用的模型中位居第一（受限访问的 Gemini 4 Carbon 得分为 60）。在 Anthropic 发布表的每一行指标上均击败 Fable 5.1，并在大多数项目上领先 GPT-6 Astra（Terminal-Bench 4.0 在 xhigh 强度下为 66.4% vs 57.9%），不过 Astra 在 AutomationBench（41.4% vs 40.0%）和 Terminal-Bench-Science（64.6% vs 58.7%）上领先；以上均为厂商公布数据。独立评测方面，在 Terminal-Bench 4.0 排行榜位居第一（64.85%，max；tbench.ai，10 月 6 日收录）。缓存读取（Cache Reads）按 0.05x 计费；极速模式（Fast Mode，$8 / $40）已于 10 月 15 日结束研究预览；支持 ZDR | 默认推理强度降至 `medium`；无法禁用思考（thinking）；强制指定 `tool_choice` 会返回 400；头条公布的成绩包含触发安全护栏时回退（Safeguard Fallback）至 Opus 4.8 或 Opus 5 的情况 | 1M / 128K 输出 | Agentic 编程、计算机操控（Computer Use）、高难度生产任务 |
| **Claude Sonnet 5.5** ($2 / $10) | 在 Anthropic 的 Agentic Eval 中与 Opus 5.5 仅差数分（厂商公布的 Terminal-Bench 4.0 为 70.6%，OSWorld 2.1 部分集为 80.1%）。Terminal-Bench 4.0 排行榜第二（61.82%，max）。AA 得分 54。10 月 7 日起缓存读取降至 0.05x（$0.10）。支持 ZDR | 独立评测中，较低推理强度下与 Opus 的差距拉大（high 强度下 AA 为 41，而 Opus 5.5 为 52）；设置 `thinking: disabled` 返回 400；思考块（Thinking Blocks）与生成它们的账号绑定 | 1M / 128K | Agent 集群、规模化编程、默认对话场景 |
| **Claude Fable 5.1** ($10 / $50) | Anthropic 的能力上限模型。1M 上下文内维持 $10 / $50 均一价格，缓存读取 0.025x。Terminal-Bench 4.0 排行榜 57.88%（max） | 在 Anthropic 自家表格中已被价格仅为其 40% 的 Opus 5.5 击败；xhigh 强度下 AA 为 50，比 Opus 5.5 低 8 分；默认 30 天数据留存，仅在获批后支持 ZDR | 1M / 128K | 更高推理强度下的 Opus 5.5 仍无法通过你的 Eval 的任务 |
| **GPT-6.3 Astra** ($8 / $40) | 2026 年 12 月 11 日发布（`gpt-6.3-astra`），以较初代 GPT-6 Astra 降价 20% 的相同费率接替 GPT-6.2 Astra（11 月 17 日）。AA v5.0.2 在 `max` 强度下得分 64（单任务约 $6.13），持久推理配置下得分 63。OpenAI 官方报告 Terminal-Bench 4.1 达 67.3%（单任务 $4.40）、Vals Index v2.3 达 71.7%。新增原生音视频 Token 输入、Persistent Mode（Beta，在 Codex 与 Responses API 中支持最长 24 小时自主执行周期）及 0.05x 缓存读取（$0.40） | 输入超过 272K 后整次请求按 $16 / $60 计费；无 Flex 层级（改用 2 小时优惠 30% / 8 小时优惠 40% 的后台完成窗口） | 1.05M / 128K | OpenAI 技术栈上的上限级推理、数小时长周期自主编程/研究循环、原生音视频多模态任务 |
| **GPT-6.2 Sol** ($2 / $10) | 2026 年 11 月 17 日发布（`gpt-6.2-sol`），在维持原价不变的前提下接替 6.1 Sol。AA 得分 57（`max`），以 6.3 Astra 四分之一的输入价格追平了 9 月版 GPT-6 Astra 的上限分数；缓存读取 0.05x（$0.10） | 272K 整单计费悬崖（$4 / $15） | 1.05M / 128K | OpenAI 体系下编程与 Agent 集群的生产环境默认首选（与 `gpt-6.1-terra` 及 `gpt-6-luna` 搭配组成路由；官方无 6.2 Terra 或 6.2 Luna） |
| **GPT-6 Astra** ($10 / $50) | 2026 年 9 月版能力上限模型，现已被定价 $8 / $40 的 GPT-6.2 与 GPT-6.3 Astra 取代。Terminal-Bench 4.0 排行榜 58.18%（max），与 GPT-6.1 Sol 并列，位于 Opus 5.5 与 Sonnet 5.5 之后。单次编程任务的 Token 消耗约为 GPT-5.6 Sol 的三分之一（AA 数据）。AA 得分 57 | 已被新代取代且比 6.3 Astra 贵 25%（$10 / $50 vs $8 / $40，缓存读取 0.1x vs 0.05x）；超过 272K 后整次请求按 $20 / $75 计费；不支持 temperature、top_p、logprobs 及 `none` 推理强度 | 1.05M / 128K | 已锁定版本号的存量部署；新的上限任务建议迁移至 GPT-6.3 Astra。超出 Astra 限制的网络安全任务需转向受限访问的 GPT-6-Cyber（$20 / $100） |
| **GPT-6.1 Sol** ($2 / $10) | 9 月 29 日发布，已于 11 月 17 日被同价位的 GPT-6.2 Sol 取代。AA 得分 55，在 Terminal-Bench 4.0 排行榜上以 58.18% 与 GPT-6 Astra 并列。缓存读取 0.05x；10 月 8 日起向所有 API 用户开放 Ultrafast 模式（$12 / $60） | 272K 计费悬崖；默认推理强度为 `medium`；相同价格下在 AA 榜单落后 GPT-6.2 Sol 2 分 | 1.05M / 128K | 已锁定版本号的存量部署；新建项目优先选择 GPT-6.2 Sol |
| **GPT-6.1 Terra** ($1 / $5) | AA 得分 51，仅比 Sonnet 5.5 低 3 分而价格只有其一半。缓存读取 0.05x；提供 `none` 推理强度以适配延迟敏感路径；亦已上线 Bedrock | 10 月 26 日刚发布，除 AA 外的独立评测尚少；默认 `medium` 强度下 AA 为 38，因此头条高分需要消耗 max 强度的 Token；网络安全评级为 Critical；存在 272K 计费悬崖 | 1.05M | OpenAI 中档主力：不需要用到 Sol 的 Agent 集群与通用生产任务 |
| **GPT-6 Sol / GPT-6 Luna** ($2 / $10; $0.10 / $0.50) | 价格为 GPT-5.6 的一半；Luna 重新拉低了 OpenAI 的入门门槛（AA 28） | 在 9 月 25 日于相同模型 ID 下发布修复前，图像理解能力曾出现退化；GPT-6.1 Sol 同价且缓存读取更便宜 | 1.05M / 128K | Sol：已有存量集成。Luna：路由分发、分类、信息抽取 |
| **Gemini 4 Argon**（11 月 30 日前 $2 / $10；12 月 1 日起 $4 / $20） | 10 月 13 日正式发布（GA）。原生支持文本、图像、视频、音频和 PDF 输入；支持计算机操控；通过长解码输出最高可达约 1M。AA 得分 50（high） | 12 月 1 日起价格翻倍至与 Opus 5.5 相同的官方标价，但 AA 分数低 8 分；仅支持隐式缓存（Implicit Caching）；默认输出上限 65,536；仅限付费层级 | 输入与输出共享 1M | Google 技术栈上的重度多模态与超长文本生成任务 |
| **Gemini 3.8 Flash**（首发价 $0.75 / $3.75；2027 年 1 月 1 日起 $1.50 / $7.50） | 在 DeepSWE v1.1 上以 74% 的成绩与 GPT-6 Astra 和 Opus 5 并列，且单任务成本最低（$2.36）。Google 官方推荐用于 Gemini 计算机操控的模型（Computer Use 工具已于 10 月 30 日 GA） | 1 月 1 日起价格翻倍；单任务消耗的推理 Token 较多；AA 得分 31（high）；输出上限 65,536 Token | 1M / 65K | 单任务成本最优的编程 Agent；高并发 RAG |
| **Grok 4.7** ($2 / $6) | $2 输入档模型中输出价格最低；采用了全新的更大基座模型 | 达到 200K 时整次请求价格翻倍；AA 得分 35（high），比主流 $2 / $10 模型低约 20 分；极速版仅在 Cursor 和 Grok Build 中提供 | 500K | 200K 上下文以内的重输出型任务 |
| **Muse Wonder** ($4 / $20) | Meta 推出的全新闭源旗舰（10 月 12 日上线 Meta Model API）；1M 上下文；支持跨浏览器、桌面和移动端应用的计算机操控（据 Meta 描述）。AA 得分 43 | 标价与 Opus 5.5 持平但 AA 低 15 分；Meta 发布时未提供基准测试数据；更强的 Muse Wonder Full（AA 50）仅随 Muse Code 订阅提供，因此你的 API Eval 测得的是较弱版本 | 1M | 已深耕 Meta 技术栈的团队（需先与 Opus 5.5 进行一对一实测对比） |
| **Muse Spark 1.3** ($1.25 / $4.25) | 定价明显低于 $2 / $10 档位（尚未在 AA v5.0 上评分） | 输出比 1.2 更啰嗦，导致单任务成本上升；Contributor 档位以交出数据换取低价 | 1M | 价格敏感的通用任务（需先核验单任务成本） |

**已迭代但仍在提供服务的模型：** Claude Opus 5、Sonnet 5、Fable 5、Opus 4.8 与 Haiku 4.5；GPT-5.6 Sol、Terra 与 Luna；GPT-5.5。Claude Sonnet 4.5 将于 2026 年 11 月 30 日在 Claude API 退役（Bedrock 上为 2027 年 4 月 8 日），而发往 `gemini-3.7-flash` 的请求目前已实际由 3.8 Flash 承接。

**受限访问或已官宣但绝大多数开发者尚无法调用的模型（截至 2026 年 11 月 6 日）：** Google 的 **Gemini 4 Carbon**（10 月 28 日公布）目前仅限 Fairwind Program 中的部分网络安全防御人员使用，且无公开模型 ID，但其在 AA v5.0.1 上以 60 分登顶。**GPT-6 Rosalind**（10 月 30 日，$15 / $75）、**GPT-6-Cyber**（11 月 5 日，$20 / $100，需具备 Daybreak Red 权限并单独完成模型审批与 IP 白名单配置）以及 **Claude Mythos 5.1** 均仅限可信准入（Trusted-Access）。切勿基于其中任何一款制定产品规划。一个月前处于“已发布未上线”状态的两款模型现已全面开放（GA）：Gemini 4 Argon（10 月 13 日）与 Claude Haiku 5.5（10 月 7 日）。

### 经济型模型对比

| 模型 | 成本（每 1M 输入 / 输出） | 质量信号 | 上下文 | 最适用场景 |
|------|---------------------------|----------|--------|------------|
| **GPT-6 Luna** | $0.10 / $0.50（超过 272K 为 $0.20 / $0.75） | AA 28；GPT-5.6 Luna 的继任者，价格减半 | 1.05M | 路由分发、分类、信息抽取；同时也是 Decisions API 的默认模型 |
| **Claude Haiku 5.5** | 100K Token 以内 Prompt 为 $0.10 / $0.50；超过则整次请求按 $0.50 / $2.50 计费 | AA 36；Terminal-Bench 4.0 为 39.2%（Anthropic 数据） | 1M | Anthropic 技术栈内短 Prompt 的高速档位；任何接近 100K Token 的请求均应路由至其他模型 |
| **GPT-6.1 Terra** | $1.00 / $5.00 | max 强度下 AA 51，`medium` 为 38 | 1.05M | 处于 Luna 之上、升级到 Sol 之前的中间台阶 |
| **Gemini 3.8 Flash** | 首发价 $0.75 / $3.75；2027 年 1 月 1 日起 $1.50 / $7.50 | DeepSWE v1.1 为 74%（三方并列第一）；AA 31（high） | 1M | 编程 Agent、RAG |
| **DeepSeek V4.1-Flash** | 峰期 $0.30 / $1.20；错峰半价 | max 强度下 AA v5.0.1 为 33，high 为 29（1017 版本） | 1M | 可调度至错峰时段执行的批处理任务（周末全天均为错峰时段） |
| **GLM-5.3-Flash** | $0.15 / $0.50 | AA 28 | 1M | MIT 权重：API 调用与私有部署可运行同一模型 |
| **MiMo-V2.6-Flash** | $0.14 / $0.28（OpenRouter） | - | 1M | MIT 协议，309B 总参数 / 15B 激活参数；脱离 API 自建时可装入单台 8 卡 GPU 节点 |
| **Claude Haiku 4.5** | $1.00 / $5.00 | 已被替代；100K 以下价格是 Haiku 5.5 的 10 倍 | 200K | 仅用于仍依赖 prefill 或 `budget_tokens` 且暂无法迁移的遗留代码；Foundry 已排定其于 11 月 15 日退役 |

### 开源权重模型

| 模型 | 参数量 | 许可证 | AA（标注处为 v5.0.1） | 最适用场景 |
|------|--------|--------|-----------------------|------------|
| **Moonshot Kimi K3.1 Pro** | 2.8T / 104B 激活 | Kimi K3.1-Pro License（类 MIT 授权；年营收超 2000 万美元的 MaaS 需单独签约；MAU 超 1 亿需在 UI 标注来源） | 46（v5.0.1；AA 仍将其标为闭源） | 自 11 月 4 日放出权重以来开源评分最高；Moonshot 托管价 $2 / $10；自建部署需约 1.56 TB 的 MXFP4 权重显存空间 |
| **DeepSeek V4.1-Flash-1017** | 552B（763B Checkpoint）；8B / 16B 激活 | MIT | 33（v5.0.1，max）；high 为 29 | MIT 协议模型最高分；低成本 1M 上下文推理部署 |
| **Z.ai GLM-5.3** | 744B / 40B 激活 | MIT，外加年营收超 100 亿美元 MaaS 运营商需进行安全审查 | 32（v5.0.1，max）；low 为 23 | Agentic 编程；亦已上线 Amazon Bedrock |
| **Xiaomi MiMo-V2.6-Pro** | 1.02T / 42B 激活 | MIT | 30（v5.0.1） | 全模态（Omni-modal）输入；需两台 8 卡 GPU 节点 |
| **Ant Group Ling-3.1-flash-1019** | 560B / ~25B 激活 | MIT | 30（v5.0.1） | 输出极其啰嗦（该指数测试中消耗 240M 输出 Token，中位数为 99.3M）：需按单任务成本评估 |
| **StepFun Step 5 Preview** | 600B / 27B 激活 | StepFun Model License 1.0（年营收超 2000 万美元的 MaaS 及任何品牌硬件设备需单独签约） | 29 | 输出较啰嗦；需核查单任务 Token 消耗 |
| **Z.ai GLM-5.3-Flash** | 320B / 18B 激活 | MIT | 28 | Agentic 编程私有部署的默认候选 |
| **Mistral Large 4** | ~1T / 49B 激活 | Mistral Ecosystem Open-Weight License（任何 MaaS 商业化均需单独授权） | High（默认）26，Medium 23 | 仅限内部私有部署；未签约不得对外转售。推理模式分为 Low、Medium 和 High，因此之前请求无推理的预览版代码必须改为发送 low |
| **Meta Muse Spark Open** | 816B / 42B 激活 | Muse Model License（需署名；年营收超 2000 万美元的 MaaS 需单独签约） | 25（v5.0.1） | 美国开源权重模型最高分；支持文本、图像、视频与音频输入。亦托管于 Fireworks，价格与 Muse Spark 1.3 相同的 $1.25 / $4.25，可根据许可证和数据条款二选一；Hugging Face 仓库需人工审批 |
| **Moonshot Kimi K3** | 2.8T / 104B 激活 | 自定义协议：年营收超 2000 万美元的 MaaS 需单独签约 | - | 若许可证合规，是极强的通用模型；已上线 Amazon Bedrock 并支持显式 Prompt 缓存 |
| **Qwen3.8-Flash-Next** | 125B / 6B 激活 + 51B N-gram 记忆 | Qwen Community 1.0（任何 MaaS 或编程/办公助手商业应用需单独授权） | - | Qwen4 架构预览版；支持主机内存（Host-RAM）参数记忆。截至 11 月 6 日 Qwen4 正式版尚未发布，切勿围绕其权重或许可证制定规划 |
| **Tencent Hy4 preview** | 770B / 49B 激活 | Apache 2.0（仅限预览版 Checkpoint） | - | 接近前沿规模下最宽松干净的许可证。完整版 Hy4（11 月 4 日发布，AA v5.0.1 得分 35）目前仅提供 API，虽承诺开源权重但尚未公布日期与协议，切勿默认其也会采用 Apache 2.0 |
| **Qwen3.8-27B** | 27B 稠密 | Apache 2.0 | 20（v5.0.1，xhigh） | 单卡 GPU 级别 |
| **Nanbeige4.3-33B** | 33B 稠密 | Apache 2.0 | 20（v5.0.1） | 与 Qwen3.8-27B 同属单卡 GPU 级别，但单任务成本更高（输出 160M Token vs 中位数 77.7M）；无公开 API |
| **Reflection AI Beam 1.0** | 501B / 23B 激活 | Apache 2.0 | 18（v5.0.1） | 500B 规模下无附加条件的美国原产 Apache 许可；属于合规溯源（Provenance）之选，而非能力之选 |
| **Ricursive Ripple-65B Preview** | 65B 稠密 | Apache 2.0 | -（尚未评分） | 厂商公布 Terminal-Bench 2.1 为 80.52；建议等待独立评测结果 |
| **Inkling-Small** | ~266B / 12B 激活 | Apache 2.0 | 13 | 美国原产、Apache 协议、微调基座 |
| **NVIDIA Nemotron 3.5 Super VL** | 120B / 12B 激活 | OpenMDW-1.1 | 14 | NVIDIA 技术栈开源 Agent；取代 Nemotron 3 Ultra（12 分）成为默认选择，支持图像和视频输入，可部署于四张 H100 上 |

先查许可证，再看基准测试分数。如今多家头部开源模型都附带了针对 Model-as-a-Service（MaaS）转售商的营收门槛商业条款；Mistral Large 4 对任何营收规模的 MaaS 业务均要求单独授权，而 Mistral Medium 3.5 的权重在月营收超过 2000 万美元后即撤回全部使用权。在 AA v5.0.1 上，若把 Kimi K3.1 Pro 计入开源，最佳开源模型落后最佳可调用闭源模型 13 分（46 vs 59），若按 AA 自家的开源标签（DeepSeek 的 33 分）则落后 26 分，因此引用分数时必须说明统计口径；无论按哪种口径，开源权重的优势在于可控性、数据驻留和微调自由度，而非能力上限。Llama 4 仅发布了 Scout（总参数 109B）和 Maverick（总参数约 400B），并不存在 Llama 4 8B、70B 或 405B。

---

## 场景映射 <a id="use-case-mapping"></a>

### 按应用类型划分（2026 年 11 月）

| 应用场景 | 推荐模型 | 选型依据 |
|----------|----------|----------|
| **能力上限研究 / 最棘手难题** | Claude Fable 5.1、GPT-6 Astra | 仅在更高推理强度下的 Opus 5.5 仍无法通过你的 Eval 时才升级至此；Fable 在 1M 内保持均一价格，Astra 超过 272K 价格翻倍 |
| **自主开发（Autonomous Dev）** | Claude Opus 5.5、Claude Sonnet 5.5、GPT-6.1 Sol；追求单任务性价比可选 GPT-6.1 Terra 或 Gemini 3.8 Flash | Opus 5.5 在 Anthropic 发布表的每一行均击败 Fable 5.1，并在编程相关项目上超越 Astra（Astra 在 AutomationBench 和 Terminal-Bench-Science 领先），而 Sonnet 5.5 公布的成绩与 Opus 5.5 仅差数分（均为厂商公布数据）；这两款 Claude 模型同时也领跑 Terminal-Bench 4.0 排行榜；Sonnet 5.5 与 GPT-6.1 Sol 以 $2 / $10 支撑大规模集群 |
| **企业级 RAG** | Claude Sonnet 5.5、Gemini 3.8 Flash；信息抽取用 GPT-6 Luna | Sonnet 5.5 在 1M 内均一价格（Haiku 5.5 不行，超过 100K 按 5 倍计费）；Flash 适合大吞吐量；使用 OpenAI 时需将 Prompt 控制在 272K 以内 |
| **智能客服** | GPT-6 Luna、Claude Haiku 5.5、Gemini 3.8 Flash（低思考强度） | 低延迟与低成本。Haiku 5.5 仅在对话历史与检索上下文总和低于 100K Token 时适用；疑难工单升级至 GPT-6.1 Terra 或 Sonnet 5.5 |
| **复杂推理 / 调试** | Claude Opus 5.5（high 或 xhigh 强度）、GPT-6 Astra、Claude Fable 5.1 | 推理强度（Reasoning Effort）是核心调节旋钮；仅在 Eval 证明确实带来收益时才为 max 强度付费 |
| **计算机操控（Computer Use）** | Claude Opus 5.5、Gemini 3.8 Flash、GPT-6 Astra | OSWorld 2.0 排行榜（v2.1 全集）：max 强度下的 Opus 5 二值完成率为 44.33%。厂商公布的局部子集分数：离线子集上 Opus 5.5 为 81.8%、Astra 为 72.6%、Haiku 5.5 为 72.4%（彼此不可横向对比，也不可与二值完成率对比）。Haiku 5.5 的系统卡（System Card）报告其在 GUI 计算机操控中遭遇提示词注入（Prompt Injection）的成功率为 24.4%，因此必须进行隔离 |
| **语音 Agent** | `gpt-live-1`、Gemini 3.8 Live、`gpt-realtime-2.1` | 按分钟计费与按 Token 计费模式存在差异；参见 [实时语音 Agent](../18-voice-and-audio-agents/01-realtime-voice-agents.md) |
| **视频 / 多模态** | 视频与音频处理选用 Gemini 3.8 Flash 或 Gemini 4 Argon；重图像任务选用 GPT-6 Sol 或 Claude Opus 5.5 | Gemini 原生支持文本、图像、视频、音频和 PDF 输入；GPT-6 Sol 及当前 Claude 模型仅支持文本与图像输入，不支持音频或视频 |
| **私有化 Agent** | DeepSeek V4.1-Flash-1017、GLM-5.3-Flash、MiMo-V2.6、Hy4 preview（开源权重） | 许可条款最友好的高能力 Agentic 开源模型 |

### 按约束条件划分

| 约束条件 | 应对策略 |
|----------|----------|
| **延迟极其敏感** | 极速通道（Astra 和 GPT-6.1 Sol 的 OpenAI Fast 2x、Ultrafast 6x；Opus 5.5 的 Anthropic Fast Mode，10 月 15 日已结束预览）、小参数或低推理强度模型（GPT-6 Luna、低强度下的 Claude Haiku 5.5、`none` 强度下的 GPT-6.1 Terra、低思考模式下的 Gemini 3.8 Flash）、扩散模型（Diffusion Models，如 Mercury 2.5，厂商公布 1,107 tokens/s）或私有部署小模型 |
| **长 Prompt（超过 100K Token）** | Claude Sonnet 5.5、Opus 5.5 或 Fable 5.1（1M 内均一价格），Gemini 3.8 Flash 或 Gemini 4 Argon（无 Prompt 长度阶梯价）。超过 100K 务必避开 Claude Haiku 5.5：含缓存 Token 在内的整次请求都会按 5 倍计费。OpenAI 在 272K 以上、xAI 在 200K 以上会对整次请求重新定价，不过 GPT-6 Luna 即便触发了 $0.20 / $0.75 的长上下文费率依然很便宜，仍低于 Haiku 5.5 的 $0.50 / $2.50。Llama 4 Scout 的 10M 窗口在超过 32K 后性能迅速衰减 |
| **零数据泄漏** | 在自建 VPC 内私有部署 GLM-5.3-Flash、MiMo-V2.6 或 Hy4 preview，或采用支持 ZDR 的 API（Claude Opus 5.5、Sonnet 5.5） |
| **复杂工具调用** | Claude Opus 5.5 或 GPT-6.1 Sol。在 Opus 5.5、Sonnet 5.5 和 Fable/Mythos 5.1 上强制指定 `tool_choice` 会返回 400 错误，因此需改用 `auto` 配合严格的工具 Schema；Haiku 5.5 虽接受强制 `tool_choice`，但该轮次会跳过思考过程直接作答 |
| **长生命周期受监管负载** | 选择已公布退役下限的模型（Opus 5.5、Sonnet 5.5、Fable 5.1 不早于 2027 年 9 月；Haiku 5.5 不早于 2027 年 10 月 7 日；Bedrock 上的 GPT-6 Astra 不早于 2027 年 9 月 8 日）。下限仅代表最低保障：OpenAI 为其 GA 版 GPT-4o 和 GPT-4.1 快照提供了约三个月的退役通知期 |

---

## 成本分析 <a id="cost-analysis"></a>

### 成本建模（2026 年 11 月）

| 模型 | 输入 / 1M | 输出 / 1M | 备注 |
|------|-----------|-----------|------|
| **Claude Fable 5.1** | $10.00 | $50.00 | 1M 内均一价格；缓存读取 $0.25 |
| **GPT-6 Astra** | $10.00 | $50.00 | 超过 272K 整次请求按 $20 / $75 计费 |
| **Claude Opus 5.5** | $4.00 | $20.00 | Anthropic 默认推荐；缓存读取 $0.20 |
| **Meta Muse Wonder** | $4.00 | $20.00 | 缓存读取 $0.20；Muse Wonder Full 无公开 API 定价 |
| **Gemini 4 Argon** | 11 月 30 日前 $2.00；12 月 1 日起 $4.00 | $10.00；12 月 1 日起 $20.00 | 应按 12 月正式价格做预算；仅支持隐式缓存 |
| **GPT-5.6 Sol** | 促销价 $4.00（标价 $5.00） | 促销价 $20.00（标价 $30.00） | OpenAI 将促销截止日期定为 2026 年 11 月 30 日且未公布后续调价；12 月 1 日起按标价做预算 |
| **Claude Sonnet 5.5** | $2.00 | $10.00 | 与 Sonnet 5 同价；10 月 7 日起缓存读取降至 $0.10 |
| **GPT-6.1 Sol / GPT-6 Sol** | $2.00 | $10.00 | 超过 272K 按 $4 / $15 计费；6.1 缓存读取按 0.05x 计费 |
| **Gemini 3.1 Pro Preview** | $2.00 | $12.00 | 超过 200K 按 $4 / $18 计费 |
| **Grok 4.7** | $2.00 | $6.00 | Prompt 达到或超过 200K 时，所有 Token 按 $4 / $12 计费 |
| **Muse Spark 1.3** | $1.25 | $4.25 | 需密切关注单任务 Token 消耗 |
| **GPT-6.1 Terra** | $1.00 | $5.00 | 超过 272K 按 $2 / $7.50 计费；缓存读取按 0.05x 计费 |
| **Gemini 3.8 Flash** | 首发价 $0.75，2027 年 1 月 1 日起 $1.50 | 首发价 $3.75，2027 年 1 月 1 日起 $7.50 | 长周期项目请按 2027 年价格做预算 |
| **DeepSeek V4.1-Flash** | 峰期 $0.30 | 峰期 $1.20 | 错峰时段半价 |
| **GPT-6 Luna** | $0.10 | $0.50 | 跑量档位；超过 272K 按 $0.20 / $0.75 计费 |
| **Claude Haiku 5.5** | $0.10（Prompt 超 100K 为 $0.50） | $0.50（Prompt 超 100K 为 $2.50） | 超过 100K 的费率适用于整次请求，包含缓存 Token |

完整费率表、缓存计费条款与模型退役日历请参阅 [定价与成本](03-pricing-and-costs.md)。

### 成本对比示例

假设每次请求包含 1K 输入 Token + 500 输出 Token，标准层级，无缓存：

| 请求量 | GPT-6 Astra | Claude Opus 5.5 | Sonnet 5.5 / GPT-6 Sol | GPT-6.1 Terra | Gemini 3.8 Flash（首发价 / 标价） | GPT-6 Luna / Claude Haiku 5.5 |
|--------|-------------|-----------------|------------------------|---------------|----------------------------------|-------------------------------|
| 1 万次/月 | $350 | $140 | $70 | $35 | $26.25 / $52.50 | $3.50 |
| 100 万次/月 | $35,000 | $14,000 | $7,000 | $3,500 | $2,625 / $5,250 | $350 |

*核心洞察：单纯的每 Token 单价表会夸大成本差距。在 DeepSWE v1.1 上同以 74% 并列的三个模型，单任务实际成本分别为 Gemini 3.8 Flash 的 $2.36、GPT-6 Astra 的 $4.43 和 Claude Opus 5 的 $11.84。Flash（按首发价）与 Astra 之间 13 倍的标价差距，落到单任务上缩小到了 1.9 倍，因为不同模型完成同一任务消耗的 Token 数并不相同。请按单任务定价，而非按 Token 定价。*

---

## 运维考量 <a id="operational-considerations"></a>

### 速率限制与配额

| 服务商 | 层级 | 限额示例 | 备注 |
|--------|------|----------|------|
| Anthropic | Start / Build / Scale | 月度消费上限 $500 / $1,000 / $200,000。Scale 层级：Opus 5.5 与 Sonnet 5.5 为 10,000 RPM、10M ITPM、2M OTPM；Fable 5.x 为 4,000 RPM、4M ITPM、800K OTPM | 触发消费上限会返回 429 `enforced_spend_limit_reached` 且不附带 `retry-after`，直到下月 1 日 00:00 UTC 才会恢复。缓存读取不计入 ITPM |
| OpenAI | Build / Launch / Grow | 按模型与层级划分。OpenAI 于 10 月 6 日将使用层级从五个缩减为三个，因此基于旧层级编号调优的限流配置需要重新核查 | 自 9 月 2 日起，爬坡过快的流量会收到 429 `slow_down`；服务过载会返回 503，两者均可能附带可选的 `Retry-After` |
| Amazon Bedrock | 服务配额（Service Quotas） | GPT-6 Astra 的输出 Token 按 10 倍消耗 TPM 配额 | 处于 Legacy 状态的模型会禁止新客户开通，且现有客户若闲置超过 15 天可能会失去访问权限 |

请前往你所在组织的限额页面核对精确数值；具体限额会随层级与模型动态调整。

### 可靠性设计模式

```python
class ReliableModelClient:
    def __init__(self):
        self.providers = {
            "primary": AnthropicClient(model="claude-sonnet-5-5"),
            "fallback1": OpenAIClient(model="gpt-6-sol"),
            "fallback2": GoogleClient(model="gemini-3.8-flash"),
        }

    async def generate(self, prompt: str) -> str:
        for name, client in self.providers.items():
            try:
                return await client.generate(prompt)
            except RateLimitError as e:
                if e.code == "enforced_spend_limit_reached":
                    alert_finops(name)      # 月度消费硬上限：重试无济于事
                elif e.code == "slow_down":
                    await ramp_down(name)   # 流量增长过快；对该服务商退避降速
                continue
            except ServiceError:            # 包含 503 过载错误
                continue

        raise AllProvidersUnavailable()
```

**降级回退（Fallback）必须跨厂商。** 2026 年 8 月 16 日至 9 月 29 日期间，Anthropic 至少发生了 12 起重大或严重故障；OpenAI 也在 9 月 29 日发生了波及 API、ChatGPT 与 Codex 的长达约 5 小时 20 分钟的中断。同厂商内部的回退会共享同一故障域。

**在 Claude 不同模型之间进行对话中途故障切换（Failover）需格外谨慎。** 在 Fable 5.1、Opus 5.5、Sonnet 5.5 和 Haiku 5.5 上，思考块（Thinking Blocks）与生成它们的模型以及对话前缀绑定；在 Sonnet 5.5 和 Haiku 5.5 上还会进一步绑定生成它们的账号。回退模型会静默丢弃自己无法读取的思考块（Haiku 5.5 会直接丢弃来自 Opus 5、Opus 5.5、Sonnet 5.5、Fable 和 Mythos 的思考块而不报错，导致 Sonnet 切向 Haiku 时丢失推理上下文）；而对于 2026 年 8 月 31 日及之后创建的账号，改写思考块之前的任何内容都会直接返回 400。请以仅追加（Append-Only）的方式重放历史消息，切勿在路由至备用模型途中修改历史内容。

### 抽象层

```python
class LLMClient:
    """面向多厂商的统一接口。"""
    
    def __init__(self, config: dict):
        self.default_model = config["default_model"]
        self.clients = self._init_clients(config)
    
    async def generate(
        self,
        messages: list[dict],
        model: str = None,
        **kwargs
    ) -> str:
        model = model or self.default_model
        client = self._get_client(model)
        
        # 标准化请求格式
        normalized = self._normalize_request(model, messages, kwargs)
        
        # 调用模型服务商
        response = await client.generate(**normalized)
        
        # 标准化响应格式
        return self._normalize_response(response)
    
    def _normalize_request(self, model: str, messages: list[dict], kwargs: dict) -> dict:
        # 处理各服务商与不同代际模型之间的差异：
        # - Claude API 版本 2026-10-21（新版 Anthropic SDK 大版本的默认值）会在所有模型上
        #   拒绝 temperature/top_p/top_k，GPT-6 Astra 同样会拒绝这些参数：需将其剔除
        # - Claude Haiku 5.5 拒绝 assistant prefill 与 budget_tokens
        # - Claude Fable 5.1 / Opus 5.5 / Sonnet 5.5 在强制 tool_choice（"any" 或 "tool"）时
        #   会返回 400：请改用 "auto" 配合严格的工具 Schema。
        #   Haiku 5.5 接受强制 tool_choice，但不会返回思考块
        # - GPT-6 Astra 的工具调用必须通过 Responses API
        # - 显式设置推理强度（reasoning effort）；默认值在不同版本间会发生变化
        # - 在选择模型前先使用目标分词器统计 Prompt Token 数（含缓存 Token）：
        #   Haiku 5.5 超过 100K 会重新计价，OpenAI 超过 272K 会重新计价
        pass
```

---

## 多模型策略 <a id="multi-model-strategies"></a>

### 模型路由（Model Routing）

```python
class ModelRouter:
    def __init__(self):
        self.classifier = QueryClassifier()
        self.models = {
            "simple": "claude-haiku-5-5",     # $0.10 / $0.50，但仅限 100K 以内
            "medium": "gpt-6.1-terra",        # $1 / $5
            "complex": "claude-sonnet-5-5",
            "code": "claude-opus-5-5",
            "long_context": "claude-sonnet-5-5",  # 1M 内均一价格
            "reasoning": "gpt-6.1-sol"
        }
        # Prompt 大小（含缓存 Token）超过该阈值时，各模型会对整次请求按更高费率计费
        self.cliffs = {"claude-haiku-5-5": 100_000, "gpt-6.1-terra": 272_000,
                       "gpt-6.1-sol": 272_000}
    
    async def route(self, query: str, context_length: int) -> str:
        # 分类请求复杂度
        query_type = await self.classifier.classify(query)
        model = self.models[query_type]
        
        # 长上下文覆盖路由：避免整次请求触发高价重计费
        # （Haiku 5.5 超过 100K 按 5 倍计费；OpenAI 超过 272K 按 2 倍 / 1.5 倍计费）
        if context_length > self.cliffs.get(model, float("inf")):
            return self.models["long_context"]
        
        return model
```

### 级联模式（Cascade Pattern）

**核心逻辑**：永远不要用 70B 的模型去干 1B 模型就能胜任的活。使用“路由器（Router）”对置信度进行评分。

```python
class ModelCascade:
    """“效率优先”模式。"""
    
    async def generate_optimized(self, query: str):
        # 1. 初筛检查（小语言模型 SLM / 分类器）
        if is_simple_intent(query):
            return await gpt_6_luna.generate(query)
            
        # 2. 主体生成（高性价比模型）
        response = await claude_sonnet_5_5.generate(query)
        
        # 3. 校验 / 升级兜底
        if needs_verification(response):
            return await claude_opus_5_5.generate(
                f"Verify this: {response}", effort="high"
            )
            
        return response
```

**架构师进阶技巧：** 实现“语义降级（Semantic Fallback）”——在出错时不要只是原地重试同一个模型，而是立即切换至更大的模型或另一家服务商（OpenAI -> Anthropic），从而规避相关性故障（Correlated Failures）。

---

## 面试问题

### Q：在生产级应用中，如何在 OpenAI、Anthropic 和 Google 模型之间做选型？

**高分回答：**

“我的选型取决于具体的业务需求：

**对于大多数生产负载**，我会先从 $2 / $10 档位的 Claude Sonnet 5.5 或 GPT-6.1 Sol 起步，并在实际线上部署所使用的推理强度（effort）配置下，使用 $1 / $5 档位的 GPT-6.1 Terra 与它们进行对比测试。对于智能体编程（Agentic Coding），我会测试 $4 / $20 的 Claude Opus 5.5，这也是 Anthropic 目前推荐的默认选项。只有当我的 Eval 显示某项任务确实需要能力天花板时，我才会将流量路由至 Claude Fable 5.1 或 GPT-6 Astra（$10 / $50）。

**对于长上下文（Long-Context）应用**，计费方式与上下文窗口大小同样重要。Claude Sonnet、Opus 和 Fable 在 1M Token 以内均采用统一费率，但 Claude Haiku 5.5 在 Prompt 超过 100K Token 后，会对整个请求按 5 倍费率计费；OpenAI 会在超过 272K 后对整个请求重新定价；xAI 则在 200K 处触发调价。不过这种价格阶跃在一些低价模型上影响没那么大：GPT-6 Luna 即便按其长上下文费率（$0.20 / $0.75）计费，仍然比越过阶跃后的 Haiku 5.5（$0.50 / $2.50）以及 Gemini 3.8 Flash 的首发优惠价 $0.75 / $3.75 更便宜，而且 Flash 将于 2027 年 1 月 1 日翻倍涨价。在真正信任其中任何一款模型之前，我都会先用自己的文档测试其在深层上下文中的召回率（Recall at Depth）。

**对于成本敏感的高并发场景**，我会选择 GPT-6 Luna、Claude Haiku 5.5（$0.10 / $0.50，其中 Haiku 仅用于短 Prompt）或 Gemini 3.8 Flash，并且按单次任务成本而非单纯按 Token 单价来进行横向比较。

**我的实战方法：**
1. 先用中端模型搭建原型，验证业务场景可行性
2. 在**我自己的特定任务**上、以实际线上发布的推理强度（effort）水平进行评测
3. 构建带有跨厂商降级回退（Fallback）机制的抽象层，以便随时轻松切换模型
4. 通过将简单请求路由到更便宜的模型来优化成本
5. 按 `(模型, 平台)` 二元组追踪模型的下线（Retirement）日期

我从不单纯依赖基准测试（Benchmark）分数。厂商公布的主打成绩反映的是其最佳评测框架（Harness）与推理强度设置下的表现；而在排行榜上名次略低的模型，在我的业务领域中反而可能表现卓越。”

### Q：什么情况下应该选择私有化部署（Self-Host），什么情况下应该使用 API 服务商？

**高分回答：**

“这本质上是控制权与运维负担之间的权衡。

**在以下情况使用 API：**
- 流量无法让 GPU 节点全天候保持高负载运转（一台 8x H100 节点每月费用约为 $17K-23K；对比 GPT-6 Luna 的价格，每月需要数千万次请求才能实现收支平衡）
- 需要第一时间用上最新发布的模型
- 团队缺乏 GPU 基础设施专业经验
- 负载波动剧烈，难以进行容量规划
- 上线速度（Time-to-Market）至关重要

**在以下情况选择私有化部署：**
- 出于合规要求数据不能离开自有基础设施，且没有任何零数据保留（ZDR）或数据驻留（Residency）方案符合要求
- 持续稳定的高并发流量足以跑满节点，且按路由后的实际 API 账单（而非前沿模型标价）测算具备成本优势
- 需要 P99 延迟低于 100ms
- 需要定制模型权重或进行微调（OpenAI 将于 2027 年 1 月 6 日起停止向现有客户开放新的微调任务）
- 需要对模型行为和版本拥有完全控制权，杜绝静默替换或强制下线

**首先核查开源协议（License）：** 采用 MIT 和 Apache 2.0 协议的选项（GLM-5.3-Flash、MiMo-V2.6、DeepSeek V4.1-Flash、Beam 1.0、Hy4 preview）在授权上最干净；Mistral Large 4 若用于任何模型即服务（MaaS）业务都需要单独的商业许可；而 Muse Spark Open、Step 5 Preview、Kimi K3 与 K3.1 Pro、MiniMax-M3.1-Flash、GLM-5.3、Qwen 社区许可协议以及 Mistral Medium 3.5 则带有其他商业限制门槛。

**混合架构往往效果最佳：**
- 高并发、可预测的工作负载采用私有化部署
- 突发流量峰值与特定专用模型使用 API
- 当私有化部署发生故障时，使用 API 作为降级回退

私有化部署的隐性成本包括：GPU 采购、工程时间投入、模型更新以及监控运维。预算中要将 1-2 名专职基础设施工程师考虑在内。”

### Q：如今模型版本每周都在发布更新，如何在不破坏生产环境稳定性的前提下让模型选型保持最新？

**高分回答：**

“Anthropic 在发布 Sonnet 5 仅三个月后就用 Sonnet 5.5 将其替代，OpenAI 在推出 GPT-6 Sol 一周后便发布了 GPT-6.1 Sol，而 10 月份在不到三周的时间内又新增了 Haiku 5.5、GPT-6.1 Terra 以及正式版（GA）Gemini 4 Argon。我将模型升级视为一条常态化流水线，而不是一次性项目：

1. **锁定精确的模型 ID，然后核验实际提供服务的模型。** 仅靠锁定版本号是必要但不充分的：DeepSeek 会将已下线的 `deepseek-v4-flash` 名称路由至 V4.1-Flash；xAI 已下线的 Grok 标识符会按 grok-4.3 的费率计费；Google 自 10 月 8 日起已使用 3.8 Flash 响应 `gemini-3.7-flash` 请求，并将从 12 月 1 日起把已弃用的 `gemini-2.5-pro` 路由至 3.8 Flash；甚至 Azure Foundry 也会在 2027 年 1 月 14 日将带有日期后缀的 gpt-4o 2024-05-13 自动升级为 gpt-5.1。我会记录每次响应中返回的模型标识，并在其发生变化时立即告警。
2. **比对 API 契约差异，而不仅仅是输出质量。** Opus 5.5 将默认推理强度（effort）从 high 改为了 medium；Sonnet 5.5 会拒绝 `thinking: disabled`；Opus 5.5、Sonnet 5.5 以及 Fable/Mythos 5.1 均拒绝强制指定的 `tool_choice`，而 Haiku 5.5 虽然接受该参数但会在该轮跳过思考（thinking）；Haiku 5.5 拒绝 assistant 预填充（prefill），在超过 100K Token 后按 5 倍计费，并且对一张 2000x1500 的图像所计收的视觉 Token 约为 Haiku 4.5 的 2.5 倍；Anthropic 的新版主版本 SDK 默认发送 API 版本 `2026-10-21`，该版本会在所有模型上拒绝采样参数；GPT-6 Astra 则移除了 temperature 和 logprobs。上述每一项变更都会导致代码报错或延迟偏移，而基准测试中却不会显现出任何质量退化。
3. **用生产级推理强度下的自有 Eval 套件为每一次变更设立准入门槛**，包括模型 ID 不变但由服务商侧静默发布的修复。OpenAI 在 9 月 25 日修复了 GPT-6 Sol 的图像理解能力，并未启用新模型名称，而是通知客户重新运行图像相关的 Eval。
4. **先做影子流量测试（Shadow），再进行灰度发布（Canary）**，全面对比单次任务成本、延迟、拒答率（部分 Anthropic 的拒答响应现在也会计费）以及升级率（Escalation Rate），而不仅仅看质量评分。
5. **维护一份按 `(模型, 平台)` 记录的下线日期台账**，并在到期前 90 天、60 天和 30 天触发告警。官方声明的提前通知期从 60 天（Anthropic）和 6 个月（OpenAI GA 版本）到预览版的 2 周不等，而实际周期可能更短：OpenAI GA 版 GPT-4o 和 GPT-4.1 快照的实际通知期约为 3 个月，而 `gpt-5.4-cyber` 仅有 20 天。

这样做的代价只是一笔规模很小的常驻评测与迁移预算。而另一种选择，就是在生产事故中被动发现这些变更。”

---

## 参考资料

- OpenAI API：https://developers.openai.com/api/docs
- Anthropic API：https://platform.claude.com/docs
- Anthropic 模型概览：https://platform.claude.com/docs/en/models/overview
- Google AI：https://ai.google.dev/
- Artificial Analysis：https://artificialanalysis.ai/
- Arena（原 LMArena）：https://arena.ai/
- Terminal-Bench 4.0 排行榜：https://www.tbench.ai/leaderboard/terminal-bench/4.0

---

*上一篇：[定价与成本](03-pricing-and-costs.md) | 下一篇：[微调指南](../03-training-and-adaptation/02-fine-tuning-strategies.md)*
