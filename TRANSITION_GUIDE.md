# 🔄 向 AI 工程岗位转型指南

> 一份面向工程师、产品经理（PM）、测试工程师（QA）与技术管理者向 AI 核心岗位转型的具体、分角色实战指南。
> **不讲空泛建议。每条路径都精准对应真实技能、本仓库具体章节与实战课程。**

---

## 本指南适用人群

如果你目前是一名软件工程师、QA、PM、工程经理（EM）或数据工程师，并希望转型进入 AI 相关岗位，本指南会将你的**现有技能**映射到具体的 AI 岗位，明确指出**需要补齐哪些能力缺口**，并为你指明本仓库及课程中对应的学习内容。

---

## AI 岗位全景图

在选择转型路径之前，先了解目标岗位的实际分工：

```
┌──────────────────────────────────────────────────────────────────────┐
│                         AI 岗位全景图                                │
│                                                                      │
│  ┌───────────────────────────┐    ┌──────────────────────────────┐   │
│  │        应用层             │    │         基础设施层           │   │
│  │                           │    │                              │   │
│  │  LLM 应用工程师           │    │  MLOps / AI 基础设施工程师   │   │
│  │  AI 产品工程师            │    │  AI 平台工程师               │   │
│  │  智能体系统工程师         │    │  AI 可靠性工程师             │   │
│  └───────────────────────────┘    └──────────────────────────────┘   │
│                                                                      │
│  ┌───────────────────────────┐    ┌──────────────────────────────┐   │
│  │        质量保障层         │    │         技术管理层           │   │
│  │                           │    │                              │   │
│  │  AI 评测（Eval）工程师    │    │  AI 产品经理                 │   │
│  │  AI 质量工程师            │    │  AI 工程经理                 │   │
│  │  红队分析专家             │    │  AI 项目经理                 │   │
│  └───────────────────────────┘    └──────────────────────────────┘   │
│                                                                      │
│  ┌───────────────────────────┐    ┌──────────────────────────────┐   │
│  │        研究层             │    │         专项领域层           │   │
│  │                           │    │                              │   │
│  │  应用 AI 科学家           │    │  智能体编码（Agentic Coding）专家 │
│  │  微调（Fine-tuning）工程师│    │  RAG 架构师                  │   │
│  │  对齐（Alignment）研究员  │    │  AI 安全工程师               │   │
│  └───────────────────────────┘    └──────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 按当前岗位划分的转型路径

---

### 1. 🖥️ 后端工程师 → AI 工程

**为什么后端工程师是最好的起点：** 你已经熟悉 API、延迟优化、数据库、分布式系统以及生产环境可靠性。AI 应用同样需要所有这些能力。你的差距主要在于领域知识，而不是工程基本功。

#### 目标岗位

```
后端工程师
      │
      ├──► LLM 应用工程师             （最常见的转型方向，3–6 个月）
      ├──► 智能体系统工程师           （3–9 个月）
      ├──► AI 基础设施 / MLOps 工程师 （6–12 个月，需补充 GPU/模型服务知识）
      └──► RAG 架构师                 （4–8 个月）
