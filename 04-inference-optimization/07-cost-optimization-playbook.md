# 成本优化实战手册

AI 成本不再是“玄学”。它是可衡量、可预测且高度可优化的。中低价位档的按 Token 计费 API 价格持续下降（2026 年 9 月，GPT-6 Sol 定价为每百万 Token $2/$10，GPT-6 Luna 为每百万 Token $0.10/$0.50，至少将 GPT-5.6 Sol 和 Luna 的官网挂牌价砍半，Claude Opus 5.5 也将 Opus 档位降至 $4/$20；10 月，Claude Haiku 5.5 以 $0.10/$0.50 发布，仅为 Haiku 4.5 的十分之一，GPT-6.1 Terra 定价为 $1/$5，而 GPT-5.6 Terra 为 $2/$12），而 GPU 租赁价格在整个 2026 年却一路上涨。因此，控制成本的核心杠杆主要在于*路由（Routing）*、*缓存（Caching）*与*服务层级选择（Service-Tier Selection）*，而不仅仅是换一个更便宜的供应商。本章介绍如何在不牺牲质量的前提下将推理成本降低 10 倍的策略。

## 目录

- [AI 的单位经济效益](#the-unit-economics-of-ai)
- [模型级联（效率分层）](#model-cascading-efficiency-tiers)
- [小型语言模型（SLM）](#small-language-models-slms-for-production)
- [服务层级与价格乘数](#service-tiers-and-price-multipliers)
- [Spot 实例与 GPU 定价](#spot-instance-strategies)
- [“Token 税”优化](#the-token-tax-optimization)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## AI 的单位经济效益 <a id="the-unit-economics-of-ai"></a>

我们以给定质量基线与延迟 SLO（Service Level Objective，服务等级目标）下**每美元产出的 Token 数（Tokens per Dollar, $）**来衡量成功与否。

| 组件 | 成本驱动因素 | 优化手段 |
|------|--------------|----------|
| **计算（Compute）** | GPU 机时（$/小时） | 提高利用率（批处理 Batching）。 |
| **显存（VRAM）** | KV Cache 大小 | GQA、量化（Quantization）。 |
| **网络（Network）** | 载荷（Payload）大小 | 压缩、本地部署推理（Local serving）。 |
| **API** | 按 Token 计费 | 缓存、模型选择、服务层级（Service tier）。 |

---

## 模型级联（效率分层） <a id="model-cascading-efficiency-tiers"></a>

最有效的降本策略是使用**能够胜任该任务的最便宜模型**。

**级联模式（Model Cascading）**（截至 2026 年 11 月 2 日的每百万输入/输出 Token 挂牌价）：
1. **分类器（Classifier）**：使用极小的自托管模型（0.5B）判断查询复杂度（成本接近 $0），或使用托管的决策模型（Decision Model）：OpenAI 的 Decisions API 返回带概率的类型化答案，且仅对输入计费，未命中缓存的 Token 为每百万 $0.10（[研究雷达主题 16](../RESEARCH-RADAR.md#16-decision-models-typed-answers-with-probabilities)）。请根据自身流量校准其阈值；早期关于决策模型的论文报告其概率输出存在置信度偏低的问题。
2. **Tier 1（小模型/低价档）**：90% 的查询（问候、简单问答、信息抽取）路由至 GPT-6 Luna（$0.10/$0.50）、Claude Haiku 5.5（Prompt 不超过 100K Token 时为 $0.10/$0.50）、DeepSeek V4.1-Flash 或自托管小模型（$）。
3. **Tier 2（中等档）**：9% 的查询（复杂推理）路由至 GPT-6.1 Terra（$1/$5）、Claude Sonnet 5.5（$2/$10）、GPT-6 Sol（$2/$10）或 Gemini 3.8 Flash（2026 年 12 月 31 日前限时尝鲜价为 $0.75/$3.75；2027 年 1 月 1 日起为 $1.50/$7.50）（$$$）。
4. **Tier 3（前沿推理档）**：1% 的查询（专家级任务）在高推理强度（high reasoning effort）下路由至 Claude Opus 5.5（$4/$20）、GPT-6 Astra（$10/$50）或 Claude Fable 5.1（$10/$50）（$$$$$）。

**净收益**：相比将全部流量发往 Tier 2，总成本降低 80%。

**缓存会打破分层的单调性。** 自 10 月 7 日起，Sonnet 5.5 读取缓存输入的费率为 0.05 倍（每百万 $0.10），Opus 5.5 也为 0.05 倍（$0.20），因此命中缓存的 Opus 5.5 Token 成本仅为未命中缓存的 Sonnet 5.5 Token（$2）的十分之一。对于需要反复重读超长缓存上下文的 Agent 循环（Agent Loop），Opus 5.5 的实际成本可能低于缓存命中率不佳的 Sonnet 流量。设计级联定价时，应基于包含缓存命中率在内的*实际有效*单任务成本，而非挂牌输入价格。

**Prompt 长度同样会打破单调性。** Claude Haiku 5.5 一旦 Prompt 超过 100,000 Token，整个请求将按 $0.50/$2.50（5 倍）计费，且缓存读取和写入均计入该长度阈值。不断累积 Agent 历史记录的 Tier 1 路由会在未更改任何路由规则的情况下悄然滑入 5 倍高价区间，因此务必将 Haiku 5.5 的上下文限制或压缩在阈值以下，或将长 Prompt 路由至其他模型。

---

## 面向生产的小型语言模型（SLM） <a id="small-language-models-slms-for-production"></a>

小型开源模型（IBM Granite 4.2 3B 和 8B、Gemma 4 12B、Qwen3.8-27B）以及最低价的 API 档位（GPT-6 Luna、Claude Haiku 5.5）如今在大多数基准测试中已追平或超越 2023 年初版的 GPT-4。
- **适用场景**：实体抽取、情感分析、简单 RAG、路由分发。
- **成本**：每 Token 价格比 $10/$50 的天花板档位（Claude Fable 5.1、GPT-6 Astra）便宜约 100 倍（GPT-6 Luna 和 Claude Haiku 5.5 均为 $0.10 / $0.50）；自托管小模型仅在高利用率下才能做到更低。关于 Haiku 5.5 有两点注意事项：该费率仅适用于不超过 100K Token 的 Prompt，且其新版分词器（Tokenizer）对相同文本生成的 Token 数量比 Haiku 4.5 多约 30%，因此单位文本的实际节省幅度小于价目表看起来的水平。
- **延迟**：短输出响应时间 < 100ms。

### 价格底线：GPT-6 Luna 与 DeepSeek V4.1-Flash

DeepSeek V4 Flash（发布于 2026 年 4 月 24 日）在首发时将价格底线定格在每百万 Token $0.14 / $0.28。此后定价有所调整。DeepSeek 于 2026 年 8 月 16 日引入峰谷时段计费（peak and off-peak billing），随后于 9 月 10 日发布 **V4.1-Flash**（`deepseek-flash`），高峰时段输入 $0.30 / 输出 $1.20，非高峰时段半价（$0.15 / $0.60），缓存命中在高峰时段为 $0.006，非高峰时段为 $0.003。高峰时段仅限工作日的 UTC 01:00-04:00 和 06:00-10:00（不含中国法定节假日），因此周末全天均为非高峰时段。**V4-Pro**（V4-Pro-0813）继续保留，高峰 $1.32 / $3.96，非高峰 $0.66 / $1.98；原计划于 9 月 14 日将 V4-Pro 流量重路由至 V4.1-Flash 的方案已于 9 月 11 日撤回。

目前最便宜的闭源档位在价格上已经低于它：**GPT-6 Luna** 定价 $0.10 / $0.50（缓存输入 $0.01），即便在 DeepSeek 非高峰时段（$0.15 / $0.60）下，其未命中缓存的输入和输出价格也更胜一筹；而 **Claude Haiku 5.5**（10 月 7 日）在不超过 100K Token 的 Prompt 上与 Luna 的挂牌价和缓存价持平。DeepSeek 仅存的优势在于其更低的缓存命中价格（高峰 $0.006、非高峰 $0.003，对比 $0.01）以及可自托管的 MIT 开源权重；自 10 月 17 日起，`deepseek-flash` 别名已切换至 V4.1-Flash-1017 构建版本提供服务，因此请务必对你实际调用的别名重新运行 Eval 评测。对于大流量批处理任务，实际的价格底线策略是在“GPT-6 Luna、Claude Haiku 5.5，或调度至非高峰时段用于高缓存占比任务（基于共享知识库的 RAG、代码库 Agent）的 DeepSeek V4.1-Flash”之中，根据自身任务的 Eval 质量来择优选择。做最终选型前，请前往 [DeepSeek 定价页面](https://api-docs.deepseek.com/quick_start/pricing) 和 [OpenAI 定价页面](https://developers.openai.com/api/docs/pricing) 核实最新价格。

---

## 服务层级与价格乘数 <a id="service-tiers-and-price-multipliers"></a>

如今仅靠切换服务层级（Service Tiers），同一个模型的价格跨度就可达约 12 倍，因此成本模型需要针对不同工作负载类别（交互式、Agent 内循环、离线任务）制定层级策略，而非只设定单一的按 Token 计费单价。

| 调节杠杆 | 相对标准价乘数 | 适用平台（截至 2026 年 11 月 2 日） |
|----------|----------------|--------------------------------------|
| **Batch / Flex（批处理 / 弹性）** | 0.5x | OpenAI Batch 与 Flex、Gemini Batch 与 Flex、Bedrock Flex、Anthropic Batch；OpenRouter 的 Batch API（2026 年 9 月 22 日）在 70 多个模型上普遍提供 5 折优惠，测试期间批处理中位完成时间为 7 分钟 |
| **非高峰调度（Off-peak scheduling）** | 0.5x | DeepSeek 非高峰时段及周末 |
| **缓存读取（Cache reads）** | 典型为 0.1x；Opus 5.5、Sonnet 5.5、GPT-6.1 Sol 和 GPT-6.1 Terra 为 0.05x；Fable 5.1 为 0.025x | 所有主流 API。缓存写入在 Anthropic（5 分钟 TTL）和 OpenAI GPT-5.6+（30 分钟 TTL）上为 1.25x，Anthropic 的 1 小时缓存为 2x，OpenAI 的 12 小时缓存（10 月 20 日上线）为 2.5x |
| **Priority / Fast（优先 / 快速）** | 约 1.75x 至 2.5x | OpenAI Fast 为 2x（GPT-5.5 上为 2.5x）；Gemini Priority 约 1.8x；Bedrock Priority 为 1.75x；Anthropic 在 Opus 5.5 上的快速模式为 $8/$40（2x；自 10 月 15 日起结束研究预览，上线于 Claude API、Google Cloud 上的 Claude 模型（Anthropic 托管）及 Foundry 的 Azure 托管部署；Opus 4.8 快速模式将于 11 月 30 日下线） |
| **Ultrafast（超快）** | 6x | OpenAI：自 2026 年 9 月 29 日起在 GPT-6 Astra 上正式商用（GA）（Bedrock 上的 Astra 同样提供），自 10 月 8 日起向所有 API 用户开放 GPT-6.1 Sol 的超快模式（$12/$60） |
| **长上下文（Long context）** | 整个请求重新计价 | OpenAI 超过 272K 输入 Token 时触发（GPT-6 Sol $4/$15，GPT-6.1 Terra $2/$7.50）；Claude Haiku 5.5 超过 100K Prompt Token 时触发，计入缓存读写（$0.50/$2.50，5x）；xAI 在达到 200K+ 时所有 Token 翻倍；其他 Claude 4.6 及更新模型在 1M 以内保持统一费率 |
| **数据驻留（Data residency）** | 约 1.1x | Anthropic `inference_geo: "us"`、OpenAI 数据驻留端点、Bedrock 与 Google Cloud 上的区域化 Claude、Mistral EU |

需要注意两个陷阱。第一，长上下文附加费一旦跨过阈值，将对*整个*请求生效：将 280K Token 的 GPT-6 Sol Prompt 裁剪到 270K，输入单价直接减半，输出单价降低三分之一；而在 Haiku 5.5 上，一个 101K Token 的 Prompt 输入费用约为 $0.05，而 99K Token 仅约 $0.01。第二，做预算时应对促销价按官网挂牌价核算：Gemini 4 Argon 仅在 11 月 30 日前按 $2/$10 计费，12 月 1 日起恢复 $4/$20；Gemini 3.8 Flash 的尝鲜价将于 12 月 31 日结束；OpenAI 对 GPT-5.6 Sol 的促销价仅承诺“至少维持至 2026 年 11 月 21 日”。

---

## Spot 实例策略 <a id="spot-instance-strategies"></a>

对于非实时工作负载（批处理、数据抽取），应使用 **GPU Spot 实例（Spot Instances）**（AWS Spot、Google Cloud Spot VMs、Azure Spot）。

- **风险**：GPU 可能在极短的提前通知后被回收：AWS 为 2 分钟，Google Cloud 和 Azure 约为 30 秒。
- **缓解措施**：使任务具备可重启性。定期对批处理进度进行检查点（Checkpoint）持久化，保持请求幂等性（Idempotent），并在收到回收信号时将正在处理的请求重新入队。支持将 KV Cache 分层卸载（Tiered KV Offload）至共享存储的推理引擎可以在实例被回收后保留前缀缓存（Prefix Cache），但切勿指望在途解码状态（in-flight decode state）能实现实时迁移。

### 2026 年 GPU 定价：价格上涨，长租期更划算

随着受限于显存带宽（memory-bound）的推理需求激增，GPU 租赁价格在整个 2026 年持续上涨。2026 年 11 月 5 日 Silicon Data 指数显示每卡每小时租金为：B200 $6.70、B300 $7.56（持平）、H200 $3.51、H100 $2.97。B200 指数在四周内上涨约 14%（从 10 月 7 日的 $5.88 涨至 11 月 1 日的 $6.50），而截至 9 月初其年内累计涨幅已达 27.6%；务必查看每日价格表，因为各指数页面的 FAQ 往往展示的是过时的“当前”价格。期限结构（Term Structure）颠覆了过去的经验之谈：9 月 7 日 B200 指数的 3 个月租期价格为 $5.73，12 个月租期为 $5.39，锁定更长租期反而更便宜。RunPod 定价页面（11 月 4 日更新）列出社区云/安全云价格：H100 SXM $2.69/$3.99、B200 $5.98/$7.99、B300 $6.94/$8.99，说明安全云价格在 10 月期间上涨了 14% 至 18%。Lambda 已公布将于 2026 年 11 月 16 日生效（计划中）的新按需价格：8 卡 HGX H100 为每卡每小时 $4.59，8 卡 HGX B200 为 $7.69，较此前的 $3.99 和 $6.69 上涨约 15%，这使得一台 8 卡 H100 节点的月租达到约 $26,806。每一次涨价都在将自托管部署的盈亏平衡点推向更有利于 API 的一侧。请仔细阅读新兴云厂商（neocloud）的合同条款；SemiAnalysis 的 ClusterMAX 3.0 指出，部分 1 年期承诺合约的预付款比例已高达 100%。

---

## “Token 税”优化 <a id="the-token-tax-optimization"></a>

- **提示词缓存（Prompt Caching）**：保持前缀字节级稳定（Byte-Stable，不要在顶部附近放置时间戳或单用户 ID，保持工具列表顺序固定），使重复上下文按缓存读取费率计费：大多数模型为 0.1x，Opus 5.5、Sonnet 5.5、GPT-6.1 Sol 和 GPT-6.1 Terra 为 0.05x，Fable 5.1 为 0.025x。根据复用间隔匹配 TTL：OpenAI 的 12 小时缓存（2.5x 写入费率）适合那些每天仅复用几次、容易错过 30 分钟缓存窗口的前缀。
- **输入主导 Agent 成本**：Anthropic 的 Claude Code 遥测数据（2026 年 9 月 24 日，厂商公布数据）显示，输入与输出 Token 比例已从 189:1 上升至 324:1。在这一比例下，决定成本的是缓存命中率和缓存输入单价，而非输出单价。Cursor 报告称，在精简掉约三分之二的系统提示词（System Prompt）并改为动态加载工具后，用户 Token 成本降低了 7%（厂商公布数据）。
- **推理强度（Reasoning Effort）**：为每条路由显式设置推理强度。不同模型的默认值各异，且会在版本间变化：Claude Opus 5.5 默认为 `medium`（Opus 5 曾为 `high`），Sonnet 5.5 和 Fable 5.1 默认为 `high`，GPT-6.1 Sol 和 GPT-6.1 Terra 默认为 `medium`。部分新模型完全无法关闭思考（Thinking），因此推理强度成了仅剩的调节旋钮。一项经过实测验证的策略：arXiv 2610.34491（2026 年 10 月 25 日；涵盖 AIME 2026、GPQA Diamond、Terminal-Bench 2.1、SWE-Bench Pro）发现，在各个强度等级都能解出的任务上，最高推理强度的成本高达最低强度的 42 倍；更高的推理强度反而常常因拉长推理轨迹而导致原本低强度能解出的任务失败；而“从最低强度起步，仅在验证失败后才升级”的策略，在所有模型和基准测试中均追平或超越了固定最高强度的效果，且在多数闭源模型上成本更低。该策略依赖一个验证器（Verifier），而这正是真正的工程工作量所在。
- **输出截断（Output Truncation）**：严格限制 `max_tokens`。
- **简洁输出指令**：要求模型给出精炼回答（并配合固定输出 Schema）可减少输出 Token；请基于你自己的 Prompt 实测节省比例，而不要假定一个固定百分比，因为推理 Token（Reasoning Tokens）往往占主导且不受此类指令影响。

---

## 面试问题 <a id="interview-questions"></a>

### Q：如何向 CFO 论证一套 AI 系统的成本合理性？

**高分回答：**
我聚焦于**效率的投资回报率（ROI of Efficiency）**。首先，我落地“模型级联（Model Cascading）”，确保 90% 的流量由每百万 Token 价格远低于 $1 的模型处理。其次，我实施“语义缓存（Semantic Caching）”和提示词缓存，避免为相同的答案或相同的上下文重复付费。第三，我按工作负载划分服务层级（离线任务采用半价批处理，仅在 SLO 确实需要时启用高优先级）。第四，我建立“推理配额（Inference Quotas）”和“内部计费模型（Chargeback Models）”，让每个业务单元对自身用量负责。通过将 AI 视为具备分层定价的“大宗计算资源（Commodity Resource）”，我们就能从“无边界的实验探索”转型为“可预测的运营支出（OpEx）”模式。

### Q：自托管独立 GPU 集群何时比调用 API 更便宜？

**高分回答：**
“盈亏平衡交叉点（Crossover Point）”出现在**持续稳定高吞吐量**的场景下，且高度取决于你要替代的是哪一档 API。按 2026 年 11 月的数据测算：两张 H100 按 Silicon Data 指数（11 月 5 日为每卡每小时 $2.97）月成本约为 $4,300，足以部署一个 70B 量级的开源模型。按 3:1 的输入输出混合比计算，Claude Sonnet 5.5 或 GPT-6 Sol（$2/$10）的混合成本约为每百万 Token $4，因此盈亏平衡点约为每月 10 亿（1B）Token；对比 Opus 5.5（$4/$20）约为 5.4 亿（540M）；对比 GPT-6.1 Terra（$1/$5，混合约 $2）约为 20 亿（2B）。而对比 GPT-6 Luna 或 Claude Haiku 5.5（$0.10/$0.50，混合约 $0.20）时，平衡点高达每月约 210 亿（21B）Token，相当于全天候 24 小时每秒约 8,000 Token，这已达到甚至超出两张 GPU 部署 70B 模型的持续吞吐上限，因此在实践中仅靠价格很难击败最低价档位的 API。此外，自托管 70B 模型在质量上并不等同于前沿大模型 API，因此应当与满足你质量门槛的那一档 API 对比，而非最贵的那一档。波峰波谷明显或仅限工作时段的流量会让天平倒向 API，因为它们让你可以只为实际请求付费而在“静默期”几乎零开销（"pay for the silence"），而 0.1x 甚至更低的 API 缓存读取费率更是将 Agent 类工作负载的盈亏平衡点进一步推远。当利用率稳定且处于高位、数据绝对不能离开私有边界，或者你需要使用微调后的开源模型时，自托管才会胜出；而 2026 年不断攀升的 GPU 租赁价格进一步抬高了自托管的门槛。

---

## 参考资料 <a id="references"></a>
- Google Cloud. "Cost Optimization for Generative AI" (2024)
- Anyscale. "LLM Inference: API vs. Self-Hosted Costs" (2024)
- OpenAI. [API 定价](https://developers.openai.com/api/docs/pricing)；Anthropic. [定价](https://platform.claude.com/docs/en/about-claude/pricing)；DeepSeek. [模型与定价](https://api-docs.deepseek.com/quick_start/pricing)
- Silicon Data. [B200 租赁指数](https://www.silicondata.com/products/silicon-index/b200)、[B300 指数](https://www.silicondata.com/products/silicon-index/b300)、[H200 指数](https://www.silicondata.com/products/silicon-index/h200) 与 [H100 指数](https://www.silicondata.com/products/silicon-index/h100)
- OpenAI. [Decisions API 指南](https://developers.openai.com/api/docs/guides/decisions)
- RunPod. [定价](https://www.runpod.io/pricing)；Lambda. [实例](https://lambda.com/instances)
- Sun 等. "What Effort Level Should I Choose?" (arXiv 2610.34491, 2026)

---

*下一章：[扩散语言模型](08-diffusion-llms.md)*
