# LLM 应用的 CI/CD

部署 LLM 应用需要针对 AI 特有的关注点对传统 CI/CD 实践进行调整，例如模型评测、Prompt 测试以及质量门禁（Quality Gates）。

## 目录

- [LLM CI/CD 挑战](#llm-cicd-challenges)
- [流水线架构](#pipeline-architecture)
- [测试阶段](#testing-stages)
- [质量门禁](#quality-gates)
- [部署策略](#deployment-strategies)
- [回滚流程](#rollback-procedures)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## LLM CI/CD 挑战 <a id="llm-cicd-challenges"></a>

### LLM 部署的特殊性

| 传统 CI/CD | LLM CI/CD |
|------------|-----------|
| 二元测试（通过/失败） | 概率性评测（Probabilistic Evaluation） |
| 测试速度快 | 评测耗时且成本高 |
| 确定性输出 | 非确定性输出 |
| 仅代码变更 | Prompt + 模型 + 数据多维度变更 |
| 版本控制直观清晰 | Prompt 版本管理复杂 |

### 变更类型

| 变更类型 | 风险 | 所需测试 |
|----------|------|----------|
| Prompt 文本 | 中 | 回归测试 + 质量评测 |
| System Prompt | 高 | 完整评测套件 |
| 模型版本（含强制迁移） | 高 | 全面基准测试 + API 契约测试（Contract Tests） |
| RAG 索引 | 中 | 检索评测 + 质量评测 |
| 参数（effort、thinking、max tokens） | 中 | 质量与成本抽样评测 |
| 同模型 ID 下的提供方侧变更 | 中高 | 针对生产模型 ID 的定时评测 |
| SDK 或框架主版本升级 | 中 | 针对实际发送请求的契约测试 |
| 仓库中的 Agent、编辑器或 VCS 配置 | 高 | 安全审查；将其视为可执行代码 |

后四行是 2026 年成为必选项的变更类型。Agent 与 VCS 配置在[阶段 5](#stage-5-supply-chain-and-agent-config-gates)设有专门的门禁；其余三项具体如下：

- **Claude 已彻底移除采样参数。** 在 Anthropic API 版本 `2026-10-21`（2026 年 10 月 21 日）下，所有 Claude 模型只要传入任何 `temperature`、`top_p` 或 `top_k` 参数（哪怕是默认值）都会返回 400 错误；在此之前，400 错误仅针对 Claude 4.7 及后续模型的非默认值，而 Python SDK 1.0（2026 年 8 月 20 日）已率先从 Messages 方法中移除了这些参数。Google 于 7 月 21 日在 Gemini API 中弃用了这些参数，GPT-6 Astra 也拒绝接受自定义 temperature、`top_p` 和 logprobs。“将 temperature 设为 0 以实现可复现的 CI”已不再适用；推理力度（Reasoning Effort）成为主要调控旋钮，且其默认值在不同版本间会发生变化（Claude Opus 5.5 默认为 `medium`，Opus 5 默认为 `high`）。断言应基于结构化字段与语义检查，而非精确字符串匹配。
- **固定模型 ID 背后的实际模型也可能发生变化。** OpenAI 于 2026 年 9 月 25 日修复了 `gpt-6-sol` 和 `gpt-6-luna` 中的图像编码漏洞，但并未更改模型 ID，因此该日期之前运行的图像评测结果已无法反映这些端点的当前行为。编程智能体 CLI 也会在小版本更新中切换默认模型（Codex CLI 在 rust-v0.159.1 中切换至 GPT-6.1 Sol；Claude Code 在 2.1.280 中切换至 Opus 5.5），以及变更流水线所依赖的其他默认行为：自 Claude Code 2.1.302（10 月 16 日）起，在第三方提供方、关闭遥测或全新安装环境下，未设置权限模式的 `claude -p` 和 Agent SDK 会话将以 `default` 模式启动，因此 CI 任务应显式设置权限模式。应当按计划定时针对生产环境实际使用的模型 ID 运行评测套件，而不仅仅在自身代码提交时触发。
- **SDK 主版本升级会静默破坏测试框架。** Anthropic SDK 1.0 和 OpenAI SDK 3.0（8 月 12 日）迁移到了 `httpx2`。根据 Anthropic 的迁移指南，除非调用 `httpx2.alias_httpx()`，否则 OpenTelemetry 插桩、`respx` 和 `vcrpy` 可能会遗漏请求拦截，导致基于录制响应的测试在表面通过的同时，实际上请求了真实在线 API 或未采集到任何链路追踪数据。随后的 Anthropic 主版本（Python 2.0.0、TypeScript 1.0.0、Go 2.0.0 等，10 月 21 日）默认发送 `2026-10-21` 版本的 API 请求头，因此仅一次依赖升级就会让任何残留的采样参数变成 400 错误；同时这些 SDK 的开源协议从 MIT 变更为 Apache 2.0，你的许可证扫描器应对此标记为人工审查，而非直接阻断构建。

---

## 流水线架构 <a id="pipeline-architecture"></a>

### 完整流水线

```
┌─────────────────────────────────────────────────────────────────┐
│                       LLM CI/CD 流水线                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐                                               │
│  │     提交     │                                               │
│  │     触发     │                                               │
│  └──────┬───────┘                                               │
│         │                                                       │
│         ▼                                                       │
│  ┌──────────────┐                                               │
│  │   静态校验   │ ─── Prompt 语法、配置校验                     │
│  └──────┬───────┘                                               │
│         │                                                       │
│         ▼                                                       │
│  ┌──────────────┐                                               │
│  │   单元测试   │ ─── 快速、确定性测试                          │
│  └──────┬───────┘                                               │
│         │                                                       │
│         ▼                                                       │
│  ┌──────────────┐                                               │
│  │  黄金测试集  │ ─── 已知输入/输出对                           │
│  │     测试     │                                               │
│  └──────┬───────┘                                               │
│         │                                                       │
│         ▼                                                       │
│  ┌──────────────┐                                               │
│  │   LLM 评测   │ ─── 质量评分、回归检测                        │
│  │   （抽样）   │                                               │
│  └──────┬───────┘                                               │
│         │                                                       │
│         ▼                                                       │
│  ┌──────────────┐                                               │
│  │   质量门禁   │ ─── 基于阈值判定通过/失败                     │
│  └──────┬───────┘                                               │
│         │                                                       │
│    ┌────┴────┐                                                  │
│    ▼         ▼                                                  │
│ ┌──────┐ ┌───────┐                                              │
│ │金丝雀│ │ 已拦截│                                              │
│ │ 部署 │ │       │                                              │
│ └──┬───┘ └───────┘                                              │
│    │                                                            │
│    ▼                                                            │
│ ┌──────────────┐                                               │
│ │   生产环境   │                                               │
│ │     监控     │                                               │
│ └──────────────┘                                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 测试阶段 <a id="testing-stages"></a>

### 阶段 1：静态校验

```python
class PromptValidator:
    def validate(self, prompt_config: dict) -> ValidationResult:
        errors = []
        
        # 必填字段检查
        if not prompt_config.get("system_prompt"):
            errors.append("Missing system_prompt")
        
        # 模板语法检查
        try:
            Template(prompt_config["user_template"]).substitute({})
        except KeyError:
            pass  # 含变量的模板触发 KeyError 属预期行为
        except ValueError as e:
            errors.append(f"Invalid template syntax: {e}")
        
        # Token 数量限制检查
        system_tokens = count_tokens(prompt_config.get("system_prompt", ""))
        if system_tokens > 4000:
            errors.append(f"System prompt too long: {system_tokens} tokens")
        
        return ValidationResult(
            valid=len(errors) == 0,
            errors=errors
        )
```

### 阶段 2：单元测试

```python
class PromptUnitTests:
    def test_template_rendering(self):
        prompt = PromptTemplate(SYSTEM_PROMPT, USER_TEMPLATE)
        
        rendered = prompt.render(
            query="test query",
            context="test context"
        )
        
        assert "test query" in rendered
        assert "test context" in rendered
        assert len(rendered) < 10000  # Token 长度上限
    
    def test_output_parsing(self):
        parser = OutputParser()
        
        valid_output = '{"answer": "test", "confidence": 0.9}'
        result = parser.parse(valid_output)
        assert result["answer"] == "test"
        
        invalid_output = "not json"
        with pytest.raises(ParseError):
            parser.parse(invalid_output)
```

### 阶段 3：黄金测试集（Golden Set）测试

```python
class GoldenSetRunner:
    def __init__(self, golden_set: list[dict]):
        self.golden_set = golden_set
    
    async def run(self, llm_client) -> TestResults:
        results = []
        
        for example in self.golden_set:
            response = await llm_client.generate(example["input"])
            
            # 对确定性输出使用精确匹配
            if example.get("exact_match"):
                passed = response == example["expected"]
            # 对灵活输出使用关键词包含检查
            elif example.get("must_contain"):
                passed = all(
                    phrase in response 
                    for phrase in example["must_contain"]
                )
            # 使用 LLM 裁判评估输出质量
            else:
                passed = await self.judge_quality(
                    response, example["expected"]
                )
            
            results.append(TestResult(
                input=example["input"],
                expected=example["expected"],
                actual=response,
                passed=passed
            ))
        
        return TestResults(
            total=len(results),
            passed=sum(1 for r in results if r.passed),
            failed=[r for r in results if not r.passed]
        )
```

### 阶段 4：LLM 评测

```python
class LLMEvaluationStage:
    def __init__(self, eval_set: list[dict], sample_rate: float = 0.1):
        self.eval_set = eval_set
        self.sample_rate = sample_rate
        self.evaluator = LLMEvaluator()
    
    async def run(self, llm_client) -> EvalResults:
        # 抽样以控制评测成本
        sample = random.sample(
            self.eval_set,
            int(len(self.eval_set) * self.sample_rate)
        )
        
        scores = []
        for example in sample:
            response = await llm_client.generate(example["input"])
            
            score = await self.evaluator.evaluate(
                query=example["input"],
                response=response,
                reference=example.get("reference"),
                criteria=["relevance", "accuracy", "helpfulness"]
            )
            scores.append(score)
        
        return EvalResults(
            sample_size=len(sample),
            avg_relevance=np.mean([s["relevance"] for s in scores]),
            avg_accuracy=np.mean([s["accuracy"] for s in scores]),
            avg_helpfulness=np.mean([s["helpfulness"] for s in scores])
        )
```

保持评测框架的可移植性。托管式评测产品与其他服务一样会迭代退场：OpenAI Evals 原定于 2026 年 10 月 31 日转为只读并在 11 月 30 日下线，OpenAI 建议用户转向 Promptfoo（现已归属 OpenAI 且保持 MIT 开源协议）。请以工具中立的格式将数据集、评分器（Graders）和阈值保存在代码仓库中，使质量门禁能够经受住供应商变更。有关完整门禁的实操示例，请参阅[评测门禁 CI/CD 实战案例](../16-case-studies/18-eval-gated-cicd.md)。

### 阶段 5：供应链与 Agent 配置门禁 <a id="stage-5-supply-chain-and-agent-config-gates"></a>

AI 代码仓库如今包含常规代码审查容易忽略的可执行配置，攻击者正蓄意瞄准这一攻击面：

| 攻击面 | 2026 年安全事件 | 门禁措施 |
|--------|-----------------|----------|
| Agent 与编辑器自动运行配置（`.claude/settings.json` hooks、`.vscode/tasks.json` 打开文件夹自动任务） | Mini Shai-Hulud 于 4 月 30 日前利用了此类 hook；ChainDrop npm 蠕虫（8 月 4 日）在 444 个包和 2,212 个版本中复用了该机制（StepSecurity 披露），窃取了 OpenAI、Anthropic、Cursor、Codex 和 Gemini 的 Token | 对这些路径强制要求 CODEOWNERS 审查；当出现新的 hook 或自动运行任务时使 CI 失败 |
| 仓库 `.git/config`（`core.fsmonitor`、`core.hooksPath`、filters） | GitSpawn（Manifold，9 月 2 日）：七款 CLI 编程智能体在后台调用 git 时，于沙箱外执行了攻击者命令 | 使用 `-c core.fsmonitor=false` 执行由 Agent 发起的 git 命令；绝不信任非克隆操作产出的 `.git` 目录 |
| 按 SHA 固定的 Agent 插件 | Plugin4Shell（AIR Security，9 月 17 日）：与固定 SHA 同名的分支替换了已审核的代码；已在 Claude Code 2.1.179 和 Codex 0.146.0 中修复 | 检出后校验工作树是否与目标 SHA 一致 |
| 含静默上游修复的依赖项 | Hacktron（9 月 13 日披露）：7 月下旬，Claude Opus 5 在约 3 小时内将一个上游已修复但未发布 CVE 的 libheif 溢出漏洞转化为可用利用程序；结合 SSO 错误配置，最终在 OpenAI 社区论坛实现了 RCE | 依据上游修复而非 CVE 公告及时打补丁；定期重建基础镜像 |

漏洞利用窗口期如今已按小时计算。Google 于 2026 年 9 月 8 日将 Chrome 的发布周期从 4 周缩短至 2 周，理由正是 AI 驱动的补丁数量激增。这对 CI 的启示在于：依赖项与基础镜像的更新时效性成为带有 SLA 约束的门禁，且 Agent 配置必须获得与代码同等级别的审查，因为它本身就是代码。

审慎决定谁有权批准这些路径的变更。自 2026 年 10 月 28 日起，Copilot 代码审查批准功能正式全面可用（GA）：当管理员启用该功能时（默认关闭），Copilot 的批准可计入必需审查数，仓库管理员可指定 Copilot 有权批准的文件路径，且推送新提交会使该批准失效。AI 审查是有益的额外防线，但应将 Agent 配置、CI 工作流和依赖清单排除在 AI 自动批准范围之外，并在这些位置保留人类 CODEOWNER 的强制审查——因为这些文件正是被注入或沦陷的 Agent 最想篡改的目标。运行时侧的防护请参阅[智能体安全与沙箱章节](../07-agentic-systems/09-agentic-security-and-sandboxing.md)。

---

## 质量门禁 <a id="quality-gates"></a>

### 门禁配置

```python
class QualityGate:
    def __init__(self, thresholds: dict):
        self.thresholds = thresholds
    
    def evaluate(self, results: dict) -> GateResult:
        failures = []
        
        # 黄金测试集通过率检查
        if results["golden_pass_rate"] < self.thresholds["golden_pass_rate"]:
            failures.append({
                "metric": "golden_pass_rate",
                "actual": results["golden_pass_rate"],
                "threshold": self.thresholds["golden_pass_rate"]
            })
        
        # 质量评分检查
        for metric in ["relevance", "accuracy", "helpfulness"]:
            if results.get(f"avg_{metric}", 0) < self.thresholds.get(metric, 0):
                failures.append({
                    "metric": metric,
                    "actual": results.get(f"avg_{metric}"),
                    "threshold": self.thresholds[metric]
                })
        
        # 回归检测（Regression Detection）
        if results.get("regression_detected"):
            failures.append({
                "metric": "regression",
                "details": results["regression_details"]
            })
        
        return GateResult(
            passed=len(failures) == 0,
            failures=failures
        )

# 阈值配置示例
QUALITY_THRESHOLDS = {
    "golden_pass_rate": 0.95,  # 95% 的黄金测试用例必须通过
    "relevance": 4.0,          # 平均分 >= 4.0/5.0
    "accuracy": 4.0,
    "helpfulness": 3.5
}
```

---

## 部署策略 <a id="deployment-strategies"></a>

### 金丝雀部署（Canary Deployment）

```python
class CanaryDeployer:
    def __init__(
        self,
        initial_percentage: int = 5,
        increment: int = 10,
        bake_time_minutes: int = 30
    ):
        self.initial_percentage = initial_percentage
        self.increment = increment
        self.bake_time = bake_time_minutes
    
    async def deploy(self, new_version: str):
        # 启动金丝雀流量切分
        await self.router.set_canary(new_version, self.initial_percentage)
        
        percentage = self.initial_percentage
        while percentage < 100:
            # 等待观察期结束
            await asyncio.sleep(self.bake_time * 60)
            
            # 检查金丝雀版本健康度
            metrics = await self.get_canary_metrics(new_version)
            
            if not self.is_healthy(metrics):
                await self.rollback(new_version)
                raise CanaryFailedError(metrics)
            
            # 逐步提升流量比例
            percentage = min(100, percentage + self.increment)
            await self.router.set_canary(new_version, percentage)
        
        # 全量发布
        await self.router.promote_canary(new_version)
```

### 影子部署（Shadow Deployment）

```python
class ShadowDeployer:
    async def shadow_test(
        self,
        new_version: str,
        duration_hours: int = 24
    ):
        # 以影子模式运行新版本
        await self.enable_shadow(new_version)
        
        # 持续收集对比数据
        start = datetime.now()
        while datetime.now() - start < timedelta(hours=duration_hours):
            await asyncio.sleep(60)
            
            comparison = await self.compare_outputs()
            if comparison["divergence_rate"] > 0.1:
                await self.alert("High divergence in shadow test", comparison)
        
        # 生成对比分析报告
        return await self.generate_comparison_report(new_version)
```

### 模型迁移即部署

模型变更如今按照供应商的时间表推进，而非由你掌控。Claude Sonnet 4.5 将于 2026 年 11 月 30 日在 Claude API 和 Foundry 上退役（Anthropic 建议迁移至 Sonnet 5.5），但在 Bedrock 上将持续运行至 2027 年 4 月 8 日生命周期结束（自 10 月 8 日起已标记为 Legacy）；OpenAI 将于 12 月 11 日退役 `gpt-5-2025-08-07` 和 `o3-2025-04-16` 快照，并于 2027 年 1 月 14 日退役 GPT-4o、GPT-4o mini、GPT-4.1 和 GPT-4.1 mini 快照及其微调版本。Anthropic 提前 60 天通知；OpenAI 声明对 GA 模型提前 6 个月、专用变体提前 3 个月、预览版最短提前 2 周通知，但实际上对前述 GA 级别的 GPT-4o 和 GPT-4.1 快照仅提前了约 3 个月（10 月 14 日发布通知），且 `gpt-5.4-cyber` 在 10 月 1 日仅提前 20 天即告退役，因此规划迁移窗口时应按少于官方声明的最短时间来准备。

最新一代模型还会改变 API 契约，因此在质量尚未开始度量之前，迁移就可能因请求结构不兼容而失败：

- Claude Fable 5.1、Opus 5.5 和 Sonnet 5.5 在 `tool_choice` 为 `any` 或 `tool` 时会返回 400；请改用 `auto` 配合严格模式工具（strict tools）或结构化输出。
- Opus 5.5 的 thinking 功能无法关闭，而在 Sonnet 5.5 上传入 `thinking: {"type": "disabled"}` 会返回 400（最低可设档位为 `between_tools`）。
- 思考块（Thinking Blocks）与模型及会话绑定：其他模型无法读取的思考块会被静默丢弃，且在 2026 年 8 月 31 日及之后创建的账号上，编辑思考块之前的历史消息会返回 400。因此，直接回放旧模型录制的对话记录并不能有效测试新模型。
- GPT-6 Astra 移除了 temperature、`top_p` 和 logprobs，并要求通过 Responses API 调用工具。

将模型升级完全视同一次代码部署：在新模型 ID 上运行完整评测套件，对客户端实际发送的请求做契约测试，在生产流量上进行影子测试，然后像任何常规发布一样使用相同的回滚触发器执行金丝雀发布。在旧模型退役日期到来之前，始终保留其作为回滚目标，并将该退役日期写入部署日历。

---

## 回滚流程 <a id="rollback-procedures"></a>

### 自动回滚（Automated Rollback）

```python
class AutoRollback:
    def __init__(self, rollback_thresholds: dict):
        self.thresholds = rollback_thresholds
    
    async def monitor_and_rollback(self, version: str):
        while True:
            metrics = await self.get_live_metrics(version)
            
            # 检查错误率
            if metrics["error_rate"] > self.thresholds["error_rate"]:
                await self.trigger_rollback(version, "error_rate_exceeded")
                return
            
            # 检查延迟
            if metrics["p99_latency"] > self.thresholds["p99_latency"]:
                await self.trigger_rollback(version, "latency_exceeded")
                return
            
            # 检查质量得分（抽样）
            if metrics.get("quality_score", 5) < self.thresholds["quality_score"]:
                await self.trigger_rollback(version, "quality_degradation")
                return
            
            await asyncio.sleep(60)
    
    async def trigger_rollback(self, version: str, reason: str):
        previous = await self.get_previous_version()
        await self.router.rollback_to(previous)
        await self.alert(f"Auto-rollback from {version}: {reason}")
```

---

## 面试题 <a id="interview-questions"></a>

### Q：如何在上线生产前测试 Prompt 变更？

**参考高分回答：**

“我采用多阶段测试流水线：

**阶段 1：静态校验。** 检查语法、Token 限制和模板错误，速度快且成本极低。

**阶段 2：单元测试。** 验证模板渲染、输出解析及确定性行为，同样执行迅速。

**阶段 3：黄金测试集测试。** 运行必须通过的已知输入/输出对，用于捕获明显的功能回归。

**阶段 4：LLM 评测。** 采用 LLM-as-a-Judge 进行抽样评测，从相关性、准确性等维度度量质量。成本相对较高，但能发现细微的质量问题。

**质量门禁：** 所有阶段必须达到设定阈值，例如黄金测试集通过率 > 95%，质量评分 > 4.0/5.0。

**部署策略：** 以 5% 流量启动金丝雀发布，观察 30 分钟并监控核心指标，确认无异常后逐步扩大流量。

关键认知在于 LLM 的输出具有非确定性，因此测试必须是统计意义上的。我无法保证 100% 绝对正确，但可以确保质量稳定维持在可接受的边界之内。”

### Q：哪些指标触发条件应当引起自动回滚？

**参考高分回答：**

“我会配置多维度的自动回滚触发条件：

**错误率：** 若错误率连续 5 分钟超过 5%，立即回滚。这能捕获直接的服务故障或接口报错。

**延迟：** 若 P99 延迟连续 10 分钟超出 SLA（例如 10 秒），立即回滚。这能捕获性能退化问题。

**质量评分：** 若抽样质量评分跌破 3.5/5.0，立即回滚。这能捕获隐蔽的输出质量下降。

**用户信号：** 若负向反馈率激增至基线的 2 倍，触发告警排查并在必要时执行回滚。

**落地实现：**
- 由 Prometheus 告警触发自动回滚脚本
- 自动向研发团队发送通知
- 回滚至上一个已知健康的稳定版本
- 在问题查明前阻断后续新部署

核心原则在于快速发现与迅速止损。一个有缺陷的 Prompt 在生产环境暴露 10 分钟尚可接受，但暴露 10 小时绝对不可接受。”

### Q：你的模型供应商将在 60 天后退役当前产品所依赖的模型，如何安全完成迁移？

**参考高分回答：**

“我会将其视为一次有严格截止日期的计划内发布，分四步推进：

**1. 契约先行。** 在度量质量之前，先确认请求能够正常跑通。Fable 5.1、Opus 5.5 和 Sonnet 5.5 会拒绝强制性的 `tool_choice`（Haiku 5.5 虽接受该参数但会跳过 thinking），Sonnet 5.5 会拒绝 `thinking: disabled`，而 GPT-6 Astra 会拒绝 temperature 参数。我会针对客户端实际发送的请求运行契约测试并调整请求结构（例如用严格模式工具或结构化输出替代强制工具调用，用 effort 替代 temperature）。

**2. 在新模型 ID 上运行评测。** 执行完整黄金测试集以及抽样 LLM-as-a-Judge 评测，并同步记录成本与延迟，因为不同版本的默认 effort 与 thinking 行为差异对账单的影响往往不亚于对质量的影响。同时绝不复用旧模型生成的对话记录作为多轮测试夹具（fixtures），因为新版 Claude 模型会丢弃或拒绝来自其他模型的思考块。

**3. 先影子测试，再金丝雀发布。** 先用真实流量做影子测试观察输出差异率，随后采用常规回滚触发器推进金丝雀发布。在退役日期到达之前，旧模型一直作为可用的回滚目标保留。

**4. 固化流程制度。** 将各模型的退役日期按模型与平台维度录入统一注册表，因为同一模型在不同云平台上的退役时间可能相差数月；同时针对生产模型 ID 定时运行评测，以便在供应商侧发生静默变更时也能及时捕获。

如果流水线原本就已就绪，60 天完全够用；但如果需要等到迁移时才现搭评测套件，60 天远远不够。”

---

## 参考资料 <a id="references"></a>

- ML Ops: https://ml-ops.org/
- LangSmith: https://docs.smith.langchain.com/
- Promptfoo: https://www.promptfoo.dev/
- OpenAI 弃用说明: https://developers.openai.com/api/docs/deprecations
- Anthropic 模型弃用说明: https://platform.claude.com/docs/en/about-claude/model-deprecations
- StepSecurity, ChainDrop npm 蠕虫分析: https://www.stepsecurity.io/blog/chaindrop-npm-worm
- AIR Security, Plugin4Shell 漏洞分析: https://www.air.security/blog-posts/plugin4shell

---

*上一篇：[LLM 基础设施](01-llm-infrastructure.md) · 下一篇：[AI 网关与模型路由](03-ai-gateways-and-model-routing.md)*
