# PagedAttention

PagedAttention 是高吞吐推理服务引擎（vLLM、SGLang、TensorRT-LLM）背后的核心基础算法。它解决了此前一直限制 LLM 可扩展性的“内存碎片（Memory Fragmentation）”问题。

## 目录

- [连续内存问题](#the-contiguous-memory-problem)
- [PagedAttention 的工作原理](#how-pagedattention-works-vllm)
- [虚拟内存管理（Block Manager）](#managing-virtual-memory-block-manager)
- [KV Cache 共享（写时复制）](#kv-cache-sharing-copy-on-write)
- [面试题](#interview-questions)
- [参考文献](#references)

---

## 连续内存问题 <a id="the-contiguous-memory-problem"></a>

标准深度学习框架以大块连续内存的形式分配显存。
对于一次 LLM 请求，你可能会按 `max_sequence_length` 为 8192 个 Token 预先分配内存。

**资源浪费所在：**
1. **内部碎片（Internal Fragmentation）**：如果用户只生成了 10 个 Token，预留内存块中 99.9% 的空间都被浪费了。
2. **外部碎片（External Fragmentation）**：即使总空闲内存很高，内存也会被切割成过小的零散间隙，无法容纳新的“大内存块”。

---

## PagedAttention 的工作原理（vLLM） <a id="how-pagedattention-works-vllm"></a>

PagedAttention 的设计灵感源自操作系统中的虚拟内存（Virtual Memory）机制。

1. **Token 切分为块（Tokens to Blocks）**：请求的 KV Cache 被切分为固定大小的小**块（Block）**（例如每个块包含 16 个 Token）。
2. **逻辑内存与物理内存分离（Logical vs. Physical）**：模型以为自己正在对一段连续序列（逻辑内存）执行注意力计算，但实际上这些块分散存储在显存（VRAM，物理内存）的各个位置。
3. **查找表（The Lookup Table）**：通过一张**块表（Block Table）**将逻辑块索引映射到物理内存地址。

**核心收益**：内存浪费从约 60%–80% 大幅降至 **4% 以下**。

---

## 虚拟内存管理（Block Manager） <a id="managing-virtual-memory-block-manager"></a>

推理服务框架（vLLM、SGLang）充当着 GPU 的“微型操作系统”。

- **分配（Allocation）**：当新请求到来时，块管理器（Block Manager）会为其分配一组空闲的物理块。
- **抢占（Preemption）**：如果显存（VRAM）已满，调度器（Scheduler）会抢占低优先级请求并释放其占用的块，后续再通过重计算或从更慢的存储层级重新加载来恢复其 KV Cache。
- **分层卸载（Tiered Offload）**：当块从 HBM 中被驱逐（Evict）时，不再意味着必须直接丢弃销毁。vLLM 的分层 KV 卸载会将块复制到锁页主机内存（Pinned Host DRAM），并可从主机内存进一步落盘至磁盘、对象存储或对等节点（Peer Nodes）；SGLang 的 HiCache 也在 GPU、主机内存与存储后端之间实现了相同机制。块表正是让这一机制保持低开销的关键：每个块都是固定大小的单元，可直接进行迁移、哈希计算与共享。详见 [KV Cache 与上下文缓存](02-kv-cache-and-context-caching.md#context-caching-self-hosted)。

---

## KV Cache 共享（写时复制，Copy-on-Write） <a id="kv-cache-sharing-copy-on-write"></a>

PagedAttention 能够极其轻松地实现“公共前缀（Common Prefixes）”的共享。

**典型场景**：100 位用户正在使用同一个包含 5,000 个 Token 的系统提示词（System Prompt）进行对话。
- **传统方案**：将该 5,000-Token 的 KV Cache 存储 100 份（在 VRAM 中占用 **50 万个 Token** 的空间）。
- **PagedAttention**：通过块表仅存储 **1 份**，并让全部 100 位用户的逻辑块都指向相同的物理块。
- **写时复制（Copy-on-Write）**：当某位用户开始生成专属的新 Token 时，系统只会为该用户创建新的物理块，而共享的物理块保持不变。

**引擎如何识别共享前缀。** vLLM 的自动前缀缓存（Automatic Prefix Caching）会将每个完整块与其前面所有内容的哈希值联合计算哈希，从而使相同的前缀映射到完全一致的块哈希；SGLang 的 RadixAttention 则在基数树（Radix Tree）中维护相同的信息。生产环境中有两个关键细节：
- **哈希值必须在多节点之间保持确定性**，分布式 KV 共享才能命中。vLLM v0.29.0 将其前缀缓存的根哈希（Root Hash）改为了确定性计算，因此不再需要跨副本固定 `PYTHONHASHSEED`。
- **缓存共享必须严格遵守多租户隔离（Multi-Tenant Isolation）。** 共享块同时也是一个定时侧信道（Timing Side Channel）；因此引擎会在哈希中混入按租户隔离的 `cache_salt`，且每条 API 路径都必须正确应用该盐值。vLLM 曾为此付出过惨痛教训：在 0.30.0 版本之前，Responses API（`/v1/responses`）上的工具调用续写轮次（Tool-Continuation Turns）遗漏了该盐值（漏洞编号 GHSA-935w-9g4m-p28p）。当前 vLLM 的安全基线已由后续安全公告重新确立，而非止步于此漏洞；详见 [LLM 安全](../12-security-and-access/01-llm-security.md)。

---

## 面试题 <a id="interview-questions"></a>

### Q：为什么 PagedAttention 能显著提升吞吐量？

**高分回答：**
PagedAttention 通过支持大得多的**批大小（Batch Size）**来提升吞吐量。由于它消除了内部和外部内存碎片，我们可以在同一块 GPU 显存（VRAM）中装入更多请求。在传统推理服务中，由于必须按最大长度“预留”内存块，可能只能同时容纳 4 个请求；而使用 PagedAttention 后，因为只为实际存在的 Token 分配内存，我们可以同时容纳 20 到 30 个请求。更大的批处理规模带来了更高的 GPU 利用率，以及显著提升的总 Token 生成吞吐量（Tokens/s）。

### Q：请解释 vLLM 上下文中的“块表（Block Table）”。

**高分回答：**
块表是一种映射数据结构，用于弥合“模型期望读取连续数据”与“物理显存中数据分散存储”之间的鸿沟。表中的每一项对应一个由 Token 组成的“逻辑块（Logical Block）”，其中记录了该块对应的 Key 和 Value 张量实际存储在 GPU 显存中的物理地址。这使得推理框架能够以小粒度动态分配和释放显存，从而支持基于写时复制的前缀共享、无碎片抢占，以及将内存块卸载到主机内存或磁盘并在需要时重新加载回显存。

---

## 参考文献 <a id="references"></a>
- Kwon 等人，《Efficient Memory Management for Large Language Model Serving with PagedAttention》（SOSP 2023）
- vLLM 官方文档，《PagedAttention Logic》（2024）
- Zheng 等人，《SGLang: Efficient Execution of Structured Language Model Programs》（RadixAttention，2024）

---

*下一篇：[推理服务基础设施](06-serving-infrastructure.md)*
