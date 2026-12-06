# 案例研究：医疗健康领域语音 AI 助手

## 问题描述

某医院网络希望构建一套**基于语音的 AI 助手**，辅助护士记录患者就诊过程。护士自然口述沟通内容，AI 系统实时展示转录文本，并生成结构化的临床病历供审阅。

**面试中给出的约束条件：**
- 符合 HIPAA 合规要求（涉及受保护的健康信息（Protected Health Information, PHI）处理）
- 适用于嘈杂的医院环境
- 实时转录（延迟低于 500ms）
- 必须准确使用医学专业术语
- 与现有电子健康记录（Electronic Health Record, EHR）系统集成（Epic 或 Oracle Health，前身为 Cerner）
- 患者需同意录音，并在州法律要求时披露 AI 的使用情况（德克萨斯州自 2026 年 1 月 1 日起已要求医疗服务提供方披露 AI 的使用）

这正是**环境病历记录员（Ambient Scribe）**模式，如今已成为主流产品类别：EHR 厂商正在将其内置（如 Epic 的 AI Charting），已发表的临床效果研究也为系统效果设定了切合实际的预期（参见[衡量成功标准](#measuring-success)）。

---

## 面试原题

> “设计一个语音助手，让护士在接诊患者期间可以通过语音与其交互，并在 EHR 中生成结构化的临床病历。”

---

## 解决方案架构

```mermaid
flowchart TB
    subgraph Capture["音频采集"]
        MIC["护士设备"] --> VAD["语音活动检测 (VAD)<br/>静音片段绝不进入 ASR"]
        VAD --> STREAM["音频流"]
    end

    subgraph Transcription["实时转录"]
        STREAM --> ASR["流式医疗 ASR<br/>签署 BAA 的云端或本地部署"]
        ASR --> RAW["实时转录文本<br/>含词级置信度"]
    end

    subgraph Processing["临床后处理（就诊结束后）"]
        RAW --> DIARIZE["说话人分离 (Speaker Diarization)<br/>区分护士与患者"]
        DIARIZE --> NER["医疗 NER<br/>症状、用药、生命体征"]
        NER --> STRUCTURE["病历结构化器<br/>BAA 覆盖下的 LLM，结构化输出"]
        STRUCTURE --> CHECK["溯源校验与<br/>完整性检查"]
    end

    subgraph Output["EHR 集成"]
        CHECK --> REVIEW["护士审阅界面"]
        REVIEW --> APPROVE{"是否批准？"}
        APPROVE -->|是| EHR[("Epic / Oracle Health<br/>通过 FHIR 集成")]
        APPROVE -->|编辑| EDIT["护士修改"]
        EDIT --> EHR
        EDIT --> DIFF[("草稿到签字版本的差异<br/>质量信号")]
    end
```

---

## 关键设计决策

### 1. ASR 部署位置：BAA 约束下的云端，还是本地部署

**解答：** HIPAA 并不强制要求本地部署（On-Premises）处理。它要求具备安全保障措施，并与所有处理 PHI 的供应商签署**业务伙伴协议（Business Associate Agreement, BAA）**，目前大多数商业化环境病历记录员均采用云端交付。因此，这一选择取决于医院政策、病房网络连接性、成本和准确率，而非法律强制规定：

| 方案 | 示例 | HIPAA 合规态势 | 成本 | 注意事项 |
|------|------|----------------|------|----------|
| BAA 约束下的云端流式 STT | OpenAI `gpt-live-transcribe`（$0.017/分钟）；AssemblyAI Universal-3.6 Pro Realtime（$0.45/小时，2026 年 9 月发布，替代了 Universal-3.5 Pro Realtime）；ElevenLabs Scribe v2 Realtime（$0.39/小时） | BAA 加零数据留存。OpenAI 的文件转录端点不留存数据，但流式转录运行在独立的 Realtime 端点上，因此需确认其数据留存策略；ElevenLabs 仅在 Enterprise 版签署 BAA 并要求零留存 | 按分钟计费，无需 GPU | 确认具体端点是否在 BAA 覆盖范围内；流式脱敏存在缺口（AssemblyAI 仅对最终轮次文本脱敏，且不对音频脱敏） |
| 医疗微调云端 STT | ElevenLabs Scribe v2 Medical（2026 年 9 月 11 日正式发布）；Deepgram `nova-3-medical`（临床通用），以及针对药物名称密集型工作流的 `nova-3-pharma`（2026 年 9 月 17 日发布）；AssemblyAI Medical Mode（`"domain": "medical-v1"`，在 Universal-3.6 Pro Realtime 基础上增加 $0.15/小时，厂商报告临床实体漏检率降低约 20%） | 相同的 BAA 要求 | 按分钟计费 | 临床词汇识别更佳；需使用本院病房真实录音进行验证 |
| 本地部署流式模型 | NVIDIA `nemotron-3.5-asr-streaming-0.6b`（OpenMDW 许可，允许商业使用；分块大小可在 80 到 1,120 ms 之间选择） | 音频不出内网 | GPU 集群及运维成本；仅在高利用率下才具成本优势 | 需自行承担模型更新、扩缩容、故障转移及准确率 Eval |

**我们的选择：** 默认采用具备零数据留存保证的 BAA 约束下医疗云端 STT（Speech-to-Text）；对于安全策略严禁音频外传或病房网络不稳定的院区，则采用本地部署流式模型。两者位于同一抽象接口之后，使得不同院区可以在不改动流水线其余部分的情况下自由切换。本地部署模型的分块大小（Chunk Size）是延迟调节旋钮：更小的分块能降低延迟，但会牺牲一定准确率。

**为什么不采用几年前该设计的默认选择——在本地 GPU 上部署 Whisper Large v3：**

- 它原生不支持流式处理，因此要满足 500 ms 的转录延迟预算，必须采用分块变通方案。
- 在准确率上它已被开源模型超越：在 Open ASR Leaderboard（2026 年 10 月快照）上，其平均词错误率（Word Error Rate, WER）为 5.78%，而 Qwen3-ASR-1.7B 为 4.31%，parakeet-tdt-0.6b-v2 为 4.70%。
- 它会**在静音时产生幻觉**。Careless Whisper 研究（FAccT 2024）发现，约 1% 的转录结果中存在完全虚构的短语，其中 38% 具有危害性，且在存在长段非人声片段的说话人录音中出现频率不成比例地高。而在临床接诊过程中，护士检查患者期间会频繁出现停顿。

OpenAI 托管版 Whisper 也即将退场：`whisper-1` 以及 `gpt-4o-*-transcribe` 系列模型将于 2027 年 2 月 26 日停用（替代型号为 `gpt-transcribe` 和 `gpt-live-transcribe`）。

### 2. 说话人分离：谁说了什么

**解答：** 病历必须区分“患者主诉头痛”和“护士观察到患者痛苦表情”。我们采用如下方案：

```python
# 使用 Pyannote 进行说话人分离
diarization = pipeline("audio.wav")
# 输出示例：[(0.0, 1.5, "SPEAKER_0"), (1.5, 4.2, "SPEAKER_1"), ...]

# 基于声纹特征映射说话人角色
roles = identify_roles(diarization, known_nurse_voiceprint)
# 输出示例：{"SPEAKER_0": "nurse", "SPEAKER_1": "patient"}
```

护士的设备在初始化设置时录入其声纹用于角色识别。根据伊利诺伊州 BIPA 法案和德克萨斯州法律，声纹属于**生物识别标识符（Biometric Identifier）**，因此录入需要书面知情同意、明确的数据留存时间表，并在护士离职时删除数据。绝不能录入患者声纹。如果改用供应商内置的说话人分离功能，务必核查其生命周期：OpenAI 的 `gpt-4o-transcribe-diarize` 将于 2027 年 2 月 26 日停用。

### 3. 用于结构化抽取的医疗 NER

**解答：** 我们需要的是结构化数据，而不仅仅是散文文本。医疗命名实体识别（Named Entity Recognition, NER）抽取以下内容：

```mermaid
flowchart LR
    TRANSCRIPT["患者称头痛已持续 3 天，<br/>曾服用 Tylenol 500mg 两次"]
    
    TRANSCRIPT --> NER["医疗 NER"]
    
    NER --> SYMPTOMS["症状：<br/>头痛，持续 3 天"]
    NER --> MEDS["用药：<br/>Tylenol 500mg，2 次"]
    NER --> VITALS["生命体征：未提及"]
```

我们在 NER 阶段使用微调后的 BioBERT 模型而非 LLM，因为 NER 要求极高的速度和确定性。

---

## 应对嘈杂环境

医院环境嘈杂，危险的故障往往不是某个词识别含糊，而是模型以极高置信度输出了一句根本没人说过的话。我们采用多重策略来应对：

1. **定向麦克风**：护士设备上的定向麦克风聚焦于近距离语音
2. **VAD 门控（VAD Gating）**：静音与非语音片段绝不送入 ASR，从而将最容易滋生幻觉短语的长停顿隔绝在模型之外
3. **说话人隔离（Speaker Isolation）**：抑制背景人声，避免隔壁病床的对话混入当前病历（例如 AssemblyAI 的 Voice Focus 仅增加 $0.10/小时）
4. **置信度阈值**：如果 ASR 置信度 <0.7，则标记该片段交由护士复核，而不是盲目猜测
5. **词表偏置（Vocabulary Biasing）**：将医学术语和科室常用药品目录作为关键热词（Keyterms）传给 ASR（例如 Gemini 3.5 Transcribe 最多支持 1,000 个偏置词条）

---

## 结构化病历格式

LLM 生成 SOAP 格式的临床病历：

```python
note_prompt = f"""
Generate a clinical SOAP note from this encounter transcript.

Transcript:
{transcript_with_speakers}

Extracted entities:
- Symptoms: {symptoms}
- Medications: {medications}
- Vitals: {vitals}

Output format:
S (Subjective): Patient's reported symptoms
O (Objective): Nurse's observations and measurements
A (Assessment): Clinical impression
P (Plan): Next steps, orders
"""
```

利用模型提供商的结构化输出（Structured Outputs）能力直接按 JSON Schema 生成结果，而不是解析纯文本；并在送审前执行**事实溯源检查（Grounding Check）**：草稿中的每一条临床陈述都必须能回溯到转录文本中的具体片段，缺乏依据的陈述会在审阅界面上高亮提示。生成病历所用的模型必须在与 ASR 相同的 BAA 及零留存条款下运行；同时将模型名称放在配置项中管理，因为云端托管模型系列每年都会迭代更新数次。

---

## EHR 集成（FHIR）

输出格式必须满足 EHR 的机器可读要求：

```json
{
  "resourceType": "DocumentReference",
  "status": "current",
  "type": {
    "coding": [{"system": "http://loinc.org", "code": "34746-8", "display": "Nurse note"}]
  },
  "subject": {"reference": "Patient/12345"},
  "author": [{"reference": "Practitioner/nurse789"}],
  "content": [{
    "attachment": {
      "contentType": "text/plain",
      "data": "base64-encoded-soap-note"
    }
  }],
  "context": {
    "encounter": {"reference": "Encounter/visit456"}
  }
}
```

---

## 延迟预算

虽然约束条件要求“实时”，但实际上只有一条链路需要真正的实时性。拆分延迟预算是资深架构师（Staff-level）的关键决策：

| 链路 | 预算 | 决定因素 |
|------|------|----------|
| 护士屏幕上的实时转录 | 中间结果（Partials）低于 500 ms | 流式 STT 中间结果。需监控 p95 而非中位数：对于 Universal-3.6 Pro Realtime（2026 年 9 月），AssemblyAI 报告经 VAD 后的流式延迟 P50 约为 150 ms、P90 为 240 ms，但在 12,460 通英文语音 Agent 对话中，轮次结束（End-of-Turn）延迟中位数达 537 ms（厂商报告数据），因此 500 ms 指标必须适用于中间增量转录文本，而非最终定稿文本 |
| 就诊结束后生成病历草稿 | 低于 60 秒 | 在完整转录文本上一次性运行说话人分离、NER、LLM 结构化与溯源校验 |
| 护士审阅与签字 | 人工耗时 | 瓶颈在于审阅界面交互效率，而非模型推理 |

在就诊结束后**异步**生成病历，而非逐句实时生成，可以让结构化模型掌握完整上下文（包括口误纠正、后补的生命体征数据），并将 LLM 完全移出延迟敏感的核心链路。

---

## 衡量成功标准 <a id="measuring-success"></a>

**质量指标：草稿到签字版本的差异（Draft-to-Signed Diff）。** 护士的每一次修改都是一条带标注的纠错样本。按 SOAP 各分区、各病区及每位护士统计编辑距离（Edit Distance）；在更换供应商或模型后若该指标骤增，即触发回归告警。同时结合溯源检查的无依据陈述率进行综合评估。

**业务价值取决于实际采纳率，而非许可证数量。** 一项涵盖五个学术医疗系统的 JAMA 研究（2026 年 4 月，据行业报道摘要）发现，环境病历记录员平均每 8 小时班次减少 16.0 分钟的文书工作时间，对高频使用者（半数以上接诊使用）可减少 27.3 分钟，但所有采用者中仅有 32% 为高频用户，且下班后使用 EHR 的时间并未显著下降。另一项较早的 JAMA Network Open 研究（2025 年 10 月，n=263）发现，使用 30 天后医护人员职业倦怠率从 51.9% 降至 38.8%。这两项研究的对象均为门诊医生及高级执业临床医师，而非住院部护士，因此需要自行度量核心指标：每班次文书记录分钟数、下班后补写病历时长，以及每位护士的实际使用率。

---

## 面试追问环节

**Q：如何处理医学缩写和专业行话？**

A：我们维护一套自定义词表，将常见缩写（如 PRN、BID、SOB）映射为完整术语。该词表同时注入 ASR 模型（提升语音识别准确率）以及 LLM 的 Prompt 中（确保在病历中准确展开）。

**Q：如果护士在说话中途自我纠正怎么办？**

A：我们检测常见的自我纠正表达模式（如“actually, I mean...”、“no wait, it's...”），并仅采纳纠正后的版本。在 Prompt 中也会指示 LLM 当存在前后冲突时优先采用较晚陈述的信息——这也是选择在就诊结束后统一结构化生成病历、而非逐句实时生成的另一大原因。

**Q：如何确保 AI 不会遗漏关键信息？**

A：我们设计了“完整性检查（Completeness Check）”，核验生成的病历是否涵盖了所有抽取出的实体。如果 NER 识别出“chest pain”（胸痛），但 SOAP 病历中未提及，系统会标记出来提醒护士复核。此外，我们还运行“安全关键（Safety Critical）”检测器，一旦检测到自杀倾向、虐待或其他法定强制报告触发词，立即升级告警。

**Q：上线六个月后，你如何证明该系统是安全且物有所值的？**

A：安全性方面：监控溯源检查的无依据陈述率、分章节的草稿到签字版本编辑距离，以及每月一次的人工抽样审计（将已签字病历与原始录音比对），重点核查包含长段静音的接诊录音——这正是 ASR 幻觉高发的区间。价值方面：按每位护士的实际使用频率分层统计每班次文书耗时和下班后写病历时长，因为已发表的效率收益主要集中在高频用户群体。如果采纳率偏低，症结在于工作流设计与培训，而不是换一个更好的模型。

---

## 面试核心要点总结

1. **HIPAA 意味着 BAA，而不是自建机房**：在签署 BAA 且零数据留存的条件下，云端 ASR 同样符合 HIPAA；是否本地部署取决于院方政策或网络连通性
2. **静音即是风险源**：用 VAD 为 ASR 设立门控，因为语音模型容易在停顿期间产生幻觉
3. **说话人分离至关重要**：谁说了什么在临床上具有决定性意义，而录入护士声纹需满足生物识别数据知情同意要求
4. **混合抽取架构**：快速 NER 负责提取结构化实体，LLM 负责组织病历行文，并全部溯源至原始转录片段
5. **始终保留人工复核**：并将草稿到签字版本的差异作为核心质量度量指标

---

*相关章节：[实时语音 Agent](../18-voice-and-audio-agents/01-realtime-voice-agents.md)、[模型分类体系](../02-model-landscape/01-model-taxonomy.md)、[可靠性模式](../13-reliability-and-safety/03-reliability-patterns.md)*
