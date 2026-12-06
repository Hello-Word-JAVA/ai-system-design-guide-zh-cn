# Semantic Kernel

**Semantic Kernel (SK)** 是微软推出的企业级 AI 编排引擎，也是大多数现有 **Azure/Microsoft** 与 **C#/.NET** AI 代码所依赖的开发框架。其后续演进重心已转向由同一批团队打造的 **Microsoft Agent Framework (MAF)**——即 AutoGen 与 SK 的继任者。MAF 1.0 已于 2026 年 4 月 2 日面向 .NET 与 Python 正式发布（GA）并提供长期支持，大约每周发布一次更新（截至 2026 年 10 月 30 日，Python 版本为 1.24.0，.NET 版本为 1.27.0）。SK 目前仍在继续发布（截至 2026 年 10 月 28 日，Python `semantic-kernel` 为 1.46.0；截至 2026 年 10 月 6 日，.NET 为 1.81.0），且微软官方发布了从 SK 迁移到 MAF 的迁移指南。

**实践准则**：维护现有的 SK 代码，新的 Agent 开发工作则直接基于 MAF 启动。下文介绍的核心概念（内核函数、插件、连接器、函数调用）均会直接延续到 MAF 中。

## 目录

- [企业基因（Enterprise DNA）](#enterprise-dna)
- [插件与函数调用（规划器已移除）](#plugins-and-function-calling)
- [记忆与连接器](#memory-and-connectors)
- [多语言支持（C# 与 Python）](#multi-language-support)
- [面试真题](#interview-questions)
- [参考资料](#references)

---

## 企业基因（Enterprise DNA） <a id="enterprise-dna"></a>

尽管 LangChain 深受初创公司青睐，Semantic Kernel 则是**银行和财富 500 强企业**的首选。
- **依赖注入（Dependency Injection）**：SK 遵循标准的企业级设计模式。
- **强类型（Strong Typing）**：对 C# 类型的原生一等支持使其在大型关键业务系统中具备极高的可靠性。
- **安全性**：与 Azure Active Directory（Microsoft Entra ID）和托管标识（Managed Identities）深度集成。

---

## 插件与函数调用（Plugins and Function Calling） <a id="plugins-and-function-calling"></a>

1. **内核函数（Kernel Functions）**：逻辑的基本单元（原生代码或 LLM Prompt）。
2. **插件（Plugins）**：一组函数的集合（例如“GitHub 插件”或“SQL 插件”）。
3. **规划即原生函数调用（Planning is native function calling）**：Stepwise 与 Handlebars 规划器（Planners）已在 Python、.NET 和 Java 版本的 SK 中被**弃用并移除**（据 Microsoft Learn，2026 年 5 月 26 日更新）。自动函数调用（`FunctionChoiceBehavior.Auto()`）现已承担规划机制的角色：由模型选择下一个函数，Kernel 负责调用它，并如此循环往复。微软官方提供了 Stepwise 规划器的迁移指南。

这正是框架演进与更迭（framework churn）的一个缩影。基于 Prompt 的规划器之所以诞生，是因为早期模型无法可靠地调用工具；一旦原生工具调用能力成熟，这层抽象便成了多余的开销并最终被删除。跨多日的长时运行流程属于带检查点（checkpointing）机制的 MAF 工作流范畴，而不应交给规划器处理。

---

## 记忆与连接器（Memory and Connectors） <a id="memory-and-connectors"></a>

Semantic Kernel 使用**连接器（Connectors）**来屏蔽底层基础设施的差异。
- **通用连接器（Universal Connectors）**：一套统一接口即可对接 Azure OpenAI、OpenAI、Mistral 以及本地 ONNX 模型。
- **向量存储抽象（Vector Store Abstraction）**：无需修改核心业务逻辑，即可在 Azure AI Search、Pinecone 和 Qdrant 之间自由切换。在 .NET 平台上，MAF 构建于同一套 `Microsoft.Extensions.AI` 聊天客户端抽象之上，这大大缩短了迁移周期。

---

## 多语言支持（Multi-Language Support） <a id="multi-language-support"></a>

SK 是少数将 C# 与 Python 同等对待的主流框架之一（同时支持 Java，但功能覆盖面相对较小）。MAF 延续了这一对 .NET 与 Python 的承诺，并在公开预览版（public preview）中新增了对 Go 的支持。
- **典型模式**：使用 Python 进行开发与原型验证；为了性能与类型安全，使用 C# 部署核心编排逻辑。
- **逻辑共享**：支持在两种语言间通用的共享 Prompt 模板（.yaml）。

---

## 面试真题 <a id="interview-questions"></a>

### 问：为什么主任工程师（Staff Engineer）会选择 Semantic Kernel 而不是 LangChain？

**高分回答：**
**架构一致性（Architectural Alignment）**。如果一个组织原本就构建在 .NET/Azure 技术栈之上，微软生态能无缝融入他们现有的 CI/CD、监控（App Insights）以及安全（Entra ID）流水线中；相比之下，LangChain 往往显得像一项“外部引入”的技术。此外，**强类型**和**依赖注入**模式能够避免大型 LangChain 项目中经常出现的“意大利面条式代码（spaghetti code）”。对于处理敏感金融数据的企业而言，用于安全与审计的**原生 Azure 集成**往往是决定性因素。在 2026 年底，针对新项目我会将这一技术选型表述为 **Microsoft Agent Framework 对比 LangGraph**：MAF 已正式发布（GA）并提供长期支持，且吸收了 SK 的企业级特性，因此我会保留 SK 用于维护现有代码并规划迁移，而不再基于 SK 启动新项目。

### 问：Semantic Kernel 中的“函数调用（Function Calling）”抽象是什么？

**高分回答：**
SK 采用**基于插件的模型（Plugin-based model）**。每个函数（无论是原生 C# 代码还是基于 LLM 的函数）都会注册到 Kernel 中，其 Schema 会作为工具提供给模型。当模型发出工具调用（tool call）请求时，Kernel 会在插件注册表中查找该函数，校验参数，执行所有**过滤器（filters）**（用于审批、日志记录或敏感信息脱敏），然后再执行函数本身。配合 `FunctionChoiceBehavior.Auto()`，Kernel 会持续循环调用，直到模型停止调用工具为止——这也是 SK 旧版规划器被移除的原因：原生函数调用本身就完成了规划。而治理钩子（governance hooks）正是这些过滤器，因此我会在过滤器中实现对敏感函数的人工审批以及审计日志记录。

---

## 参考资料 <a id="references"></a>
- Microsoft Learn. "Introduction to Semantic Kernel"：https://learn.microsoft.com/en-us/semantic-kernel/overview/
- Microsoft Learn. "Planning"（规划器已弃用并移除；函数调用）：https://learn.microsoft.com/en-us/semantic-kernel/concepts/planning
- Microsoft. "Microsoft Agent Framework Version 1.0"（2026 年 4 月）：https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-version-1-0/

---

*下一篇：[Microsoft Agent Framework、CrewAI 与 Agent SDK](07-autogen-crewai.md)*
