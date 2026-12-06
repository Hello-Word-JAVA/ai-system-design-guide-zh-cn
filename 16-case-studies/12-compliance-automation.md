# 案例研究：监管合规自动化

## 问题描述

一家制药公司必须确保所有营销物料均符合 **FDA 法规**。目前，法务部门每份物料的审核周期长达 2 周。公司希望借助 AI 对物料进行预筛查并标记潜在问题，从而将法务审核时间缩短至 2 天。

**面试中给出的约束条件：**
- 必须引用具体的法规条款章节，而不仅仅是给出“这看起来不对”之类的模糊提示
- 绝不允许出现假阴性（False Negatives，即漏报违规）
- 假阳性（False Positives，即误报/过度标记）应低于 20%
- 每月 500 份营销物料
- 需要保留完整的审计追踪（Audit Trail），以备监管检查

---

## 面试问题

> “请设计一个系统，用于审核制药企业的营销物料，识别具体的监管违规行为并给出法规引用依据。”

---

## 解决方案架构

```mermaid
flowchart TB
    subgraph Intake["文档接入"]
        DOC["营销物料"] --> PARSE["解析文档<br/>文本 + 图像"]
        PARSE --> CLAIMS["声明提取"]
    end

    subgraph Regulations["法规知识库"]
        FDA[("FDA 指南<br/>CFR 第 21 篇")]
        PRECEDENT[("历史违规案例<br/>警告信")]
        INTERNAL[("内部政策")]
    end

    subgraph Analysis["合规分析"]
        CLAIMS --> CHECK{"逐条检查声明"}
        CHECK --> RETRIEVE["检索相关<br/>法规"]
        FDA --> RETRIEVE
        PRECEDENT --> RETRIEVE
        INTERNAL --> RETRIEVE
        RETRIEVE --> EVALUATE["评估合规性<br/>Claude Sonnet 5.5"]
    end

    subgraph Output["合规报告"]
        EVALUATE --> ISSUES["标记问题"]
        ISSUES --> CITE["添加引用依据"]
        CITE --> SEVERITY["分配严重程度"]
        SEVERITY --> REPORT["合规报告"]
    end
```

---

## 关键设计决策

### 1. 在合规检查前先进行声明提取

**解答：** 营销物料通常信息密度很高，将整篇文档直接与法规逐一比对效率很低。因此，我们首先提取出独立的**声明（Claims）**：

```python
claims = extract_claims(document)
# 示例输出：
# [
#   {"text": "Reduces symptoms by 80%", "type": "efficacy", "location": "page 2, para 3"},
#   {"text": "No side effects reported", "type": "safety", "location": "page 3, header"},
#   {"text": "Recommended by doctors", "type": "endorsement", "location": "page 1, image"}
# ]
```

随后，系统会针对每条声明独立检索并对照相关法规进行检查。

请使用结构化输出（Structured Outputs，即 JSON Schema）来生成声明列表，而不要通过强制调用工具（tool call）来实现：在 Opus 5.5、Sonnet 5.5 以及 Fable/Mythos 5.1 上，将 `tool_choice` 设置为 `any` 或指定具体工具会返回 HTTP 400 错误，从而导致为旧模型编写的提取代码中断（Haiku 5.5 虽然接受该参数，但会跳过思考过程）。

### 2. 为什么在法规场景下选择 RAG 而非微调？

**解答：** 法规是动态变化的，FDA 每个月都会更新指导文件。若采用微调（Fine-Tuning），每次更新后都需要重新训练模型。而使用 RAG 则可以：
- 在新指南发布后立即更新法规索引
- 追踪每次审核所使用的具体法规版本（审计追踪）
- 向法务审核人员展示确切的原文出处段落

### 3. 保守的标记策略

**解答：** 假阴性（漏报违规）会带来灾难性后果；而假阳性（额外审核）仅仅消耗一些人工时间。我们采用**分级阈值策略（Threshold Hierarchy）**：

| 置信度 | 处理动作 |
|--------|----------|
| >90% 违规 | 标记为 HIGH（高）严重程度 |
| 70-90% 潜在违规 | 标记为 MEDIUM（中），并引用疑点依据 |
| 50-70% 不明确 | 标记为 LOW（低），并注明存在歧义 |
| <50% 可能合规 | 不标记，但记录日志以备审计 |

若未记录推理过程，系统绝不会直接输出“合规”。

---

## 先例数据库

法规条文往往存在模糊地带，而过往的 FDA 警告信能够阐明监管规则在实际中是如何执行的：

