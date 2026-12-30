---
layout: post
title: "Voice Agent 的架构、模型选择与配置"
date: 2026-12-30
lang: zh-CN
categories: [Notes]
tags: [agent, voice]
math: true
mermaid: true
---

文本 Agent 的一轮对话通常从一条完整的 user message 开始。模型生成回复或发起 tool call，应用将结果追加到对话历史。换成语音后，**输入何时算完整、输出有多少已经播给用户，都要由系统在运行时判断**。用户还可以在工具执行期间补充条件，改变一个已经发出去的请求。

设计 Voice Agent 时，可以把问题拆成三个相对独立的选择。

- **表示**。负责回答的模型看到的是转写文本，还是保留了语调、节奏和重叠关系的音频？
- **话轮**。由谁判断用户有没有说完、Agent 该不该接话，以及说到一半是否应该停下来？
- **执行**。哪些推理必须在开口前完成，哪些工作可以和对话并行？

前两个选择决定了语音交互的形式，第三个选择决定了如何复用已有的 Agent 和工具。模型内部如何表示双向语音流，另见 [Notes on Duplex Conversation](/posts/note-on-duplex-conv/)。这里主要讨论系统接口和运行时行为。

<style>
.table-wrapper > table.voice-matrix { width: 100%; table-layout: fixed; }
.table-wrapper > table.voice-matrix tr > :is(th, td) {
  white-space: normal; overflow-wrap: anywhere; vertical-align: top;
  padding: .55rem min(1.2vw, .65rem);
}
table.voice-matrix th:first-child { width: 22%; }
table.voice-matrix td code { white-space: normal; }
</style>

## 一、主流架构与快慢思考

区分语音前台的架构，可以先看**模型根据什么回答，以及在什么时刻能改变回答**。级联系统把转写文本交给 LLM。语音到语音模型（speech-to-speech，S2S）直接处理音频，其中一类按话轮生成回复，另一类在说话时仍然持续听取用户输入。这里讨论的原生 S2S 接口直接接收和生成语音，模型内部仍可能使用文本 token。[LiveKit 的架构对照][pipelines] · [实时模型的交互方式][realtime]

| 语音前台 | 用户在播报中说“嗯”或“等一下”时，谁做决定？ | 适合的需求 |
| --- | --- | --- |
| 流式级联（STT–LLM–TTS） | 外部控制器决定是否停播。文本 LLM 根据更新后的转写修改回答 | 复用现有文本 Agent，校验每一句话，独立替换识别或音色 |
| 轮次式端到端语音（turn-based S2S） | 话轮检测器和应用决定是否取消当前回复。模型拿到新一轮音频后再回答 | 利用语气和节奏，同时保留明确的回复边界和工具调用流程 |
| 原生全双工语音（full-duplex S2S） | 模型在发声期间持续接收用户语音，随时决定继续、停顿或让出话轮 | 处理频繁插话、附和、重叠发言和说到一半的改口 |
{: .voice-matrix }

三种架构都可以经由 WebRTC 或 WebSocket 边收边发音频，也都能实现打断。仅凭 Demo 里一句“等一下”能让 Agent 停下来，很难推断模型是否全双工。要看**新到的音频是触发外部停播、触发新一轮生成，还是直接参与模型接下来的发声决策**。以下三张图中的实线表示语音、文本等内容，虚线表示控制信号或异步事件。

### 架构一　流式级联

[LiveKit Python Starter][starter-src] 和 [Hugging Face 的本地语音助手][hf] 都把语音识别（ASR 或 STT）、文本 LLM 和语音合成（TTS）分开。LLM 依赖转写和对话历史，输入语调等信息需要另行传入。应用可以在合成前检查工具返回的金额、替换产品读音，或直接提供指定话术。

三个阶段可以重叠执行。ASR 在用户说话时持续修订部分转写，LLM 生成第一个可朗读的短句后，TTS 就可以开始合成，后续文字仍在生成。与此同时，控制器要决定什么时候接受这版输入，什么时候允许音频播放。

