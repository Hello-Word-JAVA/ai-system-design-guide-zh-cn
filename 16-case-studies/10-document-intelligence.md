# 案例研究：文档智能（Document Intelligence）流水线

## 问题描述

一家法律科技公司需要**每月处理 50,000 份合同**，抽取关键条款（当事方、日期、义务、终止条款）并将其加载到可搜索的数据库中。

**面试中给出的约束条件：**
- 文档页数范围为 2 到 200 页
- 混合包含扫描版 PDF 和原生数字版 PDF
- 多语言支持（英语、德语、法语、西班牙语）
- 抽取准确率：关键字段达到 95% 以上
- 成本目标：每份文档低于 $0.50

---

## 面试问题

> “请设计一条流水线，接收一份 100 页的合同 PDF，并将当事方、生效日期、终止条件和付款条款等结构化数据抽取为 JSON。”

---

## 解决方案架构

```mermaid
flowchart TB
    subgraph Intake["文档接入"]
        PDF[合同 PDF] --> CLASSIFY{原生还是扫描件？}
        CLASSIFY -->|原生| PARSE[PyMuPDF 解析器]
        CLASSIFY -->|扫描件| OCR["解析 VLM<br/>全部扫描页"]
        OCR -->|"疑难页面：印章、<br/>手写批注、破损表格"| VLM["前沿 VLM<br/>Gemini 3.8 Flash"]
    end

    subgraph Structure["结构恢复（Structure Recovery）"]
        PARSE --> MARKDOWN[Markdown 转换]
        OCR --> MARKDOWN
        VLM --> MARKDOWN
        MARKDOWN --> SECTION["章节检测<br/>标题、条款"]
    end

    subgraph Extract["抽取层"]
        SECTION --> PARALLEL{{"并行抽取器"}}
        PARALLEL --> E1[当事方抽取器]
        PARALLEL --> E2[日期抽取器]
        PARALLEL --> E3[义务抽取器]
        PARALLEL --> E4[终止条款抽取器]
    end

    subgraph Validate["校验层"]
        E1 --> MERGE[合并结果]
        E2 --> MERGE
        E3 --> MERGE
        E4 --> MERGE
        MERGE --> VALIDATE[跨字段校验]
        VALIDATE --> OUTPUT[结构化 JSON]
    end
```

---

## 关键设计决策

### 1. 分层解析（Tiered Parsing）：全部页面使用解析 VLM，疑难页面升级前沿 VLM

**解答：** 扫描合同通常包含印章、手写批注以及复杂版面（表格、多栏排版）。传统 OCR（Tesseract）会产生错乱的输出。视觉语言模型（VLM）能够“看到”版面结构，并生成保留表格的整洁 Markdown。到 2026 年，技术选型已不再是传统 OCR 与前沿大模型之间的二选一：专用解析 VLM 处于两者之间，能够返回阅读顺序（Reading Order）和边界框（Bounding Box），且调用成本仅前沿模型的一小部分。

| 方法 | 100 页扫描合同表现 | 每 100 页成本 | 基准测试信号 |
|------|-------------------|--------------|--------------|
| Tesseract | 噪点多、表格破损 | ~$0.02（CPU） | 版面解析缺乏竞争力 |
| AWS Textract | 文本质量较好，但复杂版面仍较吃力 | ~$0.15 | ParseBench 53.3（Cohere 运行） |
| 通过 API 调用解析 VLM（Cohere parse-v5.0） | 带 HTML 表格的 Markdown，或带边界框的内容块 | $0.15（每 1,000 页 $1.50） | ParseBench 79.2（厂商自行运行） |
| 自托管解析 VLM（MinerU 4.0、PaddleOCR-VL、NVIDIA Nemotron 3.5 Parse） | 阅读顺序、版面类别、边界框 | 仅 GPU 算力耗时成本 | Nemotron 3.5 Parse（2026 年 10 月 17 日发布，约 0.63B 参数，OpenMDW-1.1 协议）：ParseBench 单次遍历 72.74、三次遍历 75.20，对比 Nemotron Parse 2.0 的 63.91（NVIDIA 运行，与 Cohere 的评测运行器不同，因此不可与上行直接横向对比）；另可参考 OmniDocBench v1.6 与 olmOCR-Bench；需逐一核查开源协议（例如 jina-ocr-v1 采用 CC BY-NC 协议） |
| 前沿 VLM（Gemini 3.8 Flash） | 整洁的 Markdown；针对印章与手写内容最强的兜底方案 | 推广期约 ~$0.43，2027 年 1 月 1 日起约 ~$0.86 | 前沿 VLM 的 ParseBench 成绩：GPT-5.5 84.4，Gemini 3.5 Flash 81.8（Cohere 运行；3.8 Flash 未列入） |