```

#### 技能差距分析

| 你已具备的能力 | 需要补齐的差距 | 优先级 |
|-----------------|--------------|----------|
| REST API 设计 | LLM API 集成模式 | 🔴 高 |
| 数据库设计 | 向量数据库（Qdrant、Pinecone、Weaviate） | 🔴 高 |
| 异步 / 流式处理 | 流式 LLM 响应、Token 流式输出 | 🔴 高 |
| 鉴权与多租户 | 多租户 RAG 隔离（Multi-Tenant RAG Isolation） | 🔴 高 |
| 缓存（Redis、CDN） | Prompt 缓存（Prompt Caching）、语义缓存 | 🟡 中 |
| 监控（Prometheus） | LLM 可观测性（链路追踪 Traces、Eval 评测） | 🟡 中 |
| CI/CD | LLMOps 流水线、模型版本管理 | 🟡 中 |
| 无 | Embedding 模型与向量数学基础 | 🟡 中 |
| 无 | 提示词工程（Prompt Engineering）基础 | 🟡 中 |
| 无 | RAG 流水线架构 | 🟡 中 |
| 无 | 智能体框架（LangGraph、CrewAI） | 🟢 较低 |
| 无 | 微调（Fine-tuning）概念（LoRA、RLHF） | 🟢 较低 |

#### 你的 90 天行动计划

**第 1 个月：LLM 集成**
- 学习 OpenAI / Anthropic API（流式输出、函数调用 Function Calling、结构化输出 Structured Output）。在 OpenAI 上请使用 Responses API：Assistants API 已于 2026 年 8 月 26 日下线，因此请跳过基于它的教程
- 构建一个简单的 RAG 系统：PDF 摄取 → Qdrant → LLM 生成响应
- 阅读本仓库：[01-foundations](01-foundations/)、[02-model-landscape](02-model-landscape/)、[05-prompting-and-context](05-prompting-and-context/)
- 课程：*ChatGPT Prompt Engineering for Developers*（DeepLearning.AI，免费）

**第 2 个月：生产级模式**
- 为你的 RAG 系统添加多租户隔离（Multi-Tenant Isolation）
- 接入 LangSmith 或 Langfuse 进行链路追踪（Tracing）
- 实现 Prompt 缓存以降低成本
- 阅读本仓库：[06-retrieval-systems](06-retrieval-systems/)、[12-security-and-access](12-security-and-access/)、[08-memory-and-state](08-memory-and-state/)
- 课程：*Building and Evaluating Advanced RAG*（DeepLearning.AI，免费）

**第 3 个月：智能体系统**
- 构建一个带工具的 LangGraph 智能体（网页搜索、代码执行）
- 使用 RAGAS 或 Phoenix 添加评测流水线
- 部署并配置完善的成本控制与限流策略
- 阅读本仓库：[07-agentic-systems](07-agentic-systems/)、[09-frameworks-and-tools](09-frameworks-and-tools/)、[14-evaluation-and-observability](14-evaluation-and-observability/)
- 课程：*AI Agents in LangGraph*（DeepLearning.AI，免费）

#### 作品集项目建议
- 带访问控制的多租户文档问答服务
- 能够自动发表 GitHub PR 评审意见的智能体代码审查器
- 带评测流水线的 RAG 驱动内部知识库

---

### 2. 🎨 前端工程师 → AI 产品工程

**为什么这条转型路径可行：** 前端工程师懂用户体验（UX）、实时 UI 更新以及用户行为。AI 产品的成败很大程度上取决于 UX：流式响应、渐进式渲染、加载状态以及反馈收集。你的技能比你想象的更有价值。

#### 目标岗位

```
前端工程师
      │
      ├──► AI 产品工程师               （3–6 个月，市场需求最高）
      ├──► AI UX 工程师                （3–6 个月，侧重用户体验）
      └──► 全栈 LLM 工程师             （6–9 个月，补充后端 LLM 技能）
```

#### 技能差距分析

| 你已具备的能力 | 需要补齐的差距 | 优先级 |
|-----------------|--------------|----------|
| 流式 UI（SSE、WebSocket） | LLM Token 流式传输集成 | 🔴 高 |
| 状态管理 | 对话状态、会话记忆（Session Memory） | 🔴 高 |
| 用户反馈交互模式 | AI 反馈收集（点赞/点踩、评分） | 🔴 高 |
| 表单校验 | Prompt 输入校验与清洗 | 🟡 中 |
| 异步错误处理 | LLM 超时、降级（Fallback）与重试模式 | 🟡 中 |
| A/B 测试 | LLM A/B 测试与变体追踪 | 🟡 中 |
| 无 | 基础提示词工程 | 🟡 中 |
| 无 | LLM API 集成（至少掌握一家模型提供商） | 🟡 中 |
| 无 | 理解上下文窗口（Context Window） | 🟡 中 |
| 无 | 基础 RAG 概念（它是什么以及为什么需要它） | 🟢 较低 |

#### 你的 90 天行动计划

**第 1 个月：将 LLM 集成进 UI**
- 构建一个流式聊天界面（Next.js + Vercel AI SDK）
- 实现完善的加载状态、逐 Token 渲染和错误边界（Error Boundaries）
- 添加反馈组件（点赞/点踩、重新生成按钮）
- 课程：*ChatGPT Prompt Engineering for Developers*（DeepLearning.AI，免费）

**第 2 个月：面向 AI 的 UX 模式**
- 结合会话状态实现对话记忆
- 为 RAG 响应添加引用来源渲染（Citation Rendering）
- 为团队构建一个 Prompt 试验场（Playground）UI
- 阅读本仓库：[08-memory-and-state](08-memory-and-state/)、[05-prompting-and-context](05-prompting-and-context/)

**第 3 个月：Eval 集成**
- 在 UI 中埋点以收集用户反馈信号
- 将反馈数据关联到 Langfuse 或 LangSmith 项目
- 在两个 Prompt 变体之间运行一次基础的 A/B 测试
- 阅读本仓库：[14-evaluation-and-observability](14-evaluation-and-observability/)
- 课程：*Evaluating and Debugging Generative AI*（DeepLearning.AI + W&B，免费）

#### 作品集项目建议
- 支持 AI 建议与行内引用的流式文档编辑器
- 具有持久化上下文的多步骤 AI 表单向导
- 展示按功能维度划分的质量指标的 AI 反馈仪表盘

---

### 3. 🧪 QA 工程师 → AI 评测（Eval）工程师

**为什么 QA 是最被低估的转型路径：** AI 评测本质上是一种新型的 QA。人工测试用例设计、边界场景思维、防止回归（Regression）：这些正是 AI 系统所需要的。只是工具链不同，且需要转变面对非确定性输出时的思维方式。

#### 目标岗位

```
QA 工程师
      │
      ├──► AI 评测（Eval）工程师       （3–6 个月，最契合，转型最快）
      ├──► AI 质量工程师               （3–6 个月）
      └──► 红队分析专家                （6–9 个月，侧重安全方向）
