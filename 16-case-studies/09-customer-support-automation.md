# 案例研究：AI 驱动的客户支持系统

## 问题描述

某电商公司每月需处理 **200 万张客服工单**。他们希望构建一套 AI 系统，能够在无需人工干预的情况下自动解决 60% 的工单，同时将复杂问题连同完整上下文一并转交人工客服处理。

**面试中给出的约束条件：**
- 支持 12 种语言，7×24 小时全天候运行
- 必须与现有的 Zendesk 和 Salesforce 集成
- 不得做出虚假承诺（如退款、发货日期等）
- 人工客服必须能够在对话中途随时接管
- 成本目标：每解决一张工单不超过 $0.05
- 必须明确告知欧盟客户其正在与 AI 对话（依据欧盟《人工智能法案》（EU AI Act）第 50 条，自 2026 年 8 月 2 日起适用）

---

## 面试问题

> “设计一个客户支持 AI 系统，既能自动处理‘我的订单到哪了？’这类问题，又能识别出何时需要将‘我要起诉你们欺诈’升级转交给人工客服。”

---

## 解决方案架构

```mermaid
flowchart TB
    subgraph Intake["工单接入"]
        TICKET["新工单"] --> CLASSIFY["意图分类器<br/>GPT-6 Luna"]
        CLASSIFY --> INTENT{"意图类型"}
    end

    subgraph Routing["智能路由"]
        INTENT -->|简单| AUTO["自动解决路径"]
        INTENT -->|复杂| HYBRID["混合路径"]
        INTENT -->|升级| HUMAN["立即升级人工"]
    end

    subgraph AutoResolve["自动解决"]
        AUTO --> TOOLS["工具调用<br/>Order API、FAQ DB"]
        TOOLS --> DRAFT["草拟回复"]
        DRAFT --> SAFETY["安全检查"]
        SAFETY -->|通过| SEND["发送给客户"]
        SAFETY -->|未通过| HUMAN
    end

    subgraph HybridPath["混合解决"]
        HYBRID --> AGENT_DRAFT["AI 草拟回复"]
        AGENT_DRAFT --> QUEUE["人工审核队列"]
        QUEUE --> APPROVE{"是否批准？"}
        APPROVE -->|是| SEND
        APPROVE -->|编辑| EDIT["人工编辑"]
        EDIT --> SEND
    end
```

---

## 关键设计决策

### 1. 三级路由（自动 / 混合 / 升级）

**解答：** 并非所有工单都具有相同的复杂度与风险。我们将工单划分为三条处理路径：

| 路径 | 判定标准 | 示例 | 人工参与度 |
|------|----------|------|------------|
| **自动（Auto）** | 高置信度、低风险 | “我的订单到哪了？” | 无 |
| **混合（Hybrid）** | 中等置信度或中等风险 | “我要申请退款” | 审核 AI 草拟的回复 |
| **升级（Escalate）** | 法律纠纷、威胁、VIP 客户、低置信度 | “这就是欺诈” | 全程人工处理 |

### 2. 基于工具的事实查询解决，而非纯文本生成

**解答：** AI 本身并不“知道”订单在哪里，它必须调用 Order API 工具来查询。这对准确性至关重要：

```python
@tool
def get_order_status(order_id: str) -> dict:
    """Retrieve real-time order status from OMS."""
    order = oms_client.get_order(order_id)
    return {
        "status": order.status,
        "shipped_date": order.shipped_at,
        "estimated_delivery": order.eta,
        "tracking_url": order.tracking_url
    }
```

LLM 负责编排工具调用，但绝不凭空捏造数据。

### 3. 为什么发送前必须进行安全检查？

**解答：** 即使是自动解决路径的工单，也必须经过安全过滤器（Safety Filter）校验：