上表中前沿 VLM 一行沿用了[OCR 与版面分析章节](../10-document-processing/01-ocr-and-layout.md#cost-and-latency-tradeoffs)的同款单页估算假设：在计入推理 Token（reasoning tokens）之前，每页约消耗 1.7K 输入 Token（页面图像加 Prompt）和约 800 输出 Token。即便按推广期价格计算，若将一份 100 页扫描件的每一页都交由 Gemini 3.8 Flash 处理，在尚未进入字段抽取阶段前就会几乎耗尽全部 $0.50 预算；而按 2027 年 1 月的目录价格则会直接超支。因此流水线采用路由策略：所有扫描页面先经过解析 VLM，仅约 15% 返回低置信度或未通过版面校验（印章、手写批注、破损表格）的页面才会升级至前沿 VLM。MinerU 4.0 将相同理念内置于其解析器中，提供四个质量档位，涵盖从原生数字 PDF 的无模型抽取，直到面向疑难文档的“advanced（高级）”档位。除自托管行中由 NVIDIA 运行的 Nemotron 数据外，本文其余所有 ParseBench 数值均来自 Cohere 的发布博文（厂商自测），因此建议将前沿 VLM 与 Cohere Parse 之间 3 至 5 分的差距仅视作参考指标，并在你自己的实际合同数据集上重新评测。Nemotron 3.5 Parse 还为路由器提供了一个可调旋钮：通过单次、两次或三次遍历（single/double/triple pass）以 GPU 耗时换取准确率，且 Docling 自 v2.141.0 起已原生支持该特性。

解析器工作节点（Parser workers）不仅是一笔成本项，更是潜在的攻击面。Reducto 自托管版本 v1.12.21（2026 年 10 月 29 日）曾发布安全公告：在 Pod 能够访问云实例元数据服务的节点上，使用 LibreOffice 解析不受信任的 Office 文件可能会越权获取到节点的实例角色。运行解析器工作节点时，务必禁用元数据访问（将 IMDSv2 跳数限制设为 1，或在命名空间级别屏蔽 169.254.169.254）且不赋予节点角色，因为流水线中的每一份合同都属于不受信任的输入。

### 2. 并行抽取器（Parallel Extractors）vs 单次全量抽取（Single-Pass）

**解答：** 使用单个 Prompt 一次性请求抽取所有字段，效果远不如拆分为多个专用抽取器。每个抽取器都拥有高度聚焦的 Prompt 与 Schema：

```python
parties_schema = {
    "type": "object",
    "properties": {
        "party_a": {"type": "object", "properties": {
            "name": {"type": "string"},
            "role": {"type": "string"},
            "address": {"type": "string"}
        }},
        "party_b": {"type": "object", "properties": {...}}
    }
}

# 每个抽取器并行运行
async def extract_all(document: str):
    results = await asyncio.gather(
        extract_parties(document, parties_schema),
        extract_dates(document, dates_schema),
        extract_obligations(document, obligations_schema),
        extract_termination(document, termination_schema)
    )
    return merge_results(results)
```

### 3. 跨字段校验（Cross-Field Validation）

**解答：** 抽取错误往往会通过字段间的不一致暴露出来：
- 如果 `effective_date` 晚于 `termination_date`，则说明存在错误
- 如果 `party_a` 的名称出现在 `obligations` 中但拼写不一致，则标记为待复核
- 如果抽取到了 `payment_amount` 但 `payment_frequency` 为 null，则属于抽取不完整

---

## 处理 200 页超长文档

上下文窗口（Context Window）挑战：

```mermaid
flowchart LR
    subgraph Chunking["智能分块"]
        DOC[200 页合同] --> DETECT[章节检测器]
        DETECT --> SECTIONS["逻辑章节<br/>序言、条款、附件"]
    end

    subgraph Process["选择性处理"]
        SECTIONS --> FILTER{是否相关章节？}
        FILTER -->|是| EXTRACT[抽取字段]
        FILTER -->|否| SKIP["跳过 / 存储引用"]
    end

    subgraph Merge["结果组装"]
        EXTRACT --> RESULTS[局部结果]
        SKIP --> REFS[章节引用]
        RESULTS --> FINAL[最终 JSON]
        REFS --> FINAL
    end
```

**核心洞察：** 并非所有 200 页都包含可抽取字段。附件（Exhibits，随附的原始文档）只需作为引用存储，无需深入处理。“条款与条件（Terms and Conditions）”章节通常占整份文档的 80%，但涵盖了绝大多数关键字段。

---

## 多语言处理

德语合同的文档结构与英语合同有所不同。我们为不同语言维护专门的抽取器：

```python
EXTRACTORS = {
    "en": {
        "parties": EnglishPartiesExtractor(),
        "dates": StandardDatesExtractor(),
        "termination": EnglishTerminationExtractor()
    },
    "de": {
        "parties": GermanPartiesExtractor(),  # 处理 "GmbH"、"AG" 等模式
        "dates": GermanDatesExtractor(),       # DD.MM.YYYY 格式
        "termination": GermanTerminationExtractor()  # "Kündigung"（解约/终止）模式
    }
}
```

---

## 成本拆解

基于 2026 年 11 月定价，其中 Gemini 3.8 Flash 按其 2027 年 1 月 1 日生效的目录价计算。

| 阶段 | 每 100 页文档成本 |
|------|------------------|
| 解析（仅扫描件）：全部页面使用解析 VLM（$0.15）加约 15 个疑难页面使用 Gemini 3.8 Flash（约 $0.13） | $0.28 |
| 章节检测（GPT-6 Luna，约 50K 输入 Token） | $0.01 |
| 字段抽取（在 GPT-6 Luna 上 4 路并行；约 10% 文档的低置信度字段会升级至 $2 / $10 价格档的模型） | $0.03 |
| 校验 | $0.01 |
| **总计（扫描件）** | **$0.33** |
| **总计（原生 PDF）** | **$0.05** |

平均成本（60% 原生 PDF，40% 扫描件）：**每份文档约 $0.16**（低于 $0.50 目标）。扫描件路径的成本约为原生路径的 6.5 倍，且绝大部分开销集中在解析阶段，因此成本最低的优化杠杆就是尽可能直接从源系统获取原生 PDF。

---

## 面试追问环节

**Q：如果抽取置信度很低怎么办？**

A：我们会为每个字段输出置信度（Confidence）评分，低于 0.8 的字段会被标记为人工复核（Human Review）。UI 会展示一个“复核队列（review queue）”，人工只需校验不确定的字段，而无需通读整份文档，从而将每份文档的平均人工耗时降至 30 秒。此外，每个抽取字段都会附带其原文位置信息（页码加上解析器的块 ID 与边界框），因此复核人员可以直接看到高亮显示的条款，而不必逐页查找。现代解析器已原生支持直接输出这类定位信息；例如，MinerU 4.0 就能返回专用于可验证引用的稳定页码和块级引用。

**Q：如何处理采用非标准版面的合同？**

A：我们维护了一个包含已知合同模板的“版面库（layout library）”。章节检测器会首先尝试与已知模板进行匹配；若未命中，则回退到启发式检测（寻找编号章节、全大写标题等特征）。未知版面会被标记出来，并在人工复核后纳入版面库。

**Q：如果关键条款定义在附件（Exhibits）中该如何处理？**

A：我们会检测交叉引用（例如“如附件 A 中所定义”）并加以解析。当正文引用某项附件时，抽取 Prompt 会将对应的附件内容一并纳入上下文，从而避免答案位于附件时出现抽取结果为“null”的情况。

---

## 面试核心要点

1. **按页面难度分层路由**：在版面理解上解析 VLM 优于传统 OCR，且仅疑难页面需要调用前沿 VLM
2. **在结构化抽取任务中，并行专用抽取器优于单次全量抽取**
3. **跨字段校验**可在数据入库前拦截抽取错误
4. **并非所有页面都需要处理**：检测相关章节，跳过无需抽取的附件

---

*相关章节：[OCR 与版面分析](../10-document-processing/01-ocr-and-layout.md)、[结构化生成](../05-prompting-and-context/06-structured-generation.md)*