```

#### 技能差距分析

| 你已具备的能力 | 需要补齐的差距 | 优先级 |
|-----------------|--------------|----------|
| 测试用例设计 | 评测数据集构建（维度采样 Dimensional Sampling） | 🔴 高 |
| 回归测试思维 | 将 Eval 测试集作为 CI 质量门禁 | 🔴 高 |
| Bug 报告 | 错误分析方法论（开放式/轴心式编码 Open/Axial Coding） | 🔴 高 |
| 测试自动化 | `LLM-as-a-Judge` 评测器自动化 | 🔴 高 |
| 非功能性测试 | 幻觉（Hallucination）、偏见、毒性内容检测 | 🟡 中 |
| 用户验收测试（UAT） | 人工标注工作流 | 🟡 中 |
| 无 | 链路追踪与可观测性配置 | 🟡 中 |
| 无 | RAGAS 指标（忠实度 Faithfulness、相关性 Relevance、召回率 Recall） | 🟡 中 |
| 无 | 基础提示词工程 | 🟢 较低 |
| 无 | 用于 Eval 流水线的 Python 脚本编写 | 🟢 较低 |

#### 你的 90 天行动计划

**第 1 个月：错误分析基础**
- 在任意 LLM 应用（你自己的或开源项目）上部署 Langfuse 或 Phoenix 链路追踪
- 进行 3 轮人工错误分析（Error Analysis）：审阅 50 条 Trace，记录笔记并归类
- 阅读本仓库的评测配套指南：
  - [AI 评测：全面学习指南](ai_evals_comprehensive_study_guide.md)
  - [AI 评测：LangWatch + Langfuse 指南](ai_evals_complete_guide_langwatch_langfuse.md)
- 必读课程章节：*Error Analysis: The Secret Sauce*（位于上述评测指南第 3 章）

**第 2 个月：构建评测器**
- 编写 3 个基于代码的评测器（JSON Schema 检查、格式校验器、基于正则表达式的校验）
- 编写 1 个带 Train/Dev/Test 校准的 `LLM-as-a-Judge` 评测器
- 引入 `judgy` 进行统计偏差校正
- 阅读本仓库：[14-evaluation-and-observability](14-evaluation-and-observability/)
- 课程：*Quality and Safety for LLM Applications*（DeepLearning.AI + WhyLabs，免费）

**第 3 个月：CI/CD 集成**
- 将评测器接入 GitHub Actions 工作流，使每次 PR 都会运行 Eval
- 定义质量门禁（忠实度 > 0.85，格式通过率 > 0.99）
- 创建每周 Eval 报告仪表盘
- 课程：*AI Evals For Engineers & PMs*（Maven，Hamel + Shreya 主讲；付费课程，但对职业转型非常值得）

#### 作品集项目建议
- 针对某开源公开 LLM 应用的开源评测套件
- 博客文章：“我如何应用 QA 方法论捕获 LLM 故障”
- 基于 LangSmith + GitHub Actions 的评测流水线模板仓库

---

### 4. 📋 产品经理（PM） → AI 产品经理

**为什么 PM 具备独特优势：** AI 产品失败往往不是因为模型不好，而是因为产品决策错误（选错了问题、定错了评测标准、设错了成功指标）。理解 AI 失效模式的产品经理极为稀缺且极具价值。

#### 目标岗位

```
产品经理（PM）
      │
      ├──► AI 产品经理                 （3–6 个月，直接对口转型）
      ├──► AI 项目经理                 （3–6 个月，侧重跨团队协调）
      └──► AI 产品负责人（Head of AI Product） （9–18 个月，管理晋升路径）
