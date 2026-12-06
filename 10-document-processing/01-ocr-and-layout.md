# OCR 与版面分析

文档解析已不再是传统 OCR 引擎与前沿多模态 LLM 之间的二选一。如今，介于两者之间的中间层——**专用文档解析 VLM**（Specialist Document-Parsing VLM，即专门训练用于将页面转换为结构化数据的小型视觉语言模型），能够以远低于前沿模型单页成本的代价，返回 Markdown、表格、边界框（Bounding Box）和阅读顺序（Reading Order）。架构设计的核心问题也从“哪个模型识别得最好？”转变为“每一页分别需要哪个层级的模型，以及在我的业务体量下单页成本是多少？”。

## 目录

- [三大层级：OCR 引擎、解析 VLM 与前沿 VLM](#the-three-tiers-ocr-engines-parsing-vlms-frontier-vlms)
- [视觉 LLM 版面提取](#vision-llm-layout-extraction)
- [分层解析与区块级定位符](#tiered-parsing-and-block-level-locators)
- [阅读顺序与逻辑结构](#reading-order-and-logical-structure)
- [处理低质量扫描件与手写体](#handling-low-quality-scans-and-handwriting)
- [成本与延迟权衡](#cost-and-latency-tradeoffs)
- [面试高频问题](#interview-questions)
- [参考文献](#references)

---

## 三大层级：OCR 引擎、解析 VLM 与前沿 VLM <a id="the-three-tiers-ocr-engines-parsing-vlms-frontier-vlms"></a>

| 特性 | 传统 OCR 引擎（Tesseract、AWS Textract、Azure AI Document Intelligence、Google Document AI） | 文档解析 VLM（Cohere Parse、Mistral OCR 4.1、MinerU、PaddleOCR-VL、Nemotron 3.5 Parse、DeepSeek-OCR 2） | 前沿 VLM（Claude Opus 5.5 / Sonnet 5.5、GPT-6 Sol、Gemini 4 Argon；以及作为低成本兜底的快速档位 Gemini 3.8 Flash） |
|---------|-------------------------------------------|----------------------------------------|--------------------------------------------------------|
| **主要机制** | 字符识别结合版面规则或模型 | 经过专门训练、可将页面转录为结构化输出的小型 VLM | 通用视觉 Token 理解 |
| **阅读顺序** | 简单直接；遇到复杂版面容易出错 | 显式预测输出 | 隐式处理；通常正确，但不可审计 |
| **几何信息** | 带置信度的词级边界框 | 带阅读顺序的区块级边界框（文本、表格、插图） | 不提供词级审计层 |
| **表格处理** | 独立的表格专用 API；对合并单元格支持较弱 | 内联 HTML 或 Markdown | 按需输出 Markdown 或 HTML |
| **失效模式** | 会误读字符；但不会凭空捏造文本 | 在退化模糊的页面上可能产生幻觉 | 可能生成流畅、看似合理但实际错误的文本 |
| **成本驱动因素** | CPU 资源或按页计费的 API 费用 | 单 GPU 每秒处理页数，或通过 API 约 $1.50 / 千页 | Token 消耗：按 2026 年 10 月挂牌价，每千页约 $4（Gemini 3.8 Flash 入门价）至 $23（Claude Opus 5.5） |

**质量差距究竟有多大？**在 Cohere 为其产品发布而运行的文档解析基准测试 ParseBench（厂商自测，2026 年 8 月）中，各模型平均得分如下：GPT-5.5 为 84.4，Claude Opus 4.8 为 84.3，Gemini 3.5 Flash 为 81.8，Cohere Parse 为 79.2，LlamaParse（高性价比模式）为 78.3，Google Document AI 为 57.3，AWS Textract 为 53.3。这组数据意味着：顶尖前沿模型仅领先 Cohere Parse 约 5 分，而传统 OCR 服务则落后前两者 20 多分。最后这段差距很大程度上反映的是解析基准测试所侧重的指标（表格、阅读顺序、结构化输出），而非原始字符识别准确率，因此切勿将其误读为“Textract 识字能力不行”。

**解析专用 VLM 在 2026 年迭代飞速。**其中大多数为开放权重（Open Weights）模型；Cohere Parse 仅提供 API 或单租户部署。下表中的得分来自不同的基准测试和不同的评测运行环境，切勿跨行直接对比：

| 模型 | 发布时间 | 说明 |
|-------|----------|-------|
| DeepSeek-OCR 2 | 2026 年 1 月 27 日 | Apache 2.0 协议 |
| PaddleOCR-VL | 1.5 版本于 2026 年 1 月 29 日发布 | Jina 的对比评测显示其 1.6 版本在 OmniDocBench v1.6 上达到 96.34 分；Apache 2.0 协议 |
| Chandra OCR 2 | 2026 年 3 月 18 日 | olmOCR-Bench 得分 85.8；代码采用 Apache 2.0 协议，但模型权重采用 Datalab 修改版 OpenRAIL-M 协议：研究、个人使用及融资或营收低于 $2M 的初创企业可免费使用，不得用于与 Datalab API 竞争的用途；其他情况需购买商业授权 |
| Surya OCR 2 | 2026 年 5 月 27 日 | 代码采用 Apache 2.0 协议；模型权重采用修改版 OpenRAIL-M 协议：研究、个人使用及融资或营收低于 $5M 的初创企业可免费使用；其他情况需购买商业授权 |
| NVIDIA Nemotron Parse 2.0 | 2026 年 8 月 3 日 | 参数量低于 1B；支持版面类别、边界框、阅读顺序及图表转表格；OpenMDW-1.1 协议；已被 Nemotron 3.5 Parse 取代 |
| NVIDIA Nemotron 3.5 Parse | 2026 年 10 月 17 日 | 约 0.631B 参数（含多 Token 预测头 Multi-Token-Prediction Head），OpenMDW-1.1 协议，可选配 89.3M 的 DFlash2 投机解码草稿模型（Speculative Drafter，11 月 4 日发布）。NVIDIA 报告其在 ParseBench 上单轮得分为 72.74、双轮为 74.92、三轮为 75.20，对比 Nemotron Parse 2.0 为 63.91（由 NVIDIA 运行评测，其测试运行器与评分尺度与 Cohere 的 ParseBench 数据不同）：推理轮次如今已成为调节成本与精度的旋钮 |
| Mistral OCR 4.1 (`mistral-ocr-4-1`) | 2026 年 7 月 16 日（8 月 31 日正式发布 GA） | 闭源权重，API 定价为每千页 $4（缓存命中为 $0.40）。`mistral-ocr-latest` 指向该版本；Mistral 于 9 月 29 日弃用 OCR 4.0 并在次日下线，因此请务必锁定具体版本 ID，而非使用别名 |
| Cohere Parse (`parse-v5.0`) | 2026 年 8 月 27 日 | 闭源权重；2.3B 参数量 VLM，API 定价为每千页 $1.50；支持输出带 HTML 表格的 Markdown，或带边界框的有序区块 |
| jina-ocr-v1 | 2026 年 9 月 14 日 | 基于 DeepSeek-OCR 构建（总参数 3.4B，MoE 激活参数约 570M）；OmniDocBench v1.6 得分 91.14，olmOCR-Bench 得分 83.4；**采用 CC BY-NC 4.0 协议，未经授权不得用于商业用途** |
| MinerU 4.0 | 2026 年 9 月 16 日 | 内置质量分层与面向 Agent 的 CLI 工具包（详见下文）；采用 MinerU 开源协议（Apache 2.0 附加条款）：允许商业使用，但月活跃用户超过 1 亿或月营收超过 $20M 时需另行获取授权，且在线服务必须署名 MinerU |

看基准测试分数之前，先核查开源协议。无法上线交付的解析器根本不算备选方案，而“开放权重”涵盖了从 Apache 2.0 到非商用协议，再到带有营收上限条款（成长型公司随时可能超出上限）的各类许可。

---

## 视觉 LLM 版面提取 <a id="vision-llm-layout-extraction"></a>

基线工作流依然是**截图转 Markdown（Screenshot-to-Markdown）**：
1. **栅格化（Rasterize）**：将 PDF 页面转换为图像（拥有可用原生文本层的页面可能完全不需要这一步）。
2. **视觉提示（Visual Prompting）**：向模型发出指令：“将以下页面转录为 GitHub 风格的 Markdown，保留表格和标题。”
3. **结构化还原（Structured Recovery）**：利用模型的空间感知能力重建文档的逻辑层级。

在 RAG 场景下，应当要求输出**区块（Blocks），而不仅仅是 Markdown**。一组带有页码、边界框和阅读顺序索引的类型化区块列表（标题、段落、表格、插图、图注），能让你按真实语义边界进行分块（Chunking），保持表格的原子性，并精确引用页面中的某个局部区域而非整份文档。解析专用 VLM 原生即返回这类信息（例如 Cohere Parse 的 `blocks` 输出、Nemotron Parse 2.0 的版面类别与边界框）；而如果使用前沿 VLM，则必须通过结构化输出（Structured Outputs）显式请求该格式并加以校验。

---

## 分层解析与区块级定位符 <a id="tiered-parsing-and-block-level-locators"></a>

真实语料库中的大多数页面都很简单。为拥有清晰原生文本层的原生数字 PDF（Born-Digital PDF）支付前沿 VLM 的高昂价格纯属浪费，因此应当将每一页路由到能够通过校验的最便宜层级。

MinerU 4.0（2026 年 9 月 16 日）将这一理念直接内置到了工具中。它用四个质量档位取代了传统的后端选择：**flash**（不使用模型；仅处理原生 PDF 文本与数字文档）、**basic**（轻量 OCR、公式与表格模型；可在 CPU 上运行）、**standard**（轻量模型加一个 VLM；默认档位）以及 **advanced**（投入更多推理计算以攻克高难度文档）。它还支持原生解析 DOCX、PPTX、XLSX、EPUB、OFD、HTML 和 CSV，无需先转换为 PDF。

```mermaid
flowchart TD
    P["页面"] --> T{"存在原生文本层<br/>且版面简单？"}
    T -->|是| F["直接提取文本，无需模型"]
    T -->|否| S{"简单扫描件还是<br/>复杂版面？"}
    S -->|简单扫描件| B["轻量 OCR / 表格 / 公式模型<br/>支持 CPU 运行"]
    S -->|复杂版面| V["解析专用 VLM<br/>（MinerU standard、Cohere Parse、<br/>Nemotron Parse、PaddleOCR-VL）"]
    F --> Q{"校验是否通过？<br/>（表格可解析、阅读顺序合理、<br/>无空块或乱码块）"}
    B --> Q
    V --> Q
    Q -->|是| O["区块 + 边界框 + 定位符<br/>送入分块器与索引"]
    Q -->|否| X["升级处理该页：<br/>advanced 档位或前沿 VLM"]
    X --> O
```

**定位符（Locators）让引用变得可验证。**MinerU 4.0 的 `mineru` CLI（支持 `parse`、`read`、`find`、`search`、`watch`）会返回诸如 `doc:{id}/tier:{tier}/page:{page}/block:{block}` 的稳定定位符，并采用渐进式方式读取长文档（先返回前 10 页外加续读请求），从而使 Agent 能够引用具体区块，而审核人员也能精准定位并打开对应区域。除非显式传入 `--remote` 参数，否则解析均在本地执行。Docling 也沿同一方向演进，陆续引入了可插拔的 VLM 后端：在 v2.128.0（9 月 16 日）中接入 NVIDIA Nemotron Parse 2.0，在 v2.130.0（9 月 22 日）中接入 MinerU 2.5 Pro，并在 v2.141.0（10 月 20 日）中接入 Nemotron 3.5 Parse。

请在每个区块上记录解析器名称、版本号与解析档位。Docling 在 v2.132.0（2026 年 10 月 1 日）中修改了阅读顺序算法；解析器版本升级可能会重新排列文本并移动分块边界，从而悄无声息地改变检索结果。在生产环境升级前，务必先抽取样本重新解析并做差异比对（Diff）。

**解析工作节点（Parser Workers）本身就是攻击面。**不受信任的 Office 文档和 PDF 会流经 LibreOffice、图像解码器和 VLM 预处理器，因此必须像对待任何处理恶意输入的代码一样将工作节点沙箱化。Reducto 自托管版本 v1.12.21（2026 年 10 月 29 日）就披露了一个真实案例：在 Pod 能够访问云实例元数据服务（IMDSv1，或跳数限制为 2 的 IMDSv2）的节点上，使用 LibreOffice 解析不受信任的文档时可能越权触及该节点的实例角色。修复方案是将 IMDSv2 跳数限制设为 1，或在命名空间级别屏蔽 `169.254.169.254`。运行解析器 Pod 时，应确保其无元数据访问权限、无节点角色绑定，且出站流量（Egress）严格限制为仅能连接结果回传目标。

---

## 阅读顺序与逻辑结构 <a id="reading-order-and-logical-structure"></a>

> [!IMPORTANT]
> 朴素 RAG 中一个常见的故障是跨栏截断段落。
> 视觉模型能够“看到”栏间空白（Column Gutter）并正确串联文本顺序，从而避免这一问题；而基于规则的解析器则可能直接横跨两栏按行连续读取。

解析专用 VLM 会将阅读顺序作为显式输出进行预测，方便你做程序化校验（例如标记那些预测顺序在栏间来回跳转超过一次的页面）。前沿 VLM 通常也能排对顺序，但无法提供任何可供审计的依据；因此对于多栏排版的法律与科研文献，优先选择会输出顺序索引的解析器。

---

## 处理低质量扫描件与手写体 <a id="handling-low-quality-scans-and-handwriting"></a>

相较于字符级 OCR，现代视觉模型在应对以下情况时具备显著更强的鲁棒性：
- **倾斜与旋转**：通常无需纠偏（Deskew）预处理即可应对，不过对于小型解析模型，低成本的纠偏处理依然大有裨益。
- **背面透印（Bleed-Through）**：语义上下文能帮助模型忽略纸张背面的透印文字。
- **手写批注**：可被单独提取到独立的 `annotations` 字段中。

鲁棒性强并不等同于绝对可靠。在质量退化的页面上，最危险的故障是模型流畅且似是而非地“转录”出页面上根本不存在的文字。对于高风险字段（如金额、日期、证件编号），应并行运行一次传统 OCR 作为交叉校验，标记出 VLM 生成但 OCR 在页面上找不到的 Token；同时将低置信度的手写内容路由至人工复核，切勿盲目信任单一模型。

---

## 成本与延迟权衡 <a id="cost-and-latency-tradeoffs"></a>

下表中前沿模型各行均假设单页消耗约 1.7K 输入 Token（页面图像加 Prompt）与 800 输出 Token（不含推理 Token），按 2026 年 11 月 2 日挂牌价计算（自 10 月 1 日以来未变）；使用 Batch API 可使价格减半。

| 方案 | 适用场景 | 吞吐量 | 成本（每千页） |
|--------|----------|------------|-----------------|
| **自托管解析 VLM**（MinerU、PaddleOCR-VL、Nemotron 3.5 Parse、DeepSeek-OCR 2） | 对 PII（个人身份信息）敏感、本地私有化部署、高吞吐体量 | 因模型而异；以规模化表现为例，jina-ocr-v1 报告在单卡 A100、并发度 32 下可达 2.57 页/秒（厂商报告） | GPU $/小时 ÷（页/秒 × 3.6）；按 $2/GPU-小时 与 2.5 页/秒、满载利用率计，约为 $0.22 |
| **Cohere Parse API** | 托管式专用解析器 | 单卡 GPU 4.5 页/秒；8×H100 节点 36 页/秒（厂商报告） | $1.50 |
| **Mistral OCR 4.1 API** | 托管式专用解析器 | 未公布 | $4（缓存命中为 $0.40） |
| **Gemini 3.8 Flash** | 大批量场景的前沿模型兜底 | 1-2 秒/页 | 入门价约 $4；自 2027 年 1 月 1 日起约 $9 |
| **Claude Sonnet 5.5 / GPT-6 Sol** | 高难度页面、法律级精度要求 | 3-5 秒/页 | 约 $11 |
| **Claude Opus 5.5** | 仅用于极高难度页面 | 3-5 秒/页 | 约 $23 |

Cohere 还提供单租户部署方案（Model Vault），并称在 50% GPU 利用率下可比 API 降低 23% 的推理成本，在满载利用率下最高可降低 61%（厂商报告）。利用率这一前提适用于所有自托管方案：如果 GPU 资源池按峰值摄入需求配置、而在一天其余时间处于闲置状态，其实际成本将会是满载估算值的数倍。

---

## 面试高频问题 <a id="interview-questions"></a>

### 问：既然已经有了视觉 LLM，为什么仍然会使用 AWS Textract 或 Azure AI Document Intelligence？

**参考回答：**
有三个理由依然成立，而有一个理由已经站不住脚。

1. **带置信度分数的词级几何定位。** 脱敏打码工具、表单字段映射以及人工复核 UI 都需要针对每一个词提供边界框和置信度。如今解析专用 VLM 已能提供区块级边界框和阅读顺序，因此“只有 OCR 能给边界框”的论点已收窄至词级精度需求。
2. **失效模式。** OCR 会误读字符，但不会凭空编造流畅的文本。在合规要求严格的业务负载中，我会把 OCR 输出作为 VLM 的校验手段：任何 VLM 生成但 OCR 在页面上找不到的 Token 都会被标出告警。
3. **采购与合规准入。** 在受严格监管的行业中，现有云采购合同内自带的托管认证服务，有时是买方唯一能够快速审批通过的方案。

已经不再成立的理由是“OCR 服务更擅长解析文档结构”。在 Cohere 厂商自测的 ParseBench 上，Textract 平均分为 53.3，Google Document AI 为 57.3，而专用解析器和前沿模型大约在 78 到 84 分之间。因此正确的架构模式是混合方案：用 OCR 获取词级文本与几何坐标，用 VLM 解析文档结构，并在两者之间做交叉校验。

### 问：如何高效使用视觉模型处理一份 500 页的 PDF？

**参考回答：**
我会采用**路由式并行 Map-Reduce（Routed, Parallel Map-Reduce）**模式。
1. **路由（Route）**：拥有清晰原生文本层的页面直接跳过视觉模型；其余页面交由解析专用 VLM 处理，仅将校验失败的页面升级送往前沿模型。
2. **映射（Map）**：拉起并行工作节点（如 AWS Lambda、Modal 或 GPU 资源池），每个节点处理 10 页。如果启用 50 个工作节点、按每页 1-2 秒计算，每个节点可在 10-20 秒内完成，只要服务商的限流配额允许 50 路并发且单次请求不超过负载上限，整体墙钟耗时（Wall-Clock Time）就能从串行的 8-17 分钟大幅降至 1 分钟以内。不同平台的负载上限各有差异：Anthropic 于 2026 年 10 月 28 日将第一方 Claude API 的 Messages 与 Token Counting 负载上限从 32 MB 提升至 128 MB，而 Google 托管的 Agent Platform 仍将 Claude 的负载限制在 30 MB，因此跨平台容灾网关必须按最小上限来对页面图像分批打包。
3. **汇总（Consolidate）**：通过最终归并阶段跨页拼接区块、修复跨两页拆分的表格，并检查标题层级连续性。
4. **索引（Index）**：将区块连同页码、边界框和定位符元数据一并入库，使每一个分块都能精准回溯并引用其原始页面区域。

### 问：每月需要为 RAG 知识库摄入解析 500 万页文档，你会选择前沿 VLM、专用解析 API 还是自托管方案？

**参考回答：**
我会先对三种方案分别核算成本，然后采用混合路由策略，而不是单选某一种方案。

- **全部采用前沿 VLM**：按挂牌价计算，使用 Claude Sonnet 5.5 或 GPT-6 Sol 每月约需 $57K（使用 Batch API 大约减半）；使用 Gemini 3.8 Flash 入门价每月约 $21K，而在 2027 年 1 月 1 日入门价结束后将翻倍至约 $43K。
- **专用解析 API**：以 Cohere Parse 每千页 $1.50 计算，500 万页每月为 $7,500。
- **自托管解析 VLM**：按单 GPU 每秒 2.5 页计算，500 万页约需 556 GPU 小时；按 Silicon Data 指数 $2.93 / H100 小时（2026 年 11 月 1 日数据；10 月初为 $2.78）且假设满载利用率计算，每月硬件成本约 $1,600。但一旦按峰值配置资源池并算上专人运维成本，实际开销会更高，且模型开源协议必须允许商业使用（例如 jina-ocr-v1 的 CC BY-NC 4.0 协议就不允许）。

最终架构设计：主体流量采用自托管或专用解析 API，对每一页执行自动校验，仅将校验失败的那几个百分点（图表、手写体、高密度复杂表格）升级送往前沿模型。按 5% 的升级比例计算，每月约有 25 万页进入前沿模型，额外花费不到 $3K。在最终拍板前，我会抽取 500 页真实业务文档分别跑一遍各备选方案，因为上文引用的前沿模型与专用解析器对比数据（ParseBench）属于厂商自测，其中 5 分的前沿模型优势未必会在我们的实际文档上复现。

---

## 参考文献 <a id="references"></a>
- Cohere. 《Introducing Cohere Parse》与更新日志（2026 年 8 月）
- Jina AI. 《jina-ocr-v1: Faster Document Parsing on Low-Budget GPUs》与模型卡（2026 年 9 月）
- OpenDataLab. MinerU 4.0 发布说明（2026 年 9 月）
- NVIDIA. Nemotron Parse 2.0 模型卡（2026 年 8 月）与 [Nemotron 3.5 Parse 模型卡](https://huggingface.co/nvidia/Nemotron-3.5-Parse)（2026 年 10 月）
- [Mistral 更新日志](https://docs.mistral.ai/getting-started/changelog)（OCR 4.1；OCR 4.0 已于 2026 年 9 月 30 日下线）
- [Reducto 更新日志](https://docs.reducto.ai/changelog)（v1.12.21 安全公告，2026 年 10 月 29 日）
- Docling. 发布说明，v2.128.0 至 v2.141.0（2026 年 9 月至 10 月）
- OpenDataLab. OmniDocBench（v1.6）
- Allen Institute for AI. olmOCR-Bench

---

*相关阅读：[多模态 RAG](../06-retrieval-systems/12-multimodal-rag.md) | [案例研究：文档智能](../16-case-studies/10-document-intelligence.md)*
