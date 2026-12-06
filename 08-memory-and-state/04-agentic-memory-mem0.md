# 基于 Mem0 的智能体记忆

**Mem0**（以及同类方案 Zep、Letta、Cognee）代表了从“被动日志”向**主动记忆（Active Memory）**的演进。这类系统能够自动消化对话内容，构建持久且持续演进的用户画像，从而在每一次交互中增强个性化体验。选择决策如下：若需要覆盖面最广的独立记忆层，选 Mem0；若需要具备时序感知能力的生产级流水线，选 Zep；若面向长期运行且记忆需以人类可审查的文件形式存在的智能体，选 Letta（它于 2026 年从 MemGPT 风格的分页机制迁移至基于 Git 的 MemFS）；若聚焦知识图谱优先的 RAG，选 Cognee。

## 目录

- [Mem0 的设计哲学](#the-mem0-philosophy)
- [工作原理：消化循环](#how-it-works-the-digest-loop)
- [自我更新的记忆](#self-updating-memories)
- [将 Mem0 与 LangGraph 集成](#integrating-mem0-with-langgraph)
- [大规模个性化](#personalization-at-scale)
- [选择记忆层](#choosing-a-memory-layer)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## Mem0 的设计哲学 <a id="the-mem0-philosophy"></a>

传统记忆存储的是*全部内容*。
Mem0 存储的是**洞察（Insights）**。
Mem0 不会直接存储“用户说他们喜欢蓝色咖啡杯，但只在工作时用”，而是提取并存储一条简短事实，例如“工作时偏好使用蓝色咖啡杯”，为其打上用户标签，并关联至它所提及的实体。

---

## 工作原理：消化循环（Digest Loop） <a id="how-it-works-the-digest-loop"></a>

Mem0 的 Python SDK 在 v2.0.0（2026 年 4 月 16 日）变更了写入路径；当前最新版本为 v2.2.1（2026 年 9 月 25 日）。

```mermaid
flowchart LR
    C["对话轮次"] --> E["提取：每次 add() 执行一次 LLM 调用"]
    E --> H["哈希去重"]
    H --> S[("向量存储 + 实体集合")]
    Q["新查询"] --> R["混合检索：语义检索 + BM25 + 实体加权"]
    S --> R
    R --> P["注入 Prompt"]
    S -.->|"付费版本：Dream 执行合并、覆盖与定时综合"| S
```

1. **观察（Observe）**：智能体将对话轮次发送给 `add()`。
2. **提取（Extract）**：通过单次 LLM 调用识别值得记忆的事实并执行**新增**。v2 采用纯 ADD（只增不改）模式：不再包含比对更新或删除阶段，仅执行哈希去重。
3. **存储（Store）**：事实写入你现有的向量存储，同时将实体链接存入平行的 `{collection}_entities` 集合中。
4. **检索（Retrieve）**：将语义相似度、BM25 与实体加权融合为单一得分。

**冲突处理去哪了？** v1 循环会将每条新事实与既有记录进行比对，并更新或删除冲突条目。在 v2 中，这部分能力被移至平台的 **Dream** 功能（2026 年 8 月 4 日发布，仅限 Pro 和 Enterprise 版本），该功能会在提取阶段执行合并与覆盖，并在请求路径之外运行定时综合任务。如果你使用的是开源 SDK，相互矛盾的事实（例如先是“居住在柏林”，后来是“搬到了里斯本”）会同时保留下来，因此你必须在读取时自行消解冲突（优先采用最新记录，或同时展示两者），或者自行运行整合任务。

---

## 自我更新的记忆 <a id="self-updating-memories"></a>

现代智能体记忆具有**递归性（Recursive）**。
- 如果用户提到一项任务：“我需要在周五前完成预算。”
- 到了周四，智能体应当回忆起这件事并主动询问：“预算进度怎么样了？”
- 这一能力通过**周期性反思（Periodic Reflection）**实现：定时任务会审查处于活跃状态的“目标节点（Goal Nodes）”并生成“主动提醒（Proactive Reminders）”。休眠期整合（Sleep-time consolidation）如今已成为一类独立的产品形态：例如付费方案中的 Mem0 Dream，以及 Anthropic 为 Managed Agents 记忆存储推出的 Dreams 研究预览版——后者会写入一个将重复项合并、陈旧条目替换的重组后存储，而不是直接修改线上正在使用的存储。

---

## 将 Mem0 与 LangGraph 集成 <a id="integrating-mem0-with-langgraph"></a>

在状态机架构中，Mem0 充当**外部状态提供方（External State Provider）**。

```python
# 概念性 LangGraph 节点（Mem0 开源 SDK）
from mem0 import Memory

memory = Memory()

def memory_node(state: AgentState):
    # 提取与当前轮次相关且限定于该用户的事实
    hits = memory.search(
        query=state["last_user_message"],
        filters={"user_id": state["user_id"]},
        top_k=5,
    )
    # 注入全局推理状态
    return {"user_profile": hits}

def remember_node(state: AgentState):
    memory.add(
        [{"role": "user", "content": state["last_user_message"]}],
        user_id=state["user_id"],
    )
    return {}
```

---

## 大规模个性化 <a id="personalization-at-scale"></a>

针对企业级应用（百万级用户规模），Mem0 重点保障以下能力：
- **一致性（Consistency）**：AI 能在 Web 应用、移动端应用与 Slack 机器人之间“记住”用户的名字。
- **降低交互阻力（Friction Reduction）**：避免重复询问相同的资格筛选或背景问题。

---

## 选择记忆层 <a id="choosing-a-memory-layer"></a>

| 记忆层 | 底层存储机制 | 适用场景 |
|--------|--------------|----------|
| **Mem0 v2** | 向量存储中的事实记录 + 实体索引 | 跨会话个性化；希望每次写入仅触发一次 LLM 调用且不引入额外数据库 |
| **Zep / Graphiti** | 时序知识图谱（每条边带有 `valid_at` / `invalid_at`） | 事实会随时间变化，且需要支持“当时什么是真实的？”这类历史回溯查询 |
| **Letta (MemFS)** | 基于 Git 管理的 Markdown 文件，默认无向量索引 | 长期运行的智能体，且需要由人类审查并版本化管理记忆内容 |
| **Claude memory tool / Managed Agents memory stores** | 挂载到智能体工作区中的文件 | 已经运行在 Claude Managed Agents 或类 Claude Code 运行框架之上 |
| **Cognee** | 基于文档构建的知识图谱 | 记忆内容主要源自导入的知识库文档，而非实时对话 |

**请基于你自己的业务任务进行评测，而非轻信厂商宣传表格。** Mem0 的 DolphinBench（2026 年 9 月 22 日；涵盖 600 项工具使用测试，每个角色模拟历史约 500K Tokens）是一个很有价值的评测框架，但其结果为厂商自行报告：在搭配 GPT-5.6 Luna 的 Hermes 框架上，Mem0 得分为 70.67%，而内置记忆为 65.67%；在搭配 Claude Sonnet 5 的 Claude Code 上，Mem0 为 32.33%，内置记忆为 26.33%，而 Honcho 以 35.83% 取得更高得分。评测时务必纳入无记忆对照组：MemTrapBench 的实验表明，其测试的每一种记忆策略表现均不如完全不使用记忆。

---

## 面试问题 <a id="interview-questions"></a>

### 问：为什么使用 Mem0 这类专用服务，而不是自己写一个 Python 脚本将数据写入 Postgres？

**高分回答：**
核心在于规模化能力与**去重（Deduplication）**，以及检索质量。自定义脚本往往会产生重复记录，或在面对**冲突身份消解（Conflicting Identity Resolution）**时举步维艰（例如同一用户在 Slack 中叫 "Om"，在 Discord 中叫 "om.bharatiya"）。Mem0 提供了经过充分验证的提取 Prompt、实体链接、混合检索（将语义检索、BM25 和实体加权融合为单一得分）以及按用户隔离的作用域控制。我在设计时还会重点提出**冲突消解放在哪里**的问题：Mem0 v2 的开源写入路径是纯 ADD 模式，合并与覆盖逻辑已迁移至付费的 Dream 功能。因此，即便决定“使用 Mem0”，架构上仍需在以下三种方案间做出取舍：为整合能力付费、自行编写夜间批处理任务，或者在读取时通过时效性优先规则来消解矛盾。

### 问：当智能体频繁提及过多无关的过往细节时，如何应对这种“记忆疲劳（Memory Fatigue）”？

**高分回答：**
我们采用**阈值化相关性过滤（Thresholded Relevance）**。Mem0 会为每条被召回的事实返回一个相关性得分，我们仅将高于校准阈值的事实注入上下文，而该阈值需在我们自己的 Eval 集上完成校准；由于不同版本的得分不具备可比性（v2 的融合得分不同于 v1 的余弦相似度），升级版本后必须重新校准阈值。此外，我们引入**负向检索约束（Negative Retrieval）**：明确指示智能体仅当记忆能够直接纠正潜在幻觉，或回答当前上下文中的“未知项（Unknown）”时才使用记忆。我们还会执行**记忆剪枝（Memory Pruning）**，将“低价值（Low-Value）”记忆（例如“用户提到外面正在下雨”）在 24 小时后自动删除。最后，我会分别测量开启记忆与关闭记忆时的任务成功率，因为 MemTrapBench 已经证明，即便相关性高且内容正确的记忆，也可能将模型误导至错误答案。

---

## 参考资料 <a id="references"></a>
- [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory (arXiv 2504.19413)](https://arxiv.org/abs/2504.19413)
- [Mem0 v2.0.0 发布说明](https://github.com/mem0ai/mem0/releases/tag/v2.0.0)
- [Mem0 版本发布（v2.2.1，2026 年 9 月 25 日）](https://github.com/mem0ai/mem0/releases)
- [Letta Code 代码仓库（MemFS，基于 Git 追踪的记忆）](https://github.com/letta-ai/letta-code)；已退役的 V1 服务端位于 [letta-ai/letta](https://github.com/letta-ai/letta) 的归档分支中。
- [Zep: A Temporal Knowledge Graph Architecture for Agent Memory (arXiv 2501.13956)](https://arxiv.org/abs/2501.13956)
- [MemTrapBench (arXiv 2608.20202)](https://arxiv.org/abs/2608.20202)

---

*下一节：[语义缓存](05-semantic-caching.md)*