```mermaid
flowchart TD
    I["麦克风音频"] --> A["流式 ASR"]
    A -->|转写文本| L["LLM 与工具"]
    L -->|可播报的短句| S["流式 TTS"]
    S --> P["播放队列"]
    I -.-> V["VAD 与声学特征"]
    V -.-> C["话轮与打断判断"]
    A -.->|部分转写| C
    C -.->|确认或修订输入| L
    C -.->|继续或停止| P
    P -.->|已播放进度| H["会话历史"]
    H -.-> L
```

控制器需要分别处理三个问题。它们依赖的信号和误判的代价各不相同。

| 判断 | 需要回答的问题 | 典型错误 |
| --- | --- | --- |
| Voice Activity Detection（VAD） | 这段音频里有没有人声？ | 把回声或背景人声当成用户开口 |
| End-of-turn detection | 用户是否愿意把话轮交给 Agent？ | 在“把时间改到……周五”的停顿处抢答 |
| Interruption detection | Agent 播放时，用户是在附和（backchannel）还是要求接管话轮（barge-in）？ | 听到“嗯”就停，或听到“等一下”仍继续播 |
{: .voice-matrix }

VAD 能给出静音的起点。最简单的 endpointing 策略是在静音超过阈值后提交本轮输入。缩短阈值能减少句末等待，也会增加句中抢话。语义话轮模型可以结合未完成的句法、语调和上一句问题调整判断。反过来，Agent 正在说话时，系统可以先根据声学证据停播，再等 ASR 识别用户具体改了什么。[话轮检测][turn] · [自适应打断][interrupt]

打断后还要修正对话历史。假设 LLM 已经生成三个选项，TTS 合成了两个，客户端只播完第一个。用户这时说“再说一遍”，下一次推理应该知道哪些内容已经播出。LiveKit 在打断后会按播放进度截断助手的对话历史。工具返回的完整选项仍可保存在任务状态中。[LiveKit 的打断处理][turns]

### 架构二　轮次式端到端语音

[GPT-Realtime 2.1 和 Gemini Live 1][realtime] 都可以直接根据用户语音生成语音回答。即使两段音频转写成相同的文字，语调、重音和犹豫仍可能影响回答。应用仍可拿到转写用于字幕和检索。转写可能晚于语音到达，因此不能用字幕出现的时刻推断模型何时听到了某个词。

以 [OpenAI Realtime 的自动应答模式][oa-session] 为例，用户说话时音频持续进入会话。检测到话轮结束后，服务提交这一段输入并创建一条回复（`response`）。一条回复可以流式产生音频，也可以请求调用工具。应用将工具结果写回会话，再请求模型生成基于结果的回答。

```mermaid
flowchart TD
    U["用户音频"] --> B["输入缓冲区"]
    U -.-> D["话轮检测"]
    D -.->|说完后提交| B
    B -->|本轮音频| M["语音模型生成回复"]
    M -->|音频流| P["播放队列"]
    D -.->|打断时停播| P
    M -->|调用请求| T["工具或后台 Agent"]
    T -->|结果写回后再生成| M
```

省去独立 ASR 和 TTS 后，系统仍要等话轮检测器确认用户说完，才能触发自动回复。反过来，**服务端结束生成和客户端播完也是两个时刻。** 用户说“等一下”时，即使服务端已经取消当前回复，扬声器仍可能继续播放缓冲区里的声音。

- 直接使用 WebSocket 并开启自动打断时，客户端收到 `input_audio_buffer.speech_started` 就应停播、清空该条回复的待播音频，并记录这条音频实际播了多少毫秒。随后通过 `conversation.item.truncate` 的 `audio_end_ms` 告知服务端截断位置。
- 通过同一服务的 WebRTC 或 SIP 接入时，服务端维护输出缓冲区，能在打断时自动截去未播放的部分。[不同传输方式的打断处理][oa-session]

如果输入端需要理解语气，输出端又要求逐字校验，可以采用**半级联（half-cascade）**。例如，给第二部分的 [OpenAI Realtime 模型][lk-openai] 设置 `modalities=["text"]`，让模型直接听语音，只输出文本。应用对文本分段、审核，再交给[独立 TTS][realtime] 合成。

### 架构三　原生全双工语音