```

#### 技能差距分析

| 你已具备的能力 | 需要补齐的差距 | 优先级 |
|-----------------|--------------|----------|
| 用户研究 | 将错误分析作为“用户之声（Voice-of-Customer）” | 🔴 高 |
| 成功指标定义 | AI 专属指标（忠实度、任务完成率） | 🔴 高 |
| 路线图优先级排序 | 基于 Eval 数据的失效模式优先级排序 | 🔴 高 |
| A/B 测试 | LLM A/B 测试设计（Prompt 变体、不同模型） | 🔴 高 |
| 干系人沟通 | 向合作方解释 AI 的能力边界与局限性 | 🟡 中 |
| PRD 撰写 | AI 系统能力文档与约束条件文档 | 🟡 中 |
| 无 | 从高层理解 LLM 的工作原理（无需写代码） | 🟡 中 |
| 无 | RAG 流水线概念 | 🟡 中 |
| 无 | 链路追踪 / 可观测性工具（Langfuse UI） | 🟡 中 |
| 无 | 提示词工程基础 | 🟢 较低 |

#### 你的 90 天行动计划

**第 1 个月：建立技术词汇表**
- 阅读本仓库的基础篇，**不要跳去直接看代码**：
  - [01-foundations](01-foundations/)：从概念上理解 Transformer
  - [02-model-landscape](02-model-landscape/)：了解市面上有哪些模型以及它们的成本
  - [GLOSSARY.md](GLOSSARY.md)：掌握核心专业术语
- 课程：*AI for Everyone*（Coursera，吴恩达 Andrew Ng，免费），专为非技术角色设计

**第 2 个月：主导错误分析**
- 让你的工程团队部署 Langfuse 或 LangSmith
- 亲自审阅产品中的 100+ 条 Trace；做好笔记并总结规律
- 组织一次团队错误分析会议，主导失效模式的分类工作
- 阅读本仓库：[14-evaluation-and-observability](14-evaluation-and-observability/)
- 阅读：[AI 评测全面学习指南](ai_evals_comprehensive_study_guide.md) 中的第 3 章（Error Analysis）

**第 3 个月：制定你的 Eval 策略**
- 为你的产品撰写一份“AI 质量规格说明书（AI Quality Spec）”：明确定义每个功能“做好了是什么样”
- 与工程师协作，围绕这些标准部署 Eval 埋点
- 为下个季度设定包含 AI 质量门禁在内的成功指标（而不仅仅是用户增长）
- 课程：*AI Evals For Engineers & PMs*（Maven，Hamel + Shreya 主讲；专门面向 PM 设计）

#### 让你作为 AI PM 脱颖而出的能力
- 你亲自审阅过 Trace（绝大多数 PM 会把这件事外包或转交给别人）
- 你可以定量地定义失效模式，而不仅仅是定性描述
- 你能够清晰沟通质量提升的成本权衡（修改 Prompt vs. 升级模型 vs. 模型微调）
- 你理解 RAG、微调和提示词工程之间的区别，以及各自何时适用

---

### 5. 👨‍💼 工程经理（EM） → AI 工程经理

**EM 的转型本质上是领导力的演进：** AI 领域的专业技术素养是必要条件，但还不够。核心转变在于如何管理非确定性系统、带领团队在缺乏标准答案（Ground Truth）的情况下评估质量，以及应对每 3–6 个月就剧变一次的技术生态。

#### 目标岗位

```
工程经理（EM）
      │
      ├──► AI 工程经理                 （6–12 个月）
      ├──► AI 工程总监                 （12–24 个月）
      └──► AI 副总裁 / AI 负责人       （18–36 个月）
```

#### 成为 AI EM 后发生的变化

| 传统 EM 职责 | AI EM 新增职责 |
|----------------|-----------------|
| 迭代规划（Sprint Planning） | 以 Eval 为驱动的迭代周期 |
| PR 评审标准 | 将 Eval 测试集作为新的“测试通过（tests pass）”门槛 |
| 招聘后端/前端工程师 | 招聘具备 LLM、向量检索与 Eval 专业背景的人才 |
| 服务宕机故障响应 | 模型质量回归的故障响应 |
| 带功能开关（Feature Flags）的路线图 | 考量模型升级风险的路线图 |
| 基于交付成果的绩效评估 | 纳入 AI 质量归属权（Ownership）的绩效评估 |

#### 你的 90 天行动计划

**第 1 个月：技术深度**
- 通读 [09-frameworks-and-tools](09-frameworks-and-tools/) 的全部内容，了解当前工具链格局
- 阅读 [09-claude-code.md](09-frameworks-and-tools/09-claude-code.md) 和 [10-opencoderguide.md](09-frameworks-and-tools/10-opencoderguide.md)；你管理的团队将会用到这些工具
- 理解成本结构：阅读 [02-model-landscape/03-pricing-and-costs.md](02-model-landscape/03-pricing-and-costs.md)
- 课程：*Generative AI with LLMs*（Coursera，DeepLearning.AI），为你提供足够的技术深度以主导技术讨论

**第 2 个月：流程与团队建设**
- 重新定义团队的“完成（Done）”标准，将 Eval 门禁纳入其中
- 建立 Eval 文化：每周进行 Trace 评审，在复盘会（Retro）中讨论质量指标
- 制定团队的 AI 故障应急手册（Runbook）：当幻觉率飙升时该如何处置？
- 阅读本仓库：[13-reliability-and-safety](13-reliability-and-safety/)、[14-evaluation-and-observability](14-evaluation-and-observability/)

**第 3 个月：战略与招聘**
- 为团队制定 AI 技能矩阵：谁具备什么能力，还缺少什么能力
- 构建 AI 工程师面试评分标准（以 [00-interview-prep](00-interview-prep/) 作为参考题库）
- 为下个季度设定团队级的 AI 质量 OKR
- 课程：*CS294 LLM Agents*（UC Berkeley，免费），为你提供开展战略层面讨论的技术深度

---

### 6. 🛠️ DevOps / 平台工程师 → MLOps / AI 基础设施工程师

**为什么平台工程师能在此大展身手：** Kubernetes、CI/CD、可观测性、成本管理、SLA——这些你都已经做过了。AI 领域的增量技能在于 GPU 调度、模型服务（Model Serving）以及 LLMOps 流水线。

#### 目标岗位

```
DevOps / 平台工程师
      │
      ├──► MLOps 工程师                （3–6 个月）
      ├──► AI 基础设施工程师           （6–9 个月）
      └──► AI 平台工程师               （9–12 个月）
