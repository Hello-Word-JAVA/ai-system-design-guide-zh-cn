# 实时语音智能体

语音智能体是一个包裹在 LLM 外层的软实时（soft-real-time）媒体系统。推理本身反而是简单的部分；真正的难点在于**时机控制（timing）**：采集音频输入、判断人类何时真正说完话、思考，并足够快地输出音频，使对话听起来自然鲜活。只要时机稍有偏差，用户就会抢话、重复表达，甚至直接挂断电话。本章涵盖三大架构、话轮转换（turn-taking）与插话打断（barge-in）、延迟与每分钟成本、电话通信（telephony）、会话限制、评测以及合规披露。

阅读范围说明：如果你正在构建电话通信、客服支持或语音优先（voice-first）的产品，请阅读本章。如果不是，[智能体基础](../07-agentic-systems/01-agent-fundamentals.md)和[工具使用](../17-tool-use-and-computer-agents/01-tool-use-landscape.md)两章已涵盖可迁移的通用部分。下文的模型名称、价格与延迟数据均为 2026 年 11 月初的快照，且每月都在变动。标注为**厂商公布（vendor-reported）**的数据来自厂商官方；标注为**推算（derived）**的每分钟费用则是基于官方目录价的算术推算。

## 目录

- [三大架构](#the-three-architectures)
- [架构选型](#choosing-an-architecture)
- [技术栈](#the-stack)
- [话轮检测与插话打断](#turn-detection-and-barge-in)
- [延迟预算](#latency-budgets)
- [每分钟成本](#cost-per-minute)
- [电话通信](#telephony)
- [会话限制与状态](#session-limits-and-state)
- [对话中途的工具调用](#tools-mid-conversation)
- [生产环境考量](#production-concerns)
- [评测](#evaluation)
- [合规与披露](#regulation-and-disclosure)
- [成熟度坦诚评估](#honest-maturity)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 三大架构 <a id="the-three-architectures"></a>

直到 2026 年年中，业界标准的技术框架还只有两种形态：级联流水线（chained pipeline）或单一端到端语音到语音（speech-to-speech，S2S）模型。如今 OpenAI 的语音智能体指南列出了三种形态，而 Google、LiveKit 以及 2026 年 9 月的一系列论文也都收敛到了同一种第三形态。

**1. 级联流水线（Chained pipeline / cascade）：** `麦克风 -> VAD -> 流式 STT -> 话轮检测 -> LLM -> 流式 TTS -> 扬声器`。音频在每个边界都转换为**文本**，且每个阶段都是可替换的组件，通常来自不同的供应商。

**2. 单一语音到语音模型（Single speech-to-speech model，S2S）：** 由单个模型直接听取音频、进行推理、调用工具并输出音频，文本仅作为转录旁路通道（transcription side channel）。当前代表包括：OpenAI 的 Realtime API（`gpt-realtime-2.1` 和 `-2.1-mini`，2026 年 7 月 6 日）、Google 的 `gemini-3.8-live`（2026 年 9 月 15 日正式发布 GA）、Amazon Nova 2.5 Sonic（2026 年 10 月 5 日在 Bedrock 上 GA，沿用 Nova 2 Sonic 的价格，具备 256K 上下文、支持七种语言、可控话轮转换以及异步工具调用），以及使用 Realtime 兼容事件的 xAI `grok-voice-3.0`。xAI 在 10 月将 `grok-voice-latest` 别名从 `grok-voice-2.0` 切换至 3.0 并弃用了 2.0，因此使用该别名的用户在未改代码的情况下已被自动升级：务必锁定带日期的模型 ID，并在切换前重新运行语音评测。Google 的预览版 ID 也有硬性下线时间表：其 Gemini API 弃用页面将于 2026 年 11 月 17 日关闭 `gemini-3.1-flash-live-preview` 和 `gemini-2.5-flash-native-audio-preview-12-2025`（已排期；Google 称其为最早可能下线日期），并指定 `gemini-3.8-live` 作为替代（未说明自动路由），而在 Vertex AI 上 `gemini-live-2.5-flash-native-audio` 将于 2026 年 12 月 13 日退役。这类模型是**基于话轮（turn-based）**而非全双工的：Realtime API 通过 `server_vad` 或 `semantic_vad` 检测话轮，然后再作出响应。

**3. 全双工语音前端 + 委派后端（Full-duplex voice front end with a delegated backend / talker and thinker）：** 一个全双工（full-duplex）语音模型在说话的同时持续聆听，并掌控节奏时机（何时回答、附和反馈 backchannel、停顿或让出话轮），同时将推理和工具调用交给独立的文本模型。OpenAI 的 `gpt-live-1`（API 于 2026 年 9 月 10 日 GA）是这一形态的标杆：**Responses 委派（Responses delegation）**在后端运行 OpenAI 模型（OpenAI 指南建议起步用 `gpt-6-luna`，复杂任务用 `gpt-6-sol`），而**客户端委派（client delegation）**则可将任务发送给你自己运行的任意智能体。自 2026 年 10 月起，GPT-Live 还原生集成了 Decisions API（一种低成本的类型化分类器，可通过委派或由转录增量流触发，用于检测退出请求 opt-out 或升级转接 escalation），并全面上线了提示词生成语音（prompt-to-voice：通过文本描述定制声音，免费创建，语音按标准会话费率计费），因此基于 GPT-Live 的技术栈不再需要额外的 TTS 供应商来定制品牌声音。Gemini 3.8 Live Extended Thinking 处于形态 2 与形态 3 之间：虽然是单一模型，但它在继续说话的同时于后台进行推理。LiveKit Agents 1.8.1（9 月 10 日）新增了 `DuplexModel` 接口（自 1.8.8 起可通过模型字符串直接运行 GPT-Live），Pipecat 1.13.0（10 月 19 日）以 alpha 版引入了 `LLMWithBackend`，将对话式前端 LLM（文本或语音到语音）与负责推理和工具调用的后端 LLM 配对；此外，诸如 arXiv 2609.19334（一种向文本后端发出委派 Token 的双工前端）等预印本论文也将这种拆分正式化。

```mermaid
flowchart TB
    subgraph P["1. 级联流水线"]
        direction LR
        P1["来电者音频"] --> P2["VAD 与音频<br/>话轮检测器"]
        P2 --> P3["流式 STT"]
        P3 --> P4["文本 LLM<br/>与工具"]
        P4 --> P5["流式 TTS"]
        P5 --> P6["智能体音频"]
    end
    subgraph S["2. 单一语音到语音模型"]
        direction LR
        S1["来电者音频"] --> S2["S2S 模型：听取、<br/>推理、调用工具、说话"]
        S2 --> S3["智能体音频"]
        S2 -.-> S4["转录<br/>旁路通道"]
    end
    subgraph D["3. 双工前端 + 委派后端"]
        direction LR
        D1["来电者音频"] --> D2["双工语音模型：<br/>边说边听、<br/>附和反馈、让出话轮"]
        D2 --> D3["智能体音频"]
        D2 -->|任务与上下文版本| D4["后端智能体：<br/>推理与工具"]
        D4 -->|结果或进度更新| D2
        D4 --> D5[("权威<br/>应用状态")]
    end
```

| 维度 | 级联流水线 | 单一 S2S 模型 | 双工前端 + 后端 |
|------|------------|---------------|-----------------|
| **话轮转换** | 运行时控制：VAD、音频话轮模型、打断分类器 | 基于话轮（Realtime 上的 `server_vad` / `semantic_vad`） | 语音模型自主决定何时说话、附和反馈或让出话轮 |
| **参考延迟** | Pipecat 的示例拆解：1.044 秒 | 具备推理能力的模型首音延迟 0.70 至 1.21 秒（Artificial Analysis） | OpenAI 报告话轮转换延迟为 0.798 秒，对比 `gpt-realtime-2.1` 为 1.41 秒（厂商公布）；Artificial Analysis 实测搭配 Astra 后端为 1.34 秒 |
| **推理与工具** | 任意文本模型与工具栈 | 依赖语音模型自身的推理能力；推理强度是一个延迟调节旋钮 | 任意后端，包括你现有的文本智能体；工具运行期间语音可继续交互 |
| **可控性** | 每一跳皆为文本；任意组件可替换；可通过 TTS 逐字朗读固定话术 | 单一厂商模型；语音风格与业务逻辑共用一个 Prompt | 说话风格与业务规则使用独立 Prompt；双工模型无法逐字照读脚本（据 LiveKit 的 `DuplexModel` 文档） |
| **成本模型** | 各按分钟计费组件之和（打包约 \$0.05 至 \$0.14/分钟） | 音频 Token；在 Realtime API 上每次响应都会重传整段对话 | \$0.05/会话分钟（GPT-Live），按秒计费（含静音时间），外加后端 Token 费用 |
| **韵律与语码转换** | 情感在 STT 边界丢失并从文本重新合成；语码转换（code-switching）受限于各个组件 | 直接感知并生成语调、笑声与重音；句中语码转换更自然 | 语音层原生具备韵律与附和反馈；后端仅见文本 |
| **可观测性** | 每个边界均有文本产物 | 需要转录流用于日志记录 | 后端调用为文本且可直接记录；语音层需要转录 |
| **需重点防范的故障** | 语音端点检测税（endpointing tax）；串行的首块延迟 | 会话时长/上下文限制；黑盒化的推理失败 | 来电者自我纠正后后端返回过期结果；语音上下文经压缩后存在有损丢失 |

**Anthropic 没有语音 API。** Claude 接收文本和图像并返回文本，因此在语音技术栈中，它要么作为级联流水线中的 LLM，要么作为双工前端背后的后端（通过 GPT-Live 客户端委派，或在 ElevenLabs Agents、Retell 等平台中选择其作为 LLM）。

---

## 架构选型 <a id="choosing-an-architecture"></a>

当你需要逐字精准的表达（知情同意书话术、法律免责声明、付款条款）、逐组件的审计与脱敏、特定领域的 STT 模型，或在极大业务量下使用自托管技术栈时，选择**级联流水线**（在自有 GPU 上运行开源 STT 与 TTS 的成本可低于托管按分钟计费方案，但请先对比下文 5 分钟示例通话中 Gemini 3.8 Live 约 \$0.06 的基准价格）。凡是会有审计员审阅对话转录文本的场景，级联流水线依然是默认首选。

当任务较浅、自然度最关键时——如陪伴对话、辅导教学、同传翻译、简单查询——选择**单一 S2S 模型**。价格已不再是过去那样的阻碍：按每百万音频 Token \$3 输入 / \$12 输出计算，Gemini 3.8 Live 折合每分钟输入音频约 \$0.005、输出音频约 \$0.018。而在 Realtime API 上，重传历史对话会使长通话的每分钟单价升高。对于任何按 Token 计费的 S2S 模型，在采信其每分钟折算价格前，务必先读取长测试通话中的用量元数据（usage metadata）。

当你已经拥有一套具备工具、护栏（Guardrails）和业务规则的文本智能体，或者任务需要真正的深度推理时，选择**双工前端 + 后端**。在 tau-Voice 风格的基准测试中，任务成功率与语音层所挂载的推理能力直接相关：Google 报告称 Gemini 3.8 Live Extended Thinking 的成功率为 68.6%，而基础模型仅为 30.1%（厂商公布）。这种拆分还为你提供了清晰的权限边界：后端掌握应用状态与工具权限，语音层掌握交互时机。

**混合架构非常普遍。** 例如在双工前端旁增加一条 TTS 路径用于播报固定披露话术——因为双工模型擅长意译而非照本宣科，且框架只能中止其音频播放（playout），无法中止其内部生成；又或者采用 S2S 核心外加一条并行 STT 流，专门用于日志留存与评测。

**适用于所有三种架构的现实检验：** 没有哪种架构能默认赢得延迟优势。传输层、语音端点检测（endpointing）配置、编解码器、采样率以及现在的推理强度（reasoning effort）才是决定性因素，在许多部署中，经过精细调优的级联方案在延迟上完全可以媲美 S2S。

---

## 技术栈 <a id="the-stack"></a>

| 层级 | 当前可选方案（2026 年 11 月） | 说明 |
|------|------------------------------|------|
| **编排层（Orchestration）** | LiveKit Agents 1.8.10 与 Pipecat 1.15.0（开源）；Vapi、Retell、Bland、ElevenLabs Agents、Deepgram Voice Agent（托管） | LiveKit 将 9 家 S2S 提供商统一在一个接口下，因此“S2S 厂商太少”已不再成立。务必锁定框架版本：LiveKit 1.8.8（10 月 15 日）作为一个补丁版本却破坏了 `isinstance` 检查（`inference.RealtimeModel` 不再继承自 OpenAI 插件的模型类），还将 GPT-Live 的 `aster` 音色替换为了 `cedar`。Mistral 于 10 月 20 日推出了托管式 Voice Agents（支持电话、浏览器和自定义音频） |
| **S2S 与双工模型** | `gpt-live-1`、`gpt-realtime-2.1` / `-2.1-mini`、`gemini-3.8-live` / `-extended-thinking`、Nova 2.5 Sonic、`grok-voice-3.0`；Azure Voice Live（兼容 Realtime，提供 `gpt-realtime-2.1`，暂未列出 `gpt-live-1`） | 开源全双工：NVIDIA PersonaPlex（7B，基于 Moshi 构建；厂商公布话轮转换延迟 0.170 秒）。兼容 Realtime API 但非 S2S：ElevenLabs 的 Eleven Realtime（`eleven_realtime_v1_mini` 和 `_max`，已于 11 月 2 日全面推送至所有 ElevenAgents 工作区）匹配 OpenAI 的事件格式与 WebSocket 传输，但在单一配置后打包了 LLM、STT 与 TTS 设置，使客户端无需重写代码即可切换供应商 |
| **流式 STT** | Deepgram Flux 与 Nova-3、AssemblyAI Universal-3.6 Pro Realtime（`universal-3-6-pro`，2026 年 9 月发布，自 1.8.4 起为 LiveKit 插件默认项）、ElevenLabs Scribe v2 Realtime、OpenAI `gpt-live-transcribe` 与 `gpt-transcribe`（通过 `v1/realtime/transcription_sessions` 返回已提交话轮）、Gemini 3.5 Transcribe Live、Mistral Voxtral Mini Transcribe Realtime 3（预览版）、Cartesia Ink-2；自托管 NVIDIA `nemotron-3.5-asr-streaming-0.6b` | `whisper-1` 与 `gpt-4o-*-transcribe` 系列模型将于 2027 年 2 月 26 日关闭。Deepgram 的 Nova-3 多语言版在 10 月 23 日扩展至 55 种语言（若需保留旧行为请锁定 10 语言版本；暂不支持自托管），自托管版本 261020 将 Flux 迁移到了仅加载 `.dgv2` 模型文件的新运行时，因此该升级属于模型文件迁移而非单纯的容器版本升级 |
| **话轮检测（Turn detection）** | LiveKit 音频 `TurnDetector`、Pipecat Smart Turn v3、STT 原生话轮结束检测（Deepgram Flux、Cartesia Ink-2） | LiveKit 基于转录文本的检测器已被弃用 |
| **TTS** | ElevenLabs Eleven v4 Turbo（中位推理延迟约 100 ms）与 Flash v2.5（约 75 ms）、Deepgram Flux TTS（首音低至“80 ms”）、AssemblyAI-TTS-1（10 月 27 日，支持六种语言，首音约 90 ms）、Cartesia Sonic 3.6、Gemini 3.8 Flash 与 Flash-Lite TTS（11 月 4 日起支持通过声音混音 voice remixing 定制音色）、Mistral Voxtral TTS 3（预览版）、`gpt-4o-mini-tts`；以上延迟均为厂商公布 | `tts-1`、`tts-1-hd` 与 `gpt-4o-mini-tts` 的快照将于 2027 年 1 月 6 日关闭，OpenAI 指定 `gpt-realtime-2.1-mini` 作为替代，这意味着纯 OpenAI 级联方案的 TTS 阶段最终会落在一个 S2S 模型上。Cartesia 已于 10 月 20 日后下线 Sonic-2、Sonic-turbo 与 Sonic-3-2025-10-27 快照，锁定这些版本的调用已失效。开源方案：Chatterbox Flash（MIT）、Kokoro-82M（Apache 2.0）、Voxtral-4B-TTS（CC BY-NC，故不可商业自托管） |
| **传输层（Transport）** | 客户端侧使用 WebRTC（UDP、Opus）；服务端到模型侧使用 WebSocket；电话网侧使用 SIP | WebRTC 抗丢包表现更好，因为 UDP 避免了队头阻塞（head-of-line blocking） |

**STT 准确率迎来了新基线。** Open ASR Leaderboard 10 月 1 日的快照采用了全新的 8 数据集平均值，不可直接与 2025 年数据对比。闭源领先者的平均词错误率（WER）位于 3.59% 至 4.34% 之间（Zoom、Azure、ElevenLabs Scribe v2、AssemblyAI Universal-3.5 Pro）；开源模型中 Qwen3-ASR-1.7B 以 4.31% 领跑（Apache 2.0），parakeet-tdt-0.6b-v2 在约 6,000 倍实时率下取得 4.70%，而 whisper-large-v3 为 5.78%。两个低成本提升准确率的杠杆：针对你的关键词（人名、SKU 编号）设置偏置（bias），以及将智能体的上一句提问作为上下文传给 STT（AssemblyAI 报告可降低 8.9% WER，厂商公布）。

**流式转录。** 流式 STT 在用户说话期间约每 50 ms 输出一次部分结果（partials），因此转录与语音是重叠进行的。需区分三种 STT 延迟：部分转录（partial transcript）、最终转录（final transcript）以及端点检测（endpointing）。语音智能体重点优化的是最后一项。

---

## 话轮检测与插话打断 <a id="turn-detection-and-barge-in"></a>

**语音活动检测（Voice Activity Detection，VAD）** 将每一帧音频分类为语音或静音，增加约 10 至 50 ms 延迟。Silero VAD 依然是开源默认选择（v6.2.3，2026 年 9 月 23 日）。但仅靠 VAD 无法区分句中停顿与话轮结束。

**端点检测（Endpointing）已从文本迁移至音频。** 固定静音超时会对每一轮对话征税：要求 800 ms 的静音就会在流水线启动前白白增加近一秒延迟。2025 年的解法是用一个小 Transformer 读取部分转录文本；2026 年的解法则直接读取音频本身，从而捕捉转录文本会丢失的语调变化与拖尾气息：

| 检测器 | 工作原理 | 关键事实 |
|--------|----------|----------|
| LiveKit `TurnDetector`（LiveKit Inference 上运行 `v1`，CPU 上运行 `v1-mini`） | 音频话轮结束模型，支持 14 种语言 | 开启后，默认延迟可降至 `min_delay` 0.3 秒、`max_delay` 2.5 秒（原为 0.5 与 3.0）。文本话轮检测器已弃用，计划在 Agents 2.0 中移除 |
| Pipecat Smart Turn v3 | 基于 Whisper Tiny 编码器的 8M 参数模型 | CPU 上约 12 ms（厂商公布）；BSD-2 协议。Pipecat 1.15.0（10 月 29 日）新增了可选的 `ClassifierUserTurnStopStrategy`，由决策模型等分类器判定话轮是否完整，可与 Smart Turn 组合使用，在两者一致时结束话轮 |
| Deepgram Flux | 内置话轮结束检测的 STT | `eot_threshold` 默认为 0.7；`eager_eot_threshold`（0.3 至 0.9）默认关闭；检测耗时约 260 ms（厂商公布） |
| Cartesia Ink-2 | 带话轮事件的 STT | 发出 `turn.eager_end` 与 `turn.resume` 事件 |
| AssemblyAI Universal-3.6 Pro Realtime | 带话轮结束检测的 STT | 在 12,460 段英文语音智能体对话中，话轮结束检测中位延迟为 537 ms，而 VAD 后的流式转录 P50 延迟约为 150 ms（厂商公布） |

**将“提议”与“裁决”分离。** 当 VAD、音频话轮模型和 STT 都可以各自宣布话轮结束时，必须由一个统一仲裁者来做决定。Pipecat 1.8.0（8 月 26 日）正是引入了这种仲裁机制，并顺便修复了一个隐藏在每一轮中的约 0.5 秒固定延迟——这提醒我们必须对自己的编排框架做全链路埋点观测，而不仅仅是盯着模型看。

**推测式生成（Speculative generation）是用 LLM 开销换取延迟。** 在收到积极话轮结束（eager end-of-turn）信号时就提前启动 LLM，如果来电者继续说话则丢弃结果。Deepgram 表示开启积极话轮结束会使 LLM 调用量增加 50% 至 70%（厂商公布）。LiveKit 默认开启抢占式生成（preemptive generation），而 Pipecat 1.9.0 则会暂存推测式响应直到话轮正式确认。基本准则：推测式生成 Token 没问题，但推测式产生副作用绝对不行。任何会改变状态的工具调用都必须等到话轮确认后再执行（Deepgram 在其 Agent API 中通过 `defer_until_eot` 实现这一点）。

**插话打断（Barge-in）是一套协议，而不是一个 VAD 事件。** 当来电者在智能体说话时开口插话：

1. **对重叠语音进行分类。** “嗯哼（Uh-huh）”属于附和反馈（backchannel），并非打断。LiveKit 的自适应打断模型（自 1.5.0 起默认开启）报告在 500 ms 重叠窗口下精确率达 86%、召回率达 100%，可拒绝 51% 由 VAD 误触发的插话打断，并在误判后恢复播放（厂商公布）。如今单纯依靠 VAD 的打断已成为必须超越的基线。
2. **在全链路停止播放。** 取消你的 TTS 流，同时清空运营商的缓冲区：在 Twilio Media Streams 上，必须发送 `clear` 指令，否则即使你这边停了，来电者仍会继续听到缓冲区里残余的音频。
3. **将对话历史裁剪至用户实际听到的内容。** 如果智能体在半句话中被打断，LLM 上下文中只应保留来电者真正听到的那部分词句。Deepgram Flux TTS 在中断时会返回 `text_spoken`，正是为此而生。
4. **决定在途任务（in-flight work）的去留。** 在 GPT-Live 中，打断发生后后端任务仍会继续运行，由你的应用决定是让它完成还是取消它。而在 Gemini Live 上，发送带 `turn_complete=true` 的客户端内容会无条件打断生成。

对于双工模型，模型自己会处理插话打断。LiveKit 可以停止音频播放，但无法迫使模型提前停止生成。

---

## 延迟预算 <a id="latency-budgets"></a>

在自然的人类对话中，说话人之间的停顿间隔平均约为 **~200 ms**。生产环境中的语音智能体远未达到这一水平，2026 年的真实数据值得了解：

| 测量项 | 数值 | 来源 |
|--------|------|------|
| 示例级联话轮 | 1.044 秒：端点检测 0.200 + STT 0.125 + LLM 0.336 + 话轮收尾 0.024 + TTS 0.359 | Pipecat 1.9.0 发布说明（示例值，非基准测试） |
| 具备推理能力的 S2S 首音时间 | Grok Voice Think Fast 2.0 0.70 秒（于 xAI 弃用 2.0 切换至 3.0 前测得）；Gemini 3.8 Live 1.18 秒；`gpt-realtime-2.1`（high）1.21 秒；GPT-Live-1 搭配 Astra 后端（medium）1.34 秒 | Artificial Analysis（独立评测） |
| GPT-Live 话轮转换 | 0.798 秒，对比 `gpt-realtime-2.1` 为 1.41 秒 | OpenAI（厂商公布） |
| 语音调优 LLM，首个回答 Token 延迟 | Mercury Voice（一种扩散推理模型，2026 年 9 月 29 日企业版 GA）：在生产语音 Prompt 上中位数 320 ms，p95 为 750 ms | Inception（厂商公布） |

一个经过调优的全流式级联方案的单轮延迟预算如下：

| 阶段 | 典型预算 | 说明 |
|------|----------|------|
| 网络传输（单程） | 30-80 ms | WebRTC/UDP；每增加一跳 SIP 或运营商转发都会额外增加延迟 |
| VAD 帧判定 | 10-50 ms | 持续运行 |
| 端点检测 / 话轮裁决 | 200-300 ms | 取决于你的话轮检测器及延迟参数配置 |
| STT 最终转录 | 语音结束后 50-150 ms | 说话期间部分转录已在流式输出 |
| **LLM 首个 Token 延迟（TTFT）** | **150-400 ms，开启推理会更高** | 通常是长板瓶颈；推理强度（reasoning effort）如今是关键调节旋钮 |
| TTS 首音延迟 | 75-360 ms | 仅首块音频；厂商公布数据通常为单并发流 |
| **端到端（首音时间）** | **~0.8-1.1 秒** | 若要做到 700 ms 以内，需走非推理快速路径 |

**流式传输消除的是“全量时长项”，而不是“首块延迟项”。** 没有流式传输时，你必须等待完整转录、完整 LLM 响应和完整音频生成。开启流式传输后这些等待消失了，但端点检测、最终转录、LLM 首 Token 以及 TTS 首音在来电者停口之后依然是串行执行的，这也是为什么 Pipecat 示例中的总延迟是各项之和。

按影响程度排序的优化杠杆：

- **全链路流式化。** 部分转录、Token 流式输出，以及从第一个分句就开始合成的分块 TTS。
- **精细调优端点检测。** 使用音频话轮检测器替代长静音超时；如果预算允许额外的 LLM 调用，可配合积极话轮结束与推测式生成。在 Pipecat 的示例中，端点检测约占单轮耗时的 19%，TTS 约占 34%。
- **将推理移出说话路径。** 立即给予应答确认，随后再委派执行。推理强度如今是一个延迟旋钮：`gpt-realtime-2.1` 直接暴露了该参数，而 Pipecat 默认将 GPT-5.x 语音调用的推理强度设为 `none`。务必确认你的后端模型确实支持调低：GPT-6 Astra 没有 `none` 档位，Claude Opus 5.5 无法关闭思考（thinking），而 Sonnet 5.5 的最低档位是 `between_tools`。
- **按目标并发度下的首音时间选择 TTS。** Voxtral-4B-TTS 在 H200 上并发 1 时实测为 70 ms，而在并发 32 时升至 552 ms（厂商公布），因此单并发数据不能直接用于容量规划。
- **把连接建立耗时算进去。** 它会直接叠加在第一轮对话上。LiveKit 1.8.2 将智能体启动时间缩短了高达 800 ms，而 OpenAI 的 Realtime API 支持 WARP（一种减少 WebRTC 往返次数的 IETF 草案协议包，目前主要适用于原生客户端，因为浏览器的支持尚不完整）。

测量来电者的真实体验：OpenAI 语音指南建议追踪到达**有效**语音回答的中位数与 p95 耗时，并将其与“让我帮您查一下”这类应答缓冲语分开统计。

---

## 每分钟成本 <a id="cost-per-minute"></a>

语音业务采用三种不同的计量维度计费，混淆它们是最常见的成本估算错误：

| 方案 | 目录价 | 每分钟成本 | 账单驱动因素 |
|------|--------|------------|--------------|
| **`gpt-live-1`** | \$0.05/会话分钟，按秒计费 | \$0.05 外加后端 Token | 会话时长，包含静音与后端等待时间；务必及时关闭空闲会话 |
| **`gpt-realtime-2.1`** | 音频每百万 Token：输入 \$32 / 缓存 \$0.40 / 输出 \$64 | 来电者音频约 \$0.019/分钟，智能体音频约 \$0.077/分钟（推算） | 每次响应都会重传整段对话，因此除非命中缓存费率，否则每分钟成本会随通话时长上升 |
| **`gpt-realtime-2.1-mini`** | 音频每百万 Token：\$10 / \$0.30 / \$20 | 约 \$0.006 / 约 \$0.024（推算） | 同样存在重传行为 |
| **Gemini 3.8 Live**（及 Extended Thinking） | 音频每百万 Token：输入 \$3 / 输出 \$12；文本 \$0.75 / \$4.50 | 输入约 \$0.005 / 输出约 \$0.018 | 思考 Token 按输出费率计费 |
| **xAI Grok voice** | \$0.08/分钟（`grok-voice-3.0`，与 2.0 同价） | \$0.08 | 按分钟固定计费；文本输入单独计费 |
| **流式 STT** | `gpt-live-transcribe` \$0.017/分钟；`gpt-transcribe` \$0.0045/分钟（仅已提交话轮，不含部分结果）；Deepgram Flux 按量付费 \$0.0077/分钟（预付 Growth 套餐 \$0.0065）；AssemblyAI Universal-3.6 Pro Realtime \$0.45/小时；ElevenLabs Scribe v2 Realtime \$0.39/小时；Voxtral Mini Transcribe Realtime 3 \$0.008/分钟（预览版）；Gemini 3.5 Transcribe Live 约 \$0.009/分钟 | \$0.0045-0.017 | AssemblyAI 对空闲 WebSocket 连接时间也会计费。在只需每轮最终转录的场景下，`gpt-transcribe` 可将 OpenAI STT 成本降低约 74% |
| **TTS** | Gemini 3.8 Flash TTS 每百万 Token 输入 \$0.50 / 输出 \$9（促销至 12 月 31 日，之后为 \$1 / \$18）；Flash-Lite TTS 音频输出 \$6/百万（之后 \$12）；`gpt-4o-mini-tts` \$12/百万音频 Token（快照于 2027 年 1 月 6 日关闭）；Voxtral TTS 3 \$13 与 AssemblyAI-TTS-1 \$15 每百万字符 | 视方案而定 | 务必为 2027 年 1 月 1 日 Gemini 价格翻倍做好预算 |
| **打包平台** | Vapi \$0.05/分钟 + 底层供应商按成本实收（不含电话费前约 \$0.08-0.13）；Retell 在测算示例中约 \$0.13；Bland \$0.12-0.14；ElevenLabs Agents 超额分钟 \$0.08（突发 \$0.16），使用 Eleven Realtime 另加 Token 费（Mini 每百万 \$0.20 输入 / \$6.00 输出，Max 为 \$1.80 / \$9.00）；Mistral Voice Agents 搭配 Mistral Small 4 为 \$0.04，更大模型为 \$0.08（预览版）；Deepgram Voice Agent \$0.075（自带 LLM 与 TTS 为 \$0.050）；Cartesia \$0.06，但 Cartesia 将于 2026 年 12 月 1 日停止托管 Line SDK 智能体（已排期） | \$0.04-0.14 | 平台服务费 + 模型选择；在 Eleven Realtime 上每分钟基础费率只是账单的一部分 |
| **流式翻译** | `gpt-realtime-translate` \$0.034/分钟；Gemini 3.5 Live Translate（预览版）约 \$0.037/分钟 | \$0.034-0.037/会话分钟 | 每种目标语言一个会话，因此会话数随说话人数乘以语言数线性增长 |
| **托管与电话通信** | LiveKit Cloud 与 Pipecat Cloud 约 \$0.01/分钟；Twilio Media Streams \$0.0044/分钟，对比 ConversationRelay \$0.07/分钟 | | |

Realtime 计费算术：来电者音频每 100 ms 记 1 个 Token（每分钟 600 个），智能体音频每 50 ms 记 1 个 Token（每分钟 1,200 个）。音频输入价格是文本输入的 8 倍（\$32 对比 \$4），音频输出约为文本输出的 2.7 倍（\$64 对比 \$24）。缓存音频输入价格为 \$0.40，比新输入低 98.75%，因此前缀缓存（prefix caching）的命中率直接决定了长时 Realtime 通话能否保持低成本。

**一通 5 分钟的通话**（含 2.5 分钟来电者语音与 2 分钟智能体语音，以下为推算的纯模型成本）：GPT-Live 为 \$0.25 外加后端 Token；`gpt-realtime-2.1` 约为 \$0.20 的新音频费用加上重传历史对话费用；如果全程流式传输来电者音频，Gemini 3.8 Live 约为 \$0.06 的新音频费用，外加其用量元数据中显示的每轮累计上下文费用；Grok 为 \$0.40。在打包平台上，同一通电话在不含电话通信费前就需要 \$0.40 至 \$0.65。原始模型音频成本已不再是开销大头；平台抽成、后端推理 Token 与空闲会话时长才是。参见 [FinOps 与 Token 经济学](../11-infrastructure-and-mlops/04-finops-and-token-economics.md)。

---

## 电话通信 <a id="telephony"></a>

**电话网络是窄带（narrowband）的。** Twilio Media Streams 音频固定为 8 kHz mu-law 格式。在 16 kHz 音频上训练的模型遇到它时可能会表现异常：Pipecat 的 Smart Turn v3 在 8 kHz Twilio 音频上就曾给出错误预测，直到流水线先将其重采样到 16 kHz 才恢复正常。务必检查每一跳的采样率。Vonage 的 WebSocket 接口支持 8、16 或 24 kHz 的 L16 编码。

**现在可以直接在模型供应商处终结 SIP。** OpenAI 直接接受 SIP 中继（`sip.api.openai.com`，并设有欧盟节点），采用 TLS 信令与 SRTP 媒体传输；GPT-Live 中继则要求使用 Opus 配合 SDES-SRTP。接听、拒接、转接（`refer`）和挂断均通过 API 控制，而双音多频（DTMF）按键事件则通过独立的服务端连接送达。外呼振铃最长 3 分钟，单通连接最长保持 2 小时。GPT-Live 还支持通过 WebSocket 接收 8 kHz 原始 G.711 mu-law 或 A-law 音频，xAI 的语音 API 同样支持 SIP。这里的权衡在于：省去你自己的媒体中继（media relay）虽然少了一跳延迟，但也同时移除了原本用于录音、脱敏以及执行同意声明的节点，因此决定砍掉中继前，先规划好这些能力落地在何处。

**答录机检测（Answering-machine detection）是一条独立的音频路径。** GPT-Live 委派不会将音频转发给后端，因此语音信箱检测需要一个自身具备音频能力的检测器在通话旁路并行运行（OpenAI 建议使用一个并行的 Realtime 会话）。如今各框架已将其内置为标准组件：Pipecat 1.12.0 将其语音信箱检测器重构为一个带 1 秒决策超时的分类器，ElevenLabs Agents 也新增了 Twilio 答录机检测。

**电话场景下的插话打断**必须清空运营商缓冲区（见上文），此外 Twilio ConversationRelay 的 `interruptSensitivity` 默认设为 `high`，在嘈杂线路上非常值得调优。2026 年 10 月 28 日，Twilio 正式全面上线了 ConversationRelay 的通话中动态配置、WebSocket 应用重连以及智能体回声提示过滤功能——在权衡其 \$0.07/分钟价格与原始 Media Streams 时，这两项能力正好消除了两个常见故障模式（应用 Socket 断连导致掉线，以及智能体听到自己的回声）。**DTMF 是输入数字的可靠兜底方案**：让来电者直接按键输入账号和日期，而不要靠口述。

---

## 会话限制与状态 <a id="session-limits-and-state"></a>

每家厂商都有硬性上限，长通话迟早会撞上它们：

| 平台 | 限制 | 应对设计 |
|------|------|----------|
| **OpenAI Realtime API** | 60 分钟会话上限；每次响应都会重传整段对话 | 裁剪并摘要历史；需要更长通话时携带种子状态重连 |
| **OpenAI GPT-Live** | 128K 上下文。使用超过 90% 时，会启动一个替代语音引擎，并注入你的指令（instructions）以及最多 8,192 Token 的历史（包含早期话轮的摘要）。指令上限 16,384 Token。未公布最长持续时间，但存在 `expired` 关闭原因。外呼 SIP 通话最长 2 小时 | 将槽位、预订记录和已验证身份保存在应用状态中；为上下文做版本控制 |
| **Gemini Live (3.8)** | 不开启上下文压缩时，纯音频最长 15 分钟，音视频最长 2 分钟；单次连接持续约 10 分钟并附带 GoAway 预警；恢复 Token 有效期为 2 小时 | 为长通话开启滑动窗口压缩；实现重连与断点恢复 |
| **Amazon Nova Sonic** | Nova 2 Sonic：8 分钟连接限制（AWS 文档提供了续期模式）。Nova 2.5 Sonic 发布资料未写明限制，因此应实测验证而非默认限制已解除 | 实现带状态交接的连接续期机制 |

**把语音模型的上下文当作缓存，而不是记录系统（system of record）。** OpenAI 的 GPT-Live 文档明确指出了这一点：经过压缩的对话历史并不是你的订单记录。任何业务依赖的事实（来电者确认了什么、预订了什么、证明了自己是谁）都必须存放在应用状态中，确保在上下文压缩、连接重连和模型切换后依然完好。9 月出现的两个客户端陷阱：在 Gemini 3.8 Live Extended Thinking 上，`turnComplete` 不再意味着模型处于空闲状态（需检查 `interaction_status`），而 GPT-Live 压根没有“语音响应结束”事件。针对旧版 API 编写的状态机在这两种情况下都会出错。

跨通话的持久化记忆属于文本层的职责；参见[智能体记忆与状态](../07-agentic-systems/05-agent-memory-and-state.md)。

---

## 对话中途的工具调用 <a id="tools-mid-conversation"></a>

**异步工具调用如今已是平台默认能力，而不再是花招技巧。** Gemini 3.8 Live 默认将工具调用设为非阻塞（支持调度模式 `SILENT`、`WHEN_IDLE`、`INTERRUPTED`；Extended Thinking 仅允许异步调用）。`gpt-realtime-2` 在后台执行时会先说出铺垫语（preambles）。LiveKit 1.6.0 新增了带填充话术和可取消标记（cancellable flag）的异步工具，Pipecat 支持异步函数调用，ElevenLabs Agents 也于 9 月 21 日默认开启了并行工具调用。“工具运行时先说点什么”的问题已经解决。设计重心已经转移到以下问题：

- **取消（Cancellation）。** 来电者在查询或预订正在进行时改变了主意。每个工具都需要一条取消路径，且语音层需要知道哪些操作已被取消。
- **重复（Duplicates）。** 推测式话轮和正式确认话轮同时触发了同一个工具。为每个逻辑操作使用幂等键（idempotency keys）（LiveKit 提供了 `on_duplicate="confirm"`）。
- **过期结果（Stale results）。** 后端还在按旧日期搜索时，来电者开口更正了日期。为每次委派盖上上下文版本号（context revision）戳，丢弃版本号已过期的结果；OpenAI 的 GPT-Live 迁移指南正是这样建议的。
- **口头宣称与实际完成动作的一致性。** OpenAI 建议在向 GPT-Live 迁移期间关闭并行工具调用，并校验口头确认是否与实际完成的动作相匹配。“您的预约已订好”必须由预订接口的返回结果生成，而不能凭模型的意图自行说出。

当你从单一 S2S Prompt 迁移至 GPT-Live 时，请拆分 Prompt：说话风格放入语音会话的指令（instructions）中；业务规则、工具定义与权限控制放入后端。

---

## 生产环境考量

**实体捕获（Entity Capture）是首要故障点。** 一旦 Agent 听错姓名、电子邮箱或确认码，后续所有流程都会随之失败。2026 年 9 月的 tau-Elicitation 预印本（arXiv 2609.13602）评测了四种语音配置：在文本 Agent 可以完全通过的任务上，它们捕获姓名、ID 和日期的鲁棒精确成功率仅为 0.14 至 0.41；在已确认的捕获错误中，仅有 24% 至 37% 得到了修复。采用“拼写、回读、纠正与确认”脚手架（Scaffold）可将鲁棒 Pass^3 提升 14 至 31 个百分点，代价是每次通话增加 21 至 28 秒。防御手段包括：为关键槽位设置确认脚手架、使用 DTMF 输入数字、关键术语偏置（Keyterm Biasing）、将低置信度片段路由至澄清提问，并在纠错成本高昂的场景中接受这额外的几秒耗时。

**隐私与数据留存策略因端点和厂商而异：**

| 厂商 | 关键信息 |
|------|----------|
| OpenAI | `/v1/realtime` 会保留数据 30 天用于滥用监控，并支持申请零数据留存（Zero Data Retention）；`/v1/live/sessions` 在有限条件下符合资格；文件转录（`/v1/audio/transcriptions`）不保留任何数据，但流式转录运行在独立的 Realtime 端点上，因此务必核对实际调用的端点 |
| Vapi | HIPAA 模式与零数据留存无法同时开启；HIPAA 合规方案费用为每月 \$2,000 |
| ElevenLabs | 仅企业版（Enterprise）支持签署 BAA，且要求开启零数据留存 |
| Deepgram | Flux 会拒绝实体脱敏（Entity Redaction）请求；Nova 流式接口支持该功能 |
| AssemblyAI | 流式接口仅对最终轮次（Final Turns）做脱敏，不对部分结果（Partials）脱敏，也不对音频脱敏 |
| LiveKit | 1.7.0 版本将 PII 脱敏扩展到了音频录音 |

你所选择的 STT 和平台会直接约束整体的合规态势，因此务必检查部分转录结果和音频录音上的脱敏情况，而不仅仅看最终文本。

**安全性。** 音频本身就是一种注入通道。多项预印本研究报告显示，在 13 个音频语言模型中，人耳不可察觉的音频注入成功率高达 79% 至 96%，其中包括诱导商用语音 Agent 执行未授权操作（AudioHijack，arXiv 2604.14604）；针对 Gemini 3 Pro 搭载在并发语音中的注入攻击成功率为 69.1%（arXiv 2607.28165）；通过口语打断实施越狱的成功率为 48.7%（DuplexJail）。务必将工具授权放在确定性的后端策略中，绝对不要放在语音模型的 Prompt 里。此外，声音绝对不能作为身份认证凭据：克隆声音成本极低（ElevenLabs Eleven v4 仅需 10 秒音频即可克隆），FBI 曾于 2025 年 5 月针对冒充美国高级官员的 AI 语音消息发出警告，而 Pindrop 报告 2024 年联络中心欺诈损失达 \$12.5B（厂商报告数据）。请采用带外方式（Out-of-Band）验证身份。

**可观测性。** LiveKit 1.8.0 迁移到了 OpenTelemetry GenAI 语义约定（包含破坏性的属性重命名），新增了 `realtime_inference` Span，并在导出前于进程内剥离 PII。Pipecat 1.9.0 新增了分阶段延迟拆解，而 LiveKit 1.8.7（10 月 14 日）为实时 Agent 新增了端到端延迟（End-to-End Latency）指标，这正是延迟章节建议重点跟踪的核心数值。GPT-Live 的用量事件属于累积快照，直接累加会导致重复计数，且后端用量是单独上报的。由于属性名称会随版本变动，请将监控面板查询绑定到具体的框架版本。

---

## 评测

**遵循 OpenAI 的“爬、走、跑（Crawl, Walk, Run）”渐进式评测路径：** 先使用合成语音，再回放真实人类录音，最后引入独立的模拟主叫方（Simulated Caller）。基于后端状态验证任务结果（例如预订是否成功创建、日期是否正确），而不是仅仅对照转录文本。加入声学压力测试（噪声、口音、8 kHz 音频）以及分语种测试包。

**能捕获真实故障的核心指标：** 给出有效语音回答的中位数与 p95 耗时；误抢话率（False Barge-in Rate）；p95 端点检测延迟（Endpointing Delay）；精确实体捕获率；经后端验证的任务成功率；人工转接率（Handoff Rate）。Sierra 的上线就绪检查清单涵盖延迟、轮次切换、听觉识别、上下文、行动执行、安全护栏（Guardrails）与人工转接。

| 基准测试 | 评测维度 | 当前数据 |
|----------|----------|----------|
| **tau-Voice**（Sierra，arXiv 2603.13686，2026 年 3 月） | 在噪声、口音与打断条件下通过全双工语音完成工具调用任务 | 文本 Agent 为 85%；语音 Agent 在纯净音频下为 31–51%，在真实条件下为 26–38%；79–90% 的失败源于 Agent 自身行为 |
| **tau-bench voice leaderboard**（Sierra，1.x） | 零售、航空、电信、银行 | `gpt-live-1` 的 pass@1 为 81.7%（据发布报道，搭配中等推理强度的 GPT-6 Astra），Pine Voice Preview 为 75.4%，`grok-voice-think-fast-1.0` 为 67.3%。tau-bench 2.0.0（10 月 19 日）新增了六语种测试包、冻结语音基准测试以及一个包含 200 个任务的实体捕获领域，其发布说明指出“分数与 1.x 不具可比性” |
| **厂商报告数据** | 同一任务系列 | Google：Gemini 3.8 Live Extended Thinking 为 68.6%，基础版为 30.1%；在 Google 的对比表中 GPT-Live-1 搭配 Astra 为 67.9%。OpenAI：GPT-Live 首次尝试为 83.6%，而搭配 Astra 后端的 `gpt-realtime-2.1` 为 45.7%。上述数据均不可与排行榜或彼此之间直接横向对比 |
| **tau-Elicitation**（arXiv 2609.13602，预印本） | 姓名、ID、日期的精确捕获 | 0.14–0.41 鲁棒精确成功率 |
| **tau-Multilingual**（arXiv 2609.35820，预印本） | 非英语任务 | 西班牙语、葡萄牙语、印地语与英语差距在 3.2 个百分点以内；韩语 -14.7，普通话 -8.4 |
| **APEX-Voice**（arXiv 2609.34973，预印本） | 专业领域多步工作流 | 目前尚无前沿语音系统达到 25% 以上的 Pass@1；最高 Reliable@3 为 10.8%；有状态协调（Stateful Coordination）是主要故障原因 |
| **Artificial Analysis 语音到语音（Speech-to-Speech）** | 推理能力、对话动态特性、延迟 | Big Bench Audio 已趋于饱和（最高分在 97.6% 至 99.7% 之间）；对话动态特性（Conversational Dynamics）：StepAudio 3 98.9%，GPT-Live-1 97.3%，Gemini 3.8 Live 96.1% |

务必留意全双工得分背后使用的是哪一个推理后端：同一套语音层搭配不同的底层模型，得分差异会非常显著。相关工具链也已部分跟上：OpenAI Agents SDK 在 v0.21.0 中增加了语音测试模块，并在 0.23.0 中将 `gpt-transcribe` 设为默认语音 STT 模型（对于未锁定模型版本的开发者来说，这是一次静默替换）；Pipecat 则内置了配合 LLM 裁判（LLM Judges）的脚本化评测 CLI。参见 [评测 Agent 系统](../07-agentic-systems/10-evaluating-agentic-systems.md)。

---

## 监管与披露

| 法规 / 规则 | 状态 | 对语音 Agent 的影响 |
|-------------|------|---------------------|
| **《欧盟人工智能法案》（EU AI Act）第 50 条** | 自 2026 年 8 月 2 日起适用。对合成音频进行机器可读标记的宽限期延至 2026 年 12 月 2 日，且仅适用于 8 月 2 日前投放市场的系统 | 在首次交互时即须告知来电者其正在与 AI 对话。欧盟委员会于 7 月 20 日发布的指南指出，Agent 还必须披露其代表哪一方行事，且公众对 AI 的普遍认知并不构成“交互对象显而易见”的豁免理由 |
| **欧盟内容标记行为准则（EU Code of Practice on marking）**（2026 年 6 月 10 日定稿） | 自愿性合规路径 | 至少采用两层标记（签名元数据加上不可察觉的水印）；纯音频内容允许使用语音免责声明 |
| **美国 FCC 24-17**（2024 年 2 月） | 已生效 | 依据《电话消费者保护法》（TCPA），AI 生成的语音属于“人工或预先录制语音（artificial or prerecorded voice）”，因此外呼 AI 电话需要获得事先明确同意（电话营销需书面同意）；每次通话均须保留同意记录台账 |
| **FCC 24-84**（2024 年 8 月） | 拟议规则；尚未检索到最终规则 | 拟要求在收集同意时以及每次通话开始时披露使用了 AI；无论最终规则是否落地，均建议主动披露 |
| **FCC 同意撤销规则**（FCC 26-67，2026 年 9 月 30 日通过） | 最终规则于 2026 年 10 月 26 日刊登于《联邦公报》（Federal Register）；**2026 年 11 月 25 日生效**。配套拟议规则（意见征询截止 11 月 25 日，答复截止 12 月 28 日）正就缩短响应撤销的期限、全盘撤销（revoke-all）机制、双向短信及关联方适用范围征求意见 | 通过将 AI 语音视作人工语音的 FCC 24-17 规则，该规定同样覆盖 AI 语音通话。它取代了 2024 年的“全盘撤销”规则：来电者可将退订范围限制在特定的信息类通话类别，但针对电话营销的退订仍会终止所有电话营销。仅当通话中清晰且显著地告知了唯一退订方式时，方可将该方式设为排他性渠道（例如针对语音 Agent 的自动语音或按键退订）；否则任何合理请求均视为有效，因此 Agent 必须能够识别口头退订请求并记录其适用范围 |
| **加州 AB 2905 法案** | 2025 年 1 月 1 日生效 | 在播放自动拨号语音消息前，必须由真实自然人声披露该语音为 AI 生成 |
| **得克萨斯州 TRAIGA** | 2026 年 1 月 1 日生效 | 规定了政府机构与医疗服务提供方的披露义务；声纹属于生物识别标识符 |
| **陪伴型聊天机器人法规** | 已在加州（SB 243）、纽约州、新罕布什尔州和夏威夷州颁布；另有八个州的法律将于 2027 年生效（康涅狄格州、俄勒冈州和华盛顿州为 1 月 1 日生效） | 若你的语音产品属于陪伴型应用，须履行 AI 披露义务并落实未成年人保护措施 |

**设计影响：** 在开场白中加入口头披露，明确说明 AI 身份及所代表的商业主体，该披露需基于固定脚本生成（若全双工模型无法逐字朗读，则通过 TTS 播报），并对所有合成音频添加水印。Gemini Live 已在其音频中内置嵌入了 SynthID。应将水印视为合规信号而非防欺诈手段：已公开的攻击方法能够剥离常见的音频水印（AudioSeal、WavMark、SilentCipher、Perth），且各检测器通常只能识别各自厂商的输出。

**声音克隆与数字人（Avatars）。** 为任何克隆声音保留同意记录（Gemini Flash-Lite TTS 的声音复刻要求进行同意验证；田纳西州《ELVIS 法案》保护声音肖像权）。两大主流 API 现已原生提供定制音色功能（OpenAI 面向 GPT-Live 的 Prompt 生成音色功能已于 10 月 16 日 GA；Gemini 3.8 TTS 于 11 月 4 日推出声音混音（Voice Remixing）功能，可返回可复用的 `voice_` ID），因此声音身份治理同样适用于超大规模云厂商的 TTS 服务，而不仅限于专业声音克隆厂商。语音 Agent 也正在获得视觉形象：据报道，Google 的 Live Avatar 已于 9 月 25 日在 Gemini Enterprise 中 GA；Tavus 在其内部研究中称，48% 的参与者在经过一分钟通话后认为其 Griffin 数字人是真人（厂商报告数据）。上述所有披露义务同样适用于数字人 Agent。参见 [多模态生成](../19-multimodal-generation/01-multimodal-generation.md#provenance-and-safety) 与 [AI 治理与合规](../13-reliability-and-safety/04-ai-governance-and-compliance.md)。

---

## 成熟度实事求是评估

截至 2026 年 11 月已趋于成熟的能力包括：能够处理反馈词（Backchannels）和打断的全双工轮次切换；显著优于静音阈值的音频轮次检测；带语音进度播报的异步工具调用；直连模型厂商的 SIP 接入；以及足够低廉的原始音频计费（使得许多账单中占主导地位的是平台费用而非模型本身）。

仍然困难的领域包括：姓名、ID 与日期的精确捕获；有状态多步工作流（在 APEX-Voice 上尚无系统突破 25% Pass@1）；主要欧洲语言之外的非英语表现；长时通话中的会话与连接时长限制；全双工模型对合规话术的逐字输出；以及音频提示词注入（Audio Prompt Injection）。

真实部署情况印证了这一点。截至 2026 年 7 月，Taco Bell 在约 890 家门店运行 Omilia 的语音点餐系统，但在 2025 年因一笔“18,000 杯水”的病毒式传播异常订单放缓了早期推广后，如今已改为选择性挑选门店上线；Metrigy 于 7 月发布的一项调查发现，80% 的消费者仍更偏好人类点餐员。由此形成的生产级工程模式是：设置订单合理性上限、支持按门店和时段切回人工，并以人工干预率作为上线门控指标（Gating Metric）。

**能力差距确已收窄，但前提是挂载了推理能力。** 2026 年 3 月的 tau-Voice 论文发现，在真实声学条件下，语音 Agent 仅保留了同等文本 Agent 约 30% 至 45% 的任务能力。到了 5 月，Sierra 报告的最前沿水平达到 67%（`grok-voice-think-fast-1.0`），约为文本能力的 79%，较 2025 年 8 月 `gpt-realtime-1.0` 的 30% 大幅提升。9 月的领先方案均将语音层与推理后端或思考模式（Thinking Mode）结合使用；不带推理能力的纯语音到语音模型仍停留在旧区间附近（Gemini 3.8 Live 基础版为 30.1%，Google 报告数据）。**语音 Agent 依然不是“文本 Agent 加个麦克风”这么简单。** 剩余差距主要集中在精准听清实体信息以及在长通话中维持状态，因此架构设计必须针对性应对：显式确认关键槽位、将权威状态保存在后端、保留人工转接路径，并在噪声、打断和 8 kHz 音频条件下开展评测。

---

## 面试真题

### Q：请详细拆解语音 Agent 的延迟预算（Latency Budget）。这些毫秒级耗时分别花在哪里，提升延迟表现的最大单一杠杆是什么？

**高分回答：**
人类在对话轮次之间大约留出 200 ms 的间隔；生产级 Agent 通常落在 0.8 至 1.3 s 左右。Pipecat 给出的典型级联流水线示例是一个很好的参照基准，总计 1.044 s：端点检测（Endpointing）200 ms、最终转录 125 ms、LLM 首 Token 336 ms、轮次结束判定 24 ms、TTS 首段音频 359 ms。独立实测显示，具备推理能力的语音到语音模型到达首段音频的耗时在 0.70 至 1.34 s 之间，因此 S2S 并不天然更快。流式处理是必选项，但它消除的是整段生成耗时，而非首块耗时：在主叫方停止说话之后，端点检测、最终转录、首 Token 和首段音频仍然串行执行。因此，在流式处理之后最大的优化杠杆就是端点检测：用音频轮次检测器替代固定静音超时，并且如果能承担多出 50% 至 70% 的 LLM 调用成本，还可以结合激进轮次结束判定（Eager End of Turn）与推测性生成（Speculative Generation），同时将有副作用的工具调用暂挂至轮次最终确认后再执行。其次，将重推理移出说话主路径（先快速应答再后台委派，并选择真正支持低推理强度的后端），同时根据真实并发下的首段音频延迟来选型 TTS。在指标度量上，我会将“给出有效回答”的中位数与 p95 耗时和单纯的应答确认分开统计。

### Q：级联流水线（Chained Pipeline）、单一语音到语音模型，还是“全双工前端 + 推理后端”架构：你会如何选型？

**高分回答：**
我会从通话必须满足的硬性保障条件出发来做决定。如果需要逐字合规披露、分阶段审计与脱敏，或者依赖特定领域的 STT 模型，我会选择级联流水线，因为每个环节边界都有文本流转，能够提供完整日志、可替换组件以及策略拦截钩子。如果任务逻辑较浅且交互自然度最优先，单一语音到语音模型最为简洁，而 Gemini 3.8 Live 大约每分钟主叫音频 \$0.005、每分钟 Agent 音频 \$0.018 的定价使其成本非常低；若使用 Realtime API，则会重点关注成本随通话时长增长的问题以及 60 分钟的会话上限。如果已经有一套配备工具和业务规则的文本 Agent，或者任务确实需要深度推理，我会在其前方部署像 GPT-Live 这样的全双工前端：每会话分钟 \$0.05 加上后端 Token 费用，既能获得自然的轮次切换体验，又能实现清晰的职责划分——由后端掌控状态与工具授权。这种解耦架构的代价在于工程复杂度：压缩后的语音上下文、主叫方自我纠正时产生的过期结果，以及无法保证逐字按脚本播报；因此我会在应用层维护权威状态、为每次委派调用加上版本号，并将强制性披露话术路由至 TTS 播报。无论采用哪种架构，我都会将工具授权放在语音模型之外，因为音频提示词注入在现实中是切实可行的攻击手段。

---

## 参考资料

- OpenAI，[语音 Agent 指南](https://developers.openai.com/api/docs/guides/voice-agents)、[GPT-Live 对话指南](https://developers.openai.com/api/docs/guides/live-conversations)、[GPT-Live 迁移指南](https://developers.openai.com/api/docs/guides/live-migration)、[语音延迟与成本](https://developers.openai.com/api/docs/guides/voice-latency-cost) 与 [SIP 接入](https://developers.openai.com/api/docs/guides/voice-sip)
- Google，[Gemini 3.8 Live 模型页](https://ai.google.dev/gemini-api/docs/models/gemini-3.8-live) 与 [Live API 会话管理](https://ai.google.dev/gemini-api/docs/live-api/session-management)
- Sierra，“tau-Voice: Benchmarking Full-Duplex Voice Agents on Real-World Domains”（arXiv:2603.13686）、[tau-Voice 基准测试博客](https://sierra.ai/blog/tau-voice-benchmarking-real-time-voice-agents-on-real-world-tasks) 与 [tau-bench 排行榜](https://taubench.com/)
- LiveKit，[轮次检测器文档](https://docs.livekit.io/agents/build/turns/turn-detector/)、[自适应打断处理](https://livekit.com/blog/adaptive-interruption-handling) 与 [Agents 发布记录](https://github.com/livekit/agents/releases)
- Pipecat，[版本发布记录](https://github.com/pipecat-ai/pipecat/releases) 与 [Smart Turn v3](https://huggingface.co/pipecat-ai/smart-turn-v3)
- Deepgram，[Flux TTS 概览](https://developers.deepgram.com/docs/flux-tts/overview) 与 [更新日志](https://developers.deepgram.com/changelog)
- Hugging Face，[Open ASR 排行榜](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)
- Artificial Analysis，[语音到语音排行榜](https://artificialanalysis.ai/speech-to-speech)
- Twilio，[Media Streams WebSocket 消息规范](https://www.twilio.com/docs/voice/media-streams/websocket-messages)
- FCC，[关于 AI 生成语音的宣告性裁定 FCC 24-17](https://docs.fcc.gov/public/attachments/FCC-24-17A1.pdf)
- 美国联邦公报（Federal Register），[关于撤销自动拨号电话同意的 FCC 26-67 最终规则](https://www.federalregister.gov/documents/2026/10/26/2026-21821/enhancing-the-ability-of-consumers-to-control-the-robocalls)（2026 年 10 月 26 日）与[配套拟议规则](https://www.federalregister.gov/documents/2026/10/26/2026-21820/modernizing-the-ability-of-consumers-to-control-robocalls)
- AWS，[Amazon Nova 2.5 Sonic 正式发布公告](https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-nova-2.5-Sonic/)（2026 年 10 月 5 日）；xAI，[发布说明](https://docs.x.ai/docs/release-notes)
- 欧盟委员会，[第 50 条透明度指南](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems) 与 [AI 生成内容行为准则](https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content)
- Cekura，[语音 AI 评测指标](https://www.cekura.ai/blogs/voice-ai-evaluation-metrics)

---

*上一篇：[安全与治理](../17-tool-use-and-computer-agents/07-safety-and-governance.md) · 下一篇：[多模态生成](../19-multimodal-generation/01-multimodal-generation.md)*