1. **承诺检测（Promise Detection）**：标记类似“我保证”或“我们将赔偿”的表述
2. **情感不匹配（Sentiment Mismatch）**：识别在客户愤怒时 AI 语气却显得过于愉悦的情况
3. **个人身份信息泄露（PII Leak）**：确保回复中不包含内部备注或其他客户的数据
4. **竞品提及（Competitor Mention）**：标记 AI 推荐竞争对手产品或服务的情况
5. **联系方式白名单（Contact Allowlist）**：草稿中出现的任何电话号码、URL 或支付链接都必须与经过验证的白名单匹配。2026 年 9 月，一名安全研究人员披露了一起钓鱼攻击活动，攻击者通过散布虚假的客服页面和 PDF，诱导 ChatGPT、Gemini 和 Google AI Overviews 展示航空公司及银行的诈骗客服电话；若客服机器人从开放网络或客户提供的文本中检索信息，就可能复现同样的钓鱼诱饵

---

## 升级转人工智能决策

最困难的部分在于判断**何时**应当升级转人工。我们采用基于多维信号的置信度评分机制：

```mermaid
flowchart LR
    subgraph Signals["置信度信号"]
        S1["意图置信度<br/>0.92"] --> COMBINE
        S2["情感得分<br/>负面"] --> COMBINE
        S3["客户等级<br/>VIP"] --> COMBINE
        S4["主题风险<br/>法律 = 高"] --> COMBINE
    end

    COMBINE["加权聚合"] --> SCORE{"最终得分"}
    SCORE -->|> 0.85| AUTO["自动解决"]
    SCORE -->|0.5 - 0.85| HYBRID["人工审核"]
    SCORE -->|< 0.5| ESCALATE["立即升级"]
```

**核心洞察：** 即使 VIP 客户提出的是简单问题，仍然会进入混合路径，因为在这类客户身上出错的代价更高。

---

## 多语言支持

无需维护 12 个独立模型，也无需借助翻译中转层，即可支持 12 种语言：

```mermaid
flowchart LR
    INPUT["客户消息<br/>西班牙语"] --> DETECT["语言检测"]
    DETECT --> PROCESS["原生处理<br/>多语言 LLM + 工具"]
    KB[("英文知识库<br/>多语言 Embedding")] --> PROCESS
    PROCESS --> RESPONSE["西班牙语回复"]
    PROCESS --> HANDOFF["面向人工客服的<br/>交接摘要"]
```

**为什么不先翻译成英文再翻译回去？**

该设计的早期版本曾以英文作为中转语言，以便只维护一套 Prompt 和一个知识库。如今的小型模型（GPT-6 Luna、Gemini 3.8 Flash、Claude Haiku 5.5）已经能够直接处理主流语言，因此翻译中转如今带来的成本反而高于节省的成本：每轮对话会多出两次模型调用、增加响应延迟，还会丢失语气细节——而升级转人工逻辑恰恰依赖语气来提取情感信号。知识库仍保留为英文，通过多语言 Embedding 模型（Cohere Embed 5 覆盖 100 多种语言）进行跨语言检索即可。仅在人工客服确实需要时才进行翻译，例如当接手的人工客服看不懂客户所用语言时，为其翻译交接摘要。务必在自己的评测集（Eval Set）上验证长尾语言的表现，因为系统在这 12 种语言上的质量并非完全一致。

---

## 人工中途接管（Human Takeover）

当人工客服中途接管对话时，他们需要获得完整的上下文信息：

```python
def handoff_to_human(conversation_id: str, agent_id: str):
    conversation = get_conversation(conversation_id)
    
    # 为人工客服生成摘要
    summary = llm.generate(f"""
    Summarize this conversation for a human agent:
    - Customer issue
    - What AI already tried
    - Why escalation happened
    
    Conversation:
    {conversation.messages}
    """)
    
    # 创建交接数据包
    return {
        "summary": summary,
        "customer_sentiment": conversation.sentiment,
        "attempted_solutions": conversation.tool_calls,
        "full_transcript": conversation.messages,
        "customer_tier": conversation.customer.tier
    }
```

