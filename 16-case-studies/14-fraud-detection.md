# 案例研究：实时欺诈检测

## 业务问题

一家支付处理机构每天处理 **1000 万笔交易**。他们需要实时检测欺诈交易，在交易完成前将其拦截，同时尽量降低误报率（False Positive Rate），避免令正常客户感到受挫。

**面试中给出的约束条件：**
- 决策延迟：100ms 以内
- 误报率：低于 0.1%（千分之一）
- 必须能够解释交易被标记的原因
- 监管要求保留 7 年的审计追踪记录（Audit Trail）
- 欺诈模式持续演变

---

## 面试问题

> “请设计一个系统，能够在 100ms 内决定对一笔信用卡交易予以通过、拒绝或升级处理，并能够解释该决策的原因。”

---

## 解决方案架构

```mermaid
flowchart TB
    subgraph Realtime["实时决策 (< 100ms)"]
        TXN[交易] --> FEATURES[特征提取]
        FEATURES --> ML["ML 集成模型<br/>XGBoost + 神经网络"]
        ML --> SCORE{欺诈评分}
        SCORE -->|< 0.3| APPROVE[通过]
        SCORE -->|0.3 - 0.7| ESCALATE[升级至规则引擎]
        SCORE -->|> 0.7| REJECT[拒绝 + 告警]
    end

    subgraph Rules["基于规则的升级处理"]
        ESCALATE --> RULES["业务规则<br/>频次、地理位置"]
        RULES --> DECISION[最终决策]
    end

    subgraph Explain["解释层（异步，脱离 100ms 主路径）"]
        REJECT --> LLM["GPT-6 Luna<br/>解释决策"]
        LLM --> REASON[可读性原因说明]
    end

    subgraph Learn["持续学习"]
        DECISION --> FEEDBACK[(反馈数据库)]
        FEEDBACK --> RETRAIN[每周模型重训]
        RETRAIN --> ML
    end
```

---

## 关键设计决策

### 1. 为什么采用 ML + 规则，而不是纯 ML？

**回答：** 纯 ML 模型是黑盒。监管机构在发生争议时要求提供可解释的决策依据。我们使用 ML 进行风险评分，再通过透明的规则做出最终决策：

| 层级 | 作用 | 速度 | 可解释性 |
|-------|------|-------|----------------|
| ML 集成模型 | 捕获复杂模式 | 10ms | 低 |
| 业务规则 | 编码已知欺诈类型 | 5ms | 高 |
| 两者结合 | 兼顾双方优势 | 15ms | 中高 |

规则示例：“若 1 小时内在不同国家/地区发生 5 笔及以上交易，则直接拦截”，这种规则对监管机构而言具有清晰的可解释性。

### 2. 三向决策：通过 / 升级处理 / 拒绝

**回答：** 非黑即白的二元通过/拒绝过于生硬。“灰色地带”（评分在 0.3–0.7 之间）会进入基于规则的升级处理，或在涉及大额交易时转交人工审核：

```python
def decide(transaction, fraud_score):
    if fraud_score < 0.3:
        return "APPROVE", None
    elif fraud_score > 0.7:
        # 立即返回决策结果；文字解释在热路径之外异步生成
        enqueue_explanation(transaction, fraud_score)
        return "REJECT", "Model score above threshold"
    else:
        # 灰色地带：应用业务规则
        if check_velocity_rules(transaction):
            return "REJECT", "Velocity limit exceeded"
        if check_geography_rules(transaction):
            return "ESCALATE", "Unusual location"
        return "APPROVE", None
```

### 3. 为什么使用 LLM 生成解释，而不是 SHAP/LIME？

**回答：** SHAP 值只能告诉你“特征 X 对评分贡献了 0.3”。而客户和监管机构希望看到的是：“这笔交易被标记，是因为它来自您从未访问过的一个国家/地区的新设备，且交易金额是您日常消费的 10 倍。”

我们将特征重要性（Feature Importance）作为输入来生成自然语言解释。LLM 调用绝不放在 100ms 的决策链路内部：系统先返回带有原因码的决策结果，随后基于记录下来的特征异步生成面向持卡人的说明（像 GPT-6 Luna 这样的小模型，成本仅为每 100 万 Tokens $0.10/$0.50，速度够快且成本低到足以为每笔拒付交易生成解释）：

