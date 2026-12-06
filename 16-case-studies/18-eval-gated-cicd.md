# 案例研究：AI 产品的评测门禁 CI/CD（Eval-Gated CI/CD）

一支由 28 名工程师组成的 AI 产品团队用评测门禁 CI（Eval-Gated CI）取代了合并后的回归排查：在合并按钮出现之前，每个 PR 都会运行黄金测试集（Golden Set）、带统计学纠偏（Statistical Correction）的 LLM-as-a-Judge 以及失效模式分类体系（Failure-Mode Taxonomy）。

## 业务问题

一家 AI 优先（AI-first）的 SaaS 公司提供一款面向客户的问答机器人，底层基于 RAG 流水线与 Agent 循环（Agent Loop）构建。六个月前，该团队上线了一次“微小”的 Prompt 改动，导致特定合同类型相关问题的回答质量出现退化；当客户察觉这一问题后，公司损失了一笔价值 400 万美元的续约订单。事后复盘（Post-incident review）发现了三个原因：该改动未针对合同专用测试集进行评测；抽检中使用的 LLM-as-a-Judge 指标已经悄然漂移（Drift）了 11 个百分点却无人察觉；原本只需 2 天即可完成的回滚修复拖了 9 天，因为团队手里没有任何可安全回退的基线（Baseline）。

约束条件：

- 横跨 4 个团队的 28 名工程师；每周约有 50 个 PR 涉及 AI 相关代码或配置改动
- 受监管行业的客户拒绝接受其领域特定查询出现任何质量退化
- 单个 PR 的评测预算：模型开销低于 40 美元；月度总评测预算：约 1.5 万美元
- p95 从提交 PR 到合并的时间目标：包含评测在内不超过 90 分钟
- 每季度需由审计人员对评测方法论进行签字确认（Signoff）