全双工模型在自己说话时也持续处理用户音频。一个具体实现是 [Moshi 的开源 Web Demo][moshi]。Moshi 在同一条时间轴上建模用户和助手两路音频。某个时刻可以只有用户说话、只有助手说话、双方同时说话，或双方都沉默。模型可以在用户描述问题时短暂附和，随后继续听，无需先把那段描述切成两个独立请求。

下图以 [GPT-Live 的系统设计][gpt-system] 为例。语音模型持续决定接下来输出什么。需要查库存时，它通过独立的异步通道发起任务，等待期间仍然听取补充条件。后台结果到达后，前台再结合当前对话决定何时说出结果。

```mermaid
flowchart TD
    U["持续输入的用户语音"] --> M["全双工语音模型"]
    M -->|持续生成| O["助手语音或静音"]
    O --> P["播放队列"]
    O -->|自身输出历史| M
    M -.->|委派任务| T["后台 Agent 与工具"]
    T -.->|异步返回结果| M
```

[StepAudio 3 Realtime][step] 的附和识别可以用两条重叠语音来测试。用户在播报中轻声说“嗯”，预期模型接着讲。用户说“等一下，改查华南仓”，预期模型停下来听完修正。应用如果在检测到任何人声时一律清空播放队列，就会丢掉这种区别。

**全双工需要持续、及时地收发音频。** 播放时关掉麦克风会丢失重叠语音。客户端积压太多音频，又会让用户在模型让出话轮之后继续听到旧回复。还要注意，这类模型的对话记录可能由系统事后根据音频和时间戳切分。只看交替排列的 user 和 assistant 消息，很难还原重叠时发生了什么。[GPT-Live 的媒体传输和消息切分][gpt-system] · [LiveKit 的双工会话行为][realtime]

### 语音前台与任务后台如何分工

这里的 frontend 和 backend 指职责，和浏览器、服务器的部署位置无关。**语音前台维护正在进行的交互，任务后台维护一个可能跨越多轮对话的目标。** 全双工解决听和说能否并行，异步委派（delegation）解决对话和任务能否并行。这两种能力可以独立选择。

例如，[OpenAI 的客服 Demo][oa-demo] 在 Chat-Supervisor 模式下，用轮次式的 `gpt-realtime-2.1` 收集信息，由 `gpt-6-luna` 调用工具、组织复杂回答。[GPT-Live 的委派示例][delegation] 也使用这个后台模型，前台则是全双工的 `gpt-live-1.2`。[Gemini Live Duplex 1][lk-gemini] 还支持直接调用函数，简单查询无需再接一个独立的文本 Agent。

把“快慢思考”落实到系统设计上，首先要区分推理预算和调度。给同一个模型调低 reasoning effort，可以减少它在开口前花在推理上的时间。要让用户在后台推理期间继续交流，还要安排哪些计算能提前、哪些能并行。常见做法如下。

| 做法 | 可以先做什么 | 哪一步仍然要等 |
| --- | --- | --- |
| 投机生成（preemptive generation） | 在话轮确认前，根据已有转写提前启动 LLM | 确认用户说完且上下文仍然有效，才提交回复。猜错时丢弃并重算 |
| 单模型交错推理 | 先说已经确定的内容，播放时继续判断下一步 | 依赖推理或工具的结论仍要等证据返回 |
| 前后台异步委派 | 前台继续听说和澄清，后台运行独立的 Agent loop | 依赖外部状态的答案要等后台返回，并检查结果是否仍适用 |
{: .voice-matrix }

[LiveKit][preempt] 的默认预生成只提前运行 LLM，也可以显式开启提前合成。[Retell Tell-1][tell] 在输出首句后继续推理。[GPT-Live][delegation] 和 [Qwen Audio Agent][qarch] 则把任务交给独立后台。三种方法可以组合。投机生成期间适合准备候选回复，有外部副作用的写操作需要等输入和授权都确认后再提交。

**路由时要判断回答依赖什么。** 能从已确认的对话状态直接读出的信息，由前台回答。参数不全时先追问。如果需要多步检索、复杂计算或有权限约束的操作，则委派后台。即使只有几十个 token 的查询也可能要等远程服务数秒，所以模型大小并不能单独决定任务走哪条路径。

