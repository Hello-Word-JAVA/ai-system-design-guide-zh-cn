# 服务基础设施

大规模部署 LLM 需要一个能够处理负载均衡、模型并行（Model Parallelism）与多租户隔离（Multi-Tenant Isolation）的基础设施层。行业重心已从“服务单个模型”转向“编排推理集群（Orchestrating an Inference Fleet）”：基于 KV Cache 感知的路由、分离的预填充（Prefill）与解码（Decode）资源池，以及在高端层级中为不同计算阶段配备不同的专用芯片。

## 目录

- [推理网关](#the-inference-gateway)
- [模型并行（张量、流水线、专家、上下文）](#model-parallelism)
- [多 GPU 编排](#multi-gpu-orchestration)
- [流式传输与长连接](#streaming-and-long-lived-connections)
- [推理引擎（2026 年 11 月）](#inference-engines-november-2026)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 推理网关 <a id="the-inference-gateway"></a>

网关是 AI 工作负载的“流量控制器”。

| 组件 | 职责 |
|---|---|
| **鉴权与限流（Auth & Rate Limiting）** | 基于 Token 的配额管理与租户隔离。 |
| **模型路由（Model Router）** | 将请求定向至特定模型版本（金丝雀发布 / A-B 测试）。 |
| **KV 感知路由（KV-Aware Router）** | 结合负载与预测延迟加权，将请求发送至缓存中已持有其前缀的副本。它取代了简单的粘性会话（Sticky Sessions）：例如 Kubernetes Gateway API Inference Extension（GAIE）搭配 llm-d Endpoint Picker，或 NVIDIA Dynamo 的路由器。Google 报告称，多集群 GKE Inference Gateway 的路由开销低于 1%。 |
| **准入控制与故障转移（Admission & Failover）** | 在流式连接打开前拒绝超长上下文或超载请求；若超时仍未收到任何 Token，则故障转移至另一后端（例如 Envoy AI Gateway v1.1 的 `streamIdleTimeout`）。 |
| **输出过滤（Output Filter）** | 对流式响应进行实时安全合规与个人敏感信息（PII）脱敏。 |

网关同时集中保管你所拥有的全部模型提供商凭证，这使其成为首要攻击目标。仅在 2026 年，LiteLLM 就接连曝出：一处未授权远程代码执行漏洞（CVE-2026-37004，CVSS 9.8）、一处经身份验证后可通过 `api_base` 重定向将运维人员存储的模型提供商密钥发送至攻击者主机的漏洞（CVE-2026-84377）、一处可导致企业版许可代理主密钥（Master Key）泄露的未授权文件读取漏洞（GHSA-w4c7-34wj-hqm8，CVSS 10.0），以及 10 月 21 日发生的投毒事件——攻击者利用窃取的 CI 凭证发布了包含 PyPI wheel 包与容器镜像的投毒版 1.107.0。这些被投毒的镜像甚至带有 LiteLLM 旧 cosign 密钥的有效签名，因此即使 `cosign verify` 验证通过也毫无意义；LiteLLM 于 10 月 23 日轮换了密钥，并指引用户升级至 1.108.0（11 月 4 日发布）。请像对待任何面向公网的服务一样锁定并及时修补网关版本，并对路由参数采用白名单机制，绝不直接采信客户端传入的参数。在调用托管 API 时，故障转移必须能够跨越不同厂商，因为单一厂商的故障会同时波及其 API、聊天应用和编程 Agent：OpenAI 在 2026 年 9 月 29 日的事故令上述三项服务同时中断约 5 小时 20 分钟；Anthropic 的状态页面在 8 月 16 日至 9 月 29 日期间也记录了至少 12 起重大或严重故障。关于网关设计的深入探讨，请参阅[AI 网关章节](../11-infrastructure-and-mlops/03-ai-gateways-and-model-routing.md)。

---

## 模型并行 <a id="model-parallelism"></a>

对于单张 GPU 无法容纳的模型（例如 Llama 3.1 405B 仅 BF16 权重就需要约 810 GB 显存，这还不算任何 KV Cache），我们必须对其进行切分。

### 1. 张量并行（Tensor Parallelism, TP）
将单个网络层/张量切分到多张 GPU 上。
- **延迟**：低（最快）。
- **通信量**：高（需要 NVLink）。
- **行业标准**：90% 生产环境服务的默认选择，适用于单节点内（8x GPU）或单一 NVLink 域内（例如 NVL72 机架上的多达 72 张 GPU）。

### 2. 流水线并行（Pipeline Parallelism, PP）
将不同网络层切分到不同设备（例如第 1-40 层放在 GPU 1，第 41-80 层放在 GPU 2）。
- **延迟**：在 GPU 上较高（存在微批次处理 Micro-batching 开销）。
- **效率**：利用率较低（存在流水线气泡 Bubble Time）。
- **行业标准**：用于跨越多个节点的超大规模模型。但也有证明该规律的例外：晶圆级（Wafer-scale）系统会在层边界进行流水线切分，因为晶圆之间只需传输激活值（Activations）；OpenAI 曾以此方式在多套 Cerebras CS-3 系统上预览演示 GPT-5.6 Sol Ultrafast，输出速率高达 750 tok/s。

### 3. 专家并行（Expert Parallelism, EP）
将混合专家（MoE）模型的各个专家分散部署在多张 GPU 上，并通过 All-to-All 通信交换将每个 Token 的隐藏状态路由至持有其所选专家的 GPU（DeepEP 是常用的内核库）。EP 配合数据并行注意力（Data-Parallel Attention）是 DeepSeek、Kimi 和 Qwen 级别 MoE 模型的标准部署布局。

### 4. 上下文并行（Context Parallelism, CP）
将超长序列切分到多张 GPU 上。解码上下文并行（Decode Context Parallelism, DCP）会对极长上下文的 KV Cache 进行分片；SGLang 在其默认的 Blackwell MLA 后端上运行 DCP，并已验证在分离式服务（Disaggregated Serving）下配合 DCP 的 DSpark 投机采样可在 8x B300 上支持高达 256K 的输入长度。

### 5. 注意力-FFN 分离（Attention-FFN Disaggregation，实验性）
将注意力层（持有 KV Cache）与 FFN 或专家层作为独立扩缩容的服务分别运行。vLLM 已推出面向 NVIDIA GPU 和 Ascend NPU 的 MoE 实验性插件，NVIDIA 也将该架构列为 Vera Rubin 搭配 Groq 3 LPX 的服务模式之一。

---

## 多 GPU 编排 <a id="multi-gpu-orchestration"></a>

Kubernetes 是默认的基础底座，其上叠加了面向 LLM 的编排层：**KubeRay** 用于基于 Ray 的推理服务，**LeaderWorkerSet** 用于管理多节点副本，**llm-d** 基于 Gateway API Inference Extension 提供 KV 感知路由与自动扩缩容，而 **NVIDIA Dynamo** 则作为统筹编排层位于 vLLM、SGLang 和 TensorRT-LLM 之上。

- **异构集群（Heterogeneous Clusters）**：在同一集群中混用 H100 运行前沿大模型、L4 运行小模型。同一资源池内混合不同厂商加速卡也已进入基准测试阶段：Cisco 在 MLPerf Inference v6.1 提交的方案中，将 8 张 H200 与 8 张 MI350X 作为同一个推理池运行。
- **自动扩缩容（Autoscaling）**：依据 **KV Cache 利用率**和请求队列深度进行扩缩容，而非传统 CPU 或常规内存占用率。Dynamo 的 Kubernetes 规划器还可将扩缩容上限钳位在总 GPU 功耗预算之内。
- **冷启动（Cold Start）**：模型加载耗时主导了横向扩容速度。vLLM v0.30.0 的 **Fast Start**（`--load-format ipc_cache`）通过每卡守护进程常驻已量化且按张量并行分片的权重，并在引擎重启时经由 CUDA IPC 直接映射加载。SGLang 的重叠检查点预备（`--startup-weight-load-mode overlap`）使 Qwen3-32B 在 H100 上的启动速度提升了 2.38 倍（35.6 秒对比 84.8 秒）。
- **基于仿真的容量规划（Plan by simulation）**：SGLang 的纯 CPU 仿真器（Simulator）结合延迟模型运行真实调度器与缓存逻辑，对 TTFT 的预测误差在约 6% 以内（在 32K 至 128K 轨迹上最高约 10%）；Dynamo 的 AISimulate（原名 AIConfigurator）可执行配置搜索。在采购或租赁 GPU 之前，应先进行仿真评估。

---

## 流式传输与长连接 <a id="streaming-and-long-lived-connections"></a>

LLM 几乎总是通过 **Server-Sent Events (SSE)** 或 **WebSockets** 提供服务。

**基础设施挑战**：传统负载均衡器（四层 L4）难以应对长生命周期的 AI 连接。
- **解决方案**：使用能够理解“序列结束（End of Sequence）”Token 的**七层负载均衡器（Layer 7 Load Balancers）**（如 Envoy/Istio），从而可以在用户的不同轮次（Turns）*之间*重新均衡流量，而不仅仅局限于连接建立层面。
- **在首个 Token 返回前失败，而非之后。** Envoy AI Gateway v1.1 若在 `streamIdleTimeout` 内未收到任何 Token，可故障转移至下一个后端；一旦已有 Token 开始流式输出，后端故障则会表现为 504 错误，而非静默返回重复回答。Dynamo 的前端同样会在流打开前拒绝超长上下文请求，并在过载时返回 503。首个 Token 之后的重试职责应交由客户端或 Agent 循环承担，且必须配合幂等（Idempotent）的工具调用。

---

## 推理引擎（2026 年 11 月） <a id="inference-engines-november-2026"></a>

推理引擎的选择已不再是单纯比较“谁最快”。各主流引擎已分别在特定工作负载类别中确立优势，且大型集群中通常会在引擎之上部署统一编排层（Dynamo 或 llm-d）。正确的策略是按工作负载匹配引擎，并将其锁定在已打补丁的稳定版本上。

| 组件 | 当前版本（截至 2026 年 11 月 6 日） | 关键变更与影响 |
|---|---|---|
| **vLLM** | v0.33.0（11 月 2 日）；约每两周发布一次 | 0.33 破坏性变更：仅提供 CUDA 13.0 wheel 包与镜像（已放弃 CUDA 12.9 构建；NVIDIA 要求 CUDA 13.x 需搭配 580 或更高版本驱动）、PyTorch 2.14.0、默认 ROCm 构建升级为 ROCm 10.0（ROCm 7.2 仍以 `-rocm72` 后缀发布）、在生成暂停期间收到的请求返回 HTTP 503、NIXL 连接器需 NIXL 1.5+、移除旧版 Ray 编译图执行器，以及移除 Medusa 和 MLP 投机解码器。同时为支持的生成模型默认开启 OpenAI 兼容的 `/v1/decisions` 接口，并新增看门狗以转储卡死进程的堆栈跟踪。0.32（10 月 18 日）破坏性变更：默认 CORS 来源从 `*` 收紧为无（浏览器客户端需配置 `--allowed-origins`）、最低要求 Python 3.11、移除级联注意力（Cascade Attention），且 `max_tokens` 现仅作为输出上限而非从上下文窗口中预先保留，需重新核算容量模型。此外新增默认启用的 `POST /v1/systemone` 决策端点。自 v0.29 起默认启用 Model Runner V2；支持 Fast Start 与分层 KV 卸载至磁盘。 |
| **SGLang** | v0.5.23（11 月 2 日） | 10 月的两处严重漏洞仍未修补（见下文）。新增可选的 `SGLANG_ZMQ_ALLOWED_PEERS`（对等节点 IP 白名单；若留空则允许所有节点）与 `SGLANG_ZMQ_SOURCE_IP`，并移除了不安全的 `weights_only=False` pickle 回退路径，因此旧版 tar 格式的 .pt 检查点将无法加载。v0.5.22（10 月 19 日）：强制要求 Python 3.11；引入 InstantTensor 加载器（项目报告称模型加载提速约 10 倍）。v0.5.21（10 月 2 日）支持 Prefill 与 Decode 实例无需重启即可切换角色，默认将前缀缓存迁移至 Rust 核心，并新增 `/v1/decisions` 与 `/v1/score` 接口。 |
| **TensorRT-LLM** | v1.2.1 稳定版（4 月 20 日）；v1.4.0rc2（10 月 28 日） | 自 1.0（2025 年 9 月）起默认采用 PyTorch 后端，无需按模型逐个构建引擎；无 v1.3 稳定版发布，各 RC 版本包含诸如移除 AutoDeploy 集成等破坏性变更。NVIDIA 于 10 月 27 日发布安全公告，修复了 `KvCacheAwareRouter` 分词器加载中的一处代码执行漏洞及两处 SSRF 漏洞，上述问题均影响 1.3.0rc24 并已在 1.3.0rc25 中修复。 |
| **NVIDIA Dynamo** | v1.6.1（10 月 27 日） | 1.6.0（10 月 22 日）在路由器入口引入可插拔流控、前端双向 TLS（mTLS）、Kubernetes 上的 LPX 组件以及基于快照的引擎故障转移，并移除了 TensorRT-LLM AutoDeploy 后端（破坏性变更）。1.6.1 更新了 CA 证书包与 Rust TLS 根证书（移除了 emSign ECC Root CA - G3 根证书，因此仅链接至该根证书的外部端点 TLS 连接将失败），并将镜像升级至 Pillow 13。内嵌引擎版本未变：vLLM 0.31.0、SGLang 0.5.21 与 TensorRT-LLM 1.3.0rc29，故其中的 vLLM 和 SGLang 均低于[运维态势](#operational-posture)中要求的安全基线。1.7.0 开发预览版（11 月 2 日）新增原生 Mistral Large 4 服务支持，但仅提供 arm64 架构镜像。 |
| **llm-d / GAIE** | llm-d v1.0.0（10 月 20 日）；GAIE v1.6.2（9 月 17 日） | 支持具备优先级与公平性感知的流控及过载丢弃（配置项移至 `flowControl` 下）；支持带热备的路由高可用（HA）；路由配置 API 稳定至 v1；`DisaggregatedSet` 将 Prefill 与 Decode 副本作为单一单元管理，要求 LeaderWorkerSet v0.11.1 或更高版本（发布说明警告若不满足此条件，几乎所有部署指南都会失效）。 |

### vLLM：默认的开源首选引擎

当工作负载为“连续批处理（Continuous Batching）下的 Llama / Mistral / Qwen / DeepSeek”时，[vLLM](https://docs.vllm.ai/) 依然是默认的开源引擎：模型覆盖面最广、运维最简便，且当周安全补丁响应最快。同时，它的攻击面也最大。在 2026 年 8 月 11 日至 9 月 28 日期间，vLLM 发布了超过 20 份安全公告，10 月又发布了一大批，11 月 2 日紧接着再发一份。其中具有代表性的经验教训包括：

- **CVE-2026-90553**（高危，已在 0.28.0 修复）：即使设置了 `trust_remote_code=False`，模型处理器加载器仍会执行恶意仓库中的代码。
- **CVE-2026-93592**（高危，已在 0.28.0 修复）：向 `/v1/embeddings` 或 `/pooling` 发送一条包含负数 Token ID 的未授权请求，即可污染 CUDA 上下文并导致引擎瘫痪，使所有客户端无法服务直至重启。
- **GHSA-935w-9g4m-p28p**（低危，已在 0.30.0 修复）：某条代码路径遗漏了按租户隔离的 `cache_salt`，重新暴露了跨租户前缀缓存时序侧信道（Timing Oracle）风险。
- **GHSA-4xqp-c3mv-qff7**（中危，已在 0.31.0 修复）：向 `/inference/v1/generate` 发送一条 `max_tokens` 为 null 且 `min_tokens` 过大的请求，即可杀死引擎的输入线程。此时进程依然存活且 `/health` 持续返回 200，但所有生成请求全部挂起，且没有任何机制触发自动重启。
- **CVE-2026-115915**（高危，CVSS 8.1，已在 0.32.0 修复）：图像加载器允许 Pillow 通过嗅探字节流选择解码器，而忽略声明的 MIME 类型，从而使伪装成 PNG 的 EPS 文件进入 Pillow 的 EPS 插件并调用 Ghostscript。在装有存在漏洞的 Ghostscript 版本的主机上，这将直接导致命令执行。多模态共享内存处理器缓存中的 **CVE-2026-115912** 也已在 0.32.0 中一并修复。
- **GHSA-qrj2-j723-m6w8**（中危，CVSS 5.4，无 CVE 编号，已在 0.33.0 修复）：经过精心构造的仓库可通过 `speculators_config` 中的 `verifier.name_or_path` 将 vLLM 指向任意本地目录（支持绝对路径，无需 `trust_remote_code`），使未授权客户端能够通过 `/detokenize` 读取该目录的分词器词表或查询私有检查点。该漏洞仅在加载不可控的第三方仓库时触发，而这正是共享微调或模型托管平台的典型场景。

今年早些时候，2 月份的多模态 RCE 漏洞（CVE-2026-22778，视频处理）已在 v0.14.1 中修复。**安全基线要求：至少使用 vLLM 0.32.0 及以上版本；在任何加载第三方仓库的主机上必须使用 0.33.0**。升级前请先核对破坏性默认变更，因为 0.33.0 在老旧集群上还要求升级宿主机驱动（CUDA 13 需 580+ 驱动），并新增了默认开启的路由（`/v1/decisions`），需在网关层加入白名单或予以拦截。这些教训具有普遍意义：GPU 引擎是一个共命运故障域（Shared-Fate Domain），因此必须在数据到达计算设备前完成输入校验；对媒体格式实行白名单制而非信任解码器的自动探测；在每条代码路径上为前缀缓存加盐（Salt）；仅从受信任的仓库加载模型；并且必须通过真实生成请求进行健康检查，因为存活探针在引擎完全无法提供服务时仍可能显示为绿色健康。

### SGLang：重度前缀复用与结构化输出负载

[SGLang](https://github.com/sgl-project/sglang) 在具备重度前缀复用与结构化输出的工作负载上处于领先地位：核心特性包括 **RadixAttention** 前缀缓存、与前向传播重叠的受限解码（Constrained Decoding），以及一流的 MoE 服务支持（DeepEP v2、Hopper 架构上的 W4A8 MXFP4 MoE、Blackwell 架构上的解码上下文并行）。其 v0.5.20 的基数树（Radix Tree）支持在前缀分支点缓存滑动窗口状态，在共享系统提示词（System Prompt）的 DeepSeek-V4-Flash 场景下，将 Token 命中率从 43.8% 提升至 60.8%，并将平均 TTFT 从 1.57 秒降至 1.07 秒。

**安全态势**：2026 年 3 月发生在多模态 ZMQ 代理与编码器并行分离架构中的严重 RCE 漏洞（CVE-2026-3059、CVE-2026-3060）已在 v0.5.10 中修复。5 月份披露的一批严重漏洞（CVE-2026-7301、7302、7304：调度器套接字绑定至所有网卡接口并调用 `pickle.loads`、路径穿越漏洞，以及经由自定义 Logit 处理器触发的 `dill.loads`）标注受影响版本直至 0.5.12，且未记录任何已修复版本。10 月又新增两起严重漏洞，同样未记录已修复版本：

- **CVE-2026-111391**（CVSS v4 9.2）：通过未鉴权的 `/dumper/configure` 调试端点触发 `eval()` 注入，当设置 `DUMPER_SERVER_PORT` 时该端点即被暴露。漏洞描述覆盖 0.5.10 至 0.5.22，而 v0.5.23（11 月 2 日）并未修复它：`dumper.py` 与 0.5.22 逐字节完全一致，依然将过滤字符串直接传入 `eval()`，且截至 11 月 6 日修复 PR #45998 仍未合并。
- **CVE-2026-93034**（CVSS 9.8）：ZMQ 消息解码器中存在 `pickle.loads` 调用，当数据并行注意力使用非回环（Non-loopback）地址的 `--dist-init-addr` 运行时可被远程触发。设置 `SGLANG_USE_PICKLE_IPC=false` 并不能封堵该漏洞，0.5.23 的解码器中依然调用了 `pickle.loads`；其新增的 `SGLANG_ZMQ_ALLOWED_PEERS` 白名单只是你必须主动配置的缓解措施，而非代码级修复。

因此目前没有任何已发布版本是完全无懈可击的，防御的关键在于安全配置而非单纯升级版本号。当安全公告未列出已修复版本时，务必直接阅读源码，而不要盲信版本号递增。请运行 0.5.23，在每个多节点 DP 注意力节点上配置 `SGLANG_ZMQ_ALLOWED_PEERS`，升级前转换旧版 tar 格式的 .pt 检查点，保持 `DUMPER_SERVER_PORT` 未设置状态，将 `--dist-init-addr` 及所有内部 ZMQ 或 RPC 套接字限制在回环地址或由网络策略强制隔离的 Pod 私有网络内，且严禁为不可信调用方启用自定义 Logit 处理器。满足上述安全态势后，SGLang 同样可以安全承接多模态流量；过去所谓“不要让 SGLang 跑多模态”的规则所依据的 CVE 均已被修复。

### TensorRT-LLM：追求极致 NVIDIA 吞吐量

[TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) 在纯 NVIDIA 硬件的深度调优模型上依然是吞吐量冠军，其在 Blackwell 上的定制 FP4/FP8 内核通常领先开源引擎，并与 Triton 和 NIM 深度集成。过去令运维望而却步的痛点——每个模型都需要耗时数小时构建引擎——已成历史：自 1.0 起 PyTorch 后端成为默认选项，模型加载方式与其他引擎别无二致。当前剩余的代价在于 **NVIDIA 生态锁定**以及**高度依赖 RC（候选发布版）的迭代节奏**（稳定版线仍停留在 4 月份的 v1.2.1；v1.3 在候选版阶段停留了数月却未转正，10 月又直接转向 1.4 的 RC 版本，且各 RC 版本包含破坏性功能移除）。如果你已深度绑定 NVIDIA，且手头有一两个需要榨干每一分每秒 Token 吞吐的核心旗舰模型，它物有所值；否则 vLLM 或 SGLang 才是更灵活的选择。

### 引擎之上的编排层：Dynamo 与 llm-d

在集群规模下，真正决定成本的决策（哪个副本接收请求、何时进行分离、如何扩缩容）位于引擎之上的编排层。**NVIDIA Dynamo** 基于 KV Cache 重叠度配合可插拔的评分器与选择器策略以及硬/软会话亲和性（Session Affinity）进行路由，对来自 SGLang HiCache 和 vLLM 磁盘分层缓存的事件建立索引，将短请求直接发往 Decode 节点，并在其传输层支持 TLS/mTLS；v1.6.0（10 月 22 日）向流控插件开放了请求接入入口并在 HTTP 前端增加了双向 TLS，v1.6.1（10 月 27 日）为当前稳定版。**llm-d** 在 Kubernetes Gateway API 生态中扮演同等角色，并于 10 月 20 日发布 v1.0.0，带来过载丢弃、路由高可用（HA）以及 `DisaggregatedSet` API。两者迭代均极快，务必锁定版本并仔细查阅弃用声明（如 Dynamo 的 KVBM、GAIE 移除的 Alpha API）。同时切记核查编排镜像内嵌的引擎版本：Dynamo 1.6.1 仍打包着 vLLM 0.31.0 和 SGLang 0.5.21，因此使用最新的 Dynamo 版本并不等同于运行了已打补丁的底层引擎。

同一生态中的一项精度警示：Dynamo 更新后的 Nemotron 3.5 Lightning 配方实测显示，搭配 Marlin 内核时 BF16 比 NVFP4 快 80%，搭配 CuTeDSL 时快 12%。务必针对每个模型和内核后端实测精度与性能；详情参见[量化深度解析](../03-training-and-adaptation/07-quantization-deep-dive.md)。

### 面向 MoE 的感知服务（Llama 4 Maverick、DeepSeek V4、Kimi K3）

MoE 模型打破了“服务成本随批大小（Batch Size）平滑线性扩展”的传统假设。MoE 服务引擎必须关注以下关键特性：

- **专家权重驻留（Expert weight residency）**：一个总参数 400B、每 Token 激活 17B 参数的 MoE 模型（如 Llama 4 Maverick），其绝大部分显存消耗在当前 Token 并未用到的专家上。引擎必须感知 Token 到专家的路由，并通过专家并行分散专家、常驻热点专家或流式换入冷门专家。
- **专家路由延迟（Expert routing latency）**：路由决策针对**每个 Token** 实时发生，带来不可忽视的开销。现代引擎会在批次（Batch）维度上对路由决策进行批处理合并。
- **非单调的批处理性能曲线（Non-monotonic batching profile）**：向批次中追加请求有时反而会*降低*整体吞吐量，因为新请求可能迫使一批更冷门的专家被激活。最优批大小取决于批次内**路由模式的分布情况**，而不仅仅是请求数量。
- **分阶段与分层参数（Phase-specific and tiered parameters）**：DeepSeek V4.1-Flash 在 Prefill 阶段每 Token 激活约 8B 参数，在 Decode 阶段激活 16B；Qwen3.8-Flash-Next 则增加了驻留在宿主机 DRAM 中的 51B 参数 N-gram 记忆层。因此必须分别为 Prefill 池、Decode 池和宿主机内存规划容量。
- **分组件混合精度（Precision per component）**：DeepSeek-V4 的专家权重采用 FP4，而其余大部分参数采用 FP8，因此内核对混合精度 MoE 的支持度直接决定了实际吞吐表现。

| 引擎 | 2026 年 10 月 MoE 技术路线 |
|---|---|
| vLLM 0.30+ | 专家并行；内置支持自适应验证的 DSpark/MTP 投机采样；面向稀疏 MLA 解码的 HiSparse 宿主机常驻 KV 层；实验性注意力-FFN 分离插件 |
| SGLang 0.5.20+ | DeepEP v2；Hopper 架构上的 W4A8 MXFP4 MoE（DeepSeek-V4-Flash 输出吞吐 +12%）；Blackwell MLA 上的 DCP；分离式服务下的 DSpark |
| TensorRT-LLM 1.3 及 1.4 RC 版 | FP4 MLA 与基于 MLA 的 DSpark 草稿模型（Drafter）；目前仅限 RC 版本 |

面试级核心洞察：**MoE 服务已不再是“权重更大的 vLLM”**。它是一个截然不同的调度与显存布局问题，各大引擎均已为此构建了专门的 MoE 执行路径。

### 高端低延迟层级：跨芯片分离式架构（Cross-Chip Disaggregation）

过去的捷径思维是“要想在大模型上实现 50ms 以内的 TTFT，直接调用 Cerebras 或 Groq”。而 2026 年的主流模式是**异构预填充与解码（Heterogeneous Prefill and Decode）**：用计算密集型的 HBM GPU 执行 Prefill，用 SRAM 或晶圆级硬件执行受带宽限制的 Decode。

| 硬件组合 | 当前状态 | 备注 |
|---|---|---|
| NVIDIA Vera Rubin NVL72 + Groq 3 LPX | LPX 自 2026 年 8 月 24 日起全面量产；Nebius 率先提供云服务 | 单机架配备 256 颗 LPU 与 128 GB SRAM。支持模式：P/D 分离（Rubin 负责 Prefill，LPX 负责 Decode）、注意力-FFN 拆分，或将 LPX 作为投机采样草稿器。The Register 估算，受限于 SRAM 容量，单台 LPX 机架在 100K Token 输入下的最大批大小约止步于 Batch 12 |
| AMD Helios + Cerebras WSE | 已发布；2026 年下半年率先通过 Cerebras Cloud 交付 | Helios 负责提示词与长上下文处理，Cerebras 负责解码；每瓦特 tokens/s 较纯 Cerebras 方案最高提升 5 倍（AMD/Cerebras 联合建模数据） |
| GPU + SambaNova RDU（SambaNova 与 Intel） | 架构蓝图（2026 年 4 月 8 日发布） | GPU 负责 Prefill，SambaNova RDU 负责 Decode，Intel Xeon 6 CPU 负责 Agent 工具执行 |

表格背后的两条行业事实：NVIDIA 在 2025 年 12 月与 Groq 达成的是一份非排他性技术授权加人才引进协议（条款未公开，据报道约 170 亿至 200 亿美元），GroqCloud 仍作为独立的 NVIDIA Cloud Partner 继续运营并部署 LPX 与 Rubin。SambaNova 并未被收购，它于 7 月 8 日宣布以 110 亿美元估值完成 10 亿美元首轮交割融资。

极致速度也已作为商业化 API 层级直接售卖：OpenAI 的 Ultrafast 层级定价为标准版的 6 倍，于 2026 年 9 月 29 日随 GPT-6 Astra 正式商用（GA），并于 10 月 8 日面向所有 API 用户开放 GPT-6.1 Sol（每百万 Token \$12 / \$60）。Anthropic 针对 Opus 5.5 的 fast mode（\$8 / \$40，标准版 2 倍）于 10 月 15 日结束研究预览，并同步上线 Azure Foundry 托管部署及 Google Cloud 上的 Claude 模型服务（Anthropic 托管）。上述硬件极小的 Batch 上限正是这些高速层级溢价高昂的根本原因。任何自建跨芯片分离架构都存在一笔隐性成本——在异构池之间搬运 KV Cache，规划时必须将其计入单次请求预算。

### 决策框架：按工作负载选择引擎

```mermaid
flowchart TD
    A["工作负载类型"] --> B{"是否需要高端低延迟层级？"}
    B -->|是| L["Ultrafast 或 fast-mode API 层级，或跨芯片 Prefill/Decode 分离"]
    B -->|否| C{"是否包含多模态输入？"}
    C -->|是| D["vLLM 0.33+"]
    C -->|否| E{"是否以长共享前缀或结构化输出为主？"}
    E -->|是| F["SGLang 0.5.23（锁定调试接口与 ZMQ 端点）"]
    E -->|否| G{"是否为集群规模的大 MoE 或超长上下文？"}
    G -->|是| H["Dynamo 或 llm-d 编排下的 vLLM / SGLang 分离式部署"]
    G -->|否| I{"是否纯 NVIDIA 架构、单旗舰模型且追求峰值吞吐？"}
    I -->|是| J["TensorRT-LLM"]
    I -->|否| K["vLLM 0.33+"]
```

针对实际团队部署场景的更明确映射如下：

| 工作负载 | 引擎选择（2026 年 11 月） | 核心原因 |
|---|---|---|
| 面向公众的聊天机器人（混合流量、要求极快打补丁） | **vLLM 0.33+** | 运维最省心，安全补丁发布节奏最佳 |
| JSON 函数调用后端、带长共享前缀的 Agent 循环 | **SGLang 0.5.23**（锁定版本、关闭 dumper、配置 ZMQ 对等白名单、内部套接字限于 Pod 内） | RadixAttention 前缀复用与计算重叠的受限解码 |
| 单模型延迟敏感型（单一模型、单一团队） | B300 或 Rubin 上的 **TensorRT-LLM** | 极致 NVIDIA 吞吐量，且已不再有漫长的引擎构建税 |
| 多模态（图像、音频、视频输入） | **vLLM 0.33+** | 最广泛的多模态模型支持；SGLang 在经验证的锁定版本下亦可行 |
| 推理模型（长 CoT、低并发） | 搭配模型发布方 MTP 或 DSpark 草稿器的 **vLLM** 或 **SGLang** | 受限于解码带宽；支持自适应验证的投机解码是核心杠杆 |
| 集群级 MoE（DeepSeek V4、Kimi K3、Llama 4 Maverick） | **Dynamo** 或 **llm-d** 编排下的 **vLLM** 或 **SGLang** 分离式部署 | 专家并行、KV 感知路由，以及 Prefill 与 Decode 池物理分离 |
| 极致 50ms 以下 TTFT 与超高单用户 tok/s | **API 极速层级**（Ultrafast、fast mode）或**跨芯片 P/D 分离** | 在合理 Batch 下，纯 GPU 无法在大模型上达到此类单用户生成速度 |

### 运维态势 <a id="operational-posture"></a>

- **始终运行已打补丁的版本。** 推理引擎与网关如今的 CVE 披露频率已堪比 Web 服务器。当前最低版本基线：

| 组件 | 最低版本基线 | 原因 |
|---|---|---|
| vLLM | 0.32.0；加载第三方仓库的主机需 0.33.0 | 0.33.0 修复了 GHSA-qrj2-j723-m6w8（恶意构造仓库可读取任意本地目录词表）；0.32.0 修复了可触发 Ghostscript 的图像解码漏洞（CVE-2026-115915）及 CVE-2026-115912；0.31.0 修复了 `/health` 返回绿灯但生成完全挂起的问题；更早版本则包含模型加载 RCE、引擎宕机及前缀缓存侧信道漏洞 |
| SGLang | 0.5.23，且必须叠加缓解配置 | 严重漏洞 CVE-2026-111391 与 CVE-2026-93034 均无已修复版本记录，0.5.23 亦未修复：务必配置 `SGLANG_ZMQ_ALLOWED_PEERS`，保持 `DUMPER_SERVER_PORT` 未设置，并将 `--dist-init-addr`、ZMQ 与 RPC 端点隔离在任何共享网络之外 |
| TensorRT-LLM（若使用 RC 版本线） | 1.3.0rc25 | 1.3.0rc24 存在 CVE-2026-65119（CVSS 8.4，本地向量：`KvCacheAwareRouter` 分词器加载可引入不可信代码）及两处 SSRF 漏洞 CVE-2026-65120 与 CVE-2026-24269（CVSS 均为 7.1）；NVIDIA 给出的唯一解决方案是升级 |
| Ollama（开发环境或边缘端） | 0.35.0 | CVE-2026-103663（CVSS v4 9.4）：`/api/pull` 存在路径穿越漏洞，可植入二进制文件并在重启时以 root 权限执行。绝不对外暴露 `/api/pull`；通过内部镜像源拉取所需模型 |
| LiteLLM（若使用） | 1.100.4、1.101.3、1.102.2、1.103.1 或该分支后续版本；企业版许可代理需 1.103.10、1.104.8、1.105.6 或 1.106.5 | 除早前的 `api_base` 密钥外泄修复外，还修复了 CVE-2026-114612（CVSS 9.9，内部用户提权至代理管理员，自 1.91.0 起默认可利用）与 GHSA-w4c7-34wj-hqm8（CVSS 10.0，企业版许可代理主密钥泄露）。跳过 1.107 分支，直接升级至 1.108.0（11 月 4 日）或事故后的合法 1.107 RC 版；严禁安装 1.82.7、1.82.8 或 1.107.0（已遭篡改的投毒构建；参见[加固网关](../11-infrastructure-and-mlops/03-ai-gateways-and-model-routing.md#securing-the-gateway)）；从私有镜像源按哈希校验安装，按摘要（Digest）拉取容器镜像，并将准入策略中的 cosign 密钥重新锁定为 10 月 23 日轮换后的新密钥 |

- **通过真实生成而非 Ping 进行健康检查。** 存活接口（Liveness Endpoint）只能证明 HTTP 服务器尚在运行，不能证明引擎仍在产出 Token；在 vLLM 0.31.0 修复的漏洞中，`/health` 始终返回 200 而所有生成请求全部卡死。应将走完真实生成路径的合成请求（生成少量 Token 并设硬超时）作为就绪探针（Readiness Probe），失败即重启，并在探测延迟发生漂移时告警。
- **假定单条请求即可拖垮同一副本上的所有租户。** 在网关层校验 Token ID、媒体类型与输入尺寸；当爆炸半径（Blast Radius）不可接受时，将不可信租户隔离至独立副本运行，并对引擎重启事件配置告警。
- **在第二套引擎上运行金丝雀流量。** 生产主流量跑在 vLLM 上，同时分流 1–5% 的金丝雀流量至 SGLang 或 TensorRT-LLM，一旦输出质量或延迟出现分化立即告警。这不仅能及早捕获特定引擎的缺陷，还能为你保留一条随时可用的快速迁移退路。
- **将引擎视为部署清单（Deployment Manifest）不可分割的一部分。** 模型并非简单的“Llama 4 Maverick”，而是“运行在特定硬件、特定批处理配置、特定内核后端和特定投机采样方法下的 vLLM v0.33.0 中的 Llama 4 Maverick”。请将所有这些要素全部锁定，因为版本迭代会悄然改变默认行为：例如内核后端、批预算和模型运行器，0.32 中变更了 CORS 策略与 `max_tokens` 语义，0.33 中又变更了 CUDA 版本、可用的投机采样方法，并新增了默认开启的路由。
- **信任库变更时重新构建镜像。** 2026 年 10 月 18 日，eMudhra 吊销了八张使用弱私钥的中间 CA 证书，Mozilla 与 Chrome 随即取消了对这些中间证书的信任，并着手移除 `emSign ECC Root CA - G3` 根证书。Go 1.27.3 和 1.26.10 仅在使用新工具链重新编译的二进制文件中才会取消对这些中间证书的信任，Python 技术栈需通过 certifi 2026.10.18 及以上版本同步移除该根证书，而基于 RHEL 和 UBI 的容器必须在基础镜像更新后重新构建（详情参见[LLM 安全](../12-security-and-access/01-llm-security.md#securing-the-ai-stack-itself)）。硬币的另一面是：像 Dynamo 1.6.1 这样的镜像更新可能会导致向仅链接至该已移除根证书的端点发起的出站 TLS 连接中断，因此每次升级基础镜像后都必须测试出站 TLS 连通性。
- **基于帕累托曲线（Pareto Curves）开展基准测试。** 在 Agent 流量上绘制吞吐量与交互性权衡曲线（SemiAnalysis InferenceX AgentX），并参考 MLPerf Inference v6.1——该版本新增了端到端 RAG（End-to-End RAG）和边缘 Agent（Edge Agentic）测试套件，并将投机解码扩展至 `gpt-oss-120b` 交互式场景。参见[推理基础](01-inference-fundamentals.md#measure-on-the-pareto-curve-not-at-batch-1)。
- **紧盯安全公告订阅源**，切勿只看发布说明（Release Notes）：[vLLM 安全公告](https://github.com/vllm-project/vllm/security/advisories)、[SGLang 安全公告](https://github.com/sgl-project/sglang/security/advisories)、[TensorRT-LLM CVE 列表](https://nvd.nist.gov/vuln/search/results?form_type=Basic&search_type=all&query=tensorrt-llm)，以及 [NVIDIA 产品安全中心](https://github.com/NVIDIA/product-security)——NVIDIA 在此处发布 TensorRT-LLM 与 NeMo 的安全通报，而非代码仓库的 Advisories 标签页。

---

## 面试问题

### 问：为什么在低延迟服务场景中，张量并行（Tensor Parallelism）比流水线并行（Pipeline Parallelism）更受青睐？

**高分回答：**
张量并行（Tensor Parallelism，TP）会将单层的矩阵乘法同时分布到多块 GPU 上执行，这意味着该层的延迟会按 GPU 数量成比例降低。相反，流水线并行（Pipeline Parallelism，PP）则是顺序处理不同的层。当 GPU 2 在处理第 40-80 层时，除非存在包含多个请求的深度流水线（即批处理，Batching），否则 GPU 1 会处于空闲状态。对于单个用户的请求而言，PP 会将所有 GPU 的延迟叠加在一起，而 TP 则是将延迟分摊到所有 GPU 上。其中的细微差别在于：TP 需要极高速的互联网络来完成每一层的 All-Reduce 通信，因此在慢速链路上 PP 更具优势；而在晶圆级硬件（Wafer-Scale Hardware）上，由于每个阶段的处理速度都极快，且晶圆之间仅需传输激活值（Activations），流水线并行反而能实现最快的单用户响应速度。

### 问：如何在多租户 LLM 集群中处理“噪声邻居（Noisy Neighbors）”问题？

**高分回答：**
我们通过**分层迭代级调度（Tiered Iteration-Level Scheduling）**来应对噪声邻居问题。每个租户都会被分配总 GPU 计算周期的一定“份额”。在连续批处理（Continuous Batching）循环中，调度器会确保单一租户不会占满 100% 的 KV Cache 槽位。如果租户 A 占用了过多的系统资源，调度器会优先执行租户 B 和租户 C 的“预填充（Prefill）”步骤，或者在每个周期内仅处理租户 A 的一部分解码（Decode）迭代。这一机制在网关层通过令牌桶限流（Token-Bucket Rate Limiting）强制执行，在推理引擎层通过特定的调度策略落实，并配合队列级准入控制（Admission Control，限制排队请求数与 Token 总量），从而在早期就拒绝超额负载，避免拉高所有租户的 TTFT。

### 问：单个格式错误的请求导致一个 vLLM 副本崩溃，使该副本上的所有租户全部断服。这背后有哪些架构设计教训？

**高分回答：**
GPU 推理引擎本质上是一个共命运域（Shared-Fate Domain）。在 CVE-2026-93592 漏洞中，一个向 Embeddings 端点发送负值 Token ID 的未认证请求触发了 CUDA 设备端断言（Device-Side Assertion），导致整个 CUDA 上下文遭到破坏，而任何 `try/except` 都无法捕获此类错误，因此整个引擎会直接瘫痪，直到重启才能恢复。将版本升级到 0.28.0 或更高版本可以修复该漏洞，但更深层次的教训在于架构设计。在输入到达计算设备前进行校验：确保 Token ID 处于合法范围内，在独立进程中完成媒体解码与尺寸校验，并在网关层限制请求大小。控制爆炸半径（Blast Radius）：为不可信租户以及非必需的端点划分独立的副本或资源池（如果无需使用 Embeddings 或 Pooling 路由，则直接禁用）。实现快速检测与恢复：使用能够执行真实文本生成的就绪探针（Readiness Probe），而非仅仅请求 `/health` 接口（vLLM 后续在 0.31.0 修复的另一个安全公告就涉及在 `/health` 仍返回 200 的情况下所有生成任务全部卡死的问题）；同时配置自动重启机制以及类似 Fast Start 的权重缓存方案，使重启耗时缩短至秒级而非分钟级。对于前缀缓存（Prefix Cache）也应采取同等的风险防范措施：除非所有访问路径都按租户加盐（Salt）隔离，否则它就会构成跨租户侧信道（Cross-Tenant Side Channel）。

### 问：为一个需要极高单用户每秒 Token 生成速率（TPS）的 Agent 产品设计高端低延迟服务等级。

**高分回答：**
首先，我会评估直接采购商业 API 是否足以满足需求：OpenAI 的 Ultrafast 等级（标准速率的 6 倍，支持 GPT-6 Astra 与 GPT-6.1 Sol）以及 Anthropic 为 Opus 5.5 推出的快速模式（2 倍速率，已于 10 月 15 日结束研究预览）提供的正是此类能力；对大多数团队而言，支付 2-6 倍的溢价远比自建基础设施更划算。如果选择自托管部署，2026 年的主流架构模式是跨芯片分离（Cross-Chip Disaggregation）：采用 HBM GPU（如 Vera Rubin）承担计算密集型的 Prefill 阶段，采用基于 SRAM 或晶圆级的硬件（如 Groq 3 LPX、Cerebras）承担带宽密集型的 Decode 阶段，并通过 KV 感知路由器（KV-Aware Router）动态决策何时进行分离调度。其中必须精准核算两个核心指标：其一是跨资源池之间单请求的 KV 传输开销（稠密模型每个 Token 需传输数百 KiB，而采用潜在注意力或稀疏注意力机制的模型则低得多）；其二是受限于 SRAM 容量的 Decode 批处理上限（据《The Register》估算，单台 LPX 机架在 100K Token 上下文长度下的批大小上限约为 12），这一上限直接决定了单用户成本。此外，我还会引入基于模型发布方草稿模型（Drafter）的投机解码（Speculative Decoding），仅将对延迟极度敏感的流量路由至该高端服务等级，对其单独定价，并保留纯 GPU 方案作为降级兜底，因为这些新型硬件目前在云上的可用性仍然有限。

---

## 参考资料
- Narayanan et al. "Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM" (2021)
- Shoeybi et al. "Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism" (2019)
- vLLM. [版本发布记录](https://github.com/vllm-project/vllm/releases) 与 [《分离式服务指南（Disaggregated serving guide）》](https://vllm.ai/blog/2026-09-29-disaggregated-serving-guide) (2026)
- SGLang. [版本发布记录](https://github.com/sgl-project/sglang/releases)
- llm-d. [v1.0.0 版本发布](https://github.com/llm-d/llm-d/releases/tag/v1.0.0) (2026)
- vLLM. [v0.33.0 发布说明](https://github.com/vllm-project/vllm/releases/tag/v0.33.0rc3) 与 [GHSA-qrj2-j723-m6w8](https://github.com/vllm-project/vllm/security/advisories/GHSA-qrj2-j723-m6w8) (2026)
- vLLM. [GHSA-4xqp-c3mv-qff7](https://github.com/vllm-project/vllm/security/advisories/GHSA-4xqp-c3mv-qff7)（`/health` 返回正常但引擎卡死）与 [GHSA-h3rc-j82p-2c3h](https://github.com/vllm-project/vllm/security/advisories/GHSA-h3rc-j82p-2c3h) (CVE-2026-115915)
- NVIDIA. [Dynamo 版本发布记录](https://github.com/ai-dynamo/dynamo/releases)（v1.6.0 与 v1.6.1）、[TensorRT-LLM 安全公告](https://raw.githubusercontent.com/NVIDIA/product-security/main/2026/5883/5883.md)（2026 年 10 月 27 日）与 [《Groq 3 LPX 现已全面投产》](https://nvidianews.nvidia.com/news/nvidia-groq-3-lpx-now-in-full-production-with-world-class-speed-for-agentic-ai) (2026)
- Kubernetes SIGs. [Gateway API Inference Extension v1.6.0](https://github.com/kubernetes-sigs/gateway-api-inference-extension/releases/tag/v1.6.0)
- MLCommons. [MLPerf Inference v6.1 评测结果](https://mlcommons.org/2026/09/mlperf-inference-v6-1-results/) (2026)

---

*下一篇：[成本优化实战手册](07-cost-optimization-playbook.md)*