应当将升级转人工的原因视为重要的产品数据，而不仅仅是路由数据。Anthropic 在其自身入站销售 Agent 的实践总结（2026 年 9 月 30 日，厂商自行披露）中提供了一个很有价值的参考：每段对话最终都会走向三种结局之一（直接结账下单、附带完整对话记录及转交原因说明移交销售代表，或给出简短的信息性答复），Anthropic 报告称需要人工介入的对话比例下降了约一半。在交接时刻记录转人工原因，正是让升级事件具备可分析性的关键。该实践总结中的两条经验可以直接迁移到本场景中：面向目标的指令效果优于冗长的细粒度规则清单，且对 Agent 的每一次修改都保存为一个版本，以便在需要时将新会话回指至早期版本。

---

## 成本分析

基于 2026 年 11 月公开标价；假设每张工单平均约 3 轮对话，每轮约 4K 输入 Token。

| 组件 | 单张工单成本 |
|------|--------------|
| 意图分类（GPT-6 Luna，每百万 Token $0.10 / $0.50） | $0.0001 |
| 工具调用（Order API、FAQ 检索） | $0.001 |
| 回复生成（GPT-6 Luna：3 × 4K 输入，每轮约 750 输出含推理过程） | $0.0023 |
| 安全检查（分类器加一次 GPT-6 Luna 校验） | $0.0005 |
| 交接摘要翻译（人工客服需要时） | $0.0005 |
| **平均总计** | **~$0.0044** |

在 60% 自动解决率下：**每解决一张工单成本约为 $0.007**，远低于 $0.05 的目标。在每月 200 万张工单的规模下，模型调用支出已不再是瓶颈（Token 费用低于 $10,000）。真正的成本大头在于升级转人工以及错误回答：哪怕只做出一次错误的退款承诺，其损失就可能超过一整月的意图分类费用（约 $200）。与其继续压榨自动路径的成本，不如把预算空间用于为混合路径的回复草稿配置更强的模型（例如每百万 Token $2 / $10 档位的 Claude Sonnet 5.5 或 GPT-6 Sol）。

---

## 面试追问环节

**问：如果 AI 一直在道歉，但始终没有真正帮到客户怎么办？**

答：我们跟踪的是“解决有效性（Resolution Effectiveness）”，而不仅仅是“已发送回复”。如果客户在 24 小时内就同一问题再次回复，该工单会被标记为“未解决”，且对应的 AI 应答模式会被标出供人工复查。我们还会每周运行一次分析：“哪些话术与客户的后续追问存在相关性？”

**问：如果客户坚持要求与人工客服对话，该如何处理？**

答：一旦检测到明确的转人工请求短语（例如“找人工客服”、“找主管说话”），无论置信度得分如何，系统都会立即触发人工交接。我们绝不与用户的升级请求争辩。

**问：如果遇到试图越狱（Jailbreak）客服 AI 的客户该怎么办？**

答：采用输入清洗（Input Sanitization）配合严格限定作用域的工具设计。应当假设系统提示词（System Prompt）终究可能会泄露——因为对工具输出进行摘要本质上仍属于自由文本生成——因此绝不要在其中放入任何机密信息。真正的安全防线在于：所有工具的作用域都被严格限制在已认证的当前客户范围内（例如订单查询工具只能读取该客户自己的订单），且退款或账户变更操作必须经过混合路径审批；这样即使越狱成功，攻击者得到的也只是几句文本输出，而无法触发实际业务操作。系统提示词本身保持高度聚焦以保障回答质量：“你负责为 [公司名称] 处理订单相关问题，不得讨论其他话题。”

---

## 面试核心要点总结

1. **分层路由在自动化与风险之间取得平衡**：并非每一张工单都应该被自动解决
2. **基于工具的事实锚定（Grounding）防止幻觉（Hallucination）**：AI 负责检索事实，而不是凭空生成事实
3. **置信度是多维度的**：由意图清晰度 + 情感倾向 + 客户等级 + 主题风险共同构成
4. **人工交接需要上下文**：提供精炼摘要，而不要只把整段对话记录直接倾倒过去
5. **升级原因就是产品反馈**：记录每一次人工交接的发生原因，并按频次从高到低逐项攻克首要原因

---

*相关章节：[人机协同（Human-in-the-Loop）模式](../07-agentic-systems/08-human-in-the-loop-patterns.md)、[Guardrails 实现](../13-reliability-and-safety/01-guardrails.md)*