委派的粒度也有区别。一次 function call 通常指定函数名和参数，例如 `lookup_stock(sku, region)`。一次 delegation 可以把“按库存和到货时间筛选可行方案”交给后台，允许它自己规划、调用多个工具，或返回一个需要用户补充的问题。前台应知道什么时候委派、还缺什么信息、哪些事实可以直接说。检索策略、工具参数校验和写操作权限由后台及应用管理。

### 打断、改口和取消任务是三种事件

下面是一个只读库存查询的时序。用 `v1` 和 `v2` 标识同一任务的两版查询条件，展示应用如何处理乱序返回。版本号是这里的实现选择。

```mermaid
sequenceDiagram
    participant U as 用户
    participant F as 语音前台
    participant R as 任务管理器
    participant B as 后台与工具
    U->>F: 查华东仓的库存
    F->>R: 查询华东仓
    R->>B: v1 华东仓
    F-->>U: 正在查询
    U->>F: 改查华南仓
    F->>R: 更新查询条件
    R->>B: v2 华南仓
    B-->>R: v2 返回 8 件
    R-->>F: 华南仓 8 件
    B-->>R: v1 返回 12 件
    Note over R: v1 已过期，保留记录
    F-->>U: 华南仓有 8 件
```

- **打断**改变播放状态。停播、清理待播音频、更新已播位置，后台查询可以继续。
- **改口**改变任务输入。应用按任务 ID 和当前版本核对返回值，避免把华东仓的结果播成华南仓的库存。
- **取消**改变任务生命周期。对已提交的写操作，要查询实际执行状态。停止生成、撤销请求和回滚已完成的操作是三个不同动作。

因此，应用至少要分别记录**已播放的对话历史、当前任务参数、工具实际执行结果**。如果只保留一份按返回时间排列的聊天记录，晚到的旧结果很容易成为下一轮推理中最近的一条“事实”。[Qwen Live 适配器的任务语义][qlive-adapter] · [GPT-Live 的委派与状态管理][delegation]

## 二、模型选择与配置

### 先确定要替换的模块

下面选取截至 2026 年 12 月能在产品说明、公开代码或可运行示例中核对到的配置。产品案例说明某个型号在业务中承担过什么职责。开源模板的默认值适合做复现实验，不能据此推断市场占有率。

| 位置 | 可核对的模型或组合 | 选择依据 |
| --- | --- | --- |
| 流式识别与合成 | [LiveKit Starter][starter-src] 用 AssemblyAI STT 3.7 Realtime Agent 和 Fish Audio S3 Pro。[Hugging Face][hf] 用 Parakeet TDT 和 Qwen3-TTS | 识别先看专名、数字、部分转写的稳定性。合成先看首个可播放片段的延迟和断句质量 |
| 话轮与打断 | [Silero VAD][vad]、[Pipecat Smart Turn][smart]、[LiveKit TurnDetector][turn]、[Adaptive Interruption][interrupt] | VAD 找人声区间，中间两项判断何时接话，最后一项判断何时停说 |
| 逐轮对话 LLM | [火山 RTC][volc] 示例用 `doubao-seed-2-0-lite-260428`，LiveKit 用 Gemma 4 31B，Hugging Face 本地示例用 Qwen3.5-4B | 优先比较首个可播短句、工具调用参数准确率、口语回复长度。需要校验完整文本时保留独立 TTS |
| 电话业务的 LLM | [Retell][retell] 用 GPT-6.1 Sol 和 GPT-5.5 生成回答、请求工具。Retell 和 Vapi 还分别提供 [Tell-1][tell] 和 [Sapien][sapien] | 用相同的业务规则和工具定义比较参数正确率。跨平台的延迟还包含各自的调度开销 |
| 轮次式语音前台 | [OpenAI 客服示例][oa-demo] 用 `gpt-realtime-2.1`，[Qwen Audio Agent][qagent] 默认用 `qwen-audio-3.1-realtime-plus` | 希望直接利用输入语气，并保留显式的话轮控制。千问的 [smart_turn_v2][qrt] 可以过滤简短附和 |
| 中文全双工前台 | [豆包 App 的 Seeduplex][seed] 有[独立 Web Demo][seed-api]。[StepAudio 3][step] 用 `stepaudio-3-realtime`。[MOSS-Live][moss] 用 `moss-live-1.1` | 用相同的停顿、附和、抢话和执行中改口样本对比。核对接入层是否开放异步工具和播放回执 |
| 全双工与后台推理 | [GPT-Live 示例][delegation] 组合 `gpt-live-1.2` 与 `gpt-6-luna`。[百炼示例][qlive] 组合 Qwen-Audio-Live 与 `qwen4-max` | 前台看话轮和委派时机，后台看规划、查询与执行。另有 [Gemini Live Duplex 1][gemini] 可用于英语视听交互 |
| 本地全双工 | [MiniCPM-o 5.5][cpm]、[AmphionLive 1.0][amphion]、[LLaDA3.0-Live][llada]、[PersonaPlex 7B][persona] | 分别可考察视听工具调用、不同尺寸和 Mac 部署、中英改口与委派、英文角色对话。LLaDA 的基础 Web Demo 只预览委派请求 |
{: .voice-matrix }

