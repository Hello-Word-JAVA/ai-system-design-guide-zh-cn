# 思维树（Tree-of-Thought，ToT）

思维树（Tree-of-Thought，ToT）是一种高级提示词架构，模型在其中探索多条推理路径、对其进行评估，并在某条路径走向死胡同时进行“回溯（Backtrack）”。它是现代基于搜索的智能体（Search-based Agents）背后的蓝图，而经过 RL 训练的推理模型如今已将其中的大部分能力内化到单条长推理轨迹（Reasoning Trace）之中。

## 目录

- [树与链的对比](#the-tree-vs-the-chain)
- [ToT 循环：提议、评估与搜索](#the-tot-loop-propose-evaluate-search)
- [自我纠错与回溯](#self-correction--backtracking)
- [MCTS 与搜索即服务](#mcts-and-search-as-service)
- [面试题](#interview-questions)
- [参考文献](#references)

---

## 树与链的对比 <a id="the-tree-vs-the-chain"></a>

**思维链（Chain-of-Thought，CoT）**是线性的（单一路径），而**思维树（Tree-of-Thought，ToT）**则允许分支探索。

| 特性 | 思维链（Chain-of-Thought） | 思维树（Tree-of-Thought） |
|------|--------------------------|-------------------------|
| **拓扑结构** | 线性（1 条路径） | 分支（多条路径） |
| **逻辑方式** | 顺序推理 | 并行 + 评估 |
| **自我纠错** | 弱（承诺偏差 / Commitment Bias） | 强（回溯 / Backtracking） |
| **适用场景** | 数学计算、简单逻辑 | 谜题求解、代码架构设计、战略规划 |

---

## ToT 循环：提议、评估与搜索 <a id="the-tot-loop-propose-evaluate-search"></a>

一个 ToT 系统由三个模块组成：
1. **思维提议器（Thought Proposer）**：为问题生成 3-5 个潜在的“下一步”。
2. **状态评估器（State Evaluator）**：对每一步进行评分或分级（例如：“优（Good）”、“待定（Maybe）”、“不可行（Impossible）”）。
3. **搜索算法（Search Algorithm）**：（BFS 或 DFS）用于决定接下来探索哪条分支。

```python
# ToT 逻辑（带剪枝的简化广度优先搜索）
def tree_of_thought(problem, propose, evaluate, depth=3, breadth=3, threshold=0.5):
    frontier = [[]]  # 每个状态代表迄今为止的思维列表
    for _ in range(depth):
        candidates = []
        for state in frontier:
            for thought in propose(problem, state, k=breadth):
                new_state = state + [thought]
                score = evaluate(problem, new_state)
                if score >= threshold:  # 低于阈值：剪枝（回溯）
                    candidates.append((score, new_state))
        candidates.sort(key=lambda c: c[0], reverse=True)
        frontier = [state for _, state in candidates[:breadth]]
        if not frontier:
            return None  # 所有分支均被剪枝
    return frontier[0]
```

---

## 自我纠错与回溯 <a id="self-correction--backtracking"></a>

ToT 专门设计用于克服**幻觉级联（Hallucination Cascades）**。
在线性链条中，如果模型在第 1 步出错，后续每一步都很可能是错的。而在 ToT 中，“评估器（Evaluator）”（可以是另一个不同的模型，或基于规则的检查）会在第 1 步捕获错误，并迫使模型尝试不同的起点。

评估器是整个系统的关键所在。让 LLM 自行评估其生成的分支，会继承导致错误的同一批盲区；而**确定性评估器（Deterministic Evaluator）**（如单元测试、类型检查器、约束求解器、游戏引擎）才是使回溯变得可靠的根本保障。

---

## MCTS 与搜索即服务 <a id="mcts-and-search-as-service"></a>

ToT 已进一步演进为面向 LLM 的**蒙特卡洛树搜索（Monte Carlo Tree Search，MCTS）**（例如 RAP：将推理视为以 LLM 作为世界模型的规划过程）。
- **搜索时计算扩展（Search-time Compute Scaling）**：不再依赖单个大型 Prompt，而是通过多次小规模调用来“搜索”最优答案：包括 Best-of-N 采样、自洽性（Self-Consistency）投票，或由验证器（Verifier）引导的完整树搜索。
- **内化搜索（Internalized Search）**：经过 RL 训练的推理模型（如 GPT-6 Astra、Claude Fable 5.1 与 Opus 5.5，以及采用并行思考的 Gemini Deep Think 模式）学会了在单条推理轨迹内部完成提议、检查和回溯，且推理强度（effort）设置可控制其执行搜索的深度与规模。如今，显式 ToT 脚手架（Scaffolding）主要在以下场景体现其成本价值：存在模型自身无法运行的外部验证器时，或者你需要可独立评分与对比的并行采样结果时。

**脚手架（Scaffold）的重要性有时与模型本身不相上下。** ARC Prize 在 ARC-AGI-3 上测试了 GPT-6 Astra（2026 年 9 月）：在最高推理强度（max effort）下使用极简 Standard 评测框架（Harness）得分为 62.7%（花费 $26,098），而在高推理强度（high effort）下使用 Provider Adapter 框架则达到 99.9%（花费 $18,817）——该框架在请求之间保留模型的推理状态并使用了压缩（Compaction）。相同的模型与测试集，保留模型自身推理状态的框架以更低的推理强度和更低的花费，将准确率提升了 37 个百分点。

---

## 面试题 <a id="interview-questions"></a>

### 问：ToT 何时显著优于简单的 CoT？

**高分回答：**
当问题具有“大搜索空间（Large Search Space）”且需要“全局一致性（Global Consistency）”时，ToT 更胜一筹。例如，在复杂的软件重构任务中，单条思维链可能开局顺利，但在 10 步之后却遭遇约束冲突。借助 ToT，模型可以提出 3 种不同的重构模式，评估每种模式对代码库的影响，并在编写任何代码之前就淘汰会导致循环依赖的方案。当每条分支都能由客观机制（例如测试套件或编译器）进行检验时，ToT 的收益最大。

### 问：在面向消费者的应用中，思维树的主要缺点是什么？

**高分回答：**
主要缺点是**指数级增长的成本与延迟（Exponential Cost and Latency）**。以深度 5 探索 3 条分支，意味着每层每条分支都需要一次提议和一次评估，即使采用激进剪枝，单次请求也仍需 30 次甚至更多的 LLM 调用。在面向消费者的应用中，这可能导致单次查询产生 30 秒的延迟和 $0.50 的成本。标准的缓解方案是采用“混合模型（Hybrid Model）”策略：将 ToT 用于高风险的离线任务（如生成黄金数据集或安全审计），然后将这些结果蒸馏（Distill）到高速的线性模型中，用于实时交互。

### 问：当模型本身已经是推理模型时，是否还需要显式的 ToT？

**高分回答：**
对于搜索本身而言，通常不再需要：推理模型在较高的推理强度（effort）下已经在内部自行执行探索与回溯，单次 `high` 强度的调用不仅更简单，而且往往比编排 30 次调用更便宜。但在两种情况下，我仍然会构建显式搜索。第一，当存在模型自身无法运行的外部验证器（如专有测试框架或求解器）时，因为外部验证器的信号优于模型的自我评估。第二，当需要多样性与可审计性（Auditability）时：即需要能够独立评分、对比并记录日志的多个采样结果。评估成本的标准应是“每个已解决任务的成本”，而不是“每次调用的成本”。

---

## 参考文献 <a id="references"></a>
- Yao et al. "Tree of Thoughts: Deliberate Problem Solving with Large Language Models" (2023)
- Hao et al. "Reasoning with Language Model is Planning with World Model" (RAP, 2023)
- Wang et al. "Self-Consistency Improves Chain of Thought Reasoning in Language Models" (2023)
- Silver et al. "Mastering the Game of Go without Human Knowledge" (MCTS 灵感来源)
- [ARC Prize. GPT-6 Astra on ARC-AGI-3 (2026 年 9 月)](https://arcprize.org/blog/astra)

---

*下一篇：[上下文工程](05-context-engineering.md)*
