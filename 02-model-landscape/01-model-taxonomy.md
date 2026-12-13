# 模型分类体系

本章提供截至 **2026 年 11 月 6 日**的模型格局全面指南，涵盖面向生产系统的模型家族、能力特征与选型标准。

> **最后核验日期：2026 年 11 月 6 日。** 模型格局演进极为迅速，请务必与各提供商的定价页面及发布说明交叉核对。
>
> **2026 年 11 月头条（10 月 1 日至 11 月 2 日）：** 10 月填补了 9 月留下的空缺，而新增风险大多集中在计费规则而非基准测试（Benchmark）上。**Anthropic** 发布了 **Claude Haiku 5.5**（10 月 7 日，`claude-haiku-5-5`），定价为每百万 Token $0.10/$0.50，与 GPT-6 Luna 的挂牌价持平；但任何 Prompt 超过 100,000 Token 的请求，其**所有** Token（包括缓存读取）均按 5 倍计费：这是对“Claude 4.6 及后续模型在 1M 上下文内采用统一费率”的首次破例。Anthropic 还将 **Sonnet 5.5 缓存读取价格下调至 $0.10**（0.05 倍），将 **Opus 5.5 快速模式（Fast Mode）** 移出研究预览（10 月 15 日；Opus 4.8 快速模式于 11 月 30 日下线），推出了作为第六大平台的 **Google Cloud 上的 Claude 模型（Anthropic 托管版）**，并发布了 **API 版本 `2026-10-21`**——在该版本下，对任何模型传入任意值的 `temperature`、`top_p` 和 `top_k` 都会返回 400 错误；新版各语言 SDK 主版本已默认发送该版本标头。**OpenAI** 发布了 **GPT-6.1 Terra**（10 月 26 日，$1/$5），重新带回了 Luna/Terra/Sol 三级路由体系；同时推出了受信任访问的 **GPT-6 Rosalind**（10 月 30 日，$15/$75）、**12 小时 Prompt 缓存**（10 月 20 日，写入按输入的 2.5 倍计费）以及 **Decisions API**（10 月 22 日 GA）。OpenAI 还提前约三个月发出通知：剩余的 GPT-4o、GPT-4o-mini、GPT-4.1 与 GPT-4.1-mini 快照及其微调版本将于 2027 年 1 月 14 日关停。**Google** 将 **Gemini 4 Argon** 推进至 GA（10 月 13 日，`gemini-4-argon`），11 月 30 日前定价 $2/$10，12 月 1 日起调整为 $4/$20，仅支持隐式缓存（Implicit Caching）；宣布面向部分 Fairwind 网络防御者推出 **Gemini 4 Carbon**（10 月 28 日），无公开模型 ID；并将 `gemini-3.7-flash` 重路由至 3.8 Flash、将 `gemini-3.5-flash` 重路由至 3.6 Flash（10 月 8 日，记录于其更新日志中），导致固定不变的模型字符串虽然仍能调用，但底层对应的实际模型已经更换。**Meta** 发布了 **Muse Wonder**（10 月 12 日，`muse-wonder-1.0`），这是 Meta Model API 上的闭源旗舰模型，定价与 Opus 5.5 挂牌价相同（每百万 Token $4/$20）；能力更强的 Muse Wonder Full 仅通过 Muse Code 订阅提供，不开放 API。目前仍未推出 Grok 5。开源权重模型迎来了新的许可门槛：**Mistral Large 4**（权重于 10 月 29 日发布）要求任何规模的模型即服务（Model-as-a-Service，MaaS）业务均需单独获取商业授权，而 **Meta Muse Spark Open**（10 月 15 日）则对年收入超过 2000 万美元的 MaaS 业务设置授权限制；此外，阶跃星辰（StepFun）的 Step 5 Preview 权重（约 10 月 15 日）、MiniMax-M3.1-Flash（10 月 23 日）以及 DeepSeek V4.1-Flash-1017（10 月 17 日，MIT 协议）也陆续发布。基准测试再次重置：**Artificial Analysis Intelligence Index v5.0**（10 月 27 日）与 v4.x 不具有可比性，榜单中 Gemini 4 Carbon（59 分，未公开发布）和 Claude Opus 5.5（58 分）位居前列，表现最好的开源权重模型约为 32 分。在 tbench.ai 的 Terminal-Bench 4.0 排行榜（10 月 6 日新增条目）上，Opus 5.5（64.85%）与 Sonnet 5.5（61.82%）现已超越并列 58.18% 的 GPT-6 Astra 与 GPT-6.1 Sol。OpenAI 原定于 10 月 23 日的旧版模型关停已如期执行，而 Claude Sonnet 4.5 仍将于 11 月 30 日在 Claude API 退役（Bedrock 将其保留至 2027 年 4 月 8 日）。
>
> **更新（11 月 2 日至 6 日）：** 11 月 2 日，Google 在 Gemini API 上弃用了 `gemini-2.5-pro` 和 `gemini-2.5-flash`，推翻了 9 月“不弃用”的表态；按计划自 12 月 1 日起，它们将分别路由至 `gemini-3.8-flash` 和 `gemini-3.5-flash-lite` 并按目标模型费率计费。同日 Anthropic 发布了消息线程（Message Threads）测试版，并于 11 月 3 日将其文本水印扩展至 Claude Mythos 5、Opus 4.7 和 Sonnet 4.6。11 月 5 日，OpenAI 推出 **GPT-6-Cyber**（$20/$100，需通过 Daybreak Red 准入外加单独的模型审批与 IP 白名单），此前一天刚刚以 GPT Image 2.5 的价格发布了 `gpt-image-2.6-sunburst` 和 `-flare`。月之暗面（Moonshot）于 11 月 4 日以带有 MaaS 条款的自定义协议发布了 **Kimi K3.1 Pro** 权重；腾讯同日发布了完整版 Hy4 并承诺开放权重，但尚未公布日期与协议；Ricursive 采用 Apache 2.0 协议的 Ripple-65B Preview 也已上线，目前尚无独立评测分数。Artificial Analysis 于 11 月 3 日发布了 **Intelligence Index v5.0.1**：Gemini 4 Carbon 60 分、Claude Opus 5.5 59 分、GPT-6 Astra 57 分、GPT-6.1 Sol 55 分；DeepSeek V4.1 Flash 1017（33 分）之所以独自领跑 AA 的开源权重榜，仅仅是因为尽管 K3.1 Pro（46 分）已发布权重，AA 仍将其标记为专有闭源模型。OpenAI 定价页现已明确 GPT-5.6 Sol 的促销价格截至 11 月 30 日，阿里巴巴尚未发布 Qwen4。
>
> **OpenAI 更新（11 月 17 日至 12 月 11 日，核验于 2026 年 12 月 13 日）：** OpenAI 在两次密集发布中仅更新了 GPT-6 梯队的顶部两档。11 月 17 日，**GPT-6.2 Astra**（`gpt-6.2-astra`）将 Astra 旗舰费率从 $10/$50 下调 20% 至**每百万 Token $8.00 / $40.00**（缓存输入 $0.40，即 0.05 倍，低于 GPT-6 Astra 的 0.1 倍），同步发布的 **GPT-6.2 Sol**（`gpt-6.2-sol`）则维持 **$2.00 / $10.00** 不变（缓存输入 $0.10）。仅隔 24 天，12 月 11 日发布的 **GPT-6.3 Astra**（`gpt-6.3-astra`）以相同的 $8.00 / $40.00 价格接替 6.2 Astra，新增了原生音频与视频 Token 摄取能力以及 **Persistent Mode（持久模式）**（在 Codex 与 Responses API 中开启 Beta 测试）——该模式以单任务最长可达 24 小时的截止时间（Deadline）驱动自主执行，取代了固定的推理强度（Effort）旋钮。在 Artificial Analysis Intelligence Index v5.0.2 榜单上，GPT-6.3 Astra 在 `max` 强度下取得 64 分（持久推理配置下为 63 分），而 GPT-6.2 Sol 取得 57 分——以仅为 6.3 Astra 四分之一的输入价格追平了 9 月初代 GPT-6 Astra 的得分。OpenAI 对四个层级的版本号采取非对称演进：当前现役主力矩阵为 `gpt-6.3-astra`、`gpt-6.2-sol`、`gpt-6.1-terra`（$1/$5）与 `gpt-6-luna`（$0.10/$0.50）；官方并未发布 `gpt-6.1-luna`、`gpt-6.2-terra`、`gpt-6.2-luna`，也没有推出 `gpt-6.3` 版本的 Sol、Terra 或 Luna。

## 目录