有两个命名细节容易影响复现。

- **Parakeet TDT** 中的 TDT 指 [Token-and-Duration Transducer][tdt]，是一种 ASR 架构。它同时预测文本 token 和解码时向前推进的帧数。话轮是否结束由另一套逻辑判断。[Parakeet TDT 0.6B v3][parakeet] 支持 25 种欧洲语言，做中文实验时可以换成项目支持的 Paraformer 中文模型。
- **Max** 是千问不同代际的旗舰档。百炼的 [`qwen-max`][qmax] 对应 Qwen2.5 系列。下文使用的 [`qwen4-max`][q4] 是稀疏 MoE，主干约 2.4 万亿参数，每个 token 激活约 710 亿。它负责委派后的推理。前台何时开口，取决于语音模型和交互策略。

### 配置一　用 LiveKit 建立级联基线

如果已有文本 Agent，可以先保留提示词和工具，固定识别与音色，只改话轮策略。这样容易定位抢话、长停顿和工具参数错误分别来自哪一层。

[LiveKit Python Starter][starter] 使用 LiveKit Cloud 的推理服务。本地需要 `uv`、LiveKit CLI、Cloud 项目和麦克风权限。以下命令在本地启动 Agent 进程，模型仍在云端运行。下面三组配置共用这个项目，每次启用一组。示例的 Python 依赖版本为 `livekit-agents==1.9.7` 和 `openai==3.76.1`。

```bash
lk cloud auth
lk agent init voice-baseline --template agent-starter-python
cd voice-baseline
uv sync
lk agent console
```

在 [`src/agent.py`][starter-src] 中，`Assistant` 的构造函数选择 `llm=inference.LLM(model="google/gemma-4-31b-it")`，`AgentSession` 负责语音和话轮。下面摘出后者的关键参数，给识别器指定中文。保留模板中的会话启动逻辑，并保存本地生成的 `uv.lock` 以便复现。多模态 TurnDetector 需要 Python SDK 1.8.12 或更高版本。

```python
from livekit.agents import AgentSession, TurnHandlingOptions, inference

session = AgentSession(
    stt=inference.STT(
        model="assemblyai/assemblyai-stt-3-7-realtime-agent",
        language="zh",
    ),
    tts=inference.TTS(
        model="fishaudio/s3-pro",
        voice="fa4c9eb3dccc4806b382b40d61c6b10a",
    ),
    turn_handling=TurnHandlingOptions(
        turn_detection=inference.TurnDetector(version="v1"),
        preemptive_generation={"enabled": True},
    ),
)
```

上面的音色 ID 沿用模板。做普通话实验时，在 [Fish Audio 音色库][fish] 试听后固定音色，同时检查开场白和 `instructions` 的语言。[识别器][assembly] 的 `language="zh"` 只约束输入。若用户的“嗯”经常导致停播，可以在 `TurnHandlingOptions` 中增加 `interruption={"mode": "adaptive"}`，并检查 VAD 和 Cloud 凭据。若问题是用户话没说完就被抢答，应先检查端点判断。[打断配置条件][interrupt]

