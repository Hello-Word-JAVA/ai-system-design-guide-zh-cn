# 案例研究：AI 驱动的推荐引擎

## 问题背景

一个拥有 **5000 万用户** 的流媒体平台需要构建一套推荐系统，将协同过滤（Collaborative Filtering）与 LLM 生成的推荐理由结合起来：“因为你喜欢《盗梦空间》，你可能会喜欢《信条》，它同样拥有烧脑的时间机制。”

**面试中给出的约束条件：**
- 实时推荐（p95 延迟低于 200ms）
- 必须解释每一条推荐的理由
- 针对新用户的冷启动（Cold-Start）处理
- 隐私保护：不能在用户之间泄露观看历史
- 日活跃用户：500 万，每位用户每天查看 10+ 组推荐

---

## 面试问题

> “设计一个能够大规模推荐电影，并用自然语言解释推荐理由的系统。”

---

## 解决方案架构

```mermaid
flowchart TB
    subgraph Offline["离线流水线（每日）"]
        HISTORY[(观看历史)] --> EMBED["用户 Embedding<br/>矩阵分解"]
        CATALOG[(内容目录)] --> CONTENT_EMBED[内容 Embedding]
        EMBED --> CANDIDATES["候选集生成<br/>ANN 索引"]
    end

    subgraph Online["在线服务（实时）"]
        USER[用户请求] --> FETCH[获取用户 Embedding]
        FETCH --> ANN["ANN 检索<br/>Top 100 候选"]
        ANN --> RERANK["重排序器 (Reranker)<br/>Cross-Encoder"]
        RERANK --> TOP10[Top 10 结果]
    end

    subgraph Explain["解释生成"]
        TOP10 --> BATCH[批量解释请求]
        BATCH --> LLM["GPT-6 Luna<br/>缓存解释"]
        LLM --> RESPONSE[推荐结果 + 推荐理由]
    end
```

---

## 关键设计决策

### 1. 为什么不直接全流程使用 LLM？

**解答：** 规模经济性与延迟约束。用 LLM 进行排序意味着每组推荐都需要一次调用：500 万日活跃用户 × 10 组 = 每天 5000 万次调用，每次调用需携带用户的历史记录以及约 100 条候选内容描述（按 15K 输入 Token 计算）。即使使用 GPT-6 Luna（每 100 万 Token $0.10/$0.50）这样的小模型，每次调用成本也约为 $0.0016，即每天约 $80K；而且 15K Token 的预填充（Prefill）无法满足 200ms 的 p95 延迟要求。因此我们采用如下分工：

| 组件 | 职责 | 每用户每日成本 |
|------|------|----------------|
| Embedding 查找 | 获取预计算向量 | $0.00001 |
| ANN 检索 | 召回候选集 | $0.0001 |
| Cross-Encoder 重排序 | 对 Top 100 候选打分 | $0.001 |
| LLM 推荐解释 | 每天 100 条解释，95% 命中缓存，GPT-6 Luna 每次未命中约 500 输入 + 40 输出 Token | $0.0004 |
| **总计** | | **~$0.0015** |

LLM 仅用于生成最终的推荐解释，而不直接参与排序本身。在小模型配合 95% 缓存命中率的情况下，推荐解释不再是最大的成本项，Cross-Encoder 才是。500 万日活跃用户每天的总成本约为 $7.5K。

### 2. 推荐解释缓存

**解答：** 大多数推荐解释都可以缓存。“因为你看过《盗梦空间》”这条理由适用于成千上万的用户。我们在 `(content_pair, reason_type)` 粒度上缓存推荐解释：

```python
cache_key = f"{source_movie}:{target_movie}:{reason_type}"
# 示例："inception:tenet:time_mechanics"

explanation = cache.get(cache_key)
if not explanation:
    explanation = generate_explanation(source_movie, target_movie, reason_type)
    cache.set(cache_key, explanation, ttl=86400)
```

缓存命中率：预热后可达 85% 以上。通过 Batch 或 Flex 层级（GPT-6 Luna 按标准价格的 5 折计费）离线为新内容对预生成解释，正是将命中率提升至延迟预算所需的 95% 的关键所在。

### 3. 冷启动处理

**解答：** 新用户没有可用于协同过滤的历史记录。我们采用**混合方案（Hybrid Approach）**：