```python
prompt = f"""
Explain why this transaction was flagged as potentially fraudulent.

Transaction details:
- Amount: ${amount}
- Merchant: {merchant}
- Location: {location}
- Device: {device}

Top contributing factors:
1. {factors[0]['feature']}: {factors[0]['contribution']}
2. {factors[1]['feature']}: {factors[1]['contribution']}
3. {factors[2]['feature']}: {factors[2]['contribution']}

Write a 2-sentence explanation for the cardholder.
"""
```

后置校验（Post-Check）会拦截任何引用了输入列表之外因素的解释，并回退到模板化的原因说明，因为在交易争议中，编造出来的原因比通用说明后果更严重。

---

## 面向低延迟的特征工程

100ms 的延迟预算意味着特征必须预先计算好：

```mermaid
flowchart LR
    subgraph Precomputed["预计算（按天/按小时）"]
        BATCH[批处理流水线] --> PROFILE[用户画像]
        BATCH --> MERCHANT[商户风险评分]
        BATCH --> PATTERNS[消费模式]
    end

    subgraph Realtime["实时计算（逐笔交易）"]
        TXN[交易] --> VELOCITY["频次特征<br/>Redis 计数器"]
        TXN --> DEVICE["设备指纹<br/>缓存查询"]
        TXN --> GEO["地理位置<br/>IP → 国家/地区"]
    end

    PROFILE --> COMBINE[特征合并]
    VELOCITY --> COMBINE
    DEVICE --> COMBINE
    GEO --> COMBINE
    COMBINE --> MODEL[ML 模型]
```

**核心洞察：** 用户画像（平均消费额、常用商户、常驻地理位置）全部在离线阶段计算。实时阶段只补充与当前交易相关的特征。

---

## 应对不断演变的欺诈模式

欺诈分子会不断适应和演变。上个月的模型往往会漏掉这个月的新型攻击。

```mermaid
flowchart TB
    subgraph Monitor["持续监控"]
        LIVE[线上实时交易] --> COMPARE["对比预测结果<br/>与实际欺诈报告"]
        COMPARE --> DRIFT{检测到漂移?}
    end

    subgraph Respond["响应处置"]
        DRIFT -->|是| ALERT[向团队告警]
        DRIFT -->|是| FALLBACK[提高规则权重]
        ALERT --> INVESTIGATE[排查攻击模式]
        INVESTIGATE --> NEW_RULE[部署应急规则]
        INVESTIGATE --> RETRAIN[触发模型重训]
    end
```

**应急规则**可以在几分钟内部署上线（只需一次配置更新）。模型重训虽然需要数天时间，但能够捕捉到更加隐蔽复杂的模式。

---

## 面试追问环节

**Q：如何应对模型延迟尖刺？**

A：我们设有一套**降级栈（Fallback Stack）**。如果 ML 模型在 50ms 内未响应，系统就会降级为仅基于规则的评分。规则集覆盖了最常见的欺诈模式。如果所有系统都变慢，对于 $10 以下的小额交易，我们还会采用“默认通过”策略。

**Q：如何应对协同欺诈攻击？**

A：我们维护全局频次计数器（Global Velocity Counters），而不仅仅是按单用户统计。如果在 1 分钟内观测到来自不同银行卡的 100 笔交易流向同一个冷门商户，即使每笔交易单独看起来都很正常，也会触发商户级别的拦截。

**Q：如何在反欺诈与客户体验之间取得平衡？**

A：我们追踪“误拒率（Insult Rate）”指标：即正常客户被拦截的比例。每个产品团队都有一个误拒预算。如果欺诈模型的误拒率超出预算，系统会自动放宽阈值并向团队告警。宁可接受略微增加的欺诈损失，也不要激怒忠诚客户。

---

## 面试核心要点

1. **ML 负责评分，规则负责可解释性**：在强监管领域将两者结合
2. **三向决策降低误报率**：让灰色地带接受额外审查
3. **尽可能预计算一切特征**：实时延迟预算只留给特征合并与推理
4. **持续重训至关重要**：欺诈模式每周都在演变

---

*相关章节：[评估与可观测性](../14-evaluation-and-observability/)、[可靠性模式](../13-reliability-and-safety/03-reliability-patterns.md)*