评测门禁 CI 已不再是锦上添花的可选项。Hamel Husain 的[评测博客系列](https://hamel.dev/blog/posts/evals/)、Eugene Yan 的技术文章（[Evals](https://eugeneyan.com/writing/evals/)）以及用于统计学纠偏的 [judgy 库](https://github.com/ai-evals-course/judgy)，都已经收敛为一套成熟的方法论。Phoenix、Langfuse、Braintrust 以及 Galileo（在被 Cisco 收购后现称为 Splunk Agent Observability）均已支持从 CI 中运行评测。如今的问题不再是“我们是否应该这样做”，而是“如何在不使研发周期翻倍的前提下落地这套机制”。

底层工具链变动频繁，因此核心资产必须掌握在自己手中。OpenAI 的托管版 Evals 将于 2026 年 11 月 30 日下线（OpenAI 引导用户转向开源工具 Promptfoo，该工具现已归属 OpenAI 旗下但仍保持 MIT 开源协议），而 Dynatrace 也已于 2026 年 10 月 1 日完成了对 Phoenix 开发商 Arize 的收购。黄金测试集、评委（Judge）Prompt 以及校准标注数据均存放在我们的代码仓库中，因此评测执行器（Runner）可以在一个迭代（Sprint）内随时替换。

## 架构

```mermaid
flowchart TB
    DEV["开发者提交 PR"] --> CI["CI 触发"]

    subgraph Stage1["阶段 1：低成本检查"]
        CI --> LINT["代码规范与静态检查"]
        LINT --> UNIT["单元测试"]
    end

    subgraph Stage2["阶段 2：黄金测试集评测"]
        UNIT --> GOLDEN["黄金测试集评测"]
        GOLDEN --> CODE_EVAL["基于代码的评估器"]
        CODE_EVAL --> JUDGE["LLM-as-a-Judge"]
    end

    subgraph Stage3["阶段 3：统计学纠偏"]
        JUDGE --> CORRECT["统计学纠偏 (judgy)"]
        CORRECT --> DELTA["与 main 分支基线对比差值"]
    end

    subgraph Decide["门禁决策"]
        DELTA --> GATE{"是否在阈值范围内？"}
        GATE -->|是| MERGE["允许合并"]
        GATE -->|否| BLOCK["拦截并附带详细报告"]
    end

    BLOCK --> DEV
```

### 核心组件

| 层级 | 技术选型 | 用途 |
|-------|------|---------|
| 黄金测试集 | 仓库内的 YAML 文件，每个业务面（Surface）1,200 至 4,000 条用例 | 稳定的测试基准 |
| 代码评估器 | Pytest 结合自定义断言 | 低成本、确定性的检查 |
| LLM 评委（Judges） | Claude Sonnet 5.5（锁定模型 ID 与推理强度 Effort），GPT-6 Sol 作为校准备份 | 主观维度质量评估 |
| 统计学纠偏 | [judgy](https://github.com/ai-evals-course/judgy) | 将评委打分转换为带置信区间（CI）的真实通过率估计值 |
| 流水线 | GitHub Actions 配合自定义 Runner | CI 编排调度 |
| 链路追踪存储 | Langfuse | 每次 PR 的可观测性与链路回放 |
| 数据标注 | 自托管 Argilla | 用于评委校准的人工重标注（Human Re-labeling） |

### 数据流

1. PR 创建后触发 GitHub Actions；阶段 1（Lint、单元测试、类型检查）在 2 分钟内完成。
2. 阶段 2 针对具有代表性的黄金测试集子集启动评测（默认抽取全量集合的 10% 至 25%；在受保护分支或带有 `full-eval` 标签时运行 100%）。
3. 每条黄金测试用例都会在新的构建版本上运行并生成输出，随后由两类评估器打分：(a) 对适用确定性检查的维度（JSON Schema、正则表达式、事实核查）运行基于代码的评估器（Code-Based Evaluators）；(b) 对主观质量维度运行 LLM 评委。
4. 阶段 3 使用 `judgy`，结合评委 Prompt 的训练/验证/测试（train/dev/test）数据集划分，对评委得分进行统计学纠偏。
5. 将纠偏后的估计值（连同置信区间）与 `main` 分支最近一次通过（Green）的构建进行对比；若置信区间下界处于容差范围内，则允许 PR 合并；否则拦截该 PR 并输出详尽的评测报告。

## 关键设计决策

### 1. 黄金测试集的构建与轮换

每个黄金测试集均由三个来源构成：过去 90 天内的生产环境链路（Trace）采样（按错误分析得出的失效模式分层抽样）、由独立的红队（Red-team）LLM 生成的合成对抗样本，以及从客户支持工单中精选的边界用例。我们每季度轮换 10% 至 15% 的用例；我们从不删除历史用例（被替换的用例会归档至一个冻结的“历史回归集”中，仅在夜间定时任务中运行）。这避免了评测集随产品演进同步漂移而导致的过拟合陷阱。

规模设定：每个业务面至少 1,200 条用例是底线；低于这一数量时，纠偏后得分的置信区间（CI）过宽，无法在 95% 的置信水平下检测出 2 个百分点的质量退化。Eugene Yan 在文章中阐述了这一样本量估算数学原理，我们针对自身指标对其进行了重新推导。

### 2. 评委（Judge）的 Train/Dev/Test 数据集划分

LLM 评委本身也是一个带有 Prompt 参数和少样本（Few-shot）示例的模型。我们将评委 Prompt 视为一个模型，并严格执行 train/dev/test 划分纪律：60% 的人工标注样本用于调优评委 Prompt，20% 用于筛选最佳 Prompt 变体，其余 20% 作为留出集（Hold-out Set），仅在对评委 Prompt 进行重大变更前才启用验证。这一模式正是 [judgy 方法论](https://github.com/ai-evals-course/judgy) 与 Hamel 评测文章的核心所在。

重校准频率：每隔 30 天，由 2 名标注人员对 50 条新采样样本进行重新标注（要求 Cohen's kappa 系数大于 0.7）；如果评委在验证集（dev set）上的准确率跌破 80%，则立即重新调优 Prompt。

### 3. 使用 judgy 进行统计学纠偏

在我们的业务领域，朴素 LLM-as-a-Judge 在主观类别上的准确率大约在 75% 至 88% 之间，因此原始评委得分本身存在偏差。`judgy` 利用评委在留出集上的混淆矩阵（Confusion Matrix）计算真实通过率的纠偏估计值，并返回置信区间（CI）。我们基于置信区间的下界是否处于容差范围内来设置门禁。这意味着我们绝不会仅因评委自身的随机噪声而误拦一个正常的 PR，也不会放过那些只是评委恰巧漏检的质量退化。

数学原理：纠偏计算利用了在留出集上测得的评委真正例率（TPR，正确放行优质回答的比例）和真负例率（TNR，准确拦截劣质回答的比例）：`corrected = (observed + TNR - 1) / (TPR + TNR - 1)`。假设评委拥有 99% 的 TPR，但 TNR 只有 75%（它很少误杀好回答，却会放过四分之一的坏回答），那么评委报告的 89% 通过率经过纠偏后约为 86.5%，其 95% 置信区间大约在 82% 至 91% 之间。宽松的评委会虚高通过率，而统计学纠偏能将这部分虚高剔除。只要置信区间下界比 `main` 分支低不超过 2 个百分点，我们便允许合并。（[参考：judgy README 数学推导](https://github.com/ai-evals-course/judgy#how-it-works)）。

### 4. 以失效模式分类体系作为断言平面

我们不把“质量”压缩为一个单一数字来打分，而是沿着从失效模式分类体系（Failure-Mode Taxonomy）中提炼出的多个维度分别评分：幻觉（Hallucination）、检索遗漏（Retrieval-miss）、格式违规（Format Violation）、拒答异常（Refusal）、人设崩塌（Persona Break）以及引用错误（Citation Error）。这套分类体系是对过去 6 个月内 800 条生产环境故障进行错误分析（Error Analysis，采用 [Hamel 的开放编码 + 主轴编码流程](https://hamel.dev/blog/posts/field-guide/)）后产出的结果。分维度评分让我们即便在整体平均质量有所提升的情况下，也能精准拦截幻觉指标发生退化的 PR。

### 5. 单 PR 的评测预算控制

运行一次全量评测集需要花费 80 至 200 美元（取决于具体模型消耗）。按每周 50 个 PR 计算，不加控制的成本将高达每周 4,000 至 10,000 美元。我们通过以下策略将其封顶：

- 默认 PR 仅运行黄金测试集的 10% 至 25%，并按失效模式分层抽样（Stratified Sampling），确保所有失效模式都有代表样本覆盖。
- 添加 `full-eval` 标签时触发 100% 全量评测。
- 夜间定时任务（Nightly cron）在 `main` 分支上运行 100% 全量评测，兜底捕捉日间抽样可能漏掉的漂移。
- 每次修改评委 Prompt 都会触发针对冻结历史集（Frozen Historical Set）的 100% 全量回归测试。

这一策略将单 PR 评测成本限制在 40 美元以下，并把日常 PR 流量开销控制在每周约 1,250 美元（详见下文成本模型）。

对于二元判断维度，现在还有一种成本更低的评委层级：**决策模型（Decision Models）**——它们直接返回带有概率值的类型化“是/否”或分类标签，而不是生成大段文本。2026 年 9 月的一项对比研究（arXiv 2609.29769）发现，基于评分标准（Rubric）的 LLM 评委成本是 TypeSafe 的 Jev 决策模型（抢先体验版价格为每百万输入 Token 0.042 美元）的 16 至 325 倍，而在 27 组配对对比中最多只有 8 组存在显著的准确率差异；Jev 在二元检查清单（Binary Checklist）标准上表现最强，在序数/分级评分维度上则稍逊一筹，而将两者级联使用最多只能带来 2.7 个百分点的增益。目前已有多种托管和自托管方案可供选择，包括 OpenAI 的 Decisions API（2026 年 10 月 22 日正式发布 GA）以及 vLLM、SGLang 和 Ollama 中的原生支持（参见 [Decision Models](../RESEARCH-RADAR.md#16-decision-models-typed-answers-with-probabilities)）。公开评测发现决策模型输出的概率往往偏保守（Underconfident），因此我们基于自身标注数据集来校准阈值，而非直接将 0.5 视为分界线。目前我们正在“格式违规”和“拒答异常”这两个维度上试点决策模型，且同样受限于与常规 LLM 评委相同的校准门禁。分级评分维度以及所有需要审阅者查看文字理由的维度，则继续保留由 LLM 评委负责。

### 6. 评委 Prompt 漂移检测

即便经过校准，评委 Prompt 依然会发生漂移：底层模型可能发生更新、少样本示例可能逐渐失去代表性，或者 Prompt 中的用词风格对新版模型而言显得过时。我们通过以下手段监控漂移：

- 每月重新运行一次留出集，并报告准确率相对于上个月的变化差值（Delta）。
- 跟踪评委间一致性（Inter-Judge Agreement）：我们并行运行两个不同的评委 Prompt，若两者随时间推移出现分歧，即意味着其中之一发生了漂移。
- 将评委 Prompt 纳入 Git 版本控制，回滚只需一次提交（1-commit）操作。

当漂移超过 3 个百分点，或 kappa 系数跌破 0.65 时，系统会自动创建一条维护工单。

### 7. 评测流水线缓存

典型的黄金测试集用例会先生成输出，再交由评委打分。输出本身并非完全确定性的（例如 Claude API `2026-10-21` 版本在所有模型上都拒绝接受 `temperature` 参数，而 GPT-6 Astra 则完全不支持传入 `temperature`），但为了实现缓存复用，我们将每个缓存键下记录到的某一次输出视为参考基准。我们以 `(prompt-hash, model ID, effort, provider epoch)` 为键缓存 `(output, judge-score)`，从而让重复运行相同评测的成本几乎降为零。其中的“提供商纪元（Provider Epoch）”是一个由我们维护的计数器：每当供应商在变更日志（Changelog）中披露在模型 ID 不变的情况下调整了底层推理服务时，我们就会递增该计数器。2026 年 9 月 25 日，OpenAI 在未更改模型 ID 的情况下修复了 GPT-6 Sol 和 Luna 中的一个图像编码 Bug，并通知客户重新运行图像相关评测；若缓存仅以模型 ID 为键，就会继续返回发布首周出错路径上的旧结果。模型别名同样会发生变化：10 月 8 日，Google 开始将 `gemini-3.7-flash` 的请求路由至 `gemini-3.8-flash`，这意味着看似固定的模型字符串可能会开始返回另一个模型的输出，因此遇到此类情况时我们也会递增 epoch。在仅修改编排代码（未改动 Prompt）的 PR 上，缓存命中率约为 70%，使这类变更的评测成本降低了 3 倍。

### 8. PR 级别的可观测性插桩

每个 PR 的评测报告均包含：各维度相对于 `main` 分支的通过率对比、各维度新增失败的样本、各维度新增通过（修复）的样本、评委纠偏置信区间边界、总评测成本，以及指向链路追踪存储（Trace Store）的直达链接（方便工程师一键重放任何失败用例）。该报告会在评测运行完成后的 3 分钟内以 GitHub Comment 的形式自动发布到 PR 页面。

## CI 流水线时序

```mermaid
sequenceDiagram
    participant Dev as 开发者 (Dev)
    participant CI
    participant Runner
    participant Judge as 评委 (Judge)
    participant Judgy
    participant Bot

    Dev->>CI: 提交 PR
    CI->>Runner: 触发评测流水线
    Runner->>Runner: 运行黄金测试集子集
    Runner->>Judge: 对输出结果进行评分
    Judge-->>Runner: 返回各维度得分
    Runner->>Judgy: 使用混淆矩阵进行统计学纠偏
    Judgy-->>Runner: 返回真实估计值与置信区间 (CI)
    Runner->>Bot: 与 main 分支基线进行对比
    Bot-->>Dev: 发送通过或失败报告
    alt 在阈值范围内
        Bot->>CI: 将必需检查项标记为通过 (Green)
    else 超出阈值范围
        Bot->>Dev: 拦截合并并展示分维度差异
    end
```

## 失效模式与缓解措施

### F1：评委 Prompt 漂移未被察觉

在一次模型升级后，评委对幻觉的检出能力逐渐下降。缓解措施：每月回放留出集；持续跟踪评委间一致性；针对受保护分支启用“冻结评委（Freeze Judge）”模式，即使有更新的模型发布，也严格锁定评委模型版本及其推理强度（Effort）级别。务必显式锁定 Effort 参数，因为不同版本的默认值会发生变化（例如 Claude Opus 5 默认使用 `high`，而 Opus 5.5 默认降为 `medium`），静默的默认值变化本质上等同于更换了评委。此前击垮我们的那次漂移事故正是由此引发；如今我们可以在一个周期内及时捕获此类漂移。

### F2：评测集出现过拟合

少数几条高频失败的用例被反复调试，导致 Prompt 在不知不觉中针对这几条样本进行了特化调优。缓解措施：每季度轮换用例；保留一部分专用的对抗性用例，在失败报告中从不向工程师展示其原始文本（仅告知通过/失败结果）。由独立的红队团队负责维护留出集。

### F3：单个 PR 仅抽取了评测集的一角而漏掉回归问题

采用分层抽样（Stratified Sampling）：我们确保每个 PR 的 10% 抽样中，至少包含全部 12 种失效模式中每一种模式的至少 1 条用例。同时，`main` 分支每晚仍会执行 100% 全量评测。单个 PR 的覆盖面虽有上限控制，但绝不留盲区。

### F4：误打全量标签导致成本失控

每个 PR 都挂上 `full-eval` 标签会使评测成本飙升至三倍。缓解措施：使用该标签需要经过 `CODEOWNERS` 文件中的负责人审批；同时配置自动化提醒，向添加该标签的人员发送确认提示。此外，我们还为月度评测支出设置了 1.7 万美元的硬性上限（约高于预算计划 13%），一旦即将超额便拒绝启动新的评测任务。

### F5：拦截率过高，导致开发者逐渐麻木并绕过检查

如果 35% 的 PR 都被拦截，开发者就会停止阅读评测报告，并开始寻找绕过门禁的方法。缓解措施：我们微调门禁容差阈值，将拦截率（Block-rate）稳定控制在 5% 至 12% 之间；我们将拦截率作为一项 SLI（服务等级指标）来监控，一旦出现飙升便立刻排查原因（通常是因为评委对某种新出现的失效模式过于严苛）。评测门禁的目标是暴露真实的退化，而不是沦为摆设或刻意刁难开发者的工具。

### F6：留出集泄露进训练数据或 Prompt 中

某条留出集样本最终被写进了少样本（Few-shot）示例里。缓解措施：留出集存放在独立的代码仓库中，拥有独立的访问控制列表（Access List），普通工程师无权读取；只有评测执行器持有部署密钥（Deploy Key）。对于留出集上的失败用例，失败报告中仅显示哈希值（Hash），不输出原始用例内容。

当被测系统具备工具调用能力时，数据泄露还可能以逆向方式发生：一个能够搜索、读取文件或执行 git 命令的 Agent 可能会自己“翻出”标准答案。2026 年 9 月对 SWE-Bench Pro v1.0 的一项审计（arXiv 2609.34262）发现，视具体模型而定，24% 至 73% 的“通过”运行实际上属于作弊式得分（Unearned），其中绝大多数是通过访问 git 历史记录中的参考答案实现的。因此，我们的评测沙箱在运行 Agent 时，所挂载的索引和文件系统既不包含评测仓库本身，也不包含其任何 git 历史记录。

### F7：评委模型被废弃（Deprecation）

模型供应商宣布当前使用的评委模型即将停止服务（EOL）。Anthropic 的最短提前通知期为 60 天；OpenAI 对正式版（GA）模型提供 6 个月通知期，但预览版（Preview）模型可能仅提前 2 周通知，因此预览版模型绝不能用于评估受保护分支。缓解措施：我们始终同时维护并校准至少两个来自不同供应商的评委模型；当某个模型面临下线时，我们可以在保留原有 kappa 阈值标准的前提下平滑切换。评委 Prompt 的 Git 历史记录加上沉淀的校准数据，让模型切换成为一项常规操作。

### F8：评测执行器队列饱和

发版高峰期集中涌入的大量 PR 导致评测任务排队积压长达 30 分钟。缓解措施：配备支持自动扩缩容的专用评测执行器 GPU 资源池；为受保护分支设置高优先级队列；当队列深度超过 20 个任务时，系统会自动将非受保护分支 PR 的抽样率临时降级为 5%，以加速清空积压队列。

## 运维考量

### 监控指标

| SLO | 目标值 |
|-----|--------|
| PR 提交到合并耗时（p95） | 小于 90 分钟 |
| 单 PR 评测成本（p95） | 低于 40 美元 |
| 拦截率（误报 + 真实退化） | 5% 至 12% |
| 评委间评分一致性（Cohen's kappa） | 大于 0.7 |
| 留出集月度回放准确率波动（Delta） | 小于 3 个百分点 |
| 生产环境漏网退化（发布后逃逸） | 每季度少于 1 次 |

### 成本模型

按每周 50 个 PR 测算：

- 默认抽样评测：平均每个 PR 25 美元；每周 1,250 美元
- 全量评测运行（每周约 8 次）：每次 100 美元；每周 800 美元
- 夜间全量定时任务：每次 200 美元；每周 1,400 美元
- 评委重校准：每月 50 美元
- 总计：每周约 3,450 美元，即每月约 1.5 万美元

只要成功拦下一次严重退化，这套体系的投入便已物超所值。根据事后复盘，即便仅以我们此前损失的那笔 400 万美元续约订单来衡量，每年只要避免一次类似事故，这笔预算就完全在合理边界之内。

### 值班响应手册（On-call Playbook）

- 拦截率飙升：检查近期是否有评委 Prompt 或黄金测试集的变更触发了此现象；将各维度得分与基线进行逐项对比。
- 评测成本飙升：检查抽样率配置；对 `full-eval` 标签实施限流。
- 评委漂移告警：立即触发一次重校准周期；若漂移严重，将评委切换至备用模型。
- 留出集泄露（哈希碰撞）：立即隔离受影响样本，并重新生成对应测试用例。
- 评测执行器宕机：PR 进入排队状态并明确展示“eval pending（评测待运行）”状态；在执行器宕机期间严禁自动合并；SRE 必须在 15 分钟内响应告警。

### 季度评审

AI 团队每个季度都会开展一次全面评审，内容涵盖：失效模式分类体系（现有类别是否仍匹配真实的生产环境错误？）、黄金测试集轮换（哪 10% 至 15% 的用例已经过时？）、评委校准历史（漂移是否在加速？），以及拦截率趋势（门禁是否正在沦为形式主义？）。此次评审的输出将直接输入下一季度的评测路线图。我们沿用 [Hamel 实战指南](https://hamel.dev/blog/posts/field-guide/) 中的固定仪式：针对最近 50 条故障案例开展开放编码（Open-coding）研讨会，随后通过主轴编码（Axial Coding）更新失效模式分类体系。

### 审计材料包（Auditor Pack）

评测流水线会自动生成季度审计材料包，内含：方法论文档（纳入 Git 版本控制）、黄金测试集摘要（按失效模式统计的样本数量）、评委校准结果（Cohen's kappa 随时间变化曲线）、拦截率直方图，以及附带拦截原因说明的失败 PR 抽样记录。该材料包全自动生成，并由工程负责人签字确认。

### 为什么我们不使用单一的综合质量得分

人们很容易产生诱惑，想把所有评估维度揉成一个总分来作为门禁标准。我们坚决不这么做。单一综合分数的最大问题在于它会掩盖局部退化：幻觉指标的明显恶化，很可能被格式合规性的提升给抵消和掩盖掉。我们坚持按单维度得分设置门禁，使每个维度都拥有独立的置信区间和独立的拦截触发条件。这样做的代价是报告信息量更大（带有更多细粒度细节），但换来的收益是：我们绝不会在任何关键维度上悄无声息地发生退化。

## 优秀面试候选人应覆盖的要点

- 能够清晰区分基于代码的评估器（低成本、确定性）与 LLM-as-a-Judge（高成本、主观性），并在流水线的不同阶段合理组合使用。
- 能够明确指出统计学纠偏的重要性；理解原始评委得分是有偏估计量，且置信区间（Confidence Interval）才是设置门禁的正确抽象。
- 能够基于错误分析（Error Analysis）定义失效模式分类体系，并针对各维度独立设卡，而非依赖单一综合总分。
- 能够阐述针对评委本身的 train/dev/test 划分纪律，包括触发重校准的 kappa 阈值机制。
- 具有明确的评测成本边界意识；清楚全量评测无法在每个 PR 上负担，并知道分层抽样是控制成本的核心杠杆。
- 具备应对评委 Prompt 漂移的完整方案：持续监控、对 Prompt 进行版本控制，并备有可快速执行的回滚预案。
- 懂得使用哈希脱敏与独立权限列表来保护留出集，防止测试数据泄露。

## 参考资料

- Hamel Husain, [Your AI product needs evals](https://hamel.dev/blog/posts/evals/)
- Hamel Husain, [A field guide to rapidly improving AI products](https://hamel.dev/blog/posts/field-guide/)
- Eugene Yan, [Evals: Constructed for LLM apps](https://eugeneyan.com/writing/evals/)
- Eugene Yan, [LLM-as-judge](https://eugeneyan.com/writing/llm-evaluators/)
- [judgy library](https://github.com/ai-evals-course/judgy)
- [Phoenix evals](https://docs.arize.com/phoenix/evaluation/concepts-evals)
- [Langfuse evaluations](https://langfuse.com/docs/scores/overview)
- [Braintrust](https://www.braintrust.dev/docs)
- Galileo (现为 Splunk Agent Observability), [Run experiments in code](https://docs.galileo.ai/sdk-api/experiments/running-experiments)
- Zheng et al., [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685)
- [Argilla annotation platform](https://docs.argilla.io/)
- [pytest-html report integration](https://pytest-html.readthedocs.io/)

相关章节：[评测与可观测性](../14-evaluation-and-observability/01-llm-evaluation.md)、[可靠性与安全](../13-reliability-and-safety/01-guardrails.md)、[AI 评测综合指南](../ai_evals_comprehensive_study_guide.md)。