```

#### 技能差距分析

| 你已具备的能力 | 需要补齐的差距 | 优先级 |
|-----------------|--------------|----------|
| 容器编排（K8s） | GPU 节点池、NVIDIA 设备插件（Device Plugins） | 🔴 高 |
| CI/CD 流水线 | LLMOps 流水线（模型评测、部署门禁） | 🔴 高 |
| 可观测性技术栈 | LLM 专属指标（Token 吞吐量、首字时间 TTFT） | 🔴 高 |
| 成本管理 | GPU 成本优化、使用抢占式实例（Spot Instances）进行训练 | 🔴 高 |
| 密钥管理 | 多 LLM 提供商的 API Key 轮换 | 🟡 中 |
| 无 | 使用 vLLM / SGLang 进行自托管模型服务（Hugging Face TGI 已处于维护模式） | 🟡 中 |
| 无 | 模型版本控制与模型注册表（Registry） | 🟡 中 |
| 无 | 量化（Quantization）基础（GPTQ、AWQ、GGUF、FP8、NVFP4） | 🟡 中 |
| 无 | 基础提示词工程，以便理解你所部署的服务对象 | 🟢 较低 |

#### 你的 90 天行动计划

**第 1 个月：LLM 模型服务**
- 部署 vLLM 0.32.0 或更高版本（这是自 2026 年 10 月 18 日起的安全基线：0.30.0 修复了来自 8 月和 9 月的 20 多个安全公告，其中包括一个模型加载时的远程代码执行漏洞，而 0.32.0 修复了影响它的两个 10 月份 CVE；注意 0.32.0 要求 Python 3.11 且默认不再允许所有 CORS 来源；如果宿主机需要加载第三方模型仓库，请使用 v0.33.0（2026 年 11 月 2 日发布），它修复了 GHSA-qrj2-j723-m6w8，但仅提供 CUDA 13.0 构建版本，需要 NVIDIA 驱动 580 或更高版本，并且默认开启了 `/v1/decisions` 端点），用于部署如 IBM Granite 4.2 8B 这样的小型 Apache-2.0 开源模型。选型前务必阅读模型卡（Model Card）的推理引擎版本约束：IBM 的 Granite Switch 4.1（2026 年 10 月）将其可选的 vLLM 后端版本锁定在 `>= 0.26.0, < 0.31.0`，低于上述安全基线——这正是 CI 检查应当捕获的依赖冲突
- 添加 Prometheus 指标：tokens/sec、延迟 P50/P95/P99、队列深度
- 基于请求队列配置自动扩缩容（Auto-scaling）
- 阅读本仓库：[04-inference-optimization](04-inference-optimization/)、[11-infrastructure-and-mlops](11-infrastructure-and-mlops/)
- 课程：*Efficiently Serving LLMs*（DeepLearning.AI + Predibase，免费）

**第 2 个月：LLMOps 流水线**
- 部署 LangSmith 或 Langfuse 进行链路追踪数据收集
- 构建 CI/CD 质量门禁：模型部署前自动运行 Eval 测试集
- 实现 Prompt 版本控制（Langfuse Prompt Registry 或 DSPy）
- 阅读本仓库：[14-evaluation-and-observability](14-evaluation-and-observability/)

**第 3 个月：规模化与成本控制**
- 在目标请求量下对比自托管与商业 API 的成本（参考仓库中的定价指南）
- 按模型、按团队、按功能维度建立成本仪表盘
- 实现优雅的多提供商故障转移（Failover）
- 课程：*Machine Learning in Production*（Coursera，DeepLearning.AI）

---

### 7. 📊 数据工程师 → AI 数据 / 特征工程师

**为什么数据工程师不可或缺：** 训练数据是 AI 系统的竞争护城河。数据流水线、数据质量以及数据新鲜度对模型表现的影响甚至超过模型架构本身。你的现有技能可以立即派上用场。

#### 目标岗位

```
数据工程师
      │
      ├──► AI 数据工程师               （2–4 个月，转型最快）
      ├──► Embedding 流水线工程师      （3–6 个月）
      └──► 微调数据专家                （4–8 个月）
