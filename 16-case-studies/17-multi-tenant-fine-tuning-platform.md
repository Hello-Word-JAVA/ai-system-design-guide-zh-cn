# 案例研究：多租户微调平台

一家垂直领域 AI 厂商通过单一基础模型叠加按租户隔离的 LoRA Adapter，为 280 家客户提供服务；借助隔离训练、按租户实施的评测即产品需求文档（Eval-as-PRD）模式，以及噪声邻居（Noisy-Neighbor）缓解机制，平台将 p99 延迟稳定控制在 1.2 秒以内。

## 业务问题

一家法律科技（Legal-Tech）领域的垂直 SaaS 厂商运营着一款合同分析产品。其 280 家企业客户均要求模型遵循各自企业的合同模板、先例语料库（Precedent Corpus）以及偏好的起草风格。开箱即用的提示词工程远远不够：客户会用通用模型进行盲测 A/B 测试，一旦输出偏离其内部文风就会拒绝采购。而为每个租户单独微调一个完整模型同样不可行：以 70B 参数量为例，每个模型在 BF16 精度下体积达 140 GB，仅加载模型就需要至少两张专属 H100，这会彻底击穿单位经济效益（Unit Economics）。

约束条件：

- 280 个付费租户，数量每年翻倍
- 每个租户拥有 1,000 至 250,000 对历史合同数据（输入文本与偏好修改稿）
- 租户要求提供评测（Eval）报告，证明模型在其自有测试集上的契合度
- 单次查询延迟预算：p99 低于 1.2 秒
- 租户需满足不同的合规体系：SOC 2、ISO 27001、HIPAA、FedRAMP Moderate

