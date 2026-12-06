# 推理循环：ReAct 及演进路线

推理循环（Reasoning Loops）定义了智能体（Agent）的控制流。尽管 **ReAct** 是 2023 年的基准范式，如今的系统已在原生推理模型之上采用了更复杂的模式，例如**规划与求解（Plan-and-Solve）**、**自我反思（Self-Reflexion）**以及**推理时扩展（Inference-Time Scaling）**。

## 目录

- [循环的演进](#the-evolution-of-the-loop)
- [ReAct：经典范式](#react-reasoning--acting)
- [自我反思循环](#self-reflexion-loops)
- [规划与求解](#plan-and-solve)
- [流工程（LangGraph 模式）](#flow-engineering-langgraph)
- [面试问题](#interview-questions)
- [参考文献](#references)

---

## 循环的演进 <a id="the-evolution-of-the-loop"></a>

| 时代 | 模式 | 核心理念 |
|-----|------|---------|
| **2023** | ReAct | 将思考与行动交替进行。 |
| **2024** | Reflexion | 评估错误并重试。 |
| **2025** | 系统 2 循环（System 2 Loops） | 利用隐藏的 CoT 实现可靠的多步逻辑推理。 |
| **2026** | 工程化 Harness 循环（Engineered harness loops） | 思考在工具调用之间交替展开，由 Harness（编排框架）负责掌控终止条件、验证与预算控制（参见[循环工程](12-loop-engineering.md)）。 |

---

## ReAct：推理 + 行动 <a id="react-reasoning--acting"></a>

90% 的智能体所采用的基础循环：
1. **Thought（思考）**：“我需要找到 X。”
2. **Action（行动）**：`search_engine("X")`
3. **Observation（观察）**：“X 位于 Y。”
4. **重复（Repeat）**。

**局限性剖析**：ReAct 较为脆弱。如果搜索返回“无结果”，朴素的 ReAct 智能体往往会反复尝试完全相同的搜索。现代循环会注入**“负向约束（Negative Constraints）”**（例如：“不要再尝试我们已经看过的搜索结果”）。

---

## 自我反思循环 <a id="self-reflexion-loops"></a>

Reflexion 在循环中增加了一个**“批评者（Critic）”**步骤。

```mermaid
graph TD
    A["用户目标"] --> B["执行者 (Actor)"]
    B --> C["行动 + 结果"]
    C --> D{"批评者 / 评估器"}
    D -- "成功" --> E["最终结果"]
    D -- "失败 / 循环" --> F["反思 / 经验教训"]
    F --> B
```

**优势**：通过将这些“反思（Reflections）”存储在短期记忆（Short-Term Memory）中，智能体会在当前会话期间构建一张关于“哪些做法行不通”的“心智图谱（Mental Map）”。

---

## 规划与求解 <a id="plan-and-solve"></a>

智能体不再一次只决定一步（贪心策略），而是先创建一个**静态规划（Static Plan）**，然后再逐步执行。

1. **规划器（Planner）**：“我将先做 A，再做 B，最后做 C。”
2. **执行器（Executor）**：具体落实各个步骤。
3. **重规划器（Re-planner）**：如果步骤 B 失败，则触发完整的重新规划，而非局部修补。

**原因**：规划能够减少“随机性误差（Stochastic Errors）”。通过锁定一条执行路径，模型更不容易被充满噪声的工具返回结果分散注意力。

---

## 流工程（LangGraph） <a id="flow-engineering-langgraph"></a>

现代智能体系统已经从“对话界面（Chat interfaces）”演进为**“状态机（State Machines）”**。

- **循环图（Cyclic Graphs）**：我们不再使用线性序列，而是定义一个图结构，使模型可以多次回环到“清洗（Cleaning）”节点或“校验（Validation）”节点。
- **微智能体（Micro-Agents）**：图中的每个节点都是一个专门化的“Prompt”或“工具（Tool）”。

**核心细节**：如今的“智能体”已不再仅仅是 LLM 本身；智能体本质上是**图执行引擎（Graph Execution Engine）**。

---

## 面试问题 <a id="interview-questions"></a>

### Q：什么时候应该使用“推理循环”（ReAct），什么时候应该使用“规划与求解”（Plan-and-Solve）架构？

**高分回答：**
对于环境不可预测的**探索性（Exploratory）**任务，我会选择 **ReAct**（例如：浏览一个尚不清楚 URL 结构的新网站）。智能体需要对每一次观察结果做出实时响应。对于**可预测（Predictable）**但复杂的工作流，我会选择 **Plan-and-Solve**（例如：基于 5 个已知 API 生成财务报告）。预先规划可以防止模型“漫无目的地偏离方向”，并能更好地对彼此之间没有依赖关系的步骤进行并行化处理。

### Q：什么是“推理时扩展（Inference-Time Scaling）”，它与智能体循环（Agentic Loops）有何关联？

**高分回答：**
推理时扩展（由 OpenAI 在 2024 年发布的 o1 普及）指的是在*生成响应期间*投入更多算力，而不仅仅是在训练阶段。在当前的 API 中，它体现为 **effort**（推理投入度）设置：GPT-6 Astra 提供了从 low 到 max 的五个级别，而 Claude Opus 5.5 和 Fable 5.1 则通过 effort 参数来缩放自适应思考（adaptive thinking）的规模。在智能体场景下，更多的思考意味着模型在确定执行某个动作前会权衡多种备选方案，这可以减少“真实世界”的工具调用次数并降低失败率。在面试中，我会把两件事区分开来说明。第一，厂商并未表示其推理模型在内部运行了显式的树搜索；如果我需要**搜索树（Search Trees）**（如 best-of-N、带验证器的 MCTS），我会在 Harness 中构建它们，这样我就能观测并对各个分支进行评分。第二，effort 是我按步骤调节的成本与延迟旋钮，因此我会以高 effort 运行规划器，以低 effort 运行常规执行器步骤，而不是在每次工具调用时都付出最大思考开销。

---

## 参考文献 <a id="references"></a>
- Yao et al. "ReAct: Synergizing Reasoning and Acting in Language Models" (2022). https://arxiv.org/abs/2210.03629
- Shinn et al. "Reflexion: Language Agents with Verbal Reinforcement Learning" (2023). https://arxiv.org/abs/2303.11366
- Wang et al. "Plan-and-Solve Prompting" (2023). https://arxiv.org/abs/2305.04091

---

*下一节：[工具使用与模型上下文协议（MCP）](03-tool-use-and-mcp.md)*