### 配置二　用 GPT-Realtime 做轮次式语音对话

在同一个 Starter 中，可以保留 `Assistant` 的指令、业务工具和 `session.start(...)`。要把模型统一放在 `AgentSession` 里配置，先删除 `Assistant` 构造函数里的文本 `llm` 参数，再用下面这段替换整个 `AgentSession(...)`，一并移除级联的 STT、转写提示、TTS 和外部话轮检测。[LiveKit 的 OpenAI Realtime 配置][lk-openai]

```python
from livekit.agents import AgentSession, inference
from openai.types.realtime.realtime_audio_input_turn_detection import SemanticVad

session = AgentSession(
    llm=inference.RealtimeModel(
        model="openai/gpt-realtime-2.1",
        voice="marin",
        turn_detection=SemanticVad(
            type="semantic_vad",
            eagerness="medium",
            create_response=True,
            interrupt_response=True,
        ),
    ),
)
```

这里把两项决策交给了服务端。`create_response` 控制识别到话轮结束后是否自动应答，`interrupt_response` 控制用户开口后是否自动取消正在生成的回复。可以先保持两者开启，把 `eagerness` 从 `medium` 改成 `low`，对比句中停顿时的抢答率和句末的等待时间。使用 LiveKit 时由框架对接底层事件，前面提到的 WebSocket 截断逻辑留给自行实现客户端的场景。

### 配置三　用原生全双工模型接管话轮

沿用配置二的项目，把 `AgentSession` 换成下面的 [Gemini Live Duplex 1][lk-gemini] 配置，并调整开场白。这个版本仅支持美式英语，适合用英文语料测试重叠语音。中文实验可以用下文的千问配置。

```python
from livekit.agents import AgentSession, inference

session = AgentSession(
    llm=inference.GeminiLiveDuplexModel(
        model="google/gemini-live-duplex-1",
        voice="Kore",
    ),
)
```

这里由模型自行判断何时发声。由于这个接口不支持主动触发一轮生成，需要移除模板启动时的 `await session.generate_reply(...)`。需要问候语时，在创建会话前写入 `Assistant` 的 `instructions`。通过 LiveKit Inference 使用该模型时，可以注册函数工具，暂不支持直接使用 Google Search 等厂商内置工具。[接口限制][lk-gemini]

这三组配置有助于观察控制逻辑的差异。更换了模型、音色和服务端部署后，实测的延迟差异只能归因于整套配置。要测话轮策略的收益，可以在配置一或配置二内部固定模型，只改一个检测参数。

### 中文全双工前台如何接入已有 Agent

[Qwen Audio Agent][qagent] 是开源运行框架。它把实时语音前台、负责调度的 Gateway 和可替换的后台 Agent 连接起来。默认前台使用 Realtime Plus。要测原生双工和异步委派，可以按 [Live 适配器的配置][qlive-adapter] 切换到 Qwen Audio Live。

安装框架后运行 `qwenaudio config`，找到当前的 `config.env`。项目要求 Node.js 22.22.2+ 或 24.15.0+ 和 npm 10+。

```bash
npm install -g qwen-audio-agent
qwenaudio config
```

以下配置使用北京地域的百炼业务空间。填入已开通 Live 的空间 ID 和对应密钥，清空之前 Realtime 模型的音色。示例后台是已安装并登录的 Qoder，后台凭据独立配置。

```dotenv
QWEN_AUDIO_REALTIME_PROVIDER=dashscope
QWEN_AUDIO_REALTIME_API_KEY=your-dashscope-key
QWEN_AUDIO_REALTIME_MODEL=qwen-audio-3.1-live
QWEN_AUDIO_REALTIME_URL=wss://<WorkspaceId>.cn-beijing.maas.aliyuncs.com/api-ws/v1/live?model=qwen-audio-3.1-live
QWEN_AUDIO_REALTIME_VOICE=
AGENT_PROTOCOL=qoder
QWEN_AUDIO_AGENT_BACKEND_PERMISSION_MODE=native
```