团队最终选择在共享基础模型之上部署按租户划分的 LoRA Adapter。LoRA（[Hu et al., 2021](https://arxiv.org/abs/2106.09685)）和 QLoRA（[Dettmers et al., 2023](https://arxiv.org/abs/2305.14314)）已经非常成熟；vLLM 的 Multi-LoRA 服务能力（[官方文档](https://docs.vllm.ai/en/latest/features/lora/)）和 SGLang 的 Adapter 热切换机制允许大量 Adapter 在 GPU 显存中共享同一个基础模型。Anyscale 曾发布过 LoRA 与全量微调的对比分析（[Anyscale 2024 年博文](https://www.anyscale.com/blog/fine-tuning-llms-lora-or-full-parameter-an-in-depth-analysis)），而托管推理厂商提供该模式时通常带有严格的上限限制：Together AI 的专属端点（Dedicated Endpoints）针对 Llama 3.3 70B 每个端点最多仅支持加载 16 个 Adapter（[官方文档](https://docs.together.ai/docs/dedicated-endpoints/lora-adapter)），这意味着服务 280 个租户需要 18 个端点。托管微调服务也不是可靠的替代方案：OpenAI 正在逐步关停其微调平台（从未进行过微调的组织已无法再发起任务，现有客户也将在 2027 年 1 月 6 日丧失新建微调任务的能力），因此，按租户进行的定制化必须建立在平台自主可控的模型权重之上。

## 系统架构

```mermaid
flowchart TB
    subgraph Train["训练平面 (Training Plane)"]
        TENANT["租户数据"] --> ETL["按租户隔离的 ETL"]
        ETL --> ISO["隔离任务执行器"]
        ISO --> ADAPTER["LoRA Adapter 产物"]
    end

    subgraph Registry["Adapter 注册中心 (Adapter Registry)"]
        ADAPTER --> REG["Adapter 存储 S3"]
        REG --> META["元数据索引"]
        META --> EVAL["按租户划分的评测集"]
    end

    subgraph Serve["服务平面 (Serving Plane)"]
        REQ["请求"] --> AUTH["鉴权与租户 ID"]
        AUTH --> ROUTER["Adapter 路由器"]
        ROUTER --> CACHE{"Adapter 是否在 GPU 中？"}
        CACHE -->|是| INFER["vLLM Multi-LoRA"]
        CACHE -->|否| LOAD["从 S3 热切换加载"]
        LOAD --> INFER
        INFER --> RESP["响应"]
    end

    subgraph Limits["配额与隔离 (Quota and Isolation)"]
        AUTH --> QUOTA["按租户配额"]
        QUOTA --> ROUTER
    end
```

### 核心组件

| 层级 | 技术栈 | 用途 |
|------|--------|------|
| 基础模型 | Llama 3.3 70B，4-bit（AWQ） | 在所有租户间共享 |
| Adapter | 挂载于注意力层的 LoRA `r=16`，每个租户约 120 MB | 按租户进行模型适配 |
| 训练 | 基于 8x H100 节点的 DeepSpeed ZeRO-3 | 租户隔离的训练任务 |
| 推理服务 | 支持 PagedAttention 与 Multi-LoRA 的 vLLM 0.33+ | 单一基础模型承载多个 Adapter；0.32.0 是通用安全基线（它还将最低 Python 版本提升至 3.11 并默认关闭了 CORS），而 0.33.0（2026 年 11 月 2 日发布）则是加载不可信仓库主机的安全基线，代价是其仅提供 CUDA 13.0 构建版本，需要 580 或更高版本的驱动 |
| Adapter 存储 | 启用按租户独立 KMS 密钥的 S3 | 静态加密（Encrypted at Rest） |
| 评测存储 | 按租户划分的黄金测试集（Golden Set），每次重训均执行 | 按租户落地的 Eval-as-PRD |

### 训练时的数据流

1. 客户通过带有专属 IAM 角色的按租户隔离 S3 存储桶上传训练数据对；KMS 密钥按租户独立配置。
2. ETL 任务在专属于该租户的 Kubernetes 命名空间（Namespace）中运行；节点选择器（Node Selector）确保其不会与其他租户的任务调度到同一节点。
3. 训练任务在 8x H100 Pod 上运行，每个租户通常耗时 4 到 10 小时；`r=16` 的 LoRA 可容纳于单张 80 GB H100 显存中，并为激活值显存（Activation Memory）留出充足空间。
4. 系统自动基于该租户的黄金测试集运行评测；若指标回退超过阈值，产物将被截留在预发布（Staging）环境中。
5. Adapter 产物（对于采用 `r=16` 注意力层 Adapter 的 70B 基础模型约为 120 MB）被上传至注册中心，并同步更新元数据索引。

### 服务时的数据流

1. 请求携带租户 JWT 到达网关。
2. 路由器解析该租户对应的 Adapter 版本。
3. 如果该 Adapter 已预热在 GPU 显存中（每个节点维护容量为 200 个 Adapter 的 LRU 缓存），则直接执行推理。
4. 如果处于冷状态（Cold），则在 200 至 600 ms 内从 S3 热切换加载该 Adapter。我们依据租户流量模式进行预热（Pre-warming），以掩盖这部分延迟。
5. vLLM 在挂载对应 Adapter 的状态下执行请求；多个租户可以安全共享 GPU，因为 PagedAttention 使 KV 块保持请求级隔离（Request-Scoped）而非 Adapter 级隔离，且按租户设置的缓存盐（Cache Salt）可阻止跨租户的前缀缓存复用（详见关键设计决策 5）。

## 关键设计决策

### 1. 选择 LoRA r=16 而非全量微调

为单个租户进行一次完整的 70B 全量微调，算力成本约为 $4,500，产出一个 140 GB 的模型产物，且会独占专属 GPU。而采用 `r=16` 的 LoRA 每次重训成本仅为 $80 至 $400，产物大小仅 120 MB，并支持 GPU 共享。在我们内部的合同分析评测集上，两者的准确率差距在 100 分制综合评分中仅为 1.6 分。我们接受这一微小差距，因为成本相差 50 倍，且运维模型（热切换、轻量级临时产物）大幅简化。上文链接的 Anyscale 博文也进行了类似的对比，并得出了相同的结论。

### 2. Adapter 切换预算与噪声邻居问题

vLLM 的 Multi-LoRA 支持会将常驻 Adapter 保存在 GPU 显存中，每个 Adapter 占用的显存大致与其产物大小相当：对于 70B 基础模型的 80 层网络，在 Q、K、V、O 上配置 `r=16` 约为 120 MB。在一张运行 4-bit 量化 70B 基础模型（约占 40 GB）的 80 GB H100 上，我们大约剩余 30 GB 显存用于存放 Adapter 和 KV Cache，而其中大部分空间必须留给 KV Cache：若在单张 GPU 上常驻 200 个 Adapter，将消耗约 24 GB 显存。因此，我们将每张 GPU 的常驻 Adapter 上限设为 25 个（约 3 GB），并结合 Adapter 亲和性（Adapter Affinity）进行路由，仅将租户请求转发至已持有其 Adapter 的 GPU，从而使一台 8 卡 GPU 节点能够同时在显存中常驻约 200 个不同的 Adapter。我们采用结合流量感知预热与尾部租户固定（Tail-Tenant Pinning）的 LRU 策略：将 30 个具有严格延迟 SLA 的租户固定在显存中永不驱逐，其余租户则动态轮换。Adapter 处于冷状态的租户会承受 200 至 600 ms 的尾部延迟惩罚，我们在租户 SLA 中将其明确约定为冷启动预算（Cold-Start Budget）。Adapter 在 BF16 权重上训练，但部署在 4-bit 基础模型上提供服务，因此评测门禁（Eval Gate）会在 4-bit 推理栈上执行，以在上线前捕获量化漂移（Quantization Drift）。

噪声邻居（Noisy-Neighbor）故障场景：某个租户流量突然暴增至平时的 10 倍，导致其他租户的 Adapter 被挤出缓存。缓解措施：在网关层实施按租户隔离的令牌桶限流（Token-Bucket Rate Limit），并对过去 60 秒内曾处理过流量的任意 Adapter 启用动态缓存驱逐保护。

### 3. 将按租户划分的评测集作为准入门禁

我们将每个租户的黄金测试集视为产品需求文档（PRD）。训练流水线在每次重训后都会用新 Adapter 对该测试集运行评测；如果综合指标回退超过 2 分，该产物将被拦截，并向负责该租户的客户成功经理（CSM）发送 Slack 告警。这就是 Hamel Husain 所阐述的“评测即产品需求文档（Eval-as-PRD）”模式（[如何构建领域专属评测集](https://hamel.dev/blog/posts/evals/)），我们将其进一步扩展到了租户级维度。每个租户的黄金测试集均在客户上线阶段与对方的法务团队共同策划构建（一次 60 至 90 分钟的专题研讨会），并按季度刷新。

### 4. 通过 Kubernetes 命名空间与网络策略实现训练时隔离

多租户隔离（Multi-Tenant Isolation）是一个需要纵深防御（Defense-in-Depth）的问题。训练任务运行在按租户隔离的 Kubernetes 命名空间中；网络策略限制所有出站流量，仅允许访问该租户对应的 S3 前缀和中央指标服务；节点选择器（Node Selector）则防止不同租户任务混部在同一节点。我们还在存储桶加密和模型产物加密两个环节分别为每个租户配置专属的 KMS 密钥。即使某个产物的解密密钥泄露，影响范围也仅限于单一租户，而不会波及全部客户。

### 5. 服务时隔离：共享 GPU 可行，共享 KV Cache 不可行

基础模型是共享的，Adapter 是按租户隔离的，而 KV Cache 则是按请求隔离的。PagedAttention（[vLLM 论文](https://arxiv.org/abs/2309.06180)）确保 KV 块在请求维度上严格隔离，因此即便租户 A 与租户 B 在同一个推理批次（Batch）中共享同一块 GPU，两者的注意力计算与 KV 状态也不会发生混淆。我们曾使用红队（Red-Team）提示词对此进行审计：在 50K 组对抗样本对的测试中未发现任何跨租户信息泄露。

然而，有一项特性会刻意打破这一隔离保证：**自动前缀缓存（Automatic Prefix Caching）** 会在共享相同前缀的请求之间复用 KV 块，而缓存命中会直接表现为更低的延迟。这会使前缀缓存沦为一个成员推断预言机（Membership Oracle）：恶意租户可以通过测量请求响应时间，推断其他租户近期是否发送过某段特定合同条款。我们在每个请求上都设置了按租户隔离的 `cache_salt`，确保前缀块绝不会跨租户共享，并将 vLLM 版本锁定在 0.33.0 或更高版本——这是加载不可信仓库主机的安全基线（通用安全基线为 0.32.0）。设置 `cache_salt` 的教训源自 2026 年 9 月的一则安全公告（GHSA-935w-9g4m-p28p，于 0.30.0 修复）：vLLM 的 GPT-OSS `/v1/responses` 接口路径在工具续调轮次（Tool-Continuation Turns）中丢失了盐值，导致侧信道预言机风险重现。虽然我们并未开放该接口路径，但教训依然深刻：盐值处理逻辑分散在各条代码路径中，因此我们启用的每一个端点都必须独立通过跨租户时序测试。该安全基线还包含了 0.28.0 的修复（包括 CVE-2026-90553，即即便关闭了 `trust_remote_code`，恶意模型仓库中的处理器代码仍会被执行）；对于一个全天候加载新模型产物的推理服务器而言，必须将每一个产物都视为不可信输入。而 0.33.0 基线则源自 11 月的安全公告：在 GHSA-qrj2-j723-m6w8（于 0.33.0 修复，影响此前所有版本，且无需开启 `trust_remote_code`）中，精心构造的仓库可通过 `speculators_config` 将 vLLM 指向宿主机上的任意目录，随后未认证客户端即可通过 `/detokenize` 读取该目录的分词器词表，或查询私有检查点（Checkpoint）。在多租户共享服务主机上，这就意味着暴露另一个租户的模型，因此我们还把每个租户的模型目录挂载到各自独立的文件系统视图中，而非仅依赖路径校验。此外，0.33.0 默认开启了 `/v1/decisions` 端点，我们的网关白名单会在确有需要之前将其拦截。

### 6. 模型生命周期与基础模型刷新

基础模型每 6 至 9 个月升级一次。每当基础模型升级时，所有 Adapter 都必须基于新基础模型重新训练。我们利用各租户已存储的训练数据自动触发重训，执行其专属评测集，并在正式切换上线前请求租户签字确认。在 4 台专属训练节点上，针对 280 个租户的完整基础模型刷新周期大约需要 3 周；我们会公开同步这一排期表。未通过评测的 Adapter 会被标记以供人工复核，在此期间旧版“基础模型 + Adapter”组合将继续在线提供服务，直至问题解决。

**许可证是基础模型选型的核心标准，而非无足轻重的附注。** 我们向 280 家企业销售由模型驱动的产品，而 2026 年的多个开放权重（Open-Weight）许可证将此类业务界定为独立的商业场景。Qwen 社区许可证 1.0（用于 Qwen3.8-Flash-Next）规定，任何模型即服务（Model-as-a-Service）、编程或办公助手业务均需另行获得商业授权，且不设营收豁免门槛；Moonshot 的 Kimi K3 许可证要求 12 个月营收超过 2,000 万美元（US$20M）的模型即服务业务必须达成单独商业协议；Mistral Medium 3.5 的修改版 MIT 许可证对月营收超过 2,000 万美元（US$20M）的场景不授予任何权利。相比之下，Qwen3.8-27B 与 IBM Granite 4.2（Apache 2.0 协议）以及 GLM-5.3（MIT 协议，仅要求年营收超过 100 亿美元的模型即服务业务接受安全审查）在我们当前的业务体量下均无准入限制。我们当前使用的基础模型 Llama 3.3 70B 采用 Llama 3.3 社区许可证，其限制门槛（7 亿月活跃用户）远高于我们的规模，但其附加的可接受使用政策与署名要求我们会透传至租户协议中。法务团队会在评测选型赛（Eval Bake-Off）开始**之前**——而不是之后——审查每一款候选基础模型的许可证。

### 7. 为何明确选择 r=16

如果粗略阅读 LoRA 原论文，往往会误以为 `r=4` 或 `r=8` 是标准配置。我们在自身业务领域做了参数扫描实验：对于拥有 50K 以上训练数据对的租户，`r=4` 会出现欠拟合；`r=8` 表现尚可；而 `r=16` 能够捕获从 `r=8` 提升至 `r=32` 所带来收益的 95%。相比之下，`r=32` 会使产物大小和训练成本翻倍，但指标提升却不足 1 分。因此，我们将配置统一标准化为在注意力层（Q、K、V、O）使用 `r=16`，并跳过 MLP 层。这与上文引用的 [Anyscale 博文](https://www.anyscale.com/blog/fine-tuning-llms-lora-or-full-parameter-an-in-depth-analysis) 针对类似负载给出的推荐配置完全一致。

### 8. 冷启动工程优化

从 S3 冷加载热切换需要 200 至 600 ms。我们通过流量感知预热（Traffic-Aware Pre-Warming）来掩盖这一延迟：一个旁路（Sidecar）进程会读取过去 60 分钟的租户流量统计，并在整分钟边界自动预加载排名前 50 的冷 Adapter。以尾部延迟衡量，预热命中率达到 78%；其余的冷未命中通常来自新接入租户或长期闲置后重新活跃的租户，对这两类场景施加冷启动延迟惩罚在业务上是可接受的。

## 租户生命周期时序图

```mermaid
sequenceDiagram
    participant T as 租户
    participant P as 平台
    participant TR as 训练平面
    participant E as 评测服务
    participant S as 服务平面

    T->>P: 上传训练数据对
    P->>TR: 调度隔离训练任务
    TR->>TR: LoRA 微调 r=16
    TR->>E: 提交 Adapter 至评测
    E->>E: 运行租户黄金测试集
    E-->>P: 通过或拦截保留
    P->>S: 注册 Adapter
    T->>S: 发起推理请求
    S->>S: 若冷未命中则热切换加载
    S-->>T: 返回响应
    Note over P: 季度刷新周期
    P->>TR: 基于新基础模型重训
    P->>E: 重新评测
    P->>T: 晋级上线并确认验收
```

## 故障模式与缓解措施

### F1：重训后 Adapter 质量回退

一次重训在租户黄金测试集上的表现劣于上一版本。缓解措施：评测门禁（Eval Gate）直接拦截上线；旧版 Adapter 继续在线服务；系统向团队与租户发送告警。我们为每个租户保留最近 3 个历史 Adapter 版本以便回滚。回滚中位耗时：6 分钟。

### F2：训练时跨租户数据泄漏

ETL 流水线中的代码缺陷读取了错误租户的 S3 存储桶。缓解措施：按租户严格限制 IAM 角色权限；训练任务启动时即承担对应租户的 IAM 角色，对其他存储桶没有任何访问凭证。我们在每次 CI 构建时都会运行一项回归测试，验证在租户 A 角色下运行的任务无法列出租户 B 的存储桶。

### F3：流量突刺下的 Adapter 缓存抖动

某场行业展会引发 30 个租户并发流量激增，导致其他绝大多数 Adapter 被逐出显存缓存，p99 延迟从 1.1 s 飙升至 4.8 s。缓解措施：网关层对每个租户实施限流；缓存为顶级 SLA 租户保留固定槽位（Pinned Slots）；此外我们始终保留 20% 的缓存容量作为缓冲余量。当日程中存在已知大型活动时，会在低峰期提前执行预热。

### F4：脏训练数据污染 Adapter

租户误上传了包含客户个人身份信息（PII）或来自错误司法管辖区的合同文件，导致 Adapter 对错误模式发生过拟合。缓解措施：在训练前对输入数据运行自动化 PII 检测器；评测集能够捕获特定司法管辖区案例上的分布漂移；租户在触发重训前可通过控制台抽样检查其训练集。

### F5：基础模型升级破坏历史 Adapter

新基础模型更换了分词器（Tokenizer）或层命名规范，导致旧 Adapter 的矩阵维度不再兼容。缓解措施：每次基础模型升级均强制触发全量重训；绝不将 Adapter 挂载到非其训练所基于的基础模型版本上运行。服务平面的校验守卫会拒绝加载与当前基础模型版本不匹配的 Adapter。

### F6：训练平面成本失控

配置错误的任务在某个训练步陷入死循环，消耗了 80 个 H100 小时却未产出任何检查点。缓解措施：设置按租户的月度训练预算上限；单任务设置硬性超时（24 小时封顶）；看门狗（Watchdog）监控进程若检测到 Loss 连续停滞超过 2 小时即向 SRE 发送告警。过去 6 个月内我们已据此中止了 14 个此类异常任务。

### F7：训练中途 GPU 节点故障

8 卡 H100 中某一张显卡在训练中途发生硬件故障，导致任务崩溃。缓解措施：DeepSpeed 每 30 分钟保存一次检查点；在新节点上自动恢复训练；我们维护着一个小型温备（Warm Spare）节点池。平均恢复时间：18 分钟。任务级重试预算为 3 次，耗尽后触发人工介入告警。

### F8：Adapter 签名密钥轮换导致旧客户端验证失败

我们对 Adapter 清单文件（Manifest）进行数字签名以实现防篡改检测。若未经协调直接轮换签名密钥，会导致服务平面的验签步骤失败。缓解措施：在密钥轮换窗口期内采用双密钥签名机制；客户端在 7 天过渡期内同时认可新旧两把密钥；仅当确认所有客户端均已基于新密钥完成验签后，才下线旧密钥。

### F9：共享评测基础设施引发租户交叉污染

评测执行器意外将评测结果写入了错误租户的指标存储桶。缓解措施：为评测结果发布配置按租户隔离的凭证；在写入时执行 `tenant-id` 校验，验证目标路径是否与当前运行任务的租户匹配；一旦发现不匹配立即拒绝写入并告警。

### F10：Adapter 版本膨胀

经过 3 年运营与 280 个租户的积累，注册中心已存有超过 10,000 个 Adapter 版本。对象存储本身成本很低，但元数据服务开始出现性能瓶颈。缓解措施：实施分层存储策略，超过 90 天的旧版本自动归档至冷存储；元数据服务仅为每个租户索引当前版本及最近 3 个历史版本；针对回滚场景，冷归档数据检索提供 1 分钟 SLA 保障。

### F11：推理加载时 Adapter 校验和不匹配

S3 热切换传输过程中的网络抖动损坏了 Adapter 字节流；vLLM 虽然加载成功，但推理输出完全胡言乱语。缓解措施：元数据中为每个 Adapter 记录 SHA-256 校验和；服务平面在加载时强制核验校验和，一旦不匹配即拒绝提供服务；同时向 SRE 触发告警并自动重试加载。

## 运维考量

### 监控与 SLO

| SLO 指标 | 目标值 | 衡量方式 |
|----------|--------|----------|
| 服务 p99 延迟 | 热缓存状态下低于 1.2 s | 任意时刻 95% 的租户处于热缓存状态 |
| 冷启动 p99 | 额外增加低于 1.0 s | Adapter 从 S3 加载的耗时 |
| 训练任务成功率 | 高于 98% | 最终成功晋级注册的训练任务占比 |
| 评测门禁通过率 | 高于 90% | 通过租户黄金测试集的 Adapter 占比 |
| 跨租户安全审计缺陷 | 0 | 每季度自动化红队攻防测试 |

### 成本模型

按平台混合流量测算的单租户经济模型：

- 训练成本：每次重训 $80 至 $400；按季度刷新
- 推理服务成本：共享 GPU；每百万输入 Token 成本 $0.18，每百万输出 Token 成本 $0.36（与 Llama 3.3 70B 的外部厂商定价相当）
- Adapter 存储成本：按 120 MB 计算，每个租户每月 $0.04
- 评测成本：每次重训 $5
- 单租户总成本：视流量大小而定，每季度 $80 至 $800

在 280 个租户的规模下，月度总算力成本约为 $180K，对应月度总营收 $720K，符合 75% 毛利率的业务规划。

### 值班应急手册（On-Call Playbook）

- 多个租户同时出现 p99 延迟飙升：检查 Adapter 缓存命中率；若命中率偏低，对突发高流量租户实施限流，并提前预热热点租户集合。
- 单租户质量回退告警：核查评测指标变化（Eval Delta）；若确认回退属实，立即回滚至上一版本 Adapter，并通知对应 CSM。
- 训练队列积压：扩容训练节点（平台常备 2 台待命节点）；若积压持续存在，呼叫平台团队进行容量规划。
- 训练任务卡死：检查检查点时间戳；若超过 2 小时无进展，终止任务并从最新检查点恢复；若同时伴随 Loss 曲线异常，通常预示训练数据存在问题。
- 租户上线瓶颈：评测集构建研讨会是整个流程中的长周期瓶颈（Long Pole）；我们提前 3 周进行排期预约，并维护了一批预构建的黄金测试集模板库。

### 租户上线流程

新租户上线通常需要 4 至 6 周：法务与数据处理协议（DPA）评审 1 周、评测集专题研讨会 1 周、首次模型训练 2 周、金丝雀灰度发布（Canary Rollout）1 周。我们为每个租户的上线流程维护专门的运行手册（Runbook），并由 CSM 统筹把控排期。其中，评测集研讨会是杠杆效应最高的一小时：客户的领域专家正是在这一环节将其专业判断编码沉淀到我们的测试集中。

### 租户下线流程

下线是一项规范化的清理操作：删除租户的原始训练数据，将所有历史 Adapter 版本归档至保留 90 天的冷存储（以备潜在争议追溯），在 90 天后吊销其专属 KMS 密钥，并向客户出具数据销毁证明。整条流水线已实现自动化，最终由 CSM 签字确认。

### 合规态势

平台已取得 SOC 2 Type II 认证及 ISO 27001 认证。交付给客户的合规审计包涵盖：按租户隔离的数据驻留证明、附带 KMS 密钥 ID 的静态加密凭证、训练任务日志以及评测报告。平台每月自动生成并归档该审计包。

## 优秀面试候选人应覆盖的要点

- 能够准确点出 vLLM 的 Multi-LoRA 服务与 PagedAttention 机制，阐明为何 KV Cache 隔离是共享 GPU 多租户架构的基石，并知道前缀缓存必须搭配按租户设置的缓存盐（Salt）才能维持隔离性。
- 能够区分按租户实施的 Eval-as-PRD 模式与单一全局评测集之间的差异，明确指出前者在垂直领域 AI 中的必要性。
- 能够给出量化数字来权衡 LoRA 与全量微调的利弊（成本倍率、准确率差距、产物大小）。
- 能够指出噪声邻居问题，并给出至少三种缓解措施（限流、缓存槽位固定、驱逐保护）。
- 能够梳理基础模型刷新流程；这是区分真实上线平台与原型系统的关键运维现实，尽管它并不光鲜。
- 能够基于实证数据而非经验玄学，明确解释秩（Rank）选择的原因（为何选 `r=16` 而非 `r=4` 或 `r=32`）。

## 参考资料

- Hu 等，[LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
- Dettmers 等，[QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314)
- [vLLM LoRA Adapter 官方文档](https://docs.vllm.ai/en/latest/features/lora/)
- Kwon 等，[Efficient Memory Management for LLM Serving with PagedAttention](https://arxiv.org/abs/2309.06180)
- Anyscale，[Fine-tuning LLMs: LoRA or full-parameter](https://www.anyscale.com/blog/fine-tuning-llms-lora-or-full-parameter-an-in-depth-analysis)
- Together AI，[Serve multiple LoRA adapters on one endpoint](https://docs.together.ai/docs/dedicated-endpoints/lora-adapter)
- Hamel Husain，[How to construct domain-specific evals](https://hamel.dev/blog/posts/evals/)
- Eugene Yan，[Evals: Constructed for LLM Apps](https://eugeneyan.com/writing/evals/)
- Microsoft，[DeepSpeed ZeRO-3](https://www.deepspeed.ai/training/)
- [SGLang Adapter 热切换](https://github.com/sgl-project/sglang)
- [Kubernetes Multi-Tenancy WG 设计模式](https://github.com/kubernetes-sigs/multi-tenancy)

相关章节：[LoRA 与微调](../03-training-and-adaptation/03-lora-qlora-peft.md)、[多租户隔离](../12-security-and-access/02-access-control.md)、[推理优化](../04-inference-optimization/01-inference-fundamentals.md)。
