# 批处理策略

批处理（Batching）是提升 LLM 吞吐量并降低成本的核心杠杆。推理服务框架已经从简单的请求级批处理，演进到子 Token 级、迭代级（Iteration-level）编排，并在大规模场景下进一步将 Prefill 与 Decode 拆分到独立的硬件上运行。

## 目录

- [静态批处理 vs. 动态批处理](#static-vs-dynamic-batching)
- [连续批处理（迭代级）](#continuous-batching-iteration-level)
- [运行中批处理（Prefill-Decode 融合）](#in-flight-batching-prefill-decode-fusion)
- [分块预填充（Chunked Prefill）](#chunked-prefill)
- [分离式预填充与解码（Disaggregated Prefill and Decode）](#disaggregated-prefill-and-decode)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## 静态批处理 vs. 动态批处理 <a id="static-vs-dynamic-batching"></a>

在传统机器学习（如分类任务）中，我们使用**静态批处理（Static Batching）**，要求所有请求具有相同的尺寸并同时开始、同时结束。由于 LLM 的输出长度各不相同，这种方式效率很低。**动态批处理（Dynamic Batching）**（如 NVIDIA Triton 中的实现）会等待一个短暂的超时窗口以收集请求并组成批次，这虽然提高了硬件利用率，但仍会将每个批次作为一个整体运行至全部完成。

---

## 连续批处理（迭代级） <a id="continuous-batching-iteration-level"></a>

连续批处理（Continuous Batching，由 Orca 和 vLLM 率先提出）允许在每一个单独的 Token 生成步结束时，让新请求加入当前批次，并让已完成的请求退出。

| 维度 | 静态批处理 | 连续批处理 |
|------|------------|------------|
| **加入/退出** | 仅在开始/结束时 | 任意迭代步 |
| **GPU 利用率** | 低（需等待最长请求） | 高（始终保持饱和） |
| **吞吐量** | 1x | **4x - 10x** |
| **延迟** | 最短请求的延迟最高 | 均衡 |

**准入控制（Admission Control）与批处理同样重要。** 连续批处理器会毫无节制地接收新任务，直到排队延迟彻底拖垮所有请求的 TTFT。vLLM v0.29.0 新增了 `--max-num-queued-reqs` 和 `--max-num-queued-tokens` 参数，使推理引擎能够尽早拒绝过载请求；网关可将其视为信号把请求路由到其他副本，而不是堆积起一个无界队列。

---

## 运行中批处理（Prefill-Decode 融合） <a id="in-flight-batching-prefill-decode-fusion"></a>

此前，推理服务引擎每次只能处理一批“Prefill”（计算密集型）任务，或者处理一批“Decode”（访存密集型）任务。
**运行中批处理（In-Flight Batching）**（TensorRT-LLM 的方案；vLLM 和 SGLang 则通过 Chunked Prefill 实现相同效果）允许将两类任务混合执行：
- 1 个请求处于 Prefill 阶段。
- 15 个请求处于 Decode 阶段。
- **优势**：处于 Prefill 阶段的请求能够充分利用 GPU 空闲的计算核心，同时处于 Decode 阶段的请求充分利用显存带宽。

---

## 分块预填充（Chunked Prefill） <a id="chunked-prefill"></a>

超大上下文的 Prompt（1M+ Token）在 Prefill 阶段可能会阻塞整个批次长达数秒，从而引发“卡顿（Stall）”。

**解决方案：分块预填充（Chunked Prefill）**
推理引擎不再一次性预填充 128k 个 Token，而是将 Prefill 拆分为更小的块（Chunk），并与其余用户正在进行的 Decode 步骤交错执行。即使有重型请求到达，这也能维持稳定的 **TPOT**。每步的 Token 预算是核心调优旋钮：vLLM 在 v0.28.0（2026 年 8 月）将默认的 `max_num_batched_tokens` 从 8,192 提高到了 16,384，以略微增加词元间延迟（Inter-Token Latency，ITL）为代价换取更高的 Prefill 吞吐量。如果你的 SLO 受限于 ITL，则应调低该值。

---

## 分离式预填充与解码（Disaggregated Prefill and Decode） <a id="disaggregated-prefill-and-decode"></a>

Chunked Prefill 让两个瓶颈截然相反的阶段共享同一个 GPU 资源池。**分离式服务（Disaggregated Serving）**则为每个阶段分配独立且按需配置（甚至采用不同硬件构建）的资源池，并在两者之间传输 KV Cache。

```mermaid
flowchart LR
    R[请求] --> G[路由器]
    G -->|短 Prompt| D[Decode 资源池]
    G -->|长 Prompt| P["Prefill 资源池（计算受限）"]
    P -->|通过 RDMA 或 NVLink 传输 KV| D
    D --> S[流式输出 Token]
```

- **将收益定义为有效吞吐量（Goodput）**，即同时满足 TTFT 和 ITL SLO 的请求速率，而非峰值吞吐量。Prefill 突发流量不再阻塞 Decode，且两个资源池可以独立扩缩容。
- **评估 KV 传输开销。** BF16 精度下的 Llama-3.1-70B 每个 Token 需存储 320 KiB 的 KV 数据，因此一个 10k Token 的 Prompt 需要向 Decode 侧传输约 3 GB 数据——在 400 Gb/s 带宽下大约耗时 65 ms，这部分时间会直接计入 TTFT。对于短 Prompt 而言，传输开销大于其节省的收益，这正是 NVIDIA Dynamo v1.5 将短请求直接发往 Decode 池的原因（条件式分离旁路，Conditional Disaggregation Bypass）。
- **底层管线已进入上游主线。** vLLM 内置了十余种 KV 连接器（如 NIXL、LMCache、Mooncake、FlexKV、AMD MoRI-IO，以及支持链式组合的 MultiConnector），并且分词（Tokenization）可以下沉到纯 CPU 前端，使 GPU 仅处理“Token 输入、Token 输出”。
- **分离架构不止于 P/D。** 编码器分离（Encoder Disaggregation）将多模态编码器拆分出去；一项实验性的 vLLM 插件（2026 年 7 月）进一步将 MoE 模型的注意力层与 FFN/专家层拆分为可独立扩缩容的服务。硬件厂商也在推动跨芯片架构方案：GPU 负责 Prefill，SRAM 或晶圆级芯片负责 Decode（如 NVIDIA Rubin 搭配 Groq 3 LPX、AMD Helios 搭配 Cerebras），详情见[服务基础设施](06-serving-infrastructure.md)。

---

## 面试问题 <a id="interview-questions"></a>

### Q：为什么连续批处理在 LLM 场景下优于静态批处理？

**高分回答：**
静态批处理会强制同一批次中的所有请求等待生成长度最长的那个请求完成（即“长尾”问题）。如果一个用户请求生成 500 个 Token，而另一个用户只请求 5 个 Token，那么在其余 495 个周期里，原本分配给 5-Token 用户的 GPU 资源就会一直处于闲置状态。连续批处理允许 5-Token 用户的请求在生成最后一个 Token 后立即退出 GPU，将释放出的显存（VRAM）和计算槽位分配给队列中的新请求。这从而在整个硬件集群层面最大化了“每秒生成 Token 数（Tokens per Second）”。

### Q：什么是 LLM 服务中的“卡顿（Stall）”，Chunked Prefill 是如何缓解它的？

**高分回答：**
当一个体量巨大的新请求到达，且其（高度计算密集的）Prefill 阶段需要耗时 2-3 秒才能完成时，就会发生“卡顿”。在此期间，GPU 全力忙于处理该 Prefill，无法为处于“Decode”阶段的现有用户生成 Token，导致这些用户的 TPOT 急剧飙升。Chunked Prefill 将这 3 秒的 Prefill 拆分成多个 200 ms 的小“分块”，每处理完一个分块，就为其他所有用户执行一轮解码，然后再继续处理下一个 Prefill 分块。这确保了所有用户都能获得一致、流畅的体验。

### Q：在什么情况下，分离式 Prefill/Decode 会优于单资源池上的 Chunked Prefill？

**高分回答：**
当 Prompt 较长，且 SLO 对 TTFT 和词元间延迟（ITL）都有严格要求时，分离式方案更具优势。Chunked Prefill 仍然需要让 Decode 步骤与 Prefill 分块共享计算资源，因此在大量长 Prompt 突发涌入时，ITL 仍会出现抖动；而分离式架构消除了这种相互干扰，并允许分别对 Prefill 和 Decode 容量进行独立扩缩容，从而提升有效吞吐量（Goodput）。其代价在于 KV 传输：对于 BF16 精度的 70B 稠密模型，每个 Token 约占 320 KiB，10k Token 的 Prompt 需要传输约 3 GB 数据，在 400 Gb/s 网络下约耗时 65 ms，因此需要高速互联，并且应当对短 Prompt 旁路分离机制。同时，它也增加了运维复杂度（需要维护两个资源池、支持 KV 感知的路由器，以及应对连接器故障）。对于中等规模的短 Prompt 对话场景，配合 Chunked Prefill 和前缀缓存（Prefix Caching）的单资源池更简单且通常已足够；而对于大规模长上下文 Agent 流量，分离式架构通常在 Goodput 上胜出，且采用紧凑型 KV（如 Latent Attention 或 Sparse Attention）的模型会进一步降低传输成本。

---

## 参考资料 <a id="references"></a>
- Yu 等人. "Orca: A Distributed Serving System for Transformer-Based Generative Models" (2022)
- NVIDIA. "TensorRT-LLM: In-Flight Batching" (2023)
- vLLM Project. "Iteration-Level Scheduling" (2023)
- Zhong 等人. "DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving" (2024)
- vLLM 官方博客. [“分离式服务指南”](https://vllm.ai/blog/2026-09-29-disaggregated-serving-guide) (2026)

---

*下一节：[PagedAttention](05-paged-attention.md)*