在两个终端分别运行 `qwenaudio` 和 `qwenaudio webui`。只测语音可以先用 `AGENT_PROTOCOL=none`，修改配置后重启 Gateway。此时没有后台执行器。启用后台后，检查任务卡中是否有委派、进度和结果。需要权限的操作通过界面确认，口头附和不会自动授权。

这里的 `qwen-audio-3.1-live` 是连接服务名。适配器内部设置 `session.model=qwen-audio-4.0-realtime-preview` 和 `turn_detection.type=duplex`。它使用 **Client 模式**，由 Gateway 组织后台执行并回传结果。已有业务 Agent 可以通过框架的[后台适配层][qarch]接入。

### 用百炼托管后台推理

如果只想比较前台和后台模型的搭配，可以绕过上述开源框架，直接使用百炼的 **Responses 模式**。两种接法共用 Live 服务地址。区别在于这里由百炼调用后台模型，业务空间需具备该模型的调用权限。

以核价为例。前台负责补齐单价、币种和数量，后台负责计算。下面是 [WebSocket 完整示例][qlive]中的会话配置写法，可替换示例的 `session.update` 事件。连接时由服务端发送 `Authorization: Bearer <API Key>`，每个事件使用新的 `event_id`。

```json
{
  "type": "session.update",
  "event_id": "evt_quote_001",
  "session": {
    "model": "qwen-audio-4.0-realtime-preview",
    "modalities": ["text", "audio"],
    "turn_detection": {"type": "duplex"},
    "instructions": "先问清单价、币种和数量。条件齐全后委派核价。等后台返回后再报总价。",
    "delegation": {
      "type": "responses",
      "responses": {
        "model": "qwen4-max",
        "instructions": "用最新确认的数量乘以单价。返回数量、总价和币种。缺失条件时指出缺项。"
      }
    }
  }
}
```

纯 WebSocket 模式下，收到 `session.updated` 后，按实时节奏用 `session.input_audio.append` 上行 16 kHz 单声道 PCM16。20 ms 对应 320 个采样点，即 Base64 编码前的 640 字节。下行 `session.output_audio.delta` 按 24 kHz 单声道 PCM16 解码播放。**播放时保持上行**，否则模型收不到重叠语音。用耳机或回声消除避免扬声器的声音重新进入麦克风。[客户端事件][qevents] · [音频收发与任务委派][qlive]

这个例子便于检查委派链路。实际交易应由确定性的计价服务给出金额。若需要在播报前自行校验返回值、处理过期任务，优先考虑 Client 模式。

### 如何比较语音交互和任务完成质量

单看 LLM 的 time to first token（TTFT）无法解释用户等待了多久。对标注为“用户已说完”的请求，可以在同一客户端时钟上记录三个时刻。$$t_e$$ 是人工标注的用户语音结束时间，$$t_a$$ 是回复开始播放的时间，$$t_r$$ 是首段包含有效结果的语音开始播放的时间。

$$
L_{\mathrm{first}} = t_a - t_e, \qquad L_{\mathrm{result}} = t_r - t_e.
$$

例如，用户说完后 300 ms 听到“我查一下”，到 2.1 s 才听到“华南仓有 8 件”。这次调用的首音延迟是 300 ms，有效结果延迟是 2.1 s。只把前一句提前到 150 ms，库存查询的等待时间没有变化。

对全双工系统，用户说话期间的附和要单独标记，避免误计为正式回复。对于没有给出有效结果的请求，另报失败率。比较延迟时同时给出中位数和 P95。

一组最小对照实验可以固定音频、任务和工具返回值，只改变一个因素。

| 对照条件 | 记录什么 | 能定位什么问题 |
| --- | --- | --- |
| 句中停顿与句末静音等长 | 未说完时的抢答率，完整请求的首音延迟 | 降低等待是否靠提前抢话换来 |
| 在同一播放位置插入“嗯”和“等一下” | 附和误停率、真实打断漏检率、从打断开始到实际静音的时间 | 识别意图与清空播放队列的效果 |
| 固定任务，将工具延迟从 200 ms 改为 2 s | 首音和有效结果延迟、等待期间能否接受补充条件 | 前台是否被后台阻塞 |
| 在查询中改口，并让旧结果最后返回 | 最终参数正确率、过期结果播报率、重复执行次数 | 委派、版本管理和任务状态是否一致 |
{: .voice-matrix }