- [模型分类](#model-categories)
- [前沿模型（2026 年 11 月）](#frontier-models-november-2026)
- [推理模型](#reasoning--math)
- [开源模型](#open-source-models)
- [专用模型](#specialized-models)
- [Embedding 模型](#embedding-models)
- [模型选型框架与语义路由](#model-selection-framework)
- [主权 AI 与数据驻留](#sovereign-ai-and-data-residency)
- [能力对比](#capability-comparison)
- [面试问题](#interview-questions)
- [发布历史（2026 年）](#release-history-2026)
- [参考资料](#references)

---

## 模型分类 <a id="model-categories"></a>

### 按能力层级划分（2026 年 11 月）

| 层级 | 特征 | 代表模型 | 适用场景 |
|------|-----------------|----------|----------|
| **前沿级（Frontier）** | 最高能力上限；$4/$20 至 $10/$50，或受限准入 | GPT-6.3 Astra（$8/$40）、Claude Fable 5.1（$10/$50）、Claude Opus 5.5（$4/$20）、Gemini 4 Argon（12 月 1 日起 $4/$20）、Meta Muse Wonder（$4/$20）；受限准入：Gemini 4 Carbon、GPT-6 Rosalind、GPT-6-Cyber、Claude Mythos 5.1；仅限订阅：Muse Wonder Full | 最难的推理、长程智能体（Long-Horizon Agents）、追求能力上限的编程任务 |
| **主力级（Workhorse，输入 $1 至 $2）** | 以中档价格提供接近前沿的智能体质量 | Claude Sonnet 5.5、GPT-6.2 Sol、GPT-6.1 Sol、GPT-6 Sol（$2/$10）、GPT-6.1 Terra（$1/$5）、Grok 4.7（$2/$6）、Muse Spark 1.3（$1.25/$4.25） | 生产级智能体、大规模编程、默认路由层级 |
| **快速/高性价比级（Fast/Efficient）** | 单 Token 成本最低、高吞吐 | GPT-6 Luna、Claude Haiku 5.5（100K Token 以下 Prompt）、Gemini 3.8 Flash、DeepSeek V4.1-Flash | 分类、信息抽取、路由、高并发流式处理 |
| **上一代模型（仍在服役）** | 特性已被充分摸清，通常在数周内被新代取代 | GPT-6.2 Astra、GPT-6 Astra、Claude Opus 5 / Sonnet 5 / Fable 5、Claude Haiku 4.5、GPT-5.6 Sol / Terra / Luna、Claude Opus 4.8、Gemini 3.6 Flash | 看重稳定、已完成充分 Eval 的工作负载 |
| **轻量/边缘级（Small/Edge）** | 私有化部署、边缘端、单卡 GPU | Gemma 4（12B、E4B）、Qwen3.8-27B、IBM Granite 4.2、Muse Glimmer 30B | 本地隐私保护、端侧运行、单 GPU 推理服务 |
| **重度推理级（Reasoning-Heavy）** | 在高推理工作量（Effort）下进行深度内部推理 | GPT-6.3 Astra（max 或 Persistent Mode）、Claude Fable 5.1、高 Effort 下的 Claude Opus 5.5、DeepSeek V4.1-Flash（Effort 1-100） | 数学、代码调试、多步逻辑推演 |

在 Anthropic 这边，快速层级如今需要留意两档价格：Claude Haiku 5.5 在 100,000 Token 以下的 Prompt 匹配 GPT-6 Luna 的 $0.10/$0.50 定价，超过该阈值则整次请求全部按 5 倍计费，因此实际归属哪个成本层级完全取决于 Prompt 长度。

### 按推理模式划分（2026 年 11 月）

| 模式 | 能力特征 | 代表模型 | 适用场景 |
|------|------------|--------|----------|
| **极简推理（Minimal reasoning）** | 模型所允许的最快执行路径 | `none` 模式下的 GPT-6.1 Terra、`low` 模式下的 GPT-6.1 Sol、最低 Effort 下的 GPT-6 Luna、`low` 模式下的 Gemini 3.8 Flash、`low` 模式下的 Claude Haiku 5.5、`between_tools` 模式下的 Claude Sonnet 5.5 | 对话、简单信息抽取 |
| **常驻推理（Always-on reasoning）** | 无法关闭思考过程 | Claude Opus 5.5 与 Fable 5.1（自适应思考始终开启）、GPT-6 Astra（无 `none` 档位；可选 `low` 至 `max`） | 数学、代码调试、任务规划 |
| **旋钮调控（Dial-controlled）** | 按单次请求调节推理工作量（Effort）或思考等级 | GPT-6.1 Terra（`none` 至 `max`，默认 `medium`）、GPT-6.1 Sol（`low` 至 `max`，默认 `medium`）、Claude Opus 5.5 与 Haiku 5.5（默认 `medium`）、Gemini 3.8 Flash（`thinking_level`）、DeepSeek V4.1-Flash（1-100） | 复杂度动态变化的任务 |

**Anthropic 正在取消推理关闭开关。** Sonnet 5.5 收到 `thinking: {type: "disabled"}` 会返回 400，Opus 5.5 无法禁用思考，而 Haiku 5.5 会拒绝 `budget_tokens`。OpenAI 则出现分化：Astra 没有 `none` 档位，但 GPT-6.1 Terra 保留了该档位。采样旋钮也几乎在各家全面退场：在 Claude API 版本 `2026-10-21`（10 月 21 日）下，`temperature`、`top_p` 和 `top_k` 无论传入什么值（哪怕是默认值）在所有模型上都会返回 400（早期版本仅在 Claude 4.7 及后续模型上拒绝非默认值）；而八大新版 SDK 与 CLI 主版本（Python 2.0.0、TypeScript 1.0.0、Go 2.0.0、Java 3.0.0、C# 13.0.0、PHP 1.0.0、Ruby 2.0.0 以及 `ant` CLI 2.0.0，现全部从 MIT 改为 Apache 2.0 协议）默认发送该 API 版本，因此一次常规的 SDK 升级就可能让老模型上的采样代码在任何语言环境下直接报错。Astra 同样不接受 `temperature`、`top_p` 或 logprobs，Google 也已于 7 月 21 日在 Gemini API 中弃用这些参数。如今 Effort 成为核心控制面，且默认值会随版本变动（Opus 5 默认为 `high`，Opus 5.5 改为 `medium`），因此在每条路由上都应显式指定 Effort。

---

## 前沿模型（2026 年 11 月） <a id="frontier-models-november-2026"></a>

### Claude Opus 5.5 (Anthropic) - 2026 年 9 月

| 属性 | 参数值 |
|-----------|-------|
| 模型 ID | `claude-opus-5-5`（Bedrock：`anthropic.claude-opus-5-5`） |
| 上下文窗口 | 1M Token；最大输出 128K（Batch 模式带 beta 标头可达 300K） |
| 输入 / 输出成本 | 每百万 Token $4.00 / $20.00（Opus 5 为 $5 / $25） |
| 缓存 / Batch | 缓存写入 $5.00（5 分钟）或 $8.00（1 小时）；缓存读取 $0.20（输入的 0.05 倍）；Batch $2 / $10；最小可缓存 Prompt 为 512 Token |
| 快速模式（Fast mode） | 每百万 Token $8 / $40，自 10 月 15 日起结束研究预览；支持 Claude API、Google Cloud 上的 Claude 模型（Anthropic 托管版）及 Foundry 的 Azure 托管部署；不支持 Batch。较 Opus 5 和 Opus 4.8 的 $10 / $50 有所下调 |
| 思考模式（Thinking） | 自适应思考（Adaptive Thinking）始终开启（无法禁用）；默认 Effort 为 `medium`（Opus 5 默认为 `high`） |
| 可用平台 | Claude API、Amazon Bedrock、Google Cloud（Google 托管或 Anthropic 托管）、Microsoft Foundry、Claude Platform on AWS；支持零数据保留（Zero Data Retention，ZDR） |
| 基准测试 | Anthropic 报告：Terminal-Bench 4.0 在 xhigh 下达 66.4%（标准误 ±2.6），对比 Fable 5.1 的 55.8%（Anthropic 自测）与 GPT-6 Astra 的 57.9%（OpenAI 公布数据，high Effort）；OSWorld 2.1 部分得分 81.8%；GDPval-AA v2.1 1846 Elo；带工具 HLE 67.7%。独立评测：Terminal-Bench 4.0 排行榜 max 档位 64.85% 排名第一（tbench.ai，10 月 6 日新增条目）；Artificial Analysis Intelligence Index v5.0.1 59 分（max；v5.0 含回退机制为 58 分），仅次于开发者无法调用的 Gemini 4 Carbon（60 分） |
| 发布日期 | 2026 年 9 月 22 日（知识截止 2026 年 6 月；最早不早于 2027 年 9 月 22 日退役） |

**核心定位：** Opus 系列的第二次降价（此前 Opus 4.5 已从 $15/$75 下调），也是 Anthropic 官方文档目前建议绝大多数工作负载优先选用的起点模型。Fable 5.1 仅保留给极高难度的推理、长程智能体任务，或者在你的 Eval 中提高 Opus 5.5 的 Effort 后仍不达标的场景。一个更便宜的模型在 Anthropic 自家大多数智能体基准测试上反超更贵的 Fable 5.1，彻底颠覆了传统的“为能力上限付更高溢价”的路由逻辑。Anthropic 声称在典型工作负载下其成本比 Opus 5 低约 40%（厂商自报数据）。

**从 Opus 5 迁移的陷阱：** 默认 Effort 从 `high` 降至 `medium`，若不显式锁定参数，直接升级将同时改变延迟与输出质量；强制 `tool_choice`（`any` 或 `tool`）会返回 400 错误；思维块（Thinking Blocks）与生成它的模型及会话强绑定；并且在 Claude API 和 Google Cloud 上进行计算机操控（Computer Use）仅接受 `computer_toolset_20260801`。Opus 5.5 在网络安全分类器之外新增了生物学安全分类器。在 Anthropic 的评测过程中，每当安全护栏触发拦截，网络安全任务会交给 Opus 4.8 完成，而生物学与前沿 LLM 研发任务则交给 Opus 5 完成——因此其宣称的头条高分属于一套多模型路由系统的整体成绩，而非单一权重本身的表现。

### Claude Sonnet 5.5 (Anthropic) - 2026 年 9 月

| 属性 | 参数值 |
|-----------|-------|
| 模型 ID | `claude-sonnet-5-5` |
| 上下文窗口 | 1M Token；最大输出 128K |
| 输入 / 输出成本 | 每百万 Token $2.00 / $10.00（与 Sonnet 5 持平） |
| 缓存 / Batch | 缓存写入 $2.50（5 分钟）或 $4.00（1 小时）；缓存读取 $0.10（0.05 倍，10 月 7 日从 $0.20 下调）；Batch $1 / $5 |
| 思考模式（Thinking） | 默认开启自适应思考；最低档位为 `between_tools`（仅在 `high` 及以下 Effort 时接受），`thinking: {type: "disabled"}` 返回 400。API 默认 Effort 为 `high`，Claude Code 与 Claude 应用中默认为 `medium` |
| 可用平台 | Claude API、Bedrock、Google Cloud、Foundry、Claude Platform on AWS；支持零数据保留（ZDR） |
| 基准测试 | Anthropic 报告（括号内为 Opus 5.5 成绩）：Terminal-Bench 4.0 70.6%（66.4%）、CursorBench 4.0 55.5%（57.8%）、GDPval-AA v2.1 1844（1846）、OSWorld 2.1 部分得分 80.1%（81.8%）、带工具 HLE 64.5%（67.7%）、FrontierCode 1.1 max Effort 46.2%（54.4%）；Anthropic 指出 Sonnet 5.5 在该项测试上 max 档位的得分低于 xhigh。独立评测：Terminal-Bench 4.0 排行榜 max 档位 61.82%，仅次于 Opus 5.5 位居第二（tbench.ai，10 月 6 日新增条目）；AA Intelligence Index v5.0 54 分（max，含回退），xhigh 为 50 分 |
| 发布日期 | 2026 年 9 月 28 日（知识截止 2026 年 6 月；最早不早于 2027 年 9 月 28 日退役） |

**核心定位：** 一款 $2/$10 价位的模型，在 Anthropic 自报的大多数智能体 Eval 上与旗舰仅有几分之差（在 FrontierCode 1.1 上落后约 8 个百分点），这让大多数智能体流量不再有理由发往 Opus。但独立评测呈现的差距并不像这样扁平：AA v5.0 上它在 max Effort 下落后 Opus 5.5 4 分，而在更低 Effort 下差距进一步拉大（high 档位为 41 分对比 52 分），因此实际部署时配置的 Effort 档位比挂牌单价更为关键。不同测试方跑出的名次也有反转：Anthropic 自家的 Terminal-Bench 4.0 运行结果将 Sonnet 5.5 排在 Opus 5.5 之前（70.6% 对比 66.4%），而 tbench.ai 排行榜则将其排在之后（61.82% 对比 64.85%）。Anthropic 宣称其输出速度比 Sonnet 5 快 30% 以上，单任务成本最多降低 30%（厂商自报），且 10 月 7 日将缓存读取降至 0.05 倍后，长程智能体循环的成本进一步下降。另外，Anthropic 的 Sonnet 5.5 对比表将 Sonnet 5 的 Terminal-Bench 4.0 成绩列为 10.3%，而 Opus 5.5 的表格中 Opus 5 为 52.3%；请将 Sonnet 5 的这一数字视为异常值，勿作为基线使用。

**与 Sonnet 5 相比的破坏性变更：** 禁用思考会返回 400（需改传 `between_tools`）；强制工具调用会返回 400；思维块与模型、会话以及生成账号绑定（传入来自未关联账号的思维块会被丢弃并记录为 `organization_binding_mismatch`）；`computer_20251124` 在 Claude API 与 Google Cloud 上会被拒绝；且 `temperature`、`top_p` 和 `top_k` 会返回 400（旧版 API 拒绝非默认值，而在 `2026-10-21` 版本下任何值都会被拒）。Sonnet 5 在发布仅三个月后即成为旧版（Legacy）模型。

### Claude Fable 5.1 与 Mythos 5.1 (Anthropic) - 2026 年 9 月

| 属性 | 参数值 |
|-----------|-------|
| 模型 ID | `claude-fable-5-1`（GA；Bedrock：`anthropic.claude-fable-5-1`）；`claude-mythos-5-1`（通过“网络验证计划 Cyber Verification Program”有限开放，该计划已于 10 月 6 日吸收合并 Project Glasswing） |
| 两者关系 | 相同权重、不同安全护栏（Safeguards）；Mythos 5.1 为限制更少的版本 |
| 输入 / 输出成本 | 每百万 Token $10.00 / $50.00（与 Fable 5 持平） |
| 缓存 / Batch | 缓存写入 $12.50（5 分钟）或 $20.00（1 小时）；缓存读取 $0.25（输入的 0.025 倍，较 Fable 5 的 $1.00 大幅下调）；Batch $5 / $25 |
| 上下文窗口 | 标准计费下支持 1M Token；最大输出 128K |
| 思考模式（Thinking） | 自适应思考始终开启；默认 Effort 为 `high` |
| 数据留存处理 | 强制保留 30 天；不支持零数据保留（ZDR），除非 Anthropic 明确授权（符合企业前沿安全护栏 Enterprise Frontier Safeguards 资格的客户，在 EFS 正式就绪前可在 ZDR 下使用 Fable 5.1 与 Fable 5） |
| 溯源机制 | 全平台输出均嵌入 Anthropic 统计文本水印；通过 Files API 获取的生成媒体带有经过签名的 C2PA 内容凭证。自 11 月 3 日起，Claude Mythos 5、Opus 4.7 与 Sonnet 4.6 生成的文本也带有该水印，但在 Sonnet 4.6 上若使用非默认的 `temperature`、`top_p` 或 `top_k` 生成文本则可能不带水印，因此在依赖厂商标记履行披露义务前请务必检查模型与采样设置 |
| 基准测试 | Terminal-Bench 4.0：tbench.ai 排行榜 max 档位 57.88%，Anthropic 自测 55.8%。AA Intelligence Index v5.0：50 分（xhigh，含回退），max 档位 49 分，低于 Opus 5.5 的 58 分 |
| 发布日期 | 2026 年 9 月 1 日（知识截止 2026 年 6 月；最早不早于 2027 年 9 月 1 日退役） |

**核心变化：** 降低了在长程智能体循环中持续使用能力上限模型的成本。Anthropic 表示缓存读取降价 75% 使典型账单降低约 25%，高度智能体化任务的账单最高可降 45%，且其最新网络安全护栏的误报率比 Fable 5 早期版本减少约 60%（均为厂商自报）。Fable 5.1 现已允许用于发现漏洞，但仍禁止用于开发漏洞利用代码（Exploits）。Fable 5 仍保持可用。

**Mythos 5.1 准入机制：** 10 月 6 日 Anthropic 将网络验证计划（Cyber Verification Program）扩展为三个层级（防御 Defense、红队 Red Team、专项 Specialized），并将 Project Glasswing 并入其中，同时向所有层级开放 Mythos 5.1。使用该模型强制要求数据留存；已获得 Fable 5.1 或 Mythos 5.1 零保留权限的客户可沿用至 Enterprise Frontier Safeguards 正式上线。Anthropic 在 9 月还表示将通过生命科学验证计划（Life Sciences Verification Program，首批参与者已向美国政府登记注册）提供 Mythos 5.1。这一架构变化带来的设计影响是：限制更少的版本如今已演变为附带专属留存条款的分级验证产品，而不再只是少数合作伙伴名单。

**安全护栏回退（Safeguard fallback）现已成为正式 API 契约。** 在 Fable 5 上，触发分类器拦截会自动将请求交由 Opus 4.8 处理。而在 Fable 5.1 上，这一机制变得显式且可配置：

```mermaid
flowchart LR
    A["向 claude-fable-5-1 发起请求"] --> B{"安全护栏分类器"}
    B -->|"通过 (pass)"| C["Fable 5.1 响应"]
    B -->|"拒绝 (refusal)"| D["HTTP 200，stop_reason 为 refusal，stop_details 指明策略领域"]
    D -->|"fallbacks: default (beta)"| E["服务端在 Opus 4.8 或 Opus 5 上重试"]
    D -->|"SDK 中间件或自定义重试"| F["由你的路由器选择模型"]
```

自 9 月 24 日起，在 `bio`、`frontier_llm` 和 `reasoning_extraction` 这三个类别中，于任何输出生成之前触发的拒绝在所有平台上均会正常计费（其余类别保持免费）；流式输出中途触发的拒绝按输入加上已流式输出的 Token 计费；而回退抵扣额度（Fallback Credit）会退还切换模型产生的 Prompt 缓存成本。请在预算中计入拒绝请求损耗，并依据 `stop_reason` 而非 HTTP 状态码进行路由分发。

### Claude 5.5 / 5.1 迁移检查清单

| 变更项 | 适用范围 | 会破坏什么 | 替代方案 |
|---|---|---|---|
| 强制 `tool_choice`（`any` 或 `tool`）返回 400 | Fable 5.1、Mythos 5.1、Opus 5.5、Sonnet 5.5（Haiku 5.5 虽接受，但响应会直接以工具调用开头且不包含思维块） | 依赖强制工具调用的结构化信息抽取 | 改用 `auto` 配合严格模式工具调用（Strict Tool Use），或使用结构化输出（Structured Outputs） |
| 思维块与模型及会话绑定 | Fable 5.1、Opus 5.5、Sonnet 5.5、Haiku 5.5（Mythos 5.1 跳过前缀校验）；Sonnet 5.5 与 Haiku 5.5 还会绑定至生成账号 | 将历史记录回放给其他模型会静默丢弃推理过程（Haiku 5.5 会无报错丢弃来自 Opus 5、Opus 5.5、Sonnet 5.5、Fable 和 Mythos 的思维块）；对于 2026 年 8 月 31 日及之后创建的账号，修改思维块之前的任何内容都会返回 400 | 将对话历史视为只追加（Append-only），并通过同一生成账号进行回放；如需跳过前缀不一致报错，可传入 `thinking-binding-controls-2026-08-01` beta 标头并设置 `prefix_mismatch_behavior: "drop_block"` |
| 无法禁用思考模式 | Opus 5.5；Sonnet 5.5 的最低档位为 `between_tools` | 基于“关闭思考”假设制定的延迟预算 | 显式设置 Effort 并重新实测延迟 |
| 默认 Effort 变更 | Opus 5.5 默认为 `medium`（Opus 5 为 `high`） | 升级后质量与延迟在无感知下发生偏移 | 在每次请求中显式固定 Effort |
| 拒绝 `computer_20251124` | Claude API 和 Google Cloud 上的 Opus 5.5 与 Sonnet 5.5（Bedrock 仍接受） | 使用旧版工具的计算机操控智能体 | 迁移至 `computer_toolset_20260801` |
| 三类输出前拒绝开始计费 | 自 9 月 24 日起适用于所有平台 | 默认拒绝请求免费的成本模型 | 将 `stop_reason: "refusal"` 纳入成本监控项 |
| 采样参数传入任何值均返回 400；assistant 消息中的 `document` 块与 user 文本块上的 `citations` 返回 400 | API 版本 `2026-10-21` 下的所有模型，八大新版 SDK 与 CLI 主版本（Python 2.0.0、TypeScript 1.0.0、Go 2.0.0、Java 3.0.0、C# 13.0.0、PHP 1.0.0、Ruby 2.0.0、`ant` CLI 2.0.0）均默认发送该版本；在 Bedrock 上该版本仅适用于 Claude 4.7 及后续模型 | 在任何 Claude 模型上显式设置了 `temperature` 或 `top_p`（即使是默认值）的代码 | 移除相关参数，然后锁定 SDK 主版本与 API 版本，使版本升级成为受控的有意变更 |
| Haiku 4.5 迁移至 Haiku 5.5 | 快速层级迁移 | `budget_tokens`、采样参数及 assistant 预填（Prefill）均返回 400；相同文本产生的 Token 数增加约 30%，且前几轮的思维块现在会留在上下文中作为输入；高分辨率图像层级下，一张 2000x1500 图像约消耗 2.5 倍视觉 Token；超过 100K Token 的 Prompt 整次请求按 5 倍计费；思维块与账号绑定且校验前缀（Haiku 4.5 两者均不校验）；不支持 Priority Tier | 用结构化输出替代预填；用新模型重新统计文本与图像 Token 数；将长 Prompt 路由至其他模型；保持历史记录只追加；并与 Haiku 4.5 的任何 Priority Tier 承诺分开规划容量 |

另外还有两项较细微的变更容易让测试框架或智能体编排器（Harnesses）踩坑：工具调用之间的文本现在会放在 `thinking` 块中返回，且在默认的 `display: "omitted"` 下内容为空（`display: "updates"` beta 参数可返回这段文本）；同时，Anthropic 还上线了多项配套 beta 特性，包括按消息粒度的 Effort 与轮次作用域系统消息（9 月 1 日）、按需上下文压缩（`compact-2026-09-04`，9 月 14 日）以及会话中途内联工具定义而不破坏缓存（`inline-tools-2026-09-15`，9 月 22 日）。11 月 2 日，Anthropic 新增了**消息线程（Message Threads）**（beta，`message-threads-2026-08-12`）：由服务端存储对话历史、系统 Prompt 和工具定义，后续请求只需发送新消息。消息线程属于尽最大努力交付（Best-effort），在最后一次请求后 5 分钟过期，可能返回 404 `thread_not_found`，不符合 ZDR 资格，且不支持 Bedrock 或 Google 托管的 Vertex——因此请务必在本地保留完整的历史副本并在需要时重放；消息线程只是缓存，而非事实来源（System of Record）。

### Claude Haiku 5.5 (Anthropic) - 2026 年 10 月新品

| 属性 | 参数值 |
|-----------|-------|
| 模型 ID | `claude-haiku-5-5`（Bedrock：`anthropic.claude-haiku-5-5`） |
| 上下文窗口 | 1M Token；最大输出 128K |
| 价格（Prompt 不超过 100,000 Token） | 每百万 Token $0.10 / $0.50；缓存写入 $0.125（5 分钟）或 $0.20（1 小时）；缓存读取 $0.01；Batch $0.05 / $0.25 |
| 价格（Prompt 超过 100,000 Token） | 每百万 Token $0.50 / $2.50；缓存写入 $0.625 或 $1.00；缓存读取 $0.05；Batch $0.25 / $1.25。适用于**整次请求**，且 Prompt 长度计算包含缓存读取与缓存写入 |
| 思考模式（Thinking） | 自适应思考，Effort 可选 `low` 至 `max`，默认 `medium`；`budget_tokens` 返回 400。与 Opus 5.5 和 Sonnet 5.5 不同，它接受强制 `tool_choice`，但此时响应会直接以工具调用开头且不含思维块 |
| 破坏性变更（对比 Haiku 4.5） | `budget_tokens`、`temperature`、`top_p`、`top_k` 与 assistant 预填返回 400；新版分词器（Tokenizer）对相同文本多生成约 30% Token；高分辨率图像层级对 2000x1500 图像约消耗 2.5 倍视觉 Token；思维块与生成账号绑定且校验前缀；不支持 Priority Tier |
| 可用平台 | Claude API、Bedrock、Google Cloud、Microsoft Foundry、Claude Platform on AWS |
| 基准测试 | Anthropic 报告：Terminal-Bench 4.0 39.2%；OSWorld 2.1 离线子集 72.4%（部分得分）。独立评测：AA Intelligence Index v5.0 36 分（max） |
| 安全性 | 系统卡（System Card）显示：Gray Swan 提示词注入（Prompt Injection）攻击在 15 次尝试内的总体成功率为 7.1%，在 GUI 计算机操控场景下高达 24.4% |
| 发布日期 | 2026 年 10 月 7 日（最早不早于 2027 年 10 月 7 日退役） |

**核心定位：** Anthropic 以 GPT-6 Luna 的挂牌价提供的快速层级模型，其独立评测得分远高于 Luna（AA v5.0：36 分对比 28 分，均为 max Effort）。同时，它也是首个引入长上下文价格悬崖（Long-context Price Cliff）的 Claude 4.6 及后续模型，且陡峭程度比 OpenAI 更甚。在 GPT-6 Luna 上，跨过 272K 输入阈值仅使输入翻倍、输出乘以 1.5；而在 Haiku 5.5 上，一旦跨过 100K，所有类型的 Token 都会直接乘以 5。一次 99K Token Prompt 搭配 1K 输出的请求成本约 $0.0104；而同样输出的 101K Token Prompt 请求成本骤增至约 $0.053。由于缓存读取也计入长度阈值，一个 120K Token 的已缓存前缀仍会导致每次请求按高费率计费。

**三项架构设计影响：** 第一，基于 Prompt 长度的路由如今在 Anthropic 侧也成为重要的成本控制手段，不再只是 OpenAI 和 xAI 的专属课题：务必将 Haiku 5.5 的流量控制在 100K 以内，更长的 Prompt 应路由给 Sonnet 5.5（1M 内统一 $2/$10）或 GPT-6 Luna（长上下文 $0.20/$0.75）。第二，新版分词器改变了阈值红线：在 Haiku 4.5 上测量为 80K Token 的 Prompt，在 Haiku 5.5 上大约变成 104K，而且前几轮的思维块现在会保留在上下文中作为输入（Haiku 4.5 仅保留最后一轮），因此多轮对话会更快触及悬崖。在信任既有的 Prompt 体积监控面板前，必须使用新模型重新计量。第三，对于常用于浏览器或桌面自动化场景的模型而言，其提示词注入成功率偏高：约每四次 GUI 计算机操控攻击就有一次在 15 次尝试内得手，因此 Haiku 5.5 智能体必须部署在与大模型同等严格的隔离沙箱和人工审批门控（Human-approval Gates）之后。

### Claude Haiku 4.5 (Anthropic) - 2025 年 10 月，已被 Haiku 5.5 取代

截至 11 月 6 日，该模型在 Claude API 上仍处于 Active 状态，尚未发布弃用通知。其承诺的最早退役时间（“不早于 2026 年 10 月 15 日”）已过，按照 Anthropic 最少提前 60 天通知的惯例，它在 Claude API 上最早也要到 2027 年 1 月左右才会退役。消费级应用已率先迁移：10 月 29 日，Anthropic 将 Haiku 4.5 从 Free、Pro 和 Max 用户的 Claude 对话、Cowork 及 Design 模型选择器中移除，并将相应对话切换至 Haiku 5.5，而 Claude Code、Team 与 Enterprise 套餐以及 API 仍予以保留。Microsoft 的 Foundry 调度表仍将 `claude-haiku-4-5` 的下线日列为 2026 年 11 月 15 日（距今仅剩九天），尽管 Anthropic 表示 Foundry 遵循其自身的生命周期日期，但目前仍建议按 Foundry 的较早日期提前制定应急方案并向双方厂商确认。该模型定价 $1/$5、窗口 200K，在 100K Token 以下成本是 Haiku 5.5 的 10 倍；继续留用的唯一理由只剩行为兼容（assistant 预填、`budget_tokens`、旧版分词器）或合同约束（Priority Tier 承诺，Haiku 5.5 不支持），建议将这些视为迁移改造任务，而非继续支付 10 倍溢价的理由。

### Claude Opus 5 (Anthropic) - 2026 年 7 月，已被 Opus 5.5 取代

| 属性 | 参数值 |
|-----------|-------|
| 模型 ID | `claude-opus-5` |
| 上下文窗口 | 1M Token（默认与上限均为此值；最大输出 128K） |
| 输入 / 输出成本 | 每百万 Token $5.00 / $25.00（与 Opus 4.8 持平） |
| 快速模式（Fast mode） | 每百万 Token $10.00 / $50.00，速度提升约 2.5 倍 |
| 基准测试 | Anthropic 发布博文报告了当时称为 Frontier-Bench v0.1 的预发布基准（后定名为 Terminal-Bench 3.0，并于 8 月 28 日被 Terminal-Bench 4.0 取代；不同版本分数不可直接换算）：max Effort 下为 43.3%，对比 GPT-5.6 Sol 的 34.4%、Fable 5 的 33.7% 和 Opus 4.8 的 18.7%；在 CursorBench 3.2 上与 Fable 5 差距在 0.5% 以内，而单任务成本约减半（厂商自报）。此后数据：Terminal-Bench 4.0 排行榜 xhigh 档位 53.94%；SWE-Bench Pro v2（Scale，9 月 22 日）在已饱和的公开集上达 99.4%，在私有集上达 81.6%（222/272），为 Scale 公布的最高私有集得分 |
| 发布日期 | 2026 年 7 月 24 日（上线 Claude API、Claude Code、Claude Cowork；成为 Claude Max 新默认模型） |

**核心定位：** Opus 产品线在保持原价位下的代际升级版，专为长程智能体编程与计算机操控而设计。其测试版特性包括对话中途动态变更工具以及自动回退路由。双定价的快速模式延续了 Opus 4.8 开创的模式：同一模型，两种延迟档位。

**当前状态：** 已于 9 月 22 日被价格更低的 Opus 5.5 取代（$4/$20 对比 $5/$25）。目前仍作为旧版模型提供服务，也是 Fable 5.1 仅有的两个允许的安全护栏回退目标之一（另一个为 Opus 4.8）。

### Claude Sonnet 5 (Anthropic) - 2026 年 6 月，已被 Sonnet 5.5 取代

| 属性 | 参数值 |
|-----------|-------|
| 模型 ID | `claude-sonnet-5` |
| 上下文窗口 | 据第三方报道为 1M Token（发布博文未说明） |
| 输入 / 输出成本 | 每百万 Token $2.00 / $10.00（自 2026 年 8 月 10 日起永久生效） |
| 缓存 / Batch | 缓存写入每百万 Token $2.50（5 分钟）或 $4.00（1 小时）；缓存命中 $0.20；Batch API $1.00 / $5.00 |
| 定位 | 发布时最具智能体能力的 Sonnet：规划、浏览器与终端工具使用、以更低成本实现接近 Opus 4.8 的自主运行能力 |
| 安全态势 | 默认开启网络安全护栏；相比 Opus 级模型有意降低了网络安全攻击能力 |
| 发布日期 | 2026 年 6 月 30 日（同日成为消费端与开发者全线产品的默认模型） |

**核心定位：** 接替 Sonnet 4.6 成为默认主力生产模型。2026 年 8 月 10 日，Anthropic 将发布初期的 $2/$10 优惠价转为永久定价，并取消了原定 9 月 1 日涨回 $3/$15 的计划，使得 Sonnet 5 永久比其前代 Sonnet 4.6（仍为 $3/$15）更加便宜。

**当前状态：** 已于 9 月 28 日被同价位的 Sonnet 5.5 取代；目前仍作为旧版模型提供。此外，Anthropic 于 9 月 30 日正式弃用 Claude Sonnet 4.5（`claude-sonnet-4-5-20250929`），将于 2026 年 11 月 30 日在 Claude API 与 Foundry 上退役，并指定 `claude-sonnet-5-5` 作为替代模型。Bedrock 则遵循独立的时间表：它已于 10 月 8 日将 Sonnet 4.5 移入 Legacy 状态，2027 年 1 月 8 日起进入公开扩展访问期，2027 年 4 月 8 日正式终止生命周期（EOL）。

### Claude Fable 5 (Anthropic) - 2026 年 6 月，已被 Fable 5.1 取代

| 属性 | 参数值 |
|-----------|-------|
| 模型 ID | `claude-fable-5` |
| 上下文窗口 | 1M Token（采用 Opus 4.7 分词器；相同文本产生的 Token 数比 4.7 之前的模型多约 30%） |
| 最大输出 | 128K Token |
| 输入成本 | $10.00 / 百万 Token |
| 输出成本 | $50.00 / 百万 Token |
| 思考模式（Thinking） | 自适应思考，始终开启（无单独的扩展思考开关） |
| 多模态 | 文本 + 视觉（Anthropic 称其在视觉任务上达到当时最佳 SOTA 水平） |
| 基准测试 | Anthropic 称其在几乎所有测试基准上均达 SOTA 水平；在 Cognition 的 FrontierCode、Hebbia Finance Benchmark、ViBench 和 CursorBench 上均拿下前沿最高分。发布博文中未公布 SWE-bench、GPQA 等常规数值分数。 |
| 发布日期 | 2026 年 6 月 9 日（在 Claude API、Claude Platform on AWS、Amazon Bedrock、Vertex AI 与 Microsoft Foundry 全面 GA） |

**核心定位：** 一款面向大众全面开放的安全版 Mythos 级模型。在此之前，Mythos 系列（Mythos Preview 在 SWE-bench Verified 上达 93.9%）因军民两用网络安全风险，仅限约 11 家 Project Glasswing 合作伙伴使用。Fable 5 通过搭配保守的安全护栏，把这一能力层级带给了所有开发者。

**Opus 4.8 回退安全护栏：** 当 Fable 5 的分类器检测到请求属于三大敏感类别之一（进攻性网络技术、与生物武器相关的生物学和化学、或试图蒸馏模型）时，响应会被委派给 **Claude Opus 4.8** 生成并告知用户。Anthropic 表示该机制在不到 5% 的会话中触发，且有意调校得较为保守，因此部分无害请求也会被误拦。从架构视角看，这是**将模型层级路由作为安全控制手段**（而不仅仅是成本控制手段）的生产级范例。后来的 Fable 5.1 将其演进为前文所述的显式、可计费 API 契约。

**选型考量：** 每 Token 价格是 Opus 4.8 的两倍（$10/$50 对比 $5/$25）。Mythos 级流量带有强制 30 天数据留存要求（不用于训练；记录访问日志；绝大多数情况下 30 天后删除），这在合规审查中至关重要。在订阅套餐上，该模型于 6 月 9 日至 22 日期间免费包含，随后转为消耗使用额度（Usage Credits）。Fable 5 的缓存读取价格为每百万 Token $1.00，而 Fable 5.1 在保持挂牌价不变的情况下将其降至 $0.25，因此新业务几乎没有理由再基于 Fable 5 启动。

### Claude Mythos 5 (Anthropic) - 2026 年 6 月，已被 Mythos 5.1 取代

| 属性 | 参数值 |
|-----------|-------|
| 模型 ID | `claude-mythos-5` |
| 状态 | 发布时有限开放：面向 Project Glasswing 合作伙伴与特定生物学研究人员 |
| 关联关系 | 与 Fable 5 底层模型相同，仅在部分领域解除了安全护栏限制 |
| 定价 | 每百万 Token $10 / $50（不到 Mythos Preview 价格的一半） |
| 发布日期 | 2026 年 6 月 9 日 |

**核心意义：** 以相当或略强的能力以及大幅降低的价格接替了 Claude Mythos Preview。Fable/Mythos 的分叉正式确立了双轨发布模式：一轨是附带安全护栏的通用版本，另一轨是面向经过审查的防御人员的无限制版本。Mythos 5.1 延续了这一模式。

### Claude Opus 4.8 (Anthropic) - 2026 年 5 月（旧版）

| 属性 | 值 |
|-----------|-------|
| 上下文窗口 | 1M tokens（全窗口采用统一标准定价） |
| 输入成本 | $5.00 / 1M tokens（与 4.7 相同） |
| 输出成本 | $25.00 / 1M tokens（与 4.7 相同） |
| 缓存：5 分钟写入 | $6.25 / 1M tokens |
| 缓存：1 小时写入 | $10.00 / 1M tokens |
| 缓存：命中 / 刷新 | $0.50 / 1M tokens |
| Batch API | $2.50 / $12.50 每 1M（50% 折扣） |
| 快速模式（Fast mode） | 研究预览期 $10 / $50 每 1M（速度约快 2.5 倍；比 Opus 4.7 的快速模式 $30 / $150 便宜 3 倍）。于 10 月 30 日弃用，2026 年 11 月 30 日下线，此后传参 `speed: "fast"` 将返回错误 |
| 扩展思考（Extended Thinking） | 原生支持，自适应模式（Adaptive mode） |
| 多模态 | 文本 + 高分辨率视觉 |
| SWE-bench Verified | 88.6% |
| SWE-Bench Pro | 69.2%（高于 Opus 4.7 的 64.3%） |
| Terminal-Bench 2.1 | 74.6%（发布时 GPT-5.5 以 78.2% 领先） |
| GDPval-AA | 1890 Elo（高于 Opus 4.7 的 1753） |
| OSWorld-Verified | 82.3% |
| Online-Mind2Web | 84% |
| 发布时间 | 2026 年 5 月 28 日（在 Claude API、AWS Bedrock、Vertex AI 全面开放） |

**最适用于：** 在 Claude Code 中执行长周期自主编程任务、代码库级大规模迁移、需要并行子 Agent（subagents）的智能体工作流（agentic workflows），以及看重对齐度与诚实度提升的工作负载。它也是 Fable 5.1 允许的两个安全防护回退（safeguard fallback）目标之一（另一个是 Opus 5），Anthropic 在评测 Opus 5.5 时也会在安全防护介入后将网络安全任务路由至该模型，因此即便团队不直接调用它，它仍会留在生产链路中。

**相比 Opus 4.7 的关键特性：**
- **动态工作流（Dynamic Workflows）**（研究预览）：Claude 可自主规划任务，并在单个 Claude Code 会话中运行数百个并行子 Agent，验证其输出后汇总汇报，适合数十万行规模的代码库迁移。
- **任务中途系统消息（Mid-task system messages）**：Messages API 现已支持在对话中途插入系统消息，便于在不中断会话的情况下引导长周期 Agent 运行。
- **可选快速模式（Fast mode）**：速度约提升 2.5 倍，定价为 $10 / $50 每 1M，较 Opus 4.7 快速模式降低 3 倍（已于 2026 年 11 月 30 日下线；由 $8 / $40 的 Opus 5.5 快速模式替代）。
- **推理力度调节开关（Effort-control toggle）**：在 `claude.ai` 与 Cowork 中允许用户按轮次调节推理深度。
- **更高的 Claude Code 速率限制（Rate limits）**。

**注意事项：** 分词器（Tokenizer）沿用 Opus 4.7 引入的版本：根据 Anthropic 的 token 计数文档，处理相同文本时产生的 token 数比 4.7 之前的分词器多约 30%，具体增幅取决于内容类型（Opus 4.7 发布博文给出的范围是 1.0x 到 1.35x）。发布时，GPT-5.5 以 88.7% 占据 SWE-Bench Verified 榜首，并以 78.2% 领跑 Terminal-Bench 2.1。GPQA Diamond 较 Opus 4.7 小幅下滑 0.6 个百分点。由于 Anthropic 更换了分词器，相同文本的 token 用量与账单无法与 4.7 之前的模型直接对比。该系列未推出 Claude Sonnet 4.8，而是于 2026 年 6 月 30 日直接跨入 **Claude Sonnet 5**，取代 Sonnet 4.6 成为生产主力模型。对于新项目，Opus 5.5 更便宜（$4/$20）且能力更强。

> [!NOTE]
> **已于 2026 年 8 月 5 日退役：** `claude-opus-4-1-20250805` 已从 Claude API 中移除，标志着最后一档 $15/$75 每 1M 的 Opus 定价退出历史舞台。自此，所有第一方 Opus SKU 统一定价为 $5/$25（快速模式 $10/$50）；随后 Opus 5.5 将现役 Opus 定价进一步下调至 $4/$20。Amazon Bedrock 和 Google Cloud 各自设定了独立的时间表：在 Bedrock 上，Opus 4.1 于 2026 年 10 月 8 日转入加价的公开延长支持期（public extended access），并将于 2027 年 1 月 8 日终止生命周期（EOL）。写死该模型 ID 的代码在第一方 API 上会报错，但在合作云平台上仍可运行。

### Claude Opus 4.7 (Anthropic) - 2026 年 4 月（旧版）

| 属性 | 值 |
|-----------|-------|
| 上下文窗口 | 1M tokens |
| 最大输出 | 128K tokens |
| 输入成本 | $5.00 / 1M tokens（与 4.6 相同） |
| 输出成本 | $25.00 / 1M tokens（与 4.6 相同） |
| 扩展思考（Extended Thinking） | 原生支持，自适应模式 |
| 多模态 | 文本 + 高分辨率视觉 |
| SWE-bench Verified（自适应模式） | 87.6%（2026 年 5 月 13 日） |
| 发布时间 | 2026 年 4 月 16 日（在 API、Bedrock、Vertex、Microsoft Foundry 全面开放） |

**状态：** 仍作为旧版模型保留可用。发布初期曾驱动 Claude Code；自 2.1.280 版本起，Claude Code 的默认 Opus 模型已切换为 Opus 5.5。新任务建议优先使用 Opus 5.5：价格更低且能力更强。

### Claude Mythos Preview (Anthropic) - 已被 Mythos 5 和 5.1 取代

| 属性 | 值 |
|-----------|-------|
| 状态 | 受限研究预览版，仅面向 Project Glasswing 合作伙伴开放（约 11 家机构：AWS、Apple、Cisco、Google、Microsoft、NVIDIA、Palo Alto 等）；自 2026 年 6 月 9 日起弃用，下线日期另行通知 |
| 受限原因 | 军民/攻防两用网络安全能力（Dual-use cybersecurity capabilities） |
| SWE-bench Verified | 93.9%（2026 年 5 月 13 日；Fable 5 / Mythos 5 发布前的公开 SOTA） |
| 发布时间 | 2026 年 4 月 7 日（受限合作伙伴预览）；2026 年 6 月 9 日由 Claude Mythos 5 接替，价格不到前者的一半 |

**最适用于：** 仅作历史参考。其能力层级已于 2026 年 6 月 9 日以 Claude Fable 5 全面开放；新的受限安全类工作应通过 Cyber Verification Program（已于 10 月 6 日吸纳 Glasswing 项目）申请使用 Mythos 5.1。

### Claude Opus 4.6 (Anthropic) - 2026 年 2 月（旧版）

| 属性 | 值 |
|-----------|-------|
| 上下文窗口 | 1M tokens |
| 最大输出 | 128K tokens |
| 输入成本 | $5.00 / 1M tokens |
| 输出成本 | $25.00 / 1M tokens |
| 扩展思考（Extended Thinking） | 原生自适应思考（可配置 `budget_tokens`） |
| 多模态 | 文本 + 视觉 |
| 核心亮点 | Anthropic 发布时的旗舰模型；现为旧版 |
| 发布时间 | 2026 年 2 月 |

**状态：** 仍然可用。由于 Opus 5.5 更便宜（$4/$20 对比 $5/$25）且能力更强，已无任何成本理由继续停留在该版本。

### Claude Sonnet 4.6 (Anthropic) - 2026 年 2 月（旧版）

| 属性 | 值 |
|-----------|-------|
| 上下文窗口 | 1M tokens |
| 输入成本 | $3.00 / 1M tokens |
| 输出成本 | $15.00 / 1M tokens |
| 扩展思考（Extended Thinking） | 支持 |
| 多模态 | 文本 + 视觉 |
| 核心亮点 | 能够胜任此前需要 Opus 级别才能处理的任务；2026 年中期的性价比默认之选 |
| 发布时间 | 2026 年 2 月 |

**状态：** 仍然可用，但 $3/$15 的定价如今已高于 Sonnet 5.5（$2/$10）。除非你的评测结果（Eval）另有要求，否则建议迁移。

### GPT-6.3 Astra (OpenAI) - 2026 年 12 月【新增】

| 属性 | 值 |
|-----------|-------|
| 模型 ID | `gpt-6.3-astra` |
| 上下文窗口 | 1,050,000 tokens（最大输入 922,000，最大输出 128,000）；知识截止日期 2026 年 5 月 18 日 |
| 输入 / 输出成本 | 每 1M $8.00 / $40.00（输入不超过 272K）；输入超过 272K 时整次请求按 $16.00 / $60.00 计费 |
| 缓存 | 缓存输入 $0.40（0.05x，超过 272K 为 $0.80）；缓存写入 $10.00（30 分钟 TTL）或 $20.00（12 小时 TTL） |
| 服务层级 | Fast 为 2 倍价（$16.00 / $80.00，缓存 $0.80）；Batch API 享 5 折（$4.00 / $20.00，缓存 $0.20）；不支持 Flex 处理。后台完成窗口（Background Completion Windows）在标准费率基础上提供 7 折（2 小时窗口）或 6 折（8 小时窗口）优惠。区域数据驻留与 FedRAMP 端点加收 10%（两者同时适用时封顶加收 10%） |
| 多模态 | 文本、图像，以及原生音频与视频 Token 摄取（首款无需外部语音转写或抽帧即可直接处理音频与多帧视频的 Astra 模型） |
| 推理与持久模式 | 标准推理强度档位外加 **Persistent Mode（持久模式）**（在 Codex 与 Responses API 中开启 Beta 测试），以单任务最长可达 24 小时的截止时间（Deadline）驱动自主执行，取代固定的推理强度旋钮 |
| 可用性 | OpenAI API（`v1/responses` 与 `v1/chat/completions`）、Codex、ChatGPT（Plus、Pro、Business、Enterprise 的 Work 与 Codex 视图，使用额度上限提升约 3 倍）、Amazon Bedrock、Microsoft Foundry |
| 基准测试 | OpenAI 官方报告：Terminal-Bench 4.1 达 67.3%（单任务平均成本 $4.40）、Terminal-Bench-Science 0.1 达 78.9%、Vals Index v2.3 达 71.7%、Vals Code Migration v1.1 达 89.6%、LVBench 达 90.6%、Sandbox Bench 网络安全目标解决率在标准推理下为 29.5%、在 Persistent Mode 下达 40.9%。独立评测：Artificial Analysis Intelligence Index v5.0.2 在 `max` 强度下得分 64（总榜第二，单任务平均约 $6.13、耗时 12.5 分钟），持久推理配置下得分 63 |
| 发布时间 | 2026 年 12 月 11 日 |

**模型定位：** OpenAI 新一代旗舰推理模型，延续了 11 月 17 日 GPT-6.2 Astra 引入的 $8/$40 降价幅度，同时补齐了原生音视频 Token、Standard 与 Fast API 层级 25% 的推理提速（厂商自报）以及 Persistent Mode。有三项生产级细节尤为关键。第一，**Persistent Mode** 将长周期循环控制移入厂商原生运行框架（Harness）内部：开发者不再需要逐轮推进模型，而是直接向 Codex 或 Responses API 指定最长 24 小时的截止时间，由模型自主完成迭代构建、运行测试与备选路径探索。第二，**6.3 Astra 取消了 Flex 层级**；对延迟不敏感的非批处理任务改用后台完成窗口（2 小时窗口享 7 折、8 小时窗口享 6 折），而非此前一刀切 5 折的 Flex 层级。第三，0.05 倍的缓存读取系数（每 1M $0.40，较 9 月版 GPT-6 Astra 的 $1.00 大幅降低）使长上下文缓存密集型 Agent 循环的经济性大幅贴近中端梯队——前提是将 Prompt 控制在 272K 整单计费悬崖以下。

### GPT-6.2 Astra 与 GPT-6.2 Sol (OpenAI) - 2026 年 11 月【新增】

| 属性 | 值 |
|-----------|-------|
| 模型 ID | `gpt-6.2-astra`（已于 12 月 11 日被 `gpt-6.3-astra` 取代）、`gpt-6.2-sol`（当前现役 Sol 主力档位） |
| 上下文窗口 | 1,050,000 tokens（最大输出 128K） |
| 6.2 Astra 定价 | 每 1M $8.00 / $40.00；缓存输入 $0.40（0.05x）；缓存写入 $10.00（30 分钟）或 $20.00（12 小时）；输入超过 272K 为 $16.00 / $60.00（缓存 $0.80）；Batch $4 / $20；Fast $16 / $80 |
| 6.2 Sol 定价 | 每 1M $2.00 / $10.00（与 6.1 Sol 持平）；缓存输入 $0.10（0.05x）；缓存写入 $2.50（30 分钟）或 $5.00（12 小时）；输入超过 272K 为 $4.00 / $15.00；Batch $1 / $5；Fast $4 / $20 |
| 基准测试 | 独立评测：Artificial Analysis Intelligence Index 中 GPT-6.2 Astra（`max`）得分 62，GPT-6.2 Sol（`max`）得分 57 |
| 发布时间 | 2026 年 11 月 17 日 |

**关键意义：** GPT-6.2 Astra 将旗舰档位定价从 $10/$50 下调至 $8/$40，并将 Astra 缓存读取折扣从 0.1x 降至 0.05x；不过对于新建系统，GPT-6.3 Astra 已在完全相同的价目表下取代了它。**GPT-6.2 Sol 仍是当前现役的 $2/$10 主力模型**，因为 12 月 11 日的更新仅涉及 Astra。在 Artificial Analysis 指数（`max` 强度）上，GPT-6.2 Sol 拿下 57 分，以初代 9 月版 GPT-6 Astra 首发价五分之一的价格追平了当时的旗舰能力上限分数。更新模型路由器时请务必留意非对称的模型 ID：OpenAI 并未发布 6.1 或 6.2 版的 Luna、6.2 版的 Terra，也没有发布 6.3 版的 Sol、Terra 或 Luna，因此当前 OpenAI 四级路由表的标准组合为 `gpt-6.3-astra`、`gpt-6.2-sol`、`gpt-6.1-terra` 与 `gpt-6-luna`。

### GPT-6 Astra (OpenAI) - 2026 年 9 月（已被 GPT-6.2 与 GPT-6.3 Astra 取代）

| 属性 | 值 |
|-----------|-------|
| 模型 ID | `gpt-6-astra` |
| 上下文窗口 | 1.05M tokens；最大输出 128K；知识截止日期 2026 年 4 月 30 日 |
| 输入 / 输出成本 | $10.00 / $50.00 每 1M；输入超过 272K 时整次请求按 $20 / $75 计费 |
| 缓存 | 缓存输入 $1.00；缓存写入 $12.50（30 分钟 TTL）或 $25.00（12 小时 TTL，Responses API，10 月 20 日起支持） |
| 服务层级 | Batch 与 Flex 享 5 折；Fast 为 2 倍价（$20 / $100）；Ultrafast 为 6 倍价（$60 / $300，9 月 29 日通过 Responses API 全面开放） |
| 推理控制 | 推理强度支持 `low`、`medium`、`high`、`xhigh`、`max`；不支持 `none`；不支持自定义 `temperature`、`top_p` 或 logprobs；工具调用必须使用 Responses API |
| 可用性 | 9 月 3 日起分阶段推送（Daybreak 认证组织优先），9 月 5 日上线 API；9 月 8 日上线 Amazon Bedrock GA（区域内及跨区推理定价 $11 / $55，比全球路由高 10%）；Microsoft Foundry GA；10 月 22 日起在 Google Cloud Model Garden 面向精选企业客户开启私有预览（尚未公布 GA 日期与每 token 单价） |
| 安全评级 | OpenAI 首个依据其《准备框架》（Preparedness Framework）在网络安全方面被评为“严重（Critical）”等级的模型；生物与化学能力评为“高（High）”。OpenAI 表示隐蔽装傻/欺骗行为（covert sandbagging）可能无法被可靠捕获 |
| 基准测试 | Terminal-Bench 4.0 榜单在 max 强度下达 58.18%，与 GPT-6.1 Sol 并列，落后于 Claude Opus 5.5（64.85%）和 Sonnet 5.5（61.82%）（tbench.ai，10 月 6 日收录）。ARC-AGI-3（ARC Prize）：在厂商中立的 Standard 评测框架（harness）下为 62.7%（max，耗时耗资 $26,098），而在采用 OpenAI 自身上下文管理特性的 ARC Prize Provider Adapter 框架下达 99.9%（high，$18,817）。AA Intelligence Index v5.0 与 v5.0.1：57（max） |
| 发布时间 | 2026 年 9 月 3 日 |

**模型定位：** OpenAI 新一代能力上限模型，定价与 Claude Fable 5.1 同为 $10/$50。有三点深刻改变了成本模型设计。第一，速度成为可定价的独立维度，提供三档阶梯（Standard、2 倍价的 Fast、6 倍价的 Ultrafast），因此延迟 SLO 直接转化为预算决策。第二，272K 的阶梯计费门槛作用于整次请求，刚好越过阈值的 Prompt 成本约为临界线以下的两倍：基于 Prompt 长度的路由（prompt-length routing）本身就是一种成本控制手段。第三，Token 效率：Artificial Analysis 实测显示，Astra 在单个编码任务上消耗的 token 数约为 GPT-5.6 Sol 的三分之一，因此其实际单任务成本比账面单价更接近中端梯队。

**看清评测框架（harness）：** 同一模型在同一测试集上 ARC-AGI-3 分数相差 37 个百分点，根源在于脚手架（scaffold）是否在多轮请求之间保留不透明的推理状态。引用 Astra 的评测数据时，务必同时注明评测框架、推理强度以及测试执行方。

### GPT-6 Sol 与 GPT-6 Luna (OpenAI) - 2026 年 9 月

| 属性 | 值 |
|-----------|-------|
| 模型 ID | `gpt-6-sol`、`gpt-6-luna`（文本与图像输入、文本输出；支持 Responses 与 Chat Completions API） |
| 上下文窗口 | 1.05M tokens；最大输出 128K |
| Sol 定价 | $2.00 / $10.00 每 1M；缓存输入 $0.20；缓存写入 $2.50；超过 272K 为 $4 / $15 |
| Luna 定价 | $0.10 / $0.50 每 1M；缓存输入 $0.01；缓存写入 $0.125；超过 272K 为 $0.20 / $0.75 |
| Batch / Flex | Sol $1 / $5；Luna $0.05 / $0.25 |
| 模型谱系 | 据 OpenAI 称采用与 GPT-6 Astra 相同类型的数据与训练方法。二者以大约一半的价格取代了 GPT-5.6 Sol 和 Luna；中端档位 Terra 随后于 10 月 26 日以 GPT-6.1 Terra 形态补齐 |
| 可用性 | 2026 年 9 月 22 日在 API 与 Amazon Bedrock 全面开放；GPT-6 Luna（不含 Sol）亦自 10 月 22 日起进入 Google Cloud Model Garden 私有预览 |
| 已知问题 | 曾存在一个图像编码缺陷导致图像理解与计算机操作（Computer Use）性能下降，该问题已于 9 月 25 日在原模型 ID 下修复上线；OpenAI 建议客户重新运行图像相关 Eval |
| 发布时间 | 2026 年 9 月 22 日 |

**关键意义：** 定价 $0.10/$0.50 的 Luna 是 OpenAI 当前一代最便宜的模型；自 10 月 7 日起，Claude Haiku 5.5 在 100K token Prompt 以内也对齐了这一账面价格（在 max 强度下，AA v5.0 中 Luna 得分为 28，Haiku 5.5 为 36）。即将退役的 `gpt-5-nano`（$0.05/$0.40）在 12 月 11 日关停前仍更便宜，但 OpenAI 官方指定的替代品是 `gpt-5.6-luna`（$0.20/$1.20），因此直接迁移至 GPT-6 Luna 可避免涨价。即使与 DeepSeek V4.1-Flash 的非高峰时段价格（$0.15/$0.60）相比，Luna 也更具价格优势。Gemini 2.5 Flash-Lite（$0.10/$0.40，仅限存量用户）和 Meta 的 Muse Spark 贡献者层级（$0.10/$0.20）更低，部分托管开源模型在输出端也更便宜（MiMo-V2.6-Flash 为 $0.14/$0.28，Qwen3.8-Flash 为 $0.15/$0.47）。GPT-6.1 Terra（10 月 26 日，$1/$5）恢复了中间档位，使得 Luna、Terra、Sol 三级路由体系重新完整。上述图像 Bug 带来了一项运维教训：厂商侧的热修复在模型 ID 不变的情况下改变了模型行为，因此 Eval 必须在厂商发布变更日志（changelog）时触发重跑，而不能仅在切换模型 ID 时才运行。OpenAI 的 Sol 发布博文报告称，在其离线 OSWorld 2.0 测试集上，GPT-6 Sol（xhigh）取得 60.5%，对比 Claude Opus 5（medium）为 60.3%（厂商自报）。

### GPT-6.1 Terra (OpenAI) - 2026 年 10 月【新增】

| 属性 | 值 |
|-----------|-------|
| 模型 ID | `gpt-6.1-terra`（在 Bedrock 上需通过推理配置文件 `us.openai.gpt-6.1-terra` 或 `global.openai.gpt-6.1-terra` 调用） |
| 上下文窗口 | 1.05M tokens |
| 输入 / 输出成本 | $1.00 / $5.00 每 1M；输入超过 272K 时整次请求按 $2.00 / $7.50 计费 |
| 缓存 | 缓存输入 $0.05（0.05x）；缓存写入 $1.25（30 分钟 TTL）或 $2.50（12 小时） |
| 服务层级 | Batch 与 Flex $0.50 / $2.50；Fast $2 / $10；无 Ultrafast |
| 推理控制 | 支持 `none` 至 `max`，默认为 `medium`（Astra 不支持 `none`） |
| 可用性 | API；Amazon Bedrock |
| 安全评级 | 模型卡（System card）：网络安全“严重（Critical）”，生物能力“高（High）” |
| 基准测试 | AA Intelligence Index v5.0：51（max），默认 `medium` 下为 38 |
| 发布时间 | 2026 年 10 月 26 日 |

**模型定位：** 补齐了 OpenAI 在 9 月跳过的中间档位，价格仅为 GPT-6.1 Sol 和 Claude Sonnet 5.5 的一半，也是其所替代的 GPT-5.6 Terra（$2/$12）的一半。在 AA v5.0（全员 max 强度）上，它仅落后 GPT-6.1 Sol 4 分、落后 Sonnet 5.5 3 分。需要注意的陷阱是推理强度（effort）：AA 在默认 `medium` 下给它的评分是 38，而在 `max` 下是 51，这意味着亮眼的榜单分数需要付出 max 级推理 token 的代价。与 Astra 一样，它在 OpenAI《准备框架》下被评为网络安全“严重”等级，因此将安全相关任务路由至此模型前需先核查使用条款。对于路由器（router）而言，它是显而易见的“先试 Terra 再升级 Sol”节点；只要能通过你的 Eval，它就是比 Sol 更经济的默认 Agent 流量承载模型。

### GPT-6.1 Sol (OpenAI) - 2026 年 9 月（已被 GPT-6.2 Sol 取代）

| 属性 | 值 |
|-----------|-------|
| 模型 ID | `gpt-6.1-sol` |
| 上下文窗口 | 1.05M tokens；最大输出 128K；知识截止日期 2026 年 4 月 30 日 |
| 输入 / 输出成本 | $2.00 / $10.00 每 1M；超过 272K 为 $4 / $15 |
| 缓存 | 缓存输入 $0.10（0.05x，为 GPT-6 Sol 费率的一半）；缓存写入 $2.50（30 分钟）或 $5.00（12 小时） |
| 速度层级 | Fast $4 / $20；Ultrafast $12 / $60（超过 272K 为 $24 / $90），自 10 月 8 日起向所有 API 用户开放 |
| 推理控制 | `low`、`medium`（默认）、`high`、`xhigh`、`max` |
| 特性 | 托管 Shell、计算机操作（Computer Use）、MCP、多 Agent 委派（Multi-Agent Delegation，Beta 版，Responses API） |
| 可用性 | API；Amazon Bedrock（遵循 OpenAI 的生命周期与弃用条款，而非 Bedrock 的最低保障可用期）；10 月 22 日起进入 Google Cloud Model Garden 私有预览 |
| 基准测试 | Terminal-Bench 4.0 榜单 58.18%，与 GPT-6 Astra 并列（tbench.ai，10 月 6 日收录）。AA Intelligence Index v5.0 与 v5.0.1：55（max） |
| 发布时间 | 2026 年 9 月 29 日 |

**模型定位：** OpenAI 面向复杂编程与专业工作的模型，紧随 GPT-6 Sol 一周后以相同账面价格发布，成本显著低于 Astra。在 max 强度下，它在 AA v5.0.1 中仅落后 Astra 2 分、落后 Opus 5.5 4 分，并在 Terminal-Bench 4.0 榜单上与 Astra 打成平手，而账面价格只有 Astra 的五分之一。Codex CLI 在 `rust-v0.159.1` 当天即将默认模型切换为 GPT-6.1 Sol——对于未锁定（pin）具体模型版本的用户来说，这是一次静默默认替换。请留意 Bedrock 的服务条款变化：跨云部署不再意味着云厂商承诺的固定支持窗口。随着 Google Cloud 于 10 月 22 日开启 GPT-6 Astra、GPT-6.1 Sol 和 GPT-6 Luna 的私有预览（通过 Google Cloud Marketplace 计费并可抵扣现有消费承诺），三大超大规模云厂商现已全部转售 OpenAI 前沿模型，因此“承诺消费额度抵扣（committed-spend drawdown）”也成为了模型路由的考量维度；但需注意预览版不提供 SLA，且 Google 将机密计算（Confidential Compute）标注为“即将推出（coming soon）”。

### GPT-5.4 (OpenAI) - 2026 年 3 月

| 属性 | 值 |
|-----------|-------|
| 上下文窗口 | 272K tokens（标准）；支持扩展上下文 |
| 输入成本 | $2.50 / 1M tokens（缓存 $0.25） |
| 输出成本 | $15.00 / 1M tokens |
| 多模态 | 文本、视觉、原生计算机操作（Computer Use） |
| 核心亮点 | 内置计算机操作能力；相比 GPT-5.2 事实性错误减少 33%；兼顾编程与 Agent 能力 |
| 发布时间 | 2026 年 3 月 |

**最适用于：** 已在其上完成验证的存量智能体工作流（agentic workflows）。
**注意事项：** 输入超过 272K tokens 时，整次请求按长上下文费率（$5 / $22.50）计费。对于新建项目，GPT-6 Sol（$2/$10）更便宜。

### GPT-5.4-mini (OpenAI) - 2026 年 3 月

| 属性 | 值 |
|-----------|-------|
| 上下文窗口 | 272K tokens |
| 输入成本 | $0.75 / 1M tokens |
| 输出成本 | $4.50 / 1M tokens |
| 核心亮点 | 面向高并发 GPT-5 级别工作负载的高性价比选项 |
| 发布时间 | 2026 年 3 月 |

**最适用于：** 已针对该模型调优的高并发 API 调用。对于新的大流量分层场景，GPT-6 Luna（$0.10/$0.50）要便宜得多。`GPT-5.4-nano` 定价为 $0.20 / $1.25，将于 2027 年 4 月 1 日退役。

### GPT-5.4 Pro (OpenAI) - 2026 年 3 月

| 属性 | 值 |
|-----------|-------|
| 上下文窗口 | 272K tokens |
| 输入成本 | $30.00 / 1M tokens |
| 输出成本 | $180.00 / 1M tokens |
| 核心亮点 | 极致推理能力；面向最艰巨任务的高端档位 |
| 发布时间 | 2026 年 3 月 |

**最适用于：** 竞赛级数学、复杂多步推理。
**注意事项：** 价格极其昂贵。GPT-5.4 Pro 仍维持 $30 / $180 的挂牌价，与更新的独立 Pro ID 模型 GPT-5.5 Pro 相同。在 GPT-5.6 和 GPT-6 系列中，Pro 已变为一种运行模式（`reasoning.mode: "pro"`），按所选模型的标准费率计费。

### GPT-5.6 Sol / Terra / Luna (OpenAI) - 2026 年 7 月 9 日 GA（已被 GPT-6 与 GPT-6.1 取代）

| 属性 | 值 |
|-----------|-------|
| 模型变体 | Sol（旗舰）、Terra（均衡）、Luna（快速、低成本） |
| 上下文窗口 | 1.05M tokens（三者相同）；最大输出 128K；知识截止日期 2026 年 2 月 16 日 |
| Sol 定价 | 自 2026 年 8 月 21 日起促销价 $4 / $20 每 1M；OpenAI 定价与模型页面注明促销“有效期至 2026 年 11 月 30 日”，未公布到期后的价格。由官方宣称的 20% 与 33% 降幅反推，原挂牌价为 $5 / $30，因此 12 月 1 日起的预算应按 $5 / $30 估算 |
| Terra 定价 | $2.00 / $12.00 每 1M（7 月 30 日由 $2.50/$15 下调 20%） |
| Luna 定价 | $0.20 / $1.20 每 1M（7 月 30 日由 $1/$6 下调 80%） |
| 长上下文 | 输入超过 272K 时整次请求计费：Sol $8 / $30（促销价）、Terra $4 / $18、Luna $0.40 / $1.80 |
| 速度层级 | Fast（7 月 30 日由 Priority 更名）为 2 倍价。Sol 曾提供 Ultrafast 预览；OpenAI 当前的 Ultrafast 列表仅包含 GPT-6 Astra 和 GPT-6.1 Sol |
| 推理控制 | 支持 `"max"` 推理强度，外加可调度子 Agent 加速复杂任务的 `"ultra"` 模式 |
| GA 时 API 特性 | 编程式工具调用（Programmatic Tool Calling）、多 Agent 支持、显式 Prompt 缓存断点（Explicit Prompt-Cache Breakpoints） |
| 基准测试 | Sol：在 Agents' Last Exam 上取得 53.6（领先 Claude Fable 5 达 13.1 分），并创下 Terminal-Bench 2.1 纪录。Claude Fable 5 在 SWE-Bench Pro 上领先（80 对比 Sol 的 64.6），OpenAI 对该基准存在公开争议。以上均为厂商自报数据。在 Terminal-Bench 4.0 榜单上，Sol 在 max 强度下得分为 37.27% |
| 发布时间 | 2026 年 6 月 26 日受限预览；2026 年 7 月 9 日全面开放（GA） |

**模型定位：** OpenAI 首个以三款模型矩阵形式发布的旗舰系列。6 月 26 日的预览版因两用网络安全能力应美国政府要求实施了准入限制；经过 13 天审查后全面开放。三级产品架构加上 7 月 30 日的大幅降价，重塑了分层模型选择的路由经济账。

**状态（2026 年 11 月）：** GPT-6 Sol 和 Luna 以约一半的价格取代了对应的 Sol 和 Luna，GPT-6.1 Terra（10 月 26 日，$1/$5）则以半价取代了 Terra。尽管如此，该系列仍会在生产环境中留存一段时间：Foundry 将于 11 月 19 日把即将退役的 o 系列部署迁移至 GPT-5.6 Sol 和 Terra，而 OpenAI 于 12 月 11 日退役带日期的 GPT-5 和 o3 快照版本时，官方指定的迁移目标也是 GPT-5.6 系列。

### GPT-5.6-Cyber (OpenAI) - 2026 年 8 月（受限访问）

| 属性 | 值 |
|-----------|-------|
| 模型 ID | `gpt-5.6-cyber` |
| 上下文窗口 | 总计 400K（最大输入 272K，最大输出 128K） |
| 输入 / 输出成本 | $12.50 / $75.00 每 1M；缓存输入 $1.25 |
| 访问权限 | 仅限 Daybreak Red 层级，需通过身份核验、签署法律声明及审批用例。仅支持 Responses API。请求需携带 `access_programs.cyber: "daybreak_red"`，且每个 Daybreak Red 组织必须为其 API 组织开启 SSO 并通过身份提供商强制执行 MFA |
| 拒答策略 | 针对两用安全工作进行了低拒答率训练：在 OpenAI 内部 Advanced Cybersecurity Completion Rate 评测中完成率达 95.0%，对比 GPT-5.6 Sol 仅为 1.5% |
| 发布时间 | 2026 年 8 月 10 日（Daybreak Blue 与 Red 分级在 8 月 7 日的 API 变更日志中首次出现） |

**模型定位：** 基于 GPT-5.6 Sol 构建的网络安全专用模型，随 Daybreak 计划拆分为两个层级同步推出。**Daybreak Blue** 为获批的防御方开放通用前沿模型，用于漏洞挖掘、安全代码审计、检测工程与事件响应。**Daybreak Red** 则需单独审批，专用于解锁 `gpt-5.6-cyber`，以支持漏洞复现、利用验证（exploit validation）、渗透测试与红队演练（red teaming）。

**架构层面的重要启示：** 一个刻意比默认前沿模型*更宽松*、定价为 Sol 挂牌价 2.5 倍、限定单一 API 接口、并受限于严格身份核验的模型，构成了实验室落地两用能力分级管控的参考架构。此外，受限模型的退役速度极快：OpenAI 于 9 月 11 日弃用早期的 `gpt-5.4-cyber`，并在 10 月 1 日彻底关停——尽管其声明对专用变体提供至少 3 个月的窗口期，但实际通知期仅约 20 天。

### GPT-6-Cyber (OpenAI) - 2026 年 11 月【新增】（受限访问）

| 属性 | 值 |
|-----------|-------|
| 模型 ID | `gpt-6-cyber` |
| 上下文窗口 | 1,050,000 tokens（最大输入 922,000，最大输出 128,000） |
| 输入 / 输出成本 | $20.00 / $100.00 每 1M；缓存输入 $2.00；缓存写入 $25（30 分钟）或 $50（12 小时）。无长上下文、Flex 或 Fast 费率；不支持 Batch |
| API | 仅限 Chat Completions 与 Responses API |
| 访问权限 | 需获 Daybreak Red 批准外加独立的模型审批，请求传参 `access_programs.cyber: "daybreak_red"`，并启用 IP 白名单；首批向精选群体开放，随后数周逐步扩大范围 |
| 基准测试 | OpenAI 自报：在多数网络任务上优于 GPT-6 Astra；曾用于发现 81 个此前未知的 Firefox 高危漏洞，并为 948 个 Linux 内核漏洞（其中 588 个为此前未知）开发出有效利用程序（exploit） |
| 发布时间 | 2026 年 11 月 5 日 |

**模型定位：** 受限模型价格阶梯的新顶峰，定价为 GPT-6 Astra 挂牌价的两倍。与价格相比，集成架构的变化更为深刻：网络出口（IP 白名单）与组织级身份认证（SSO 与 MFA）均已成为接口契约的一部分，因此需要为其规划专用的出口链路（egress path）和独立的 API 组织。

**受限访问现已成为一项请求参数。** OpenAI 的 Daybreak 指南记录了一个按请求传递的字段 `access_programs.cyber`，可选值为 `standard`、`daybreak_blue` 和 `daybreak_red`。GPT-5.6-Cyber 与 GPT-6-Cyber 接受 `daybreak_red`；GPT-5.5-Cyber、GPT-6 Astra 和 GPT-6.1 Sol 接受 `daybreak_blue`，但若需降低拒答率仍须获得 Red 级别批准。自 `gpt-6.1-terra` 起默认行为发生了变化：从该模型开始，省略该字段将按 `standard` 标准处理；而在更早的主线模型上，省略该字段在权限可用时会默认选用 Blue（在 Red 专用模型上则默认选用 `daybreak_red`）。零数据留存（ZDR）项目必须启用 Private Safety Processing；配置错误的请求会返回 `invalid_access_program`（400）、`unsupported_access_program`（400）或 `access_program_not_enabled`（403）错误。请在网关层为每一条路由显式设置该字段，避免更换模型时静默改变拒答行为。

### 分级能力访问计划（Capability-Tiered Access Programs，2026 年 11 月）

| 实验室 | 计划名称 | 受限模型 | 准入对象 |
|---|---|---|---|
| Anthropic | Cyber Verification Program（10 月 6 日扩展为防御、红队、专项三级，并吸纳 Project Glasswing）；Life Sciences Verification Program | Claude Mythos 5.1（与 Fable 5.1 同权重，安全防护更宽松），在 CVP 所有层级均可用 | 经核验的安全组织，且必须开启数据留存；生命科学参与者需向美国政府登记 |
| OpenAI | Daybreak Blue / Daybreak Red（按请求通过 `access_programs.cyber` 选择） | Blue：GPT-6 Astra、GPT-6.1 Sol 等通用前沿模型，以及 `gpt-5.5-cyber`（Daybreak 组织首批获得 Astra）；Red：`gpt-5.6-cyber` 和 `gpt-6-cyber`（11 月 5 日，$20 / $100；需单独模型审批与 IP 白名单） | 获批的防御方；Red 需单独审批，并要求 API 组织强制启用 SSO 与 MFA |
| OpenAI | Trusted access | `gpt-rosalind-research`（生命科学；9 月 8 日 GA，$5 / $25 每 1M）和 `gpt-6-rosalind`（10 月 30 日；$15 / $75，缓存 $1.50；超过 272K 为 $30 / $112.50） | 获批的生命科学机构 |
| Google | Fairwind Program | Gemini 3.8 Flash Cyber；Gemini 4 Carbon（10 月 28 日公布，仅限部分网络防御者，无模型 ID）。Fairwind 成员还在 10 月 13 日 GA 前优先获得了 Gemini 4 Argon | 政府主管部门、关键基础设施运营商、软件维护者 |

**架构设计启示：** 分级能力访问已成为行业通行模式，而非个例；而且各实验室最强的模型往往率先出现在受限层级中——Carbon 登顶 AA 榜单却没有任何开发者可以直接调用，GPT-6 Rosalind 的输入 token 价格是 GPT-6.1 Sol 的 7.5 倍，GPT-6-Cyber 更是达到 10 倍。务必将受限层级视为一个拥有独立身份认证要求、API 接口面、数据留存条款且生命周期显著缩短的独立模型来对待。

### GPT-5.5 (OpenAI) - 2026 年 4 月

| 属性 | 值 |
|-----------|-------|
| 上下文窗口 | 1M tokens |
| 输入成本 | $5.00 / 1M tokens（缓存 $0.50） |
| 输出成本 | $30.00 / 1M tokens |
| 长上下文 / 快速模式 | 输入超过 272K：$10 / $45。Fast 模式为 2.5 倍价（$12.50 / $75），而非较新模型的 2 倍价 |
| 多模态 | 文本、图像、音频、视频 |
| ARC-AGI-2 | 85.0%（截至 2026 年 5 月 13 日位居榜首） |
| 发布时间 | 2026 年 4 月 23 日 |

**最适用于：** 已在其上完成验证的多模态工作负载。发布时定位为“面向真实工作的新一代智能”，曾接替 GPT-5.4 承担顶级推理与多模态任务。
**注意事项：** 输入成本约为 GPT-5.4 的 2 倍（$2.50 → $5.00），输出成本同样约为 2 倍（$15 → $30）。对于新建项目，GPT-6 Sol（$2/$10）更便宜且更新。

### GPT-5.5 Instant (OpenAI) - 2026 年 5 月

| 属性 | 值 |
|-----------|-------|
| 状态 | 2026 年 5 月 5 日起成为 ChatGPT 默认模型及 API 中的 `chat-latest` |
| 幻觉率降低 | 在高风险提示词（医疗/法律/金融）上相比 GPT-5.3 Instant 减少 52.5% |
| AIME 2025 | 81.2%（高于 GPT-5.3 Instant 的 65.4%） |
| 回复长度 | 字数/行数相比前代减少约 30% |
| 发布时间 | 2026 年 5 月 5 日 |

**最适用于：** 对标 ChatGPT 体验的对话工作负载，以及对降低幻觉率有严格要求的高风险领域。
**注意事项：** 取代了 GPT-5.3 Instant 成为默认对话模型。`GPT-5.2-chat-latest` 与 `GPT-5.3-chat-latest` 已于 2026 年 5 月 8 日弃用。

### OpenAI 语音模型：GPT-Live-1、GPT-Realtime-2.1 与语音转录（2026 年 11 月）

| 模型 | 形态 | 定价 | 状态 |
|---|---|---|---|
| `gpt-live-1` | 全双工语音前端，在 `v1/live/sessions` 上将推理与工具调用委派给后端模型（OpenAI Responses 模型或自研后端） | 每会话分钟 $0.05（按秒计费），另加后端模型 token 费用 | 2026 年 9 月 10 日 GA |
| `gpt-realtime-2.1` / `gpt-realtime-2.1-mini` | Realtime API 上的单一语音到语音（speech-to-speech）模型；基于 `server_vad` 或 `semantic_vad` 的轮次交互；支持配置推理强度 | 2.1：音频输入 $32 / 缓存 $0.40 / 输出 $64 每 1M；mini：$10 / $0.30 / $20 | 2026 年 7 月 6 日（接替 5 月 7 日的 `gpt-realtime-2`） |
| `gpt-realtime-translate` | 流式翻译，每个目标语言对应一个会话 | 每分钟 $0.034 | 现役 |
| `gpt-transcribe` / `gpt-live-transcribe` | 批处理 / 流式语音转文本 | 每分钟 $0.0045 / $0.017 | 2026 年 7 月 28 日 |
| `gpt-realtime`、`gpt-realtime-mini`、`gpt-4o-realtime`、`gpt-audio` | 旧版语音到语音与音频模型 | - | 2027 年 1 月 20 日关停（迁移至 `gpt-realtime-2.1`、`-2.1-mini` 或 `gpt-audio-1.5`） |
| `whisper-1`、`gpt-4o-transcribe` 系列 | 旧版语音转文本模型 | - | 2027 年 2 月 26 日关停（迁移至 `gpt-transcribe` 或 `gpt-live-transcribe`） |
| `tts-1`、`tts-1-hd`、`gpt-4o-mini-tts` 快照 | 旧版文本转语音模型 | - | 2027 年 1 月 6 日关停（10 月 1 日公布；迁移至 `gpt-realtime-2.1-mini`） |

**三种架构，而非两种。** OpenAI 文档现已明确区分“全双工加后端委派（GPT-Live）”、单一语音到语音模型（Realtime API）以及串联式 STT + LLM + TTS 流水线。GPT-Live 将语音层与推理层解耦，因此业务规则与权威任务状态必须放在后端维护。一旦其 128K 上下文占用超过 90%，它会用指令（instructions）加上最多 8,192 tokens 的历史记录（包含早期轮次的摘要）重启语音引擎，所以务必将槽位（slots）和预订信息保存在应用状态中。Realtime 会话最长限制为 60 分钟，且每次回复都会重新发送整段对话上下文，导致成本随通话时长增长。OpenAI 报告称 GPT-Live 的轮次响应延迟（turn-taking latency）为 0.798 秒，对比 `gpt-realtime-2.1` 为 1.41 秒（厂商自报，实际取决于所选后端）。Realtime API 的 Beta 接口已于 2026 年 5 月 12 日移除。

**其他厂商：** Google 的 `gemini-3.8-live` 与 `gemini-3.8-live-extended-thinking` 已于 9 月 15 日 GA（音频输入 $3 / 输出 $12 每 1M；默认支持异步工具调用，其中 Extended Thinking 变体可在说话的同时在后台进行推理）。Google 报告称 Extended Thinking 在 tau-Voice 上取得 68.6%，对比基础模型为 30.1%（厂商自报），这揭示了语音 Agent 的核心设计模式：语音任务的成功率直接跟随附加在语音层上的推理能力，且该推理过程必须严格控制在单轮延迟预算之内。`gemini-3.8-flash-tts` 于 9 月 22 日 GA，12 月 31 日前促销价为 $0.50 / $9 每 1M（2027 年 1 月 1 日起恢复为 $1 / $18）。仍在使用 Google 预览版模型 ID 的语音技术栈正面临强制关停：11 月 17 日（原定最早关停日，未说明自动路由替代方案）Gemini API 将关停 `gemini-3.1-flash-live-preview` 和 `gemini-2.5-flash-native-audio-preview-12-2025`（替代模型为 `gemini-3.8-live`），以及 TTS 预览版 `gemini-2.5-flash-preview-tts`、`gemini-2.5-pro-preview-tts` 和 `gemini-3.1-flash-tts-preview`（替代模型为 `gemini-3.8-flash-tts` 或 `gemini-3.8-flash-lite-tts`）；在 Vertex AI 上，`gemini-live-2.5-flash-native-audio` 将于 12 月 13 日退役（迁移至 `gemini-3.8-live`）。xAI 的语音计费为每分钟 $0.08，其 `grok-voice-latest` 别名在 10 月以相同价格从 `grok-voice-2.0` 切换为 `grok-voice-3.0`：这是一次在代码无需改动的情况下更换底层模型的别名升级。Anthropic 没有语音 API：Claude 只能作为语音技术栈中的文本后端，例如挂载在 GPT-Live 的客户端委派架构之后。参见[实时语音 Agent](../18-voice-and-audio-agents/01-realtime-voice-agents.md)。

### Gemini 4 Argon (Google) - 2026 年 10 月【新增】（10 月 13 日 GA）

| 属性 | 值 |
|-----------|-------|
| 模型 ID | `gemini-4-argon`（稳定版；仅限付费层级，不提供免费额度） |
| 上下文窗口 | 输入与输出共享 1,048,576 tokens；输出默认为 65,536，仅通过“长解码（long decode）”续写协议才能达到约 1M |
| 输入 / 输出成本 | 2026 年 11 月 30 日前 $2 / $10 每 1M；**12 月 1 日起 $4 / $20**。不设 Prompt 长度阶梯价 |
| 缓存 | 仅支持隐式缓存（Implicit Caching，命中费率 $0.10，12 月 1 日起 $0.20）；不支持显式缓存（Explicit Caching） |
| 服务层级 | Batch 与 Flex 为标准价的一半；Priority 为 $3.60 / $18（12 月 1 日起 $7.20 / $36） |
| 模态与工具 | 文本、图像、视频、音频和 PDF 输入；文本输出。支持函数调用（Function Calling）、结构化输出（Structured Outputs）、计算机操作（Computer Use）、Search grounding、Batch；不支持 Live API |
| 安全性 | 模型卡：Google 表示“无法排除”其已达到生物与网络安全领域的临界（critical）能力水平 |
| 基准测试 | Google 于 9 月 30 日发布时自报：DeepSWE v1.1 77.9%、AutomationBench 51.3%、LVBench 91.7%。独立评测：AA Intelligence Index v5.0 50（high） |
| 发布时间 | 2026 年 9 月 30 日公布（Fairwind 网络防御者优先）；2026 年 10 月 13 日 GA |

**使用策略：** 请按 $4/$20 做预算，因为首期优惠价仅持续七周。按正价计算，它与 Claude Opus 5.5 处于同一价位，但在 AA v5.0 上低了 8 分（50 对比 58），因此其核心适用场景在于原生视频与音频输入、Google 工具链生态以及超长输出，而非单位美元的纯粹推理能力。有两项接口契约细节会直接影响架构设计：首先，1M 输出仅通过 long-decode 协议实现，因此整仓代码重写依然需要一个续写循环（continuation loop），只不过改由厂商托管实现；其次，由于不支持显式缓存，为早期 Gemini 模型编写的缓存控制代码将完全失效，缓存收益取决于你无法显式锁定的隐式命中率，因此在采信缓存成本预估前务必先实测。Argon 是全新的 Gemini 4 系列，并非从未发布的 Gemini 3.5 Pro；`gemini-3.1-pro-preview` 目前仍在列表中且无明确的关停日期。

### Gemini 4 Carbon (Google) - 2026 年 10 月 28 日公布，尚未向开发者开放

Google 于 10 月 28 日面向通过 Fairwind Program 认证的部分网络防御者公布了 Carbon。目前尚无公开的模型 ID，也无扩大开放范围的时间表。Artificial Analysis 于 10 月 28 日将其收录并给出 59 分（high），在 Intelligence Index v5.0 上高居榜首，领先于 Claude Opus 5.5（58）；在 11 月 3 日的 v5.0.1 重评后，其得分为 60，Opus 5.5 为 59。请像 9 月对待 Argon 一样看待它：将其视为前沿能力风向标，而非可依赖的生产组件。当榜单榜首是一个你无法调用的模型时，对比基准应当锚定在你能调用的最强模型上。

### Gemini 3.8 Flash (Google) - 2026 年 9 月

| 属性 | 数值 |
|-----------|-------|
| 模型 ID | `gemini-3.8-flash`（稳定版，GA） |
| 上下文窗口 | 输入 1,048,576 tokens / 输出 65,536 tokens |
| 输入 / 输出成本 | 至 2026 年 12 月 31 日为 $0.75 / $3.75 每百万 tokens；2027 年 1 月 1 日起为 $1.50 / $7.50。Batch 与 Flex 享 5 折；Priority 为 $1.35 / $6.75（1 月 1 日起为 $2.70 / $13.50）；缓存读取（Cache Read）为 $0.075 每百万 tokens 另加存储费 |
| 模态支持 | 文本、图像、视频、音频、PDF 输入；文本输出 |
| 思考模式 | `thinking_level` 支持 `low`、`medium`（默认）、`high`；无 `minimal` 级别；取代 `thinking_budget` |
| 工具能力 | 函数调用（Function Calling）、结构化输出（Structured Outputs）、缓存、代码执行（Code Execution）、计算机操作（Computer Use，Gemini Computer Use 工具已于 10 月 30 日 GA）、文件检索（File Search）、Google 搜索与地图接地（Search and Maps Grounding）；不支持 Live API |
| 基准测试 | Google 官方公布：DeepSWE v1.1 73.7%，对比 Claude Opus 5 74.0%。第三方评测：AA Intelligence Index v5.0 31 分（high 档）；SWE-Bench Pro v2 私有测试集 211/272（Scale） |
| 发布时间 | 2026 年 9 月 2 日 |

**定位与特点：** 它是基于 Gemini 3.7 Flash 进一步训练的版本，而非全新基座模型，也是 Google 六周内发布的第三款 Flash 模型。自 10 月 8 日起，发往 `gemini-3.7-flash` 的请求会自动路由至 3.8 Flash。它是 Google 推荐用于计算机操作（Computer Use）的 Gemini 模型。其单 Token 价格低廉，但评测显示它在单个任务上消耗的推理 Token 更多。在 DeepSWE v1.1 基准测试中，它与 Astra 和 Opus 5 均在 74% 左右打成平手，但它在 `high` 推理强度下的单任务成本为 $2.36，而 Astra 在 `xhigh` 下为 $4.43，Opus 5 在 `max` 下为 $11.84。在承诺大用量前务必按 2027 年 1 月的价格进行成本建模：3.6、3.7 与 3.8 Flash 将在同一天全部涨价一倍。

**Gemini 3.8 Flash Cyber：** 同日发布，面向全新 Fairwind 计划中的可信防御方，放宽了网络安全限制并集成 Google 的 CodeMender 脚手架（Harness），用于“发现-验证-修复（find-verify-fix）”流水线（Google 公布其 CyberGym 成绩为 86.2%）。它在 Google 分级访问产品线中取代了 Gemini 3.5 Flash Cyber。

### Gemini 3.1 Pro Preview (Google) - 2026 年 2 月

| 属性 | 数值 |
|-----------|-------|
| 模型 ID | `gemini-3.1-pro-preview`（预览版） |
| 上下文窗口 | 1M tokens |
| 输入成本 | $2.00 / 1M tokens（标准）；$4.00（200K+） |
| 输出成本 | $12.00 / 1M tokens（标准）；$18.00（200K+） |
| 多模态 | 原生支持：文本、视觉、音频、视频 |
| 核心亮点 | 强大的 Agent 能力与编程能力；目前仍处于预览阶段，其上位 GA 模型现为 Gemini 4 Argon |
| 发布时间 | 2026 年 2 月 |

**最适合场景：** 复杂推理、多模态分析、长上下文工作负载。
**注意事项：** 取代了 Gemini 3 Pro Preview。它目前仍是 Gemini API 上唯一的 3 系列 Pro 模型（不存在 Gemini 3.5 Pro），且尚无下线日期；在该价位段开展新项目时，建议将其与采用 12 月定价的 Gemini 4 Argon 进行对比。Gemini 2.5 现已在 Gemini API 上弃用（Deprecated）。Google 于 9 月 18 日先将 2.5 系列模型限制为仅限现有用户使用并称其“未弃用”，随后于 2026 年 11 月 2 日正式弃用了 `gemini-2.5-pro` 和 `gemini-2.5-flash`；两者均已无法在 Google AI Studio 中选择。按计划自 12 月 1 日起，`gemini-2.5-pro` 的请求将路由至 `gemini-3.8-flash` 并按 3.8 Flash 费率计费，`gemini-2.5-flash` 的请求则路由至 `gemini-3.5-flash-lite` 并按其费率计费。固定引用 2.5 Pro 的代码仍会持续返回 HTTP 200，但背后实际应答的已是另一个模型，且 Google 列出了目标模型带来的破坏性变更（Breaking Changes）：更严格的函数调用与 `thought_signature` 校验、`thinking_level` 取代 `thinking_budget`、移除采样参数以及不再支持预填充（Prefill）模型轮次。`gemini-2.5-flash-lite` 未被弃用。Google Cloud（Vertex AI）原定于 2026 年 10 月 20 日下线 `gemini-2.5-pro`、`gemini-2.5-flash` 和 `gemini-2.5-flash-lite`；截至 11 月 6 日，该下线仍未确认是否已执行，因此在假设任何结果前请先实测。

### Gemini Flash 与 Flash-Lite 产品线 (Google)

| 模型 | 输入 / 输出每百万 tokens | 状态 |
|---|---|---|
| `gemini-3.8-flash` | 首发价 $0.75 / $3.75；2027 年 1 月 1 日起 $1.50 / $7.50 | 2026 年 9 月 2 日 GA；当前默认版本 |
| `gemini-3.7-flash` | 与 3.8 Flash 相同的首发定价 | 自 10 月 8 日起请求自动路由至 `gemini-3.8-flash`。在 Vertex AI 上计划于 2027 年 1 月 28 日退役，未说明会自动路由 |
| `gemini-3.6-flash` | 与 3.8 Flash 相同的首发定价 | 已被 3.8 Flash 取代；目前也是 `gemini-3.5-flash` 流量的路由目标。在 Vertex AI 上计划于 2026 年 11 月 19 日退役（替代模型为 `gemini-3.8-flash`，不自动升级），而 Vertex 会将 `gemini-3.5-flash` 保留至“2027 年 5 月 19 日或更晚”：同一模型 ID 在不同平台上拥有不同的生命周期 |
| Gemini 3.5 Flash | $1.50 / $9.00 | 自 10 月 8 日起请求自动路由至 `gemini-3.6-flash`；Google 尚未说明被重路由请求的计费方式 |
| Gemini 3.5 Flash-Lite | $0.30 / $2.50 | Google 与 3.8 Flash 一同推荐的迁移目标，供脱离 2.5 的项目使用 |
| Gemini 3.1 Flash-Lite | $0.25 / $1.50 | 2027 年 5 月 7 日下线（迁移至 3.5 Flash-Lite） |
| Gemini 3 Flash Preview | $0.50 / $3.00 | 预览版 |
| Gemini 2.5 Flash-Lite | $0.10 / $0.40 | 自 9 月 18 日起仅限现有用户使用；未被弃用，不同于 2.5 Pro 和 2.5 Flash（11 月 2 日弃用） |

> **警惕“幽灵行”：** 旧版成本表格中仍流传着一个“Gemini 3.1 Flash”，标价为 $0.10 / $3.00。Google 定价页面上并不存在该名称与价格的模型；最接近的是 Gemini 3 Flash Preview 与 Gemini 3.1 Flash-Lite。新项目请按 Gemini 3.8 Flash 测算成本。

### Gemini 3.2 Flash (Google) - 2026 年 5 月，历史版本

| 属性 | 数值 |
|-----------|-------|
| 状态 | 2026 年 5 月 5 日在 iOS Gemini 应用与 Google AI Studio 中静默上线（未发布正式公告） |
| 发布时间 | 2026 年 5 月 5 日 |

**状态：** 历史版本。Google 的 Flash 产品线此后已迭代经过 3.5、3.6、3.7 与 3.8；请基于 `gemini-3.8-flash` 构建应用。

### Gemini Deep Research / Deep Research Max (Google) - 2026 年 4 月

| 属性 | 数值 |
|-----------|-------|
| 基于模型 | Gemini 3.1 Pro |
| 核心能力 | 支持 MCP；原生图表/信息图生成；扩展的测试时计算（Test-Time Compute）；异步后台工作流 |
| 发布时间 | 2026 年 4 月 21 日 |

**最适合场景：** 研究型 Agent、文档综合分析、长周期异步工作流。对 MCP 的支持使其成为首个具备一等工具集成能力的 Google 研究型 Agent 产品。

### Gemini Robotics-ER 1.6 (Google DeepMind) - 2026 年 4 月

| 属性 | 数值 |
|-----------|-------|
| 应用领域 | 物理机器人、具身推理（Embodied Reasoning） |
| 新增能力 | 读取仪表盘与液位观察窗（Sight Glasses） |
| 部署案例 | Boston Dynamics Spot |
| 发布时间 | 2026 年 4 月 14 日 |

**最适合场景：** 需要视觉-语言接地（Vision-Language Grounding）以执行物理动作的机器人应用。可通过 Gemini API 与 AI Studio 获取。

### Gemini 3.7 Flash (Google) - 2026 年 8 月，已被 3.8 Flash 取代（10 月 8 日起自动路由）

| 属性 | 数值 |
|-----------|-------|
| 模型 ID | `gemini-3.7-flash` |
| 上下文窗口 | 输入 1,048,576 tokens / 输出 65,536 tokens |
| 输入 / 输出成本 | 至 2026 年 12 月 31 日为 $0.75 / $3.75 每百万 tokens，之后为 $1.50 / $7.50。上下文缓存（Context Caching）$0.075 每百万 tokens；Batch $0.375 / $1.875 |
| 多模态 | 文本、图像、音频、视频；Agent 式视频理解（Agentic Video Understanding）需显式开启（`"processing": "agentic"`），默认不开启 |
| 知识截止时间 | 2026 年 3 月 |
| 发布时间 | 2026 年 8 月 13 日（GA） |

**定位与特点：** Google 的主力档位模型，基于 Gemini 3.6 Flash 构建，其模型卡（Model Card）将其描述为对推理基座的算法改进，而非一次新的预训练。可自定义的思考配置可在每次请求粒度上权衡质量、成本与延迟。Google 公布其相比 3.6 Flash 的提升包括 FrontierCode 1.1 Main 43.6% 对比 34.4%，以及 WebDev Arena Elo 1588 对比 1538。

**Agent 式视频理解（9 月 1 日）：** 在视频输入上设置 `"processing": "agentic"` 后，模型会自主决定检查哪些片段、采用何种采样速率以及通过哪种模态，而不是按固定 1 FPS 采样（该固定采样仍为默认行为）。Google 报告在标准 Token 定价下可减少高达 88% 的 Token 消耗并降低高达 66% 的成本，且该模式现已覆盖 3.8 Flash、3.7 Flash、3.6 Flash 与 3.5 Flash-Lite。基于固定 FPS 采样建立的视频成本估算模型可能会将 Token 用量高估多达约 8 倍。

**注意事项：** 9 月 2 日以相同首发价被 3.8 Flash 取代，且自 10 月 8 日起发往 `gemini-3.7-flash` 的请求会自动路由至 `gemini-3.8-flash`：表面上固定不变的模型字符串仍在正常工作，但其背后的实际模型已发生替换，因此绑定 3.7 Flash 的评测（Eval）现在实际测的是 3.8 Flash。Gemini 3.5 Pro 从未发布；Google 的下一代旗舰是 Gemini 4 Argon（10 月 13 日 GA）。

### Grok 4.7 (SpaceXAI) - 2026 年 9 月

| 属性 | 数值 |
|-----------|-------|
| 模型 ID | `grok-4.7` |
| 上下文窗口 | 500K tokens；文本与图像输入，文本输出 |
| 输入 / 输出成本 | 200K Prompt 以下为 $2.00 / $6.00 每百万 tokens；Prompt 一旦达到 200K，整次请求全部 Token 按 $4.00 / $12.00 计费。缓存输入 $0.50（200K+ 时为 $1.00） |
| 快速变体 | 约 2 倍输出速度与 2 倍价格，仅在 Cursor 与 Grok Build 中提供（未作为独立 API 模型列出） |
| 知识截止时间 | 据 API 文档为 2026 年 5 月 |
| 基准测试 | Terminal-Bench 4.0 榜单在 `xhigh` 档位下为 37.58%。AA Intelligence Index v5.0：35 分（high 档） |
| 发布时间 | 2026 年 9 月 21 日（Grok API、Grok Build、Cursor 全套餐、OpenRouter 及其他网关） |

**定位与特点：** 与 8 月的大多数版本不同，这是一个全新且更大的基座模型，并经过了偏向数小时长任务的长周期 RL 训练（据 SpaceXAI）。它也是本季度“厂商自报榜单领先第三方指数”最典型的案例：SpaceXAI 自家表格中提升巨大，而在 AA 上增幅很小，v5.0 中它在相同 $2 输入价格下落后于 GPT-6.1 Sol（55 分）和 Sonnet 5.5（54 分）约 20 分。截至 11 月 6 日，它仍是 SpaceXAI 最新的文本模型：目前尚无 Grok 5。其分发渠道现已通过 Cursor 展开（Cursor 已于 8 月中旬并入 SpaceX），Grok 的发布公告也发表在 Cursor 博客上。200K 整次请求跳档计费的陷阱从 4.6 延续了下来。

### Grok 4.6 (SpaceXAI) - 2026 年 8 月，已被 Grok 4.7 取代

| 属性 | 数值 |
|-----------|-------|
| 模型 ID | `grok-4.6` |
| 上下文窗口 | 500K tokens |
| 输入 / 输出成本 | 200K Prompt 以下为 $2.00 / $6.00 每百万 tokens；达到或超过 200K 时为 $4.00 / $12.00。缓存输入 $0.50 |
| 推理强度 | 强度档位支持 `low`、`medium`、`high`（默认）、`xhigh` |
| 知识截止时间 | 2026 年 2 月 1 日 |
| 发布时间 | 2026 年 8 月 12 日 |

**定位与特点：** 4.7 之前 SpaceXAI 的前沿模型，专注于长周期运行 Agent 与交互式视觉任务。它在发布时于 Artificial Analysis Intelligence Index 取得 61 分（高于 Grok 4.5 High 的 56 分），但这是在 9 月改版前的旧版指数上取得的。AA 此后已两次重设基线（9 月 v4.3、10 月 v5.0），因此该分数与当前任何榜单均不可比。

**两个值得注意的陷阱。** 一旦 Prompt 达到 200K，更高的长提示词费率将适用于该次请求中的*全部* Token，而不仅仅是超出阈值的部分。此外，缓存输入比 Grok 4.5 更贵（$0.50 对比 $0.30 每百万 tokens），因此重度依赖缓存的 Agent 循环在升级后并不会自动变便宜。另请注意厂商名称变化：xAI 已完成更名为 SpaceXAI，因此当前文档与发行说明均使用新名称。

### Grok 4 (xAI) - 已在 xAI API 退役

| 属性 | 数值 |
|-----------|-------|
| 上下文窗口 | 256K tokens |
| 输入成本 | $3.00 / 1M tokens |
| 输出成本 | $15.00 / 1M tokens |
| 核心亮点 | 原生工具调用与实时搜索；具备竞争力的推理能力 |
| 发布时间 | 2025 年 7 月（Grok 4.20 测试版：2026 年 2 月） |

**状态：** 已于 2026 年 5 月 15 日与 `grok-4-fast`、Grok 4.1 Fast、`grok-code-fast-1` 及 `grok-3` 一同从 xAI API 退役。已退役的文本模型标识符（Slug）仍可解析，但会重定向至 `grok-4.3`（$1.25 / $2.50）并按其费率计费（`grok-code-fast-1` 会指向 `grok-build-0.1`），导致代码表面上仍在“正常运行”，而实际行为与成本已经改变。Azure Foundry 仍将 `grok-4` 与 `grok-4-1-fast` 列为 GA，这也提醒我们模型生命周期必须按 `(model, platform)` 二元组来追踪。

### MAI-Thinking-1 (Microsoft) - 2026 年 8 月（公开预览）

| 属性 | 数值 |
|-----------|-------|
| 状态 | 自 2026 年 8 月 12 日起在 Microsoft Foundry 公开预览 |
| 架构 | 稀疏 MoE，总参数约 1T / 激活参数 35B；256K 上下文 |
| API | 兼容 Chat Completions，支持函数调用 |
| 定价 | 每百万 tokens 输入 $2 起 / 输出 $8 起（Microsoft Foundry 博客，8 月 12 日更新） |
| 限制 | 预览版本 2026-06-01；仅限 Global Standard，不支持 PTU；单次请求总 Token 上限 256K，其中输出上限 64K；仅支持函数工具；当 `reasoning_display` 为 `encrypted` 时返回不透明的加密推理状态；默认配额为 0 TPM 与 0 RPM（Medium 为 100,000 TPM / 100 RPM，High 为 250,000 TPM / 250 RPM） |
| 基准测试 | Microsoft 官方公布：AIME 2025 97.0%，SWE-Bench Pro 与 Claude Opus 4.6 持平，在 1,276 项任务的人类盲测偏好中胜过 Claude Sonnet 4.6 |

**重要意义：** Microsoft 如今在 Foundry 中除了 OpenAI 与 Anthropic 产品之外，也拥有了第一方自研推理模型，这对供应商多元化与主权合规讨论具有重要意义。Microsoft 表示该模型未从其他实验室的模型进行蒸馏。价格已不再是障碍：它的输入标价与 GPT-6 Sol 持平，输出价格更低。真正的障碍在于零默认配额（在围绕它做架构设计前需先申请容量）以及 64K 的输出上限。

### 模型对比：前沿级与主力级（2026 年 11 月）

| 模型 | 输入 / 输出每百万 tokens | 缓存读取 | 上下文 | 接入渠道 | 状态 |
|-------|-----------------------|------------|---------|--------|--------|
| Claude Fable 5.1 | $10 / $50 | $0.25 (0.025x) | 1M，统一定价 | 5 大平台；仅授权后支持 ZDR | 9 月 1 日 GA |
| GPT-6 Astra | $10 / $50（272K 以上为 $20 / $75） | $1.00 | 1.05M | API、Bedrock、Foundry；Google Cloud（私有预览） | 9 月 3 日起分阶段 GA |
| Claude Opus 5.5 | $4 / $20 | $0.20 (0.05x) | 1M，统一定价 | 5 大平台；ZDR | 9 月 22 日 GA |
| Meta Muse Wonder | $4 / $20 | $0.20 | 1M | Meta Model API、Muse Code（Muse Wonder Full 仅限 Muse Code 订阅） | 10 月 12 日发布 |
| Gemini 4 Argon | 11 月 30 日前 $2 / $10；12 月 1 日起 $4 / $20 | 仅隐式缓存 $0.10（12 月 1 日起 $0.20） | 输入输出共享 1M；默认输出 65,536 | Gemini API 付费层级 | 10 月 13 日 GA |
| Claude Sonnet 5.5 | $2 / $10 | $0.10 (0.05x) | 1M，统一定价 | 5 大平台；ZDR | 9 月 28 日 GA |
| GPT-6.1 Sol | $2 / $10（272K 以上为 $4 / $15） | $0.10 (0.05x) | 1.05M | API、Bedrock；Google Cloud（私有预览） | 9 月 29 日 GA |
| GPT-6 Sol | $2 / $10（272K 以上为 $4 / $15） | $0.20 | 1.05M | API、Bedrock | 9 月 22 日 GA |
| Grok 4.7 | $2 / $6（200K+ 时为 $4 / $12） | $0.50 | 500K | xAI API、Cursor、各网关 | 9 月 21 日 GA |
| Muse Spark 1.3 | $1.25 / $4.25 | $0.15 | 1M | Meta Model API、Muse Code | 9 月 2 日 GA |
| GPT-6.1 Terra | $1 / $5（272K 以上为 $2 / $7.50） | $0.05 (0.05x) | 1.05M | API、Bedrock | 10 月 26 日 GA |
| Gemini 3.8 Flash | 首发价 $0.75 / $3.75（1 月 1 日起 $1.50 / $7.50） | $0.075 | 输入 1M / 输出 65,536 | Gemini API、Gemini Enterprise | 9 月 2 日 GA |
| Claude Haiku 5.5 | 100K Prompt 以内 $0.10 / $0.50；超出后整次请求 $0.50 / $2.50 | $0.01（100K 以上为 $0.05） | 1M | 5 大平台 | 10 月 7 日 GA |
| GPT-6 Luna | $0.10 / $0.50（272K 以上为 $0.20 / $0.75） | $0.01 | 1.05M | API、Bedrock；Google Cloud（私有预览） | 9 月 22 日 GA |

“5 大平台” = Claude API、Bedrock、Google Cloud、Microsoft Foundry、Claude Platform on AWS。自 10 月 22 日起，Google Cloud 以两种方式提供 Claude：Google 托管版与 Anthropic 托管版（Claude Models on Google Cloud，遵循 Anthropic 自身的生命周期日期），因此 Anthropic 现在共统计六个平台。以上均为标准层级（Standard Tier）公开挂牌价。这些模型的基准测试见[能力对比](#capability-comparison)；完整定价机制（Batch、速率档位、数据驻留溢价）见[定价与成本](03-pricing-and-costs.md)。

### 生产传承与成熟度

尽管前沿模型在基准测试中领先，许多企业系统仍依赖**久经实战检验（Battle-Tested）**的模型，而其中大多数如今都已确定退役日期：

| 模型家族 | 投产起始时间 | 成熟度说明 |
|--------------|------------------|---------------|
| **GPT-4o / GPT-4.1** | 2024 年 5 月 / 2025 年 4 月 | 生态最成熟，如今已进入倒计时。最初的 `gpt-4o-2024-05-13` 快照已于 2026 年 10 月 23 日在 OpenAI API 上下线。10 月 14 日，OpenAI 提前约三个月发布通知：`gpt-4o-2024-08-06`、`gpt-4o-2024-11-20`、`gpt-4o-mini-2024-07-18`、`gpt-4.1-2025-04-14`、`gpt-4.1-mini-2025-04-14` 及其微调模型将于 2027 年 1 月 14 日下线，由不支持微调的 `gpt-6-luna` 替代。在 Microsoft Foundry 上，gpt-4o 2024-05-13 于同日退役，其 Global Standard 与 Data Zone Standard 部署会自动升级至 gpt-5.1 (2025-11-13)——即无需改代码便直接替换为一个推理类模型；其余 GPT-4o 和 GPT-4.1 版本在 Foundry 上可运行至 2027 年 4 月 14 日。 |
| **Claude Sonnet 4.5 / 4.6** | 2025 年 9 月 / 2026 年 2 月 | 继承了 Claude 3.5 与 3.7 Sonnet 的工具调用可靠性口碑。Sonnet 4.5 将于 2026 年 11 月 30 日在 Claude API 和 Foundry 上退役，但在 Bedrock 上可运行至 2027 年 4 月 8 日；Sonnet 4.6 已属旧代（Legacy），且如今价格高于 Sonnet 5.5。 |
| **Gemini 2.5 Pro** | 2025 年 3 月 | 经过验证的长上下文能力。自 2026 年 9 月 18 日起在 Gemini API 上限制为仅限现有用户使用，随后于 11 月 2 日被正式弃用；自 12 月 1 日起其请求将路由至 `gemini-3.8-flash` 并按 3.8 Flash 费率计费。Google Cloud (Vertex) 计划于 2026 年 10 月 20 日将其退役；具体执行情况尚未确认。 |
| **o1 / o3** | 2024 年 9 月 | 推理失效模式已被充分摸清。OpenAI API 已于 10 月 23 日下线 `o1`、`o1-pro`、`o3-mini` 与 `o4-mini`；Foundry 将于 11 月 19 日退役 o1、o3、o3-pro 及同系模型（迁往 GPT-5.6 Sol）；OpenAI 将于 12 月 11 日下线 `o3-2025-04-16` 及带日期后缀的 GPT-5 快照。 |

**为何仍有人停留在“较旧的”前沿模型上？**
1. **稳定性与一致性（Consistency）**：新模型在发布窗口期往往存在延迟毛刺与行为波动。GPT-6 Sol 的图像链路就曾处于降级状态，直到发布三天后才修复。
2. **成本已不再是理由**：在天花板档位以下（该档位中 GPT-6 Astra 比 GPT-5.6 Sol 更贵），新一代模型反而更便宜。Opus 5.5 比 Opus 5 低 20%，GPT-6 Sol 和 Luna 约为 GPT-5.6 Sol 和 Luna 的一半，GPT-6.1 Terra 仅为 GPT-5.6 Terra 的一半，Haiku 5.5 在 100K tokens 以下仅为 Haiku 4.5 的十分之一，Sonnet 5.5 也比 Sonnet 4.6 更便宜。如今继续停留在旧模型上反而更花钱。
3. **护栏调优（Guardrail Tuning）**：安全与内容审核层经过了更精细的打磨。
4. **缓冲期很短，且公告政策并非绝对保证**：OpenAI 宣称的最低提前通知期为 GA 模型 6 个月、专用变体 3 个月、预览版短至 2 周，然而其 10 月 14 日发布的 GPT-4o 与 GPT-4.1 下线通知仅给了约 3 个月；Anthropic 至少提前 60 天通知；Bedrock 新模型享有 6 个月或 45 天缓冲期，但 Bedrock 在 11 月 13 日生命周期结束前仅给多个 Claude 3.x 区域留出了约一个月的 Legacy 阶段。请锁定带日期的模型 ID，并按 `(model, platform)` 二元组追踪退役计划。

### 退役时间表（截至 2026 年 11 月 6 日）

| 日期 | 变更内容 | 迁移目标 |
|------|--------------|---------|
| 11 月 13 日 | Bedrock 剩余所列区域的 Claude 3 Haiku、3 Sonnet、3.5 Sonnet、3.5 Sonnet v2 与 3.7 Sonnet（自 10 月 10 日至 15 日起已仅限 Legacy 状态使用） | Bedrock 上当前在役的 Claude 模型 |
| 11 月 15 日 | Foundry `claude-haiku-4-5`（Anthropic 自身的下限日期指向约 2027 年 1 月；请按更早的日期规划）与 `codex-mini` | Claude Haiku 5.5 |
| 11 月 17 日 | Gemini API 预览版语音模型：`gemini-3.1-flash-live-preview`、`gemini-2.5-flash-native-audio-preview-12-2025`、`gemini-2.5-flash-preview-tts`、`gemini-2.5-pro-preview-tts`、`gemini-3.1-flash-tts-preview`（最早可能下线日期，无自动路由） | `gemini-3.8-live`；`gemini-3.8-flash-tts` 或 `gemini-3.8-flash-lite-tts` |
| 11 月 19 日 | Foundry o1、o1-pro、o3、o3-pro、o3-deep-research；o3-mini、o4-mini。Vertex AI `gemini-3.6-flash`（无自动升级） | GPT-5.6 Sol；GPT-5.6 Terra；`gemini-3.8-flash` |
| 11 月 24 日 | Foundry `claude-opus-4-5`。Claude API 自身的下限期虽同日到期但未发弃用通知，因此在该平台上不会早于约 2027 年 1 月 | Opus 5.5 |
| 11 月 26 日 | Bedrock AI21 Jamba 1.5 | - |
| 11 月 27 日 | Bedrock `ca-central-1` 区域的 Claude 3 Haiku 与 Claude 3 Sonnet（10 月 15 日起进入 Legacy），这是 11 月 13 日那一行容易掩盖的第二个截止日 | Bedrock 上当前在役的 Claude 模型 |
| 11 月 30 日 | `claude-sonnet-4-5-20250929`（Claude API、Foundry）；Opus 4.8 快速模式移除（`speed: "fast"` 将报错）；OpenAI Evals、Agent Builder 与 Reusable Prompts；GPT-5.6 Sol 促销价 $4 / $20 最后一天 | `claude-sonnet-5-5`；Opus 5.5 快速模式；评测迁移至 Promptfoo（OpenAI 旗下，MIT 协议）；按挂牌价预算 GPT-5.6 Sol 或迁至 GPT-6.1 Sol |
| 12 月 1 日 | Gemini 4 Argon 涨价一倍至 $4 / $20（缓存命中 $0.20）；`gemini-2.5-pro` 与 `gemini-2.5-flash` 请求开始路由至 `gemini-3.8-flash` 与 `gemini-3.5-flash-lite` 并按目标模型费率计费；OpenAI `gpt-image-1.5`、`gpt-image-1-mini`、`chatgpt-image-latest` 退役 | 按 $4 / $20 预算 Argon；有意识地迁移 2.5 代码并测试工具调用；`gpt-image-2.5-sunburst` 或 `-flare`，或同价位的 `gpt-image-2.6-sunburst` 或 `-flare`（11 月 4 日上线；暂未列出 Batch 费率） |
| 12 月 11 日 | `gpt-5-2025-08-07`、`o3-2025-04-16` 及同系快照 | GPT-5.6 Sol、Terra 或 Luna |
| 12 月 13 日 | Vertex AI `gemini-live-2.5-flash-native-audio` | `gemini-3.8-live` |
| 12 月 15 日 | Foundry `whisper`、`tts`、`tts-hd` | 当前的 OpenAI 语音模型 |
| 12 月底 | Moonshot 计划在其 API 上下线所有 Kimi K2 系列模型，包括 K2.6 与 K2.7 Code（自 10 月 31 日起已对新注册用户关闭） | Kimi K3.1 Pro |
| 2027 年 1 月 6 日 | `tts-1`、`tts-1-hd`、`gpt-4o-mini-tts` 快照；OpenAI 微调任务创建功能终止 | 语音迁至 `gpt-realtime-2.1-mini` |
| 2027 年 1 月 8 日 | Bedrock Claude Opus 4.1 生命周期结束；Bedrock Claude Sonnet 4.5 进入更高价格的公开扩展访问期（Public Extended Access） | Opus 5.5；Sonnet 5.5 |
| 2027 年 1 月 14 日 | OpenAI `gpt-4o-2024-08-06`、`gpt-4o-2024-11-20`、`gpt-4o-mini-2024-07-18`、`gpt-4.1-2025-04-14`、`gpt-4.1-mini-2025-04-14` 及其微调模型；Foundry gpt-4o 2024-05-13（Standard 部署自动升级至 gpt-5.1） | `gpt-6-luna`（不支持微调；请将微调负载迁至开源权重或仍提供微调的云平台） |
| 2027 年 1 月 20 日 | `gpt-realtime`、`gpt-audio` 及 gpt-4o 实时/音频系列 | `gpt-realtime-2.1`、`gpt-audio-1.5` |
| 2027 年 1 月 28 日 | Vertex AI `gemini-3.7-flash`（未说明自动升级） | `gemini-3.8-flash` |
| 2027 年 2 月 2 日 | Foundry `claude-opus-4-6`，比 Anthropic 自身下限（2 月 5 日）早三天 | Opus 5.5 |
| 2027 年 2 月 10 日 | Foundry `claude-sonnet-4-6`，比 Anthropic 自身下限（2 月 17 日）早一周 | Sonnet 5.5 |
| 2027 年 2 月 26 日 | `whisper-1`、`gpt-4o-transcribe` 系列 | `gpt-transcribe`、`gpt-live-transcribe` |
| 2027 年 3 月 15 日 | `gemini-2.5-flash-image`（由 10 月 2 日延后至此） | 当前的 Gemini 图像模型 |
| 2027 年 3 月 30 日 | Bedrock Legacy 批次：Llama 3.x 与 Llama 4 Scout、Maverick，DeepSeek-R1 与 V3.1，Gemma 3，Qwen3-Coder，GLM 4.7，MiniMax M2 与 M2.1，Kimi K2 Thinking，Devstral 2，Voxtral，Nemotron Nano | Bedrock 上当前在役的开源模型，或自托管（Self-Host） |
| 2027 年 4 月 1 日 | `gpt-5.1`、`gpt-5.3-codex`、`gpt-5.4-nano` | GPT-6 Sol 或 GPT-6 Luna |
| 2027 年 4 月 8 日 | Bedrock Claude Sonnet 4.5 生命周期结束 | Sonnet 5.5 |
| 2027 年 4 月 14 日 | Foundry gpt-4o（2024-08-06、2024-11-20）、gpt-4o-mini 及 gpt-4.1 系列，包括 `gpt-4.1-nano`（由 10 月 14 日延后至此） | Foundry 上当前在役的 OpenAI 模型 |
| 2027 年 4 月 30 日 | Mistral Medium 3.5、Mistral Large 3 及 Voxtral TTS 26.03 API 模型（均于 10 月 31 日弃用） | Mistral Large 4（对 Large 3 用户而言价格上涨 40%）；Voxtral TTS 3（公开预览） |

**已发生的变更（10 月 2 日至 11 月 6 日）：**
- **10 月 29 日至 11 月 6 日已执行：** Google 在 Gemini API 上弃用了 `gemini-2.5-pro` 与 `gemini-2.5-flash`（11 月 2 日；12 月 1 日开始路由）。xAI 于 11 月退役了 `grok-imagine-image-quality`（原定 11 月 2 日；xAI 说明中仅标注月份）：发往该模型及 `grok-imagine-image-pro` 的请求现由 `grok-imagine-image-2.0-low`（即低质量档位的 2.0 模型）承接，无需修改请求即可按更低的单张价格提供服务，因此如需高于 `low` 的画质请显式设置 `quality`。Moonshot 对新注册 API 用户关闭了 Kimi K2 系列（10 月 31 日），Mistral 弃用了 Voxtral TTS 26.03（10 月 31 日），Anthropic 将消费端 Haiku 4.5 对话迁移至 Haiku 5.5（10 月 29 日）。
- **已执行：** OpenAI 如期于 10 月 23 日下线旧版快照（`gpt-4o-2024-05-13`、`gpt-4-turbo`、`o1`、`o3-mini`、`o4-mini`、`gpt-image-1` 及 4 月 22 日公布的其他模型及其微调版本），并于 9 月 28 日下线 `gpt-3.5-turbo-instruct`、`babbage-002` 与 `davinci-002`。Bedrock 将 Claude 3 Haiku（9 月 10 日，含 GovCloud）、Nova Sonic v1（9 月 14 日）、Nova Canvas 与 Nova Reel（9 月 30 日）以及 Claude Sonnet 4（10 月 14 日）列为已达生命周期终点；Opus 4.1 于 10 月 8 日进入公开扩展访问期，Sonnet 4.5 同日移至 Legacy。
- **无退役但发生的行为变更：** Anthropic API 版本 `2026-10-21`（10 月 21 日）在所有模型上对任意取值的 `temperature`、`top_p` 和 `top_k` 参数均返回 400 错误，且新版 SDK 主版本默认发送该 API 版本号，因此只要团队升级 SDK 就会触发这一变更。Google 将 `gemini-3.7-flash` 路由至 3.8 Flash，并将 `gemini-3.5-flash` 路由至 3.6 Flash（10 月 8 日），同时自 10 月 26 日起新建的付费 Gemini 项目默认存储请求（`store=true`）。
- **已延期：** `gemini-2.5-flash-image` 延后至 2027 年 3 月 15 日；Foundry `gpt-4.1-nano` 延后至 2027 年 4 月 14 日。
- **未执行：** Claude Haiku 4.5 的下限日期（10 月 15 日）已过，未发布弃用通知；截至 11 月 6 日，它在 Claude API 上仍处于 Active 状态。
- **未确认：** Google Cloud Vertex 的 `gemini-2.5-pro`、`-flash` 与 `-flash-lite` 退役（10 月 20 日）；Foundry `gpt-4o-transcribe` 与 `gpt-4o-mini-transcribe` 2025-03-20（10 月 15 日；仍列为 GA）；OpenAI Evals 转为只读（10 月 31 日；下线时间仍为 11 月 30 日）；`antigravity-preview-05-2026`（10 月 5 日）；Mistral 的 GLM 5.2（10 月 31 日）以及 OCR 4.0 与 Leanstral 1.5（9 月 30 日），均已过所列日期且无延期公告；以及 Bedrock Nova Premier（9 月 14 日，既不在 Bedrock EOL 表中也不在其目录中）。在完成实测之前，请将代码中仍引用上述任意一项的部分视为已失效。
- **更早期（8 月 15 日至 10 月 1 日）：** Groq 免费版与开发者版移除了 Llama 3.3 70B 与 Llama 3.1 8B（8 月 16 日），Anthropic Workbench 关闭（8 月 17 日），OpenAI 与 Azure Assistants API 下线（8 月 26 日），Mistral Medium 3.1 退役（8 月 31 日），OpenAI Sora 2 与 Videos API 下线（9 月 24 日），`gpt-5.4-cyber` 在提前 20 天通知后下线（10 月 1 日）。

---

## 开源模型

### 开源权重模型排行（2026 年 11 月）

Artificial Analysis Intelligence Index v5.0（10 月 27 日公布）：包含四个等权重类别（知识工作、编程、科学、通用），其中约 60% 基于私有或留出（Held-Out）测试集。11 月 3 日，AA 发布了 v5.0.1 评测方法论，应用了来自 CritPt 作者的评分鲁棒性修复，并在 CritPt v2 上对所有模型重新评分。v4.x 分数不可直接对比，因此不要将这些分数与 9 月或 10 月初的数据并列比较。标注为 v5.0.1 的分数来自当前榜单；未标注的则为重评前的 v5.0 数据。分数采用各模型已测得的最高推理强度（Effort）档位；短横线（`-`）表示 AA 未给出分数。

| 模型 | AA 分数 | 总参数 / 激活参数 | 许可证 |
|-------|----------|----------------|---------|
| Moonshot Kimi K3.1 Pro（11 月 4 日开源权重；AA 仍将其标注为闭源） | 46 (v5.0.1) | 2.8T / 104B | Kimi K3.1-Pro 许可证（类 MIT 授权；年营收超过 2000 万美元需签署 MaaS 协议） |
| DeepSeek V4.1-Flash-1017 | 33（v5.0.1，max）；high 档 29，非推理模式 19 | 552B 主干（763B 检查点）；预填充激活 8B / 解码激活 16B | MIT |
| Z.ai GLM-5.3 | 32（v5.0.1，max）；low 档 23 | 744B / 40B | GLM-5.3 许可证（MIT 外加年营收超过 100 亿美元时的 MaaS 安全审查） |
| Xiaomi MiMo-V2.6-Pro | 30 (v5.0.1) | 1.02T / 42B | MIT |
| Ant Group Ling-3.1-flash-1019 | 30 (v5.0.1) | 560B / 约 25B | MIT |
| StepFun Step 5 Preview | 29 | 600B / 27B | StepFun Model License 1.0（年营收超过 2000 万美元需签署 MaaS 协议；品牌硬件设备需单独授权） |
| MiniMax-M3.1-Flash | 29 | 据模型卡约为 428B / 23B | MiniMax 社区许可证（商业使用需满足特定条件） |
| Z.ai GLM-5.3-Flash | 28 | 320B / 18B | MIT |
| Mistral Large 4 | High 档 26；Medium 档 23 | 约 1T / 49B（含 Embedding 为 52B） | Mistral 生态开源权重许可证（任何 MaaS 业务均需单独授权） |
| Meta Muse Spark Open | 25 (v5.0.1) | 816B / 42B | Muse Model License（年营收超过 2000 万美元需签署 MaaS 协议） |
| Alibaba Qwen3.8-27B | 20（v5.0.1，xhigh） | 27B 稠密 | Apache 2.0 |
| BOSS Zhipin Nanbeige4.3-33B | 20 (v5.0.1) | 33B 稠密 | Apache 2.0 |
| Reflection AI Beam 1.0 | 18 (v5.0.1) | 501.3B / 23.4B | Apache 2.0 |
| MBZUAI K2 Horizon 375B-A23B | 18 (v5.0.1) | 375B / 23B | Apache 2.0，开源训练数据 |
| NVIDIA Nemotron 3.5 Super VL | 14 | 120B / 12B | OpenMDW-1.1 |
| Thinking Machines Inkling-Small | 13 | ~266B / 12B | Apache 2.0 |
| Thinking Machines Inkling | 12 | 975B / 41B | Apache 2.0 |
| NVIDIA Nemotron 3 Ultra | 12 | 550B / 55B | OpenMDW-1.1 |
| Moonshot Kimi K3 | - | 2.8T / 104B | Kimi K3 许可证（年营收超过 2000 万美元需签署 MaaS 协议） |
| Alibaba Qwen3.8 2.4T-A95B | - | 2.4T / 95B | Qwen3.8-Max 许可证 |
| Ricursive Ripple-65B Preview | -（尚未评分） | 65B 稠密 | Apache 2.0 |

作为参照，开发者可调用的最强模型是 Claude Opus 5.5（v5.0.1 为 59 分），尚未公开的 Gemini 4 Carbon 则为 60 分。开源与闭源模型之间的差距如今取决于分类规则，因此引用该数据时务必同时说明指数版本和分类规则。按权重可获取性来看，Kimi K3.1 Pro（权重于 11 月 4 日发布）以 46 分位居开源榜首，仅落后 Opus 5.5 13 分。而按 AA 自家截至 11 月 6 日仍标为“Proprietary（闭源）”的标签来看，开源榜首则是 33 分的 DeepSeek V4.1 Flash 1017，落后 26 分。AA 在 10 月 27 日的 v5 公告中已将 K3.1 Pro 计为“46 分的最强开源权重模型”，并指出开源权重差距从 v4.3 的 3 分扩大到了 12 分，而此前已发布权重的领先者则落后 26 分。推理强度（Effort）与模型本身同样关键：DeepSeek 从 `max` 档的 33 分降至 `high` 档的 29 分、非推理模式降至 19 分；GLM-5.3 从 `max` 档的 32 分降至 `low` 档的 23 分，因此请务必按你实际愿意付费的推理强度进行评测。Muse Spark Open（25 分）目前仍是排名最高的美国开源权重模型，领先 Reflection 的 Beam 1.0 与 MBZUAI 的 K2 Horizon 375B（均为 18 分），并大幅领先两款 Inkling 模型。

**架构说明：** 新一代开源旗舰全部采用了非标准的注意力机制或 KV 方案：MiMo-V2.6-Pro 采用滑动窗口（Sliding-Window）加全局层；GLM-5.3-Flash 与 Qwen3.8-Flash-Next 采用线性注意力加稀疏注意力；Tencent Hy4 采用稀疏注意力；Ling-3.1-flash 采用混合线性 MoE（Hybrid Linear MoE，包含 63 层 KDA 线性注意力层与 9 层门控 MLA 层）；DeepSeek V4.1-Flash 采用因果编码器-解码器（Causal Encoder-Decoder），每 Token 全局 KV 仅 890 字节。教科书式的 KV 大小计算公式已不再能在不同模型间通用，因此请依据各模型卡估算显存容量（参见[KV Cache 与上下文缓存](../04-inference-optimization/02-kv-cache-and-context-caching.md)）。此外，投机解码（Speculative Decoding）头也开始直接内置于模型检查点中：包括 DeepSeek V4-Pro-0813 中的 DSpark，MiMo-V2.6、Qwen3.8-Flash-Next 与 Ling-3.1-flash 中的 MTP 头，以及与 Reflection Beam 1.0 配套的 DFlash2 草稿模型（Drafter）。

### Llama 4 家族 (Meta) - 2025 年 4 月

| 模型 | 参数量 | 上下文 | 架构 | 说明 |
|-------|------------|---------|--------------|-------|
| Llama 4 Scout | 17B 激活 / 16 专家，总计 109B（MoE） | 10M | 稀疏 MoE | 业界领先的 10M 上下文；Int4 量化下可装入单张 H100；据 Meta 公布超越了 Gemma 3 与 Gemini 2.0 Flash-Lite |
| Llama 4 Maverick | 17B 激活 / 128 专家，总计 400B（MoE） | 1M | 稀疏 MoE | 据 Meta 公布超越了 GPT-4o 与 Gemini 2.0 Flash；以一半的激活参数量达到与 DeepSeek V3 相当的性能 |
| Llama 4 Behemoth | 约 288B 激活，总计约 2T | - | 稀疏 MoE | 从未发布；Meta 已于 2026 年暂停该项目，如今其前沿模型以 Muse Spark 的名义闭源发布 |

**优势：**
- 首代采用混合专家（Mixture-of-Experts, MoE）架构的 Llama 模型
- 从底层原生支持多模态（文本、图像、视频输入）
- 权重以 Llama 4 社区许可证（Llama 4 Community License）开源在 Hugging Face 上；可通过 WhatsApp、Messenger、Instagram 上的 Meta AI 使用
- Scout 的 10M Token 上下文窗口在开源模型中处于业界领先水平

**注意事项：** 不存在 Llama 4 8B、70B 或 405B 版本。涉及稠密模型（Dense）的演算示例应使用 Llama 3.3 70B、Llama 3.1 405B 或当前在役的开源模型。快速推理托管商也在逐步下线 Llama：Groq 已在其免费版与开发者版上先后下线了 Llama 4 Scout（7 月 17 日）以及 Llama 3.3 70B 和 Llama 3.1 8B（8 月 16 日）。

### Llama 3.x 家族 (Meta) - 上一代

| 模型 | 参数量 | 上下文 | 许可证 | 说明 |
|-------|------------|---------|---------|-------|
| Llama 3.3 70B | 70B | 128K | Llama 3.3 | 仍被广泛部署；综合能力出色的通用模型 |
| Llama 3.1 405B | 405B | 128K | Llama 3.1 | 规模最大的 Meta 稠密模型；已被 Llama 4 取代 |

**说明：** Llama 3.x 仍在生产环境中使用，但得益于 MoE 架构，Llama 4 Scout/Maverick 能以更低的激活参数量提供更强的性能。

### DeepSeek 系列

| 模型 | 参数量 | 上下文 | 状态 | 备注 |
|---|---|---|---|---|
| **DeepSeek V4.1-Flash** | 552B 主干参数（763B 检查点）；预填充激活 8B，解码激活 16B（MoE） | 1M（最大输出 384K） | GA（正式版），2026 年 9 月 10 日 | MIT 许可证；API 名称为 `deepseek-flash`。采用全新的因果编码器-解码器（Causal Encoder-Decoder）架构：解码器的全局 KV 由编码器状态投影而来，结合 Compressed Sparse Attention 2 与 FP4 KV，使每个 Token 的全局 KV 仅为 890 字节（据 DeepSeek 称约为 V4-Flash 的 1/4）。支持原生图像输入；推理强度（Reasoning Effort）可调范围为 1-100。**API 定价：高峰时段每百万 Token $0.30 / $1.20，缓存命中 $0.006；非高峰时段半价。**自 10 月 17 日版本（V4.1-Flash-1017，MIT 权重）发布后，`deepseek-flash` 以不变的 Token 价格提供 1017 版本。AA v5.0.1 评分：max 模式 33 分（AA 标记为开源的已发布权重模型中的最高分），high 模式 29 分，非推理模式 19 分；max 模式测试消耗了 174M 输出 Token（对比中位数 99.3M），每项基准任务成本为 $0.60。 |
| **DeepSeek V4 Pro** | 总参数 1.6T / 激活 49B（MoE） | 1M | GA（构建版本 V4-Pro-0813） | 2026 年 4 月 24 日预览发布。在 1M Token 上下文下，计算量约为 V3.2 的 27%，内存占用约为 V3.2 的 10%。SWE-bench Verified 达 80.6%。NIST CAISI 评估（2026 年 5 月）将其定位为落后美国前沿模型约 8 个月。V4-Pro-0813（MIT 许可证，8 月 13 日）在检查点中捆绑了一个 DSpark 投机解码（Speculative Decoding）模块。**8 月 16 日起的 API 定价：高峰时段每百万 Token $1.32 / $3.96（缓存命中 $0.044），非高峰时段半价。**DeepSeek 于 9 月 10 日宣布 v4-pro 流量将自 9 月 14 日起路由至 V4.1-Flash，随后于 9 月 11 日“应用户需求”撤回该决定；截至 11 月 2 日，V4.1-Pro 尚未发布。 |
| DeepSeek V4 Flash | 总参数 284B / 激活 13B（MoE） | 1M | 已淘汰（Superseded） | 已被 V4.1-Flash 取代。旧模型名称 `deepseek-v4-flash` 和 `deepseek-v4-flash-vision-exp` 现均路由至 V4.1-Flash 并按其费率计费。8 月 16 日调价前价格为 $0.14 / $0.28。 |
| DeepSeek-V3.2 | 671B（MoE） | 128K | 上一代 | 通用模型；98% 缓存命中折扣（当时基准价为每百万 Token $0.28/$0.42）。在新构建中已被 V4 系列取代。 |
| DeepSeek-V3 | 671B（MoE，激活 37B） | 128K | 上一代 | 以极低的训练成本达到 GPT-4o 水平；开源权重。 |
| DeepSeek-R1 | 671B（MoE） | 128K | 推理模型 | 在数学与代码方面比肩 o1；首个开源推理模型。 |
| DeepSeek-R1-Distill | 7B 至 70B | - | 推理模型 | 蒸馏至更小尺寸的模型；高性价比推理。 |

**2026 年 11 月关键背景：** DeepSeek 已不再是无脑选的最廉价方案，且其价格现已取决于时段。8 月 16 日的调价将 V4 切换为高峰与非高峰计费：高峰时段为工作日（不含中国法定节假日）的 UTC 01:00-04:00 与 06:00-10:00，其余全部时间（包括周末）均享半价。V4.1-Flash 随后在 9 月 10 日下调了 Flash 价格，但在高峰时段其 $1.20 的输出价格仅与 GPT-5.6 Luna 持平，明显高于 GPT-6 Luna 的 $0.50。任何仍沿用 8 月前固定费率 $0.14 / $0.28 或 $0.435 / $0.87 的成本模型，都会产生约 2 倍至 4 倍的偏差。缓存命中折扣依然大幅领先（V4.1-Flash 约为 98%），因此安排在非高峰时段运行的缓存友好型批处理任务，仍是 DeepSeek 的优势所在。V4-Pro 在一天内先改道又撤回的经历是一个运维教训，而 10 月 17 日将 `deepseek-flash` 切换至新构建版本的做法则再次印证了这一点：务必锁定带日期的构建版本，并在端点开始提供其他版本服务时发出告警。同一天，DeepSeek 基于其自研搜索引擎开放了 **Search & Fetch API**，其中 Search 和 Fetch 均按每 1,000 次成功请求 $0.75 计费；数据驻留（Residency）审查必须将这些搜索查询视为发往 DeepSeek 的外流数据。此外，并发上限也限制了扇出（Fan-out）规模：`deepseek-flash` 为 2,500，`deepseek-v4-pro` 为 500。

### 月之暗面 Kimi 系列

| 模型 | 参数量 | 上下文 | 备注 |
|---|---|---|---|
| **Kimi K3** | 总参数 2.8T / 激活 104B（MoE） | 1M | 2026 年 7 月 16 日发布（7 月 27 日开源权重）。迄今为止规模最大的开源权重模型。常驻思考（Always-on Thinking），支持多模态。每百万 Token $3 / $15（缓存输入 $0.30）。**许可证：自定义 Kimi K3 License，而非 Modified MIT。** 过去 12 个月内营收（含关联方）超过 2,000 万美元的模型即服务（Model-as-a-Service, MaaS）运营商在商业使用前需另行签订协议；月活用户（MAU）超过 1 亿或月营收超过 2,000 万美元的产品必须在界面中展示“Kimi K3”；内部使用及月之暗面认证的推理合作伙伴可豁免。AA v5.0 未显示其评分（发布时引用的 57.1 及后来的 44 均来自不可比的旧版指数）。它在发布时成为首个登顶 WebDev Arena 的开源模型；在 10 月 27 日的 Arena 榜单中，它是 Text Arena 上排名最高的开源模型（第 19 名，1488 分），而 Kimi K3.1 Pro (Max) 则是 WebDev Arena 上排名最高的开源模型（第 9 名，初步评分 1695，仅次于 1810 分的 Claude Opus 5.5）。自 9 月 18 日起，它已上线 Amazon Bedrock，成为该平台上首个支持显式提示词缓存（Prompt Caching）的开源权重模型（至少 1,024 个 Token 后可设置 `prompt_cache_breakpoint`，缓存条目至少保留 30 分钟，缓存命中不计入输入 TPM 配额），其中跨区域全局配置（Global Cross-Region Profile）比美国配置便宜约 10%。 |
| **Kimi K3.1 Pro** | 总参数 2.8T / 激活 104B（MoE） | 1,048,576 | API 于 2026 年 10 月 23 日上线；**权重于 11 月 4 日发布**（`moonshotai/Kimi-K3.1-Pro`，公开且无门控限制，分 96 个分片，总计约 1.56 TB）。采用 MXFP4 权重与 MXFP8 激活值，并经过量化感知训练（Quantization-Aware Training）。推理强度支持 `low`、`high` 或 `max`（默认 `max`）；多轮工具调用必须返回 `reasoning_content`。月之暗面 API 定价为每百万 Token $2 / $10；`kimi-k3.1-pro-highspeed` 为 $4 / $20（月之暗面称速度提升 2-3 倍）。AA v5.0.1 评分为 46，位居开源权重模型榜首，尽管截至 11 月 6 日 AA 页面仍将其标为闭源。许可证：自定义 Kimi K3.1-Pro License（见下文）。 |
| **Kimi K2.6** | 总参数 1T / 激活 32B（MoE） | - | 2026 年 4 月 20 日发布。采用 Modified MIT 许可证。自 2026 年 10 月 31 日起不再向新注册的 Kimi API 用户开放；月之暗面计划于 2026 年 12 月底前下线全部 K2 系列模型，并引导用户迁移至 Kimi K3.1 Pro。支持原生视频输入；Agent Swarm 可扩展至 300 个子智能体与 4,000 个协同步骤。在 SWE-Bench Pro 上与 GPT-5.5 打平（58.6%）；SWE-bench Verified 约为 80.2%。 |
| **Kimi K2.7 Code** | 总参数 1T / 激活 32B（MoE） | 256K | 2026 年 6 月 12 日发布。基于 K2.6（Modified MIT）面向编程优化的构建版本，配备 MoonViT 视觉编码器。据称在月之暗面自有的 Kimi Code Bench v2 上比 K2.6 提升约 21.8%，同时思考 Token 减少约 30%（厂商自测基准）。API 定价约为每百万 Token $0.95 / $4.00（处于相同的 K2 退场路径：10 月 31 日起不对新用户开放，计划于 2026 年 12 月底前下线）。已被 K3 取代作为月之暗面旗舰模型。 |
| Kimi K2-Thinking-0905 | - | - | 首个在 AIME 2025 上达到 100% 正确率的模型（推理变体）。 |

**最适用于：** 长程智能体（Long-Horizon Agent）工作负载、视频理解，以及替代闭源前沿模型的开源权重智能体技术栈。

**将 K3 作为预训练替代方案：** Cognition 的 SWE-2（9 月 10 日发布，仅限 Devin 使用，无开源权重）是在 K3 基础上进行后训练（Post-Training）的，而 Fireworks 的 Ember-1（9 月 23 日发布，研究预览版，沿用 K3 的 $3 / $15 定价）同样基于 K3 构建，据厂商报告其消耗的 Token 比 K3 少约 40%。西方产品实验室如今直接采用开源底座并在 RL 与后训练阶段展开竞争，这使得底座模型的许可证变成了供应链条款：K3 的 MaaS 条款正是针对这类托管 API 而制定的。月之暗面随后于 **11 月 4 日发布了 Kimi K3.1 Pro 的权重**（距离 API 上线仅隔 12 天），采用自定义的 **Kimi K3.1-Pro License**：本质上是类 MIT 的授权许可，但附带两项条件。若被许可方及其关联方的 MaaS 业务在任意连续 12 个月内营收超过 2,000 万美元，商业使用前必须与月之暗面另行签署协议；而月活用户超过 1 亿或月营收超过 2,000 万美元的商业产品，必须在 UI 中展示“Kimi K3.1-Pro”。其中 MaaS 的定义在架构设计审查中颇具参考价值：向第三方提供对推理或微调的实质性控制（例如通过 API）属于 MaaS，而将能力嵌入特定功能或封装框架（Harness）中的终端用户产品，以及单纯转发至他人托管模型的服务则不属于。不向第三方暴露的内部使用，以及通过月之暗面官方产品或认证推理合作伙伴的使用，可豁免上述两项条件。它并非 MIT 许可证。

### 阿里巴巴 Qwen 系列

| 模型 | 参数量 | 许可证 | 备注 |
|---|---|---|---|
| **Qwen3.8-Flash-Next** | 总参数 125B / 激活 6B MoE，另加 51B N-gram 内存表与 4B MTP 模块 | Qwen Community License 1.0 | 2026 年 8 月 26 日发布。Qwen4 架构的早期预览版：每四层中有三层采用 Gated DeltaNet 线性注意力（Linear Attention），结合 Qwen Sparse Attention，并配备可驻留于主机 RAM 而非 HBM 的 N-gram 查找表。原生支持 262K 上下文，经 YaRN 可扩展至 1M；支持文本、图像与视频输入。**许可证：** 任何 MaaS 或 AI 编程/办公助手业务在商业使用前均需从 Qwen 获取单独授权，且无营收门槛；内部使用豁免。在 Qwen Cloud 上以 `qwen3.8-flash` 提供托管服务，定价为每百万 Token $0.15 / $0.47。 |
| **Qwen3.8-Max** | 总参数 2.4T / 激活 95B MoE | Qwen3.8-Max License（受限） | 2026 年 8 月 12 日发布；开源检查点为 Qwen3.8-2.4T-A95B。原生上下文 262K，可扩展至约 1,010,000。开源权重采用定制许可证，而非 Apache：月活用户超过 1 亿或月营收超过 2,000 万美元需进行署名标注；且 12 个月总营收超过 5,000 万美元的 MaaS 或 AI 工作助手（编程或办公）业务需向 Qwen 另行取得授权。开源检查点仅支持文本输入；API 版本则支持多模态。 |
| **Qwen3.8-Max-0902** | 同为 2.4T / 激活 95B | 仅限 API | 2026 年 9 月 2 日发布的后训练刷新版，无开源权重；在 Alibaba Model Studio（国际版）上定价为每百万 Token US$2 / $6，与 `qwen3.8-max` 相同。AA v5.0 评分为 34，高于除 Kimi K3.1 Pro（v5.0.1 评分为 46，11 月 4 日起开源权重）以外的所有开源权重模型，这正是停留在开源检查点所要付出的代价。开源检查点停留在 8 月 12 日的版本，使得自托管用户在数周内便落后于 API 模型：“开源快照，闭源迭代”。 |
| **Qwen3.8-27B** | 27B 稠密模型（Dense） | Apache 2.0 | 2026 年 8 月 14 日发布。既更宽松*又*模态更完整的产物：在开源 Max 检查点不支持图像和视频输入的情况下，它支持这两类输入。上下文 262K，可扩展至约 1M。采用稠密架构而非 MoE，使其成为实用的单 GPU 部署选择。AA v5.0 评分为 20（xhigh）。是 Ternary Bonsai 2 的底座模型；Groq 于 9 月 14 日将其 Qwen 服务层迁移至此模型。 |
| **Qwen 3.6 Max-Preview** | 约 1T MoE | 商业预览版 | 约于 2026 年 4 月 20-27 日发布。262K 上下文。据阿里巴巴称在六项编程基准测试中位居榜首。 |
| **Qwen 3.6-Plus** | - | - | 2026 年 4 月 2 日发布。强化编程能力。 |
| **Qwen 3.6-35B-A3B** | 35B / 激活 3B MoE | Apache 2.0 | 2026 年 4 月 16 日发布。开源权重主力模型。 |
| Qwen2.5-Coder-32B | 32B | Apache 2.0 | 上一代开源编程领军模型。 |
| Qwen2.5-72B | 72B | Apache 2.0 | 上一代多语言领军模型。 |
| Qwen2.5-7B | 7B | Apache 2.0 | 高效的自托管方案。 |

在同一系列中，最新发布的版本（Flash-Next）附带最严格的许可证，而更小的 27B 版本则拥有最宽松的授权。请务必逐一查阅每个检查点的 LICENSE 文件，不要仅凭系列名称做判断。截至 11 月 6 日，**Qwen4 尚未发布**：Qwen 的 Hugging Face 组织下最新的语言模型依然是 Qwen3.8-Flash-Next 及其 FP8 版本（8 月 24 日）。与会者曾报道阿里云 CTO 李飞飞（Feifei Li）于 10 月 29 日在阿姆斯特丹云栖大会（Apsara Amsterdam）上称“Qwen4 下周发布”（系参会者转述，未经厂商正式确认），但阿里巴巴尚未公布 Qwen4 的任何发布日期、模型卡（Model Card）或许可证，因此切勿围绕 Qwen4 权重做规划，也不要默认其会采用 Apache 2.0。

### Mistral 系列

| 模型 | 参数量 | 上下文 | 备注 |
|---|---|---|---|
| **Mistral Large 4** | 总参数约 1T / 激活 49B（计入嵌入层与输出层为 52B），MoE | 1M | API 预览版于 2026 年 10 月 6 日发布；**权重于 10 月 29 日开源**（`mistralai/Mistral-Large-4-1T-A52B`）。每百万 Token $0.70 / $2.10，缓存输入 $0.07。**许可证：Mistral Ecosystem Open-Weight License**，据此任何 MaaS 业务均需取得单独的商业许可，且无营收门槛。正式版将预览版中的 `None` 推理模式替换为 `Low`，因此现提供 Low、Medium 与 High 三档，且**默认值为 High**：此前要求无推理的预览版代码必须迁移至 low，而未显式设置推理强度则会增加 Token 消耗。AA 评分：High 模式 26 分，Medium 模式 23 分（10 月 29 日）。据 Mistral 称，Microsoft Foundry 是首个提供该模型的云平台；Mistral 同时报告其在 Terminal-Bench 4.0 上达到 41%（预览版为 28%），在 AA 的 Coding Agent Index 上达到 48%（厂商自测报告）。它是官方指定的 Medium 3.5 与 Large 3 替代模型。 |
| **Mistral Medium 3.5** | 128B 稠密模型 | 256K | 2026 年 4 月 29 日发布。将 Magistral（推理）+ Pixtral（视觉）+ Devstral 2（编程）融合为单一模型。SWE-Bench Verified 达 77.6%。每百万 Token $1.50 / $7.50。**许可证：Modified MIT，该协议撤销了全球月营收超过 2,000 万美元组织的一切权利**（包括衍生模型，此类组织需获取商业许可或使用 Mistral 托管 API）。已于 2026 年 10 月 31 日弃用，并将于 2027 年 4 月 30 日下线（迁移至 Large 4）。 |
| **Voxtral TTS** | 4B 开源权重 | 流式（streaming） | 2026 年 3 月 23 日发布，采用 CC BY-NC 4.0（非商业用途）。70ms 延迟，支持 9 种语言与 3 秒声音克隆。在 Mistral API 上，Voxtral TTS 26.03 已于 2026 年 10 月 31 日弃用，将于 2027 年 4 月 30 日下线，由 Voxtral TTS 3（自 10 月 20 日起公开预览）替代；该弃用政策适用于该 API 模型 ID。 |
| Mistral Large 3 | 675B（MoE，激活 41B） | 256K | 稀疏 MoE；发布时与最佳开源权重模型持平。API 定价每百万 Token $0.50 / $1.50。2026 年 10 月 31 日弃用，2027 年 4 月 30 日下线。迁移至 Large 4 会使价格上涨 40%。 |
| Mistral Small 4 | - | 256K | 指令遵循/推理/编程混合模型；2026 年 3 月发布。每百万 Token $0.15 / $0.60。 |
| Mistral 3 (14B/8B/3B) | 3B 至 14B | - | 统一家族：多语言、多模态，Apache 2.0。 |
| Mixtral 8x22B | 141B（MoE） | - | 上一代模型；在高吞吐场景下仍具实用价值。 |

Large 4 是 Mistral 自 Large 3 以来首个开源权重旗舰模型，且对于任何对外售卖推理服务的机构而言，其许可证是本章中最为严格的：Medium 3.5 的限制仅在月营收超过 2,000 万美元时触发，而 Large 4 要求任何 MaaS 业务都必须单独签订协议。La Plateforme 同时还托管提供 Z.ai 的 GLM 5.3（9 月 28 日正式上线；GLM 5.2 列定于 10 月 31 日在该平台下线），这意味着欧洲领先的“主权”提供商也在转售一家中国公司的开源权重模型。模型血统（Provenance）与托管司法管辖区（Hosting Jurisdiction）是两个截然不同的问题。

### Google Gemma 系列

| 模型 | 参数量 | 上下文 | 许可证 | 备注 |
|---|---|---|---|---|
| **Gemma 4 (31B dense)** | 31B | 256K | Apache 2.0 | 2026 年 4 月 2 日发布。支持 140 多种语言；原生视觉/音频理解；支持函数调用（Function Calling）。 |
| **Gemma 4 (26B-A4B MoE)** | 26B / 激活 4B | 256K | Apache 2.0 | 稀疏 MoE 变体。 |
| **Gemma 4 12B (Unified)** | 11.95B 稠密模型 | 256K | Apache 2.0 | 2026 年 6 月 3 日发布。无编码器多模态（Encoder-Free Multimodal）：原始图像块与音频波形通过轻量级线性层直接投影到 LLM 嵌入空间；支持文本、图像、音频及视频（逐帧）输入。提供官方 QAT int4 版本。笔记本电脑级本地多模态任务的理想默认选择。 |
| **Gemma 4 E4B** | 8B | 256K | Apache 2.0 | 适用于边缘端。 |
| **Gemma 4 E2B** | 5.1B / 激活 2.3B | 256K | Apache 2.0 | 最小变体；适用于移动端/嵌入式设备。 |
| **DiffusionGemma (26B-A4B MoE)** | 26B / 激活约 4B | 256K | Apache 2.0 | 2026 年 6 月 10 日发布。Google DeepMind 首个开源权重文本扩散模型（Text-Diffusion Model）；通过并行对 Token 块进行去噪，生成速度提升约 4 倍（单张 H100 上可达 1,000+ tokens/sec）。质量低于标准版 Gemma 4；面向低延迟与行内编辑（In-Line Editing）场景。 |

自 DiffusionGemma 以来，Google 未再发布新的 Gemma LLM，且 Gemma 5 尚未公布。

### 智谱 / Z.ai GLM 系列

| 模型 | 参数量 | 上下文 | 许可证 | 备注 |
|---|---|---|---|---|
| **GLM-5.3** | 总参数 744B / 激活 40B（MoE），与 GLM-5.2 同一底座 | 1M | GLM-5.3 License（MIT 外加安全审查条款） | 编程套餐（Coding Plan）于 2026 年 8 月 14 日上线；通用 API 于 8 月 18 日上线；**权重于 8 月 28 日如期开源（即 Z.ai 原定目标日期）**。全部性能提升均来自扩展后的后训练（Post-Training），而非重新预训练。该许可证除要求 12 个月总营收超过 100 亿美元的 MaaS 运营商在商业使用前必须通过 Z.ai 安全审查外，其余均与 MIT 一致，因此几乎所有团队实际获得的都是等效 MIT 的条款。API 定价为每百万 Token $1.40 / 缓存 $0.26 / 输出 $4.40。Amazon Bedrock 已于 10 月 5 日将其转为正式可用（GA，1M 上下文，最高 128K 输出，支持美国及全球配置文件），且 AWS 声明推理数据不会与模型提供商共享，因此被禁止直接调用中国厂商 API 的团队可以在 AWS 边界内运行该模型。AA v5.0.1 评分：max 模式 32 分，low 模式 23 分。NIST CAISI（9 月 17 日）称其为迄今发布的最具网络攻防能力（Cyber-Capable）的开源权重模型，仅落后美国前沿模型约四个月。 |
| **GLM-5.3-Flash** | 总参数 320B / 激活 18B（MoE） | 1M（最大输出 128K） | MIT | 2026 年 8 月 26 日发布，不含 GLM-5.3 的任何审查条款。首个原生多模态 GLM-5 模型，专为 GUI 观测与交互打造。采用混合线性与稀疏注意力（Z.ai 称注意力计算量比 GLM-5.3 降低 3.01 倍，KV Cache 缩小 4.44 倍）。每百万 Token $0.15 / $0.50，约为 GLM-5.3 价格的 1/9。AA v5.0 评分为 28。 |
| GLM-5.2 | 总参数 744B / 激活 40B（MoE） | 1M | MIT | 2026 年 6 月 13 日开放编程套餐访问；6 月 16-17 日开源权重。专为长程智能体编程（Agentic Coding）与工具使用而构建。报告 SWE-Bench Pro 达 62.1（在该基准上领先于 GPT-5.5 的 58.6）；系厂商自测报告。API 定价约为每百万 Token $1.40 / $4.40。已被 GLM-5.3 取代。 |

**最适用于：** 注重 1M 上下文与宽松许可证的开源权重智能体编程及长程工具调用场景。GLM-5.3-Flash 是 18B 激活参数级别下全新的默认自托管候选模型。基准测试宣称成绩请以独立榜单核验为准。

**安全窗口期并不等于安全保障。** 在 GLM-5.3 权重发布后的短短几天内，Hugging Face 上便出现了社区制作的“无审查（Uncensored）”及消融去限制（Abliterated）衍生版本，其中包括一个每月下载量约 22 万次的 GLM-5.3-Flash 构建版本。分阶段发布只能延后开源获取时间，却无法阻止权重在事后被剥离安全训练。

### Thinking Machines Inkling - 2026 年 7 月

| 模型 | 参数量 | 上下文 | 许可证 | 备注 |
|---|---|---|---|---|
| **Inkling** | 总参数 975B / 激活 41B（MoE） | 1M（通过该实验室的 Tinker API 为 64K 或 256K） | Apache 2.0 | 2026 年 7 月 15 日发布：Thinking Machines Lab 的首个公开模型，在 45T 文本、图像、音频与视频 Token 上预训练。SWE-Bench Verified 达 77.6%；发布时据 Artificial Analysis 评估为领先的美国开源权重模型，该实验室报告其安全评分与前沿模型看齐。提供针对 NVIDIA Blackwell 优化的 NVFP4 检查点。AA v5.0 评分为 12。 |
| **Inkling-Small** | 总参数约 266B / 激活 12B | - | Apache 2.0 | 完整权重于 2026 年 7 月 30 日发布（在早期预览检查点基础上进一步后训练），并附带 NVFP4 构建版本。支持文本、图像与音频输入。厂商报告 SWE-bench Verified 达 80.2%，反超其更大尺寸的同门模型。AA v5.0 评分为 13。 |

**重要意义：** 一家全新的美国实验室推出了领先的美系开源权重模型系列，明确将其定位为微调底座（Fine-Tuning Foundation）。Kimi K3 与 Inkling 在 7 月同一周内接连落地，使当月成为当时有史以来最强的开源权重发布月。但到了 11 月，两款 Inkling 模型在 AA v5.0.1 上均已落后于 Meta 的 Muse Spark Open（25 分）、Reflection 的 Beam 1.0 以及 MBZUAI 的 K2 Horizon 375B（两者均为 18 分），更大幅落后于中国领先模型（按权重可得性算，Kimi K3.1 Pro 为 46 分；在 AA 自有开源标签下，DeepSeek V4.1-Flash-1017 为 33 分，GLM-5.3 为 32 分），且自 7 月以来 Thinking Machines 再未发布任何新模型。

### Meta Muse Spark（闭源权重）- 2026 年 4 月战略转向

| 属性 | 详情 |
|---|---|
| 许可证 | **闭源权重** — Meta Superintelligence Labs 推出的首个专有闭源模型 |
| 能力 | 支持 Instant / Thinking / Contemplating 三种模式的多模态推理 |
| 发布时间 | 2026 年 4 月 8 日 |

**战略意义：** 这是 Meta 自初代 Llama 时代以来首个非开源模型，释放出一个信号：前沿级模型的研发可能需要闭源开发反馈闭环。Meta 同时因能力表现方面的顾虑暂停了 Llama 4 Behemoth 的发布，且 Behemoth 始终未能面世。开源与闭源的均势演变为双层格局：闭源前沿模型领跑，而开源权重模型通过蒸馏（Distillation）、RL 与生态迭代紧随追赶。4 月时业界普遍估计两者差距在 6 至 12 个月；到了 9 月，NIST CAISI 评估 GLM-5.3 在网络能力上落后美国前沿约 4 个月，而 AA v5.0.1 显示最强可调用闭源模型与 AA 标记为开源的最强模型之间相差 26 分（59 分对 33 分），若计入 11 月 4 日发布权重的 Kimi K3.1 Pro（46 分）则差距为 13 分。

**2026 年 7 月更新：** **Muse Spark 1.1** 于 7 月 9 日随 **Meta Model API** 公开预览版一同发布，这是 Meta 首个自助式付费 API：兼容 OpenAI 接口，定价为每百万 Token $1.25 / $4.25，约为竞争对手旗舰价格的四分之一。厂商自测基准在规模化工具调用（MCP Atlas 88.1）和专业工具调用（JobBench 54.7）方面领先。Meta 对 API 访问收费标志着其彻底告别开源权重 Llama 路线；既没有 Llama 5，Behemoth 也继续被搁置。

**2026 年 8 月更新：** **Muse Glimmer**（8 月 10 日）是 Meta 自 Llama 4 以来的首个开源权重模型，也是其迄今在开源模型上采用过的最宽松许可证（Apache 2.0）。它是一款面向常驻本地智能体任务的 30B 稠密多模态模型（适用于本地编程智能体、函数调用、LLM-as-a-judge），上下文长度为 131,072 个 Token；4-bit 量化后显存占用低于 20GB，可在单张 24GB 消费级 GPU 上运行。**Muse Spark 1.2** 与终端编程智能体 **Muse Code** 也同期发布，其中最引人注目的是 `muse-spark-1.2-contributor` 档位：定价仅为每百万 Token $0.10 / $0.20（标准版为 $1.25 / $4.25），条件是允许 Meta 使用你的 Prompt 与补全结果（Completions）进行训练。将数据换折扣（Data-for-Discount）作为一项明确公布的 API 定价档位实属首创，在任何人启用该档位前都值得先做出策略审批决策。

**2026 年 9 月更新：** **Muse Spark 1.3**（`muse-spark-1.3`，9 月 2 日）维持 $1.25 / $4.25 的定价（缓存输入 $0.15），并新增 1M Token 上下文，支持文本、图像、视频与 PDF 输入；contributor 档位（约 $0.10 / $0.20，流量可能被 Meta 使用）继续保留。`max` 档位此前因等待安全测试而以限量预览推出，现已列入标准（Standard）档位清单。AA v5.0 尚未显示其评分。该版本比 1.2 更加冗长：尽管每 Token 单价持平，但 The Decoder 测算其单任务成本为 $0.55（对比 1.2 的 $0.40），这清晰地说明了为何选型时应以单任务成本而非单 Token 成本为准。Meta 还于 9 月 8 日推出了 **Muse**，一款能够浏览网页并填写表单的消费级个人智能体。

**2026 年 10 月更新：** **Muse Spark Open**（10 月 15 日，`meta-models/Muse-Spark-Open-816B-A42B`）是 Meta 迄今最大的开源权重模型：总参数 816B / 激活 42B，1M 上下文，支持文本、图像、视频与音频输入。它采用 **Muse Model License** 而非 Apache：产品必须展示“Built with Muse Spark Open”，且过去 12 个月含关联方营收超过 2,000 万美元的 MaaS 运营商必须与 Meta 另行签订协议。AA v5.0.1 给予其 25 分，位居美系开源权重模型第一，比 DeepSeek V4.1 Flash 1017 低 8 分。Meta 的前沿模型依然保持闭源，因此开源产品线在设计定位上仍落后于闭源线。有两个运维细节需要注意：首先，该 Hugging Face 仓库需要人工审核批准，且会收集法定姓名、出生日期、国家/地区、所属机构、职位以及基于 IP 的地理位置，因此 CI 和新建集群无法在未经人工获批账号的情况下直接拉取权重——请提前做好镜像缓存（Mirror）；其次，它也有托管版本：Fireworks 在纯美国本土算力上提供其 Serverless 服务，定价为每百万 Token $1.25 / 缓存 $0.15 / 输出 $4.25（10 月 20 日博客公告），Microsoft Foundry 自 10 月 15 日起在托管算力上提供该模型，GroqCloud 也将其列为预览模型。该价格与闭源的 Muse Spark 1.3 完全相同，因此两者之间的取舍在于许可证与数据条款，而非成本。

三天前，Meta 发布了这条闭源前沿产品线：**Muse Wonder**（10 月 12 日，`muse-wonder-1.0`），在 Meta Model API 与 Muse Code 中定价为每百万 Token 输入 $4 / 缓存 $0.20 / 输出 $20，具备 1M Token 上下文，以及 Meta 宣称可操作浏览器、桌面和移动应用的计算机操作（Computer Use）能力。**Muse Wonder Full**（`muse-wonder-full-1.0`）则完全没有 API 定价：仅通过 Muse Code 订阅（每月 $50 和 $200 套餐）提供。Meta 声称其在个人与专业智能体任务上取得了最先进（SOTA）的效果，但发布时未公布任何基准测试数据。Artificial Analysis v5.0 在 max 推理强度下分别给予 Muse Wonder 43 分和 Muse Wonder Full 50 分。这带来两个架构设计上的影响：其一，Muse Wonder 的标价与 Opus 5.5 相同，但 AA 评分却低了 15 分，因此它主要凭 Meta 自有技术栈与计算机操作能力竞争，而非性价比；其二，Meta 最强的模型是订阅制产品，因此你的 API Eval 所评测到的并非 Meta 实际推出的最强模型。

### 小米 MiMo-V2.6 - 2026 年 9 月

| 模型 | 参数量 | 上下文 | 许可证 | 备注 |
|---|---|---|---|---|
| **MiMo-V2.6-Pro** | 总参数 1.02T / 激活 42B（MoE） | 1M | MIT | 2026 年 9 月 21 日发布，无门控限制权重。支持全模态输入（文本、图像、视频、音频）。包含 60 层滑动窗口（Sliding-Window）注意力加 10 层全局注意力，以及一个单次可预测 7 个 Token 的 5 层 MTP 投机草稿器（Drafter）。AA v5.0 评分 30，仅微弱落后于 DeepSeek V4.1-Flash-1017 和 GLM-5.3（32 分）。厂商报告 Terminal-Bench 2.1 达 89.9，DeepSWE v1.1 达 71.9。OpenRouter 定价每百万 Token $0.435 / $0.87。小米的 SGLang 部署配方通过 16 路张量并行（Tensor Parallelism）在两节点间提供服务。 |
| **MiMo-V2.6-Flash** | 总参数 309B / 激活 15B（MoE） | 1M | MIT | 发布日期与支持模态相同；可部署于单台 8-GPU 节点。OpenRouter 定价每百万 Token $0.14 / $0.28。 |

**重要意义：** 一家手机厂商在 9 月夺得了开源权重头名，并在 AA v5.0.1 上取得 30 分（仅比 DeepSeek V4.1-Flash-1017 的 33 分低 3 分，比 11 月 4 日发布权重的 Kimi K3.1 Pro 的 46 分低 16 分），同时其在 OpenRouter 上的定价恰好就是 DeepSeek 此前 V4 Pro 与 V4 Flash 的旧版标价，从而精准接手了 DeepSeek 在 8 月腾出的价格区间。

### 其他值得关注的开源权重系列（2026 年 11 月）

| 模型 | 发布时间 | 规模 | 许可证 | 备注 |
|---|---|---|---|---|
| **Tencent Hy4 preview** | 2026 年 8 月 28 日 | 770B / 激活 49B MoE | Apache 2.0（标准文本；无使用政策附录、营收门槛或地域限制排除条款） | 1M 上下文；采用 Gated DeepSeek Sparse Attention。厂商报告 SWE-Bench Pro 达 65.7。TokenHub 定价每百万 Token $0.834 / $2.501。标注为预览版，存在过度验证（Over-Verification）等已知问题。值得注意的原因在于该实验室 4 月的 Hy3 预览版许可证曾将欧盟、英国和韩国排除在外。完整版 **Hy4**（11 月 4 日）新增了图像输入和计算机操作能力，但目前仅限 API 访问（Tencent TokenHub、OpenRouter `tencent/hy4`）；腾讯表示权重与系统卡（System Card）随后发布，但尚未给出具体日期或许可证，AA v5.0.1 评分为 35 并将其标为闭源。Apache 2.0 条款仅适用于预览版检查点 |
| **MBZUAI K2 Horizon** | 2026 年 9 月 3 日 | 六款模型，从 0.9B 到 375B-A23B | Apache 2.0，附带训练数据、代码、中间检查点与训练日志 | 512K 上下文（0.9B 为 128K）。375B-A23B 在 AA v5.0 上评分达 18，高于 Inkling 与 Nemotron 3 Ultra。在血统溯源与数据污染审计方面是可完全复现的最佳系列 |
| **IBM Granite 4.2** | 2026 年 8 月 25 日 | 3B、8B、30B 稠密模型 | Apache 2.0 | 原生 128K 上下文，可扩展至 512K；支持 full、non-thinking 与 low-effort 模式；提供官方 FP8、MXFP4、NVFP4、GGUF 与 MLX 构建版本。满足“美国原产、Apache 协议、单 GPU 部署”需求的常见答案 |
| **IBM Granite Switch 4.1** | 2026 年 10 月 14 日（4.1.1 修订版 10 月 27 日） | 8B、30B | Apache 2.0 | 单一端点内打包了 Granite 4.1 底座模型、两个 aLoRA 适配器（用于安全检测的 guardian-core，以及用于对标注选项评分的 decision）和一个 470M Granite Speech 5.0 编码器；131,072 Token 上下文。其可选的 vLLM 后端依赖锁定在“>= 0.26.0, < 0.31.0”，低于本指南设定的 vLLM 0.32.0 安全基线——这是在 CI 中检查模型卡引擎版本锁定的具体理由 |
| **NVIDIA Nemotron 3 Ultra** | 2026 年 6 月 4 日 | 550B / 激活 55B | OpenMDW-1.1 | 并非 500B。AA v5.0 评分为 12。作为 NVIDIA 技术栈的开源默认首选，已被 Nemotron 3.5 Super VL（见下文）取代。其实验室竞赛编程变体（9 月 3 日）在非官方测试中利用从 Z.ai 的 GLM-5.2 蒸馏得到的轨迹（Traces）达到了 IOI 2026 金牌水平，表明如今蒸馏谱系已实现跨国界的双向流动。据报道 Nemotron 4 仍在训练中；NVIDIA 尚未公布发布日期 |
| **MiniMax-M3 / M3.1-Flash** | 2026 年 6 月 1 日 / 10 月 23 日 | 约 428B / 激活 23B（M3.1-Flash 模型卡数据） | MiniMax Community License（受限；详见许可对比表） | 1M 上下文，采用 MiniMax Sparse Attention。MiniMax-M3.1-Flash 权重于 10 月 23 日发布（AA v5.0：29 分）；完整版 M3.1 仍未开源 |
| **NVIDIA Nemotron 3.5 Super VL** | 2026 年 10 月 15 日 | 120B / 激活 12B，Mamba-2 与 Transformer 混合 MoE，带 MTP | OpenMDW-1.1 | 支持文本、图像及最长 2 分钟视频输入，上下文最高 1M；提供 BF16 与 NVFP4 检查点；vLLM v0.32.0 配方可在 4 张 H100 或 2 张 GB200 上运行。AA 评分 14（Nemotron 3 Ultra 为 12）；NVIDIA 报告的 NeMo Gym 评测结果包括 SWE-bench Verified 71.10 与 Terminal-Bench 2.1 60.67。全新 NVIDIA 技术栈开源默认首选：分数更高、支持多模态、仅需四张 H100 |
| **Reflection AI Beam 1.0** | 权重 2026 年 10 月 16 日发布 | 501.3B / 激活 23.4B，256 个专家 | Apache 2.0 | 1M 上下文，仅文本；提供 FP8、NVFP4 及 DFlash2 投机草稿器。AA v5.0.1 评分为 18，与 K2 Horizon 375B 并列，在美国开源权重模型中仅次于 Muse Spark Open 位居第二。Reflection 报告 SWE-bench Verified 达 81.6%，Terminal-Bench 2.1 达 80.1%（BF16，temperature 0.7）。它是 500B 规模下第二个无附加条件的 Apache 2.0 美系选项：属于基于许可证与血统溯源的选择，而非纯粹的能力选择 |
| **Ant Group Ling-3.1-flash-1019** | 2026 年 10 月（10 月 22 日完成评分） | 560B / 激活约 25B | MIT | 1M 上下文；混合线性 MoE，带 MTP。AA v5.0.1 评分为 30，与 MiMo-V2.6-Pro 持平，但其在基准测试上消耗了 240M 输出 Token（对比中位数 99.3M），因此决定性价比的是单任务成本，而非 AA 所列的 $0.30 / $0.90 标价 |
| **Nanbeige4.3-33B**（BOSS Zhipin） | 2026 年 10 月 24 日 | 33B 稠密模型 | Apache 2.0 | 上下文最高 524,288；10 月 31 日发布 FP8、INT8 与 INT4 版本。AA v5.0.1 评分为 20，在 xhigh 模式下与 Qwen3.8-27B 打平，但消耗了 160M 输出 Token（对比中位数 77.7M）；无公开 API。属于与 Qwen3.8-27B 同级的单 GPU Apache 协议替代方案，但单任务成本更高 |
| **Ricursive Ripple-65B Preview** | 2026 年 11 月 4 日 | 65B 稠密模型 | Apache 2.0 | 上下文最高 1M；在 12T Token 上预训练；无门控限制。厂商报告 Terminal-Bench 2.1 达 80.52，在其自家对比中超越了 Beam（80.1）与 Muse Spark Open（76.4）；AA 尚未对其评分。仅在独立第三方评分出炉后再纳入候选清单 |
| **Ant Group Ling-3.0-flash-VL / LLaDA2.2-mini** | 2026 年 9 月 4 日 / 9 月 5 日 | 124B / 激活 5.5B；16B / 激活 1.4B | MIT；Apache 2.0 | 前者为面向 GUI 智能体的视觉语言 MoE 模型，后者为支持 DELETE 与 INSERT 编辑 Token 及 128K 上下文的扩散语言模型（Diffusion LM） |
| **StepFun Step 5 Preview** | API 9 月 20 日；权重约 2026 年 10 月 15 日 | 600B / 激活 27B | StepFun Model License 1.0 | API 定价每百万 Token $1 / $2.70；AA v5.0 评分为 29。输出较为冗长：在 AA 早期测试集上消耗约 160M 输出 Token（对比中位数 81M），这抵消了其大部分单 Token 价格优势。该许可证限制营收超 2,000 万美元的 MaaS 业务及任何品牌硬件设备（手机、汽车、机器人），并将主要基于其输出训练的模型视为衍生模型 |

---

### 开放权重许可证的分化（2026 年 8 月至 11 月）

8 月是“开放权重（Open-Weight）”不再意味着单一含义的月份，9 月让这一趋势变得清晰，10 月则进一步收紧：受限许可证（gated licenses）收敛到了同一个触发条件——无论你销售的是推理服务还是 AI 助手；而 Mistral Large 4 则完全取消了营收门槛。许可证与基准测试成绩一样，都是核心的架构设计输入：

| 模型 | 发布时间 | 规模 | 许可证立场 | 许可证的实际约束 |
|------|----------|------|------------|------------------|
| **Mistral Large 4** | 10 月 29 日（权重） | 约 1T / 49B 激活 | Mistral Ecosystem Open-Weight License | 任何模型即服务（MaaS，Model-as-a-Service）业务都需要单独的商业许可，且不设营收门槛。这是旗舰级开放模型中最严格的 MaaS 限制，且适用于该系列中明确用于替代 Medium 3.5 和 Large 3 的版本 |
| **Kimi K3.1 Pro**（Moonshot） | 11 月 4 日（权重） | 2.8T / 104B 激活 | Kimi K3.1-Pro License | 类 MIT 授权；12 个月内营收超过 2000 万美元（US$20M）的 MaaS 业务需签订单独协议，其中 MaaS 指允许第三方对推理或微调拥有实质性控制权；月活用户（MAU）超过 1 亿或月营收超过 2000 万美元需在 UI 中标注“Kimi K3.1-Pro”；内部使用及认证合作伙伴豁免 |
| **Muse Spark Open**（Meta） | 10 月 15 日 | 816B / 42B 激活 | Muse Model License | 任何产品中均需标注“Built with Muse Spark Open”；12 个月内（含关联方）营收超过 2000 万美元的 MaaS 运营商需与 Meta 签订单独协议；内部使用以及将其集成到自有产品功能中可豁免。Hugging Face 仓库需人工审批方可访问，且不面向 18 岁以下个人开放 |
| **Step 5 Preview**（StepFun） | 权重约 10 月 15 日 | 600B / 27B 激活 | StepFun Model License 1.0 | 任意 12 个月内营收超过 2000 万美元的 MaaS 业务需签订单独协议，且任何对外暴露该模型的品牌硬件（手机、汽车、可穿戴设备、机器人）均需单独授权且不设营收门槛；MAU 超过 1 亿或月营收超过 2000 万美元需进行署名标注；主要基于其输出训练的模型均视为衍生模型 |
| **MiniMax-M3.1-Flash** | 10 月 23 日 | 约 428B / 23B 激活 | MiniMax Community License | 仅授予非商业用途权利；商业用途（依赖该模型的收费产品、包括云托管在内的 API 服务，以及微调衍生模型的商业部署）仅在满足以下条件时允许：年营收超过 2000 万美元需事先获得书面授权，其余商业用户需向 MiniMax 提交一次性通知，且所有商业用户均须展示“Built with MiniMax M3.1-Flash”。附录禁止包括任何军事用途在内的特定用途，且未明确规定内部使用豁免。完整版 M3.1 仍保持闭源 |
| **Qwen3.8-Flash-Next**（阿里巴巴） | 8 月 26 日 | 125B / 6B 激活 | Qwen Community License 1.0 | 任何 MaaS 或 AI 编程/办公助手业务在商业使用前均需单独许可，且不设营收门槛；内部使用豁免；MAU 超过 1 亿或月营收超过 2000 万美元需进行署名标注。比旗舰版许可证更严格 |
| **Qwen3.8-Max**（阿里巴巴） | 8 月 12 日 | 2.4T / 95B 激活 | 定制商业受限许可证 | 可免费使用、修改和转售，但 MAU 超过 1 亿或月营收超过 2000 万美元时需进行署名标注；若连续 12 个月内（含关联方）总营收超过 5000 万美元，运营模型即服务或 AI 工作助手（编程或办公效率类）业务需从 Qwen 获取单独许可 |
| **Kimi K3**（Moonshot） | 7 月 27 日（权重） | 2.8T / 104B 激活 | Kimi K3 License | 12 个月内营收超过 2000 万美元的 MaaS 运营商需签订单独协议；MAU 超过 1 亿或月营收超过 2000 万美元需进行署名标注；内部使用及认证合作伙伴豁免 |
| **Mistral Medium 3.5** | 4 月 29 日 | 128B 稠密 | 修改版 MIT | 采用一刀切的营收上限，而非 MaaS 触发条件：全球月营收超过 2000 万美元即完全不授予任何权利。Mistral API 已于 10 月 31 日弃用该模型（2027 年 4 月 30 日正式下线），但其权重仍适用该许可证 |
| **GLM-5.3**（Z.ai） | 8 月 28 日（权重） | 744B / 40B 激活 | GLM-5.3 License（MIT 附加审查条款） | 仅当 MaaS 运营商总营收超过 100 亿美元时，商业使用前才需接受安全审查；对几乎所有用户而言实质上等同于 MIT。权重在两周安全窗口期后于所述日期发布 |
| **Qwen3.8-27B**（阿里巴巴） | 8 月 14 日 | 27B 稠密 | Apache 2.0 | 无附加条件。这个较小尺寸的姊妹模型在许可证上更宽松，在模态覆盖上也比旗舰版更完整 |
| **Muse Glimmer**（Meta） | 8 月 10 日 | 30B 稠密 | Apache 2.0 | 无附加条件；Meta 迄今为止最宽松的开源许可证 |
| **Tencent Hy3** | 全球 8 月 5 日（模型 7 月 6 日） | 295B / 21B 激活 | Apache 2.0 | 完全宽松授权且无地域限制，推翻了 4 月预览版排除欧盟、英国和韩国的受限许可证 |
| **Tencent Hy4 preview** | 8 月 28 日 | 770B / 49B 激活 | Apache 2.0 | 无附加条件；采用逐字照搬的 Apache 原文，不含使用政策附录。仅适用于预览版检查点（checkpoint）：完整版 Hy4（11 月 4 日）目前尚无权重或许可证 |
| **MiMo-V2.6-Pro / Flash**（小米） | 9 月 21 日 | 1.02T / 42B；309B / 15B | MIT | 无附加条件 |
| **DeepSeek V4.1-Flash / V4.1-Flash-1017** | 9 月 10 日 / 10 月 17 日 | 552B 主干 | MIT | 无附加条件；1017 版本现已用于提供 `deepseek-flash` 服务 |
| **Ling-3.1-flash / -1019**（蚂蚁集团） | 2026 年 10 月 | 560B / 约 25B 激活 | MIT | 无附加条件 |
| **Beam 1.0**（Reflection AI） | 10 月 16 日（权重） | 501B / 23B 激活 | Apache 2.0 | 无附加条件 |
| **Nanbeige4.3-33B**、**Ripple-65B Preview** | 10 月 24 日 / 11 月 4 日 | 33B 稠密；65B 稠密 | Apache 2.0 | 无附加条件 |
| **GLM-5.3-Flash**（Z.ai） | 8 月 26 日 | 320B / 18B 激活 | MIT | 无附加条件；不含 GLM-5.3 的安全审查条款 |
| **K2 Horizon**（MBZUAI） | 9 月 3 日 | 0.9B 至 375B | Apache 2.0 | 无附加条件，并开放训练数据与代码 |
| **Ling-3.0-flash / tiny**（蚂蚁集团） | 8 月 5 日 / 8 月 11 日 | 124B / 5.1B 激活；7.9B / 1.3B 激活 | MIT | 无附加条件 |
| **Nemotron 3.5 Lightning / Super VL**（NVIDIA） | 8 月 11 日 / 10 月 15 日 | 30B / 3B 激活；120B / 12B 激活 | OpenMDW-1.1 | Linux Foundation 许可证，可免费用于商业用途 |
| **Qwen3.8-Max-0902**、**Tencent Hy4**（完整版） | 9 月 2 日 / 11 月 4 日 | - | 未发布权重 | 仅提供 API；在权重和许可证正式发布前，切勿围绕其做架构规划 |

对于任何基于开放权重构建系统的人来说，这带来三点启示。第一，**先读许可证，再看模型卡（Model Card）**：触发限制的条件几乎总是“你是否在销售推理服务或 AI 助手”，而这恰恰是许多团队（以及面试候选人）打算构建的业务；受限许可证可能让一个“开放”的旗舰模型完全无法用于该业务，而其较小尺寸的姊妹模型却毫无限制。第二，**分阶段发布已成为可行先例，闭源更新亦是如此**：Z.ai 先将 GLM-5.3 投入商用，保留权重经历两周安全窗口期后在预定日期如期发布；StepFun 的 Step 5 Preview 权重比其 API 晚约四周发布；Moonshot 的 Kimi K3.1 Pro 权重比其 API 晚 12 天（11 月 4 日）发布；而阿里巴巴的 Qwen3.8-Max-0902 更新版与完整版 Tencent Hy4 仍仅提供 API，因此切勿将产品路线图建立在尚未发布的权重之上。第三，**对你依赖的一切保留镜像**：NVIDIA 已同意以 129.3 亿美元收购 Hugging Face（9 月 3 日确认；尚未披露交割日期），一旦交易完成，主要的开放权重分发中心将归属于销售运行这些流水线所需 GPU 的同一家公司。务必在内部保留你所部署的精确权重和许可证文件的镜像；像 Muse Spark Open 这类需要人工审批 Hugging Face 账号的受限仓库，更使内部镜像成为 CI 和新建集群的强制要求。

### 小模型与端侧模型（2026 年 11 月）

| 模型 | 规模 | 上下文 | 许可证 | 说明 |
|------|------|--------|--------|------|
| **Nemotron 3.5 Bolt 74B-A9B 24GB**（NVIDIA） | 74B / 9B 激活 | 最高 256K | OpenMDW-1.1 | 10 月 15 日。通过 Star Elastic 从 Nemotron 3.5 Super VL 压缩为 24GB 打包检查点：专家层采用 IQ2-XXS（约每元素 2.06 bit），Mamba 层采用 NVFP4，Embedding 层与输出层采用 Q8_0，并通过量化感知蒸馏（Quantization-Aware Distillation）恢复精度。支持在 llama.cpp、Ollama、LM Studio 和 vLLM 上运行；面向 RTX PC、RTX Spark 笔记本及 DGX Spark。10 月 23 日随后推出了配套的 Bolt E4B 4GB |
| **Ling-3.0-tiny**（蚂蚁集团） | 7.9B / 1.3B 激活 | 256K | MIT | 真正意义上的笔记本电脑级智能体模型：在 8K 上下文下峰值内存约 8.3 GiB，在 M4 Pro MacBook 上以 FP8 精度运行可达 86-90 tok/s |
| **LFM2.5-2.6B**（Liquid AI） | 2.6B | 128K | 开放权重 | 专为端侧工具调用与多步规划而非闲聊打造；内存占用低于 2.5 GB，最低可在树莓派（Raspberry Pi）上运行 |
| **LFM2.5-VL-3B**（Liquid AI） | 3B | - | 开放权重 | 面向屏幕理解与 GUI 定位（GUI Grounding）的端侧视觉语言模型（8 月 12 日） |
| **Shieldstral 1.0**（Mistral） | 3B | 32K | Apache 2.0 | 策略自适应的**多模态**安全分类器（支持文本与图像，12 种语言）：审核策略在推理时以自然语言提供，因此变更策略无需重新训练。可在单张 16GB GPU 上运行 |
| **Muse Glimmer**（Meta） | 30B 稠密 | 131K | Apache 2.0 | 4-bit 量化下低于 20GB；面向常驻运行的本地智能体 |
| **Gemma 4 12B Unified**（Google） | 11.95B 稠密 | 256K | Apache 2.0 | 无编码器（Encoder-free）多模态模型（文本、图像、音频、视频帧）；提供官方 QAT int4 构建版本 |
| **Granite 4.2 3B / 8B**（IBM） | 3B、8B 稠密 | 128K（可扩展至 512K） | Apache 2.0 | 提供官方 FP8、MXFP4、NVFP4、GGUF 和 MLX 构建版本 |
| **K2 Horizon 0.9B / 3.7B / 7B**（MBZUAI） | 0.9B 至 7B | 128K（0.9B）、512K | Apache 2.0 | MBZUAI 表示 0.9B 版本小到足以运行在智能手表上；发布时即提供 GGUF 构建版本 |
| **Ternary Bonsai 2 27B**（PrismML） | 27.36B，1.72 bits/weight | 262K | Apache 2.0 | 基于 Qwen3.8-27B 衍生。文件体积仅 5.95 GB，而 FP16 约需 54 GB；PrismML 报告其在 14 项思考模式基准测试中达到 FP16 质量的 98.2%。需要使用 PrismML 的 llama.cpp 和 MLX 分支版本（原版 llama.cpp 无法加载） |
| **Needle 3**（Cactus Compute） | 121M | - | Apache 2.0 | 端侧工具调用、结构化提取与 Embedding，约 2 bits/weight 下文件仅 8-29 MB |
| **Apple Foundation Models 3（端侧）** | 3B 稠密；20B 稀疏（激活 1-4B） | - | 操作系统内置 | 20B Core Advanced 模型将完整权重保存在 NAND 闪存中，仅将选中的专家加载到 DRAM 中；随 iOS 27 周期发布 |

核心转变在于：小模型梯队不再比拼闲聊质量，而是开始竞争**工具调用、规划与屏幕定位**——这正是本地智能体真正需要的能力。9 月新增了两种与硬件紧密相关的模式：将 27B 推理模型塞进约 6 GB 的原生三值（ternary-native）权重，以及将大部分模型留在 DRAM 之外的闪存常驻 MoE（flash-resident MoE）。10 月又新增了第三种：NVIDIA 的 Bolt 将总参数 74B 的 MoE 打包进 24GB 检查点，这意味着“70B 级模型大约需要 40GB 显存”的经验法则不再成立。这三项变化共同改写了[端侧与边缘部署](../04-inference-optimization/09-on-device-and-edge-deployment.md)中的容量估算公式。

---

## 专用模型

### 编程（2026 年 11 月）

SWE-bench Verified 和公开的 SWE-Bench Pro 划分集已趋于饱和（Opus 5 在 Pro v2 公开集上得分为 99.4%，而在私有集上为 81.6%），因此请引用 Terminal-Bench 4.0 和 SWE-Bench Pro v2 私有集数据，并注明思考强度（effort）与运行框架（runner）。

| 模型 | 定位 | 实证依据 |
|------|------|----------|
| **Claude Opus 5.5** | $4/$20 价位的默认智能体编程首选 | 在 Terminal-Bench 4.0 排行榜位居第一，得分 64.85%（max；tbench.ai，10 月 6 日录入）；Anthropic 自测在 xhigh 下达 66.4%（厂商披露）；自 2.1.280 起成为 Claude Code 默认 Opus 模型 |
| **Claude Sonnet 5.5** | $2/$10 价位的主力编程模型 | 在 Terminal-Bench 4.0 排行榜位居第二，得分 61.82%（max）；Anthropic 自测达 70.6%（厂商披露）；自 2.1.284 起成为 Claude Code 默认 Sonnet 模型 |
| **GPT-6 Astra** | OpenAI 的能力上限 | Terminal-Bench 4.0 max 下 58.18%（排行榜），与 GPT-6.1 Sol 并列；每个编程任务的 Token 消耗约为 GPT-5.6 Sol 的三分之一（AA） |
| **Claude Fable 5.1** | Claude 侧的能力上限 | Terminal-Bench 4.0 max 下 57.88%（排行榜）；Anthropic 自测为 55.8% |
| **GPT-6.1 Sol** | OpenAI 的 $2/$10 默认编程模型 | Terminal-Bench 4.0 58.18%（排行榜），以五分之一的官方挂牌价追平 Astra；自 rust-v0.159.1（9 月 29 日）起成为 Codex CLI 默认模型；AA v5.0 55（max） |
| **GPT-6.1 Terra** | OpenAI 的 $1/$5 中端档位 | AA v5.0 在 max 下为 51，但在默认的 `medium` 下仅为 38；务必按照你实际付费使用的思考强度进行测试 |
| **Gemini 3.8 Flash** | 性价比最高的准前沿编程模型 | 在 DeepSWE v1.1 上以约 74% 并列，单任务成本 $2.36（对比 Astra xhigh $4.43、Opus 5 max $11.84）；SWE-Bench Pro v2 私有集 211/272 |
| **Claude Opus 5** | 上一代 Claude 旗舰 | SWE-Bench Pro v2 私有集 222/272（81.6%），为 Scale 公布的最高私有集分数；Terminal-Bench 4.0 xhigh 下 53.94% |
| **Grok 4.7** | Cursor 原生选项 | Terminal-Bench 4.0 xhigh 下 37.58%（排行榜）；已覆盖所有 Cursor 订阅方案 |
| **Kimi K3** | 最大的开放模型 | SWE-Bench Pro v2 私有集 214/272；定制许可证对 MaaS 用途设限 |
| **Claude Haiku 5.5** | 低成本编程子智能体 | Terminal-Bench 4.0 39.2%（Anthropic 披露），定价 $0.10/$0.50；需将每次请求控制在 100K Token 以内，否则按 5 倍计费 |
| **GLM-5.3 / GLM-5.3-Flash** | 开放权重智能体编程 | GLM-5.3 在 SWE-Bench Pro v2 私有集达 211/272；Flash 采用 MIT 许可证，定价 $0.15/$0.50 |
| **Kimi K3.1 Pro / DeepSeek V4.1-Flash-1017 / MiMo-V2.6-Pro** | 综合表现顶尖的开放模型 | AA v5.0.1 分别为 46、33 和 30；K3.1 Pro 权重自 11 月 4 日起在受 MaaS 限制的定制许可证下发布，另外两款为 MIT 许可证 |

### 推理与数学

| 模型 | 策略方法 | 最适用场景 |
|------|----------|------------|
| **GPT-6 Astra** | 思考强度 `low` 至 `max`，不支持 `none` | ARC-AGI-3 在 ARC Prize 标准评测框架下达 62.7%（max，$26,098），在 Provider Adapter 框架下达 99.9%（high，$18,817）；无工具条件下 HLE-Diamond 达 59.9%，对比 Opus 5.5 为 54.6% |
| **Claude Opus 5.5 / Fable 5.1** | 始终开启自适应思考（Adaptive Thinking） | Anthropic 带工具版 HLE：Opus 5.5 为 67.7%，对比 Astra 为 57.2%（厂商披露）。而在带工具的 HLE-Diamond 上排名反转（Astra 82.9%，Opus 5.5 73.9%），因此应按你的任务匹配对应评测集 |
| **Gemini 4 Argon** | 思考模型（输出价格已包含思考 Token） | AA v5.0 50（high）；12 月 1 日起按 $4/$20 做预算规划 |
| **Gemini 3.1 Pro Deep Think** | 持续思维链（Sustained CoT） | 基于预览版 Pro 模型的科学研究推理 |
| **DeepSeek V4.1-Flash** | 1-100 思考强度旋钮（Effort dial） | 峰值时段 $0.30/$1.20 的开放（MIT）推理模型；AA v5.0.1 在 max 下为 33，在 high 下为 29，因此需按实际提供的思考强度核算价格 |
| **DeepSeek-R1** | 基于 RL 的思考 | 历史开放推理基线模型 |
| **Grok 4.3 (DeepSearch)** | 联网增强推理 | 需要实时信息的研究型任务 |

GPQA Diamond 已趋于饱和（Astra 约 96%），因此不再能有效区分前沿模型。

### 长上下文（1M+）

| 模型 | 上下文窗口 | 超出阈值后的计费方式 |
|------|------------|----------------------|
| **Llama 4 Scout** | 10M | 自托管；行业领先的开放权重上下文窗口 |
| **Claude Opus 5.5 / Sonnet 5.5 / Fable 5.1** | 1M | Claude 4.6 及后续版本在 1M 以内统一费率，包括快速模式（fast mode） |
| **Claude Haiku 5.5** | 1M | 例外情况：Prompt 超过 100K Token 后整次请求按 5 倍计费（$0.50 / $2.50），且缓存命中的 Token 也计入该阈值 |
| **GPT-6 Astra / Sol / Luna，GPT-6.1 Sol / Terra** | 1.05M | 输入超过 272K 后整次请求按长上下文费率计费（输入 2 倍，输出 1.5 倍） |
| **Gemini 4 Argon** | 1,048,576（输入与输出共享） | 无 Prompt 长度阶梯定价；输出默认上限为 65,536，仅在超长解码（long decode）时才会接近 1M |
| **Gemini 3.8 Flash / 3.1 Pro Preview** | 约 1M 输入 | 3.1 Pro Preview 在输入超过 200K 后调整为 $4/$18 |
| **Grok 4.7** | 500K | Prompt 一旦达到 200K，所有 Token 费用翻倍 |
| **MiMo-V2.6、GLM-5.3、DeepSeek V4.1-Flash、Hy4 preview** | 1M | 开放权重；不同架构的每 Token KV Cache 显存开销相差数个数量级 |

---

## Embedding 模型

### API Embedding 模型（2026 年 11 月）

| 模型 | 最大输入 | 每 1M 成本 | 说明 |
|------|----------|------------|------|
| OpenAI text-embedding-3-large | 8,192 | $0.13 | 保持不变；OpenAI 在 2026 年未发布新的 Embedding 模型，也不存在“text-embedding-4” |
| OpenAI text-embedding-3-small | 8,192 | $0.02 | 成本最低的主流 API 选项 |
| Voyage voyage-4-large / voyage-4 / voyage-4-lite | 32K | $0.12 / $0.06 / $0.02 | 2026 年 1 月 15 日发布；三种尺寸共享同一套向量空间 |
| Voyage voyage-context-4、voyage-code-4 | - | $0.12 | voyage-code-4 相比 voyage-code-3 提升 +27.54%（厂商披露） |
| Cohere embed-v5.0-pro / embed-v5.0-fast | 128K | $0.12 / $0.08 | 2026 年 9 月 30 日发布；共享同一套向量空间 |
| Google gemini-embedding-2 | - | 见 Google 定价页面 | 2026 年 4 月稳定版；多模态。替代 text-embedding-004（已于 2026 年 1 月 14 日关停） |

本表过去列出的 MTEB 分数是 2024-25 年的旧数据，无法与当前模型横向对比。建议优先参考 RTEB（专注于检索、包含私有评测集），并在你自己的语料库上运行 Eval。

### 开源 Embedding 模型

| 模型 | 维度 | 最大 Token 数 | MTEB（旧版） | 说明 |
|------|------|---------------|--------------|------|
| Nemotron 3 Embed 8B / 1B（NVIDIA） | - | - | - | 2026 年 7 月 16 日，OpenMDW-1.1；RTEB 多语言榜第一，得分 78.5（厂商披露） |
| pplx-embed-v2-context-9b-preview（Perplexity） | - | - | - | 2026 年 9 月 25 日预览版；切勿将其向量与后续正式版混用 |
| EmbeddingGemma 2（Google） | - | - | - | 2026 年 10 月，740M 参数，Apache 2.0；将文本、图像、视频和音频映射到同一向量空间 |
| BGE-large-en-v1.5 | 1024 | 512 | 63.9 | 经过指令微调 |
| E5-mistral-7b-instruct | 4096 | 32768 | 66.6 | 指令遵循能力强 |
| Nomic-embed-text-v1.5 | 768 | 8192 | 62.3 | 长上下文，开源 |
| GTE-Qwen2-7B | 3584 | 32K | 72.1 | 2024 年强力的开源基线 |

### Embedding 选型指南

| 需求 | 推荐方案 | 原因 |
|------|----------|------|
| 最佳质量 | voyage-4-large 或 embed-v5.0-pro，并在自有语料库上验证 | 当前旗舰级 API；应以 RTEB 为基准，而非仅看 MTEB |
| 高性价比 | voyage-4-lite 或 text-embedding-3-small | $0.02/1M |
| 自托管 | Nemotron 3 Embed 8B | 开放许可证（OpenMDW-1.1）；RTEB 多语言榜领先（厂商披露） |
| 长文档 | embed-v5.0（128K）或 voyage-4（32K） | 更长的输入窗口 |
| 多语言 | Nemotron 3 Embed | RTEB 多语言榜领先（厂商披露） |
| 多模态 | gemini-embedding-2 | 单一模型支持多模态输入 |

关于如何评测 Embedding 模型，请参阅[Embedding 与向量空间](../01-foundations/05-embeddings-and-vector-spaces.md)。

---

## 模型选型框架

### 决策树

```
你的首要约束是什么？

├── 成本 → 使用更小模型，考虑开源方案
│   ├── 对成本极度敏感 → GPT-6 Luna（$0.10/$0.50）、Claude Haiku 5.5（100K Token 以下 Prompt 同价）、Gemini 3.8 Flash（按 2027 年价格做预算）、DeepSeek V4.1-Flash（谷时时段）
│   └── 中等预算 → GPT-6.1 Terra（$1/$5）、Claude Sonnet 5.5、GPT-6.1 Sol（$2/$10）、Muse Spark 1.3
│
├── 质量 + 推理 → 使用前沿模型
│   ├── 最高推理能力 → Claude Fable 5.1、GPT-6 Astra（xhigh/max）、高思考强度下的 Claude Opus 5.5
│   └── 编程 + 推理 → Claude Opus 5.5（首选起点）、Claude Sonnet 5.5、GPT-6.1 Sol
│
├── 延迟 → 使用快速模型或付费加速档位
│   ├── 交互式且低成本 → GPT-6 Luna、低思考强度的 Claude Haiku 5.5、低思考档位的 Gemini 3.8 Flash、`none` 思考强度的 GPT-6.1 Terra
│   └── 前沿质量且更快 → Opus 5.5 快速模式（$8/$40）、GPT-6 Astra Fast（2 倍）或 Ultrafast（6 倍）
│
├── 自托管 → 使用开放模型（先读许可证）
│   ├── 极致能力 → Kimi K3.1 Pro（2000 万美元以上受 MaaS 限制）、DeepSeek V4.1-Flash-1017（MIT）、GLM-5.3（MIT 并在 100 亿美元以上附加审查）、MiMo-V2.6-Pro（MIT）；Mistral Large 4 限制一切 MaaS 用途
│   ├── 均衡之选 → GLM-5.3-Flash（MIT）、Tencent Hy4 preview（Apache 2.0，仅限预览检查点）、Qwen3.8-27B（Apache 2.0）
│   └── 边缘/移动端 → Gemma 4 12B 或 E4B、Granite 4.2 3B/8B、K2 Horizon 0.9B-7B
│
└── 隐私 → 自托管、ZDR（零数据保留）或数据驻留固定端点
    └── Opus 5.5 和 Sonnet 5.5 支持 ZDR；Fable 5.1 需额外审批；数据驻留费用约高出 10%
```

### 语义路由（Semantic Routing）

静态决策树正逐步被**语义路由器（Semantic Routers）**取代：
- **工作原理**：用一个小巧快速的 Embedding 模型将查询向量化。如果命中“已知简单”聚类，则路由至低成本模型（GPT-6 Luna、100K Token 以下 Prompt 的 Claude Haiku 5.5、Gemini 3.8 Flash、谷时时段的 DeepSeek V4.1-Flash）。中间聚类交由 GPT-6.1 Terra 或 Sonnet 5.5 处理。如果命中“智能体/逻辑”聚类，则路由至更高思考强度的 Claude Opus 5.5 或 GPT-6.1 Sol，并将 Fable 5.1 或 GPT-6 Astra 留给前者依然失败的请求。
- **优势**：无需硬编码规则即可实现自动化成本优化。
- **实现方式**：`semantic-router`（Python）、vLLM Semantic Router 等工具，或基于 Weaviate/Pinecone 自定义分类器。

**2026 年 9 月和 10 月给路由器带来的变化：**
- **Prompt 长度已成为各主流厂商的定价输入变量。** 一旦 Prompt 超过 100K Token，Claude Haiku 5.5 会将整次请求按 5 倍计费（缓存读取同样计入）；OpenAI 在输入超过 272K 后按长上下文费率计费；xAI 在 Prompt 达到 200K 后将所有 Token 费用翻倍；其余 Claude 4.6 及后续模型在 1M 以内保持统一费率。务必使用目标模型的分词器（Tokenizer）测量 Prompt 长度，并按价格而非仅按窗口大小来路由长 Prompt。
- **速度已成为独立档位，而非特定模型属性。** OpenAI Fast（2 倍）与 Ultrafast（在 Astra 和 GPT-6.1 Sol 上为 6 倍）、Claude 快速模式（Opus 5.5 定价 $8/$40，已于 10 月 15 日结束预览转正）以及 Gemini Priority（约 1.8 倍），意味着延迟 SLO 会映射到每条路由上的速度档位。
- **Claude 上的对话状态与模型绑定。** 如果降级回退链（Fallback Chain）将 Claude 5.5 或 Fable 5.1 的对话重放到另一个模型，会丢失其中的推理块（reasoning blocks），而改写思考块之前的历史记录会直接触发 400 错误。务必在对话轮次边界进行回退，并保持历史记录仅追加（append-only）。
- **安全拒绝属于路由事件。** Fable 5.1 的安全拒绝会以 HTTP 200 且 `stop_reason: "refusal"` 的形式返回；应通过 `fallbacks: "default"` 或自定义重试逻辑处理，同时请记住，标注为“带回退（with fallback）”的基准测试分数已经把这类路由计入其中。
- **模型 ID 并不能锁定行为。** 9 月 25 日，GPT-6 Sol 和 Luna 在相同 ID 下改变了行为；10 月 8 日，Google 将 `gemini-3.7-flash` 路由至 3.8 Flash，并将 `gemini-3.5-flash` 路由至 3.6 Flash；10 月 17 日，`deepseek-flash` 切换到了新构建版本；已退役的 xAI 别名会按 `grok-4.3` 的费率重定向至该模型；Codex CLI 和 Claude Code 也在小版本更新中更换了默认模型；自 12 月 1 日起，Google 将 `gemini-2.5-pro` 路由至 3.8 Flash，并将 `gemini-2.5-flash` 路由至 3.5 Flash-Lite；xAI 目前也开始用低质量的 2.0 档位来响应 `grok-imagine-image-pro` 请求。务必核验实际提供服务的模型，对变更配置告警，并在厂商发布变更日志（changelog）事件后重新运行 Eval。
- **SDK 升级会改变 API 契约。** Anthropic 的八个全新 SDK 与 CLI 主版本均发送 API 版本 `2026-10-21`，该版本会在所有模型上拒绝采样参数（sampling parameters）。务必按路由固定 SDK 主版本和 API 版本，并像对待模型迁移一样慎重地升级它们。
- **受控访问是请求级字段。** OpenAI 的 `access_programs.cyber`（可选 `standard`、`daybreak_blue`、`daybreak_red`）决定了每次请求的拒答处理策略，且其默认值随 `gpt-6.1-terra` 一同发生了变化。路由器若在切换模型时不显式设置该字段，可能会改变拒答行为或直接触发 400 或 403 错误。

---

## 主权 AI 与数据驻留（Sovereign AI and Data Residency）

**2026 年的监管现实：**
企业必须遵守 GDPR（欧盟）、DPDPA（印度）、沙特阿拉伯 PDPL 以及各行业监管规范。“主权 AI（Sovereign AI）”现已成为一个独立的产品品类。

| 解决方案 | 提供方 | 适用场景 |
|----------|--------|----------|
| **Azure Government/Sovereign** | Microsoft | 覆盖 40 多个区域的专用基础设施；通过美国政府 / 欧盟 NIS2 合规审批 |
| **AWS Sovereign Cloud** | Amazon | 物理隔离的 VPC；符合 GDPR 要求的欧盟区域 |
| **Google Distributed Cloud** | Google | 物理断网（Air-gapped）本地化部署 Gemini |
| **固定数据驻留的 API 端点** | Anthropic（`inference_geo: "us"`，Claude 4.6 及后续版本按 1.1 倍计费，且会与 Haiku 5.5 超过 100K 的加价叠加）、OpenAI（区域端点，2026 年 3 月 5 日及之后发布的模型加价 10%）、Bedrock 与 Google Cloud 区域级 Claude、Bedrock 区域级 GPT-6 Astra、Mistral EU（各自约加价 10%）。在 Google Cloud（Google 托管）上，单区域端点仅支持 Claude Sonnet 4.6 及更早版本；Opus 5.5、Sonnet 5.5、Haiku 5.5 和 Fable 5.1 必须使用全球端点或 `us`/`eu` 多区域端点（比全球高 10%），因此该平台上的数据驻留是地理大区级别而非单区域级别 | 无需自托管即可实现数据驻留，并以公开价目表的形式按项计费 |
| **私有部署 Llama 4 / 3.3** | Meta（自托管） | 最高级别的数据主权；开放权重（Llama 4 MoE 或 3.3 稠密模型） |
| **宽松协议开放权重（自托管）** | Z.ai GLM-5.3-Flash、Tencent Hy4 preview、Xiaomi MiMo-V2.6、IBM Granite 4.2 | MIT 或 Apache 2.0 权重；数据完全不离开自有基础设施 |
| **DeepSeek（自托管）** | DeepSeek（MIT 权重） | 开放权重；数据完全不离开自有基础设施 |
| **Mistral Large 3（自托管）** | Mistral（Apache 2.0） | 675B MoE；开放权重；强大的多语言能力。其 API 将于 2027 年 4 月 30 日下线，而替代它的 Large 4 权重带有 MaaS 授权限制 |

**权衡考量**：专用的主权云通常按合同议价，且往往比标准区域更贵；而各大主流 API 上的按请求数据驻留现已标明约为 10% 的溢价。建议按租户核算数据驻留成本，仅将受驻留约束的流量路由至固定地理大区。在受监管架构设计中，还有两个最新细节值得关注：Mistral 的欧盟平台现已提供 Z.ai 的 GLM 5.3 服务，因此模型来源（model provenance）与托管司法管辖区（hosting jurisdiction）是两个相互独立的问题。此外，前沿模型的零数据保留（ZDR，Zero Data Retention）如今也提供了监控选项：Anthropic 的企业级前沿安全保障（Enterprise Frontier Safeguards，9 月 1 日发布，并于今秋分阶段上线）允许客户选择将滥用监控数据保留在自己的云账户中、使用客户自管密钥（CMK）加密，并采用全自动审查；OpenAI 也于 8 月 19 日开始面向部分客户预览私密安全处理（Private Safety Processing）。

### 规模化成本对比（2026 年 11 月）

假设每日 100 万次请求，每次 1K 输入 + 500 输出 Token，按标准档位官方挂牌价计算，不使用缓存：

| 模型 | 日输入成本 | 日输出成本 | 月总成本 |
|------|------------|------------|----------|
| GPT-6 Astra | $10,000 | $25,000 | $1,050,000 |
| Claude Opus 5.5 | $4,000 | $10,000 | $420,000 |
| Gemini 4 Argon（12 月 1 日起） | $4,000 | $10,000 | $420,000 |
| Meta Muse Wonder | $4,000 | $10,000 | $420,000 |
| Gemini 3.1 Pro Preview | $2,000 | $6,000 | $240,000 |
| Claude Sonnet 5.5 | $2,000 | $5,000 | $210,000 |
| GPT-6 Sol / GPT-6.1 Sol | $2,000 | $5,000 | $210,000 |
| Gemini 3.8 Flash（2027 年 1 月 1 日起） | $1,500 | $3,750 | $157,500 |
| Grok 4.7 | $2,000 | $3,000 | $150,000 |
| GPT-6.1 Terra | $1,000 | $2,500 | $105,000 |
| Muse Spark 1.3 | $1,250 | $2,125 | $101,250 |
| Gemini 3.8 Flash（首发价，截至 12 月 31 日） | $750 | $1,875 | $78,750 |
| DeepSeek V4.1-Flash（全天按峰值计费） | $300 | $600 | $27,000 |
| GPT-6 Luna / Claude Haiku 5.5 | $100 | $250 | $10,500 |

如何解读这张表：
- **单任务成本（Cost per task）比单 Token 成本更关键。** 冗长输出的模型会吞噬其单价优势（Muse Spark 1.3 每任务 $0.55，对比 1.2 为 $0.40；Step 5 Preview 在 AA 测试集上的输出 Token 约为中位数的两倍），而 Token 效率高的模型则会缩小看似存在的价差（Astra 每个编程任务消耗的 Token 约为 GPT-5.6 Sol 的三分之一）。在采信本表之前，务必在你的实际工作负载上实测单任务 Token 消耗量。
- **缓存会重新洗牌。** 当使用缓存的系统 Prompt 时，大多数模型的缓存读取成本为 0.1 倍，Opus 5.5、Sonnet 5.5、GPT-6.1 Sol 和 GPT-6.1 Terra 为 0.05 倍，而 Fable 5.1 低至 0.025 倍，因此具体到每个模型的盈亏平衡点比表面挂牌单价更重要。Gemini 4 Argon 仅支持隐式缓存（implicit caching），因此其缓存后的实际成本取决于 Google 缓存为你提供的命中率。
- **Prompt 长度同样会重新洗牌。** 在 1K Token 的 Prompt 下，Haiku 5.5 与 GPT-6 Luna 持平；而在 150K Token 的 Prompt 下，Haiku 5.5 的每个 Token 均按 $0.50 / $2.50 计费，而 Luna 在 272K 以内仍维持 $0.10 / $0.50。
- **促销优惠会到期。** Gemini 4 Argon 将于 12 月 1 日价格翻倍，Gemini 3.8 Flash 将于 2027 年 1 月 1 日价格翻倍；OpenAI 将 GPT-5.6 Sol 的 $4/$20 促销价期限标注至 2026 年 11 月 30 日，且未公布到期后的价格。
- **自托管按 GPU 小时计费，而非按 Token 计费。** 11 月 5 日的 Silicon Data 租赁指数显示，H100 价格为每 GPU 小时 $2.97，B200 为 $6.70（B200 在四周内上涨约 14%），且 Lambda 的按需价格计划于 11 月 16 日上涨约 15%；有关盈亏平衡点的计算，请参阅[定价与成本](03-pricing-and-costs.md)。

---

## 能力对比

### 基准测试快照（2026 年 11 月）

| 模型 | AA Index（标注处为 v5.0.1） | Terminal-Bench 4.0 | SWE-Bench Pro v2 私有集（共 272 题） | 备注 |
|-------|---------------|--------------------|-----------------------------------|-------|
| **Gemini 4 Carbon**（不对开发者开放） | 60（high，v5.0.1）；v5.0 上为 59 | - | - | 仅面向 Fairwind 网络防御者开放；无模型 ID |
| **Claude Opus 5.5** | 59（max，v5.0.1）；v5.0 上为 58（带回退机制，with fallback） | 64.85% max（排行榜第一）；66.4% xhigh（Anthropic 自测） | - | OSWorld 2.1 部分集 81.8%（Anthropic） |
| **GPT-6 Astra** | 57（max，v5.0.1） | 58.18% max（排行榜并列第三） | - | ARC-AGI-3：Standard 模式 62.7% vs Provider Adapter 模式 99.9%（ARC Prize） |
| **GPT-6.1 Sol** | 55（max，v5.0.1） | 58.18%（排行榜并列第三） | - | $2/$10 |
| **Claude Sonnet 5.5** | 54（max，带回退机制）；high 档为 41 | 61.82% max（排行榜第二）；70.6%（Anthropic 自测） | - | GDPval-AA v2.1 与 Opus 5.5 差距在 2 Elo 以内（Anthropic） |
| **GPT-6.1 Terra** | 51（max）；medium 档为 38 | - | - | $1/$5 |
| **Gemini 4 Argon** | 50（high） | - | - | DeepSWE v1.1 77.9%（Google） |
| **Claude Fable 5.1** | 50（xhigh，带回退机制）；max 档为 49 | 57.88% max（排行榜）；55.8%（Anthropic 自测） | - | 缓存读取（Cache reads）0.025x |
| **Meta Muse Wonder Full** | 50（max） | - | - | 仅限 Muse Code 订阅使用；无 API |
| **Kimi K3.1 Pro**（自 11 月 4 日起开源权重） | 46（v5.0.1） | - | - | AA 仍将其归类为闭源模型；采用自定义 MaaS 受限许可协议 |
| **Meta Muse Wonder** | 43（max） | - | - | $4/$20，与 Opus 5.5 挂牌价相同 |
| **Claude Haiku 5.5** | 36（max） | 39.2%（Anthropic 自测） | - | Prompt 超过 100K Token 时整笔请求按 5 倍计费 |
| **Grok 4.7** | 35（high） | 37.58% xhigh（排行榜） | - | $2/$6 |
| **DeepSeek V4.1-Flash-1017**（开源） | 33（max，v5.0.1）；high 档为 29 | - | - | MIT |
| **GLM-5.3**（开源） | 32（max，v5.0.1）；low 档为 23 | - | 211（77.6%） | MIT 附加 MaaS 审查条款 |
| **Gemini 3.8 Flash** | 31（high） | - | 211（77.6%） | 12 月 31 日前享首发优惠价 |
| **MiMo-V2.6-Pro**（开源） | 30（v5.0.1） | - | - | MIT；Ling-3.1-flash-1019 同为 30 |
| **GPT-6 Luna** | 28（max） | - | - | $0.10/$0.50 |
| **Kimi K3**（开源） | - | - | 214（78.7%） | 自定义许可协议 |
| **Claude Opus 5** | - | 53.94% xhigh（排行榜） | 222（81.6%） | 已饱和的公开划分集上达 99.4% |
| **Inkling**（开源） | 12 | - | 184（67.6%） | Inkling-Small 得分为 13 |

*数据来源：Artificial Analysis Intelligence Index v5.0（10 月 27 日公布；Carbon 于 10 月 28 日加入）及 v5.0.1（11 月 3 日发布，按 CritPt v2 重新评分了所有模型；未标注版本的 AA 数据均为 v5.0）、tbench.ai Terminal-Bench 4.0 排行榜（条目于 10 月 6 日加入）、Scale 的 SWE-Bench Pro v2（9 月 22 日）以及 ARC Prize（9 月 3 日）。厂商自测数据均已标明厂商名称。* 阅读此类表格的准则：
- **切勿混用不同版本的指数。** 必须为每个 AA 分数标注其版本号：v5.0.1（11 月 3 日）使 Carbon 从 59 升至 60、Opus 5.5 从 58 升至 59、DeepSeek V4.1 Flash 1017 从 32 升至 33。AA v5.0 包含四个等权重的维度（知识工作、编程、科学、通用），其中约 60% 的题目来自私有集或留出集（held-out sets），其分数与 v4.x 不具备可比性。你在其他地方看到的任何 v4.3 或 v4.3.2 数据，以及 9 月前的发布数据（Kimi K3 57.1、Grok 4.6 61），都不能放在同一列中比较。
- **推理强度（Effort）对分数的影响不亚于模型本身。** Sonnet 5.5 在 max 档为 54，在 high 档为 41；GPT-6.1 Terra 在 max 档为 51，在默认的 `medium` 档为 38。务必在你实际部署的推理强度下进行对比。
- **榜首条目可能并不可用。** Carbon 领跑 v5.0.1 但没有模型 ID，Muse Wonder Full 也仅在订阅产品内部提供；请与你实际能够调用的最佳模型进行比较。
- **“带回退机制（With fallback）”意味着背后是一个路由系统。** Claude 的评测分数包含了在分类器介入时回退到 Opus 4.8 或 Opus 5 的安全护栏回退（safeguard fallbacks）；请像固定评测框架（harness）和推理强度一样固定回退状态。
- **指明推理强度与运行方（Runner）。** Astra 在排行榜上 max 档为 58.18%，但在 OpenAI 自测数据中 high 档为 57.9%；Fable 5.1 在排行榜上为 57.88%，但在 Anthropic 自己的运行结果中为 55.8%。运行方的差异甚至能颠倒排名顺序：Anthropic 的自测将 Sonnet 5.5 排在 Opus 5.5 之前（70.6% vs 66.4%），而排行榜则将其排在后面（61.82% vs 64.85%）。
- **已饱和的数据集不再具有区分度。** SWE-bench Verified、SWE-Bench Pro 公开划分集以及 GPQA Diamond 已无法拉开前沿模型的差距；请改用私有集或留出集。参见[基准测试与排行榜](../14-evaluation-and-observability/03-benchmarks-and-leaderboards.md)。

### 分任务推荐（2026 年 11 月）

| 任务类型 | 推荐模型 | 推荐理由 |
|------|--------------------|-----|
| **自主编程 Agent（Autonomous Coding Agent）** | Claude Opus 5.5、Claude Sonnet 5.5、GPT-6.1 Sol；低成本集群可选 GPT-6.1 Terra | 两款 Claude 模型领跑 Terminal-Bench 4.0 排行榜（64.85% 与 61.82%）及 Anthropic 自测，输入价格为 $2-$4；是 Claude Code 与 Codex 的默认模型；如果 Terra 在你的服务推理强度下表现达标，价格仅为其一半 |
| **复杂推理（Complex Reasoning）** | Claude Fable 5.1、GPT-6 Astra（xhigh/max）、high 档推理强度的 Claude Opus 5.5 | 能力天花板级别模型；优先使用 Opus 5.5，若 Eval 不达标再升级 |
| **Agent 计算机操控（Agentic Computer Use）** | 搭配 `computer_toolset_20260801` 的 Claude Opus 5.5 / Sonnet 5.5、GPT-6 Astra、Gemini 3.8 Flash | OSWorld 2.1 部分集上分别达到 81.8% / 80.1%（Anthropic），Astra 在 OpenAI 离线集上为 72.6%（OpenAI）；Gemini 的推荐计算机操控模型，其 Computer Use 工具已于 10 月 30 日 GA。Claude Haiku 5.5 在 Anthropic 离线子集上部分集得分为 72.4%，但其 24.4% 的 GUI 提示词注入（Prompt Injection）成功率表明必须实施严格隔离 |
| **高吞吐 API（High-Volume API）** | GPT-6 Luna、Claude Haiku 5.5（Prompt 小于 100K）、Gemini 3.8 Flash、DeepSeek V4.1-Flash（非高峰时段） | 同级别中最低的每 Token 成本；Gemini 需按 2027 年价格做预算，Haiku 5.5 需控制在计费陡增阈值以下 |
| **长上下文 RAG（Long Context RAG）** | Claude Sonnet 5.5 / Opus 5.5（1M 内均一价格）、Gemini 3.8 Flash | 除 Haiku 5.5 超过 100K 按 5 倍计费外，Claude 无长上下文附加费；OpenAI 模型的 Prompt 需控制在 272K 以下，否则需把阶梯涨价计入成本 |
| **超长上下文（Ultra-Long Context）** | Llama 4 Scout（10M） | 业界领先的 10M 上下文窗口；开源权重 |
| **多模态实时交互（Multimodal Real-time）** | GPT-Live-1、Gemini 3.8 Live | 支持委派推理的全双工语音，或支持异步工具的原生音频交互 |
| **私有化生产部署（Private Production）** | GLM-5.3-Flash、Qwen3.8-27B、MiMo-V2.6-Flash、IBM Granite 4.2 | 宽松许可协议；单节点到单卡 GPU 的资源占用 |
| **开源编程（Open-source Coding）** | Kimi K3.1 Pro、GLM-5.3、MiMo-V2.6-Pro、Kimi K3（需核查许可协议） | AA 与 SWE-Bench Pro v2 私有集上的开源最高分；K3.1 Pro 权重已于 11 月 4 日开源 |
| **受限网络安全或生物任务（Gated Cyber or Bio Work）** | Claude Mythos 5.1、GPT-5.6-Cyber、Gemini 3.8 Flash Cyber、Gemini 4 Carbon（待开放访问后）、GPT-6 Rosalind 与 GPT-Rosalind | 需要身份核验的能力分级准入计划 |
| **创意 / 对话（Creative/Chat）** | GPT-6 Sol、Claude Sonnet 5.5 | $2/$10 价位下极强的对话质量与指令遵循能力 |

---

## 面试真题

### Q：你会如何为生产级 RAG 系统选型模型？

**参考高分回答：**
我会从以下几个维度进行评估：

**1. 质量要求：**
- 在来自真实业务领域的代表性查询上进行测试
- 衡量回答准确率、幻觉率（Hallucination Rate）和引用准确率（Citation Accuracy）

**2. 成本分析：**
```
月度成本 = 每日请求数 × 30 × (input_tokens × input_rate + output_tokens × output_rate)
```
务必针对排名前 2-3 位的候选模型进行测算，使用下个季度生效的价格（Gemini 4 Argon 于 12 月 1 日翻倍，Gemini 3.8 Flash 于 2027 年 1 月 1 日翻倍），并代入实测的缓存命中率、Prompt 长度分布以及每次任务的 Token 消耗量。

**3. 延迟要求：**
- 严苛的 TTFT 预算：选择 GPT-6 Luna、low 档推理强度的 Claude Haiku 5.5 或 low 档思考强度的 Gemini 3.8 Flash；务必亲自实测 TTFT
- 若质量优先：接受 Claude Opus 5.5 或 GPT-6.1 Sol 数秒级的延迟，或通过 Opus 5.5 快速模式（fast mode）及 OpenAI Fast 花钱买速度

**4. 运维要求：**
- 自托管：在核查许可协议后，选用 GLM-5.3-Flash、Qwen3.8-27B 或 Llama 4 Scout/Maverick
- 合规 / 数据驻留：选用支持 ZDR（零数据保留）的模型、数据驻留固定端点（约有 10% 溢价）或私有化自托管

**5. 落地选型策略：**
- 原型开发阶段从 Claude Sonnet 5.5 或 GPT-6 Sol 起步
- 针对占比 80% 的简单查询，对 GPT-6 Luna、Claude Haiku 5.5 或 Gemini 3.8 Flash 进行 A/B 测试以优化成本
- 通过语义路由（Semantic Routing）将高难度查询保留给 Opus 5.5，并确保 OpenAI 模型的 Prompt 控制在 272K 以内、Haiku 5.5 控制在 100K 以内（无论是否命中缓存，检索到的上下文都计入长度）

### Q：请解释闭源专有模型与开源模型之间的权衡（Tradeoffs）。

**参考高分回答：**
| 考量因素 | 闭源专有模型（OpenAI、Anthropic、Google） | 开源权重模型（GLM、Qwen、DeepSeek、MiMo） |
|--------|----------------------------------------|------------------------------------------|
| 质量 | 高端能力上限更高 | 在 AA v5.0.1 上落后 13 至 26 分（46 或 33 vs 59），具体取决于 Kimi K3.1 Pro 是否计入开源 |
| 成本 | 按 Token 计费；低端价位为 $0.10/$0.50 | 算力 + 运维成本；仅在高利用率下才便宜 |
| 控制权 | 有限 | 完全自主控制 |
| 隐私性 | 数据需发送至服务商（多数模型支持 ZDR） | 数据完全留在本地 |
| 模型更新 | 自动更新，有时甚至在同一个模型 ID 下静默更新 | 手动更新；由你自行锁定权重版本 |
| 定制化 | 微调能力受限（OpenAI 将于 2027 年 1 月 6 日停止接收新的微调任务，GPT-4o 与 GPT-4.1 微调服务将于 2027 年 1 月 14 日关停） | 支持全量微调 |
| 许可协议 | 服务条款（Terms of service） | 涵盖从 MIT/Apache 到 MaaS 受限自定义协议的各类许可 |
| 运维开销 | 无 | 显著 |

**核心洞察（2026 年 11 月）：** 两者间的差距确实存在，差距大小取决于归类规则，而许可协议则是另一大关键变量。在 AA v5.0.1 上，AA 标记为开源的最佳模型（DeepSeek V4.1-Flash-1017，33 分）比可调用的最佳闭源模型（Claude Opus 5.5，59 分）落后 26 分；而于 11 月 4 日开源权重、但 AA 仍将其归类为闭源的 Kimi K3.1 Pro（46 分）则将这一差距缩小至 13 分。因此引用分数时务必说明指数版本与归类规则。美国最好的开源模型（Muse Spark Open，25 分）比 DeepSeek 落后 8 分。与此同时，$0.10/$0.50 价位的 GPT-6 Luna 和 Claude Haiku 5.5 在价格上击穿了大多数托管式开源模型，因此“开源更便宜”这一结论仅在你自有 GPU 达到高利用率时才成立。选择开源权重是为了控制权、数据驻留与微调自由度，但务必先读许可协议：Mistral Large 4 限制了所有 MaaS 商业业务，而 Kimi K3 与 K3.1 Pro、Muse Spark Open、Step 5 Preview、MiniMax-M3.1-Flash、Qwen Community 1.0、Mistral Medium 3.5 以及 GLM-5.3 均对部分商业用途设有限制。

### Q：GPT-6 系列与 Claude 5.5 世代的推理控制（Reasoning Controls）有何不同？在它们之间做路由（Route）时什么地方会出问题？

**参考高分回答：**
两家厂商都将推理暴露为“推理强度（Effort）”调节旋钮而非简单的开关，但具体接口契约存在差异：

- **OpenAI GPT-6 系列**：推理强度范围为 `low` 至 `max`（GPT-6.1 Sol 默认为 `medium`；Astra 不支持 `none`，而 GPT-6.1 Terra 支持从 `none` 到 `max`）。推理 Token 会计费但不会返回。“Pro”表现为 GPT-5.6 与 GPT-6 系列上的 `reasoning.mode: "pro"` 参数，而非单独的模型（GPT-5.4 Pro 与 GPT-5.5 Pro 仍维持 $30/$180 单独计价）。Astra 移除了 `temperature`、`top_p` 和 logprobs 参数，且其工具调用必须使用 Responses API。
- **Claude Opus 5.5 / Sonnet 5.5 / Fable 5.1**：自适应思考（Adaptive Thinking）始终处于开启状态（Sonnet 5.5 的最低限度为 `between_tools`；传入 `disabled` 会返回 400 错误）。各模型默认推理强度不同：API 上 Opus 5.5 默认为 `medium`，Sonnet 5.5 和 Fable 5.1 默认为 `high`。思考内容（包括工具调用之间的文本）会返回在 `thinking` 内容块中，但在默认的 `display: "omitted"` 下内容为空（使用 `display: "updates"` Beta 参数可返回文本）。思考块与生成它的模型及当前对话严格绑定。在 `2026-10-21` API 版本下，任何 Claude 模型传入 `temperature`、`top_p` 或 `top_k` 都会返回 400 错误。
- **路由器（Router）中会崩溃的场景**：将 Claude 对话重放给另一个模型会静默丢弃其推理块；对于 2026 年 8 月 31 日及之后创建的账号，修改思考块之前的任何内容（系统 Prompt、工具定义、早期对话轮次，甚至 URL 背后的图片字节）都会返回 400 错误；强制指定 `tool_choice` 在 Opus 5.5、Sonnet 5.5 和 Fable/Mythos 5.1 上会返回 400 错误，而 Haiku 5.5 虽接受该参数但会在该轮跳过思考；此外，未锁定版本号地将 Opus 5 升级至 5.5 会悄然把推理强度从 `high` 降至 `medium`。

**生产环境最佳实践**：为每条路由固定推理强度，保持对话历史只增不减（append-only），使用 `auto` 工具选择配合严格 Schema，并在你实际服务的推理强度下重跑 Eval。每次调用都要记录 `stop_reason`、推理强度以及实际提供服务的模型；可见的推理过程已不再是任何一家厂商都能稳定提供的特性。

### Q：你想基于开源权重模型上线一个托管编程助手，该如何选型？

**参考高分回答：**
我会严格按以下顺序筛选，因为第一道关卡淘汰掉的候选模型比基准测试还多：

1. **许可协议触发条款**：托管编程助手正是受限许可协议重点限制的场景。Mistral Large 4 和 Qwen3.8-Flash-Next（Qwen Community 1.0）从第一天起就需要单独授权；Muse Spark Open 和 Step 5 Preview 在营收超过 2000 万美元（US$20M）后若用于 MaaS 需另签协议；Kimi K3 和 K3.1 Pro 规定若公司经营 MaaS 业务且过去 12 个月总营收（含关联公司）超过 2000 万美元则需另签协议（K3.1 Pro 的许可协议将 MaaS 定义为赋予第三方对推理或微调的实质性控制权，因此将模型嵌入自身功能与工程框架的编程助手或许不在此列，需请法务审阅该定义）；MiniMax-M3.1-Flash 要求任何商业用途至少提交一次通知，且年营收超过 2000 万美元需取得书面授权；Mistral Medium 3.5 在月营收超过 2000 万美元后将撤回全部授权；而 GLM-5.3 的安全审查条款仅在营收超过 100 亿美元（US$10B）时才触发。相比之下，MiMo-V2.6、GLM-5.3-Flash、DeepSeek V4.1-Flash、Ling-3.1-flash、Beam 1.0、Tencent Hy4 preview（仅限预览版权重）以及 Qwen3.8-27B 均采用 MIT 或 Apache 协议。
2. **同口径下的质量对比与自身任务评测**：在我要服务的推理强度下查看 AA v5.0.1（Kimi K3.1 Pro 46、DeepSeek V4.1-Flash-1017 33、GLM-5.3 32、MiMo-V2.6-Pro 与 Ling-3.1-flash-1019 同为 30；GLM-5.3-Flash 在 v5.0 上为 28）以及 SWE-Bench Pro v2 私有集（GLM-5.3 211/272、Kimi K3 214/272），随后在真实代码库上运行自建 Eval。
3. **按架构评估推理服务成本**：这些模型每 Token 占用的 KV 字节数相差可达数个数量级，DeepSeek V4.1-Flash 在 Prefill 阶段激活 8B 参数而在 Decode 阶段激活 16B 参数，且部分权重自带投机解码（Speculative Decoding）头。请依据 Model Card 计算资源规格，而非套用通用公式。
4. **供应链安全**：镜像保存精确的权重文件与 LICENSE 文件，留意那些仅更新 API 而未同步更新开源权重的发布（如 Qwen3.8-Max-0902），并将后训练（Post-trained）衍生模型视为继承其基础模型的许可协议。
5. **闭源基线对比**：将总成本与 GPT-6 Luna、Claude Haiku 5.5（100K Token 以内的 Prompt）、GPT-6.1 Terra 或 Gemini 3.8 Flash 进行比较。如果我的 GPU 利用率较低，托管式闭源模型往往在成本上胜出。

### Q：某厂商声称其新模型比你当前使用的模型高出 10 分。切换前你需要核查哪些方面？

**参考高分回答：**
核查以下六点。其中有些因素只会让分数波动一两分，但仅评测框架（Harness）与指数版本差异两项，今年就曾让宣传分数产生数十分的浮动：
- **运行方（Runner）**：是厂商自测还是公开排行榜？在 Terminal-Bench 4.0 上，Anthropic 的自测将 Sonnet 5.5 排在 Opus 5.5 之前（70.6% vs 66.4%），而 tbench.ai 排行榜则将其排在后面（61.82% vs 64.85%）。
- **推理强度（Effort）**：Sonnet 5.5 在 AA v5.0 上 max 档为 54、high 档为 41，仅一个设置就带来 13 分的波动；GPT-6.1 Terra 在 max 档为 51，但在默认 `medium` 档仅为 38；务必按你将付费使用的推理强度进行比较。
- **评测框架（Harness）**：同一个模型在同一个测试集上，Astra 在 ARC-AGI-3 上使用 ARC Prize 标准（Standard）框架得分为 62.7%，而使用 ARC Prize 的 Provider Adapter 框架（调用了 OpenAI 自身的上下文管理特性）得分高达 99.9%。
- **回退状态（Fallback state）**：标注“with fallback”的 Claude 分数实质上对应一个路由器外加多个模型的组合表现。
- **指数版本与饱和度**：Artificial Analysis 在两个月内重设了两次基准（9 月推出 v4.3，10 月推出 v5.0），随后又在 v5.0.1（11 月 3 日）重新评分了所有模型，每次调整都会引起分数变动，因此跨版本的“提升 10 分”毫无意义。此外，Opus 5 在 SWE-Bench Pro 公开划分集上得分 99.4%，但在私有划分集上仅为 81.6%。
- **单任务成本（Cost per task）**：质量相近的模型之间，完成同一任务的 Token 消耗量可能相差约 3 倍。

完成核查后，我会在实际服务的推理强度、留出任务集以及固定回退状态的条件下运行自己的 Eval，并且在厂商侧发生变更后重新测试（例如 GPT-6 Sol 于 9 月 25 日进行的图像修复就在同一个模型 ID 下改变了输出结果）。

---

## 发布历史（2026 年）

以下保留了早期的月度要闻以提供背景参考。每段均描述了当时的行业格局；而上文各节则描述了截至 2026 年 11 月 6 日的最新态势。

**2026 年 10 月（8 月中旬至 10 月 1 日）。** Anthropic、OpenAI、Google、SpaceXAI 和 Meta 均在 9 月发布了新模型，而定价的重要性丝毫不亚于能力本身。**Anthropic** 发布了 **Claude Fable 5.1 与 Mythos 5.1**（9 月 1 日，维持 $10/$50 定价，缓存读取降至 0.025x）、**Claude Opus 5.5**（9 月 22 日，这是自 Opus 4.5 以来 Opus 系列首次降价，降至 $4/$20，Anthropic 也将其设为“从此开始”的默认首选模型），以及 **Claude Sonnet 5.5**（9 月 28 日，$2/$10）。**OpenAI** 发布了 **GPT-6 Astra**（9 月 3 日，$10/$50，采用 Daybreak 优先的分阶段发布，也是首个在网络安全方面被评为“严重（Critical）”级别的 OpenAI 模型）、**GPT-6 Sol 与 Luna**（9 月 22 日，$2/$10 与 $0.10/$0.50，约为其所替代的 GPT-5.6 价格的一半，在 10 月 26 日 GPT-6.1 Terra 发布前暂未设置 Terra 档位），以及 **GPT-6.1 Sol**（9 月 29 日，同为 $2/$10，缓存读取为 0.05x）。**Google** 发布了 **Gemini 3.8 Flash**（9 月 2 日，六周内的第三款 Flash 模型，2027 年 1 月 1 日前半价）以及受 Fairwind 准入限制的 **3.8 Flash Cyber**，随后于 9 月 30 日**宣布推出 Gemini 4 Argon**，优先向网络防御者推送（10 月 13 日全面开放 GA）。**SpaceXAI** 在全新且更大的基座上发布了 **Grok 4.7**（9 月 21 日），价格维持 $2/$6 不变；**Meta** 则发布了 **Muse Spark 1.3**（9 月 2 日）。由此带来的实际影响包括：中端档位趋同于 **$2/$10**（Sonnet 5.5、GPT-6 Sol、GPT-6.1 Sol），缓存读取倍率开始因模型而异（0.1x、0.05x、0.025x），OpenAI 对输入超过 272K 的整笔请求按长上下文费率计费，而 9 月发布的 Claude 模型拒绝强制 `tool_choice` 并将思考块绑定至生成模型和当前对话，导致简陋的路由器直接失效。基准测试也随之洗牌：Artificial Analysis 重设了其 Intelligence Index 基准（9 月 7 日推出 v4.3，随后于 10 月 27 日被 v5.0 取代），Terminal-Bench 4.0 取代了 3.0，SWE-Bench Pro 公开划分集趋于饱和，且 Claude 分数开始带有“with fallback”标注。在开源权重方面，**智谱（Z.ai）如期开源了 GLM-5.3 权重**（8 月 28 日），采用 MIT 附加条款协议；**小米的 MiMo-V2.6-Pro**（9 月 21 日，MIT）夺得开源权重榜首；**DeepSeek V4.1-Flash**（9 月 10 日，MIT）在 8 月 16 日涨价后不到一个月便下调了 Flash 价格；而 Qwen 新的社区许可协议（Community License）则要求任何 MaaS 或编程/办公助手业务另行获取授权。模型退役方面：Assistants API 于 8 月 26 日关闭，`gpt-5.4-cyber` 在提前 20 天通知后于 10 月 1 日关停，初代 `gpt-4o-2024-05-13`、`o1`、`o3-mini` 与 `o4-mini` 快照按计划于 10 月 23 日从 OpenAI API 下线（已如期下线），Claude Sonnet 4.5 也已宣布将于 11 月 30 日弃用。

**2026 年 8 月。** 本月多数发布为后训练（Post-training）刷新版或衍生版本，而非全新的预训练模型，且没有任何美国前沿实验室发布新的旗舰基座模型。竞争焦点转向了价格、许可协议与访问控制。唯一的明显例外是阿里巴巴的 Qwen3.8-Max，这是一个真正全新的 2.4T 基座模型，其权重于 8 月 12 日发布。**Claude Sonnet 5 每百万 Token $2/$10 的首发优惠价于 8 月 10 日转为永久定价**，原定于 9 月 1 日上调至 $3/$15 的计划被取消，使 Sonnet 5 永久性地比其替代的 Sonnet 4.6 更便宜。与之相反，**DeepSeek 自 UTC 时间 8 月 16 日 16:00 起将 V4 价格上调 3 至 12 倍**，并转向高峰与非高峰时段计费（非高峰价格为高峰的一半，高峰时段仅涵盖工作日 UTC 01:00-04:00 及 06:00-10:00，不含中国法定节假日）。此举终结了其作为“绝对低价首选”的时期。**OpenAI 发布了 GPT-5.6-Cyber**（8 月 10 日，每百万 Token $12.50/$75），置于全新的 Daybreak Blue 与 Daybreak Red 两级准入计划之下，这是当时能力分级准入控制最具体的生产级实例。**Google 发布了 Gemini 3.7 Flash**（8 月 13 日），年底前享半价优惠；**SpaceXAI 发布了 Grok 4.6**（8 月 12 日），支持 500K 上下文。在开源权重方面，许可格局出现分化：**阿里巴巴的 Qwen3.8-Max**（8 月 12 日，总参数 2.4T / 激活 95B）采用定制的商业受限许可协议，而其同系列的 **Qwen3.8-27B**（8 月 14 日）则采用纯粹的 Apache 2.0 协议；**Meta 凭借 Muse Glimmer 重返开源权重阵营**（8 月 10 日，30B，Apache 2.0）；**智谱（Z.ai）则因网络安全能力增长快于预期而暂缓发布 GLM-5.3 权重**以待安全评估（随后权重于 8 月 28 日如期开源）。**Claude Opus 4.1 于 8 月 5 日从 Claude API 退役**，结束了最后一个 $15/$75 价位的 Opus 档位。该月发布公告中的大多数基准测试数据均为厂商自报。

**2026 年 7 月。** Anthropic 完成了全代际刷新：推出 **Claude Sonnet 5**（6 月 30 日，`claude-sonnet-5`，成为全平台默认模型，每百万 Token $2/$10 的首发价于 8 月 10 日转为永久定价）以及 **Claude Opus 5**（7 月 24 日，`claude-opus-5`，维持 $5/$25 不变，并提供 $10/$50 的可选 Fast 快速模式，速度约提升 2.5 倍）。**Claude Fable 5 在经历出口管制暂停后于 7 月 1 日恢复全球服务**，并新增了专门针对越狱攻击（Jailbreak）的网络安全分类器；Mythos 5 则仅通过 Project Glasswing 面向约 100 家美国关键基础设施机构恢复供应。**GPT-5.6（Sol、Terra、Luna）于 7 月 9 日全面开放（GA）**，随后 OpenAI 在 7 月 30 日将 Luna 降价 80% 至 $0.20/$1.20，将 Terra 降价 20% 至 $2/$12（Sol 维持 $5/$30，直到 8 月 21 日促销降至 $4/$20）。开源权重前沿阵营迎来了截至当时最强劲的一个月：**月之暗面（Moonshot）Kimi K3**（7 月 16 日发布，7 月 27 日开源权重）以总参数 2.8T / 激活 104B、1M 上下文成为当时最大的开源权重模型；**Thinking Machines Lab** 首次推出 **Inkling**（7 月 15 日，975B / 41B 激活，开源权重），成为当时领先的美国开源权重模型。Google 发布了 **Gemini 3.6 Flash**、**3.5 Flash-Lite** 以及仅限政府准入的 **3.5 Flash Cyber**（7 月 21 日），同时推迟了 Gemini 3.5 Pro（该模型最终未曾发布）。**Meta Muse Spark 1.1**（7 月 9 日）上线，同时带来了 Meta 首个付费自助模型 API（每百万 Token $1.25/$4.25）。Black Forest Labs 宣布推出 **FLUX 3**（7 月 23 日），这是一个集图像、视频、音频与动作生成于一体的统一模型，处于受限抢先体验阶段。这些发布中的大多数基准测试数据均为厂商自报。

**2026 年 6 月。** Anthropic 发布了 **Claude Fable 5**（6 月 9 日，`claude-fable-5`，每百万 Token $10/$50，1M 上下文），当时是其公开发布的最强模型：这是一款经过安全对齐以面向公众开放的 Mythos 级别模型，在敏感话题上配备了回退至 Opus 4.8 的安全护栏机制。**Claude Mythos 5** 于同日发布，作为面向 Project Glasswing 合作伙伴的无限制版本，接替了 Mythos Preview，价格不到后者的一半。

**2026 年 6 月 10 日至 26 日。** 紧随其后的是 6 月第二波密集发布。**Google DeepMind DiffusionGemma**（6 月 10 日，Apache 2.0）是 Google DeepMind 首个开源权重的文本扩散模型，采用 26B 混合专家架构（约 4B 激活参数），通过并行去噪 Token 块，在单张 H100 上实现了约 4 倍的生成加速，代价是相比标准 Gemma 4 略有质量折损。**Gemini 3.5 Live Translate**（据发布报道为 6 月 9 日；Google 更新日志中未见该条目，模型列表标记为 `gemini-3.5-live-translate-preview`）通过 Gemini Live API 与 AI Studio 开启公开预览，新增跨 70 多种语言的实时语音对语音同声传译。**Cohere North Mini Code 1.0**（6 月 9 日，Apache 2.0）是 Cohere 首个开源编程模型，为 30B / 3B 激活参数的 MoE 模型，可在单张 H100 上运行。**月之暗面（Moonshot）Kimi K2.7 Code**（6 月 12 日，Modified MIT）基于 K2.6 针对长周期软件工程任务进行了调优（1T / 32B 激活参数的 MoE，思考 Token 减少约 30%）。**智谱（Z.ai）GLM-5.2**（6 月 13 日开放编程订阅访问，6 月 16-17 日按 MIT 协议开源权重）是一款 744B / 40B 激活参数的 MoE 模型，支持 1M 上下文，报告称在 SWE-Bench Pro 上取得 62.1 分，领先该基准上的 GPT-5.5，定价约为每百万 Token $1.40 / $4.40。**xAI Grok Imagine Video 1.5** 于 6 月 16 日全面开放（图生视频并带同步音频，每秒视频 $0.080），**Grok 4.3** 于 6 月 15 日上线 Amazon Bedrock（每百万 Token $1.25 / $2.50，是 xAI 首次登陆该平台）。阿里云通义千问（Qwen Cloud）更新日志列出了一个 6 月快照版本，为 **Qwen 3.7-Max** 增加了视觉能力（5 月发布时为纯文本），不过部分独立媒体报道将该更新归为 Qwen 3.7-Plus。另一方面，6 月 12 日 Anthropic 因遵循美国出口管制指令暂停了 Claude Fable 5 与 Claude Mythos 5 的访问权限，随后 Mythos 5 获准面向有限数量的美国机构重新开放。接着在 6 月 26 日，OpenAI 因军民两用（dual-use）网络安全顾虑，仅向少数经美国政府批准的合作伙伴小范围预览了 **GPT-5.6**（Sol、Terra 与 Luna），呼应了 Anthropic 的受限措施；OpenAI 宣称 Sol 创下了新的 Terminal-Bench 2.1 纪录，并将 Terra 定位为以约一半成本提供 GPT-5.5 级别的质量。这些发布中的大多数编程分数均为厂商自报。

**2026 年 5 月。** Anthropic Claude Opus 4.8（5 月 28 日，与 Opus 4.7 同为 $5/$25；推出支持数百个并行子 Agent 的 Dynamic Workflows 研究预览版；快速模式为 $10/$50，比 Opus 4.7 快速模式便宜 3 倍）；OpenAI GPT-5.5（4 月 23 日）与 GPT-5.5 Instant（5 月 5 日，ChatGPT 默认模型）；Claude Opus 4.7（4 月 16 日，在 Bedrock/Vertex/Foundry 上 GA）；Google Gemma 4（4 月 2 日，Apache 2.0）与 Gemini 3.2 Flash（5 月 5 日静默推出）；DeepSeek V4 Pro 与 V4 Flash（4 月 24 日；V4 Pro 的 75% 折扣于 5 月 22 日转为永久定价，自 6 月 1 日起挂牌价为每百万 Token $0.435/$0.87，直至 8 月 16 日重新定价）；月之暗面（Moonshot）Kimi K2.6（4 月 20 日，1T MoE / 32B 激活）；阿里巴巴 Qwen 3.6 Plus / 3.6-35B-A3B / 3.6 Max-Preview；Mistral Medium 3.5（4 月 29 日，集对话、推理、编程、视觉于一体）；Meta Muse Spark（4 月 8 日，Meta 首款闭源权重模型）。Meta 还因能力顾虑暂停了 Llama 4 Behemoth 的发布，该模型最终未能上线。在 Fable 5 发布前，已公布的 SWE-bench Verified 领跑者为：Claude Mythos Preview 93.9%、GPT-5.5 88.7%、Claude Opus 4.8 88.6%；ARC-AGI-2 领跑者为 GPT-5.5（85.0%）。Anthropic 称 Fable 5 在几乎所有测试基准上均达到最先进水平（SOTA），但在其发布公告中未列出具体的标准数值分数。

---

## 参考资料

- Anthropic 模型概览：https://platform.claude.com/docs/en/about-claude/models/overview
- Anthropic 模型弃用公告：https://platform.claude.com/docs/en/about-claude/model-deprecations
- OpenAI 平台模型：https://developers.openai.com/api/docs/models
- OpenAI GPT-6.3 Astra 发布公告：https://openai.com/index/introducing-gpt-6-3-astra/
- OpenAI GPT-6.2 Astra 与 Sol 上线公告：https://community.openai.com/t/gpt-6-2-astra-and-sol-are-now-available/1417531
- OpenAI 定价与弃用公告：https://developers.openai.com/api/docs/pricing 与 https://developers.openai.com/api/docs/deprecations
- Google AI 模型与更新日志：https://ai.google.dev/gemini-api/docs/models 与 https://ai.google.dev/gemini-api/docs/changelog
- Meta Llama：https://www.llama.com/
- Meta Muse Wonder：https://about.fb.com/news/2026/10/introducing-muse-wonder-models/ 与 https://dev.meta.ai/models/muse-wonder/
- DeepSeek 定价：https://api-docs.deepseek.com/quick_start/pricing
- xAI Grok：https://docs.x.ai/developers/models
- Mistral AI：https://docs.mistral.ai/models/
- Anthropic API 版本 2026-10-21 迁移指南：https://platform.claude.com/docs/en/api/migration-2026-10-21
- Artificial Analysis 排行榜与 Intelligence Index 方法论：https://artificialanalysis.ai/leaderboards/models 与 https://artificialanalysis.ai/methodology/intelligence-benchmarking
- Artificial Analysis 对 GPT-6.3 Astra 的评测分析：https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence
- Terminal-Bench 4.0：https://www.tbench.ai/news/terminal-bench-4-0 与排行榜 https://www.tbench.ai/leaderboard/terminal-bench/4.0
- Scale SWE-Bench Pro v2：https://labs.scale.com/blog/swe-bench-pro-v2
- ARC Prize 对 GPT-6 Astra 的评测：https://arcprize.org/blog/astra
- Arena（原 LMArena）：https://arena.ai/

---

*下一篇：[能力评估](02-capability-assessment.md)*
