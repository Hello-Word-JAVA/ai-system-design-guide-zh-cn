# 多模态 RAG

多模态 RAG（Multi-Modal RAG）将检索增强生成（Retrieval-Augmented Generation，RAG）从纯文本扩展到图像、表格、图表、音频以及混合版式文档的处理。如今，生产系统已普遍需要摄取包含架构图、幻灯片、扫描发票以及以视觉布局*承载核心语义*的科研论文在内的 PDF 文档。当前主要有三种主流架构：先生成描述再索引（caption-and-index）、统一视觉-文本 Embedding（如 Cohere Embed 5、Voyage-Multimodal-3.5、Gemini Embedding 2），以及基于延迟交互（Late Interaction）的“整页即图像”（page-as-image）方案（如 ColPali、ColQwen2.5、ColNomic）。随着模型能够自主选择观看哪些片段而不必对每一帧进行采样，视频也成为最新拥有独立成本模型的模态。

## 目录

- [为何纯文本 RAG 会失效](#why-text-only-rag-fails)
- [架构模式](#architecture-patterns)
- [多模态 Embedding 策略](#multi-modal-embedding-strategies)
- [用于文档理解的视觉语言模型](#vision-language-models-for-document-understanding)
- [ColPali 与基于视觉的检索](#colpali-and-vision-based-retrieval)
- [表格提取与结构化数据检索](#table-extraction-and-structured-data-retrieval)
- [图表与示意图理解](#chart-and-diagram-understanding)
- [视频处理：固定采样 vs 智能体处理](#video-fixed-sampling-vs-agentic-processing)
- [生产级架构](#production-architecture)
- [实现示例](#implementation-example)
- [系统设计面试视角](#system-design-interview-angle)
- [参考资料](#references)

---

## 为何纯文本 RAG 会失效 <a id="why-text-only-rag-fails"></a>

传统的 RAG 流水线将文档解析为文本分块（chunk），对其进行向量化，并针对文本查询执行检索。这在真实世界的文档上会失效：

| 文档元素 | 纯文本 RAG 的表现 | 实际丢失的信息 |
|-----------------|----------------------|------------------------|
| **柱状图（Bar Chart）** | 仅提取出坐标轴标签 | 趋势、对比关系、数值量级 |
| **架构图（Architecture Diagram）** | 完全遗漏 | 组件关系、数据流向 |
| **表格（Table）** | 展平后的行丢失了结构信息 | 行列关联关系、表头 |
| **信息图（Infographic）** | 仅捕获到零散的文本碎片 | 视觉层级、空间分组 |
| **带图注的照片（Photo with Caption）** | 仅获取图注，丢失图像本身 | 视觉证据、空间上下文 |

**现实情况**：企业文档中有 40%–60% 为非文本内容。一份财务报告的价值在于其图表；一篇医学论文的核心发现在于其配图。忽视视觉内容，就意味着忽视了绝大部分知识。

---

## 架构模式 <a id="architecture-patterns"></a>

多模态 RAG 有三种主流架构模式，各自具有不同的权衡：

### 模式 1：统一向量空间（Unified Embedding Space）

```
                      共享向量空间
                     +-------------------+
  文本  --> 编码器   |  [0.2, 0.8, ...] |
  图像  --> 编码器   |  [0.3, 0.7, ...] |  --> 单一索引 --> 检索
  表格  --> 编码器   |  [0.1, 0.9, ...] |
                     +-------------------+

  查询 "show revenue trends" --> 编码 --> 跨所有模态寻找最近邻
```

- **实现方式**：针对自然图像使用 CLIP 或 SigLIP 等模型，或针对文档页面、幻灯片和屏幕截图使用文档级多模态 Embedder（Cohere Embed 5、Gemini Embedding 2、Voyage Multimodal），将文本与图像投影到同一个向量空间中。
- **优点**：单一索引、单次查询、检索逻辑简单。
- **缺点**：不同模态的 Embedding 质量存在差异；表格需要进行序列化处理。

### 模式 2：按模态独立检索 + 融合（Modality-Specific Retrieval with Fusion）

```
  查询 --> +----> 文本索引    --> Top-K 文本分块
           |
           +----> 图像索引    --> Top-K 图像
           |
           +----> 表格索引    --> Top-K 表格
           |
           v
       融合 / 重排层（Fusion / Reranking Layer） --> 合并后的 Top-K --> VLM 生成器
```

- **实现方式**：为每种模态分别维护独立的 Embedding 与索引。通过 Reranker 或倒数排名融合（Reciprocal Rank Fusion，RRF）合并检索结果。
- **优点**：每种模态都能使用各自领域的最佳 Embedding 模型；可以独立调优每个检索器。
- **缺点**：基础设施复杂度更高；融合逻辑实现起来并不简单。

### 模式 3：视觉优先（整页即图像 / Page-as-Image）

```
  文档页面 --> 截图/渲染 --> 视觉编码器 --> 多向量索引
                                |
  查询 -------> 文本编码器 -----+---> 延迟交互评分（Late Interaction Score）
                                      --> 检索 Top 页面
```

- **实现方式**：将每一页文档直接视作一张图像。使用视觉语言模型（Vision-Language Model，VLM，例如 ColPali）生成图像块级别（patch-level）的 Embedding，并通过延迟交互（MaxSim）进行打分。
- **优点**：无需 OCR、无需版面解析、无需表格提取流水线，且支持端到端训练。
- **缺点**：索引阶段算力开销更高；丢失细粒度的精确文本检索能力。

**选型建议**：在以文档为主的场景中，模式 3（视觉优先）正在迅速普及。而当你同时需要精确文本检索与视觉检索时，模式 2 依然是生产环境中的主力架构。

---

## 多模态 Embedding 策略 <a id="multi-modal-embedding-strategies"></a>

### CLIP（对比语言-图像预训练，Contrastive Language-Image Pretraining）

最早的双编码器（dual-encoder）架构，将文本和图像映射到共享的 512/768 维向量空间。

- **优势**：生态极其庞大、原理成熟、拥有大量微调变体。
- **劣势**：相较于自然照片，在文档类图像（图表、表格）上的表现较弱。对比损失（contrastive loss）要求极大的批大小（batch size）。

### SigLIP / SigLIP 2

用 Sigmoid 损失替代 CLIP 的 Softmax 交叉熵损失，使每个图文对可以独立评估。

- **SigLIP 2（2025）**：加入了图像描述解码器（captioning decoder）、自蒸馏（self-distillation）与掩码预测（masked prediction）。基于跨越 109 种语言的 100 亿以上图像训练而成。
- **核心优势**：在小批大小（4–8k）下优于 CLIP，并提供更稠密、更鲁棒的特征表示。
- **生产应用**：挪威国家图书馆、电商视觉搜索、AI 艺术策展。

### 用于 RAG 的模型对比

| 模型 | 最适用场景 | Embedding 维度 | 文档表现 | 自然图像表现 |
|-------|----------|--------------|-----------------|----------------------|
| CLIP ViT-L/14 | 通用场景 | 768 | 中 | 高 |
| SigLIP 2 So400m | 多语言文档 | 1152 | 高 | 高 |
| Nomic Embed Vision | 文本密集型文档 | 768 | 高 | 中 |
| Voyage Multimodal 3.5 | 混合文档；文本、图像与视频 | 256–2048（默认 1024） | 高 | 高 |
| Cohere embed-v5.0-pro / -fast | 视觉丰富的企业文档；支持文本、图像或图文融合输入 | 256–2048（Matryoshka） | 高：ViDoRe V3 达 85.8 / 84.5（厂商公布） | 未公布 |
| Gemini Embedding 2 | 文本、图像、视频、音频与 PDF 共用同一空间 | 128–3072（推荐 768/1536/3072） | 高：ViDoRe V3 达 83.2（Cohere 厂商评测表） | 未公布 |
| EmbeddingGemma 2（开放权重，Apache 2.0） | 自托管场景下的文本、代码、图像、视频与音频统一空间；7.4 亿参数，8K 上下文 | 128–768（Matryoshka） | ViDoRe 未公布 | 未公布 |

**2026 年的格局变化**：如今已有两款托管型多模态 Embedder 无需额外图像模型即可覆盖“统一空间”模式，而在 10 月又新增了一款开放权重模型。
- **Gemini Embedding 2**（`gemini-embedding-2`，3 月 10 日发布，2026 年 4 月起进入稳定版）是 Google 推出的多模态模型：单次输入支持最高 8,192 个文本 Token、最多 6 张图像、最长 120 秒视频、原生音频以及最多 6 页 PDF，并支持图文交错输入。`gemini-embedding-001` 仅支持纯文本，将于 2028 年 5 月 14 日下线；Google 指定 Gemini Embedding 2 作为其替代方案。
- **Cohere Embed 5**（2026 年 9 月 30 日）：`embed-v5.0-pro` 定价为每百万文本 Token $0.12，`embed-v5.0-fast` 为 $0.08，图像 Token 为每百万 $0.40，上下文长度 128K。Pro 与 Fast 共享同一 Embedding 空间，因此你可以用 Pro 构建索引、用 Fast 执行查询，而无需重建索引。
- **EmbeddingGemma 2**（2026 年 10 月，Apache 2.0 协议）：7.4 亿总参数拆分为 2.7 亿参数的文本模型、1.7 亿参数的视觉编码器和 3 亿参数的音频编码器，将文本、图像、视频和音频映射到同一个 768 维空间中。当音频或视频严禁离开内网时，它是理想的自托管方案；但 Google 仅公布了 MTEB 文本与代码榜单分数（厂商公布），未公布 ViDoRe 分数，因此在将其用于文档检索前，务必先运行你自己的页面级评估。

Cohere 公布的 ViDoRe V3 榜单显示：Embed 5 Pro 为 85.8，Fast 为 84.5，voyage-4-large 为 83.7，Gemini Embedding 2 为 83.2，OpenAI text-embedding-3-large 为 75.5。前四名之间的分差不足 3 分且均为厂商自行评测，因此该榜单本身不足以决定最终选型——真正能做决定的是你自己的页面级评测集。

### Embedding 策略决策树

```
你的内容主要是自然图像（照片、商品图）吗？
  是 --> 使用在你的领域上微调过的 CLIP 或 SigLIP
  否
    |
    v
你的内容是文档页面（PDF、幻灯片、报告）吗？
  是 --> 基线方案：单向量多模态 Embedder（Embed 5、Gemini Embedding 2）
         + Reranker。如果页面级召回率不达标，再迁移至 ColPali / ColQwen
         （多向量、无 OCR）
  否
    |
    v
你的内容是文本、图像与结构化数据的混合吗？
  是 --> 采用按模态编码器 + 融合（模式 2）；
         或者如果“单一索引”比“分模态精细调优”更重要，
         则使用单个托管型多模态 Embedder（Embed 5、Gemini Embedding 2）

是否包含音频或视频片段？
  是 --> 使用 Gemini Embedding 2 进行检索（每次输入支持最长 120 秒片段），
         若媒体必须保留在本地自托管则使用 EmbeddingGemma 2，
         同时将转录文本放入文本索引以支持精确词项检索
```

---

## 用于文档理解的视觉语言模型 <a id="vision-language-models-for-document-understanding"></a>

VLM 在多模态 RAG 中承担两个角色：（1）作为**生成器（generator）**，从检索到的多模态上下文中综合生成答案；（2）作为**索引引擎（indexing engine）**，在数据摄取（ingestion）阶段提取结构化信息。

### 用于文档理解的 VLM 选型

在前沿模型梯队中，各家在图表读取、表格提取与示意图理解上的能力已十分接近，在*你的*文档上的最终排名取决于具体页面构成。真正主导架构选型的差异在于价格、长上下文计费规则与 API 行为：

| | Claude Opus 5.5 / Sonnet 5.5 | GPT-6 Astra / GPT-6 Sol | Gemini 3.8 Flash |
|---|---|---|---|
| **每百万 Token 价格（输入 / 输出）** | $4 / $20；$2 / $10 | $10 / $50；$2 / $10 | 推广期 $0.75 / $3.75；2027 年 1 月 1 日起 $1.50 / $7.50 |
| **上下文窗口** | 1M，1M 内统一单价 | 1.05M；输入超过 272K 后，整次请求均按长上下文费率计费 | 输入 1,048,576 / 输出 65,536 |
| **结构化输出** | 原生支持（`output_config.format`） | 原生支持 | 原生支持 |
| **注意事项** | 思考模式（Thinking）始终开启（Opus 5.5）或默认开启（Sonnet 5.5）；需解析文本块，而非直接读取 `content[0]` | OpenAI 于 2026 年 9 月 25 日在同一模型 ID 下修复了导致 GPT-6 Sol 和 Luna 图像理解能力下降的图像编码 Bug：修复前运行过的图像评测需重新执行 | 推广期价格于 12 月 31 日结束；做预算时应按 2027 年目录价测算 |

如今，专用文档解析器（Cohere Parse、MinerU、jina-ocr-v1、Nemotron 3.5 Parse）能够以远低于前沿 VLM 的单页成本，直接返回包含表格、边界框（bounding box）与阅读顺序（reading order）的 Markdown。对于大规模文档的提取阶段，应先对它们进行对比评估；参见 [OCR 与版面分析](../10-document-processing/01-ocr-and-layout.md)。

### VLM 增强的摄取流水线

```
  原始 PDF
    |
    v
  页面渲染器（pdf2image，300 DPI）
    |
    v
  VLM 提取阶段：
    +-- "将所有表格提取为 Markdown"
    +-- "描述该图表：坐标轴、趋势、关键数据点"
    +-- "总结该示意图：组件及其关系"
    |
    v
  结构化输出（JSON）
    |
    +---> 文本分块     --> 文本 Embedding 索引
    +---> 表格 Markdown --> 文本 Embedding 索引（带元数据："type=table"）
    +---> 图表摘要     --> 文本 Embedding 索引（带元数据："type=chart"）
    +---> 页面图像     --> 图像 Embedding 索引（CLIP/SigLIP）
```

这种“先描述再向量化（describe-then-embed）”的方法将视觉内容转化为可检索的文本，同时为后续生成阶段保留原始图像。

---

## ColPali 与基于视觉的检索 <a id="colpali-and-vision-based-retrieval"></a>

ColPali 代表了一种范式转变：不再搭建复杂的 OCR + 版面分析 + 表格提取流水线，而是将每页文档直接视为一张图像，交由视觉语言模型统一处理一切。

### ColPali 工作原理

```
  文档页面图像
        |
        v
  SigLIP 视觉编码器（So400m）
        |
  将图像切分为图像块（例如 32x32 网格 = 1024 个图像块）
        |
        v
  Gemma 2B 语言模型（对图像块 Embedding 进行上下文化建模）
        |
        v
  线性投影 --> 128 维图像块 Embedding
        |
  输出：每页生成 1024 个 128 维向量
        |
        v
  存入多向量索引（Multi-Vector Index）

  查询时：
  查询文本 --> 分词 --> 向量化 --> 128 维 Token Embedding
        |
        v
  延迟交互（MaxSim）：
    得分 = 对所有查询 Token 求和（该 Token 与页面中任意图像块的最大相似度）
```

### ColPali vs. 传统流水线

| 维度 | 传统流水线 | ColPali |
|--------|---------------------|---------|
| **OCR** | 必需（Tesseract、Azure OCR） | 不需要 |
| **版面检测** | 必需（Detectron2、LayoutLM） | 不需要 |
| **表格解析器** | 必需（Camelot、Tabula） | 不需要 |
| **图表提取器** | 必需（ChartOCR） | 不需要 |
| **索引速度** | 慢（多阶段流水线） | 快（单次前向传播） |
| **检索质量** | 文本上高，视觉内容上差 | 全模态均高 |
| **存储开销** | 文本索引（较小） | 多向量索引（较大） |

### ColPali 模型家族

- **ColPali (v1)**：基于 PaliGemma-3B 骨干网络，初代版本。
- **ColQwen2 / ColQwen2.5**：基于 Qwen2-VL 和 Qwen2.5-VL 骨干网络，拥有更优的多语言支持，在亚洲语言文档上提升显著。
- **ColSmol**：面向边缘部署的轻量级变体，参数量低于 10 亿（1B）。

### ViDoRe 基准测试结果

ColPali 在视觉复杂的基准测试上表现卓越，例如 InfographicVQA、ArxivQA 与 TabFQuAD——它们分别测试信息图、论文配图和表格。即便是在以文本为核心的文档上，它的表现也超过了传统的纯文本流水线。

此后 ViDoRe 已升级至 V3 版本，这也是目前厂商为单向量多模态 Embedder 引用成绩的基准（见前文表格）。这一点对架构选型至关重要：在 ViDoRe V3 上取得 80 分中段成绩（厂商公布）的单向量页面 Embedding，其服务成本远低于每页存储 1,024 个图像块向量；因此，在决定投入多向量索引之前，务必先测试“单向量多模态 Embedder + Reranker”的组合方案。

---

## 表格提取与结构化数据检索 <a id="table-extraction-and-structured-data-retrieval"></a>

表格是传统 RAG 最难处理的模态。按行展平表格会破坏赋予每个单元格语义的列头关联关系。

### 策略 1：基于 VLM 的提取

```python
# 伪代码：使用 VLM 提取表格
def extract_tables_from_page(page_image: bytes) -> list[dict]:
    prompt = """
    Extract ALL tables from this document page.
    For each table, return:
    {
      "title": "table title or caption",
      "headers": ["col1", "col2", ...],
      "rows": [["val1", "val2", ...], ...],
      "markdown": "| col1 | col2 |\\n|---|---|\\n| val1 | val2 |"
    }
    Return JSON array. If no tables, return [].
    """
    response = vlm.generate(image=page_image, prompt=prompt)
    return json.loads(response)
```

### 策略 2：专用表格解析器

- **Tabula / Camelot**：基于规则的 PDF 表格提取工具。速度快，但在复杂版面下较为脆弱。
- **Table Transformer（基于 DETR）**：直接从图像中检测表格边界与单元格结构。
- **Unstructured.io**：将启发式规则与机器学习模型相结合，实现版面感知的解析。
- **文档解析专用 VLM**（Cohere Parse、MinerU 4.0、支持可插拔 VLM 后端的 Docling）：以 HTML 或 Markdown 形式内联输出表格，同时保留边界框和阅读顺序，从而保证表格到原始页面的引用溯源完整无损。参见 [OCR 与版面分析](../10-document-processing/01-ocr-and-layout.md)。

### 策略 3：表格感知分块（Table-Aware Chunking）

```
  原始表格（20 行 x 8 列）
        |
        v
  作为完整单元分块（切勿跨分块拆分表格）
        |
        v
  将完整的 Markdown 表格作为单个分块进行向量化
        |
        v
  附加元数据：{"type": "table", "page": 14, "caption": "Q3 Revenue by Region"}
        |
        v
  生成阶段：将【完整】表格传给 LLM，而非残缺片段
```

**核心原则**：表格必须是原子化的检索单元。切勿跨越分块边界拆分表格。

---

## 图表与示意图理解 <a id="chart-and-diagram-understanding"></a>

### 图表类型与提取方法

| 图表类型 | 需提取的信息 | 最佳方案 |
|-----------|----------------|---------------|
| **柱状图/折线图/饼图** | 数值、趋势、对比关系 | VLM 描述 + 数据表提取 |
| **流程图（Flow Diagram）** | 步骤、决策节点、连接关系 | VLM 结构化提取（节点 + 边） |
| **架构图（Architecture Diagram）** | 组件、关系、数据流向 | VLM 描述 + 实体提取 |
| **散点图（Scatter Plot）** | 相关性、离群点、聚类 | VLM 趋势描述 + 原始数据（如有） |
| **甘特图（Gantt Chart）** | 时间线、依赖关系、里程碑 | VLM 结构化提取 |

### 双重表征策略（Dual-Representation Strategy）

对于每一张图表或示意图，同时存储**两种**表征：

```
  图表图像
    |
    +---> (1) 文本描述（用于基于文本的检索）
    |         "This bar chart shows Q3 revenue by region.
    |          North America: $4.2M, Europe: $3.1M, APAC: $2.8M.
    |          NA grew 15% QoQ while APAC declined 3%."
    |
    +---> (2) 原始图像（用于视觉检索 + 生成上下文）
              使用 CLIP/SigLIP Embedding 存储，以支持图像查询
```

这确保了该图表既可以通过文本查询（“APAC 的营收是多少？”）被检索到，也可以通过视觉查询（“把营收图表展示给我”）被命中。

---

## 视频处理：固定采样 vs 智能体处理 <a id="video-fixed-sampling-vs-agentic-processing"></a>

视频 RAG 的成本模型过去只是简单的乘法算术：时长 × 帧率 × 每帧 Token 数。Gemini 默认的静态处理以 1 FPS 采样，在默认（低）媒体分辨率下每秒视频约消耗 100 个 Token，因此 1 小时视频大约对应 360K Token——按 Gemini 3.8 Flash 的推广期价格计算约合 $0.27 输入成本（按 2027 年目录价计算约为 $0.54）。一个 1M 上下文模型在低分辨率下最多可容纳约 3 小时视频，在高分辨率下可容纳约 1 小时。

2026 年 9 月 1 日，Google 为 Gemini 3.7 Flash、3.6 Flash 和 3.5 Flash-Lite 新增了**智能体视频处理（agentic video processing）**，目前文档中也已列出对 Gemini 3.8 Flash 的支持：只需在视频输入中设置 `"processing": "agentic"`，模型便会调用内部视频工具自主决定要查看哪些片段、以何种倍速观看以及通过哪种模态（画面帧、音频或转录文本）来查看。该特性为可选开启（默认仍为静态 1 FPS），适用于文件上传与 YouTube URL，且直接按标准 Token 价格计费，不收取额外功能费。Google 公布在标准视频基准测试上可减少最高 88% 的 Token 消耗、降低最高 66% 的成本，并将准确率提升最高 7%，其中长视频上的收益最为显著（厂商公布数据）。

```
静态模式（默认）：     视频 ──► 1 FPS 全帧采样 + 音频 ──► 上下文 ──► 答案
                       成本随视频总时长线性增长

智能体模式（可选）：   视频 + 问题 ──► 模型自主选择片段、倍速与模态
                                       （画面帧 / 音频 / 转录文本） ──► 答案
                       成本取决于问题实际需要查看的视频比例
```

架构设计启示：
- **按问题类型而非按小时做预算。** “视频结尾发生了什么？”触及的视频画面远少于“列出所有安全违规行为”。在设定配额前，应先针对不同类别的查询实测 Token 消耗量，并理解“最高节省 88%”主要发生在长视频场景。
- **单视频问答的检索已内化到模型内部。** 当问题针对单个视频时，智能体处理可以取代你自己搭建的场景检测、关键帧采样与转录分块流水线。但如果要搜索整个视频库，仍然需要构建外部索引：将转录文本和场景描述存入文本索引，用 Gemini Embedding 2 对短视频片段（每次输入最长 120 秒）生成向量，再将召回的 Top 视频交给模型精读。
- **不仅要评估准确率，还要评估覆盖率。** 因为模型会自行挑选观看哪些画面，所以应要求模型输出带时间戳的引用溯源，并抽样核对原始视频；基于错误片段自信作答，正是视频领域中典型的“检索漏召回”。

---

## 生产级架构 <a id="production-architecture"></a>

### 完整的多模态 RAG 流水线

```
  摄取阶段（INGESTION）：
  原始文档 --> 文档分类器 --+--> 文本密集型  --> 分块 + 文本 Embedding
                            +--> 视觉密集型  --> 页面渲染 + ColPali
                            +--> 混合型      --> VLM 提取 + 混合处理
                                     |
                                     v
                        [文本索引] [图像索引] [表格索引]

  检索阶段（RETRIEVAL）：
  查询 --> 查询分析器 --+--> 文本：BM25 + 稠密检索
                        +--> 图像：CLIP/ColPali 检索
                        +--> 表格：带元数据过滤的稠密检索
                               |
                               v
                      跨模态 Reranker --> 上下文组装 --> VLM --> 响应
```

### 扩展性考量

| 关注点 | 解决方案 |
|---------|----------|
| **索引体积** | ColPali 每页约存储 1024 个向量。100 万页即对应约 10 亿个向量。可采用量化（二值量化 Binary、PQ）、用于候选召回的 MUVERA 风格单向量编码（Milvus 3.0；Weaviate 1.31+，其中 1.40 新增了基于磁盘的 HFresh 路径），或减少每页向量数（参见 [延迟交互与 ColBERT](11-late-interaction-colbert.md#compressing-the-vectors-themselves)）。 |
| **摄取延迟** | 前沿 VLM 提取较慢（约 2–5 秒/页）。专用解析器速度更快：jina-ocr-v1 在单张 A100、并发度 32 下可达 2.57 页/秒；Cohere 公布 Parse 每张 GPU 可达 4.5 页/秒（均为厂商公布数据）。应采用异步 Worker 队列处理。 |
| **查询延迟** | 多索引扇出（fan-out）会增加延迟。使用并行检索 + 激进的 Top-K 剪枝（pruning）。 |
| **成本** | 摄取属于一次性开销，可摊销至海量查询请求中。按 2026 年 10 月目录价测算，假设每页约 1.7K 输入 Token 与约 800 输出 Token：Gemini 3.8 Flash（推广期价格）约为 $0.004/页，Claude Sonnet 5.5 或 GPT-6 Sol 约为 $0.011/页（未计入推理 Token）；使用 Batch API 可使两者成本减半。Cohere Parse 标价为每千页 $1.50。 |
| **存储** | 页面图像存储在对象存储（S3）中；Embedding 存储在向量数据库中；文本存储在搜索引擎索引中。 |

---

## 实现示例 <a id="implementation-example"></a>

### 基于 ColPali + VLM 的端到端多模态 RAG

```python
# 伪代码：生产级多模态 RAG 流水线

import uuid
from colpali_engine import ColPali, ColPaliProcessor
from qdrant_client import QdrantClient
from qdrant_client.models import PointStruct, Filter, FieldCondition, MatchValue
import anthropic

# --- 索引阶段 ---

def index_document(pdf_path: str, collection: str):
    """Index a PDF document using ColPali for visual retrieval
    and VLM extraction for text-based retrieval."""

    pages = render_pdf_to_images(pdf_path, dpi=300)

    colpali_model = ColPali.from_pretrained("vidore/colpali-v1.3")
    processor = ColPaliProcessor.from_pretrained("vidore/colpali-v1.3")
    vlm_client = anthropic.Anthropic()

    for page_num, page_image in enumerate(pages):
        # 1. 生成 ColPali 多向量 Embedding
        inputs = processor(images=[page_image])
        patch_embeddings = colpali_model(**inputs)  # 形状: [1, 1024, 128]

        # 2. 通过 VLM 提取结构化内容
        extraction = vlm_client.messages.create(
            model="claude-sonnet-5-5",
            max_tokens=16000,                  # 默认开启思考模式；预留充足的 Token 余量
            output_config={"effort": "low"},   # 仅做转录，无需深度推理
            messages=[{
                "role": "user",
                "content": [
                    {"type": "image", "source": encode_image(page_image)},
                    {"type": "text", "text": """Extract from this page:
                    1. All text content (preserve structure)
                    2. Tables as markdown
                    3. Chart descriptions with data points
                    Return as JSON with keys: text, tables, charts"""}
                ]
            }]
        )

        # 当前的 Claude 模型会在文本块之前返回思考块，
        # 因此 content[0] 并非最终答案，需显式读取文本块。
        text = next(b.text for b in extraction.content if b.type == "text")
        structured = json.loads(text)

        # 3. 存入向量数据库
        qdrant.upsert(collection, points=[
            # 用于视觉检索的 ColPali 多向量
            PointStruct(
                id=str(uuid.uuid5(uuid.NAMESPACE_URL, f"{pdf_path}#page={page_num}")),
                vector={"colpali": patch_embeddings[0].tolist()},
                payload={
                    "source": pdf_path,
                    "page": page_num,
                    "type": "page_image",
                    "text_preview": structured["text"][:500]
                }
            ),
            # 为每个提取出的元素生成文本 Embedding
            *create_text_chunks(structured, pdf_path, page_num)
        ])


# --- 检索阶段 ---

def retrieve(query: str, collection: str, top_k: int = 5):
    """Hybrid retrieval: ColPali visual + text semantic search."""

    # 通过 ColPali 进行视觉检索
    query_inputs = processor(text=[query])
    query_embeddings = colpali_model(**query_inputs)

    # query_points（Query API）替代了旧版检索接口，
    # Qdrant 1.19 已从其 OpenAPI Schema 中移除了旧接口
    visual_results = qdrant.query_points(
        collection,
        query=query_embeddings[0].tolist(),  # 多向量查询，采用 MaxSim 评分
        using="colpali",
        query_filter=Filter(must=[
            FieldCondition(key="type", match=MatchValue(value="page_image"))
        ]),
        limit=top_k,
    ).points

    # 通过稠密 Embedding 进行文本检索
    text_embedding = text_encoder.encode(query)
    text_results = qdrant.query_points(
        collection,
        query=text_embedding.tolist(),
        using="text",
        limit=top_k,
    ).points

    # 使用倒数排名融合（RRF）合并结果
    fused = reciprocal_rank_fusion(visual_results, text_results, k=60)
    return fused[:top_k]


# --- 生成阶段 ---

def generate_answer(query: str, retrieved_context: list) -> str:
    """Generate answer using VLM with multi-modal context."""

    content_blocks = [{"type": "text", "text": f"Question: {query}\n\nContext:"}]

    for ctx in retrieved_context:
        if ctx.payload["type"] == "page_image":
            # 附带实际的页面图像
            content_blocks.append({
                "type": "image",
                "source": load_page_image(ctx.payload["source"], ctx.payload["page"])
            })
        else:
            # 附带文本/表格内容
            content_blocks.append({
                "type": "text",
                "text": f"[{ctx.payload['type']}] {ctx.payload['content']}"
            })

    content_blocks.append({
        "type": "text",
        "text": "Answer the question using ONLY the provided context. Cite sources."
    })

    response = vlm_client.messages.create(
        model="claude-sonnet-5-5",
        max_tokens=16000,
        output_config={"effort": "medium"},
        messages=[{"role": "user", "content": content_blocks}]
    )
    return next(b.text for b in response.content if b.type == "text")
```

---

## 系统设计面试视角

### 问：为金融研究平台设计一个 RAG 系统，需要回答包含文本、表格和图表的财报相关问题。

**高分回答：**

核心挑战在于，财报中 60% 以上的信息都存在于表格和图表中，而非纯文本段落。纯文本的 RAG 流水线会遗漏营收拆分、趋势线以及对比数据。

**架构**：我会采用混合方案（模式 2 结合模式 3 的部分要素）：

1. **数据摄取（Ingestion）**：以 300 DPI 分辨率渲染每页 PDF。运行一轮视觉语言模型（VLM）提取流程，将表格转换为 Markdown，将图表转换为结构化描述。同时，为每页图像生成 ColPali 多向量（Multi-Vector）Embedding。

2. **存储**：建立三个索引：(a) 带有稠密向量（Dense Embedding）的文本块（金融文本）；(b) 带有稠密向量及表格类型元数据过滤器的表格 Markdown；(c) 用于页面级视觉检索的 ColPali 多向量索引。

3. **检索**：查询分析器对查询类型进行分类。“Q3 营收是多少？”会触发文本 + 表格检索；“展示营收趋势”会触发视觉（ColPali）检索。结果通过倒数排名融合（RRF）进行融合，并由多模态重排器（Multimodal Reranker，其中开源权重选项为 Qwen3-VL-Reranker-2B/8B：Apache 2.0 协议，支持 32K 上下文）重排，使页面图像与表格文本在同一尺度下竞争排序。

4. **生成**：VLM（如 Claude 或 Gemini）接收融合后的上下文（文本块、表格 Markdown 以及相关页面图像），并生成有据可查（Grounded）的回答，附带指向具体页码和表格的引用。

**关键权衡**：ColPali 在视觉内容上能提供极佳的召回率，但每页需要存储约 1024 个向量，因此对于 10 万份文档（50 万页），总向量数将达到约 5 亿（500M）。我会采用二值量化（Binary Quantization）将存储空间压缩 32 倍（以接受小幅召回率损失为代价），或者在向量数据库支持的情况下采用 MUVERA 风格的候选生成策略。在完全决定使用多向量方案之前，我会先在评估集（Eval Set）上对单向量多模态嵌入模型（如 Cohere Embed 5 或 Gemini Embedding 2）加 Reranker 的方案进行 A/B 测试：只需 50 万个向量而非 5 亿个。对于文本路径，BM25 + 稠密向量的混合检索（Hybrid Search）能够很好地处理金融专业术语。

**摄取成本**（按 2026 年 10 月标价计算，每页约 1.7K 输入 Token 和约 800 输出 Token）：在 Gemini 3.8 Flash 上按首发价处理 50 万页约为 $2,000；在 Claude Sonnet 5.5 或 GPT-6 Sol 上（不含推理 Token）约为 $5,700；而通过 Cohere Parse 按每 1,000 页 $1.50 计算则为 $750。使用批处理 API（Batch API）可将 VLM 成本减半。我会对页面进行路由分流：纯文本和表格页面交由专用解析器处理，仅对依赖精细描述的图表密集型页面使用前沿 VLM。

### 问：如果一个查询需要同时结合不同页面上的图表和表格信息，你会如何处理？

**高分回答：**

这是一个跨模态（Cross-Modal）、跨页面的检索问题。解决方案包含三个部分：

1. **检索多样性（Retrieval Diversity）**：确保检索器返回来自多个模态的结果。设定最低配额：无论哪种模态得分最高，每次检索结果集中至少包含 2 条文本结果、2 条表格结果和 1 条视觉结果。

2. **上下文组装（Context Assembly）**：在组装 VLM 的 Prompt 时，纳入所有检索到的内容并标注明确出处：“[第 14 页表格：按地区划分的 Q3 营收]”和“[第 22 页图表：2024-2026 年营收趋势]”。这样 VLM 就可以跨两者进行推理。

3. **智能体回退（Agentic Fallback）**：如果初始检索未能提供足够的跨模态上下文，智能体层（Agentic Layer）可以发起后续检索：“表格展示了营收数字，但用户问的是趋势，因此我也来检索与营收相关的图表。”

核心洞察在于，跨模态问题本质上是多跳（Multi-Hop）的。系统需要从一种模态中检索信息、识别信息缺口，然后再从另一种模态中补充检索。

### 问：用户希望针对一个包含 10,000 小时培训视频的媒体库进行问答。你会如何设计架构并核算成本？

**高分回答：**

将媒体库检索与单视频理解分离开来，因为只有后者才能使用模型自身的视频理解工具。

1. **一次建索引。** 每次提问都处理所有视频是不可行的：按每秒约 100 个 Token 计算，整个视频库完整过一遍大约需要 36 亿（3.6B）Token。相反，应当只做一次转录（600,000 分钟按 `gpt-transcribe` 每分钟 $0.0045 计算，约 $2,700），将转录文本和场景字幕存入 BM25 + 稠密向量的混合索引，并使用 Gemini Embedding 2 为短视频片段（单次输入最长 120 秒）生成 Embedding，以支持视觉查询。
2. **先检索，再观看。** 检索会返回带时间戳的排名前列的视频，只有这些视频会被送入 Gemini 3.8 Flash。在静态 1 FPS 下，完整一小时视频约占 360K Token（按首发价计算，输入成本约 $0.27）；启用 `"processing": "agentic"` 后，模型会自主决定需要检视哪些片段，Google 报告称长视频场景下最多可减少 88% 的 Token 消耗（厂商披露数据）。
3. **按查询类别核算成本。** 智能体模式下的 Token 消耗取决于具体问题，因此我会在试点阶段按查询类型进行计量，并根据实测分布（而非视频时长）来设定配额。
4. **评估依据溯源（Grounding）。** 强制要求附带时间戳的引用并进行人工抽查，因为此类系统常见的失效模式是“基于错误视频片段生成流畅但错误的回答”。

---

## 参考资料

- Faysse et al. "ColPali: Efficient Document Retrieval with Vision Language Models" (ICLR 2025)
- Google. "SigLIP 2: Multilingual Vision-Language Encoders" (2025)
- NVIDIA. "An Easy Introduction to Multimodal Retrieval-Augmented Generation" (2025)
- HKUDS. "RAG-Anything: All-in-One Multimodal RAG Framework" (2025)
- Vespa Blog. "PDF Retrieval with Vision Language Models" (2024)
- Google. "Gemini Embedding 2"（2026 年 3 月）与 "Introducing agentic video in Gemini"（2026 年 9 月）
- Google. Gemini API 视频理解文档（2026 年 10 月访问）
- Cohere. "Embed 5"（2026 年 9 月）

---

*上一篇：[延迟交互与 ColBERT](11-late-interaction-colbert.md) | 下一篇：[RAG 评估模式](13-rag-evaluation-patterns.md)*