```mermaid
flowchart LR
    NEW_USER[新用户] --> CHECK{是否有历史记录？}
    CHECK -->|否| CONTENT["基于内容<br/>偏好问卷"]
    CHECK -->|是，少于 10 条| HYBRID["混合模式：<br/>内容 + 协同过滤"]
    CHECK -->|是，超过 10 条| COLLAB["完整协同过滤<br/>(Collaborative Filtering)"]
    
    CONTENT --> RECS[推荐结果]
    HYBRID --> RECS
    COLLAB --> RECS
```

---

## 个性化推荐解释的挑战

推荐解释必须让人感觉具有个性化，而不是千篇一律：

**反例：** “《信条》是一部热门惊悚片。”
**正例：** “因为你喜欢《盗梦空间》烧脑的剧情，《信条》也由同一位导演执导，提供了相似的时间操控谜题。”

我们通过在 Prompt 中注入用户上下文来实现这一点：

```python
prompt = f"""
Generate a 1-sentence explanation for why this user would enjoy {target_movie}.

User context:
- Recently watched: {recent_movies}
- Preferred genres: {genres}
- Dislikes: {dislikes}

Source movie that triggered this recommendation: {source_movie}
Reason category: {reason_type}

Explanation:
"""
```

需要注意这与内容对级别（pair-level）缓存之间的张力：缓存文本中不能提及该用户的其他观看片名。个性化是通过从用户自己的近期观看历史中选择源电影（source movie）来实现的（源电影本身是缓存键的一部分）。像上面 Prompt 这样针对单个用户的措辞，仅用于高价值展示位，且**绝不写入共享的内容对缓存**：一条包含某位用户近期观看记录的缓存语句如果被提供给所有命中该键的其他用户，就会违反隐私约束。这类内容要么按用户粒度缓存，要么干脆不缓存。

---

## 延迟预算

| 阶段 | 目标 | 实际 p95 |
|------|------|----------|
| 用户 Embedding 查找 | 5ms | 3ms |
| ANN 检索（Top 100） | 20ms | 15ms |
| Cross-Encoder 重排序 | 50ms | 45ms |
| LLM 解释（命中缓存） | 10ms | 8ms |
| LLM 解释（缓存未命中） | 500ms | 450ms |
| **总计（缓存命中）** | **85ms** | **71ms** |
| **总计（缓存未命中）** | **575ms** | **513ms** |

为满足 200ms 的 p95 目标，我们确保推荐解释达到 95% 以上的缓存命中率，并为新内容对异步生成解释。

---

## 面试追问

**Q：如何防止 LLM 编造关于电影的事实（产生幻觉）？**

A：LLM 会接收每部电影的结构化事实表（包括导演、演员、主题、奖项）作为上下文，并且只能使用该事实表中的信息。同时，我们还设有后置生成校验器（post-generation validator），对照目录元数据校验生成内容中的事实陈述。

**Q：如果用户的兴趣品味变化很快怎么办？**

A：我们采用**时间衰减加权的 Embedding 更新（recency-weighted embedding update）**策略。近期观看记录的权重是早期观看记录的 3 倍。为了保证实时响应能力，我们还维护一个“会话 Embedding（session embedding）”来捕捉当前会话内的行为，并将其与历史 Embedding 融合。

**Q：如何对推荐算法进行 A/B 测试？**

A：我们对 user_id 进行哈希，以将用户一致地分配到各个实验分桶（experiment bucket）中。每个分桶可以采用不同的候选召回、排序或解释策略。我们按分桶追踪用户参与度指标（点击率、观看时长、跳过率）。

---

## 面试核心要点

1. **LLM 用于生成解释，而非排序**：使用传统机器学习解决规模问题，用 LLM 实现个性化表达
2. **积极缓存**：内容对级别的推荐解释可在用户之间复用
3. **冷启动是一个连续谱**：新用户 → 基于内容；少量历史 → 混合模式；完整历史 → 协同过滤
4. **延迟预算决定缓存命中率目标**：围绕延迟 SLA 来设计缓存体系

---

*相关章节：[语义缓存](../08-memory-and-state/05-semantic-caching.md)、[成本优化](../04-inference-optimization/07-cost-optimization-playbook.md)*