```mermaid
flowchart LR
    subgraph Build["先例索引（按月更新）"]
        LETTERS["FDA 警告信"] --> PARSE_V["解析违规项"]
        PARSE_V --> EMBED_V["向量化违规模式"]
        EMBED_V --> INDEX[("先例向量数据库")]
    end

    subgraph Query["审核时"]
        CLAIM["营销声明"] --> SEARCH["检索先例"]
        INDEX --> SEARCH
        SEARCH --> SIMILAR["相似的历史违规"]
        SIMILAR --> CONTEXT["添加到 LLM 上下文"]
    end
```

**为什么这很重要：** 仅从法规字面来看，“经临床验证（clinically proven）”这样的声明似乎没有问题。但如果我们检索到 5 封 FDA 警告信，发现多家公司曾因使用“经临床验证”而未附带具体试验数据被点名处罚，这就构成了一个明确的风险信号。

---

## 审计追踪要求

每一项决策都必须具备完整的可追溯性：

```python
compliance_decision = {
    "claim_id": "claim_003",
    "claim_text": "No side effects reported",
    "decision": "VIOLATION",
    "severity": "HIGH",
    "regulation_cited": "21 CFR 202.1(e)(5)",
    "regulation_text": "Advertisements shall not contain claims that...",
    "precedent_cited": "Warning Letter 2023-FDA-04521",
    "reasoning": "Claim implies absolute safety, which contradicts...",
    "model_used": "claude-sonnet-5-5",
    "effort": "high",  # 务必记录：不同模型版本的默认 effort 可能发生变化
    "timestamp": "2026-10-01T10:30:00Z",
    "reviewer_id": null,  # 人工审核时填写
    "final_decision": null  # 法务审核完成后填写
}
```

---

## 处理图像与视频

制药营销物料中还包含视觉层面的声明（例如神采奕奕的患者、用药前后对比图等）：

```mermaid
flowchart LR
    IMAGE["营销图像"] --> VISION["Vision-LLM<br/>Claude Sonnet 5.5"]
    VISION --> DESCRIBE["图像描述"]
    DESCRIBE --> CLAIMS_V["视觉声明提取"]
    CLAIMS_V --> CHECK_V["合规检查"]
```

**示例：** 一张展示患者奔跑的图像暗含了药效声明。如果该药物用于治疗关节炎，我们就需要核查临床试验数据是否支持“改善行动能力”这一隐含声明。

---

## 成本分析

按 Claude Sonnet 5.5 的官方挂牌价（每百万 Token 输入 $2 / 输出 $10）计算，其中包含 `high` effort 模式下的思考 Token（按输出计费）：

| 阶段 | 单份物料成本 |
|------|--------------|
| 文档解析 | $0.05 |
| 声明提取 | $0.10 |
| 法规检索 | $0.02 |
| 合规评估（按每条声明计，平均 12 条声明） | $1.44 |
| 图像分析（平均 5 张图像） | $0.50 |
| 报告生成 | $0.07 |
| **总计** | **$2.18** |

按每月 500 份物料计算：**每月约 $1,090**（相比之下，同等法务工时的成本超过每月 $50K）。由于审核 SLA 为两天，此处无需实时推理：通过 Batch API（Sonnet 5.5 定价为 $1/$5）运行评估，可将模型相关费用大致减半。在这一业务规模下，模型选型应以已标注违规数据集上的召回率（Recall）为依据，而非价格。

---

## 面试追问

**Q：如何处理需要人工判断的法规条款？**

A：我们并不是要取代人类，而是进行分流（Triage）。系统会为标记出的问题附上置信度评分：低置信度的标记交由资深法务顾问处理，高置信度且明确无误的条目则跳过详审。通过将人工精力集中在边缘案例上，审核周期得以从 2 周缩短至 2 天。

**Q：如果 FDA 在月中更新了某项法规怎么办？**

A：我们部署了一项“法规监控（Regulation Watch）”服务，持续监听 FDA 的 RSS 订阅源及《联邦公报》（Federal Register）的更新。一旦检测到相关修订，系统会立即重建索引，并标出近期可能受该变更影响的已审物料。

**Q：在监管审计期间，如何向监管机构解释 AI 的推理过程？**

A：每一项判定都保留了完整的推理链条：提取出的原始声明、检索到的法规条文、引用的历史先例以及模型的评估过程。我们可以向监管人员精确还原每项决策的依据，并附上所有组件的版本号。

---

## 面试核心要点

1. **先做声明提取**：将复杂文档拆解为可独立审核的最小单元
2. **先例数据库优于纯法规文本**：规则在实践中的执法尺度同样关键
3. **高风险领域采用保守阈值**：优先优化召回率（Recall），而非精确率（Precision）
4. **审计追踪即架构本身**：从第一天起就为可解释性（Explainability）而设计

---

*相关章节：[RAG 基础](../06-retrieval-systems/01-rag-fundamentals.md)、[Guardrails 实现](../13-reliability-and-safety/01-guardrails.md)*