```

#### 技能差距分析

| 你已具备的能力 | 需要补齐的差距 | 优先级 |
|-----------------|--------------|----------|
| ETL 流水线 | 面向 RAG 的文档摄取流水线 | 🔴 高 |
| 数据质量校验 | Eval 数据集质量验证 | 🔴 高 |
| Schema 设计 | 向量数据库的元数据 Schema 设计 | 🔴 高 |
| 流式数据流水线 | 实时 Embedding 与索引更新 | 🟡 中 |
| 无 | Embedding 模型选型与批处理 | 🟡 中 |
| 无 | 向量数据库操作（Upsert、过滤、ANN 近似最近邻检索） | 🟡 中 |
| 无 | 面向不同文档类型的分块（Chunking）策略 | 🟡 中 |
| 无 | 面向微调的数据标注流水线设计 | 🟢 较低 |
| 无 | RLHF 偏好数据格式 | 🟢 较低 |

#### 你的 90 天行动计划

**第 1 个月：RAG 数据流水线**
- 构建一条文档摄取流水线：PDF/HTML/DOCX → 分块 → Embedding → Qdrant
- 添加数据质量门禁：最小分块大小校验、去重、语种检测
- 实现增量同步：仅对发生变更的文档重新计算 Embedding
- 阅读本仓库：[06-retrieval-systems/02-chunking-strategies.md](06-retrieval-systems/02-chunking-strategies.md)、[10-document-processing](10-document-processing/)

**第 2 个月：Eval 数据集工程**
- 使用维度采样（Dimensional Sampling）构建测试数据集（参见评测指南）
- 使用 Label Studio 或 Argilla 搭建人工标注流水线
- 追踪标注员间一致性（Inter-annotator Agreement）；剔除低质量标注
- 阅读：[AI 评测全面学习指南](ai_evals_comprehensive_study_guide.md) 第 12 章（人工标注 Human Annotation）
- 课程：*Finetuning Large Language Models*（DeepLearning.AI，免费）

**第 3 个月：高阶数据工程**
- 构建一条将生产环境 Trace 转化为微调样本的流水线
- 实现嵌入漂移检测（Embedding Drift Detection）：当文档分布发生变化时触发告警
- 在你的领域数据上对 3 个 Embedding 模型进行基准测试
- 阅读本仓库：[03-training-and-adaptation](03-training-and-adaptation/)

---

## 📊 岗位转型对比总览

```
当前角色        转入首岗耗时     平均薪资        最契合的岗位方向
                                （美国，2026）