回放时保留原始静音和重叠时序。打断样本最好相对于**实际播放进度**触发，例如在助手开始报第一个选项后 300 ms 插入用户音频。相对于会话开始时间固定插入，同一句话在快系统中可能是打断，在慢系统中却成了用户自己的补充说明。

[pipelines]: https://docs.livekit.io/agents/models/pipelines/
[gpt-system]: https://openai.com/index/continuous-voice-interaction-with-gpt-live/
[realtime]: https://docs.livekit.io/agents/models/realtime/
[oa-session]: https://developers.openai.com/api/docs/guides/realtime-conversations
[moshi]: https://github.com/kyutai-labs/moshi
[lk-openai]: https://docs.livekit.io/agents/models/realtime/openai/
[lk-gemini]: https://docs.livekit.io/agents/models/realtime/gemini/
[turn]: https://docs.livekit.io/agents/logic/turns/turn-detector/
[interrupt]: https://docs.livekit.io/agents/logic/turns/adaptive-interruption-handling/
[turns]: https://docs.livekit.io/agents/logic/turns/
[preempt]: https://docs.livekit.io/agents/multimodality/audio/
[tell]: https://www.retellai.com/changelog/tell-1
[delegation]: https://developers.openai.com/api/docs/guides/live-delegation
[qarch]: https://github.com/QwenAudio/qwen-audio-agent/blob/main/docs/architecture/overview.zh.md
[qlive-adapter]: https://github.com/QwenAudio/qwen-audio-agent/blob/main/docs/voice-frontends/qwen-audio-live.md
[starter-src]: https://github.com/livekit-examples/agent-starter-python/blob/main/src/agent.py
[hf]: https://github.com/huggingface/speech-to-speech
[vad]: https://github.com/snakers4/silero-vad
[smart]: https://github.com/pipecat-ai/smart-turn
[volc]: https://docs.volcengine.com/docs/real-time-communication/integrate-software-application?lang=zh
[retell]: https://openai.com/index/retell-ai/
[sapien]: https://vapi.ai/blog/introducing-vapi-sapien
[oa-demo]: https://github.com/openai/openai-realtime-agents
[qagent]: https://github.com/QwenAudio/qwen-audio-agent/blob/main/README_ZH.md
[qrt]: https://help.aliyun.com/zh/model-studio/qwen-audio-realtime-user-guides
[seed]: https://seed.bytedance.com/zh/blog/introducing-seed-full-duplex-speech-llm-attentive-listening-robust-interference-suppression-enabling-more-natural-interaction
[seed-api]: https://docs.volcengine.com/docs/doubao-voice/end-to-end-real-time-voice-full-duplex-version?lang=zh
[step]: https://platform.stepfun.com/docs/zh/guides/models/stepaudio-3-realtime
[moss]: https://platform.moss.cn/docs/scenarios/moss-live/
[qlive]: https://help.aliyun.com/zh/model-studio/qwen-audio-live
[gemini]: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/
[cpm]: https://github.com/OpenBMB/MiniCPM-o
[amphion]: https://github.com/AmphionTeam/AmphionLive/blob/main/README.zh-CN.md
[llada]: https://github.com/inclusionAI/LLaDA3.0-Live
[persona]: https://github.com/NVIDIA/personaplex
[tdt]: https://developer.nvidia.com/blog/turbocharge-asr-accuracy-and-speed-with-nvidia-nemo-parakeet-tdt/
[parakeet]: https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3
[qmax]: https://help.aliyun.com/zh/model-studio/qwen-max
[q4]: https://www.alibabagroup.com/zh-CN/document-2060139246777270272
[starter]: https://github.com/livekit-examples/agent-starter-python
[fish]: https://docs.livekit.io/agents/models/tts/fishaudio/
[assembly]: https://docs.livekit.io/agents/models/stt/assemblyai/
[qevents]: https://help.aliyun.com/zh/model-studio/qwen-audio-live-client-events
