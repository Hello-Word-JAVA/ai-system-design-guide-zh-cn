# 定价与成本

理解 LLM 系统的成本结构对于生产环境规划至关重要。本章涵盖定价模式、成本优化策略以及总体拥有成本（Total Cost of Ownership，TCO）分析。

## 目录

- [定价模式](#pricing-models)
- [当前 API 定价](#current-api-pricing)
- [成本计算](#cost-calculation)
- [成本优化策略](#cost-optimization-strategies)
- [上下文缓存经济学](#context-caching-economics)
- [自托管与 GPU 云套利](#self-hosting--gpu-cloud-arbitrage)
- [总体拥有成本](#total-cost-of-ownership)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 定价模式 <a id="pricing-models"></a>

### 基于 Token 的定价

大多数 LLM API 按 Token 计费：

```
Cost = (input_tokens × input_rate) + (output_tokens × output_rate)
```

**关键观察：**
- 输出 Token 的价格通常比输入 Token 高 2-8 倍（Claude Opus 5.5、Sonnet 5.5 和 Haiku 5.5，以及 GPT-6 Sol、GPT-6.1 Terra、Gemini 4 Argon 和 Gemini 3.8 Flash 上为 5 倍；Grok 4.7 上为 3 倍；GPT-5.6 Sol 和 Terra 挂牌价为 6 倍；Gemini 3.5 Flash-Lite 上约为 8 倍；托管的 MiMo-V2.6 上为 2 倍），而部分开源权重托管商对输入和输出收取相同价格（Together AI 上的 Llama 3.3 70B 为 $1.04 / $1.04），因此输出密集型工作负载应首先按输出列进行定价评估
- 推理 Token（Reasoning Token）按输出计费，且在最新的 Claude 模型上已无法完全关闭思考（thinking）模式
- 价目表（rate card）只是基础：长上下文悬崖、缓存条款、速率等级、数据驻留和促销活动都会对其产生乘数效应

### 价目表之上的乘数维度（2026 年 11 月）

同一模型上具有相同 Token 数量的两个请求，其价格差异可能超过 10 倍。以下是需要显式建模的维度：

| 维度 | 计费方式 | 当前示例 |
|------|----------|----------|
| **长上下文悬崖（Long-context cliff）** | 一旦 Prompt 超过阈值，**整个请求**都会切换至更高费率，而不仅仅是超出部分 | Claude Haiku 5.5 超过 100K Token Prompt：所有 Token 类型均为 5 倍，且缓存读取和写入均计入阈值。OpenAI 超过 272K 输入：输入和缓存为 2 倍，输出为 1.5 倍（Batch 和 Flex 同样适用，GPT-6 和 GPT-5.6 系列的 Fast 模式亦然）。xAI Grok 4.6/4.7 达到或超过 200K：所有 Token 翻倍。Gemini 3.1 Pro Preview 超过 200K 同样适用阶梯涨价。Anthropic 其他 Claude 4.6 及更新模型：直至 1M 均保持统一费率。Gemini 4 Argon：无 Prompt 长度阶梯 |
| **缓存写入 / 读取（Cache write / read）** | 写入前缀需支付溢价，在 TTL 内重读则享受折扣 | OpenAI GPT-5.6 及更新模型：写入 1.25 倍（30 分钟 TTL）或 2.5 倍（12 小时 TTL，自 10 月 20 日起仅限 Responses API）；两者读取均为 0.1 倍，GPT-6.1 Sol 和 GPT-6.1 Terra 上为 0.05 倍。Anthropic：写入 1.25 倍（5 分钟）或 2 倍（1 小时）；读取为 0.1 倍，Opus 5.5 和 Sonnet 5.5 上为 0.05 倍，Fable 5.1 上为 0.025 倍。Gemini：读取 0.1 倍外加按小时计费的存储费；Gemini 4 Argon 仅支持隐式缓存（命中为 0.05 倍，无显式缓存） |
| **服务等级（Service tier）** | 愿意等待可少付钱，追求优先或更快则多付钱 | OpenAI、Anthropic 和 Gemini API 上的 Batch 模式为 0.5 倍；提供 Flex 模式的平台为 0.5 倍（OpenAI、Gemini API，以及 Bedrock 上的多数模型；Anthropic 无 Flex 等级，Bedrock 上的 GPT-6 Astra 既不支持 Flex 也不支持 Priority）。OpenAI Fast（7 月 30 日由 Priority 更名）为 2 倍，GPT-5.5 上为 2.5 倍；Ultrafast 为 6 倍，适用于 GPT-6 Astra 及自 10 月 8 日起面向所有 API 用户开放的 GPT-6.1 Sol。Gemini Priority 约为 1.8 倍。Bedrock Priority 为 1.75 倍。Anthropic 在 Opus 上提供 fast 模式（2 倍；自 10 月 15 日起在 Opus 5.5 上正式结束预览）；Anthropic 不再销售 Priority Tier |
| **数据驻留（Data residency）** | 区域锁定处理成本高出约 10% | Anthropic `inference_geo: "us"` 对所有 Token 类型收取 1.1 倍（Claude 4.6+，且与 Haiku 5.5 超过 100K 的价格叠加）。OpenAI 为 2026 年 3 月 5 日起发布的模型提供数据驻留端点。Bedrock 和 Google Cloud 区域级 Claude（在 Google Cloud 的 Google 托管服务中，Opus 5.5、Sonnet 5.5、Haiku 5.5 和 Fable 5.1 等当前模型仅在全局端点或 `us`/`eu` 多区域端点上运行，比全局端点高 10%；单区域端点止步于 Sonnet 4.6）。Bedrock 区域级 GPT-6 Astra（$11/$55）。Mistral EU 推理端点 |
| **促销窗口期（Promotional window）** | 带有结束日期或仅设生效下限日期的临时费率 | Gemini 4 Argon 在 2026 年 11 月 30 日前为 $2/$10，之后为 $4/$20。Gemini 3.6/3.7/3.8 Flash 在 2026 年 12 月 31 日前半价。GPT-5.6 Sol 为 $4/$20，OpenAI 表示该价格有效期至 2026 年 11 月 30 日，未公布之后的价格 |
| **时段定价（Time of day）** | 错峰折扣 | DeepSeek 错峰时段为高峰价格的 50%；高峰时段仅为工作日的 UTC 01:00-04:00 和 06:00-10:00，不含中国法定节假日 |
| **按分钟计费（Per-minute）** | 按会话或音频时长而非 Token 计费 | `gpt-live-1` $0.05/分钟外加后端 Token 费用；`gpt-transcribe` $0.0045/分钟 |
| **拒答计费（Billed refusals）** | 产生费用的安全拦截 | 自 2026 年 9 月 24 日起，Anthropic 对 `bio`、`frontier_llm` 和 `reasoning_extraction` 类别的输出前拒答计费；其他类别仍不计费 |
| **以数据换折扣（Data for discount）** | 允许厂商使用你的流量数据可享更低价格 | Meta `muse-spark-1.3-contributor` 为 $0.10/$0.20，对比常规价格 $1.25/$4.25 |
| **仅按输入计费（Input-only billing）** | 返回类型化答案而非自由文本，输出免费 | OpenAI Decisions API（10 月 22 日 GA，基于 `gpt-6-luna`）：每次请求 1 到 400 个问题，每 1M 未缓存输入 $0.10，输出不收费 |
| **运行时长计量（Runtime meters）** | 在 Token 费用之外叠加会话或沙箱时长费用 | Claude Managed Agents 每运行会话小时 $0.08（空闲免费）。OpenAI Agents API 容器费率：每 20 分钟会话 small $0.03、medium $0.12、large $0.48，按分钟计费，最低按 5 分钟起算 |

因此，一次请求的实际有效价格为：

```
effective_cost = residency_mult × tier_mult × (
      uncached_in × in_rate(prompt_size)
    + cache_write × write_rate(prompt_size)
    + cache_read  × read_rate(prompt_size)
    + (visible_output + reasoning_tokens) × out_rate(prompt_size)
)
# 一旦超过厂商的长上下文阈值，整个请求的 rate(prompt_size) 都会跃升
```

### 用量与承诺折扣定价

公开挂牌价不附带自动批量折扣。折扣来自商务谈判的承诺用量，下表数值仅用于说明企业级协议的大致区间，并非公开条款：

| 等级 | 月度支出 | 常见协议折扣 |
|------|----------|--------------|
| Standard | $0 - $5K | 0% |
| Growth | $5K - $50K | 10-20% |
| Enterprise | $50K+ | 定制谈判 |

```
标准按量 (Standard): $2.50 / 1M 输入 Token
1 年期承诺用量 (Committed, 1-year): $2.00 / 1M 输入 Token（节省 20%）
```

**容量（Capacity）现已与价格分离采购。** Anthropic 不再销售 Priority Tier 承诺（现有合同执行至期满，且 Claude Haiku 5.5 不支持 Priority Tier，因此 Haiku 4.5 的承诺额度无法结转至该模型），因而有保障的容量需要通过定制协议或云厂商预留（如 Bedrock Reserved 的 1 个月或 3 个月期）来获取。Anthropic 的自助服务等级（Start、Build、Scale）设有硬性月度消费上限，分别为 $500、$1,000 和 $200,000；触及上限时会返回 HTTP 429 及 `enforced_spend_limit_reached`，且在次月 1 日 UTC 00:00 前不会提供 `retry-after`。预算上限如今已成为可用性风险，因此务必提前发出告警。

---

## 当前 API 定价 <a id="current-api-pricing"></a>

### 2026 年 11 月定价

> **最后核验日期：2026 年 11 月 6 日。** 价格变动频繁，请务必随时复查：[OpenAI](https://developers.openai.com/api/docs/pricing)、[Anthropic](https://platform.claude.com/docs/en/about-claude/pricing)、[Google](https://ai.google.dev/gemini-api/docs/pricing)、[xAI](https://docs.x.ai/developers/models)、[DeepSeek](https://api-docs.deepseek.com/quick_start/pricing)、[Mistral](https://mistral.ai/pricing/api)。自 10 月 1 日以来发布或调价的模型行已按该日期对照厂商页面核验；其余第一方行沿用 10 月 1 日的核验结果，其中 xAI 文本模型、DeepSeek Token 价格、Gemini 3.8 Flash、GPT-6 Astra、Opus 及 Fable 价格均未发现变动。标注“沿用（carried over）”的行反映 2026 年 8 月 15 日的核验结果。第三方托管商价格（OpenRouter、Together AI、Fireworks）为各平台自身挂牌价，因供应商而异。
>
> **2026 年 11 月 6 日至 12 月 11 日期间的变化（OpenAI 条目核验于 2026 年 12 月 13 日）：**
> - **Astra 降价 20% 并取消 Flex 层级。** GPT-6.2 Astra（11 月 17 日）与 GPT-6.3 Astra（12 月 11 日）均按每 1M **$8.00 / $40.00** 计费（较 GPT-6 Astra 的 $10 / $50 下调），缓存读取降至 **$0.40**（0.05 倍，低于此前的 $1.00），缓存写入为 $10（30 分钟）或 $20（12 小时）。输入超过 272K 后整个请求按 $16 / $60 计费（缓存读取 $0.80）。Fast 为 $16 / $80，Batch 为 $4 / $20；GPT-6.3 Astra 不支持 Flex 处理，改为提供 2 小时窗口（优惠 30%）与 8 小时窗口（优惠 40%）的后台完成窗口折扣。
> - **Sol 升级至 6.2 且价格不变。** GPT-6.2 Sol（11 月 17 日）维持 **$2.00 / $10.00** 的主力档位定价（缓存读取 $0.10，超过 272K 为 $4 / $15）。Terra（`gpt-6.1-terra`，$1 / $5）与 Luna（`gpt-6-luna`，$0.10 / $0.50）未进行 `.2` 或 `.3` 版本号升级。
>
> **2026 年 11 月 2 日至 11 月 6 日期间的变化：**
> - **受控访问阶梯迎来新顶配。** GPT-6-Cyber（11 月 5 日）定价为 $20 / $100（缓存读取 $2），是 GPT-6 Astra 的两倍，且不提供 Batch、Flex 或 Fast 费率。
> - **MAI-Thinking-1 公布定价：** Foundry 上起步价为 $2 / $8 每 1M，但默认配额为 0 TPM。
> - **新增开源权重模型定价：** Moonshot API 上的 Kimi K3.1 Pro 为 $2 / $10（权重于 11 月 4 日发布），OpenRouter 上的完整版 Tencent Hy4 为 $0.417 / $1.251。
> - **伴随价格效应的生命周期变化：** Gemini 2.5 Pro 和 2.5 Flash 已于 11 月 2 日弃用，自 12 月 1 日起分别按 Gemini 3.8 Flash 和 3.5 Flash-Lite 费率计费；GPT-5.6 Sol 的促销截止日现已明确为 11 月 30 日；Lambda 的按需 GPU 价格计划于 11 月 16 日上调约 15%。
>
> **2026 年 10 月 1 日至 11 月 2 日期间的变化：**
> - **Anthropic 快速档位降价 90%，但引入计费悬崖。** Claude Haiku 5.5（10 月 7 日）挂牌价在 100,000 Token 以内的 Prompt 为 $0.10 / $0.50，超过该阈值后整个请求按 $0.50 / $2.50 计费，且缓存读取与写入均计入阈值。它是首个在 1M 窗口内未采用统一费率的 Claude 4.6 及以上模型。
> - **OpenAI 补齐中端与高端产品线。** GPT-6.1 Terra（10 月 26 日）为 $1 / $5，仅为 GPT-5.6 Terra 的一半；GPT-6 Rosalind（10 月 30 日，受信任访问计划）为 $15 / $75；GPT-6.1 Sol Ultrafast 于 10 月 8 日向所有 API 用户开放，定价 $12 / $60。
> - **Meta 为闭源旗舰定下前沿价位。** Muse Wonder（10 月 12 日）在 Meta Model API 上为 $4 / $20（缓存 $0.20），与 Opus 5.5 挂牌价持平；更强的 Muse Wonder Full 仅在 Muse Code 订阅中提供。
> - **缓存条款再次调整。** Sonnet 5.5 缓存读取于 10 月 7 日从 $0.20 降至 $0.10（0.05 倍），OpenAI 于 10 月 20 日新增 12 小时 TTL，写入费率为输入的 2.5 倍。
> - **Gemini 4 Argon 正式 GA 并附带明确涨价时间表：** 11 月 30 日前为 $2 / $10，12 月 1 日起为 $4 / $20，仅支持隐式缓存。
> - **高速模式走向成熟。** Opus 5.5 fast 模式（$8 / $40）于 10 月 15 日结束研究预览；Opus 4.8 fast 模式将于 11 月 30 日下线。
> - **全新的计费形态：** OpenAI Decisions API（10 月 22 日 GA）面向类型化答案场景，仅对未缓存输入按每 1M $0.10 计费。
> - **需纳入预算规划的涨价项：** Argon 于 12 月 1 日翻倍；从 Mistral Large 3 迁移至 Large 4（$0.70 / $2.10）成本增加 40%；Google 目前已用 3.6 Flash 承接 `gemini-3.5-flash` 请求，但尚未说明其具体计费方式。

#### OpenAI（GPT-6 系列）
| 模型 | 输入 / 1M | 输出 / 1M | 备注 |
|------|-----------|-----------|------|
| **GPT-6.3 Astra** (`gpt-6.3-astra`) | $8.00 | $40.00 | 2026 年 12 月 11 日。缓存读取 $0.40（0.05 倍）；缓存写入 $10.00（30 分钟）或 $20.00（12 小时）。输入超过 272K 后整个请求按 $16.00 / $60.00 计费（缓存读取 $0.80）。Fast 为 $16 / $80；Batch 为 $4 / $20；不支持 Flex 处理（后台完成窗口提供 2 小时 7 折与 8 小时 6 折优惠）。区域数据驻留与 FedRAMP 加收 10%（封顶 10%）。1,050,000 Token 上下文（最大输入 922K，最大输出 128K）。支持原生音频与视频 Token 输入及 Persistent Mode（Beta，在 Codex 与 Responses API 中最长支持 24 小时自主执行周期）。亦已上线 Bedrock 与 Microsoft Foundry。 |
| **GPT-6.2 Astra** (`gpt-6.2-astra`) | $8.00 | $40.00 | 2026 年 11 月 17 日。同为 $8 / $40 基础费率、$0.40 缓存输入以及超过 272K 后 $16 / $60 的计费悬崖。已于 12 月 11 日被同价位的 GPT-6.3 Astra 取代。 |
| **GPT-6.2 Sol** (`gpt-6.2-sol`) | $2.00 | $10.00 | 2026 年 11 月 17 日。当前现役 Sol 主力档位。缓存读取 $0.10（0.05 倍），缓存写入 $2.50（30 分钟）或 $5.00（12 小时）；超过 272K 为 $4.00 / $15.00。Batch 为 $1 / $5；Fast 为 $4 / $20。1.05M 上下文，128K 输出。 |
| **GPT-6 Astra** | $10.00 | $50.00 | 自 2026 年 9 月 3 日起分阶段发布（优先 Daybreak 计划），9 月 5 日上线 API；现已被定价 $8 / $40 的 GPT-6.2 与 GPT-6.3 Astra 取代。缓存读取 $1.00，缓存写入 $12.50（30 分钟）或 $25.00（12 小时）。输入超过 272K 后整个请求按 $20 / $75 计费。Batch 与 Flex 为 $5 / $25；Fast 为 $20 / $100；Ultrafast 为 $60 / $300（9 月 29 日 GA）。1.05M 上下文，128K 输出。不支持 `none` effort、temperature、top_p 或 logprobs；工具调用需使用 Responses API。Bedrock 于 9 月 8 日 GA（区域内与地理区域推理为 $11 / $55）；亦已在 Microsoft Foundry GA。 |
| **GPT-6 Rosalind** (`gpt-6-rosalind`) | $15.00 | $75.00 | 2026 年 10 月 30 日，仅限受信任访问计划（trusted-access program）。缓存读取 $1.50；超过 272K 为 $30 / $112.50。未列出 Batch、Flex 或 Fast 费率。 |
| **GPT-6-Cyber** (`gpt-6-cyber`) | $20.00 | $100.00 | 2026 年 11 月 5 日，需 Daybreak Red 权限外加单独模型审批、`access_programs.cyber: "daybreak_red"` 参数及 IP 白名单。缓存读取 $2；缓存写入 $25（30 分钟）或 $50（12 小时）。1,050,000 Token 上下文（最大输入 922,000，最大输出 128,000）。仅支持 Chat Completions 和 Responses；无 Batch、长上下文、Flex 或 Fast 费率。 |
| **GPT-6.1 Sol** | $2.00 | $10.00 | 2026 年 9 月 29 日。缓存读取 $0.10（0.05 倍），缓存写入 $2.50（30 分钟）或 $5.00（12 小时）；超过 272K 为 $4 / $15。Batch 与 Flex 为 $1 / $5；Fast 为 $4 / $20；自 10 月 8 日起 Ultrafast 面向所有 API 用户开放，费率 $12 / $60（超过 272K 为 $24 / $90）。默认 effort 为 `medium`。在 Bedrock 上按 OpenAI 自身生命周期条款提供。 |
| **GPT-6.1 Terra** | $1.00 | $5.00 | 2026 年 10 月 26 日。缓存读取 $0.05（0.05 倍），缓存写入 $1.25（30 分钟）或 $2.50（12 小时）；超过 272K 后整个请求按 $2 / $7.50 计费。Batch 与 Flex 为 $0.50 / $2.50；Fast 为 $2 / $10；无 Ultrafast。Effort 支持 `none` 到 `max`，默认 `medium`。亦上线 Bedrock。 |
| **GPT-6 Sol** | $2.00 | $10.00 | 2026 年 9 月 22 日。缓存读取 $0.20，缓存写入 $2.50；超过 272K 为 $4 / $15；Batch 与 Flex 为 $1 / $5。9 月 25 日在同一模型 ID 下修复了一项图像理解缺陷：请重跑图像评测。Bedrock 于 9 月 22 日 GA。 |
| **GPT-6 Luna** | $0.10 | $0.50 | 2026 年 9 月 22 日。缓存读取 $0.01，缓存写入 $0.125；超过 272K 为 $0.20 / $0.75；Batch 与 Flex 为 $0.05 / $0.25。包含同一项 9 月 25 日图像修复。同时也是 Decisions API 背后的模型（每 1M 未缓存输入 $0.10，输出不收费）。 |
| **GPT-5.6 Sol** | $4.00 促销价（$5.00 挂牌价） | $20.00 促销价（$30.00 挂牌价） | 自 2026 年 8 月 21 日起处于促销状态；OpenAI 定价与模型页面称其“有效期至 2026 年 11 月 30 日”，未公布之后的价格。$5 / $30 挂牌价由官方声称的 20% 和 33% 降幅反推得出；12 月 1 日起请按挂牌价做预算。促销价下超过 272K 为 $8 / $30。缓存读取 $0.40，缓存写入 $5.00。已从 OpenAI 的 Ultrafast 价目表中移除。已被 GPT-6 Sol 取代。 |
| **GPT-5.6 Terra** | $2.00 | $12.00 | 超过 272K 为 $4 / $18。已被 GPT-6.1 Terra 取代，后者输入价格减半，输出价格远低于一半。 |
| **GPT-5.6 Luna** | $0.20 | $1.20 | 超过 272K 为 $0.40 / $1.80。已被价格约减半的 GPT-6 Luna 取代。 |
| **GPT-5.6-Cyber** | $12.50 | $75.00 | 2026 年 8 月 10 日。缓存读取 $1.25。400K 上下文，无长上下文阶梯价。仅限 Daybreak Red 层级（需身份核验、法律声明，仅限 Responses API；请求需设置 `access_programs.cyber: "daybreak_red"`）。 |
| **GPT-Rosalind** (`gpt-rosalind-research`) | $5.00 | $25.00 | 生命科学推理模型，2026 年 9 月 8 日通过受信任访问计划 GA。缓存读取 $0.50。目前仍与 `gpt-6-rosalind` 并列标价。 |
| **GPT-5.5** | $5.00 | $30.00 | 2026 年 4 月 23 日。缓存读取 $0.50；超过 272K 为 $10 / $45。该模型上的 Fast 模式为 2.5 倍费率。 |
| **GPT-5.5 Pro / GPT-5.4 Pro** | $30.00 | $180.00 | 无缓存输入折扣；超过 272K 约为 $60 / $270。在 GPT-5.6 和 GPT-6 系列上，Pro 也可通过 `reasoning.mode: "pro"` 启用，按所选模型的标准费率计费。 |
| **GPT-5.4** | $2.50 | $15.00 | 缓存读取 $0.25（0.1 倍）。超过 272K 为 $5 / $22.50。 |
| **GPT-5.4-mini** | $0.75 | $4.50 | 缓存读取 $0.075。 |
| **GPT-5.4-nano** | $0.20 | $1.25 | 缓存读取 $0.02。将于 2027 年 4 月 1 日关停（迁移至 GPT-6 Luna）。 |
| **GPT-4.1** | $2.00 | $8.00 | 缓存读取 $0.50。`gpt-4.1-2025-04-14`、`gpt-4.1-mini-2025-04-14` 及其微调版本将于 2027 年 1 月 14 日关停（迁移至不支持微调的 `gpt-6-luna`）。 |
| **GPT-4o** | $2.50 | $10.00 | 缓存读取 $1.25。最初的 `gpt-4o-2024-05-13` 快照已于 2026 年 10 月 23 日在 OpenAI API 关停；`gpt-4o-2024-08-06`、`gpt-4o-2024-11-20` 及其微调版本将于 2027 年 1 月 14 日关停（迁移至 `gpt-6-luna`），提前通知期约三个月。在 Azure Foundry 上，gpt-4o 2024-05-13 将于 2027 年 1 月 14 日退役，其 Global Standard 和 Data Zone Standard 部署将自动升级至 gpt-5.1（2025-11-13）。 |
| **GPT-4o-mini** | $0.15 | $0.60 | 缓存读取 $0.075。`gpt-4o-mini-2024-07-18` 及其微调版本将于 2027 年 1 月 14 日关停（迁移至 `gpt-6-luna`）。 |

#### Anthropic（Claude 5.x 系列）
| 模型 | 输入 / 1M | 输出 / 1M | 上下文 | 备注 |
|------|-----------|-----------|--------|------|
| **Claude Opus 5.5** | $4.00 | $20.00 | 1M | 2026 年 9 月 22 日（`claude-opus-5-5`），上线 Claude API、Bedrock、Google Cloud、Microsoft Foundry 及 Claude Platform on AWS。Anthropic 官方推荐的“首选默认模型”。缓存写入 $5（5 分钟）/ $8（1 小时）；缓存读取 $0.20（0.05 倍）；Batch $2 / $10；fast 模式 $8 / $40，已于 10 月 15 日结束研究预览，支持 Claude API、Google Cloud 上的 Claude Models（Anthropic 托管）以及 Foundry 的 Azure 托管部署。128K 输出（使用 beta 请求头时 Batch 支持 300K）。默认 effort 为 `medium`（Opus 5 默认为 `high`）；不可禁用思考。支持零数据保留（ZDR）。退役时间不早于 2027 年 9 月 22 日。 |
| **Claude Sonnet 5.5** | $2.00 | $10.00 | 1M | 2026 年 9 月 28 日（`claude-sonnet-5-5`），同样上线五大平台，价格与 Sonnet 5 持平。缓存写入 $2.50 / $4.00；缓存读取 $0.10（0.05 倍，10 月 7 日从 $0.20 下调）；Batch $1 / $5。128K 输出。API 默认 effort 为 `high`（Claude Code 和 Claude 应用中为 medium）。传入 `thinking: {type: "disabled"}` 会返回 400；最低设置为 `between_tools`。支持 ZDR。退役时间不早于 2027 年 9 月 28 日。 |
| **Claude Fable 5.1** | $10.00 | $50.00 | 1M | 2026 年 9 月 1 日（`claude-fable-5-1`），五大平台全量 GA。缓存读取 $0.25（0.025 倍，较 Fable 5 的 $1.00 大幅下调）；缓存写入 $12.50 / $20.00；Batch $5 / $25。128K 输出，默认 effort 为 `high`。30 天数据保留期；仅在 Anthropic 明确授权时提供 ZDR（适用于在 EFS 就绪前符合 Enterprise Frontier Safeguards 资格的客户）。安全护栏拒答可在服务端自动降级回退（`fallbacks: "default"`，beta）至 Opus 4.8 或 Opus 5。退役时间不早于 2027 年 9 月 1 日。 |
| **Claude Mythos 5.1** | $10.00 | $50.00 | 1M | 与 Fable 5.1 为同一底座模型，安全护栏更宽松。有限范围开放：面向 Cyber Verification Program 所有等级（10 月 6 日扩容，并并入 Project Glasswing）；强制要求数据保留。 |
| **Claude Haiku 5.5** | $0.10（Prompt ≤ 100K）/ $0.50（> 100K） | $0.50 / $2.50 | 1M | 2026 年 10 月 7 日（`claude-haiku-5-5`）。100K Token 以内 Prompt：缓存写入 $0.125（5 分钟）/ $0.20（1 小时），缓存读取 $0.01，Batch $0.05 / $0.25。超过 100K：缓存写入 $0.625 / $1.00，缓存读取 $0.05，Batch $0.25 / $1.25。更高费率适用于**整个请求**，且 Prompt 长度包含缓存读取与写入，因此缓存命中无法让长 Prompt 留在低价档位。128K 输出。相同文本下 Token 数量比 Haiku 4.5 多约 30%，且高分辨率图像档位对一张 2000x1500 图像计费的视觉 Token 约为 Haiku 4.5 的 2.5 倍。不支持 Priority Tier。退役时间不早于 2027 年 10 月 7 日。 |
| **Claude Haiku 4.5** | $1.00 | $5.00 | 200K | 已被 Haiku 5.5 取代（后者在 100K Token 以下价格仅为十分之一）。截至 11 月 6 日在 Claude API 上仍处于 Active 状态且无弃用通知；其“不早于 2026 年 10 月 15 日”的保底期限已过，但根据 Anthropic 的 60 天提前通知政策，它在 Claude API 上最早也要到 2027 年 1 月左右才会退役。Claude 消费端应用已于 10 月 29 日对 Free、Pro 和 Max 用户下线该模型。Foundry 仍列出 11 月 15 日退役，距今仅剩九天。 |
| **Claude Opus 5** | $5.00 | $25.00 | 1M | 2026 年 7 月 24 日。旧版模型（Legacy），仍可使用。Fast 模式 $10 / $50。 |
| **Claude Sonnet 5** | $2.00 | $10.00 | 1M | 2026 年 6 月 30 日。旧版模型，仍可使用。其首发优惠价已于 2026 年 8 月 10 日转为永久定价。 |
| **Claude Fable 5** | $10.00 | $50.00 | 1M | 2026 年 6 月 9 日。旧版模型，仍可使用。缓存读取 $1.00（0.1 倍），是 Fable 5.1 费率的四倍。 |
| **Claude Opus 4.8** | $5.00 | $25.00 | 1M | 2026 年 5 月 28 日。旧版模型。Fast 模式 $10 / $50 持续至 2026 年 11 月 30 日随后移除（10 月 30 日已宣布弃用）。 |
| **Claude Opus 4.7 / 4.6** | $5.00 | $25.00 | 1M | 旧版模型。不再提供 Fast 模式（4.7 报错；4.6 按标准速度和费率运行）。 |
| **Claude Sonnet 4.6** | $3.00 | $15.00 | 1M | 旧版模型；Sonnet 5.5 更新且更便宜。 |
| **Claude Sonnet 4.5** | $3.00 | $15.00 | 200K | 2026 年 9 月 30 日弃用；2026 年 11 月 30 日在 Claude API 和 Foundry 退役（`claude-sonnet-4-5-20250929` 迁移至 `claude-sonnet-5-5`）。Bedrock：自 10 月 8 日起列为 Legacy，2027 年 1 月 8 日起进入公开延长访问期（由云商设定更高价格），2027 年 4 月 8 日生命周期结束。 |
| **Claude Opus 4.5** | $5.00 | $25.00 | 200K | 在 Claude API 上退役时间“不早于 2026 年 11 月 24 日”，但由于截至 11 月 2 日尚未发布通知，最早要到 2027 年 1 月左右才会退役。Foundry 仍列出 11 月 24 日退役。 |

> [!NOTE]
> **值得熟记的 Anthropic 计费规则（2026 年 11 月）：**
> - **长上下文统一费率，仅有一个例外。** Claude 4.6 及更新版本在完整的 1M 窗口内均按标准费率计费，fast 模式溢价也在全窗口内保持一致。唯一例外是 Claude Haiku 5.5：Prompt 超过 100,000 Token（包含缓存读取与写入）会将整个请求切换至 5 倍费率。
> - **缓存读取因模型而异：** 大多数模型为 0.1 倍（含 Haiku 5.5），Opus 5.5 和 Sonnet 5.5 为 0.05 倍，Fable 5.1 为 0.025 倍。Batch 为 50% 折扣且可与缓存叠加。
> - **Fast 模式** 运行于 Opus 5.5（$8 / $40，自 10 月 15 日起结束研究预览，支持 Claude API、Google Cloud 上的 Claude Models（Anthropic 托管）和 Foundry 的 Azure 托管部署），并在研究预览阶段支持 Opus 5（$10 / $50）。Opus 4.8 fast 模式将于 2026 年 11 月 30 日移除。Fast 模式可与缓存及数据驻留乘数叠加，但不支持 Batch API。
> - **数据驻留：** 对于 Claude 4.6 及更新模型（包括 Haiku 5.5 超过 100K 的价格），设置 `inference_geo: "us"` 会对输入、输出、缓存写入和缓存读取均收取 1.1 倍费用；较旧模型若传入该参数将返回 400。
> - **拒答计费：** 自 2026 年 9 月 24 日起，`stop_details.category` 为 `bio`、`frontier_llm` 或 `reasoning_extraction` 的输出前拒答将被计费；其他类别不计费。请在成本监控面板中按类别拆分拒答支出。
> - **影响成本代码的破坏性变更：** 新版主版本 SDK 默认发送的 API 版本 `2026-10-21` 在任何模型上收到任意值的 `temperature`、`top_p` 和 `top_k` 均会返回 400。Fable 5.1、Opus 5.5 和 Sonnet 5.5 在收到 `tool_choice` 为 `any` 或 `tool` 时会返回 400；Haiku 5.5 接受强制 `tool_choice`，但该轮次将在不思考的情况下作答。Thinking 块绑定至生成它的模型与对话，且在 Sonnet 5.5 和 Haiku 5.5 上还绑定至生成账号。Bedrock 和 Google Cloud（Google 托管）为 Claude 设定各自的退役时间表。Anthropic 表示其日期适用于 Claude API、Claude Platform on AWS、Google Cloud 上的 Claude Models（Anthropic 托管）和 Foundry，但 Microsoft Foundry 退役时间表为 `claude-haiku-4-5`（11 月 15 日）和 `claude-opus-4-5`（11 月 24 日）列出的 Foundry 退役日期早于 Anthropic 通知政策所允许的最早时间，并且还计划于 2027 年 2 月 2 日退役 `claude-opus-4-6`、2027 年 2 月 10 日退役 `claude-sonnet-4-6`，均比 Anthropic 自身保底日期（2 月 5 日和 2 月 17 日）早几天；在 Foundry 上请按较早日期做规划，并与双方厂商确认。

#### Google（Gemini 3.x 与 4 系列）
| 模型 | 输入 / 1M | 输出 / 1M | 上下文 | 备注 |
|------|-----------|-----------|--------|------|
| **Gemini 3.8 Flash** | $0.75 首发价（2027 年 1 月 1 日起 $1.50） | $3.75 首发价（2027 年 1 月 1 日起 $7.50） | 1M（65K 输出） | 2026 年 9 月 2 日 GA。输出价格包含思考 Token。Batch 与 Flex 首发价 $0.375 / $1.875（1 月 1 日起 $0.75 / $3.75）；Priority 首发价 $1.35 / $6.75（1 月 1 日起 $2.70 / $13.50）；缓存读取首发价 $0.075（1 月 1 日起 $0.15），另加存储费每 1M Token 每小时首发价 $0.50（1 月 1 日起 $1.00）。支持 low、medium、high 思考等级。评测报道指出其单任务消耗更多推理 Token，在一定程度上抵消了低单价优势。 |
| **Gemini 3.7 Flash / 3.6 Flash** | $0.75 首发价 | $3.75 首发价 | 1M | 相同的首发价及 2027 年 1 月 1 日翻倍时间表。已被 3.8 Flash 取代；自 10 月 8 日起，`gemini-3.7-flash` 请求由 3.8 Flash 提供服务。在 Vertex AI 上，`gemini-3.6-flash` 将于 2026 年 11 月 19 日退役，`gemini-3.7-flash` 将于 2027 年 1 月 28 日退役（替代模型为 `gemini-3.8-flash`，未说明自动路由）。 |
| **Gemini 4 Argon** (`gemini-4-argon`) | 2026 年 11 月 30 日前 $2.00；12 月 1 日起 $4.00 | 11 月 30 日前 $10.00；12 月 1 日起 $20.00 | 1M 共享（默认输出 65,536） | 2026 年 10 月 13 日 GA，仅限付费层级。输出价格包含思考。仅支持隐式缓存（命中 $0.10，之后 $0.20）；不支持显式缓存。Batch 与 Flex 为标准价的一半；Priority 为 $3.60 / $18，之后 $7.20 / $36。无 Prompt 长度阶梯。超过 65,536 Token 直至约 1M 的输出需使用长解码续写协议（long-decode continuation protocol）。请按 12 月价格做预算。 |
| **Gemini 3.1 Pro Preview** | $2.00 | $12.00 | 1M | 超过 200K：$4.00 / $18.00。仍为无明确关停日期的预览版；其上位的 GA 模型为 Gemini 4 Argon，且不存在 Gemini 3.5 Pro。 |
| **Gemini 3.5 Flash** | $1.50 | $9.00 | 1M | 自 10 月 8 日起请求路由至 `gemini-3.6-flash`；Google 尚未说明重路由后的请求如何计费。请尽快迁出该模型 ID，勿靠猜测。 |
| **Gemini 3.5 Flash-Lite** | $0.30 | $2.50 | 1M | Google 推荐给原本拟使用 2.5 Flash-Lite 的新项目的目标模型。 |
| **Gemini 3.1 Flash-Lite** | $0.25 | $1.50 | 1M | 2027 年 5 月 7 日关停（迁移至 3.5 Flash-Lite）。 |
| **Gemini 3 Flash Preview** | $0.50 | $3.00 | 1M | 预览版。 |
| **Gemini 2.5 Pro** | $1.25 | $10.00 | 1M | 超过 200K：$2.50 / $15.00。2026 年 11 月 2 日弃用；自 12 月 1 日起请求路由至 `gemini-3.8-flash` 并按 3.8 Flash 费率计费（见下文）。 |
| **Gemini 2.5 Flash-Lite** | $0.10 | $0.40 | 1M | 仅限现有用户使用；未弃用。 |

Google Search grounding：Gemini 3 及更新模型共享每月 5,000 次免费请求，超出后每 1,000 次 $14。伴随定价还引入了一项治理变更：自 10 月 26 日起，新建的付费 Gemini API 项目默认存储请求（`store=true`）；现有项目保持原有设置。

> [!WARNING]
> **Gemini 2.5 生命周期（价格效应）：** `gemini-2.5-pro` 和 `gemini-2.5-flash` 已于 2026 年 11 月 2 日在 Gemini API 上弃用。自 12 月 1 日起，`gemini-2.5-pro` 请求将路由至 Gemini 3.8 Flash 并按其费率计费（首发价 $0.75 / $3.75，2027 年 1 月 1 日翻倍），而 `gemini-2.5-flash` 请求将路由至 Gemini 3.5 Flash-Lite 并按其费率计费（$0.30 / $2.50）。`gemini-2.5-flash-lite` 未被弃用。锁死了模型版本的线上代码仍会继续返回 200，从而导致账单与模型行为同时发生变化。关于路由目标模型的破坏性变更及 Vertex AI 状态，请参阅 [模型分类体系](01-model-taxonomy.md#gemini-31-pro-preview-google---february-2026)。

#### xAI（Grok）
| 模型 | 输入 / 1M | 输出 / 1M | 上下文 | 备注 |
|------|-----------|-----------|--------|------|
| **Grok 4.7** | $2.00 | $6.00 | 500K | 2026 年 9 月 21 日。缓存读取 $0.50。当 Prompt 达到或超过 200K 时，费率变为 $4 / $12（缓存 $1），**适用于请求中的每一个 Token**。提供快速变体（2 倍速度、2 倍价格），但仅在 Cursor 和 Grok Build 中可用，未开放公共 API。相比 4.6 采用了更大规模的全新底座模型；Artificial Analysis Index v5.0 评分为 35（高），比 $2/$10 档位模型低约 20 分。截至 11 月 6 日仍是 xAI 最新的文本模型：尚无 Grok 5。 |
| **Grok 4.6** | $2.00 | $6.00 | 500K | 2026 年 8 月 12 日。已被采用相同价格和长 Prompt 规则的 4.7 取代。 |
| **grok-4.3** | $1.25 | $2.50 | - | xAI 于 2026 年 5 月 15 日退役的文本模型标识（`grok-4-0709`、`grok-4-fast`、`grok-4-1-fast`、`grok-3`）的重定向目标。旧标识仍可解析，但按 grok-4.3 费率计费并表现为 grok-4.3 的行为。Azure Foundry 仍将 `grok-4` 和 `grok-4-1-fast` 列为 GA。 |

#### 通过 API 调用的开源权重、挑战者与高性价比梯队模型
| 模型 | 输入 / 1M | 输出 / 1M | 上下文 | 提供商与许可说明 |
|------|-----------|-----------|--------|------------------|
| **DeepSeek V4.1-Flash**（`deepseek-flash`） | 高峰 $0.30 / 非高峰 $0.15 | 高峰 $1.20 / 非高峰 $0.60 | 1M（输出 384K） | 2026 年 9 月 10 日上线 DeepSeek API；自 10 月 17 日起由 V4.1-Flash-1017 构建版本（MIT）以相同 Token 单价提供服务。AA Index v5.0.1：max 档 33 分（high 档 29 分），是 AA 标注为开源模型中的最高分；max 档单次指数任务成本为 $0.60。并发上限 2,500。DeepSeek 的 Search & Fetch API（10 月 17 日）对 Search 与 Fetch 分别按每 1,000 次成功请求加收 $0.75。缓存命中输入 $0.006 / $0.003。MIT 权重；552B 主干（763B 检查点），预填充（Prefill）激活 8B，解码（Decode）激活 16B。旧版 `deepseek-v4-flash` 名称按此费率路由至此模型。Together AI 与 Fireworks 标价同为 $0.30 / $1.20。 |
| **DeepSeek V4-Pro**（`deepseek-v4-pro`，build 0813） | 高峰 $1.32 / 非高峰 $0.66 | 高峰 $3.96 / 非高峰 $1.98 | 1M | 自 8 月 16 日调价后未变。缓存命中输入 $0.044 / $0.022。DeepSeek 曾于 9 月 10 日宣布所有 V4-Pro 流量将自 9 月 14 日起路由至 V4.1-Flash，随后于 9 月 11 日撤回该决定。V4.1-Pro 尚未发布。并发上限 500，限制了扇出（Fan-out）规模。 |
| **Xiaomi MiMo-V2.6-Pro** | $0.435 | $0.87 | 1M | 2026 年 9 月 21 日发布，MIT 许可，总参数 1.02T / 激活 42B。此为 OpenRouter 价格。Artificial Analysis Index v5.0.1：30 分，落后 DeepSeek V4.1-Flash-1017 三分。 |
| **Xiaomi MiMo-V2.6-Flash** | $0.14 | $0.28 | 1M | 309B / 激活 15B，MIT 许可。OpenRouter 价格；与 DeepSeek V4 Flash 8 月前的定价一致。 |
| **Z.ai GLM-5.3** | $1.40 | $4.40 | 1M | 缓存 $0.26。权重于 2026 年 8 月 28 日发布，采用 MIT 许可外加针对过去 12 个月营收超过 100 亿美元的模型即服务（MaaS）运营商的 Z.ai 安全审查条款。亦已于 Mistral La Plateforme（9 月 28 日，GLM 5.2 原定于 10 月 31 日在该平台下线）及 Amazon Bedrock（10 月 5 日，US 与 Global 配置文件；AWS 表示推理数据不会共享给模型提供商）正式发布（GA）。AA Index v5.0.1：max 档 32 分，low 档 23 分。 |
| **Z.ai GLM-5.3-Flash** | $0.15 | $0.50 | 1M | 2026 年 8 月 26 日发布，纯 MIT 许可，320B / 激活 18B。缓存 $0.03。 |
| **Moonshot Kimi K3** | $3.00 | $15.00 | 1M | 缓存 $0.30（Fireworks 标价同为 $3 / $0.30 / $15）。自定义许可：过去 12 个月营收超过 2,000 万美元的 MaaS 运营商须另签协议。未在 AA Index v5.0 上评分；早期分数（包括广被引用的 57.1）来自不可比版本。自 9 月 18 日起上线 Amazon Bedrock，支持显式提示词缓存（Prompt Caching，断点至少位于 1,024 个 Token 之后，条目至少保留 30 分钟，缓存命中不计入输入 TPM 配额）；Global 跨区域配置文件比 US 便宜约 10%。 |
| **Moonshot Kimi K3.1 Pro** | $2.00 | $10.00 | 1M | API 于 2026 年 10 月 23 日上线；权重于 11 月 4 日按自定义 Kimi K3.1-Pro License 发布（过去 12 个月营收超 2,000 万美元的 MaaS 须另签协议；月活超 1 亿或月营收超 2,000 万美元需在 UI 中注明来源）。`kimi-k3.1-pro-highspeed` 收费 $4 / $20，速度提升 2-3 倍（Moonshot）；批处理为标准价的 60%。Artificial Analysis 实测标准版每项指数任务约 36 分钟，High Speed 为 16.7 分钟。此处官方价格引自 AA 列表，因 Moonshot 官网价格表渲染为空白。AA Index v5.0.1：46 分。定价与 GPT-6.1 Sol 相同，AA 评分低 9 分，但提供可自行迁出部署的权重。 |
| **Qwen3.8-Max / -0902** | $2.00 | $6.00 | 1M | 阿里云百炼（Alibaba Model Studio）国际版价格，同时适用于 `qwen3.8-max` 与 9 月 2 日仅限 API 的 `-0902` 快照。开源的 2.4T / 激活 95B 检查点仍为 8 月 12 日构建版，且对过去 12 个月营收超 5,000 万美元的 MaaS 与助手产品设有限制门槛：自托管方在数周内便会落后于 API 模型。 |
| **Qwen3.8-Flash**（托管版 Flash-Next） | $0.15 | $0.47 | 1M | Qwen Cloud。开源权重（Qwen3.8-Flash-Next，即 Qwen4 架构预览版）采用 Qwen Community License 1.0，规定任何 MaaS 或编程/办公助手业务无论营收规模均须另行获取授权。截至 11 月 6 日 Qwen4 本身尚未发布（无发布日期、模型卡或协议），因此切勿将其纳入成本预算。 |
| **Tencent Hy4 preview** | $0.834 | $2.501 | 1M | 2026 年 8 月 28 日发布，Apache 2.0 许可，770B / 激活 49B。腾讯 TokenHub 标价（缓存命中 $0.042）；OpenRouter 第三方托管价格一致。 |
| **Tencent Hy4**（完整版，`tencent/hy4`） | $0.417 | $1.251 | - | 2026 年 11 月 4 日发布；新增图像输入与计算机操控（Computer Use）能力。此为 OpenRouter 价格；腾讯 TokenHub 标价为 6 元 / 18 元每 1M（据报截至 12 月 31 日半价优惠）。目前尚无权重或协议发布（腾讯承诺两者均会发布但未定日期），因此预览版的 Apache 2.0 条款不自动延续。AA Index v5.0.1：35 分，标注为专有模型。 |
| **Meta Muse Wonder**（闭源，`muse-wonder-1.0`） | $4.00 | $20.00 | 1M | 2026 年 10 月 12 日上线，Meta Model API 与 Muse Code。缓存 $0.20。定价与 Opus 5.5 相同，但 AA Index v5.0 评分较低（43 vs 58，均为 max 推理强度）。Muse Wonder Full 无 API 报价：仅通过 Muse Code 订阅提供（月费 $50 与 $200 套餐）。 |
| **Meta Muse Spark 1.3**（闭源） | $1.25 | $4.25 | 1M | 2026 年 9 月 2 日上线，Meta Model API 与 Muse Code。缓存 $0.15。`muse-spark-1.3-contributor` 收费 $0.10 / $0.20，因 Meta 可能使用该流量数据：启用前请核查隐私政策。输出比 1.2 更冗长，因此即使每 Token 单价不变，单任务总成本仍上升。 |
| **StepFun Step 5 Preview** | $1.00 | $2.70 | 1M | 缓存命中 $0.05。600B / 激活 27B；权重约于 10 月 15 日按 StepFun Model License 1.0 发布（营收超 2,000 万美元的 MaaS 及任何品牌硬件设备须另签协议）。AA Index v5.0：29 分。输出偏冗长：在 Artificial Analysis 早期评测套件上输出约 1.6 亿个 Token，而行业中位数为 8,100 万。 |
| **Mistral Large 4** | $0.70 | $2.10 | 1M | 缓存 $0.07。2026 年 10 月 6 日公测；10 月 29 日开源权重（总参数约 1T，激活 49B），采用 Mistral Ecosystem Open-Weight License，要求任何 MaaS 业务无论营收门槛均须另获商业授权。支持 Low、Medium 与 High 推理模式，且**默认为 High**（预览版的 `None` 模式已移除），因此未显式指定推理强度（Effort）时会消耗更多 Token；AA 评分 High 档 26 分，Medium 档 23 分。官方指定作为 Medium 3.5 与 Large 3 的替代模型。 |
| **Mistral Medium 3.5** | $1.50 | $7.50 | 256K | 2026 年 10 月 31 日弃用；2027 年 4 月 30 日退役（迁移至 Large 4）。权重采用修改版 MIT 许可，取消月营收超 2,000 万美元组织的所有权利。欧盟区域推理加价 10%。 |
| **Mistral Large 3** | $0.50 | $1.50 | 256K | Mistral API、AWS Bedrock。2026 年 10 月 31 日在 Mistral API 上弃用；2027 年 4 月 30 日在 Mistral API 退役。Large 4 价格高出 40%。 |
| **Microsoft MAI-Thinking-1** | $2.00 起 | $8.00 起 | 总计 256K（最大输出 64K） | 2026 年 8 月 12 日开启 Foundry 公测；定价见微软 Foundry 博客（8 月 12 日更新）。总参数约 1T / 激活 35B。仅限 Global Standard 部署，无 PTU；默认配额为 0 TPM 与 0 RPM，须先申请容量。 |
| **MAI-Code-1.1-Flash** | $0.20 | $1.20 | 核查最新报价 | 微软，2026 年 8 月 11 日发布。沿用此前数据。 |
| **Inception Mercury 2.5**（扩散架构） | 标价 $0.20（首发促销 $0.04） | 标价 $0.75（首发促销 $0.15） | - | 1,107 tokens/s（厂商自报）。定位为极致速度选项，而非前沿推理质量选项。 |
| **Llama 3.3 70B** | $1.04 | $1.04 | 128K | Together AI 标价。Groq 已于 2026 年 8 月 16 日对免费与开发者层级关停 `llama-3.3-70b-versatile`。 |
| **Llama 4 Scout / Maverick** | 核查最新报价 | 核查最新报价 | 10M / 1M | Groq 已于 2026 年 7 月 17 日对免费与开发者层级下线 Scout，高速推理托管商现重心已转向 gpt-oss、Qwen、GLM 与 DeepSeek。Scout 的有效上下文在超过 32K 后退化迅速。 |
| **Gemma 4 / Qwen3.8-27B** | 自托管 | 自托管 | 256K / - | Apache 2.0 许可。 |
| **Meta Muse Spark Open** | $1.25（Fireworks）或自托管 | $4.25（Fireworks）或自托管 | 1M（Fireworks 上为 1,040K） | 2026 年 10 月 15 日发布，816B / 激活 42B。Fireworks 无服务器版（10 月 20 日博客）：缓存 $0.15，提供无美国溢价的仅限美国容量，支持通过其 Serverless Training API 进行 LoRA 训练。亦已上线 Microsoft Foundry 托管计算（10 月 15 日起）与 GroqCloud 预览版（131,072 上下文，需联系销售）。价格与闭源版 Muse Spark 1.3 相同，可根据许可与数据条款做选择。Muse Model License 要求标注 "Built with Muse Spark Open"，且营收超 2,000 万美元的 MaaS 运营商须另签 Meta 协议。AA Index v5.0.1：25 分。 |
| **MiniMax-M3.1-Flash** | 自托管 | 自托管 | 1M | 权重于 2026 年 10 月 23 日发布（托管服务自 10 月 19 日起）；据模型卡约 428B / 激活 23B。MiniMax Community License：商用须满足条件（向 MiniMax 发送一次性通知、年营收超 2,000 万美元须事先书面授权、展示 "Built with MiniMax M3.1-Flash"）。AA Index v5.0：29 分。 |

OpenRouter 于 2026 年 9 月 22 日上线了 Batch API：涵盖 70 余款模型，通常享受五折优惠，公测期间批处理中位完成时间为 7 分钟。这为原本不直接提供批处理折扣的厂商补齐了该优惠通道。

#### 语音与转录（按分钟计费）

2026 年语音交互已脱离纯 Token 计费模式。语音 Agent 的成本现为**通话分钟数 × 会话费率 + 后端模型 Token 成本**，因此通话时长与空闲等待时间与 Token 用量同等重要。务必及时关闭空闲会话：`gpt-live-1` 会对静音与后端等待时间计费。

| 模型 | 价格 | 说明 |
|------|------|------|
| **`gpt-live-1`** | 每会话分钟 $0.05（按秒计费），另加后端模型与工具 Token 费用 | 2026 年 9 月 10 日 GA。全双工模式；将推理与工具调用委托给 Responses 模型或自建后端。创建 WebRTC 会话时预收 15 秒费用，会话实际运行后抵扣。 |
| **`gpt-realtime-2.1`** | 音频输入 $32 / 缓存 $0.40 / 输出 $64（每 1M）；文本 $4 / $0.40 / $24 | 在上下文增长前，约合主叫音频每分钟 $0.019、Agent 音频每分钟 $0.077（推算值）。每次生成回复都会重传完整对话历史，因此长通话的每分钟成本会持续攀升。 |
| **`gpt-realtime-2.1-mini`** | 音频 $10 / $0.30 / $20（每 1M）；文本 $0.60 / $0.06 / $2.40 | `gpt-realtime-mini` 的替代模型。 |
| **`gpt-realtime-translate`** | $0.034/分钟 | 每种目标语言计为一个会话。 |
| **`gpt-transcribe`** | $0.0045/分钟 | 适用于音频文件与已提交轮次。替代将于 2027 年 2 月 26 日关停的 `whisper-1` 与 `gpt-4o-*-transcribe` 系列模型。 |
| **`gpt-live-transcribe`** | $0.017/分钟 | 流式转录，约为批处理费率的 3.8 倍。 |
| **Gemini 3.8 Live** | 音频输入 $3 / 输出 $12（每 1M，约合每分钟 $0.005 / $0.018）；文本 $0.75 / $4.50 | 2026 年 9 月 15 日 GA。Extended Thinking 变体费率相同。 |
| **Gemini 3.8 Flash TTS** | 12 月 31 日前促销价输入 $0.50 / 输出 $9（每 1M）；2027 年 1 月 1 日起恢复 $1 / $18 | 2026 年 9 月 22 日 GA。Flash-Lite TTS 为每 1M 音频 Token $6，同样于 1 月 1 日翻倍。 |
| **Gemini 3.5 Transcribe Live** | 综合约 $0.009/分钟 | 2026 年 8 月 26 日 GA。 |
| **Microsoft MAI-Transcribe-2** | 限时优惠每音频小时 $0.10（约 $0.0017/分钟） | 2026 年 9 月 3 日发布。预算时须按优惠结束后的更高费率预留。 |
| **OpenAI TTS**（`gpt-4o-mini-tts`） | 每 1M 音频 Token $12 | OpenAI 在 8 月与 9 月未发布新的 TTS 模型。`tts-1`、`tts-1-hd` 及 `gpt-4o-mini-tts` 快照将于 2027 年 1 月 6 日关停。 |
| **xAI Grok voice** | $0.08/分钟，另加每 1M 文本输入 $0.004 | 端到端语音对话固定按分钟计费；`grok-voice-latest` 别名已于 10 月以相同价格从 `grok-voice-2.0` 切换至 `grok-voice-3.0`。xAI 语音转文本（STT）为每小时 $0.10（REST）或 $0.20（流式）；TTS 为每 1M 字符 $15。 |
| **Mistral Voxtral 3**（10 月 20 日公测） | TTS 3 每 1M 字符 $13；Mini Transcribe 3 $0.0035/分钟；Mini Transcribe Realtime 3 $0.008/分钟；Small Transcribe 3 $0.004/分钟 | 缓存输入按各自费率的 10% 计费。流式 STT 价格约为 `gpt-live-transcribe` 的一半。Mistral API 上的 Voxtral TTS 26.03 将于 2027 年 4 月 30 日退役。 |
| **打包式语音 Agent 平台** | 约 $0.04-0.14/分钟，另加电话通信费 | Mistral Voice Agents 搭配 Mistral Small 4 为 $0.04、搭配更大模型为 $0.08（10 月 20 日发布，为当前最低打包价）；Telnyx 约 $0.06（厂商自报）；Deepgram Voice Agent 为 $0.075（自带 LLM 与 TTS 则为 $0.05）；ElevenLabs Agents 为 $0.08（突发 $0.16）；Vapi 为 $0.05 加上底层厂商成本价（总计约 $0.08-0.13）；Retell 在一个实操算例中约 $0.13；Bland 为 $0.12-0.14。ElevenLabs 的 Eleven Realtime 模型（11 月 2 日前已推送到所有工作区）并非纯固定费率：接通音频每增加一分钟收 $0.080（超出并发上限的突发流量为 $0.160），另加 Token 费用（Mini 每 1M $0.20 / $6.00，Max 为 $1.80 / $9.00）。Cartesia 将于 2026 年 12 月 1 日停止托管 Line SDK Agent。自建组装流水线必须跑赢这一基准线。 |

关于上述方案间的架构权衡，请参阅[实时语音 Agent](../18-voice-and-audio-agents/01-realtime-voice-agents.md)。

#### 向量嵌入模型（Embedding Models）
| 模型 | 成本 / 1M Token | 说明 |
|------|-----------------|-------|
| **Cohere embed-v5.0-pro / -fast** | $0.12 / $0.08 | 2026 年 9 月 30 日发布。两者共享同一嵌入空间，支持 128K 输入。 |
| **voyage-4-large / voyage-4 / voyage-4-lite** | $0.12 / $0.06 / $0.02 | 2026 年 1 月 15 日发布。共享空间，32K 输入。 |
| **voyage-context-4, voyage-code-4** | $0.12 | voyage-code-4 报告较 voyage-code-3 提升 +27.54%（厂商自报）。 |
| **text-embedding-3-large** | $0.13 | 3072 维，8,192 Token 输入。价格未变。 |
| **text-embedding-3-small** | $0.02 | 1536 维。沿用此前数据。 |
| **gemini-embedding-2** | $0.20（文本；Batch $0.10） | 多模态模型，自 2026 年 4 月起保持稳定；图像 $0.45、音频 $6.50、视频 $12.00 每 1M（Google 定价页）。 |
| **Cohere Embed 4** | $0.10 | Cohere 上一代模型；支持套娃维度（Matryoshka dims）256 / 512 / 1024 / 1536。沿用此前数据。 |

Reranker 重排模型：Voyage rerank-3 为 $0.05、rerank-3-lite 为 $0.02 每 1M Token（2026 年 9 月 30 日发布，32K 上下文）；Cohere Rerank 5 于 2026 年 10 月 21 日 GA，定价为 $0.05（Pro）与 $0.02（Fast）每 1M Token。

> [!IMPORTANT]
> **推理 Token（Reasoning Token）即输出 Token。** 在常驻思考或自适应思考模型（Claude Fable 5.1、Opus 5.5 与 Sonnet 5.5；以及没有 `none` 档位的 GPT-6 Astra）上，从未出现在最终回复中的思考过程同样按输出单价计费。在逻辑密集型任务中，这可能使单次请求总成本暴涨 2 倍至 10 倍。Opus 5.5 无法关闭思考功能，而 Sonnet 5.5 的最低档位为 `between_tools`，因此成本控制手段是**推理强度（effort）**参数配合 `max_tokens` 上限，而非思考开关。务必警惕静默变更的默认值：Opus 5.5 与 Haiku 5.5 默认采用 `medium`（Opus 5 曾默认为 `high`），GPT-6.1 Sol 与 GPT-6.1 Terra 默认采用 `medium`，而 Sonnet 5.5 在 API 上默认采用 `high`。推理强度也是决定单位美元性价比的最大杠杆：Artificial Analysis 对 GPT-6.1 Terra 在 `max` 档评分为 51，在 `medium` 档仅为 38。每次请求务必显式设置 effort 参数。

### 退役与调价日历：2026 年 11 月至 2027 年中

模型生命周期现按 **(model, platform)** 二元组追踪：同一模型在官方 API、Bedrock、Google Cloud 与 Foundry 上的退役时间可能相差数月。最短提前通知期也各不相同，且官方声明的最低时限并非铁律：OpenAI 宣称 GA 模型提前 6 个月、专用变体提前 3 个月、预览版最短提前 2 周通知，但在 10 月 14 日对 GA 版的 GPT-4o 与 GPT-4.1 快照仅给出了约 3 个月期限（对 `gpt-5.4-cyber` 仅提前 20 天）；Anthropic 给予 60 天；Bedrock 承诺老模型至少有 6 个月 Legacy 期，但对数个 Claude 3.x 区域仅给了约 1 个月（10 月 10 日至 15 日进入 Legacy，11 月 13 日生命周期结束），2026 年 9 月 7 日起发布的模型带有 6 个月或 45 天 Legacy 期，且在 Legacy 期内现有客户若连续 15 天无调用可能失去访问权限；Foundry 对 Fireworks 按 Token 计费模型仅提前 15 天通知。

**2026 年 10 月 1 日至 11 月 6 日期间已执行：** Google 于 11 月 2 日在 Gemini API 上弃用 `gemini-2.5-pro` 与 `gemini-2.5-flash`（12 月 1 日起分别按 3.8 Flash 与 3.5 Flash-Lite 费率计费）。xAI 于 11 月退役了 `grok-imagine-image-quality`：该模型与 `grok-imagine-image-pro` 现均路由至 `grok-imagine-image-2.0-low` 并按更低的单张图像价格计费，因此若需高于 low 的画质须显式指定 quality 参数。Moonshot 于 10 月 31 日停止向新注册用户提供 K2 系列模型，Mistral 于同日弃用 Voxtral TTS 26.03 API 模型。OpenAI 的旧版快照按计划于 10 月 23 日关停（`gpt-4o-2024-05-13`、`gpt-4-turbo`、`o1`、`o3-mini`、`o4-mini`、`gpt-image-1` 以及 4 月 22 日公告的其他模型及其微调版本），紧随此前 9 月 28 日关停的 `gpt-3.5-turbo-instruct`、`babbage-002` 与 `davinci-002`。Bedrock 将 Claude 3 Haiku（9 月 10 日）、Nova Sonic v1（9 月 14 日）、Nova Canvas 与 Nova Reel（9 月 30 日）以及 Claude Sonnet 4（10 月 14 日）列为已达生命周期终点；Claude Opus 4.1 于 10 月 8 日在 Bedrock 上进入更高费率的公开扩展访问（Extended Access）阶段。Anthropic API 版本 `2026-10-21`（10 月 21 日）使任何升级至新版 SDK 主版本的用户在所有模型上传递采样参数时都会返回 400 错误；Google 则自 10 月 8 日起开始用 3.8 Flash 服务 `gemini-3.7-flash` 请求，用 3.6 Flash 服务 `gemini-3.5-flash` 请求。

**已延期：** `gemini-2.5-flash-image` 延至 2027 年 3 月 15 日（原定 10 月 2 日）；Foundry 上的 `gpt-4.1-nano` 延至 2027 年 4 月 14 日（原定 10 月 14 日）；Foundry 上 gpt-4o 2024-05-13 的自动升级延至 2027 年 1 月 14 日，且目标模型由原定 12 月 9 日升级的 gpt-5.6-sol 变更为 gpt-5.1。

**未执行：** Claude Haiku 4.5 的最早弃用底线（10 月 15 日）已过但未发布弃用通知；截至 11 月 6 日，其在 Claude API 上仍处于 Active 状态。

**未确认：** Google Cloud Vertex 上 `gemini-2.5-pro`、`-flash` 与 `-flash-lite` 的退役（10 月 20 日）；Foundry 上 `gpt-4o-transcribe` 与 `gpt-4o-mini-transcribe` 2025-03-20 的退役（10 月 15 日，目前仍列为 GA）；GPT-Rosalind 开始计费（10 月 5 日）；OpenAI Evals 转为只读（10 月 31 日）；`antigravity-preview-05-2026`（10 月 5 日）；Mistral 的 GLM 5.2（10 月 31 日）以及 OCR 4.0 和 Leanstral 1.5（9 月 30 日）已过原定日期且无延期公告；以及 Bedrock Nova Premier（9 月 14 日）。若代码库中仍引用上述任何模型，在实测验证前均应视为已失效。

| 日期 | 类型 | 平台 | 变更内容 | 迁移目标 |
|------|------|------|----------|----------|
| 2026 年 11 月 13 日 | 退役 | Bedrock | 其余所列区域中的 Claude 3 Haiku、3 Sonnet、3.5 Sonnet、3.5 Sonnet v2、3.7 Sonnet | 当前在役 Claude 模型 |
| 2026 年 11 月 15 日 | 退役 | Foundry | `claude-haiku-4-5`、`codex-mini` | Claude Haiku 5.5 |
| 2026 年 11 月 16 日 | 调价 | Lambda | 按需 GPU 价格于 00:00 UTC 上调约 15%：8x HGX H100 涨至 $4.59、8x HGX B200 涨至 $7.69 每 GPU 小时 | 重新核算自托管盈亏平衡点 |
| 2026 年 11 月 17 日 | 退役 | Gemini API | 预览版语音模型 `gemini-3.1-flash-live-preview`、`gemini-2.5-flash-native-audio-preview-12-2025`、`gemini-2.5-flash-preview-tts`、`gemini-2.5-pro-preview-tts`、`gemini-3.1-flash-tts-preview`（最早可能日期，无自动路由） | `gemini-3.8-live`；`gemini-3.8-flash-tts` 或 `gemini-3.8-flash-lite-tts` |
| 2026 年 11 月 19 日 | 退役 | Foundry | o1、o1-pro、o3、o3-pro、o3-deep-research；o3-mini、o4-mini | gpt-5.6-sol；gpt-5.6-terra |
| 2026 年 11 月 19 日 | 退役 | Vertex AI | `gemini-3.6-flash`（未说明自动升级；仅限 Vertex 的日期） | `gemini-3.8-flash` |
| 2026 年 11 月 24 日 | 退役 | Foundry | `claude-opus-4-5`（Claude API 的最早底线同日到期但尚无通知，因此官方 API 不会早于约 2027 年 1 月） | Opus 5.5 |
| 2026 年 11 月 26 日 | 退役 | Bedrock | AI21 Jamba 1.5 | - |
| 2026 年 11 月 27 日 | 退役 | Bedrock | `ca-central-1` 区域中的 Claude 3 Haiku 与 Claude 3 Sonnet | 当前在役 Claude 模型 |
| 2026 年 11 月 30 日 | 退役 | Claude API, Foundry | `claude-sonnet-4-5-20250929` | `claude-sonnet-5-5` |
| 2026 年 11 月 30 日 | 功能移除 | Claude API | Opus 4.8 fast 模式（10 月 30 日弃用）；此后传参 `speed: "fast"` 将报错 | Opus 5.5 fast 模式（$8 / $40） |
| 2026 年 11 月 30 日 | 退役 | OpenAI | Evals、Agent Builder、Reusable Prompts 关停 | Promptfoo；Agents SDK |
| 2026 年 11 月 30 日 | 调价 | OpenAI | GPT-5.6 Sol $4 / $20 促销最后一天；未公布后续价格，因此按推算标价 $5 / $30 预算 | GPT-6 Sol 或 GPT-6.1 Sol |
| 2026 年 12 月 1 日 | 调价 | Gemini API | Gemini 4 Argon 价格翻倍至 $4 / $20（缓存命中 $0.20；Priority 为 $7.20 / $36） | 按 12 月价格预算 |
| 2026 年 12 月 1 日 | 路由 / 调价 | Gemini API | `gemini-2.5-pro` 请求路由至 `gemini-3.8-flash`，`gemini-2.5-flash` 路由至 `gemini-3.5-flash-lite`，按目标模型费率计费 | 主动迁移并重新测试工具调用 |
| 2026 年 12 月 1 日 | 退役 | OpenAI | `gpt-image-1.5`、`gpt-image-1-mini`、`chatgpt-image-latest` | `gpt-image-2.5-sunburst` 或 `-flare`，或 `gpt-image-2.6-sunburst` 或 `-flare`（11 月 4 日发布，同为每 1M 图像输入 $8 / 图像输出 $30 / 文本输入 $5；2.6 未列出 Batch 费率，因此重度批处理流水线应留在 2.5） |
| 2026 年 12 月 1 日 | 托管服务 | Cartesia | 停止托管 Line SDK Agent | 自托管相关 Agent |
| 2026 年 12 月 11 日 | 退役 | OpenAI | `gpt-5-2025-08-07`（及 mini、nano）、`gpt-5-pro-2025-10-06`、`o3-2025-04-16`、`o3-pro-2025-06-10` | gpt-5.6-sol / terra / luna；pro 版本通过 `reasoning.mode: "pro"` 调用 |
| 2026 年 12 月 13 日 | 退役 | Vertex AI | `gemini-live-2.5-flash-native-audio` | `gemini-3.8-live` |
| 2026 年 12 月 15 日 | 退役 | Foundry | whisper、tts、tts-hd | - |
| 2026 年 12 月底 | 退役 | Moonshot | 所有 Kimi K2 系列模型，包括 K2.6 与 K2.7 Code（计划中） | Kimi K3.1 Pro |
| 2026 年 12 月 31 日 | 调价 | Gemini API | Gemini 3.6 / 3.7 / 3.8 Flash 与 3.8 Flash TTS 促销价最后一天（1 月 1 日起翻倍） | 按官方标价预算 |
| 2027 年 1 月 6 日 | 退役 | OpenAI | `tts-1`、`tts-1-hd`、带日期后缀的 `gpt-4o-mini-tts` 快照；现有客户亦停止创建微调任务 | `gpt-realtime-2.1-mini`；微调需求迁至开源权重、Azure 或 Bedrock |
| 2027 年 1 月 8 日 | 退役 / 调价 | Bedrock | Claude Opus 4.1 生命周期结束；Claude Sonnet 4.5 进入公开扩展访问阶段，按厂商设定的更高价格计费 | Claude 4.6+ |
| 2027 年 1 月 14 日 | 退役 | OpenAI | `gpt-4o-2024-08-06`、`gpt-4o-2024-11-20`、`gpt-4o-mini-2024-07-18`、`gpt-4.1-2025-04-14`、`gpt-4.1-mini-2025-04-14` 及基于它们的微调模型（10 月 14 日公告） | `gpt-6-luna`（不支持微调） |
| 2027 年 1 月 14 日 | 自动升级 | Foundry | gpt-4o 2024-05-13 退役；Global Standard 与 Data Zone Standard 部署自动迁至 gpt-5.1（2025-11-13）；Provisioned 部署除外 | gpt-5.1（无需改代码但延迟、成本与输出风格会发生变化） |
| 2027 年 1 月 20 日 | 退役 | OpenAI | `gpt-realtime`、`gpt-audio`、`gpt-4o-realtime`、`gpt-4o-audio` 全系列 | `gpt-realtime-2.1`、`-2.1-mini`、`gpt-audio-1.5` |
| 2027 年 1 月 28 日 | 退役 | Vertex AI | `gemini-3.7-flash` | `gemini-3.8-flash` |
| 2027 年 2 月 2 日 | 退役 | Foundry | `claude-opus-4-6`（Anthropic 最早底线为 2 月 5 日） | Opus 5.5 |
| 2027 年 2 月 10 日 | 退役 | Foundry | `claude-sonnet-4-6`（Anthropic 最早底线为 2 月 17 日） | Sonnet 5.5 |
| 2027 年 2 月 26 日 | 退役 | OpenAI | `whisper-1`、`gpt-4o-transcribe`、`gpt-4o-mini-transcribe`、`gpt-4o-transcribe-diarize` | `gpt-transcribe`、`gpt-live-transcribe` |
| 2027 年 3 月 15 日 | 退役 | Gemini API | `gemini-2.5-flash-image` | 当前在役 Gemini 图像模型 |
| 2027 年 3 月 30 日 | 退役 | Bedrock | 旧版批处理模型：Llama 3.x、Llama 4 Scout 与 Maverick、DeepSeek-R1 与 V3.1、Gemma 3、Qwen3-Coder、GLM 4.7、MiniMax M2 与 M2.1、Kimi K2 Thinking、Devstral 2、Voxtral、Nemotron Nano | 当前在役 Bedrock 模型或自托管 |
| 2027 年 4 月 1 日 | 退役 | OpenAI | `gpt-5.1`、`gpt-5.3-codex`、`gpt-5.4-nano` | GPT-6 Sol、GPT-6 Luna |
| 2027 年 4 月 8 日 | 退役 | Bedrock | Claude Sonnet 4.5 生命周期结束 | Sonnet 5.5 |
| 2027 年 4 月 14 日 | 退役 | Foundry | gpt-4o（2024-08-06、2024-11-20）、gpt-4o-mini、gpt-4.1、gpt-4.1-mini、gpt-4.1-nano | Foundry 上的当前在役 OpenAI 模型 |
| 2027 年 4 月 30 日 | 退役 | Mistral | Mistral Medium 3.5、Mistral Large 3 与 Voxtral TTS 26.03（均已于 10 月 31 日弃用） | Mistral Large 4（Large 3 用户成本 +40%）；Voxtral TTS 3 |
| 2027 年 5 月 7 日 | 退役 | Gemini API | `gemini-3.1-flash-lite` | Gemini 3.5 Flash-Lite |

**同款模型，不同日期：** Claude Sonnet 4.5 于 2026 年 11 月 30 日在 Claude API 退役，但在 Bedrock 上可持续运行至 2027 年 4 月 8 日（自 1 月 8 日起按更高的扩展访问价格计费）。Claude Opus 4.1 已于 2026 年 8 月 5 日在 Claude API 退役，但在 Bedrock 上可运行至 2027 年 1 月 8 日。`gpt-4o-2024-08-06` 及其微调版本将于 2027 年 1 月 14 日在 OpenAI API 关停，而 Foundry 将基础模型保留至 2027 年 4 月 14 日，微调部署更是保留至 2027 年 10 月 1 日。Grok 4 已于 5 月 15 日被 xAI 退役，但 Foundry 仍将其列为 GA 直至 2027 年 1 月 31 日。Gemini 3.6 Flash 在 Vertex AI 上于 11 月 19 日退役，与 Gemini API 上同一模型 ID 的生命周期并不同步；Bedrock 上的 Claude 3 Haiku 与 3 Sonnet 在多数区域于 11 月 13 日终止生命周期，而在 `ca-central-1` 则延续至 11 月 27 日，因此模型注册表必须按 `(model, platform, region)` 维度的粒度记录退役日期。多云故障转移（Failover）链路可能会悄然切到一个在主用平台上早已退役的模型，因此模型注册表必须分平台维护生效日期。

### 2026 年早些时候的价格演变史

保留以下记录作为背景脉络，用以解释当前价格体系是如何演进至此的。

- **一句话总结 2026 年 9 月行情。** 旗舰顶层价格锚定在 $10 / $50（Claude Fable 5.1 全 1M 上下文统一该价，GPT-6 Astra 超过 272K 后为 $20 / $75），中端主力档收敛至 $2 / $10（Sonnet 5.5、GPT-6 Sol、GPT-6.1 Sol），Opus 随 Opus 5.5 降至 $4 / $20，GPT-6 Luna 将轻量底线拉低至 $0.10 / $0.50，缓存读取按模型分化为 0.1x、0.05x 与 0.025x 三档，而 DeepSeek V4.1-Flash 将 Flash 梯队的高峰价下探至 $0.30 / $1.20。

- **Anthropic。** Claude Fable 5 于 6 月 9 日以 $10 / $50 发布（具备安全护栏的 Mythos 级模型；解除安全护栏的同款模型 Claude Mythos 5 向 Glasswing 合作伙伴开放并采用相同定价）。Claude Opus 4.8 于 5 月 28 日以 $5 / $25 发布，并配备 $10 / $50 的 fast 模式（此前 Opus 4.7 的 fast 层级曾高达 $30 / $150）。Claude Sonnet 5 的首发价 $2 / $10 于 8 月 10 日转为永久定价，原定 9 月 1 日涨至 $3 / $15 的计划取消。Claude Sonnet 4 与 Opus 4 于 6 月 15 日、Opus 4.1 于 8 月 5 日在 Claude API 上退役。
- **OpenAI。** GPT-5.5 于 4 月 23 日以 $5 / $30 发布。GPT-5.6 Sol、Terra 与 Luna 于 7 月 9 日 GA；7 月 30 日 Terra 降价至 $2 / $12、Luna 降至 $0.20 / $1.20，同时 Priority 更名为 Fast。GPT-5.6-Cyber 于 8 月 10 日发布。GPT-4o、GPT-4.1、GPT-4.1-mini 与 o4-mini 于 2 月 13 日退出 ChatGPT；Realtime API Beta 于 5 月 12 日下线；Sora 应用已于 4 月 26 日关停。
- **DeepSeek。** V4 Pro 的 2.5 折优惠于 5 月 22 日转为永久定价（6 月 1 日起为 $0.435 / $0.87），缓存命中输入亦于 4 月 26 日降至首发价的十分之一。8 月 16 日 DeepSeek 转为高峰/非高峰分时计费，并按 Token 类型将 V4 价格上调 3 至 12 倍，结束了其作为毫无疑问最廉价选项的时代。
- **Google。** Vertex 于 3 月 26 日退役了 `gemini-3-pro-preview`；Project Mariner 于 5 月 4 日关停。Gemini 3.7 Flash 于 8 月 13 日以半价首发优惠推出。

---

## 成本计算

### 基础成本公式

下方函数对朴素的 `tokens × rate` 算法所遗漏的两个关键机制进行了建模：缓存拆分计费，以及全请求长上下文悬崖（Long-Context Cliff）——这一计费跳变如今不仅存在于 OpenAI 和 xAI，也已出现在 Anthropic（Haiku 5.5）上。

```python
# 单位：美元 / 1M Token，标准层级，截至 2026 年 11 月 6 日的官方标价。
# lc_at = 将整个请求切换至长上下文费率的最小提示词长度阈值。
PRICING = {
    "gpt-6-sol":         {"in": 2.00, "cached": 0.20, "out": 10.00,
                          "lc_at": 272_001, "lc_in": 4.00, "lc_cached": 0.40, "lc_out": 15.00},
    "gpt-6.1-terra":     {"in": 1.00, "cached": 0.05, "out": 5.00,
                          "lc_at": 272_001, "lc_in": 2.00, "lc_cached": 0.10, "lc_out": 7.50},
    "gpt-6-luna":        {"in": 0.10, "cached": 0.01, "out": 0.50,
                          "lc_at": 272_001, "lc_in": 0.20, "lc_cached": 0.02, "lc_out": 0.75},
    "grok-4.7":          {"in": 2.00, "cached": 0.50, "out": 6.00,
                          "lc_at": 200_000, "lc_in": 4.00, "lc_cached": 1.00, "lc_out": 12.00},
    # Haiku 5.5：一旦提示词总长度（含缓存读取与写入）超过 100,000 Token，
    # 所有类型 Token 费率均翻 5 倍。
    "claude-haiku-5-5":  {"in": 0.10, "cached": 0.01, "out": 0.50,
                          "lc_at": 100_001, "lc_in": 0.50, "lc_cached": 0.05, "lc_out": 2.50},
    "claude-sonnet-5-5": {"in": 2.00, "cached": 0.10, "out": 10.00},  # 1M 内统一单价
    "claude-opus-5-5":   {"in": 4.00, "cached": 0.20, "out": 20.00},  # 1M 内统一单价
    # Gemini 4 Argon：2026 年 12 月 1 日生效价格；仅支持隐式缓存，因此 cached_in
    # 取值以 Google 返回的实际命中量为准，且 cache_write 应保持为 0。
    "gemini-4-argon":    {"in": 4.00, "cached": 0.20, "out": 20.00},
    # Gemini 3.8 Flash：按 2027 年 1 月 1 日官方标价做预算，而非 $0.75/$3.75 首发价。
    # 假设缓存读取为输入单价的 0.1 倍；此处未对按小时计费的缓存存储费建模。
    "gemini-3.8-flash":  {"in": 1.50, "cached": 0.15, "out": 7.50},
}

def request_cost(
    model: str,
    uncached_in: int,
    output_tokens: int,          # 可见输出 + 推理 Token
    cached_in: int = 0,
    cache_write: int = 0,
    write_mult: float = 1.25,    # OpenAI 为 1.25x（30 分钟）或 2.5x（12 小时）；Anthropic 为 1.25x（5 分钟）或 2x（1 小时）
    tier_mult: float = 1.0,      # Batch/Flex 为 0.5，Fast 为 2.0，OpenAI Ultrafast 为 6.0
    residency_mult: float = 1.0, # 区域驻留处理为 1.1
) -> float:
    p = PRICING[model]
    prompt = uncached_in + cached_in + cache_write
    long_ctx = "lc_at" in p and prompt >= p["lc_at"]

    def rate(key: str) -> float:
        return p[f"lc_{key}"] if long_ctx else p[key]

    cost = (
        uncached_in * rate("in")
        + cache_write * rate("in") * write_mult
        + cached_in * rate("cached")
        + output_tokens * rate("out")
    ) / 1_000_000
    return cost * tier_mult * residency_mult
```

**量化悬崖效应（GPT-6 Sol，2K 输出）：** 一份 270K Token 的提示词成本为 (270,000 × $2 + 2,000 × $10) / 1M = **$0.56**；而一份 275K Token 的提示词成本为 (275,000 × $4 + 2,000 × $15) / 1M = **$1.13**。仅多出五千个 Token，账单便直接翻倍。Claude Haiku 5.5 的起点更低、坡度更陡：一份 99K Token 的提示词配 2K 输出成本为 (99,000 × $0.10 + 2,000 × $0.50) / 1M = **$0.0109**，而一份 101K Token 的提示词成本为 (101,000 × $0.50 + 2,000 × $2.50) / 1M = **$0.0555**，仅增加 2K Token 就暴涨约 5 倍。由于已缓存的 Token 同样计入 Haiku 的阈值，缓存长前缀也无法规避这一跳变。在 Claude Fable 5.1 上，900K Token 提示词与 9K 提示词同按每 1M $10 计费；而在 GPT-6 Astra 上，同等长度的提示词则按每 1M $20 计费。长上下文 RAG 的架构决策如今在很大程度上也是定价决策。

### 典型场景成本计算示例

**场景 1：RAG 聊天机器人**
```
单次请求：
- 系统提示词：500 tokens
- 检索上下文：2,000 tokens
- 用户消息：100 tokens
- 模型回复：300 tokens

输入：2,600 tokens，输出：300 tokens

GPT-6 Sol 或 Claude Sonnet 5.5：(2600 × $2 + 300 × $10) / 1M = 每次请求 $0.0082
GPT-6 Luna：                    (2600 × $0.10 + 300 × $0.50) / 1M = 每次请求 $0.00041

在 GPT-6 Sol 上按每日 10,000 次请求计算：
每日：$82
每月：$2,460
（若评测集验证质量达标，改用 GPT-6 Luna 为每日 $4.10、每月 $123）
```

**场景 2：文档摘要**
```
单份文档：
- 文档正文：8,000 tokens
- 摘要输出：500 tokens

GPT-6 Sol 成本：(8000 × $2 + 500 × $10) / 1M = $0.021

1,000 份文档：$21
10,000 份文档：$210（使用 Batch API：$105）
```

### 月度成本预测

```python
def project_monthly_cost(
    requests_per_day: int,
    avg_input_tokens: int,
    avg_output_tokens: int,
    model: str,
    **kwargs,
) -> dict:
    per_request = request_cost(
        model, avg_input_tokens, avg_output_tokens, **kwargs
    )

    daily = per_request * requests_per_day
    monthly = daily * 30
    yearly = monthly * 12

    return {
        "per_request": per_request,
        "daily": daily,
        "monthly": monthly,
        "yearly": yearly
    }

# 示例
costs = project_monthly_cost(
    requests_per_day=50000,
    avg_input_tokens=2000,
    avg_output_tokens=400,
    model="gpt-6-sol"
)
# 输出：每次请求 $0.008，每日 $400，每月约 $12,000
```

---

## 成本优化策略

### 策略 1：模型路由（Model Routing）

将请求路由到合适级别的模型：

```python
class ModelRouter:
    def __init__(self):
        self.classifier = load_complexity_classifier()

    def route(self, query: str, context: str) -> str:
        complexity = self.classifier.predict(query)

        if complexity < 0.3:
            return "gpt-6-luna"     # 简单查询：$0.10 / $0.50
        elif complexity < 0.7:
            return "gpt-6.1-terra"  # 中等查询：$1 / $5，OpenAI 于 10 月恢复的档位
        else:
            return "gpt-6.1-sol"    # 复杂查询：$2 / $10

    def route_with_fallback(self, query: str, context: str) -> str:
        # 先尝试低价模型
        response = self.try_model("gpt-6-luna", query, context)

        if self.is_quality_sufficient(response):
            return response

        # 降级回退到高价模型
        return self.try_model("gpt-6.1-sol", query, context)
```

**潜在节省：** 50%-70%，且对质量影响极小。目前 GPT-6 Luna 与 GPT-6.1 Sol 在输入和输出价格上的档位差距已扩大到 20 倍，而 GPT-6.1 Terra 的价格为 Sol 的一半，因此路由策略的收益比一年前更高。Anthropic 同样具备这三个梯队（Haiku 5.5、Sonnet 5.5、Opus 5.5），前提是 Haiku 的请求流量保持在 100K Token 以下的 Prompt 长度内。

### 策略 2：Prompt 优化（Prompt Optimization）

在不损失质量的前提下减少 Token 数量：

```python
# 优化前：2,500 tokens
system_prompt = """
You are a helpful customer support assistant for Acme Corp.
You have access to our product documentation and should answer
questions accurately and helpfully. Always be polite and professional.
If you don't know something, say so rather than making things up.
Format your responses clearly with bullet points when listing items.
[... more verbose instructions ...]
"""

# 优化后：800 tokens
system_prompt = """
You are Acme Corp's support assistant.
Rules:
- Answer from provided context only
- Admit uncertainty
- Use bullet points for lists
- Be concise
"""

# 在 GPT-6 Sol 上的节省：1,700 tokens × $2/1M = 每次请求 $0.0034
# 按每天 1 万次请求计算：$34/天 = $1,020/月（尚未计入缓存，启用缓存后可进一步压低）
```

### 策略 3：缓存（Caching）

为重复或相似的查询缓存响应：

```python
class ResponseCache:
    def __init__(self, ttl_seconds: int = 3600):
        self.exact_cache = TTLCache(maxsize=10000, ttl=ttl_seconds)
        self.semantic_cache = SemanticCache(threshold=0.95)

    def get_or_generate(self, query: str, context: str) -> tuple[str, bool]:
        # 检查精确缓存
        cache_key = self.make_key(query, context)
        if cache_key in self.exact_cache:
            return self.exact_cache[cache_key], True  # 缓存命中

        # 检查语义缓存
        similar = self.semantic_cache.find_similar(query)
        if similar:
            return similar.response, True  # 语义命中

        # 生成新响应
        response = self.generate(query, context)
        self.exact_cache[cache_key] = response
        self.semantic_cache.add(query, response)

        return response, False  # 缓存未命中

# 缓存命中率为 30% 时：
# 基准成本：$3,000/月
# 启用缓存后：$2,100/月
# 节省金额：$900/月
```

### 策略 4：批处理与服务等级（Batch Processing and Service Tiers）

任何不需要人工实时等待的任务都应放到更便宜的服务等级中：

```python
# 实时调用：支付全价
for query in queries:
    response = model.generate(query)

# Batch API（OpenAI、Anthropic、Google 以及通过 OpenRouter 调用 70+ 个模型均享 5 折）：
batch_responses = model.batch_generate(queries)
# 成本：实时定价的 50%，24 小时内返回结果

# Flex 弹性等级（OpenAI、Gemini、Bedrock）：常规 API 同样享受 0.5x 价格，
# 代价是处理速度更慢、优先级更低
```

如今的服务等级阶梯已从 0.5x（Batch、Flex）经过 Standard 一直延伸到 2x（OpenAI Fast、Anthropic fast mode）和 6x（OpenAI Ultrafast）。延迟服务等级目标（SLO）本质上是一项成本决策：将每类工作负载（交互式、Agent 内循环、离线任务）映射到对应等级，并核算综合费率。

### 策略 5：输出长度控制（Output Length Control）

合理限制响应长度：

```python
# 减少不必要的输出
response = model.generate(
    prompt=prompt,
    max_tokens=300,  # 限制输出（在推理模型上，该预算包含思考过程）
    stop=["\n\n"]    # 在自然段落分隔处停止
)

# 对 GPT-6 Sol 的成本影响：
# 优化前：平均 500 个输出 token = 每次请求 $0.005
# 优化后：平均 250 个输出 token = 每次请求 $0.0025
# 节省：输出成本降低 50%
```

### 策略 6：Prompt 长度路由（Prompt-Length Routing）

将 Claude Haiku 5.5 的 Prompt 控制在 100K Token 及以内（缓存 Token 也计入其中），OpenAI 的 Prompt 控制在 272K 及以内，xAI 的 Prompt 控制在 200K 以内；或者将长 Prompt 路由到采用统一费率的模型（Claude Sonnet 5.5、Opus 5.5 或 Fable 5.1）。在阈值附近将检索到的上下文裁减几千个 Token，即可使 OpenAI 的单次请求成本减半，并使 Haiku 5.5 的成本降低 80%；一旦超过阈值线，采用上下文压缩、RAG 或切换其他模型通常比对每个 Token 支付 2x 到 5x 的费用更划算。请使用目标模型的分词器（Tokenizer）测量 Prompt 长度：对于同一段文本，Haiku 5.5 计算出的 Token 数比 Haiku 4.5 多出约 30%。

### 成本优化汇总

| 策略 | 实施工作量 | 潜在节省 |
|------|------------|----------|
| 模型路由 | 中 | 50-70% |
| **上下文缓存（Context Caching）** | 低 | **90-97.5%（已缓存输入）** |
| Prompt 优化 | 低 | 20-40% |
| 响应缓存 | 中 | 20-40% |
| Batch / Flex 等级 | 低 | 50%（OpenAI、Anthropic、Google、OpenRouter） |
| Prompt 长度路由 | 低 | 接近 OpenAI 或 xAI 阈值时最高 50%，接近 Haiku 5.5 阈值时最高 80% |
| 错峰调度（Off-peak scheduling） | 低 | 50%（DeepSeek） |

---

## 上下文缓存经济学（Context Caching Economics）

**基本原则依然成立：** 如果一个稳定前缀（System Prompt、工具定义、共享语料库）超过几千个 Token，并且会在 TTL 内被复用，就应当缓存它。2026 年的变化在于不同模型的缓存条款各不相同，因此必须按具体模型逐一算账。

**盈亏平衡点：** 缓存需要支付一次性的写入溢价 `(write_mult - 1)`，并在每次重读时节省 `(1 - read_mult)`，因此：

`盈亏平衡重读次数（break-even rereads） = (write_mult - 1) / (1 - read_mult)`

| 模型 | 输入价格 | 缓存写入 | 缓存读取 | TTL | 盈亏平衡重读次数 |
|------|----------|----------|----------|-----|------------------|
| Claude Fable 5.1 | $10.00 | $12.50 (5 分钟) / $20.00 (1 小时) | $0.25 (0.025x) | 5 分钟或 1 小时 | 0.26 / 1.03 |
| Claude Opus 5.5 | $4.00 | $5.00 / $8.00 | $0.20 (0.05x) | 5 分钟或 1 小时 | 0.26 / 1.05 |
| Claude Sonnet 5.5 | $2.00 | $2.50 / $4.00 | $0.10 (0.05x) | 5 分钟或 1 小时 | 0.26 / 1.05 |
| Claude Haiku 5.5（Prompt ≤ 100K） | $0.10 | $0.125 / $0.20 | $0.01 (0.1x) | 5 分钟或 1 小时 | 0.28 / 1.11 |
| GPT-6.1 Sol | $2.00 | $2.50 (30 分钟) / $5.00 (12 小时) | $0.10 (0.05x) | 30 分钟或 12 小时 | 0.26 / 1.58 |
| GPT-6.1 Terra | $1.00 | $1.25 / $2.50 | $0.05 (0.05x) | 30 分钟或 12 小时 | 0.26 / 1.58 |
| GPT-6 Sol | $2.00 | $2.50 / $5.00 | $0.20 (0.1x) | 30 分钟或 12 小时 | 0.28 / 1.67 |
| GPT-6 Astra | $10.00 | $12.50 / $25.00 | $1.00 (0.1x) | 30 分钟或 12 小时 | 0.28 / 1.67 |
| Gemini 4 Argon | $2.00 推广价（12 月 1 日起 $4.00） | 无（仅支持隐式缓存） | $0.10（12 月 1 日起 $0.20），0.05x | 隐式；不可控制 | 无写入溢价，但无法控制命中 |
| Gemini 3.8 Flash | $0.75 推广价 | - | $0.075 推广价（2027 年 1 月 1 日起 $0.15）+ 每百万 Token 每小时存储费 $0.50 推广价（2027 年 1 月 1 日起 $1.00） | 显式缓存按存储小时数计费 | 取决于存储时长 |

盈亏平衡点低于 1 意味着**在 TTL 内只需复用一次即可收回写入成本**。Anthropic 的 1 小时写入和 OpenAI 的 12 小时写入都需要至少重读两次才能回本，因此只有当空闲间隔超过短 TTL 且期间会反复复用前缀时，才适合购买长 TTL。

**缓存在何处改变模型选型。** 假设一个 50 轮的 Agent 循环，带有 100K Token 的稳定前缀（工具定义加上代码仓库上下文），采用 5 分钟或 30 分钟 TTL，仅计算前缀成本：

| 模型 | 未缓存前缀成本（50 轮） | 已缓存前缀成本（1 次写入 + 49 次读取） |
|------|-------------------------|----------------------------------------|
| Claude Fable 5.1 | $50.00 | $1.25 + 49 × $0.025 = $2.48 |
| GPT-6 Astra | $50.00 | $1.25 + 49 × $0.10 = $6.15 |
| Claude Opus 5.5 | $20.00 | $0.50 + 49 × $0.02 = $1.48 |
| Claude Sonnet 5.5 | $10.00 | $0.25 + 49 × $0.01 = $0.74 |
| GPT-6.1 Sol | $10.00 | $0.25 + 49 × $0.01 = $0.74 |
| GPT-6.1 Terra | $5.00 | $0.125 + 49 × $0.005 = $0.37 |
| Claude Haiku 5.5（每轮均超 100K） | $2.50 | $0.0625 + 49 × $0.005 = $0.31 |

可以得出三条经验教训。第一，启用缓存后，前缀不再是主要成本驱动因素：50 轮下来，缓存后的 Opus 5.5 只比缓存后的 Sonnet 5.5 贵约 74 美分，且远低于未缓存的 Sonnet，因此它们之间真正的成本差异在于输出 Token 和推理 Token（Reasoning Tokens）。第二，相同的标价背后隐藏着不同的缓存成本：Fable 5.1 和 Astra 的输入标价均为 $10，但 Astra 0.1x 的读取倍率使同一段缓存前缀的成本贵出约 2.5 倍。第三，Haiku 5.5 的价格悬崖会与缓存产生联动：100K 前缀加上任意用户输入轮次就会跨过阈值，导致即使几乎全部命中缓存，每一轮仍按高费率计费。如果将同一前缀裁减到 95K 并保持对话轮次简短，缓存成本就会降到约 $0.06；若放任 Agent 的历史记录膨胀超过 100K，Haiku 就不再是低价档位。

**生产环境中容易踩的坑：**
- **OpenAI**（GPT-5.6 及更高版本）：最小可缓存 Prompt 为 1,024 个 Token；`prompt_cache_options.ttl` 接受 `"30m"`（默认）或 `"12h"`（自 10 月 20 日起仅限 Responses API），两者的缓存读取费用相同。更早期的 OpenAI 模型没有写入费用，且使用 `prompt_cache_retention`。272K 的长上下文费率同样适用于已缓存 Token。
- **Anthropic**：Opus 5.5 的最小可缓存 Prompt 为 512 个 Token。在 Fable 5.1、Opus 5.5 和 Sonnet 5.5 上，思考块（Thinking Blocks）与对话前缀绑定：修改 System Prompt、工具或早期消息会导致思考块被丢弃，对于 2026 年 8 月 31 日及之后创建的账号则会直接返回 400 错误。应当把对话历史视为仅追加（append-only），这与保持缓存温热的工程规范是一致的。`inline-tools-2026-09-15` 测试版支持在对话中途添加工具而不丢失缓存。
- **Gemini** 的显式缓存（Explicit Caching）按小时累计存储费，因此写入后长期闲置的缓存可能得不偿失。Gemini 4 Argon 仅支持隐式缓存（Implicit Caching），为早期 Gemini 模型编写的显式缓存代码在该模型上不会生效；此时应改为追踪响应中报告的已缓存 Token 数。
- **Anthropic Haiku 5.5**：缓存读取和写入都会计入 100K Token 阈值，因此缓存只能降低单 Token 费率，而无法把长 Prompt 留在低价档位中。
- **保持可观测性。** OpenAI 的 Prompt Cache Diagnostics 已于 2026 年 9 月 8 日正式发布（GA），Anthropic 的缓存诊断功能于 9 月 23 日发布。应当将缓存命中率作为 SLO 进行追踪；Prompt 改写和模型版本升级都可能悄无声息地让命中率归零。

OpenAI 和 Anthropic 均支持将 Batch 折扣（50%）与缓存叠加使用。关于这些折扣如何映射到服务栈内部的 KV 复用机制，请参阅 [KV Cache 与上下文缓存](../04-inference-optimization/02-kv-cache-and-context-caching.md)。

---

## 自托管与 GPU 云套利（Self-Hosting & GPU Cloud Arbitrage）

**预留实例与 Serverless 的权衡：**

| 维度 | Serverless（RunPod / Together） | 预留实例（Lambda / AWS） |
|------|---------------------------------|--------------------------|
| **突发容量** | 无限（存在冷启动） | 固定 |
| **利用率** | 仅按计算时间付费 | 7×24 小时固定成本 |
| **TCO 盈亏平衡** | **利用率 < 40% 时更划算** | **利用率 > 40% 时更划算** |

**架构师级细节：**
“GPU 云套利（GPU Cloud Arbitrage）”是指根据**竞价实例（Spot Instance）的可用性**在不同云厂商之间迁移生产负载。诸如 **Skypilot** 之类的工具可以自动化这一过程，通过在全球范围内追踪“低需求”区域，最多可节省 60% 的自托管成本。MoE 模型降低了每个 Token 的激活计算量，但并未减少存放模型权重所需的显存：Llama 4 Scout（总参数 109B）在 INT4 精度下可装入单张 H100，Maverick（总参数约 400B）需要一台 8x H100 节点，而小米表示 MiMo-V2.6-Flash（309B / 15B 激活）可装入一台 8 卡 GPU 节点。

**2026 年 GPU 价格与 API 价格走势相反，并在进入 11 月后继续上涨。** 11 月 5 日的 Silicon Data 租赁指数显示，B200 为 $6.70/GPU-小时（高于 11 月 1 日的 $6.50 和 10 月 7 日的 $5.88，四周内上涨约 14%），H200 为 $3.51，H100 为 $2.97，B300 持平于 $7.56；阅读时请查看每日报价表，因为各指数页面的 FAQ 显示的是过时的“当前”价格。按需实例（On-demand）标价方面：在 11 月 16 日 00:00 UTC（计划生效时间）之前，Lambda 8 卡实例上的 H100 SXM 为 $3.99/GPU-小时，B200 为 $6.69/GPU-小时；生效后的新标价为 8x HGX H100 $4.59、8x HGX B200 $7.69（上涨约 15%），单卡 H100 SXM 为 $4.89，B200 SXM6 为 $7.99。RunPod（11 月 4 日更新）的报价为：H100 SXM $2.69（社区云）/ $3.99（安全云）、B200 $5.98 / $7.99、B300 $6.94 / $8.99；其安全云价格在 10 月份上涨了 14% 到 18%。长租期更便宜：9 月 7 日的数据显示，12 个月租期的 B200 平均价格为 $5.39，而 3 个月租期为 $5.73。

### 何时适合自托管

```
规模化下的 API 成本（每月 100 万次请求，每次 2,000 输入 + 500 输出 tokens）：
- Claude Opus 5.5：               $8,000 + $10,000 = $18,000/月
- Claude Sonnet 5.5 / GPT-6 Sol： $4,000 +  $5,000 =  $9,000/月
- GPT-6.1 Terra：                 $2,000 +  $2,500 =  $4,500/月
- DeepSeek V4.1-Flash（高峰期）：   $600 +    $600 =  $1,200/月（低谷期减半）
- GPT-6 Luna 或 Claude Haiku 5.5：  $200 +    $250 =    $450/月（Haiku 仅限 Prompt 保持在 100K 以下）
- MiMo-V2.6-Flash（OpenRouter）：   $280 +    $140 =    $420/月

在一台 8x H100 节点上自托管 MiMo-V2.6-Flash（309B / 15B 激活，MIT 协议）：
- GPU：8 × $2.97/GPU-小时（11 月 5 日指数）× 730 = $17,345/月
       （按 Lambda 按需价格 8 × $3.99 计算为 $23,302/月；
        11 月 16 日调价至 $4.59 后为 $26,806/月）
- 工程人力时间：$5,000/月（0.5 FTE）
- 运维开销：$2,000/月
- 总计：约 $24,300 至 $33,800/月（尚未计入 N+1 冗余）
```

在这个请求量级下，自托管会输给**每一个** API 方案，甚至包括 Opus。过去“每月超过大约 50 万次请求就应自托管”的经验法则，是建立在“API 只有高价前沿模型”的假设上的；在闭源模型出现 $0.10 / $0.50 档位且托管开源权重低至 $0.14 / $0.28 的今天，这条法则已经失效。如今的盈亏平衡点取决于利用率：单台节点每月必须替代掉约 $24K 的 API 支出（按 11 月 16 日 Lambda 按需费率计算则约为 $34K）。按照上述请求结构，这相当于 Sonnet 5.5 或 GPT-6 Sol 的约 270 万次月请求、GPT-6.1 Terra 的约 540 万次月请求，而对比 GPT-6 Luna 则需要约 5,400 万次请求（约 1,340 亿 Token，即全天候约 52K Token/秒）。在相信其中任何一组数字之前，请务必实测目标模型在你自己负载下的实际吞吐量。

### 自托管成本构成

| 成本项 | 月度成本 | 说明 |
|--------|----------|------|
| GPU 算力 | $5K-50K | 单台 8x H100 节点为 $17K-27K；高可用（HA）方案需翻倍 |
| 存储 | $200-500 | 模型权重、日志 |
| 网络 | $100-500 | 出网流量、负载均衡 |
| 工程人力 | $5K-15K | 兼职全职人力（FTE）负责运维 |
| 监控 | $100-500 | 可观测性工具 |

### 按模型规模划分的 GPU 需求

| 模型规模 | GPU 配置 | 预估月度成本 |
|----------|----------|--------------|
| 7B (INT4) | 1x A10G | $500-800 |
| 7B (FP16) | 1x A100 40GB | $1,500-2,500 |
| 70B (INT4) | 2x A100 80GB | $5,000-8,000 |
| 70B (FP16) | 4x A100 80GB | $10,000-15,000 |
| 405B 稠密模型 (INT4)，例如 Llama 3.1 405B | 8x H100 | $17,000-27,000 |
| ~300B MoE，~15B 激活（MiMo-V2.6-Flash） | 1 台 8 卡 GPU 节点 | $17,000-27,000 (H100) |
| ~1T MoE，~42B 激活（MiMo-V2.6-Pro） | 2 台 8 卡 GPU 节点（小米 SGLang 方案中的 16 路张量并行） | $35,000-54,000 (H100) |

H100 各行假设每 GPU 小时价格为 $2.97-4.59（从 Silicon Data 指数到 Lambda 11 月 16 日按需费率区间）。极限量化正在改变小参数端的需求：Ternary Bonsai 2 27B 以每权重 1.72 比特将 Qwen3.8-27B 基座压缩至 5.95 GB（Apache 2.0），但需要依赖 PrismML 的推理分支版本。

### 决策框架

```
在以下情况选择 API：
- 请求量无法让 GPU 节点全天候保持高负载
- 缺乏机器学习运维（MLOps）专业能力
- 需要最高质量（前沿模型）
- 需要快速迭代

在以下情况选择自托管：
- 持续流量足以打满节点（核算时请与“经过路由后的 API 账单”对比）
- 拥有机器学习基础设施团队
- 存在 API 无法满足的数据隐私或数据驻留（Data Residency）要求
- 负载可预测且稳定
- 需要定制微调（OpenAI 将于 2027 年 1 月 6 日停止新建微调任务）

无论选择哪种方案，都应先核查许可证：
- MIT / Apache 2.0：MiMo-V2.6、GLM-5.3-Flash、DeepSeek V4.1-Flash(-1017)、Ling-3.1-flash、
  Beam 1.0、Hy4 预览版（仅限预览检查点）、Qwen3.8-27B
- 设有限制条款（Gated）：Mistral Large 4（任何 MaaS 业务均需单独许可）、Qwen Community 1.0
  （任何 MaaS 或编程/办公助手业务均受限）、Muse Spark Open、Kimi K3 与
  Kimi K3.1 Pro（年收入超过 2,000 万美元的 MaaS 需商业协议）、MiniMax-M3.1-Flash（任何商业用途需通知，
  年收入超过 2,000 万美元需书面授权）、Step 5 Preview（收入超 2,000 万美元的 MaaS 以及任何品牌终端设备）、
  Qwen3.8-Max（收入超 5,000 万美元的 MaaS/助手）、GLM-5.3（收入超 100 亿美元的 MaaS 需安全审查）、
  Mistral Medium 3.5（月收入超过 2,000 万美元则无授权）
```

---

## 总拥有成本（Total Cost of Ownership, TCO）

### TCO 构成

```python
def calculate_tco(scenario: dict) -> dict:
    # 直接成本
    api_or_compute = scenario["monthly_api_cost"]

    # 工程人力成本
    development = scenario["dev_hours"] * scenario["engineer_rate"]
    maintenance = scenario["maintenance_hours"] * scenario["engineer_rate"]

    # 基础设施
    vector_db = scenario["vector_db_cost"]
    monitoring = scenario["monitoring_cost"]

    # 间接成本
    downtime_risk = scenario["expected_downtime_hours"] * scenario["revenue_per_hour"]

    monthly_tco = (
        api_or_compute +
        development / 12 +  # 按年度分摊
        maintenance +
        vector_db +
        monitoring +
        downtime_risk
    )

    return {
        "monthly_tco": monthly_tco,
        "yearly_tco": monthly_tco * 12,
        "breakdown": {
            "llm": api_or_compute,
            "engineering": development / 12 + maintenance,
            "infrastructure": vector_db + monitoring,
            "risk": downtime_risk
        }
    }
```

### TCO 对比示例

**场景：客服机器人（每月 5 万次请求，在 Claude Sonnet 5.5 上每次 3,000 输入 + 400 输出 Token）**

| 成本项 | 基于 API | 自托管 |
|--------|----------|--------|
| LLM 成本 | $500 | $2,000（单张 H100） |
| 向量数据库 | $70 | $200 |
| 工程人力（月度） | $500 | $3,000 |
| 监控 | $100 | $200 |
| **月度总计** | **$1,170** | **$5,400** |

*在此规模下，API 方案便宜得多，优势明显。*

**场景：大规模 RAG（每月 200 万次请求，每次 4,000 输入 + 500 输出 Token）**

| 成本项 | API（全部使用中端模型） | API（路由方案：70% GPT-6 Luna，30% GPT-6 Sol） | 自托管（一台 8x H100 节点） |
|--------|--------------------------|------------------------------------------------|----------------------------|
| LLM 成本 | $26,000 | $8,710 | $17,100 |
| 向量数据库 | $500 | $500 | $1,000 |
| 工程人力（月度） | $1,000 | $1,500 | $8,000 |
| 监控 | $200 | $200 | $500 |
| **月度总计** | **$27,700** | **$10,910** | **$26,600** |

*自托管仅勉强胜过未加路由的全中端模型 API 账单，而且这还没有加上用于冗余的第二台节点。经过路由的 API 账单则比自托管便宜 2 倍以上。在每月 200 万次请求的规模下，选择自托管应当出于控制权、数据驻留、许可证或微调权重的需求，而不是为了省钱。*

---

## 面试题

### 问：你会如何为一个高并发 RAG 应用优化成本？

**高分回答：**
我会分层次推进成本优化：

**1. 架构优化：**
- 模型路由：用低价模型处理简单查询
- 缓存：在稳定前缀上使用服务商的前缀缓存，并结合精确与语义响应缓存（30%-40% 的查询可能可缓存）
- Prompt 压缩：精简 System Prompt 的 Token 数，并将 Prompt 控制在长上下文阈值以下（OpenAI 为 272K，Claude Haiku 5.5 为 100K）

**2. 模型选型：**
```
请求结构：2,600 输入 + 300 输出 tokens
简单查询（60%）：GPT-6 Luna，每次请求 $0.00041
复杂查询（40%）：GPT-6 Sol，每次请求 $0.0082
加权平均：每次请求 $0.0035（对比全部使用 GPT-6 Sol 的 $0.0082）
节省：57%
```

**3. 基础设施：**
- 使用 Batch 或 Flex 等级处理 Embedding 刷新与离线 Eval（便宜 50%）
- 合理配置向量数据库规格（避免过度配置）
- 在可行场景使用竞价实例（Spot Instances）

**4. 监控：**
- 按查询类型和任务维度追踪成本，而不仅仅是按 Token 统计
- 将缓存命中率作为 SLO 进行追踪
- 针对异常消耗设置告警，并在支出上限硬性阻断流量之前发出预警

### 问：在什么情况下你会推荐自托管而不是调用 API？

**高分回答：**
决策取决于以下几个核心因素：

**利用率，而非请求总数：**
- 一台 GPU 节点无论是否繁忙，每月都要花掉 $17K-23K，因此关键在于持续流量能否替代掉同等规模的 API 支出
- 对比中端 API（$2 / $10）时，通常在每月数百万次请求时达到平衡；而对比 GPT-6 Luna（$0.10 / $0.50）时，则需要每月数千万次请求
- 我始终拿自托管与“经过路由后的 API 账单”作比较，绝不拿前沿模型的标价直接对比

**团队能力：**
- 没有 MLOps 团队：无论规模多大都选 API
- 基础设施团队强大：可以更早考虑自托管

**质量与许可证：**
- 需要绝对顶尖的效果：选 API（前沿模型）
- 够用即可：在核查许可证后可选自托管开源模型（Mistral Large 4、Muse Spark Open、Kimi K3 与 K3.1 Pro、MiniMax-M3.1-Flash、GLM-5.3、Qwen 以及 Mistral Medium 3.5 均带有商业限制条款）

**其他因素：**
- 数据隐私：可能迫使采用自托管，不过支持零数据保留（Zero Data Retention, ZDR）的 API（Opus 5.5、Sonnet 5.5）已能覆盖许多场景
- 延迟控制：自托管能提供更强的可控性
- 微调需求：OpenAI 将于 2027 年 1 月 6 日停止为现有客户创建新的微调任务，这会推动定制化需求转向开源权重

**我的推进流程：**
1. 先用 API 起步，实现最快迭代
2. 构建抽象层以支持灵活切换模型
3. 当单一稳定负载的 API 支出接近两台节点（主节点加冗余）的成本时，评估自托管方案
4. 在正式切换前，先通过影子部署（Shadow Deployment）进行试点验证

### 问：你明年的成本模型使用的是今天的单 Token 价格。它会错在哪里？

**高分回答：**
单 Token 标价是成本模型中最不稳定的输入项。我会核查以下八个方面：

1. **促销价格会到期。** Gemini 4 Argon 将于 12 月 1 日翻倍至 $4 / $20，Gemini 3.8 Flash 将于 2027 年 1 月 1 日翻倍至 $1.50 / $7.50，而 OpenAI 为 GPT-5.6 Sol 的 $4 / $20 价格标注了 2026 年 11 月 30 日的截止日期但未说明之后的价格。我按正式标价做预算，把促销价视为额外红利。
2. **长上下文价格悬崖。** 在 OpenAI 上，Prompt 只要比 272K 多出 1 个 Token，整次请求就会按约 2x 输入和 1.5x 输出计费。xAI 的分界线是 200K。Claude Haiku 5.5 的分界线是 100K，且每个 Token（包括缓存读取）都会跳涨 5 倍。我会对 Prompt 长度分布进行建模，而不是只看平均值。
3. **缓存倍率因模型而异。** 不同模型的缓存读取倍率为 0.1x、0.05x 或 0.025x，OpenAI 的 30 分钟缓存写入为 1.25x、12 小时为 2.5x，而 Gemini 4 Argon 仅支持隐式缓存。哪怕标价相同，更换模型也会改变缓存后的实际成本。
4. **速度等级。** 如果产品团队要求更低延迟，Fast 等级是 2x 价格，Ultrafast 是 6x 价格。每一类工作负载都必须明确指定对应的服务等级。
5. **数据驻留（Residency）。** 在 Anthropic、OpenAI、Bedrock、Google Cloud 和 Mistral 上，区域固定处理（Region-pinned Processing）的费用大约是 1.1x。我只对确实有合规需求的租户开启该选项。
6. **按任务消耗的 Token，而非按单次调用的 Token。** 不同模型完成同一任务消耗的 Token 数可能相差数倍（Artificial Analysis 测得 GPT-6 Astra 在编程任务上的 Token 消耗约为 GPT-5.6 Sol 的三分之一，而 Step 5 Preview 的输出约为中位数的两倍）。思考 Token（Thinking Tokens）同样按输出计费。
7. **非 Token 计费项。** 按分钟计费的语音通话、托管 Agent 会话小时数、沙箱分钟数，以及 Anthropic 部分安全类别下仍会计费的拒答响应。
8. **强制迁移。** 模型退役会将流量迁移到具备新价格和新默认配置的新模型（Sonnet 4.5 于 11 月 30 日退役，GPT-5 和 o3 快照于 12 月 11 日退役，GPT-4o、GPT-4.1 及其微调模型在提前约三个月通知后于 2027 年 1 月 14 日退役，音频栈则于 2027 年初退役），此外诸如 Foundry 将 gpt-4o 2024-05-13 自动升级为 gpt-5.1 的操作，也会在代码零改动的情况下改变成本。

最终交付物应当是一份包含每个 `(model, platform)` 价格时间表、并针对日历上每个关键节点设有对应情景的模型，而不是一个单一的综合费率。

---

## 参考资料

- OpenAI 定价：https://developers.openai.com/api/docs/pricing
- OpenAI 弃用说明：https://developers.openai.com/api/docs/deprecations
- OpenAI Prompt 缓存：https://developers.openai.com/api/docs/guides/prompt-caching
- Anthropic 定价：https://platform.claude.com/docs/en/about-claude/pricing
- Anthropic 模型弃用：https://platform.claude.com/docs/en/about-claude/model-deprecations
- Google AI 定价：https://ai.google.dev/gemini-api/docs/pricing
- xAI 定价：https://docs.x.ai/developers/models
- DeepSeek 定价：https://api-docs.deepseek.com/quick_start/pricing
- Mistral 定价：https://mistral.ai/pricing/api
- Amazon Bedrock 模型生命周期：https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html
- Microsoft Foundry 模型退役时间表：https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule
- Lambda GPU 定价：https://lambda.ai/pricing
- RunPod 定价：https://www.runpod.io/pricing
- LLM 定价对比：https://pricepertoken.com/

---

*上一篇：[能力评估](02-capability-assessment.md) | 下一篇：[模型选型指南](04-model-selection-guide.md)*