──────────────────────────────────────────────────────────────────
后端工程师      3–6 个月        $170–220K       LLM 应用 / 智能体工程
前端工程师      3–6 个月        $150–190K       AI 产品 / UX 工程
QA 工程师       3–6 个月        $140–180K       AI 评测 / 质量工程
产品经理（PM）  3–6 个月        $160–200K       AI 产品管理
DevOps 工程师   3–6 个月        $170–220K       MLOps / AI 平台
数据工程师      2–4 个月        $165–210K       RAG 数据、微调数据
工程经理（EM）  6–12 个月       $200–280K       AI 工程经理
```

*薪资为基于 Levels.fyi 与 LinkedIn 2026 年 5 月数据的美国市场估算。具体范围因公司、地区和资历水平会有显著差异。作为更近期的参考锚点，2026 年 10 月 2 日 Levels.fyi 上用户自报的美国 AI 工程师（AI Engineer）薪资中位数为 $160K。*

---

## 🗺️ 本仓库章节与学习目标映射表

当你准备好深入学习时，请使用下表定位对应章节：

| 主题 | 仓库章节 | 为什么重要 |
|-------|-------------|-----|
| LLM 工作原理 | [01-foundations](01-foundations/) | 其余一切知识的基础 |
| 如何选择模型 | [02-model-landscape](02-model-landscape/) | 模型选型是日常高频决策 |
| 模型微调 | [03-training-and-adaptation](03-training-and-adaptation/) | 微调数据专家路径必读 |
| GPU 推理服务 / vLLM | [04-inference-optimization](04-inference-optimization/) | MLOps / 平台路径必读 |
| 提示词工程 | [05-prompting-and-context](05-prompting-and-context/) | 所有人的必修课 |
| RAG 流水线 | [06-retrieval-systems](06-retrieval-systems/) | 后端 / 数据工程师路径 |
| 智能体系统 | [07-agentic-systems](07-agentic-systems/) | 后端 / 资深 AI 工程师路径 |
| 记忆与状态管理 | [08-memory-and-state](08-memory-and-state/) | 所有构建智能体的工程师 |
| LangGraph、CrewAI、Claude Code | [09-frameworks-and-tools](09-frameworks-and-tools/) | 实战工具选型指南 |
| 文档解析 | [10-document-processing](10-document-processing/) | 数据工程 / RAG 路径 |
| GPU 基础设施、LLMOps | [11-infrastructure-and-mlops](11-infrastructure-and-mlops/) | DevOps / 平台路径 |
| 多租户安全 | [12-security-and-access](12-security-and-access/) | 后端 / PM 路径 |
| 护栏（Guardrails）、红队测试（Red Teaming） | [13-reliability-and-safety](13-reliability-and-safety/) | QA / 红队路径 |
| RAGAS、LangSmith、Eval 评测 | [14-evaluation-and-observability](14-evaluation-and-observability/) | QA / PM / 全岗位通用 |
| 设计模式 | [15-ai-design-patterns](15-ai-design-patterns/) | 高级岗位进阶准备 |
| 实战案例研究 | [16-case-studies](16-case-studies/) | 面试准备、架构参考设计 |
| Eval 深度剖析 | [AI 评测全面指南](ai_evals_comprehensive_study_guide.md) | QA / PM 路径 |
| AI 评测（LangWatch） | [AI 评测 LangWatch 指南](ai_evals_complete_guide_langwatch_langfuse.md) | QA / Eval 工程师路径 |
| 面试准备 | [00-interview-prep](00-interview-prep/) | 全岗位通用 |
| 推荐课程 | [COURSES.md](COURSES.md) | 全岗位通用 |

---

## 📚 分角色入门推荐课程

> 完整详情请参阅 [COURSES.md](COURSES.md)

| 你的当前岗位 | 第一门课 | 第二门课 | 第三门课 |
|-----------|-------------|---------------|--------------|
| **后端** | ChatGPT Prompt Engineering for Devs（DL.AI，免费） | Building & Evaluating RAG（DL.AI，免费） | AI Agents in LangGraph（DL.AI，免费） |
| **前端** | ChatGPT Prompt Engineering for Devs（DL.AI，免费） | Building Systems with ChatGPT API（DL.AI，免费） | Evaluating & Debugging GenAI（DL.AI + W&B，免费） |
| **QA** | 本仓库中的 AI 评测指南（免费） | Quality & Safety for LLM Apps（DL.AI，免费） | AI Evals For Engineers & PMs（Maven，Hamel + Shreya，付费） |
| **PM** | AI for Everyone（Coursera，免费） | AI 评测指南第 3 章（免费） | AI Evals For Engineers & PMs（Maven，Hamel + Shreya，付费） |
| **DevOps** | Efficiently Serving LLMs（DL.AI，免费） | Evaluating & Debugging GenAI（DL.AI + W&B，免费） | Machine Learning in Production（Coursera） |
| **数据工程** | Building & Evaluating RAG（DL.AI，免费） | Finetuning LLMs（DL.AI，免费） | 本仓库中的 AI 评测指南（免费） |
| **EM** | Generative AI with LLMs（Coursera） | AI Agents in LangGraph（DL.AI，免费） | CS294 LLM Agents（Berkeley，免费） |

*DL.AI = DeepLearning.AI*

---

## 常见误区避坑

1. **跳过基本原理。** 在还没弄懂什么是 Embedding 之前就直接上手 LangChain，只会写出连你自己都无法调试的“草包代码（Cargo-cult Code）”。

2. **先开发、后评测。** 不要在没有质量衡量手段的情况下上线任何功能。在写出第一条 Prompt 之前，先定义你的评测（Eval）标准。

3. **不加理解地复制 Prompt。** Prompt 是工程决策，务必理解其中每一个组成部分存在的意义。

4. **直到为时已晚才关注成本。** 每次 API 调用都是真金白银。从第一天起就要建立成本追踪。参见 [02-model-landscape/03-pricing-and-costs.md](02-model-landscape/03-pricing-and-costs.md)。

5. **盲目以为模型是瓶颈。** 在绝大多数生产环境 AI 系统中，真正的瓶颈在于检索质量、Prompt 设计或数据质量。模型本身很少是问题所在。

6. **在生产环境中使用 `"latest"` 作为模型版本字符串。** 请锁定精确的模型版本号，同时锁定推理强度（Reasoning Effort）。静默的模型更新会直接破坏你的产品：Claude Opus 5.5 就曾把默认推理强度从 `high` 调整为 `medium`，而诸如 Codex CLI 和 Claude Code 等编程工具也在 2026 年 9 月的常规版本发布中更换了默认模型。

7. **过度智能体化（Over-agenting）。** 本来只需一次精心编写 Prompt 的单次调用就能解决的问题，却一上来就搞一个 5 智能体系统。先从简单方案起步，仅在确有必要时才引入复杂度。

---

## 2026 年市场趋势：为什么既有经验是你的优势

自 2022 年以来，AI 相关岗位的初级（Entry-level）门槛急剧收窄；而到了 2026 年，这一趋势的证据已经来自大规模招聘信息与行政统计数据集，不再只是坊间传闻：

- **Indeed Hiring Lab（2026 年 9 月 17 日）：** 在受 AI 影响最深的职业中，初级岗位在招聘信息中的占比从 2021 年的 29% 降至 2026 年的 10%，而高级（Senior）岗位的占比从 22% 升至 47%。表面上看到的“AI 薪资溢价”，很大一部分正是源于这种资历结构的变化。
- **美国人口普查局（工作论文 CES-WP-26-56，2026 年 9 月）：** 2022 年底之后，以计算机科学为首的最易受 AI 影响专业的毕业生，其起薪相对于受影响最小的专业下降了约 13%——论文作者将这一冲击类比于在严重经济衰退期毕业。
- **达拉斯联邦储备银行（2026 年 9 月 22 日）：** 某专业可自动化任务占比每提高 10 个百分点，毕业生在毕业一年内在得克萨斯州获得就业的概率就会下降 1.7 个百分点。

对于跨行/转岗求职者而言，这反而是你的利好。招聘风向已经明显倾向于那些**本就知道生产系统是如何出错的**人，因此**请以你当前的职级横向切入 AI 岗位，而不是降级当回初级工程师重新开始**：把你交付过的真实生产系统作为核心亮点，再叠加 AI 领域的专项技能。

2026 年异军突起的复合型岗位是**前线部署工程师（Forward Deployed Engineer, FDE）**——他们驻扎在客户一线，负责将 AI 系统从业务用例一路推进到系统集成、Eval 评测、安全评审直至最终交付。如今该岗位分化为两种典型形态：一类是前沿实验室的 FDE 岗位（据外部估算，OpenAI 的总薪酬包约为 35 万至 55 万美元）；另一类是咨询机构的 FDE 岗位，例如 BCG X 直接从校园招聘（据未经证实的二手报道，基础年薪在 11 万至 19 万美元之间）。Anthropic 于 2026 年 10 月 2 日宣布推出的 Claude Frontier Academy 计划到 2027 年底为客户与合作伙伴培养 10,000 名“前沿部署工程师（Frontier Deployed Engineers）”，通过 Anthropic 的客户与合作伙伴团队提名入选。这是一个认证培训项目，而非直接招聘通道，但可以预见这一头衔会出现在越来越多的职位描述中。拥有面向客户经验的后端工程师以及解决方案工程师是该岗位的天然人选。完整岗位分类体系请参见 [就业市场趋势](00-interview-prep/06-job-market-trends-2026.md)。

---

## 如何拿到 Offer

**公开构建（Build in public）。** AI 工程就业市场格外看重可验证的实战成果：

1. **GitHub 作品集**：1 个打磨精细的端到端项目，胜过 10 个玩具项目
2. **撰写技术博客**：详细描述你解决过的一个真实工程难题及解决过程（错误分析、Eval 流水线、RAG 延迟优化）
3. **参与开源贡献**：OpenHands、LlamaIndex、DSPy、RAGAS。哪怕只是提交文档 PR 也能让你进入行业视野
4. **善用本仓库的面试题库**：[00-interview-prep/01-question-bank.md](00-interview-prep/01-question-bank.md) 收录了 193 道面试题及高质量参考答案
5. **找一位模拟面试官或导师**：有坐在面试官那一侧经验的人带你，转行会快得多。Om 在 [EngineBogie](https://enginebogie.com/u/ombharatiya) 和 [Topmate](https://topmate.io/ombharatiya) 上提供 1 对 1 的 AI 系统设计模拟面试与转型辅导

**面试中应该怎么说：**
- 说出具体技术选型决策：“我选择 Qdrant 而不是 Pinecone，是因为 X 原因”（不要只说“我搭过一个 RAG 系统”）
- 举例说明你实际遇到过的失效模式，以及你是如何修复它们的
- 至少熟记一个基准测试指标（Terminal-Bench 4.0 或 SWE-Bench Pro 私有集、RAGAS 评分、你当前推理服务配置下的 TTFT），并能说明该数字是在什么推理强度（Effort Level）和评测框架（Harness）下测得的
- 展现出你在思考 Eval 与成本控制，而不只是堆砌功能

**每一轮面试前都要书面确认 AI 工具的使用政策。** 各家公司的政策差异很大：Meta 设有 AI 辅助编程轮次；Anthropic 的候选人指南除非另有说明，否则禁止在现场面试和课后作业（Take-home）中使用 AI 辅助；而 Google 正在部分初中级岗位的其中一轮面试中试点允许使用 Gemini。此外，一些公司也正在将终面（Final Rounds）重新迁回线下现场进行。详见 [循环中的 AI 工具（AI tools in the loop）](00-interview-prep/06-job-market-trends-2026.md#ai-tools-in-the-loop-check-the-policy-per-round)。

---

*本文档是 [AI 系统设计指南](README.md) 的组成部分，由 [ombharatiya](https://github.com/ombharatiya) 维护*
