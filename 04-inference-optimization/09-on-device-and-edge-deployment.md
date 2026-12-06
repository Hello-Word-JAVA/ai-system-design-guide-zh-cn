# 端侧与边缘部署

并非所有模型都必须运行在别人的云端。在 2026 年，在笔记本电脑、工作站 GPU、手机或边缘盒子上**本地**运行 LLM 已成为一个切实可行的部署目标，其驱动因素包括隐私合规、离线运行、低延迟以及稳定吞吐量下的成本优势。问题在于，让本地模型易于*上手试用*的工具（Ollama）并不是在*生产环境*中提供推理服务的工具（vLLM），而这两者却经常被混为一谈。本章将梳理运行时技术栈、从原型到生产的演进路径、硬件限制，以及本地部署究竟在何时优于云端 API。

## 目录

- [运行时技术栈](#the-runtime-stack)
- [平台模型：Apple Foundation Models](#platform-models-apple-foundation-models)
- [为什么 Ollama 不是生产级服务器](#why-ollama-is-not-a-production-server)
- [何时本地部署优于云端（以及何时不然）](#when-local-beats-cloud-and-when-it-does-not)
- [面向本地推理服务的量化技术](#quantization-for-local-serving)
- [硬件](#hardware)
- [从原型到生产](#prototype-to-production)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## 运行时技术栈 <a id="the-runtime-stack"></a>

核心心智模型：这些工具**并非相互替代品**，它们位于技术栈的不同层级。

| 工具 | 层级 | 核心用途 |
|------|------|----------|
| **Ollama** | 体验层 / 本地守护进程 | 单条命令拉取并运行模型，提供类 OpenAI 的 API，适用于单用户开发。基于 llama.cpp 构建；在 Apple Silicon 上，针对支持的架构正默认转向 MLX（自 2026 年 9 月的 v0.40.0 候选发布版开始）。请保持在 0.35.0 或更高版本，且不要暴露在不可信网络中（见下文）。 |
| **LM Studio** | 体验层 / 图形界面（GUI） | 用于浏览和运行本地模型的桌面图形界面。面向单用户场景。 |
| **llama.cpp** | 推理引擎 | 可移植的 C/C++ CPU/GPU 推理引擎（采用 GGUF 格式）；几乎可在任何设备上运行；为各类体验层工具提供底层动力。 |
| **MLX** | 推理引擎 | Apple 的数组计算框架；Apple Silicon 上最快的执行路径；适用于研究与微调。 |
| **vLLM** | 推理服务系统 | 基于 PagedAttention 和连续批处理（Continuous Batching）的高吞吐并发服务系统；兼容 OpenAI API。生产环境的首选方案。 |
| **vllm-metal** | 推理服务系统（Apple Silicon） | vLLM 的 Apple Silicon 插件（2026 年 9 月 23 日发布 v0.30.0）：在 MLX 模型上提供 vLLM 调度器、分页 KV Cache（Paged KV Cache）、连续批处理以及 OpenAI 兼容服务端，支持批处理 MTP 投机解码（Speculative Decoding）并可通过 Homebrew 安装。 |
| **SGLang / TensorRT-LLM** | 推理服务系统 | 高吞吐推理服务器（SGLang 具备 RadixAttention 前缀缓存；TensorRT-LLM 追求极致 NVIDIA GPU 性能）；面向生产环境。Hugging Face TGI 已进入维护模式（仓库已于 2026 年 3 月归档），Hugging Face 官方建议新建部署使用 vLLM 或 SGLang。 |
| **ExecuTorch** | 嵌入式 / 移动端运行时 | PyTorch 原生的端侧推理框架（覆盖手机到微控制器）；于 2025 年底发布 1.0 版本，并已随应用部署给数十亿用户。模型发布方如今也会提供官方导出文件（如 Meta 于 2026 年 8 月发布的 Muse Glimmer 30B `.pte`）。 |
| **Apple Foundation Models 框架** | 操作系统内置模型 | 随操作系统一同分发的端侧模型，因此应用无需下载任何权重；详见下一节。 |
| **Core ML / ONNX Runtime / MLC LLM** | 嵌入式 / 移动端运行时 | 分别对应 Apple 端侧生态、跨平台推理以及多目标编译（包括浏览器 / WebGPU）。 |

---

## 平台模型：Apple Foundation Models <a id="platform-models-apple-foundation-models"></a>

在 iOS 和 macOS 上，首要问题不是打包哪个运行时，而是操作系统自带的模型是否已经够用。Apple 的第三代基础模型家族（2026 年 6 月 8 日发布，随 iOS 27 周期推送；App Store 已于 9 月 9 日开放 iOS 27 应用提交）包含五个成员：

| 模型 | 运行位置 | 模型定位与规格 |
|------|----------|----------------|
| AFM 3 Core | 端侧设备 | 3B 稠密模型（Dense） |
| AFM 3 Core Advanced | 端侧设备 | 20B 稀疏模型（Sparse），原生多模态，每次请求激活 1B 至 4B 参数；完整模型常驻 NAND 闪存，仅将选中的专家加载到 DRAM 中 |
| AFM 3 Cloud | Private Cloud Compute（私有云计算） | 服务端模型 |
| ADM 3 Cloud (Image) | Private Cloud Compute（私有云计算） | 图像生成与编辑 |
| AFM 3 Cloud Pro | Private Cloud Compute，运行于 Google Cloud 中的 NVIDIA GPU 上 | 智能体工具调用（Agentic Tool Use）与复杂推理 |

Apple 表示该系列模型采用了量化感知训练（Quantization-Aware Training, QAT），并与 Google 合作构建。其中两条架构设计经验具有超越 Apple 生态的普遍参考价值：
- **常驻闪存的稀疏模型**打破了“手机只能运行 1-3B 模型”的*总*参数量铁律：将专家参数保留在闪存存储中，仅按需将每次请求路由到的部分换入内存，使 DRAM 只需容纳当前活跃切片。此时延迟取决于闪存带宽以及每次请求路由结果的可预测性。
- **端到云的升级回退路径（Escalation Path）是平台能力的一部分。** 应用可以从端侧起步，并在 Apple 的隐私保障下升级至 Private Cloud Compute，这正是本章推荐的混合架构，且由操作系统原生提供。

请核实目标操作系统版本上 Foundation Models 框架向第三方应用开放了哪些模型，并为不支持 Apple Intelligence 的设备规划降级方案。

---

## 为什么 Ollama 不是生产级服务器 <a id="why-ollama-is-not-a-production-server"></a>

Ollama 和 LM Studio 非常适合原型验证，却不适合作为共享生产端点，这背后有一个值得深入讲解的架构原因。

Ollama 默认以非常有限的并行度处理请求，并将超出部分的请求按先进先出（FIFO）排队；队列满时直接返回错误。此外，每个并行槽位都会静态倍增上下文内存分配。LM Studio 则专为单用户场景打造，既没有限流也没有鉴权机制。两者都不是为将并发需求转化为系统吞吐而设计的。

而且两者也未针对公网或共享网络暴露进行安全加固。Ollama 的 CVE-2026-103663 漏洞（CVSS v4 评分 9.4，2026 年 10 月披露）是 `/api/pull` 模型下载路径中的一处路径遍历（Path Traversal）漏洞：恶意的层摘要（Layer Digest）可将二进制文件写入 Ollama 的库目录（在大多数 Docker 镜像中该目录均可写），并在下次重启时以 root 权限执行该二进制文件。任何可从共享网络访问的 Ollama 端口都相当于一个远程代码执行（Remote Code Execution）攻击面。请务必运行 0.35.0 或更高版本（已修复版本），仅绑定到 localhost 或私有网卡，绝不暴露 `/api/pull` 接口，且仅从你自行镜像的仓库拉取模型。

**vLLM** 才是生产级选择，其核心依靠两项机制：**PagedAttention**（像操作系统分页一样将 KV Cache 存储在非连续内存块中，将朴素推理服务中 60-80% 的 KV 内存浪费降低至约 4% 以下）以及**连续批处理（Continuous Batching）**（在批次执行中途将已完成请求换出、将排队请求换入）。来自 Red Hat 的一组最直观的第一方基准测试显示：在单张数据中心 GPU 上运行 8B 模型时，vLLM 达到了约 **793 tokens/sec，而 Ollama 仅为约 41**——相差约 19 倍，且 vLLM 的尾延迟（Tail Latency）远低得多；即便对 Ollama 进行调优，它在所有并发级别下依然全面落后。

关键结论并不是“vLLM 调优得更好”，而是架构使然：Ollama 和 LM Studio 是串行化处理，而 vLLM 执行连续批处理并分页管理 KV Cache。对于单个用户，两者差异很小；一旦进入并发场景，差距就会扩大到约 16-20 倍。实事求是地补充一点：大多数公开的对比数据都是在数据中心 GPU 上运行的，目的是隔离*软件层面*的差异，因此不要把“vLLM 胜过 Ollama”误读为“GPU 胜过 Mac”。

Mac 侧的这一差距也在缩小。vllm-metal 将 vLLM 的连续批处理和分页 KV Cache 带到了 Apple Silicon 上，因此部署在大内存 Mac（团队服务器或本地一体机）上的共享端点不再被迫受限于 Ollama 的串行队列。

---

## 何时本地部署优于云端（以及何时不然） <a id="when-local-beats-cloud-and-when-it-does-not"></a>

**在以下场景倾向本地或边缘部署：**
- **隐私或受监管数据**无法离开本地设备（HIPAA、GDPR、合同约定的数据驻留要求）。需要提醒的一点是：主流 API 提供商均已提供零数据保留（Zero Data Retention, ZDR）企业级方案，因此仅凭“隐私”二字已不再能自动决定必须本地部署。而反向补充提示则是：最新的前沿模型层级往往附带额外条件。Claude Fable 5.1 默认要求 30 天数据保留，除非 Anthropic 明确批准 ZDR；同时 OpenAI（Private Safety Processing，自 2026 年 8 月 19 日起处于预览阶段）和 Anthropic（Enterprise Frontier Safeguards，于 9 月 1 日发布并计划在今秋晚些时候分阶段推出）均开始将 ZDR 与自动化安全监控绑定。请按具体模型而非仅按供应商来审阅数据保留条款。
- **离线或物理隔离（Air-Gapped）**运行环境（外场设备、关键基础设施）。
- **延迟底线要求**：端侧部署消除了网络往返开销（通常为 50-200ms），这对紧凑的交互闭环至关重要；不过总响应延迟依然取决于模型规模与硬件性能。
- **稳定高并发下的成本优势**：按 2026 年 10 月的租赁价格计算，两张 H100（每月约 \$4,000）运行一个 70B 级别的开源模型，对比 \$2/\$10 定价的 API 层级，盈亏平衡点大约在每月 10 亿（1B）Token（约合每天 3300 万）；而对比 GPT-6 Luna 这类最低价位层级，其持平点（约每月 200 亿 Token）已经达到甚至超出了两张 GPU 所能支撑的吞吐上限（完整演算示例见[成本优化实战手册](07-cost-optimization-playbook.md#interview-questions)）。已经买断的自有边缘硬件会改变成本账，因此盈亏平衡点高度依赖于具体工作负载与质量门槛。

**在以下场景应坚持使用云端 API：** 你需要前沿模型级别的质量、业务需求存在尖峰或不可预测（否则你得为闲置 GPU 买单；在中等体量下，提供约 50% 折扣的批处理端点往往比本地部署更划算）、请求量处于低至中等水平（低于盈亏平衡点时总成本对 API 更有利），或者团队缺乏运维具备自动扩缩容与监控能力的 vLLM 集群的人力储备。2026 年的行业共识通常是采用**混合架构（Hybrid）**：同一款产品中，将小规模、高隐私、离线或成本敏感的链路放在本地，而将重型计算、前沿推理或突发流量链路交由云端处理。

---

## 面向本地推理服务的量化技术 <a id="quantization-for-local-serving"></a>

量化是让本地推理服务变得切实可行的关键；数学原理部分已在[量化技术深度解析](../03-training-and-adaptation/07-quantization-deep-dive.md)中介绍，这里仅聚焦部署层面。

**GGUF** 是 llama.cpp、Ollama 和 LM Studio 使用的本地模型格式。常见量化级别在质量与体积之间做出权衡：Q4_K_M 是实践中的甜点位（相比 FP16 质量损失约 1-3%，体积仅为其约四分之一）；Q5_K_M 在代码与推理任务上表现明显更好，损失低于约 1%；Q8_0 基本无损，体积约为 FP16 的一半；而 Q2/Q3 最省内存，但会导致数学与推理能力下降 5-10% 甚至更多。

上述最后一条规律适用于对 16-bit 训练的模型直接做朴素的训练后量化（Post-Training Quantization）。专为低比特构建的模型则表现不同。PrismML 的 **Ternary Bonsai 2 27B**（2026 年 9 月发布，Apache 2.0 协议，基于 Qwen3.8-27B 衍生）平均每权重仅占 1.72 比特，文件大小 5.95 GB，在 14 项思考模式（Thinking-Mode）基准测试中保持了 FP16 98.2% 的质量，在 RTX 5090 上解码速度约 130 tok/s，在 M5 Pro 上约 28 tok/s（均为厂商报告数据）。其局限在于只能运行在 PrismML 魔改的 llama.cpp 和 MLX 分支上。在另一端，Cactus Compute 的 **Needle 3** 是一个 121M 参数的工具调用与信息抽取模型，压缩至约每权重 2 比特，文件仅 8-29 MB。混合精度打包技术如今已覆盖 70B 级 MoE 模型：NVIDIA 的 **Nemotron 3.5 Bolt 74B-A9B 24GB**（2026 年 10 月 15 日发布，OpenMDW-1.1 协议）是一个总参数 74B、激活参数 9B 的 MoE 模型，从 Nemotron 3.5 Super VL 压缩而来，打包为 24 GB 检查点——路由专家和共享专家采用 IQ2-XXS（约每元素 2.06 比特），Mamba 层采用 NVFP4，嵌入层（Embedding）与输出层采用 Q8_0，并通过量化感知蒸馏（Quantization-Aware Distillation）恢复精度。它支持高达 256K 上下文，可在 llama.cpp、Ollama、LM Studio 和 vLLM 上运行，面向 RTX PC、RTX Spark 笔记本及 DGX Spark；随后在 10 月 23 日又推出了 4 GB 版本的 Bolt E4B。请优先选用这类厂商官方 QAT 构建版本（例如 Google 也提供了 QAT int4 版 Gemma，包括 Gemma 4 12B），而非自己动手量化。

**显存（VRAM）估算经验法则**：

```
VRAM (GB) ≈ (params in billions × bits per weight) / 8   # 仅模型权重
```

在此基础上再加上 KV Cache（随上下文长度乘以并发请求数增长）以及约 10-20% 的运行时开销。因此，一个 7B 模型在计入这些额外开销之前，其纯权重体积在 FP16 下约为 14GB，Q8_0 下约 7.7GB，Q4_K_M 下约 4.5GB。所有人都在反复强调的运维铁律是：**在为 KV Cache、激活值和上下文留出 10-20% 余量的前提下，选用能装下的最高质量量化版本。**

---

## 硬件 <a id="hardware"></a>

模型规模与硬件配置参考指南（假设采用 Q4 量化；属于规划指导而非硬性保证）：

| 模型规模（Q4） | 最低显存 / 内存 | 现实可用硬件 |
|----------------|-----------------|--------------|
| 1-3B | 4-6 GB | 任意现代 GPU；高端手机（NPU）；AI PC |
| 7-8B | 8 GB | 主流 GPU；16 GB Mac |
| 13-14B | 12 GB | 中高端 GPU；16-24 GB Mac |
| 32-35B | 24 GB | 24 GB 消费级 GPU；36-48 GB Mac |
| 27B 三值量化（~1.7 比特） | ~6-8 GB | 8 GB+ GPU 或 16 GB Mac，需配合厂商修改版运行时分支 |
| 70B | ~40 GB+ | 高端单卡或双 GPU；64 GB+ Mac；或数据中心计算卡 |
| 74B MoE，厂商打包约 2-bit 专家（Nemotron 3.5 Bolt） | ~24 GB | 24 GB 消费级 GPU、RTX Spark 笔记本或 DGX Spark |
| 200B+ | 48 GB+，通常需多卡 / 128 GB+ 统一内存 | 多 GPU 工作站；大统一内存工作站 |

注意事项：
- **消费级 GPU** 显存上限在 24-32 GB，这是制约本地模型规模的硬性瓶颈。
- **Apple Silicon** 在 CPU 和 GPU 之间共享同一内存池，因此系统内存（RAM）可直接当作显存（VRAM）使用，使大内存 Mac 能够容纳同价位独立显卡无法装下的模型。Apple 的 MLX 路径仍在持续提速：Ollama 的 MLX 后端利用统一内存（Unified Memory）在 Apple Silicon 上实现了显著的预填充与解码（Prefill and Decode）性能提升，并正成为支持架构的默认后端；另一项独立更新还引入了 NVIDIA 的 4 比特浮点格式 NVFP4（并非 Apple 格式），据报告其速度比 Q4_K_M 快约 20%。
- **NPU**：手机和 AI PC 中的 NPU 往往宣传很高的 TOPS 算力，但一个需要指出的技术细节是：仅看 TOPS 并不能预测 LLM 的实际推理速度，因为算子支持有限和内存带宽才是限制真实性能的瓶颈。NPU 适合轻量、注重续航的任务；对于重度本地推理，独立 GPU 依然胜出。
- **移动端**受限于内存带宽与内存容量：手机端切实可行的*稠密*模型规模在 1B 以下到约 3B 之间（MBZUAI 将其开源的 K2 Horizon 3.7B 和 7B 定位于手机端，将 0.9B 定位于手表端）；即便在旗舰机型上，单个应用可用的 RAM 也常常不足 4 GB，且移动端内存带宽比数据中心 GPU 低 30-50 倍。端侧部署的行业标准是 4-bit 量化。采用常驻闪存专家的稀疏模型在不增加 DRAM 预算的前提下提高了总参数上限（Apple 的 20B AFM 3 Core Advanced 每次请求激活 1-4B 参数）。

### 小模型的专业化分工

端侧部署的实用答案往往是组合多个专用小模型，而非依赖单一的通用大模型：

| 任务角色 | 示例开源模型（2026） | 备注 |
|----------|----------------------|------|
| 工具调用、路由、信息抽取 | Cactus Needle 3 (121M, Apache 2.0) | 单个 8-29 MB 文件；厂商声称在移动端工具调用上击败了体积大其 10 倍的模型 |
| 手机或手表上的通用助手 | K2 Horizon 0.9B / 3.7B / 7B (Apache 2.0，训练数据开源) | 0.9B 支持 128K 上下文；3.7B 和 7B 支持 512K |
| 企业友好型小模型（无中国来源权重） | IBM Granite 4.2 3B / 8B (Apache 2.0) | 提供官方 FP8、MXFP4、NVFP4、GGUF 和 MLX 构建版本 |
| 笔记本级多模态（文本、图像、音频、视频） | Gemma 4 12B (Apache 2.0) | 无编码器（Encoder-Free）设计；官方提供 QAT int4 构建版本 |
| 单卡推理模型，Apache 2.0 | Nanbeige4.3-33B（2026 年 10 月 24 日发布；33B 稠密模型，支持高达 524K 上下文） | 10 月 31 日起提供 FP8、INT8 和 INT4 版本；Artificial Analysis Intelligence Index v5.0.1 评分为 20，与 xhigh 模式下的 Qwen3.8-27B 打平，但在该榜单上消耗了 1.6 亿输出 Token（中位数为 7770 万），因此单任务成本更高；无公开 API |
| 本地编码智能体（Coding Agent） | MiMo-V2.6-Distill-Qwen-9B (MIT) | 厂商报告 SWE-bench Verified 达到 61.1% |
| 笔记本端推理模型 | Ternary Bonsai 2 27B (Apache 2.0) | 需要 PrismML 修改版运行时分支 |

上线前务必检查模型卡（Model Card）中的推理引擎版本锁定要求。IBM 的 **Granite Switch 4.1**（8B 和 30B，Apache 2.0 协议，模型卡日期为 2026 年 10 月 14 日）在一个服务接口背后打包了 Granite 4.1 基座模型、两个 aLoRA 适配器（用于安全检测的 guardian-core 和用于对标注选项打分的 decision）以及一个 470M 的 Granite Speech 5.0 编码器，这是将多个专家能力打包为单个模型交付的巧妙方式。但它的可选 vLLM 后端版本被锁定在 `>= 0.26.0, < 0.31.0`，低于本指南规定的 vLLM 安全底线（参见[推理服务基础设施](06-serving-infrastructure.md#operational-posture)），因此用 vLLM 部署它意味着运行一个存在已知安全公告的引擎版本。当模型锁定的引擎版本范围排除了你的安全底线时，应当让 CI 直接失败拦截。

---

## 从原型到生产 <a id="prototype-to-production"></a>

1. **原型验证**：使用 Ollama（CLI）或 LM Studio（GUI）搭配 GGUF Q4_K_M 模型；在能够达标的最小模型上验证质量与 Prompt。
2. **选择最大可用模型与最佳量化级别**：在为 KV Cache 留出余量的前提下，挑选目标硬件能装下的最大模型与最高精度量化版本。
3. **切换推理服务引擎**：对于任何并发服务端点，切换为 vLLM（NVIDIA 或 AMD）、vllm-metal（Apple Silicon）、SGLang 或 TensorRT-LLM（追求极致 NVIDIA 性能）。保持兼容 OpenAI 的 API，这样应用层代码几乎无需改动。
4. **面向移动端或边缘端**：首先检查平台内置模型（iOS 27 上的 Apple Foundation Models 框架）。否则导出至 ExecuTorch、Core ML 或 ONNX Runtime / MLC LLM，量化至 4-bit（优先采用厂商 QAT 构建版本），并确保内存预算低于 4 GB RAM 且满足带宽限制。

常见陷阱：把 Ollama 或 LM Studio 当成生产服务器使用（高负载下会串行排队）；估算内存时忘记计入 KV Cache（长上下文乘以并行槽位数很容易占满内存）；过度量化（Q2/Q3 会严重损害推理能力）；把“vLLM 胜过 Ollama”混淆为“GPU 胜过 Mac”；误以为 NPU 的 TOPS 算力等同于 LLM 推理速度；引擎与硬件错配（vLLM 以 GPU 优先，但如今已可通过 vllm-metal 运行在 Apple Silicon 上；MLX 仅限 Apple 平台；llama.cpp 是通用可移植兜底方案）；以及在未确认运行时能否加载的情况下就贸然采用冷门低比特格式。

**成熟度评估：** 服务端本地部署已达到生产成熟度（vLLM 搭配 OpenAI 兼容 API 已广泛部署）。端侧与移动端对于*小型*稠密模型（1B 以下至 3B）以及操作系统内置模型已达到生产就绪状态，但对前沿大模型尚未就绪。将 NPU 作为主力 LLM 推理引擎仍处于早期阶段；在 2026 年，独立 GPU 和大统一内存 Mac 依然是严肃本地部署的两条主流路线。基准测试也在跟进：MLPerf Inference v6.1 新增了包含持续增长多轮上下文的边缘智能体（Edge Agentic）测试项目。

---

## 面试问题 <a id="interview-questions"></a>

### 问：某团队用 Ollama 完成了原型开发，现在想将其作为共享 API 上线。需要改动什么，为什么？

**高分回答：**
Ollama 不适合用作共享服务端点。它以有限的并行度处理请求，并将超出请求按先进先出队列排队，因此在高并发下延迟会急剧飙升，请求也会开始报错。解决办法是将推理服务引擎切换为 vLLM（或 SGLang、TensorRT-LLM），同时保留相同的 OpenAI 兼容 API，使应用代码几乎无需修改。vLLM 胜在架构而非简单调参：PagedAttention 将 KV Cache 存储在非连续块中以消除绝大部分内存浪费，而连续批处理会在批次执行中途将已完成请求换出并换入排队请求，从而将并发需求直接转化为吞吐量。第一方基准测试表明，其在高负载下的吞吐量约高出一个数量级，尾延迟也大幅降低。我还会根据目标 GPU 合理匹配模型规模与量化等级并预留 KV Cache 余量，同时补齐 Ollama 所不具备的自动扩缩容与监控能力。

### 问：什么时候你会选择本地或端侧推理，而不是云端 API？

**高分回答：**
当数据因隐私或驻留合规要求不能离开本地设备时、当系统必须支持离线或物理隔离运行时、当我需要通过消除网络往返来获得最低延迟时，或者当我拥有稳定高并发流量且包月 GPU 比按 Token 计费更便宜时——例如两张租赁的 H100 对比 \$2/\$10 定价的 API 层级，在约每月 10 亿 Token 时即可打平成本，但面对最低价位的 API 层级则无法打平。如果是追求前沿模型质量、需求存在波峰波谷导致 GPU 闲置浪费、请求量低于盈亏平衡点，或者团队缺乏运维推理服务栈的工程能力，我就会坚持使用云端 API。在实践中通常采用混合架构：小型、高隐私或离线路径使用量化模型在本地运行，而重型、前沿或突发流量路径则路由到云端。具体到手机端，考虑到内存和带宽受限，我会规划 1B 以下至 3B 的稠密模型，或者在有平台支持时直接使用操作系统内置模型。此外，在假设云端链路属于 ZDR 之前，我还会逐个模型核查数据保留条款，因为如今部分前沿层级已强制要求数据保留或安全监控。

### 问：你正在为一款 iOS 应用上线 AI 功能。你会自己打包模型，还是使用 Apple 的 Foundation Models？

**高分回答：**
先从操作系统内置模型开始，只有充分证明必要性时才自己打包模型。Apple 的端侧模型随系统自带，因此无需额外下载、不会增加应用安装包体积，也不会有第二个模型来抢占内存；第三代模型家族还新增了一个 20B 稀疏端侧模型，其专家权重常驻闪存并按请求换入 DRAM，并且自带升级至 Private Cloud Compute 以处理更重度推理的路径。我会先用自己的评测集（Eval Set）针对系统模型做原型验证。只有在以下情况我才会自己打包模型：评测显示系统模型无法胜任该任务（例如未针对特定领域调优，或无法稳定满足严格的输出格式要求）、需要 iOS 与 Android 两端行为完全一致，或者必须兼容不支持 Apple Intelligence 的旧设备。如果必须自行打包，我会选择能够达标的最小专用模型（200M 以下的工具调用模型或 1-3B 稠密模型），采用厂商 QAT int4 构建版本，通过 Core ML 或 ExecuTorch 导出，并在系统模型可用的设备上仍将其作为默认路径。无论选择哪种方案，评测集才是核心资产，因为操作系统内置模型会随着每次系统更新而发生变化。

---

## 参考资料 <a id="references"></a>

- Red Hat Developer，[《Ollama 与 vLLM：性能基准测试深度剖析》](https://developers.redhat.com/articles/2025/08/08/ollama-vs-vllm-deep-dive-performance-benchmarking)
- vLLM，[官方文档](https://docs.vllm.ai/) 与 [PagedAttention 技术博客](https://blog.vllm.ai/2023/06/20/vllm.html)
- Ollama，[现已在 Apple Silicon 上由 MLX 驱动](https://ollama.com/blog/mlx) 与 [并发 FAQ](https://docs.ollama.com/faq)
- PyTorch，[ExecuTorch 1.0 发布介绍](https://pytorch.org/blog/introducing-executorch-1-0/)
- Chandra 与 Krishnamoorthi (Meta)，[《端侧 LLM：2026 年现状综述》](https://v-chandra.github.io/on-device-llms/)
- Apple 机器学习研究，[《推出第三代 Apple Foundation Models》](https://machinelearning.apple.com/research/introducing-third-generation-of-apple-foundation-models)
- vLLM，[vllm-metal 发布版本](https://github.com/vllm-project/vllm-metal/releases)
- PrismML，[Ternary Bonsai 2 27B](https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf)

---

*下一章：[提示词工程基础](../05-prompting-and-context/01-prompt-engineering-fundamentals.md)*
