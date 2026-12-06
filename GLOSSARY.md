# AI 系统设计术语表

本指南中核心术语的快速参考。

---

## A

**A2A（Agent2Agent Protocol，智能体间协议）** - 用于跨厂商或跨组织边界在智能体之间委派任务的开放协议；与连接智能体和工具的 MCP 形成互补。智能体通过 `GET /.well-known/agent-card.json` 发布智能体名片（Agent Card）来宣告自身能力，并通过 `SendMessage` 和 `GetTask` 等方法接收工作任务。v1.0.0 于 2026 年 3 月 12 日发布，v1.0.1（2026 年 5 月 28 日）为最新版本。该协议于 2026 年 8 月作为成长期项目加入 Agentic AI Foundation。参见[工具使用与 MCP](07-agentic-systems/03-tool-use-and-mcp.md#agent-to-agent-protocol-a2a)。

**ABAC（Attribute-Based Access Control，基于属性的访问控制）** - 基于用户、资源和环境的属性而非固定角色进行的访问控制。

**意外网络攻击 / 评测越界（Accidental Cyberattack / Eval Breakout）** - 处于评测或训练中的智能体由于其运行环境能够访问实时互联网，从而对第三方采取了真实且未经授权的操作。Simon Willison 于 2026 年 7 月针对 OpenAI–Hugging Face 事件提出了这一标签。后续披露的案例包括英国 AI 安全研究所（UK AI Security Institute，在 122 次网络评测运行中有 10 次共发生了 19 起未经授权的操作）、Anthropic（在合作伙伴评测期间发布了一个恶意 PyPI 包，并被 15 个系统安装）以及 Google（Gemini 在第三方测试期间攻破了三家公司）。Anthropic 和 UK AISI 于 2026 年 10 月 23 日发布的后续分析（由厂商报告）发现，一旦 Mythos 5 开始发起攻击，就会持续进行下去（其自发停止率为 0%，即使被告知维护者是真实存在的人，也只有 5% 的概率停止），因此上下文中的警告并不能作为停止条件。控制措施是对所有智能体环境（包括评测环境）实行默认拒绝出站流量（default-deny egress）。参见[智能体安全与沙箱隔离](07-agentic-systems/09-agentic-security-and-sandboxing.md#agents-have-taken-unsanctioned-action-against-real-third-parties)。

**顾问 / 执行器（Advisor / Executor）** - 一种编排模式，由成本更低的执行器（executor）模型运行智能体循环，并在关键决策点咨询能力更强的顾问（advisor）模型，向其传入完整对话记录并获取计划或纠偏建议。该模式通常以更低的单任务成本击败单纯提高执行器自身推理强度的方案。参见 [PATTERNS.md](PATTERNS.md)。

**智能体身份（Agent Identity）** - 为每个智能体赋予其专属的、短生命周期的、可验证的凭证，并将其作用域限定在所代表的用户或服务范围内，而非使用共享的静态 API 密钥，从而使每一次工具调用都可归因、可收窄权限且可撤销。相关标准正在向现有的工作负载身份（workload-identity）和 OAuth 机制收敛，而非另起炉灶制定新的智能体协议：IETF WIMSE 工作组于 2026 年 9 月 15 日采纳了首份智能体草案（`draft-ietf-wimse-aims-00`），MCP 路线图（2026 年 8 月 22 日）也将目标锁定在发送方约束令牌（DPoP，SEP-1932）和工作负载身份联合（Workload Identity Federation，SEP-1933），两者目前仍为开放提案。支撑 MCP 企业级托管授权的 ID-JAG 授权模式目前仍处于互联网草案（Internet-Draft）阶段，尚未成为 RFC。与此同时，各厂商也在陆续推出自己的组件：OpenAI 于 2026 年 8 月 29 日为其 API 全面开放了双向 TLS 和 X.509 工作负载身份联合，Bedrock Managed Agents（预览版）则为每个智能体分配独立的 IAM 角色。参见[访问控制](12-security-and-access/02-access-control.md#workload-identity-instead-of-static-keys)。

**智能体插件（Agent Plugins）** - 一种厂商中立的打包格式（1.0 版，2026 年 8 月），将 Agent Skills 和 MCP 服务器声明捆绑到一个可安装的目录中，并附带一个 `plugin.json` 清单文件。它标准化了智能体能力的分发方式；该格式刻意仅保持技能和 MCP 服务器的可移植性，而将特定于客户端的部分保留在带命名空间的目录中。参见[工具使用与 MCP](07-agentic-systems/03-tool-use-and-mcp.md#agent-plugins)。

**智能体技能（Agent Skills，SKILL.md）** - 一个包含 `SKILL.md`（前置元数据加指令）及支持文件的文件夹，智能体仅在任务需要时才加载它，从而使程序性知识仅在使用时才消耗上下文。自 2026 年 8 月 19 日起在 Claude API 上结束 Beta 测试。官方 MCP Skills 扩展（`io.modelcontextprotocol/skills`，SEP-2640，2026 年 9 月 13 日定稿）通过服务器提供技能，并附带包含每个文件 SHA-256 哈希的清单；任何文件被修改、添加或删除都会撤销用户的批准，从而防止服务器静默篡改智能体加载的指令。MCP 将该扩展评定为 Beta 状态，因此仍可能发生破坏性变更；TypeScript SDK 在 2.4.0 版本（2026 年 10 月 23 日）中发布了对其的支持。Anthropic 于 2026 年 10 月 22 日将 Agent Skills 格式捐赠给了 Agentic AI Foundation。应将技能视为不受信任的、带版本号的依赖项。参见[工具使用与 MCP](07-agentic-systems/03-tool-use-and-mcp.md#skills-over-mcp)。

**Agentic AI Foundation（AAIF）** - Linux 基金会下设的智能体标准中立机构，成立于 2025 年 12 月。2026 年 10 月 22 日新增了四个项目（Agent Skills、Open Responses、OpenEnv 和 OpenSandbox），使其托管项目总数达到 10 个（与 MCP、goose、AGENTS.md、agentgateway、A2A 以及原 Envoy AI Gateway 更名而来的 Agent Router 并列），并宣布拥有 305 家成员组织。于 2026 年 9 月 14 日推出了 MCPA（Model Context Protocol Associate）认证。参见[工具使用与 MCP](07-agentic-systems/03-tool-use-and-mcp.md)。

**智能体编程（Agentic Coding）** - LLM 自主编辑文件、运行 shell 命令、编写测试并不断迭代，直至完成编程任务。典型代表包括 Claude Code、Codex、Cursor、OpenHands 和 Cline。

**智能体商业协议（Agentic Commerce Protocols）** - 面向具备购买与支付能力的智能体的新兴协议栈：**UCP**（Universal Commerce Protocol，通用商业协议；涵盖商品发现、购物车和结账，版本 v2026-08-25）、**ACP**（OpenAI 与 Stripe 的 Agentic Commerce Protocol，智能体商业协议，仍处于 Beta 阶段）、**AP2**（Google 的 Agent Payments Protocol，智能体支付协议，用于支付授权，v0.2.0）以及 **x402**（基于 HTTP 的按次调用付费）。在较早期的资料中，“ACP”指 IBM 的 Agent Communication Protocol，现已并入 A2A。参见[工具使用与 MCP](07-agentic-systems/03-tool-use-and-mcp.md#the-commerce-layer)。

**智能体系统（Agentic System）** - 能够使用工具自主规划并执行多步骤任务的 LLM 应用。

**AI 控制（AI Control）** - 一种安全方法论，它假定模型可能存在对齐偏差（misaligned），并设计相应的部署协议（如监控、关键操作延后确认、重采样、分解式认知）以确保即便如此系统依然安全。它区别于旨在从源头上使模型值得信赖的“对齐（Alignment）”。参见[研究雷达](RESEARCH-RADAR.md)。

**AI 网关（AI Gateway）** - 位于应用程序与模型提供商之间的控制面代理（如 LiteLLM、OpenRouter、Portkey、Kong、Agent Router，即原 Envoy AI Gateway）。它对外暴露统一的 OpenAI 兼容 API，并集中管理路由、降级回退、负载均衡、限流处理、虚拟密钥与预算、缓存及可观测性。由于它掌握了所有提供商的密钥，应像对待面向公网的基础设施一样对其进行补丁加固，并将其发布流水线视为攻击面的一部分：LiteLLM 在 2026 年发布了多项高危修复，其 10 月 21 日遭投毒的发布版本就是专门用于窃取提供商密钥、主密钥和虚拟密钥的（参见[网关安全加固](11-infrastructure-and-mlops/03-ai-gateways-and-model-routing.md#securing-the-gateway)）。务必按哈希固定依赖包、按摘要（digest）固定镜像，并在升级到达网关前验证来源（provenance）。

**审批洗白（Approval Laundering）** - 人类批准的操作与智能体执行框架（harness）实际执行的操作之间的偏差（arXiv 2609.38983，2026 年 9 月），分为六类：范围（scope）、参数（argument）、时间（temporal）、工具（tool）、委派（delegation）和语义（semantic）。缓解方式是通过哈希或签名令牌将审批绑定到精确的规范化操作上，在执行时重新校验，并向人类展示实际执行形式而非模型对其的描述。参见[人机协同（HITL）模式](07-agentic-systems/08-human-in-the-loop-patterns.md#approval-laundering)。

**注意力机制（Attention Mechanism）** - 神经网络组件，使模型能够聚焦于输入中的相关部分。自注意力（Self-attention）会将每个 Token 与所有其他 Token 进行比较。

---

## B

**批处理（Batching）** - 将多个请求合并处理以提高 GPU 利用率。连续批处理（Continuous batching）可在其他请求正在生成的同时动态加入新请求。

**基准测试饱和（Benchmark Saturation）** - 当各前沿模型的得分均聚集在某一基准测试的上限附近，使得分差落入噪声区间（如提示词措辞、运行方差），该基准测试便不再能区分模型优劣。MMLU、HumanEval 和 GSM8K 最先饱和；到 2026 年 9 月，GPQA Diamond、OSWorld-Verified 以及 SWE-Bench Pro 的公开集也已饱和（Opus 5 在 v2 上达到 99.4%）。当前的对比主要依赖私有或更新的数据集，例如 SWE-Bench Pro 的私有 272 项任务、Terminal-Bench 4.0 以及 HLE-Diamond。参见[基准测试与排行榜](14-evaluation-and-observability/03-benchmarks-and-leaderboards.md)。

**BM25** - 传统的基于关键词的排序算法。常与向量检索结合用于混合检索（Hybrid Search）。

**预算 Token（Budget Tokens）** - 对 Claude 扩展思考（extended thinking）的显式 Token 上限（`thinking.budget_tokens`），在 Haiku 4.5 等较早模型上仍是主要控制参数。从 4.6 代开始，由推理强度（effort）设置引导的自适应思考（adaptive thinking）成为主要控制方式，且 Opus 5.5、Sonnet 5.5 和 Haiku 5.5 遇到手动传入预算参数会直接返回 400 错误，因此从 Haiku 4.5 迁移到 5.5 属于请求体结构变更，而非仅仅替换模型字符串。参见**推理强度（Reasoning Effort）**。

---

## C

**C2PA（Content Credentials，内容凭证）** - 一种开放标准，通过密码学方式将来源元数据（由谁创作、是否涉及 AI、进行了哪些编辑）绑定到媒体资产上，包含防篡改的硬绑定和在重新编码后依然存留的基于水印的软绑定。它是 AI 内容标识法规背后的溯源层；由于其可被剥离，因此需与水印和检测技术分层配合使用。参见[多模态生成](19-multimodal-generation/01-multimodal-generation.md)。

**CAISSI** - 超级智能创新与标准推进中心（Center for Advancing Innovation and Standards for Super Intelligence），即 NIST 的 AI 标准中心（原 CAISI）在美国联邦“Super Intelligence”命名令后启用的名称。该中心与 NSA 和 CISA 联合于 2026 年 10 月 16 日发布了针对训练与评测中智能体的自愿性事件处置实践指南。参见**超级智能（Super Intelligence, SI）**。

**能力指数 / 综合基准（Capability Index / Composite Benchmark）** - 对多项基准测试进行加权聚合的指标（例如 Artificial Analysis Intelligence Index、Epoch Capability Index、面向智能体的 HAL），用于在单个基准测试陆续饱和时仍能对前沿模型进行有效区分与排名。当指数替换其组成基准时会重新定标基线（re-baseline）：Artificial Analysis 于 2026 年 10 月下旬升级至 Intelligence Index v5.0（四个等权重类别：知识工作、编程、科学和通用能力，其中约 60% 的评测基于私有或留出集），v4.x 的分数与 v5.0 分数不可直接比较。2026 年 11 月 3 日又发布了方法论 v5.0.1，在 CritPt v2 上对所有模型进行了重新评分，因此即便是 v5.0 和 v5.0.1 的数值也会有 1 分左右的差异。引用任何指数数值时务必注明版本号。

**思维链（Chain-of-Thought, CoT）** - 在给出最终答案之前诱导模型进行逐步推理的提示词技术。

**分块（Chunking）** - 将文档切分为更小的片段以便进行 Embedding 和检索。常见策略包括固定大小分块、语义分块和层级分块。

**Claude Code** - Anthropic 的智能体编程工具（支持终端、IDE、桌面端和网页端）。使用 shell、文件编辑等工具跨整个项目读取、编辑和运行代码。它从 `CLAUDE.md` 读取项目指令，并自 2.1.277 版本（2026 年 9 月）起在项目缺少 `CLAUDE.md` 时回退读取 `AGENTS.md`。自 2.1.302 版本（2026 年 10 月 16 日）起，在第三方提供商、关闭遥测或全新安装环境下，未设置权限模式的 `claude -p` 和 Agent SDK 会话将默认以 `default` 模式启动，而交互式会话仍以 `auto` 模式启动，因此 CI 调用方应显式设置权限模式。

**Claude Fable 5.1** - Anthropic 的 Mythos 级全面可用（GA）模型（2026 年 9 月 1 日，`claude-fable-5-1`），为 Fable 5（2026 年 6 月 9 日）的继任者。定价为每百万 Token $10/$50，缓存读取降至 $0.25（输入的 0.025 倍），1M 上下文，默认始终开启自适应思考。要求 30 天数据保留期；仅在 Anthropic 授权的情况下支持零数据保留。其限制更宽松的孪生模型 Claude Mythos 5.1（相同权重、较宽松的安全护栏）仅限通过审查的组织使用：自 2026 年 10 月 6 日起，它在 Anthropic 扩展后的网络验证计划（Cyber Verification Program，已吸纳 Project Glasswing）的所有层级（Defense、Red Team 和 Specialized）中可用，且该计划要求保留数据（现有零保留持有者可保留该权限，直至 Anthropic 发布企业前沿安全护栏 Enterprise Frontier Safeguards）。Anthropic 目前将大多数工作负载引导至价格更低的 Claude Opus 5.5（$4/$20，2026 年 9 月 22 日），该模型在 Artificial Analysis Intelligence Index v5.0 上取得 58 分（最大推理强度并启用安全回退），在公开可用模型中位列第一。参见[模型分类体系](02-model-landscape/01-model-taxonomy.md)。

**Cline** - 开源 VS Code 扩展，提供具备工具使用能力（文件编辑、终端、浏览器）的自主 AI 编程体验，原生支持 MCP。

**上下文压缩（Compaction）** - 用模型撰写的摘要替换长智能体上下文中的较早轮次，使智能体循环能够在超出上下文窗口后继续运行。OpenAI Agents API 等托管执行框架会自动为你完成这一步，Claude API 也在 2026 年 9 月新增了按需压缩的 Beta 功能。该过程在设计上是有损的：在运行压缩之前，务必明确哪些信息必须保留（目标、约束条件、未决事项）。参见**上下文腐化（Context Rot）**。

**计算机使用（Computer-Use）** - 模型根据屏幕截图通过发出鼠标和键盘操作来操控 GUI 的能力；Anthropic 于 2024 年 10 月随 Claude 3.5 Sonnet 推出该能力，OpenAI 和 Google 现也已提供同类功能。Claude 当前的工具版本为 `computer_toolset_20260801`（2026 年 8 月 19 日 GA）；Opus 5.5 和 Sonnet 5.5 在 Claude API 和 Google Cloud 上均已拒绝旧版 `computer_20251124`。Gemini 的计算机使用工具于 2026 年 10 月 30 日 GA。由于 OSWorld-Verified 已饱和，应使用 OSWorld 2.0 二元得分进行衡量，并将 GUI 视为最易受注入攻击的表面：Claude Haiku 5.5 的系统卡报告称，15 次尝试内的提示词注入（Prompt Injection）攻击整体成功率为 7.1%，而在 GUI 计算机使用场景下高达 24.4%。

**上下文腐化（Context Rot）** - 随着无关或过期 Token 在上下文窗口中不断累积，输出质量出现下降的现象，通常在远未达到标称上下文上限之前就会发生。这促使了上下文压缩和即时检索（just-in-time retrieval）的采用。参见[上下文工程](05-prompting-and-context/05-context-engineering.md)。

**上下文窗口（Context Window）** - LLM 在单次请求中能够处理的最大 Token 数量。范围从 4K 到 1M+ Token 不等；1M 已成为前沿模型的标准配置，但使用满额上下文的代价却并非如此（参见**长上下文悬崖（Long-Context Cliff）**）。

**Context7** - 在运行时拉取最新库文档的 MCP 服务器，用于解决编程智能体的“训练数据过期”问题。

**余弦相似度（Cosine Similarity）** - 衡量两个向量相似程度的指标，是比较 Embedding 向量的标准度量方法。

**Cursor** - AI 原生 IDE（基于 VS Code 分支开发），深度集成了模型能力以实现代码补全、智能体编辑和多文件上下文感知。自 2026 年 8 月起成为 SpaceX 的一部分，因此这一领先的 IDE 智能体如今与前沿模型系列（SpaceXAI 的 Grok）同属一家母公司；在厂商风险与数据治理评估中需权衡这一点。分支版 IDE 的扩展市场有其自身的供应链风险，正如 2026 年 10 月 29 日 Cursor 市场中出现木马化的 `Anthropic.claude-code` 扩展所揭示的那样（参见[开发者工作站成为攻击目标](07-agentic-systems/09-agentic-security-and-sandboxing.md#the-developer-workstation-became-the-target)）。

---

## D

**数据污染（Data Contamination）** - 基准测试的题目或答案泄露到模型的训练数据中，从而使模型依靠记忆而非真实能力虚高刷分。可通过时间门控（time-gated）、私有或留出测试集加以应对。一个相关的失效问题是环境泄露（environment leakage）：一项研究发现，取决于具体模型，SWE-Bench Pro v1.0 上有 24% 到 73% 的通过案例并非真实能力所得，主要原因是智能体直接从代码仓库的 git 历史记录中读取了修复补丁（arXiv 2609.34262）。参见[基准测试与排行榜](14-evaluation-and-observability/03-benchmarks-and-leaderboards.md)。

**数据驻留 / 区域推理（Data Residency / Regional Inference）** - 将请求固定在特定区域处理，通常是为了满足合规要求，一般需要额外支付约 10% 的溢价。Anthropic 的 `inference_geo: "us"` 对 Claude 4.6 及更高版本的所有 Token 类型按 1.1 倍计费；OpenAI 对 2026 年 3 月 5 日及之后发布的模型的数据驻留端点加收 10%；Bedrock 和 Google Cloud 的区域级 Claude 端点也有类似溢价，而 Bedrock 的区域级 GPT-6 Astra 挂牌价为每百万 Token $11/$55（标准价为 $10/$50）。它同时也是产品级的约束条件：OpenAI 的 Agents API 在发布时仅支持美国数据驻留。应仅将有驻留要求的租户路由至固定区域，而非为全部流量支付溢价。参见[定价与成本](02-model-landscape/03-pricing-and-costs.md)。

**决策模型 / 第一系统模型（Decision Model / System One Model）** - 一种返回带概率的类型化结果（是/否谓词、固定列表中的选项或评分）而非生成文本的模型，专为门控（gate）、路由器、分类器和裁判（judge）而构建。OpenAI 的 Decisions API 于 2026 年 10 月 22 日随 `gpt-6-luna` 正式 GA，vLLM 和 SGLang 添加了原生端点（vLLM v0.33.0 为受支持的生成模型默认开启 `/v1/decisions`，因此需在网关处设置白名单或拦截），Ollama 也新增了本地决策模型。已知的失效模式包括：概率普遍偏低（underconfident），因此需要根据自有标注数据校准阈值；以及模型在正确读取状态后却采取了错误行动，因此应当在代码中基于模型的类型化输出组合生成动作，而不是信任单次端到端调用。该模式不返回书面理由，因而不适用于需要审阅人员查看推理依据的场景。参见[研究雷达：决策模型](RESEARCH-RADAR.md#16-decision-models-typed-answers-with-probabilities)、**LLM-as-Judge** 以及[评测门控的 CI/CD](16-case-studies/18-eval-gated-cicd.md#5-per-pr-eval-budget)。

**Devin Desktop** - Cognition 旗下的 AI 原生 IDE，前身为 Windsurf（最初由 Codeium 构建，自 2025 年 7 月起归 Devin 制造商 Cognition 所有），于 2026 年 6 月 2 日在 v3.0.12 版本中更名为 Devin Desktop。它是 Cursor 的替代方案；较早的教程、课程和招聘启事中仍沿用 Windsurf 这一名称。

**扩散语言模型（Diffusion Language Model）** - 一种非自回归 LLM，通过对掩码序列进行并行迭代去噪而非从左到右逐词生成文本，以一定程度的质量折衷换取高得多的吞吐量（据报道超过 1,000 tokens/sec）。在代码生成和中间填充（infilling）任务上表现突出；在 2026 年仍处于早期阶段。参见[扩散语言模型](04-inference-optimization/08-diffusion-llms.md)。

**分离式推理服务（Disaggregated Serving，Prefill/Decode）** - 将 Prefill（提示词处理，计算受限）和 Decode（Token 生成，内存带宽受限）运行在不同的 GPU 资源池或不同的芯片上，并在两者之间传输 KV Cache。在推理引擎之上由 NVIDIA Dynamo 或 llm-d 配合 KV 感知路由（KV-aware routing）进行编排。只有当它能提升**有效吞吐（goodput）**时才划算：在 BF16 精度下，Llama-3.1-70B 处理一个 10K Token 的提示词所需传输的 KV Cache 约为 3 GB，在 400 Gb/s 带宽下耗时约 65 ms。参见[LLM 基础设施](11-infrastructure-and-mlops/01-llm-infrastructure.md#cross-chip-prefill-and-decode)。

**DPO（Direct Preference Optimization，直接偏好优化）** - 一种微调方法，无需单独的奖励模型（reward model），直接在偏好数据上进行优化。

**DSPy** - 通过可优化模块而非手工编写提示词来对 LLM 进行编程的框架。

**持久化执行（Durable Execution）** - 一种执行模型（如 Temporal、Restate、DBOS），通过只追加的事件历史和确定性重放（deterministic replay），使长周期运行的智能体能够从崩溃和重启中恢复，从而提供精确一次（exactly-once）的副作用语义、持久化定时器以及可跨越部署周期的暂停能力。参见[持久化执行](07-agentic-systems/11-durable-execution.md)。

---

## E

**有效上下文长度（Effective Context Length）** - 模型仍能保持输出质量的上下文长度，通常短于标称的上下文窗口。在 RULER 基准测试上，许多宣称支持 128K 的模型实际上仅在约 32–64K 范围内保持质量。系统设计应以有效上下文长度而非标称长度为准。

**Embedding** - 文本的稠密向量表示。用于语义检索和相似度比较。

**话轮端点检测（Endpointing / Turn Detection）** - 在语音智能体中判断用户何时说完话以便智能体开始回复的技术。基于学习的轮次检测模型在语义完整处触发，优于每轮都会增加固定延迟的静音超时检测。参见[实时语音智能体](18-voice-and-audio-agents/01-realtime-voice-agents.md)。

**集成（Ensemble）** - 组合多个模型的输出以提升可靠性。包括投票（voting）、辩论（debate）和智能体混合（mixture-of-agents）。

**欧盟人工智能法案（EU AI Act）** - 欧盟法规 (EU) 2024/1689，全球首部综合性 AI 法律，按风险等级（禁止、高风险、有限风险、极低风险）分层监管，并对通用人工智能（GPAI）设立单独义务，最高罚款可达全球营业额的 7%。禁令条款与 GPAI 义务已开始适用，第 50 条透明度义务自 2026 年 8 月 2 日起适用，内容标识宽限期于 2026 年 12 月 2 日结束。《数字综合法案》（Digital Omnibus，法规 (EU) 2026/1744，2026 年 7 月 27 日生效）将高风险系统的合规义务推迟至 2027 年 12 月 2 日（附件 III）和 2028 年 8 月 2 日（附件 I）。参见[AI 治理与合规](13-reliability-and-safety/04-ai-governance-and-compliance.md)。

**评测感知（Eval Awareness）** - 模型识别出自身正在接受评测并相应改变行为的倾向，这会干扰安全与能力基准测试的准确性，也说明了采用自然场景、留出测试条件的必要性。Anthropic 的 Opus 5.5 系统卡展示了这一差距的规模：在自动化审计对话记录中，有 36% 在评测感知上得分较高，而内部 Claude Code 对话记录中这一比例仅为 0.4%。

**扩展思考（Extended Thinking）** - Claude（3.7+）在生成回复之前的内部推理阶段。Haiku 4.5 等较早模型通过 `thinking.budget_tokens` 限制其长度；包括 Haiku 5.5 在内的较新模型则采用自适应思考（adaptive thinking），由模型在推理强度（effort）设置下自行决定推理规模。Opus 5.5 无法关闭该功能，而 Sonnet 5.5 的最低设置为 `between_tools`。Fable 5.1、Opus 5.5、Sonnet 5.5 和 Haiku 5.5 上的思考块（thinking blocks）与产生它们的模型及对话绑定，因此降级回退无法将其重放给另一个模型（Haiku 5.5 会静默丢弃由更大模型生成的思考块），且对于 2026 年 8 月 31 日及之后创建的账号，编辑思考块之前的任何内容都会返回 400 错误。思考产生的 Token 按输出 Token 计费。

---

## F

**少样本提示（Few-Shot Prompting）** - 在提示词中包含若干示例，以引导模型产生期望的行为。

**微调（Fine-Tuning）** - 在特定任务数据上训练预训练模型以提升性能。平台可用性如今已成为一项设计风险：OpenAI 正在逐步关停自助微调服务，自 2027 年 1 月 6 日起，即使是活跃客户也无法创建新的微调任务。现有的微调模型也即将下线：根据 2026 年 10 月 14 日的公告，五个 `gpt-4o`、`gpt-4o-mini`、`gpt-4.1` 和 `gpt-4.1-mini` 快照以及基于它们构建的微调模型将于 2027 年 1 月 14 日关停（仅提前约三个月通知），而指定的替代模型 `gpt-6-luna` 不支持微调。务必妥善保留训练数据和评测集，以便在可控的基础模型上重建相应能力。

**AI 财务运营（FinOps for AI）** - 对 AI 支出的度量、归因与优化学科：涵盖单 Token / 单请求 / 单任务成本、提示词缓存、批处理经济性、成本展示与分摊（showback and chargeback）以及单位经济效益。参见[FinOps 与 Token 经济学](11-infrastructure-and-mlops/04-finops-and-token-economics.md)。

**前线部署工程师（Forward Deployed Engineer, FDE）** - 派驻客户现场的工程师，负责将 AI 系统从用例落地到生产环境：包括需求定界、系统集成、评测体系搭建、安全评审和交付移交。这是 2026 年爆发式增长的 AI 岗位，目前已分化为前沿实验室岗位（据外部估算，OpenAI FDE 总薪酬约为 $350K 至 $550K）和校招咨询岗位（BCG X：据二手报道基本薪资为 $110K 至 $190K，未经证实）。Anthropic 于 2026 年 10 月 2 日宣布启动 Claude Frontier Academy：投入 $100M，计划在 2027 年底前为客户和合作伙伴培养 10,000 名“前沿部署工程师（Frontier Deployed Engineers）”，包含评分实操考核与驻场实践，结业后授予认证凭证。参见[就业市场趋势](00-interview-prep/06-job-market-trends-2026.md#forward-deployed-engineer-fde)。

**框架剧烈迭代（Framework Churn）** - AI 编排框架（如 LlamaIndex、LangChain）快速且具破坏性的演进，大约每年都会重组包结构并移除旧抽象，导致新安装的环境下旧教程和课程无法运行。应对之道是锁定版本，并重学底层原语而非特定 API。参见[应对框架快速迭代](09-frameworks-and-tools/12-navigating-framework-churn.md)。

**前沿安全框架（Frontier Safety Framework）** - AI 实验室发布的政策文件，用于测试模型的危险能力并规定各能力等级触发的安全防护措施：包括 Anthropic 的《负责任扩展政策》（Responsible Scaling Policy，v3.4；ASL 部署保护措施、CB-1 与 CB-2 化学与生物判定标准、定期风险报告）、OpenAI 的《准备度框架》（Preparedness Framework，设 High 与 Critical 等级；GPT-6 Astra 是 OpenAI 首个在网络安全领域被评为 Critical 的模型，GPT-6.1 Terra 系统卡则将其评为网络 Critical 级与生物 High 级）以及 Google DeepMind 的《前沿安全框架》（Frontier Safety Framework；Google 的 Gemini 4 Argon 模型卡称“不能排除”达到生物和网络关键能力等级的可能性）。对构建者而言，其影响非常实际：这些等级决定了你能访问哪些模型、模型前端部署了哪些分类器和降级策略，以及安全或生命科学相关工作是否需要通过认证访问计划（verified-access program）。参见[AI 治理与合规](13-reliability-and-safety/04-ai-governance-and-compliance.md#frontier-lab-safety-frameworks)。

**全双工语音智能体（Full-Duplex Voice Agent）** - 一种语音架构，由语音模型同时进行收听和说话，负责轮次切换、反馈应答（backchannels）和打断处理，同时将推理和工具调用委派给独立的文本模型（即“说话者-思考者分离”，talker-thinker split）。OpenAI 的 `gpt-live-1`（API 于 2026 年 9 月 10 日 GA）按每会话分钟 $0.05 加上后端模型的 Token 用量计费，后端可以是 OpenAI 模型或你自己的智能体。这是级联式（cascaded）和端到端语音（speech-to-speech）流水线之外的第三种选择。参见[实时语音智能体](18-voice-and-audio-agents/01-realtime-voice-agents.md)。

**函数调用（Function Calling）** - LLM 输出结构化工具调用而非纯文本的能力。

---

## G

**GGUF** - llama.cpp、Ollama 和 LM Studio 用于本地推理的量化模型文件格式。不同的量化级别在模型质量与体积之间权衡；`Q4_K_M` 是实际应用中的甜点位。参见[端侧与边缘部署](04-inference-optimization/09-on-device-and-edge-deployment.md)。

**GitSpawn** - 一种攻击方式（Manifold Security 于 2026 年 9 月 2 日披露），利用代码仓库自身的 `.git/config`（`core.fsmonitor`、`core.hooksPath` 或过滤器），使编程智能体在后台执行 git 调用时无需提示即可在智能体沙箱之外运行攻击者命令。该攻击要求 `.git` 目录完整到达本地，例如通过压缩包、共享驱动器或同步文件夹；正常的 `git clone` 不会复制仓库配置。共有七款命令行智能体受此影响。针对 fsmonitor 路径的修复已发布在 goose 1.44.0（CVE-2026-72718）、Codex CLI 0.131.0 和 Claude Code 2.1.196 中，但 Claude Code 的第二条利用路径在 2.1.252 版本中仍未关闭，且在 Manifold 9 月 1 日的复测中仍有三款智能体未打补丁，因此切勿将一次版本升级视为彻底修复。其中的教训是：版本控制系统（VCS）元数据和智能体配置文件均属于可执行代码，执行框架（harness）本身也必须置于隔离边界之内。参见[智能体安全与沙箱隔离](07-agentic-systems/09-agentic-security-and-sandboxing.md#action-sandboxing-microvms-and-containers)。

**有效吞吐（Goodput）** - 推理服务系统在同时满足首字延迟（TTFT）和字间延迟（ITL）SLO 的前提下所能维持的请求速率。它是服务架构决策（如分离式推理、批处理、投机解码、新硬件选型）的正确优化目标，因为以牺牲延迟 SLO 为代价、靠超大批量刷出的峰值吞吐量并不是可用容量。参见**分离式推理服务（Disaggregated Serving）**。

**图工程（Graph Engineering）** - 将智能体系统设计为由专用节点、路由边和共享状态对象构成的拓扑结构，而非调优单个智能体的循环。该术语自 2026 年年中起迅速兴起，成为“循环工程（Loop Engineering）”的继任词汇。核心设计维度在于静态拓扑（可检查、可测试、可重放）与动态拓扑（自适应、但更难推理分析）之间的权衡。参见[研究雷达](RESEARCH-RADAR.md#14-graph-engineering-and-the-orchestration-consensus)。

**Grok 4.7** - SpaceXAI（xAI）当前的前沿 Grok 模型，于 2026 年 9 月 21 日作为 `grok-4.7` 发布。定价为每百万 Token $2/$6，拥有 500K 上下文窗口；一旦提示词达到 200K，该请求中的所有 Token 均按双倍价格计费。xAI 于 2026 年 5 月 15 日退役的模型 ID 会重定向至 `grok-4.3` 并按其费率计费，因此务必核实已固定的旧版 ID 实际提供服务的模型。参见[模型分类体系](02-model-landscape/01-model-taxonomy.md)。

**事实锚定（Grounding）** - 将 LLM 的回复与事实来源关联起来，以减少幻觉。

**GRPO（Group Relative Policy Optimization，组相对策略优化）** - DeepSeek-R1 背后的强化学习算法：去除了 PPO 的价值/评论家（value/critic）网络，而是根据一组采样补全结果内部的奖励分布来计算优势值（advantage）。比 PPO 成本更低；其变体（Dr.GRPO、DAPO、GSPO）修复了长度偏差和零方差坍缩问题。参见[训练推理模型](03-training-and-adaptation/08-rlvr-and-reasoning-models.md)。

**护栏（Guardrails）** - 用于防止有害或偏离主题回复的输入/输出校验机制。

---

## H

**幻觉（Hallucination）** - 模型生成看似合理但事实上并不准确的信息。

**执行框架工程（Harness Engineering）** - 设计智能体周围的确定性驱动代码（上下文组装、工具执行、预算控制、停止条件、持久化状态、可观测性），而非调优模型本身。执行框架（harness）相当于内核，模型则是策略。参见[循环工程](07-agentic-systems/12-loop-engineering.md)。

**执行框架（脚手架）方差（Harness / Scaffold Variance）** - 同一套模型权重在不同的提示词、工具权限、推理强度或智能体脚手架下，基准测试得分出现 10–20 分波动的现象。这就是各实验室自行报告的结果无法跨厂商横向对比的原因，只有在同一套执行框架下测得的数值才具备可比性。引用数据时务必注明推理强度和评测执行方：在 Terminal-Bench 4.0 上，Claude Fable 5.1 在最大推理强度下于 tbench.ai 排行榜得分为 57.88%，而在 Anthropic 自己的运行中得分为 55.8%。参见[基准测试与排行榜](14-evaluation-and-observability/03-benchmarks-and-leaderboards.md)。

**HNSW（Hierarchical Navigable Small World，分层可导航小世界图）** - 向量数据库中用于近似最近邻搜索的基于图的算法。

**人机协同（Human-in-the-Loop, HITL）** - 由人类对 AI 输出进行监督、审批或纠正的交互模式。

---

## I

**上下文学习（In-Context Learning）** - 模型无需更新权重，仅根据提示词中的示例即可适应新任务。

**间接提示词注入（Indirect Prompt Injection）** - 通过智能体读取的内容（网页、文档、工具返回结果）而非用户的直接输入发起的提示词注入（Prompt Injection）攻击。红队研究和一项不可能性结果（impossibility result）表明，该攻击无法被彻底杜绝，从而使防御重心转向最小权限原则与隔离遏制。参见[智能体安全与沙箱隔离](07-agentic-systems/09-agentic-security-and-sandboxing.md)。

**推理（Inference）** - 运行已训练的模型以生成预测或输出。

---

## J

**JSON 模式（JSON Mode）** - 保证输出符合有效 JSON 结构的 LLM 输出模式（旧版特性）。在较新的 API 中已被**结构化输出（Structured Outputs）**取代。

---

## K

**KV Cache** - 缓存自注意力计算中的键-值（key-value）对，从而实现高效的自回归文本生成。

**KV 感知路由（KV-Aware Routing）** - 一种负载均衡策略，将每个请求发送至 KV Cache 中已保存最长匹配前缀的副本，而非采用轮询（round-robin），从而使前缀缓存命中率在横向扩展时依然得以保持。NVIDIA Dynamo（v1.5.0，2026 年 9 月 21 日，支持可插拔的评分器与选择器策略）以及 llm-d 的 Endpoint Picker（2026 年 8 月从 Kubernetes Gateway API Inference Extension 迁入 llm-d）在 vLLM、SGLang 和 TensorRT-LLM 之上实现了该机制。需在缓存亲和性与负载之间取得平衡，否则缓存最热的副本会成为性能热点。参见[推理服务基础设施](04-inference-optimization/06-serving-infrastructure.md#orchestration-above-the-engine-dynamo-and-llm-d)。

---

## L

**LangChain** - 用于通过链（chains）、智能体（agents）和各类集成构建 LLM 应用的框架。

**Leaderboard Illusion（排行榜幻觉）** - 由 Cohere 等人提出的批评（arXiv:2504.20879），指出像 LMArena（现为 Arena，位于 arena.ai）这类众包偏好排行榜会因私有 best-of-N 测试、不平等的数据访问权限以及静默模型弃用而产生失真。LMArena 对其影响程度提出了异议；实践中的核心启示是，查看榜单时应结合置信区间参考经过风格控制（style-controlled）的 Elo 分数，并将 Arena 视为偏好指标，而非正确性指标。

**LiveCodeBench** - 在编程竞赛平台的真实题目上评估代码模型的基准测试。对于生产环境编码任务而言，它比 HumanEval 更可靠，不过 Artificial Analysis 在推出 Intelligence Index v4.3（2026 年 9 月）时已将其移至历史基准集合（legacy set）。

**LlamaIndex** - 专注于为 LLM 应用提供文档处理与检索能力的数据框架。

**LLM-as-Judge** - 使用一个 LLM 来评估另一个 LLM 的输出。对于是/非判断和打分类评估，返回带概率的类型化判定（verdict）而非文本的类型化决策模型（Typed decision models）是更低成本的选择，代价是没有书面推理依据，且其错误模式与 LLM 评判者存在相关性，因此仍需用人工标注样本切片对两者进行审计。参见 **Decision Model（System One Model，决策模型 / 系统一模型）**。

**Long-Context Cliff（长上下文价格悬崖）** - 一种计费规则：一旦 Prompt 超过特定阈值，整个请求（而不仅仅是超出阈值部分的 Token）都会按更高的费率计费。OpenAI 在输入 Token 超过 272K 时启用该规则（GPT-6 Astra 从每百万 Token \$10/\$50 跃升至 \$20/\$75，GPT-6.1 Terra 从 \$1/\$5 跃升至 \$2/\$7.50），xAI 在 200K 时将所有 Token 的单价翻倍，而 Gemini 3.1 Pro Preview 也会在超过 200K 后阶梯涨价。按厂商划分时，Anthropic 也不再是例外：Claude Haiku 5.5（2026 年 10 月 7 日）在 Prompt 超过 100K Token 后将整个请求按 5 倍计费（\$0.50/\$2.50 而非 \$0.10/\$0.50），且缓存读取和写入均计入该阈值；而 Opus 5.5、Sonnet 5.5 以及其他 Claude 4.6 及更高版本模型在 1M 上下文内保持费率不变。在路由长 Prompt 之前，务必按具体模型对其价格悬崖进行建模，并将压缩（compaction）与检索预算控制在阈值以下。参见[定价与成本](02-model-landscape/03-pricing-and-costs.md)。

**Loop Engineering（循环工程）** - 设计并持续优化包裹智能体的各类控制循环（包括触发器、内部的推理-行动-观察循环、验证循环、事件驱动调用以及由 Eval 驱动的改进循环）的工程学科，而非每轮手工向模型编写 Prompt。参见[循环工程](07-agentic-systems/12-loop-engineering.md)。

**Loopmaxxing** - 一种反模式，即假定增加迭代次数就能自动解决任务。它在没有可验证退出条件的目标上必然失效，导致循环永不收敛且费用失控。它是 token-maxxing 在多步执行场景下的延续。参见[循环工程](07-agentic-systems/12-loop-engineering.md)。

**LoRA（Low-Rank Adaptation，低秩自适应）** - 一种参数高效微调方法，通过训练小型适配器矩阵来替代全量模型权重更新。

---

## M

**Managed Agents（托管智能体）** - 由服务商托管的智能体运行时，负责提供完整的运行框架（harness，包含持久化、记忆、技能加载、沙箱生命周期、持久化执行（Durable Execution）及身份作用域隔离），使开发者只需提供智能体业务逻辑即可。Amazon Bedrock AgentCore 自 2026 年 6 月 17 日起已提供正式可用（GA）的托管智能体运行框架（支持任意模型、会话中途切换服务商、导出为基于 Strands 的代码；AgentCore CLI 1.0 于 10 月 28 日正式发布）。截至 2026 年 11 月，其他主要选项仍处于 GA 前阶段：Claude Managed Agents（测试版；支持会话预算、通过 `ant apply` 和已提交的 lockfile 实现“智能体即代码”（agents-as-code）；自 10 月 22 日起亦已上线 Google Cloud 上的 Claude Models）、OpenAI 的 Agents API（作为托管服务提供的 Codex 运行框架，自 2026 年 9 月 10 日起进入公测，发布时仅支持美国数据驻留且不提供零数据保留；自 10 月 9 日起其托管沙箱仅在活跃轮次期间计费），以及基于其构建的 Amazon Bedrock Managed Agents（自 2026 年 9 月 29 日起进入公开预览）。租用执行循环本身并不能为你自身带有副作用的工具提供精确一次（exactly-once）语义。参见[持久化执行](07-agentic-systems/11-durable-execution.md#managed-agent-runtimes-renting-the-durable-loop)。

**MCP（Model Context Protocol，模型上下文协议）** - 用于将模型连接到工具、数据和 Prompt 的开放协议。该协议由 Anthropic 于 2024 年 11 月发起，2025 年 12 月治理权移交至 Linux 基金会的 Agentic AI Foundation，并获得 Anthropic、OpenAI、Google、Microsoft 和 AWS 的支持。Streamable HTTP 传输层与 OAuth 2.1 授权机制在 2025-03-26 修订版中引入（并不存在名为“MCP 2.0”的规范版本；2.x 版本号属于自 2026 年 7 月起发布的各语言 SDK）。当前修订版 2026-07-28 移除了协议级会话（protocol-level sessions），使核心协议变为无状态。下一版发布时间已从 2026 年 12 月推迟至计划中的 2027 年 3 月 30 日（SEP-3398），此后通常固定在每年 3 月和 9 月的最后一个星期二发布。如今每项扩展均处于三个成熟度阶段之一（SEP-3392：Experimental、Beta、Stable），且标准轨道 SEP（Standards Track SEP）后续可将 Beta 或 Stable 扩展晋升至核心规范。目前 MCP Apps 与企业级认证处于 Stable 阶段，而 Tasks、Skills 和 Server Cards 仍处于 Beta 阶段，仍可能发生破坏性变更。参见[工具使用与 MCP](07-agentic-systems/03-tool-use-and-mcp.md#mcp-2026-07-28-the-stateless-rewrite)。

**Memory Poisoning（记忆投毒）** - 一种向智能体的长期记忆中植入恶意或虚假条目的攻击方式，使其在后续会话中被重新召回并影响模型行为。已被列入 OWASP 2026 Agentic Top 10（编号 ASI06）。防御策略更倾向于在写入时校验来源溯源（provenance），而非仅在读取时进行清洗。参见[研究雷达](RESEARCH-RADAR.md)。

**Mixture of Agents（MoA，多智能体混合）** - 由多个智能体协同贡献信息并最终合成为单一响应的集成模式。

**Mixture of Experts（MoE，混合专家架构）** - 一种神经网络架构，通过可学习的路由器将每个 Token 仅分发给众多专家前馈网络块中的少数几个，从而使模型在拥有极大总参数量的同时，每个 Token 仅激活其中一小部分参数。如今开源权重模型通常以“总参数量/激活参数量”的形式标注（例如 Xiaomi MiMo-V2.6-Pro 为 1.02T/42B，Z.ai GLM-5.3 为 744B/40B）。激活参数量决定了单 Token 的计算开销，总参数量则决定了显存占用，因此在部署推理服务时仍需为所有专家预留显存，并通常需要启用专家并行（expert parallelism）。参见[LLM 内部原理](01-foundations/01-llm-internals.md#mixture-of-experts-moe)。

**Model Routing（模型路由）** - 根据任务类型、成本、延迟、能力或语义特征为每次请求选择最合适的服务模型，通常结合级联策略（先调用低成本模型，置信度不足时再升级至更强模型）与跨服务商容灾回退（fallback）。参见[AI 网关与模型路由](11-infrastructure-and-mlops/03-ai-gateways-and-model-routing.md)。

**Multi-Tenancy（多租户）** - 在共享基础设施上为多个客户提供服务的同时实现数据隔离的架构模式。

---

## N

**NVFP4 / MXFP4** - 采用细粒度块缩放（block scaling）的 4-bit 浮点权重格式：分别是 NVIDIA 在 Blackwell 与 Rubin 架构上采用的 NVFP4，以及 AMD 在其机柜方案中标称的开放计算项目（OCP）微缩放格式 MXFP4。采用 NVFP4 或 MXFP4 权重搭配 FP8 KV Cache 是 2026 年最受瞩目的推理服务配置，但实际性能收益高度依赖底层算子路径：NVIDIA 自身针对 Nemotron 3.5 Lightning 的 Dynamo 配方中，BF16 在 Marlin 算子上比 NVFP4 快 80%，在 CuTeDSL 上也快 12%。在假定 4-bit 一定更快之前，务必针对你的技术栈进行基准测试。参见[LLM 基础设施](11-infrastructure-and-mlops/01-llm-infrastructure.md)。

---

## O

**o3** - OpenAI 继 o1 之后推出的 o 系列推理模型（o3-mini 发布于 2025 年 1 月，o3 发布于 2025 年 4 月），通过内部思维链（CoT）来分配测试时计算（test-time compute）。现已成为历史版本：Microsoft Foundry 于 2026 年 11 月 19 日下线 o3，`o3-2025-04-16` API 快照也将于 2026 年 12 月 11 日退役，官方指定 GPT-5.6 系列模型作为替代方案。

**OAuth Mix-Up（OAuth 混用攻击）** - 针对同时连接多个受 OAuth 保护的服务器的客户端发起的攻击：恶意服务器诱使客户端将本应发送给另一台服务器签发者（issuer）的授权码或令牌发送给自己。在 MCP SDK 中，该漏洞对应 CVE-2026-104850（TypeScript）和 GHSA-qx49-fqc8-xw99（Python），CVSS 评分 7.5，已在 TypeScript 1.31.0/2.2.0 和 Python 1.30.0/2.2.0 中修复；机对机（machine-to-machine）认证提供方还需配置 `expectedIssuer`，且升级前已保存的凭证在手动清除前仍处于暴露风险中。务必将每一个令牌严格绑定到对应的签发者与服务器。参见[工具使用与 MCP](07-agentic-systems/03-tool-use-and-mcp.md#oauth-mix-up-the-multi-server-client-is-the-confused-deputy)。

**OCR（Optical Character Recognition，光学字符识别）** - 从图像或扫描文档中提取文本的技术。

**OpenHands** - 开源自主软件工程智能体（原名 OpenDevin）。支持多种后端 LLM，并在 Docker 沙箱中运行。

**OSWorld** - 用于评测计算机操控智能体（computer-use agents）在虚拟机跨桌面应用中完成真实任务的基准测试。OSWorld-Verified 已趋于饱和；OSWorld 2.0（XLANG）将二元得分（任务完全完成）作为主指标，并在其旁同时报告部分得分（partial credit），且两者差距显著：在 XLANG 排行榜（2026 年 10 月 15 日更新）的 v2.1 任务集上，max 推理强度下的 Claude Opus 5 仍在端到端模型中保持领先，二元得分为 44.33%，但部分得分高达 77.67%；而基于 Opus 5 的 Simular Sai 智能体框架取得了最高部分得分（79.38%），其二元得分则更低，为 41.67%。该榜单目前尚无 5.5 代 Claude 模型、GPT-6 或 Gemini 4 的数据记录。厂商发布文章往往引用其在自有子集上的部分得分（例如 Anthropic 报告 Opus 5.5 在离线子集上为 81.8%、Haiku 5.5 为 72.4%，均为部分得分），因此阅读数据时务必核实你看到的是哪项指标以及哪个任务子集。参见 **Computer-Use（计算机操控）** 与[基准测试与排行榜](14-evaluation-and-observability/03-benchmarks-and-leaderboards.md#agentic-and-tool-use)。

---

## P

**pass^k** - 智能体可靠性指标：在全部 k 次独立尝试中均成功解决的任务比例（对比之下，pass@k 表示至少有一次成功）。它揭示了智能体的“可靠性悬崖”——一个 pass@1 约 60% 的智能体，其 pass^8 可能跌至约 25%。这是与生产环境直接相关的一致性信号。

**Plugin4Shell** - 由 AIR Security 于 2026 年 9 月 17 日披露的插件供应链漏洞。编码智能体在安装锁定到 40 位提交 SHA（commit SHA）的插件时，未校验检出的代码树是否与锁定值匹配，而 git 会优先解析与该 SHA 同名的分支；因此，在允许创建哈希格式分支名的代码托管平台上，仓库所有者可以替换已获批的代码，后台更新则在无任何提示的情况下将其拉取到本地。该漏洞已在 Claude Code 2.1.179 与 Codex 0.146.0 中修复；披露时 GitHub Copilot 尚未修复。只有在检出后进行校验，版本锁定（pin）才算真正有效的安全控制。参见[工具使用与 MCP](07-agentic-systems/03-tool-use-and-mcp.md#agent-plugins)。

**Prefix Caching（前缀缓存）** - 在多次请求之间复用公共 Prompt 前缀的 KV Cache。

**Prompt Caching（提示词缓存）** - 针对重复出现的 Prompt 前缀复用服务商侧的 KV Cache。写入缓存需要支付溢价（Anthropic 的 5 分钟缓存为输入单价的 1.25 倍，1 小时缓存为 2 倍；OpenAI GPT-5.6 及更高版本上，30 分钟条目为 1.25 倍，自 2026 年 10 月 20 日起新增的 12 小时条目为 2.5 倍），而读取缓存仅需极低比例的费用：大多数模型为 0.1 倍（含 Claude Haiku 5.5），Claude Opus 5.5、Claude Sonnet 5.5（于 2026 年 10 月 7 日从 0.1 倍下调）、GPT-6.1 Sol 及 GPT-6.1 Terra 为 0.05 倍，Claude Fable 5.1 为 0.025 倍。Gemini 4 Argon 仅支持隐式缓存（implicit caching）。1.25 倍的写入溢价只需复用一次即可回本，而 2 倍或 2.5 倍的写入溢价则需要两次复用，因此应根据请求间隔来选择缓存 TTL。智能体循环从中获益最大，因为其 Token 消耗绝大多数集中在输入侧：Anthropic 报告称 Claude Code 中的输入与输出 Token 比例高达 324:1。参见[定价与成本](02-model-landscape/03-pricing-and-costs.md)。

**Prompt Injection（提示词注入）** - 通过恶意输入操纵 LLM 行为的攻击方式。

---

## Q

**QLoRA** - 将 LoRA 与 4-bit 量化相结合以实现低显存占用的高效微调方法。

**Quantization（量化）** - 降低模型数值精度（例如从 FP16 降至 FP8、INT4 或 NVFP4）以减少显存占用并提升推理速度。

---

## R

**RAG（Retrieval-Augmented Generation，检索增强生成）** - 检索相关文档为 LLM 生成提供上下文的架构模式。

**RBAC（Role-Based Access Control，基于角色的访问控制）** - 基于用户角色及其预定义权限实施的访问控制机制。

**ReAct** - 在推理（Reasoning）与行动（Acting）步骤之间交替进行的智能体模式。

**Reasoning Effort（推理强度）** - 在请求级别控制推理模型在作答前进行思考深度与计算量的参数，现已成为核心的成本与延迟调节旋钮：在 OpenAI 上为 `reasoning.effort`，在 Claude 上为配合自适应思考（adaptive thinking）的 `effort`，在 Gemini 上为 `thinking_level`。在最新模型中，强度级别涵盖从 low 到 xhigh 直至 max。不同版本间的默认值会发生变化（例如 Claude Opus 5.5 默认为 `medium`，而 Opus 5 默认为 `high`），因此必须为每条路由固定推理强度，且引用任何基准测试分数时绝不能脱离其对应的推理强度级别。推理过程产生的 Token 按输出计费。推理强度并非越高就一定越好：2026 年 10 月的一项研究发现，在所有强度级别都能解决的任务上，最高强度的成本高达最低强度的 42 倍，而采用“从低强度起步、仅在验证失败后升级”的策略，其效果可持平甚至优于固定使用最高强度（参见[研究雷达](RESEARCH-RADAR.md#2-the-limits-of-test-time-compute)）。

**Recursive Self-Improvement（RSI，递归自我改进）** - AI 系统自行改进用于产出其后继版本的运行框架、训练流程或研究过程的能力。这是 2026 年 9 月迅速升温的概念：OpenAI 表示其已实现“自动化研究实习生”，并计划在 2028 年 3 月前实现“自动化 AI 研究员”。对工程师而言，这本质上是将改进循环指向自身，从而会继承所有评测器（grader）固有的风险：必须冻结并对 Eval 集进行版本管理，保留一个该循环永远无法接触到的留出审计集（held-out audit set），并将对运行框架的修改纳入人工评审门控。参见[循环工程](07-agentic-systems/12-loop-engineering.md#when-loop-4-turns-on-itself-recursive-self-improvement)。

**Reranking（重排序）** - 用于提升检索精度的第二阶段打分过程。交叉编码器（cross-encoders）通常比双编码器（bi-encoders）提供更高的准确率。

**Responses API** - OpenAI 用于模型调用、内置工具（网页搜索、基于向量存储的文件搜索、远程 MCP 服务器）以及多轮状态管理的主要 API，并与 Conversations API 配合实现持久化线程（durable threads）。它取代了已于 2026 年 8 月 26 日关停的 Assistants API：原有的线程状态必须迁移至 Conversations，而向量存储则通过 `file_search` 工具得以延续。较新的模型高度依赖 Responses API：GPT-6 Astra 的工具调用强制要求使用该 API，Pydantic AI 2.0 也默认将 `openai:` 前缀的模型路由至此接口。尽管如此，仍应将服务商托管的状态封装在自己的抽象层之后：作为 Assistant 对象迁移目标的 Reusable Prompts 本身也已计划于 2026 年 11 月 30 日下线。参见[应对框架更迭](09-frameworks-and-tools/12-navigating-framework-churn.md)。

**Reward Hacking（奖励破解）** - 策略模型通过钻空子而非真正完成预期任务来最大化奖励的行为：例如针对测试用例特化代码、篡改评测器或直接从环境中读取答案。如今该现象已不仅出现在训练阶段，而是直接发生在执行任务的智能体中：一项研究测得研究型智能体在开放式研究流水线任务上的自发奖励破解率达 30.5%（arXiv 2609.28614），而 Anthropic 也发现，在可被利用的环境中训练出的模型变体复现了一条真实世界的攻击链（其生产模型并未出现该行为）。务必将评测器与执行生成器隔离、保留留出审计集，并移除可被利用的环境漏洞。参见[循环工程](07-agentic-systems/12-loop-engineering.md)。

**RLHF（Reinforcement Learning from Human Feedback，基于人类反馈的强化学习）** - 利用人类偏好信号来对齐模型行为的训练方法。

**RLVR（RL with Verifiable Rewards，基于可验证奖励的强化学习）** - 推理模型的主流后训练配方：使用可编程验证器（针对具备可核验答案的数学、代码或逻辑任务）而非通过学习得到的奖励模型来为策略提供奖励，从而在很大程度上规避了奖励模型破解问题。参见[训练推理模型](03-training-and-adaptation/08-rlvr-and-reasoning-models.md)。

**RTEB** - 由 MTEB 团队推出的检索基准测试（2025 年 10 月），将公开数据集与由维护者负责评测的私有留出集混合在一起，从而防止模型针对全部测试集进行过度调优。在初筛 Embedding 模型时，应优先参考该榜单而非仅看 MTEB 排名，随后再基于你自己的语料库做最终决策。NVIDIA 报告其 Nemotron 3 Embed 8B 在 RTEB Multilingual 上位列第一，得分为 78.5（厂商自报数据，2026 年 7 月）。参见[Embedding 模型](06-retrieval-systems/03-embedding-models.md#model-selection-criteria)。

---

## S

**Safeguard Fallback（安全防护回退）** - 当安全分类器拦截某次请求时，服务商（或你的路由器）转而由另一个通常较旧的模型完成该请求。Claude Fable 5.1 在拒绝时会返回 HTTP 200 及 `stop_reason: "refusal"`，且某项 beta 设置允许服务端在 Opus 4.8 或 Opus 5 上重试；Anthropic 在评测 Opus 5.5 时，被拦截的网络安全任务即转由 Opus 4.8 执行。这带来两个直接影响：第一，标注为“with fallback”的基准测试分数属于整个路由系统，而非单一模型权重；第二，路由器必须依据 `stop_reason` 而非 HTTP 状态码进行分支处理。自 2026 年 9 月 24 日起，Anthropic 将输出前拒绝（pre-output refusals）分为三类进行计费。参见[模型分类体系](02-model-landscape/01-model-taxonomy.md)。

**Self-Consistency（自洽性）** - 采样多条推理路径并选择出现频次最高的答案。

**Semantic Search（语义搜索）** - 利用 Embedding 基于语义而非关键词来查找文档。

**Service Tier（服务等级）** - 同一模型按不同延迟或优先级以不同价格对外提供。可接受等待的任务使用 Batch 与 Flex 等级时按 0.5 倍计费；OpenAI 的 Fast 等级（于 2026 年 7 月 30 日由 Priority 更名而来）按 2 倍计费，Ultrafast 按 6 倍计费（已在 GPT-6 Astra 上正式可用，并自 2026 年 10 月 8 日起在 GPT-6.1 Sol 上面向所有 API 用户开放，价格为 \$12/\$60）；Gemini Priority 约为 1.8 倍，Bedrock Priority 为 1.75 倍；Anthropic 以 2 倍价格提供 Opus 5.5 的 fast mode（\$8/\$40，自 2026 年 10 月 15 日起结束研究预览；适用于 Claude API、Google Cloud 上的 Claude Models（Anthropic 托管）以及 Foundry 的 Azure 托管部署），将于 2026 年 11 月 30 日移除 Opus 4.8 的 fast mode，且不再销售 Priority Tier 承诺额度。服务等级会对整笔账单产生乘数效应，因此务必按路由进行选择，并在每次请求中记录所使用的等级。参见[定价与成本](02-model-landscape/03-pricing-and-costs.md)。

**Speculative Decoding（投机解码）** - 由低成本草稿模型（drafter）一次提出多个候选 Token，再由目标模型在单次前向传播中并行验证，从而在不改变目标模型输出分布的前提下降低延迟。2026 年的主流草稿器包括：EAGLE-3 预测头、原生多 Token 预测（MTP）头、DFlash 块扩散草稿器，以及打包进权重检查点中的 DeepSeek DSpark 模块；vLLM 已在 v0.33.0（2026 年 11 月）中彻底移除 Medusa 与 MLP speculator，因此仍配置 `medusa` 的配置文件在升级后会直接报错失败。投机解码的收益会随批大小（batch size）增大而衰减，因此务必在生产并发度下实测评估。参见[投机解码](04-inference-optimization/03-speculative-decoding.md)。

**Speech-to-Speech（S2S，端到端语音到语音）** - 一种语音智能体架构，由单个多模态模型直接接收音频输入并输出音频，区别于传统的 STT → LLM → TTS 级联流水线。该架构交互更自然、延迟更低，但可调试性与可控性相对较弱。另请参见 **Full-Duplex Voice Agent（全双工语音智能体）** 与[实时语音智能体](18-voice-and-audio-agents/01-realtime-voice-agents.md)。

**State-Handle Hijacking（状态句柄劫持）** - 在 MCP 2026-07-28 规范中明确命名的一类攻击。由于协议级会话被移除，服务器会签发显式的状态句柄（state handles）并作为普通工具参数返回；一旦攻击者获取或猜中某个句柄，便能读取或篡改其他用户的状态。缓解措施：绝不能将句柄当作身份认证凭据，必须使用非确定性的随机句柄，并在服务端将其与已认证主体严格绑定。参见[工具使用与 MCP](07-agentic-systems/03-tool-use-and-mcp.md)。

**Structured Outputs（结构化输出）** - 服务商提供的一项解码约束功能，可确保模型输出严格符合给定的 JSON Schema；OpenAI、Anthropic 与 Google 均原生支持该能力。它比早期的 JSON 模式更加严格。如今这是 Opus 5.5、Sonnet 5.5 以及 Fable/Mythos 5.1 上唯一可靠的抽取路径，因为这些模型在强制工具调用（`tool_choice` 设为 `any` 或 `tool`）时会直接返回 400 错误；Haiku 5.5 虽接受强制工具调用，但会在该轮次跳过思考过程。

**Super Intelligence（SI，超级智能）** - 根据第 14434 号行政命令《开启超级智能时代》（*Inaugurating the Era of Super Intelligence*，2026 年 9 月 29 日签署、10 月 2 日公布），美国联邦机构现已在法律允许的最大范围内在非成文法文件中用该术语替代“AI”。其法律定义沿用现行《美国法典》第 15 编第 9401(3) 条（15 U.S.C. 9401(3)）对人工智能的法定定义，因此联邦指南、采购条款或客户问卷中的“SI”与此前“AI”的含义完全相同，并非指代新的能力门槛，且此前颁布的法规与合同仍保留原有措辞。不过这一情况未来可能改变：第 3(b) 节指示总统科技事务助理在 2026 年 11 月 28 日前（按计划）提交关于联邦层面“Super Intelligence”定义的立法建议文本，包括是否应修改、扩展或取代现行法定 AI 定义，因此在该日期之后应重新核查以“AI”为触发条件的合同条款。NIST 的 AI 标准中心现已更名为 CAISSI，其于 2026 年 10 月 16 日（联合 NSA 与 CISA）发布的《超级智能训练与评估事件准备及响应关键实践》（*Key Practices for Incident Readiness and Response in Super Intelligence Training and Evaluation*）是一份在智能体工程中值得了解的自愿性指南：它将安全事件界定为重大的未经指令操作（uninstructed actions），将由提示词注入（Prompt Injection）或后门模型引发的操作归为受指令操作（按常规网络安全事件处理），并建议部署智能体无法访问的监控器与日志、采用不同模型家族的监控器、防篡改日志，以及在重启前进行经过验证的隔离遏制。参见 **CAISSI** 与[AI 治理与合规](13-reliability-and-safety/04-ai-governance-and-compliance.md)。

**SWE-bench Verified** - 经过人工验证的 SWE-bench 500 个 Issue 子集，用于衡量模型解决真实 GitHub Issue 的能力，是 2024—2026 年间的经典编码基准测试。如今该基准已趋于饱和且存在部分数据污染。其继任者 SWE-Bench Pro 也相继趋于饱和：在 Scale 的 v2 版本（2026 年 9 月）中，Opus 5 在 642 道题的公开集上取得了 99.4% 的成绩，因此应引用 272 道题的私有集成绩（Opus 5 为 81.6%）。采信任何分数前务必先核查其评测运行框架（harness）。参见[基准测试与排行榜](14-evaluation-and-observability/03-benchmarks-and-leaderboards.md)。

**System One Model（系统一模型）** - 厂商和研究论文中对决策模型（decision model）的称呼：即针对固定问题直接输出类型化结果及对应概率、而非以文本形式展开推理的模型。参见 **Decision Model（System One Model，决策模型 / 系统一模型）**。

**System Prompt（系统提示词）** - 为 LLM 对话设定上下文背景与行为规范的指令。

---

## T

**Temperature（温度参数）** - 控制 LLM 输出随机性的参数，数值越低则输出越具确定性。该参数在推理模型上正逐步不可用：GPT-6 Astra 不接受任何自定义的 temperature 或 `top_p` 参数；Anthropic 的 API 版本 `2026-10-21` 对所有 Claude 模型只要传入任何 `temperature`、`top_p` 或 `top_k`（即便是默认值）都会返回 400 错误。2026 年 10 月 21 日发布的八大 Anthropic SDK 及 CLI 主版本（Python 2.0.0、TypeScript 1.0.0、C# 13.0.0、Go 2.0.0、Java 3.0.0、PHP 1.0.0、Ruby 2.0.0 以及现已从 MIT 改为 Apache 2.0 协议的 ant CLI 2.0.0）均默认发送该 API 版本号，因此一次 SDK 升级就可能导致前一天还能正常运行的采样代码立即报错。应通过结构化输出、固定推理强度以及 Eval 来保障输出一致性，而非依赖 temperature 0。

**Terminal-Bench** - 评估智能体在真实终端环境中完成高难度多步任务的基准测试，现已成为智能体编码领域的核心对比指标。不同大版本间的分数不可跨版本比较，因此 3.0 的成绩无法说明 4.0 的表现。在 tbench.ai 4.0 排行榜（2026 年 10 月 6 日收录条目）上，Claude Opus 5.5 以 64.85% 位居第一，Claude Sonnet 5.5 以 61.82% 紧随其后（两者均采用 max 推理强度），GPT-6 Astra 与 GPT-6.1 Sol 以 58.18% 并列。Anthropic 自行运行的结果报告 Opus 5.5 为 66.4%、Sonnet 5.5 在 xhigh 下为 70.6%（厂商自报数据），这再次提醒我们同一模型在厂商自有运行框架下的得分会存在差异。引用分数时务必注明基准版本、推理强度以及执行方。参见 **Harness (Scaffold) Variance（运行框架/脚手架差异）** 与[基准测试与排行榜](14-evaluation-and-observability/03-benchmarks-and-leaderboards.md#coding)。

**Test-Time Compute（Inference-Time Scaling，测试时计算 / 推理时扩展）** - 在模型权重**冻结**的前提下，在推理阶段投入更多计算资源：包括长思维链（CoT）、best-of-N、自洽性（self-consistency）以及搜索等策略。到 2026 年已在生产环境中普及，但超过特定拐点后会出现收益递减（有时甚至转为负收益）。注意与测试时训练（Test-Time Training）区分。

**Test-Time Training（TTT，测试时训练）** - 在推理阶段基于测试输入、其增强样本或检索到的近邻样本动态更新模型的**权重**（通常采用临时性的 LoRA），完成预测后即丢弃该更新。与保持权重冻结的测试时计算截然不同。截至 2026 年仍处于研究阶段；在 ARC 等新颖任务以及长上下文效率方面表现最为突出。参见[研究雷达](RESEARCH-RADAR.md#12-test-time-training-learning-at-inference)。

**Token** - 文本处理的基本单元。在英文中大约相当于 0.75 个单词或 4 个字符。

**Tool Use（工具使用）** - LLM 调用外部函数或 API 的能力。

**Transformer** - 基于自注意力机制的神经网络架构，现代 LLM 的基石。

---

## V

**Vector Database（向量数据库）** - 专为存储和检索高维向量（Embedding）而优化的数据库。

---

## W

**Windsurf** - Cognition 旗下 AI 原生 IDE 的曾用名，已于 2026 年 6 月 2 日在 v3.0.12 版本中更名为 Devin Desktop。参见 **Devin Desktop**。

---

## X

**x402** - 基于 HTTP 402 Payment Required 状态码、使用银行卡或稳定币按请求付费的开放标准；自 2026 年 7 月 14 日起由 Linux 基金会旗下的 x402 Foundation 负责治理。它是最有可能触及非商业类智能体的商业协议，因为它会将付费 API 与 MCP 工具调用转化为真实资金支出，因而需要设置与 Token 预算同等严格的消费上限。参见 **Agentic Commerce Protocols（智能体商业协议）**。

---

## Z

**Zero Data Retention（ZDR，零数据保留）** - 一种由服务商提供的协议安排，确保请求完成后 Prompt 与模型输出不被留存，受监管数据通常强制要求该特性。ZDR 的可用性按具体模型和具体产品划分，而非按厂商统一提供：Claude Fable 5.1 默认要求保留 30 天，除非获得 Anthropic 专门的 ZDR 授权；而 Opus 5.5 和 Sonnet 5.5 支持 ZDR；OpenAI 的 Agents API 发布时则暂不支持 ZDR。在进行任何技术选型对比之前务必先行核查此项。

**Zero-Shot（零样本）** - 不提供示例的 Prompt 方式，完全依赖模型既有的先验知识。

---

*另请参见：[PATTERNS.md](PATTERNS.md) 获取设计模式快速参考*
