---
layout: post
title: "Works on Video Understanding"
date: 2026-11-27
categories: [LLM]
tags: [LLM, multimodal, vlm]
math: true
---

## Overview

本笔记关注 long-video QA 的 **agentic** 路线（2024-11 至 2026-11），以 [Qwen-MM-Plugins](https://github.com/QwenLM/Qwen-MM-Plugins) 的 `video-memory` / `omni-memory` 为切入点。只收录已被顶会接收、不以训练为核心的 agentic 工作；例外是插件本身和作为参照的 Sprout（preprint）。

每条 entry 都相对下面两个参照点描述：`Memory` 说明记忆如何构建（或不建），`Loop` 说明与 naive loop 的区别。

```text
Naive agentic loop
  context ← question (+ a few uniform frames)
  repeat:  model picks a time window → frames at a fixed fps are appended to context
  until:   model answers
  (single model · no memory beyond the context · frames pile up)

Generic memory building
  split video into units → perceive each unit (caption / ASR / entities / speakers / embedding)
  → organize (flat | hierarchy | graph) → index for search
```

**Lineage.** 箭头表示“在前者基础上改动”：

```text
Seek on raw frames    VideoAgent'24 ─► VCA ─► VideoSeek
Search a caption DB   DrVideo'24 ─► DVD ─┬► VideoARM (no DB; caption on demand)
                                         └► HAVEN (hierarchy + speaker-linked entities)
Structured memory     EgoRAG ─► WorldMM (multi-scale KGs) ─► EGAgent (entity graph) ─► MERIT (back to flat)
                      video-memory (event hierarchy + per-event subgraphs)
Query-time memory     VideoTree'24 ─► VideoLucy ─► Sprout (memory persists across questions)
AV / identity memory  EgoLife ─► M3-Agent (face / voice IDs) ─► HAVEN (diarized speakers);  omni-memory
```

| Work | Venue | Similar to | Memory | Loop vs. naive | Cites* |
|---|---|---|---|---|---|
| Qwen-MM-Plugins video-memory | 2026 OSS | EgoRAG, DVD | offline event hierarchy + subgraphs | host agent navigates levels, then re-reads frames | – |
| Qwen-MM-Plugins omni-memory | 2026 OSS | M3-Agent, EgoLife | sequential Omni pass: speaker-attributed AV records + facts | one fused plan-and-search; replay only for lost detail | – |
| VCA | ICCV'25 | VideoAgent, VideoTree | none | tree search with backtracking; bounded frame buffer | 97 |
| Deep Video Discovery | NeurIPS'25 | VideoAgent, DrVideo | dense 5 s captions + subject registry | browse / search / inspect at three granularities | 138 |
| VideoARM | CVPR'26 | DVD | runtime memory only | thumbnail-grid localization; caption on demand; context flush | 41 |
| VideoSeek | CVPR'26 | VCA, DVD | none | overview / skim / focus guided by plot logic | 29 |
| M3-Agent | ICLR'26 | EgoLife, VideoAgent (Fan) | streaming entity graph keyed by face / voice IDs | trained multi-round memory search | 167 |
| VideoLucy | NeurIPS'25 | VideoTree, DrVideo | coarse captions; finer ones made at query time | backtracking with question-specific captioning | 46 |
| WorldMM | CVPR'26 | EgoRAG | episodic KGs at 4 scales + semantic KG + visual index | agent picks memory type and timescale | 90 |
| EGAgent | ACL'26 | WorldMM | SQL entity graph + raw transcripts + frame embeddings | planner over visual / transcript / graph search | 36 |
| HAVEN | CVPR'26 | DVD, EgoRAG | summary / scene / segment / entity, speaker-linked | level-specific search tools | 10 |
| MERIT | ECCV'26 | WorldMM | flat episodes with multiple keys | key match + temporal expansion at answer time | 5 |
| Sprout | preprint | VideoLucy, VideoSeek | temporal tree built while answering | watch only as needed; revisit; release frames | 2 |

\*OpenAlex `cited_by_count`, 2026-11-28. Venue 只来自 README / arXiv comment 的在 entry 中标注。

## Current Progress and Insights

### 按场景选择设计

| 场景 | 推荐设计 | 代表工作 |
|---|---|---|
| 短视频（≲10–30 min）、单个问题 | 不建记忆，整段直接读（或一次性送入 Omni 模型）；agent 的开销不值得 | omni-memory `watch_and_answer` |
| 小时级视频、少量问题 | 不预建记忆，稀疏搜索：overview → skim → focus，按需调 fps / 分辨率 | VideoSeek、VCA、VideoARM |
| 小时级视频、多个问题或反复使用 | 预建可导航的记忆（层级 + 时间戳 + 转写）并回看原视频；或回答时增量构建、跨问题保留 | video-memory、DVD、HAVEN；Sprout |
| 天 / 周级录像（egocentric、监控、生活记录） | 必须 offline 建记忆：多尺度时间层级 + 实体 / 身份层 + 原始转写，检索时按时间范围过滤 | WorldMM、EGAgent、MERIT、M3-Agent |
| 以人和对话为中心（会议、vlog、影视） | 音频优先：逐句转写 + 说话人身份；人物用 face / voice / diarization 锚定 | omni-memory、HAVEN、M3-Agent |
| 在线流式（机器人、个人助手） | 增量写入的实体记忆；身份随时间合并，冲突可修正 | M3-Agent |
| 计数 / “列出所有”类问题 | 构建时写下精确次数；检索时枚举所有匹配而非只取 top-k；边界情况回看核验 | video-memory `enumerate_events` |

### 被广泛采用的设计

#### 1. 先全局、再局部，并允许回头。

几乎所有系统都先获得全局轮廓（overview、global browse、scene summary、thumbnail grid），再缩小到片段，最后用高 fps 看细节；在各系统的消融中，去掉全局 overview 的损失最大。但严格自顶向下会漏掉粗粒度看不到的短事件，所以要允许回溯到旧的粗节点，或对各段并行扫描。**避免：一开始就逐帧细看，或只做单向的层级 zoom。**  
Sources: [VideoSeek](https://arxiv.org/abs/2603.20185), [DVD](https://arxiv.org/abs/2505.18079), [VideoARM](https://arxiv.org/abs/2512.12360), [VCA](https://arxiv.org/abs/2412.10471), [Temporal CoT](https://arxiv.org/abs/2507.02001).

#### 2. 记忆单元：约 30 s 的片段 + 绝对时间戳，保存原始证据，而不只是摘要。

主流选择约 30 s 的固定片段（EgoRAG、M3-Agent、HAVEN、MERIT、omni-memory），或按场景切分（video-memory）。每个单元保存 caption、逐句转写、屏幕文字、实体，以及可回看的时间区间。摘要层可以有，但不能替代细粒度记录：摘要是在不知道问题时写的，总会丢掉之后被问到的细节。**避免：只存一段整体摘要，或丢弃时间戳。**  
Sources: [HAVEN](https://arxiv.org/abs/2601.13719), [MERIT](https://arxiv.org/abs/2608.07663), [M3-Agent](https://openreview.net/forum?id=PMz29A7Muq), [EgoLife](https://arxiv.org/abs/2503.03803).

#### 3. 结构只做“导航骨架”，关系组合留到回答时。

一层薄的层级（summary → scene → segment）加一个实体层通常就够用：前者让 agent 能先看全局、再逐层缩小，后者让人物可以跨片段追踪。图的关系边主要服务人物关系类问题。不要在问题未知时投入大量推理去预建高层关系；这正是 MERIT 的 intelligence allocation 论点，平铺的多键片段配合回答时的邻近扩展，就能胜过多尺度图记忆。**避免：花大量构建成本做 query-agnostic 的知识图谱。**  
Sources: [MERIT](https://arxiv.org/abs/2608.07663), [HAVEN](https://arxiv.org/abs/2601.13719), [EGAgent](https://arxiv.org/abs/2601.18157), [MemDreamer](https://arxiv.org/abs/2606.07512).

#### 4. 索引用“多键 + 混合检索”；检索 backend 不是重点。

给每个单元配多个检索键（事件、物体、对话、摘要），召回优于单一 embedding；dense 与 BM25 / 字面匹配混合即可，换 backend 几乎没有影响。查询写成描述性陈述而不是问句（“有人递过来一把伞”，而非“谁带了伞？”），并从多个角度各发一条短查询；对选择题，抽取各选项的共同信息作查询。**避免：反复改写同一条查询；应换一个角度或换一种索引（对话、屏幕文字、时间）。**  
Sources: [MERIT](https://arxiv.org/abs/2608.07663), [Sprout](https://arxiv.org/abs/2609.35497), [Qwen-MM-Plugins](https://github.com/QwenLM/Qwen-MM-Plugins).

#### 5. 永远保留“回看原视频”的工具，且 fps / 分辨率可调。

记忆只负责定位。计数、小物体、表情、短暂动作等细节，都要回到帧上核验。强系统都有这一步：DVD 的 Frame Inspect、VideoSeek 的 focus、Sprout 的 revisit、video-memory 的窄窗口 `read_video`、omni-memory 的 replay。可调 fps / 分辨率的原因是：定位只需低 fps，核验才需要高 fps。**避免：只凭 caption 回答细节问题。**  
Sources: [DVD](https://arxiv.org/abs/2505.18079), [VideoSeek](https://arxiv.org/abs/2603.20185), [Sprout](https://arxiv.org/abs/2609.35497), [Active Video Perception](https://arxiv.org/abs/2512.05774).

#### 6. Context 中只留文字证据：看完即写，写完即删帧。

每次观察都写成带时间戳的文字，帧随即从 context 中释放；否则 context 随轮数线性膨胀，信息却不增加，Sprout 的对照实验也显示释放帧不影响准确率。实现方式包括写入记忆后删帧（Sprout）、有界帧缓冲（VCA）、每次工具调用后清空工具上下文（VideoARM）。**避免：把所有检索到的帧一直累积在对话里。**  
Sources: [Sprout](https://arxiv.org/abs/2609.35497), [VCA](https://arxiv.org/abs/2412.10471), [VideoARM](https://arxiv.org/abs/2512.12360).

#### 7. 身份是一等公民：用原始信号锚定，持久 ID 由程序分配，名字延后绑定。

“穿蓝衣服的男人”这类文本描述会漂移，换衣服或同衣着的不同人都会出错。应该用 face / voice embedding、diarization，或 Omni 模型的说话人归属来合并人物。持久 ID 由程序维护，而不是让模型每次自由命名。名字只在出现自我介绍、被称呼等证据后才绑定，并允许之后修正。**避免：让 caption 模型在每个片段里各自描述人物。**  
Sources: [M3-Agent](https://openreview.net/forum?id=PMz29A7Muq), [HAVEN](https://arxiv.org/abs/2601.13719), [EgoLife](https://arxiv.org/abs/2503.03803).

#### 8. 音频默认纳入，至少是带说话人的转写。

对话、人物关系、习惯类问题主要靠“谁在何时说了什么”。只加转写就有显著提升，再加说话人标签又进一步提升。若问题涉及“怎么说的”或“什么声音”，再保留情绪、语气和声音事件。注意：不少 egocentric 评测提供人工 diarization，相当于 oracle，会高估自动系统。**避免：只看画面，或把转写当作无说话人的字幕。**  
Sources: [HAVEN](https://arxiv.org/abs/2601.13719), [EGAgent](https://arxiv.org/abs/2601.18157), [VideoSeek](https://arxiv.org/abs/2603.20185).

#### 9. 用推理模型做 controller，并分离“去哪找”和“看清楚”。

非推理模型会过度自信，一两步就作答，几乎不用工具；推理模型才会持续找证据、换工具、交叉核验。把决定去哪找的 planner 与负责看清的 observer 分开，两者都要够强，而 observer 往往更关键。**避免：用弱 controller 驱动复杂工具集，或只把预算花在 planner 上。**  
Sources: [VideoSeek](https://arxiv.org/abs/2603.20185), [DVD](https://arxiv.org/abs/2505.18079), [VideoARM](https://arxiv.org/abs/2512.12360), [Active Video Perception](https://arxiv.org/abs/2512.05774).

#### 10. 控制轮数，并显式判断何时停止。

通常 3–5 轮就饱和。用反思步骤或置信度判断证据是否足够；步数预算应随视频长度变化，在短视频上多走几步反而有害。**避免：固定的大轮数上限，或没有停止条件。**  
Sources: [Active Video Perception](https://arxiv.org/abs/2512.05774), [VideoARM](https://arxiv.org/abs/2512.12360), [VideoLucy](https://arxiv.org/abs/2510.12422).

#### 11. 记忆要能增长并跨问题复用，但不要把答案写成事实。

回答时得到的新观察要写回记忆（Sprout 的子节点），后续问题可以直接复用。问答历史应单独存放，避免把可能出错的答案混入视频事实；同一视频的问题共享线索时，这些历史也有帮助。**避免：记忆只读，每个问题都从零开始找。**  
Sources: [Sprout](https://arxiv.org/abs/2609.35497).

#### 12. 先路由：判断是否值得建记忆。

依据视频时长和预期问题数决定：短视频、单个问题就直接看；长视频或多个问题才建记忆。模型越能直接读长视频，这条阈值越往长视频推。**避免：对所有视频统一走同一条重量级流水线。**  
Sources: [Qwen-MM-Plugins](https://github.com/QwenLM/Qwen-MM-Plugins), [Sprout](https://arxiv.org/abs/2609.35497).

### 一个可快速上手的默认方案

1. **切分与感知：** 按约 30 s（或场景）切分；每段用 VLM / Omni 写 caption、逐句带说话人的转写、屏幕文字和实体，并保存绝对时间戳。
2. **组织：** 在其上加一层薄层级（段 → 场景 → 全片摘要）；人物用 face / voice / diarization 合并为持久 ID。
3. **索引：** 每段配多个检索键，dense + BM25 混合检索。
4. **回答 loop（推理模型）：**
   1. 读全片摘要。
   2. 用多角度的描述性查询定位 1–3 个片段。
   3. 在窄窗口内按需调 fps 回看原视频。
   4. 把新观察写回记忆，证据足够即停。
5. **捷径：** 短视频或单个问题跳过第 1–3 步，直接整段读。

### 仍有争议的选择

- **何时建记忆：** offline 预建，还是回答时按需构建。
- **结构轻重：** 预建图结构，还是平铺多键记忆。
- **前期 caption 多细：** 构建阶段投入多少。
- **强模型下的价值：** 当模型能直接读完小时级视频时，agent 还能带来多少收益（更可能体现在成本和天 / 周级视频上）。

## The Studied System: Qwen-MM-Plugins

**Qwen-MM-Plugins: video-memory**. Qwen Team; Alibaba. 2026 open-source release  
Similar to: hierarchical / graph memories such as EgoRAG and VideoRAG, plus DVD's search-then-inspect agent. MemDreamer (2026 preprint) later uses the same Root → Super → Macro → subgraph layout.  
Memory: offline and query-agnostic.
- **Scenes.** Frame-difference scene cuts produce 30 s–5 min scenes; `qwen3-asr-flash` transcribes the audio in parallel.
- **Subgraphs.** A VL model turns each scene (clip + transcript) into a subgraph: timestamped micro-events (with exact counts for repeated actions), entities with visual cues, verbatim on-screen text, and typed edges (causal, spatial, identity, …).
- **Hierarchy.** A text-only pass groups scenes into 10–20 story arcs and writes a root summary.
- **Index.** Event / entity / OCR / ASR nodes are indexed with embeddings + BM25.

Loop: The host agent (whatever model the harness runs) navigates top-down (summary → arcs → scenes → subgraph) or searches by evidence type (events / entities, on-screen text, speech, time range, plus exhaustive enumeration for counting). The skill then forces a final `read_video` on the narrowed window, because the memory is coarse.  
Takeaway: Sprout's comparison shows the memory helps models that cannot read the whole video but not the strongest direct reader. The build cost is paid regardless of how many questions follow, and retrieved text and frames accumulate in context.  
<https://github.com/QwenLM/Qwen-MM-Plugins/tree/main/src/capabilities/video-memory>

**Qwen-MM-Plugins: omni-memory**. Qwen Team; Alibaba. 2026 open-source release  
Similar to: M3-Agent (streaming audio-visual memory with persistent person IDs) and EgoLife (an audio-visual captioner). Unlike M3-Agent it uses no face / voice embeddings: the Omni model itself attributes speakers.  
Memory: offline but sequential and stateful.
- **Per window.** Each 30 s window (5 s overlap) goes to an Omni model together with the running state (scene, known people, active event, ongoing sounds). It returns a caption, the people present with match status, verbatim utterances with speaker IDs, paralinguistics (emotion, tone) and sound events.
- **Identities.** The driver, not the model, assigns persistent person IDs. Names are bound later from an evidence ledger of self-introductions and direct address.
- **Facts.** Every 10 windows a background pass distils keyed facts (person / predicate / object) with conflict resolution.

Loop: Routing first decides whether to build at all: a short video is watched whole in a single call. Otherwise the host agent checks memory status, reads an overview, and runs one fused `plan_and_search` that combines exact fact-key lookup, sound-alike name matching, hybrid search and time ranges, returning evidence plus suggested clips. Replay re-watches up to 3 clips with audio, only for a visual detail the record lacks.  
Takeaway: Because speech is stored verbatim with speakers, questions about what was said are answered from memory without re-watching. Serial extraction trades parallelism for identity consistency. There is no public evaluation yet, and replay currently fails on import.  
<https://github.com/QwenLM/Qwen-MM-Plugins/tree/main/src/capabilities/omni-memory>

## Papers on Search Agents over Raw Video

**VCA: Video Curious Agent for Long Video Understanding**. Yang et al.; UMass Amherst, MIT. 2024 preprint; ICCV'25  
Similar to: VideoAgent (iterative frame selection) and VideoTree (coarse-to-fine segment tree).  
Memory: none.  
Loop: The video is a segment tree. Each step, the VLM samples a chosen segment, splits it, and scores the sub-segments itself (a self-reward with reasoning). It then expands the best frontier node anywhere in the tree, so it can backtrack. A fixed frame buffer evicts low-scored frames and keeps text notes about them, so the context stays constant.  
Takeaway: Even ideal relevance scores help little; finding the right segment, not judging it, is the bottleneck. The bounded visual buffer is an early form of "keep text, drop frames".  
<https://arxiv.org/abs/2412.10471>

**Deep Video Discovery: Agentic Search with Tool Use for Long-form Video Understanding**. Zhang et al.; Microsoft Research Asia, USTC. 2025 preprint; NeurIPS'25  
Similar to: VideoAgent and DrVideo (an LLM agent over a caption memory).  
Memory: offline and dense. Every 5 s clip is captioned by a frontier VLM and embedded; a registry tracks recurring subjects; frames are kept for inspection.  
Loop: Close to naive, but with three granularities: global browse (subject / event overview), clip search (caption retrieval) and frame inspect (VQA on the raw frames of a chosen interval). An o3 reasoning model drives it.  
Takeaway: The strength comes from the reasoner: non-reasoning models answer immediately and skip the tools. Caption search locates the evidence and frame inspection verifies it. It is the most-used baseline.  
<https://arxiv.org/abs/2505.18079>

**VideoARM: Agentic Reasoning over Hierarchical Memory for Long-Form Video Understanding**. Yin et al.; Hangzhou Dianzi University. CVPR'26 (per arXiv comment)  
Similar to: DVD (an o3 controller with browse / search / inspect tools).  
Memory: no offline memory. A three-tier runtime memory fills up during answering, and the controller's tool context is flushed after each call.  
Loop: Localizes coarse-to-fine on thumbnail grids (many low-resolution frames tiled into one image). It then runs captioning / analysis and ASR only on the chosen intervals.  
Takeaway: It is "DVD without the database": caption on demand instead of captioning everything. More steps help long videos but hurt short ones, so the step budget should scale with video length.  
<https://arxiv.org/abs/2512.12360>

**VideoSeek: Long-Horizon Video Agent with Tool-Guided Seeking**. Lin et al.; AMD, University of Rochester. CVPR'26  
Similar to: VCA (seeking on raw frames) and DVD (coarse-to-fine viewing tools).  
Memory: none; the conversation history is the memory.  
Loop: Three viewing tools of increasing density, one call per round:
- `overview`: uniform frames for a storyline and candidate segments.
- `skim`: a coarse pass over one interval.
- `focus`: 1 fps on a short clip with an agent-written query.

Takeaway: The video's "logic flow" (plot, causality) predicts where evidence lies, so it fails on unpredictable events such as anomalies. Overview is the most important tool, and interleaved reasoning adds value beyond the frames it ends up selecting.  
<https://arxiv.org/abs/2603.20185>

## Papers on Agents over Video Memory

**Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory (M3-Agent)**. Long et al.; ByteDance Seed, Zhejiang University, CMU. 2025 preprint; ICLR'26  
Similar to: EgoLife (streaming audio-visual captions) and memory-augmented VideoAgent (Fan et al.).  
Memory: streaming, clip by clip (30 s).
- **Identity.** Face detection and speaker identification produce `face_id` / `voice_id`s, matched against existing graph nodes.
- **Writing.** An Omni memorizer (SFT-trained) writes episodic entries ("`<face_3>` says …") and semantic entries ("`<face_3>` prefers coffee", "`<voice_2>` is Alice").
- **Graph.** Nodes hold text, image or audio and carry weights. Face–voice equivalence merges nodes into characters; conflicts are resolved by weighted voting at answer time.

Loop: The controller searches entity nodes or event clips over multiple rounds and is trained with RL rather than prompted.  
Takeaway: Grounding identity in raw face / voice signals rather than text descriptions, and keeping semantic (general-knowledge) memory, are both essential. RL teaches multi-round retrieval that prompting the same model does not.  
<https://openreview.net/forum?id=PMz29A7Muq>

**VideoLucy: Deep Memory Backtracking for Long Video Understanding**. Zuo et al.; HUST, NUS, NTU S-Lab et al. NeurIPS'25  
Similar to: VideoTree (coarse-to-fine captions) and DrVideo.  
Memory: built lazily. Only coarse captions (100–200 s clips) exist up front; finer levels (10 s, then 1 s) are generated on demand with a question-specific caption instruction.  
Loop: A localizer picks a period, an instruction agent writes the caption prompt, and an answer agent either answers or flags itself unconfident, which triggers deeper backtracking.  
Takeaway: Captioning targeted at the question beats generic captioning, and captioner quality matters a lot. The memory is not kept across questions.  
<https://arxiv.org/abs/2510.12422>

**WorldMM: Dynamic Multimodal Memory Agent for Long Video Reasoning**. Yeo, Kim, Yoon, Hwang; KAIST, NTU Singapore, DeepAuto.ai. 2025 preprint; CVPR'26 Highlight  
Similar to: EgoRAG (multi-scale hierarchy) and HippoRAG-style knowledge-graph retrieval.  
Memory: offline. From short captions with ASR, an LLM builds three stores:
- episodic triplet knowledge graphs at four timescales (30 s to 1 h);
- a semantic graph, continually consolidated by add / update / delete;
- visual segment embeddings.

Loop: Each round the agent chooses which memory (episodic / semantic / visual), which timescale, and what query.  
Takeaway: Adapting granularity and modality per question beats fixed-size retrieval. The benefit concentrates on week-long egocentric data, and construction is expensive.  
<https://arxiv.org/abs/2512.02425>

**Agentic Very Long Video Understanding (EGAgent)**. Rege et al.; Meta Reality Labs Research, UW–Madison. ACL'26  
Similar to: WorldMM (an agent over egocentric graphs) and VideoRAG (an entity graph).  
Memory: offline. A per-hour entity graph (people, objects, locations) with time-interval edges (talks-to, interacts-with, mentions, uses), stored in SQL. Raw transcripts and 1 fps frame embeddings are kept rather than summarized.  
Loop: A planner decomposes the question into sub-tasks and chooses visual search, transcript search or graph (SQL) queries; an analyzer filters the evidence and can stop early.  
Takeaway: Keep raw sources and add structure only where relations are needed. Speech is the dominant signal; the graph mainly helps relationship questions.  
<https://arxiv.org/abs/2601.18157>

**Hierarchical Long Video Understanding with Audiovisual Entity Cohesion and Agentic Search (HAVEN)**. Yin et al.; USTC, Microsoft Research Asia. CVPR'26 (per arXiv comment)  
Similar to: DVD (same group; o3 search tools) and hierarchical memories (EgoRAG, video-memory).  
Memory: offline.
- **Segments.** Fixed 30 s segments, each captioned from frames + transcript + diarized speaker labels, with a visual embedding.
- **Scenes and summary.** An LLM groups segments into scenes and writes a global summary.
- **Entities.** Entities are clustered and canonicalized, using a shared speaker label as a strong merge signal.

Loop: Level-specific tools: browse scenes, search segment captions or visuals, search entities, and inspect raw frames.  
Takeaway: Speaker-aware entity cohesion contributes more than the hierarchy itself; audio identity is what holds a long narrative together.  
<https://arxiv.org/abs/2601.13719>

**Keep It Simple: Multi-Key Episodic Memory Retrieval for Ultra-Long Video Understanding (MERIT)**. Choi et al.; Yonsei University, Adobe Research. ECCV'26 Oral  
Similar to: WorldMM / EgoRAG (offline episodic memory + retrieval agent), but it argues against their pre-built structure.  
Memory: offline and minimal. Flat short episodes, each with multiple keys (event-, object-, dialogue- and summary-centric) for high-recall matching. No cross-segment relations are built.  
Loop: Key matching → expand the time scope around the hits → filter the neighbors against the question → the reasoner composes the answer.  
Takeaway: "Intelligence allocation": spend strong-model reasoning after the question is known. Pre-built relations are query-agnostic and may not match what is asked.  
<https://arxiv.org/abs/2608.07663>

**Sprout: Building Dynamic Memory While Reasoning for Agentic Video Understanding**. Chen et al.; HKUST, Kling AI. 2026 preprint (provided reference)  
Similar to: VideoLucy (memory built at query time) and VideoSeek (sparse watching).  
Memory: built while answering, starting empty.
- **Coarse nodes.** Watched chunks (low fps) become coarse nodes of a temporal tree, each holding an interval, a summary, facts and entities.
- **Refinement.** Revisits at higher fps add child nodes; parents are never rewritten.
- **Q–A history.** Kept separately, never stored as video facts. The tree and history persist across questions.

Loop: Watches only as far as the question needs. It searches the tree literally or by time window, revisits intervals at a chosen fps with a focus, and drops frames from context once they are written.  
Takeaway: Cost grows with the questions asked, not with video length. Releasing frames does not hurt, and earlier answers help when questions share clues.  
<https://arxiv.org/abs/2609.35497>

## Benchmarks

| Benchmark | Videos | Avg length | #QA | Format | Stresses |
|---|---|---|---|---|---|
| [LVBench](https://arxiv.org/abs/2406.08035) (ICCV'25) | 103 | 68 min | 1,549 | 4-opt MCQ, visual-only | hour-scale retrieval, temporal grounding |
| [Video-MME](https://arxiv.org/abs/2405.21075) Long (CVPR'25) | 300 | 41 min | 900 | 4-opt MCQ, ± subtitles | broad perception and reasoning |
| [LongVideoBench](https://arxiv.org/abs/2407.15754) (NeurIPS'24 D&B) | 3,763 | 8 min (long group 15–60 min) | 6,678 | MCQ, interleaved subtitles | referred-context reasoning |
| [EgoLifeQA](https://arxiv.org/abs/2503.03803) (CVPR'25) | 1 person used | 44 h | 500 used | MCQ, audio + identity | week-long memory, relations |
| [M3-Bench](https://arxiv.org/abs/2508.09736) (ICLR'26) | 100 robot + 920 web | ~30 min | 4,490 | open-ended, GPT-4o judge | entity / cross-modal memory |
| [Video-Holmes](https://arxiv.org/abs/2505.21374) (ECCV'26) | 270 | 1–5 min | 1,837 | MCQ | linking scattered clues |

## Reproduction Pointers

| Resource | Useful assets / purpose |
|---|---|
| [Qwen-MM-Plugins](https://github.com/QwenLM/Qwen-MM-Plugins) | `video-memory` builder 与 MCP 工具；`omni-memory` 音视频记忆 |
| [M3-Agent](https://github.com/ByteDance-Seed/m3-agent) | Memorization / control 模型、face–voice 身份工具、M3-Bench |
| [Sprout](https://github.com/HKUST-LongGroup/Sprout) | Build-while-reasoning 工具集 |
| [Deep Video Discovery](https://github.com/microsoft/DeepVideoDiscovery) | Dense caption 数据库 + search agent |
| [VideoSeek](https://github.com/jylins/videoseek) | 无记忆的 seeking agent |
| [WorldMM](https://github.com/wgcyeo/WorldMM) / [MERIT](https://github.com/choi-yeeun/MERIT) / [EGAgent](https://github.com/facebookresearch/egagent) | Multi-scale graph vs. flat multi-key vs. entity-graph memory agents |
