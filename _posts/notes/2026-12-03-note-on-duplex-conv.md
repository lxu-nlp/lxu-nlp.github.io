---
layout: post
title: "Notes on Duplex Conversation"
date: 2026-12-03
categories: [Notes]
tags: [llm]
math: true
---

A train assistant is reading Saturday departures and looking up fares. You say “mm-hm” over the first option. It should carry on. Say “wait, Sunday” at the same instant and it should yield, change the date, and reconsider the search. A text agent already knows how to change a date. The voice agent must first **hear you during its own speech**, **decide who should speak next**, and **keep the spoken conversation consistent with work already underway**.

There are three places to put that responsibility. A **turn-based pipeline** gives the text agent one user message at a time. A **system-level duplex design** keeps a listener and a conversation controller active around the agent. A **native duplex model** learns to listen and speak on a shared clock. A **hybrid** adds a second agent for longer tasks. Either a modular or a native duplex frontend can lead the conversation. The following walkthroughs use publicly described designs as of December 2026.

## The turn-based pipeline

**Follow one request.** The user says “find me a train on Sunday.” Automatic speech recognition (ASR) transcribes it. An *endpoint detector* decides the user has finished, and the application submits a user message. From here the text LLM works just like a chat agent: it calls the train API, reads the result, and writes an answer. Text-to-speech (TTS) turns the answer into audio. A current implementation can stream all three stages: ASR revises partial words, the LLM emits a phrase at a time, and TTS starts playing the first phrase while the LLM writes the second. The agent still receives a committed user turn. [LiveKit turn detection][lk-turns] · [Speech generation and scheduling][lk-tuning]

**What happens at a pause?** Detecting that speech has stopped is easier than deciding a thought is complete. “I need a train on … Sunday” may contain a long silence inside one request. A simple endpoint uses a timeout. A semantic detector can also use the unfinished wording to wait longer. Some pipelines speculatively start an LLM response before the endpoint is confirmed and discard it if the transcript changes. That saves latency when the guess holds. It also explains how a system can feel fast while still using discrete turns. [LiveKit turn tuning][lk-tuning]

This design gives the agent ordinary text history and a convenient tool interface. It also makes ASR a consequential boundary. If a doubtful “right?” and an encouraging “right” become the same text, the LLM has lost evidence about the user's intent. A listener can stop playback when the user starts speaking again. If it treats every speech onset as a new turn, even an encouraging “mm-hm” cuts the explanation short. Earlier native speech-to-speech systems improved access to tone by feeding audio to the model directly, while retaining an external turn detector. **The input modality and the turn policy are independent choices.** [OpenAI's account of three voice architectures][gpt-engineering]

## The duplex system built around a text agent

**Follow one interruption.** In a production-style streaming cascade such as LiveKit Agents, microphone processing keeps running while TTS plays. When the user makes a sound, voice activity detection flags its onset. An adaptive interruption model can use the acoustics to decide whether the user is acknowledging the explanation or trying to take over. With “mm-hm,” playback continues. With “wait, Sunday,” the system can stop the old reply before a complete transcription of the correction is ready. When the date is clear, the text agent gets the revised request and can call the same train API as before. [LiveKit adaptive interruption handling][lk-interrupt] · [Turn configuration][lk-tuning]

### A general framework for system-level duplex

Several systems implement this idea with different components. Their common structure is a feedback loop around the content-generating agent. Three responsibilities explain most of the variation.

| Responsibility | What it does while the agent is speaking | A concrete implementation choice |
| --- | --- | --- |
| **Observe both sides** | Keep a time-stamped account of incoming speech and the assistant audio that has actually played. “Wait” means something different before an answer, halfway through it, and after it. | A controller can use acoustic activity, partial ASR, or both. Playback progress tells it which part of the old answer the user could have heard. |
| **Choose who has the floor** | Given that evidence, decide whether to wait, continue, briefly acknowledge, or yield. A *backchannel* is a short acknowledgment that lets the other person continue. | One design predicts who is likely to speak next. Another gives the LLM the latest speech fragment and asks it to choose an explicit action. |
| **Apply the decision** | Continue the current audio, stop the unplayed part, or start a new utterance. Give the text agent enough updated history to produce the next answer or tool call. | An interruption can stop speech immediately. Changing a search from Saturday to Sunday requires a separate update to the task. |

Voice Activity Projection shows how to train the listener from ordinary conversation. Given the audio so far, it predicts which of the two speakers will be active in the next few time intervals. The rest of the recording supplies the labels. LiveKit shows how a dedicated listener can drive playback. DuplexCascade shows how the LLM itself can take over the controller's job. In its illustrated configuration, streaming ASR supplies new words every 0.6 seconds. The LLM can produce words or a control decision such as *keep listening* or *continue through a backchannel*. Its training data splits dialogues into timed fragments and inserts pauses, interruptions, and acknowledgments with the desired actions. [Voice Activity Projection][vap] · [LiveKit interruption handling][lk-interrupt] · [DuplexCascade, Figure 1 and §3][cascade]

The engineering trade-off is **which evidence reaches the decision soon enough**. An acoustic listener may recognize the start of an interruption before ASR knows the word “Sunday.” A text controller can interpret the date once it arrives, but a transcript can lose pitch and emphasis. The two decisions can be split: yield on acoustic evidence, revise the itinerary on lexical evidence. This is how an ordinary text agent can participate in a full-duplex *system*.

## The native duplex model

**Follow one model step.** In a native design the dialogue model receives a new piece of microphone audio while its own previous audio is playing. That evidence can change its next output. A recent example, StepAudio 3 Realtime, arranges audio in 320 ms blocks, each followed by a state or text token. The model can keep listening, begin a reply, continue speaking, or yield. The classic design that makes the underlying idea easiest to see is **Moshi**. It works at a finer clock and learns much of the timing through speech generation itself. [StepAudio 3 Realtime, Figure 5 and §5][step] · [Moshi, Figure 1 and §3][moshi]

### Moshi from microphone to loudspeaker

1. **Turn a short sound into symbols.** The microphone supplies samples of a waveform. A learned speech *codec* called Mimi converts each 80 ms frame into eight discrete indices. Each index selects an entry in a learned table called a codebook. The indices together describe enough linguistic and acoustic information for the decoder to reconstruct the sound. This gives a Transformer manageable prediction targets for speech. [Moshi, §3.3][moshi]
2. **Keep the two speakers on the same clock.** There is one stream for the user and another for the assistant. During live use the microphone supplies the user stream. The model generates the assistant stream. If the user starts saying “wait” halfway through an assistant syllable, both tracks carry audible sound at the same time. The model gets that new evidence at its next update. [Moshi, §§3.4.3–3.4.4][moshi]
3. **Predict words and sound at different scales.** A large *temporal Transformer* follows the conversation across frames. A smaller *depth Transformer* handles the multiple speech indices within a step. A third, time-aligned stream carries the assistant's own text. Predicting the appropriate text token helps condition the sound of the word being spoken. The paper calls this stream the *Inner Monologue*. Its training target is an aligned transcript of the assistant's words. [Moshi architecture and inference][moshi-code] · [Moshi, §3.4.4][moshi]
4. **Decode a frame and repeat.** The codec decoder turns the generated indices into the next piece of outgoing sound. While it plays, more microphone audio arrives. A quiet assistant frame lets the user continue. A short voiced “mm-hm” can overlap the user. A sequence of voiced frames can take the floor. All three behaviors fit the same prediction task. [Moshi inference][moshi]

For an LLM reader, a simplified view of the policy is

$$
p_\theta(a_t \mid u_{\leq t}, a_{<t}, c_t).
$$

Here $$u$$ is the microphone stream, $$a$$ is the assistant stream, and $$c_t$$ is any other information available by decision step $$t$$. The indices represent the logical order of available evidence. The actual codec and model introduce a small frame delay. This history expresses *when* the user spoke relative to the assistant.

Meta's **Muse Realtime Voice** is a production example where one part of the design is visible. The voice model emits speech tokens that drive both the audio decoder and an avatar's lips and expressions. This explains how the visible and audible speech stay synchronized. Meta's report leaves open how incoming microphone audio conditions those tokens. [Meta's Muse architecture][muse]

### What the training data must teach

A transcript tells a model which words to say. It rarely tells the model that the listener began “mm-hm” before the speaker finished a word. Moshi starts with a text-pretrained language backbone, learns to model audio, then learns two-stream conversation. About 2,000 hours of Fisher telephone calls provide a recording of each participant on a separate channel, preserving real overlaps and pauses. Synthetic instruction dialogues teach the assistant role and task-oriented answers. During training the model predicts aligned text and speech symbols using their known history. At inference the user's track comes from the microphone and the model must live with the timing of its own sampled outputs. [Moshi training recipe, §§4.2–4.4][moshi]

**Waiting can be represented compactly.** Moshi advances its frame clock during silence. MiniCPM-o 4.5 instead reads a chunk of audio, updates the language model's KV cache, and can emit a single *listen* decision for that unit. Only a speaking unit needs to generate assistant speech. StepAudio's chunk-level state decisions provide another example. Training needs to preserve the difference between waiting 200 ms and waiting two seconds. An explicit clock or duration can preserve that difference while saving the work of synthesizing quiet output. [MiniCPM-o duplex inference][minicpm] · [StepAudio, §5.1][step]

The same distinction matters when evaluating a model. Shortening every pause makes an assistant quick to answer a finished question and quick to interrupt an unfinished one. In one post-training study, omitting hesitation examples produced exactly that failure. Measure premature starts during held turns alongside response latency on completed turns. [Interactivity alignment study, Table 3][alignment]

### How a native model can call a tool

A speech model can generate the tool request itself. One design adds a text action channel alongside the two audio tracks. As the assistant says “I'll look that up,” the action channel can emit the search name and its arguments. The application executes the completed call. DuplexSLA implements this on a 160 ms clock and trains the action tokens alongside the assistant's speech. This places the decision to call inside the voice model. A different choice, common in deployed assistants, is to let the voice model hand the whole search task to another agent. [DuplexSLA, Figure 1 and §§2–3][duplexsla]

## The hybrid agent with a duplex frontend

**Follow one tool call.** OpenAI's GPT-Live-1.1 is a production example. Its frontend keeps listening and speaking on the live audio path. When a request needs a search or deeper reasoning, it delegates work to a backend model. The caller can keep talking while the backend runs. In client-managed delegation the application sends factual updates back as text. It can supply quiet context for a later answer or a result the frontend should communicate aloud. The voice model can paraphrase that result in light of the ongoing conversation. OpenAI describes the public text interface and the asynchronous serving path. [GPT-Live engineering report][gpt-engineering] · [GPT-Live-1.1 system card][gpt-card] · [Delegation and tools][gpt-delegation]

The hybrid adds a second clock. Conversation advances with incoming audio. Backend work advances whenever a tool returns. Joining the two is easiest to understand by following the lifetime of the Saturday fare.

| Event | What the frontend knows and can do |
| --- | --- |
| A Saturday search starts. | The requested date is Saturday. The fare is still unknown. The assistant can acknowledge the search and keep listening. |
| The user says “wait, Sunday.” | The current request now concerns Sunday. The agent can launch a revised lookup. Stopping the old speech and changing the backend request are separate actions. |
| The Saturday result arrives late. | The returned price still belongs to the Saturday request. Matching the result to its request lets the agent keep it out of the Sunday answer. |
| The Sunday result arrives. | The frontend now has evidence for a Sunday fare. It can choose an opening, give the price, and keep track of how much the user heard if interrupted. |

This is an illustrative trace. In Realtime-Venus, three streams share a one-second clock. One carries user input, one carries the assistant's output, and one carries messages from the backend. The frontend can emit a private delegation request. While the task is pending there are no result tokens. When the result returns, its text enters the frontend's context at an eligible boundary. Training on this ordering teaches when “I'll check” is grounded and when quoting a fare becomes possible. The runtime separately checks whether a result is still relevant. [Realtime-Venus, Figure 6 and §§4–5][venus] · [Handling corrections in GPT-Live][gpt-corrections]

**How does written text get into a speech model?** Context Spanning gives a concrete implementation. The backend's words are tokenized, enclosed in boundary markers, and inserted together into the frontend's sequence. One *prefill* computes their KV entries because the text is already known. The next speech step can attend to both “Sunday” from the microphone and the fare from the tool. There is no need to synthesize the result as audio and replay it to the model. This is one published implementation of the interface. GPT-Live's public documentation leaves its internal encoding open. [Context Spanning, Figure 2 and §3.2][span] · [GPT-Live delegation][gpt-delegation]

## Audio Duplex Models

In a basic full-duplex interaction, the assistant keeps receiving microphone audio while it speaks, so incoming speech can influence its next output.

Each **Context** line shows one update to the running history. Adjacent brackets give the order of groups in a sequence, and `∥` joins tracks aligned on the same clock. A reply can span many updates even when each update has a fixed token budget. The sketches omit padding and most boundary markers.

**Generative Spoken Dialogue Language Modeling**. Nguyen et al. TACL'23\
**Context** `[speaker A speech unit] ∥ [speaker B speech unit]` per frame. Each track repeats its current unit for its predicted duration.\
**Input** Two tracks from a recorded phone call, each encoded as a sequence of discrete speech units.\
**Output** A continuation of both speakers' tracks, which a synthesizer converts back to audio.\
**Text** The dialogue model trains directly on two-channel recordings without transcripts. Its units are learned from sound.\
**Distinctive design** dGSLM assigns a Transformer to each speaker. Each reads both histories and predicts the next distinct sound unit on its own track and how long it lasts, so a laugh on one track can overlap words on the other.\
<https://aclanthology.org/2023.tacl-1.15/>

**Moshi: a speech-text foundation model for real-time dialogue**. Défossez et al. 2024\
**Context** `[8 caller audio tokens] ∥ [assistant text slot + 8 assistant audio tokens]` per 80 ms frame, shown without codec delays.\
**Input** The microphone supplies eight audio tokens every 80 ms. The history also contains Moshi's own audio and text tokens.\
**Output** Time-aligned assistant text and audio tokens. A speech codec decodes the audio tokens into sound, including silence.\
**Text** The *Inner Monologue* is a transcript of Moshi's own words. Training aligns those words to its audio frames, and at inference Moshi predicts the text token first to guide the sound. The caller's side stays in audio.\
**Distinctive design** A large Transformer advances once per frame. A smaller Transformer predicts the eight audio codes within that frame, so producing eight codes costs only one step of the large model.\
<https://arxiv.org/abs/2410.00037>

**Beyond Turn-Based Interfaces: Synchronous LLMs as Full-Duplex Dialogue Agents**. Veluri et al. EMNLP'24\
**Context** `[S0] [new speaker 0 units…] [S1] [new speaker 1 units…]` per fixed-duration chunk. Only changes in speech unit take a slot, and the second speaker's group can be empty.\
**Input** Short chunks of speech tokens from both speakers, interleaved in one sequence with markers identifying the speaker.\
**Output** Speech tokens for the assistant's next chunk.\
**Text** Early training mixes written sentences with sentences rendered as speech tokens to adapt a text-pretrained Llama to audio. The live duplex loop runs on speech units and speaker markers.\
**Distinctive design** When the caller's current chunk is still arriving, SyncLLM guesses its contents to prepare the assistant's next chunk on time. Once the actual audio arrives, its tokens replace the guess in the history.\
<https://aclanthology.org/2024.emnlp-main.1192/>

**SALMONN-omni: A Standalone Speech LLM without Codec Injection for Full-duplex Conversation**. Yu et al. NeurIPS'25\
**Context** `[microphone and prior assistant audio features] [one text or control token]` per 80 ms block in the explicit version.\
**Input** Continuous audio features from the microphone and from the assistant's own recent speech, interleaved with its earlier text tokens.\
**Output** Reply text and timing decisions from the LLM. A streaming synthesizer produces the audible reply from the LLM's hidden states.\
**Text** The LLM learns timing tokens alongside ordinary words. In the explicit version, `<think>` can represent another block spent listening, and `<shift>` switches between listening and speaking.\
**Distinctive design** The same LLM that chooses the words also chooses when to yield. It has a separate record of its own recent sound to consult when the microphone picks up an echo.\
<https://arxiv.org/abs/2505.17060>

**PersonaPlex: Voice and Role Control for Full Duplex Conversational Speech Models**. Roy et al. 2026\
**Context** `[voice sample on assistant audio track] [role prompt on assistant text track]` once, then `[caller audio] ∥ [assistant text + assistant audio]` per frame as in Moshi.\
**Input** Moshi's three live streams (user audio, assistant audio, assistant text), plus a written role description and a short voice sample at the start of the call.\
**Output** Time-aligned assistant text and audio tokens in the prompted voice.\
**Text** Before the call, the assistant text stream carries instructions such as a ticket agent's fare policy. During the call, that same stream carries the words the model is about to voice.\
**Distinctive design** PersonaPlex puts the voice sample on the assistant audio stream and the role on its text stream. This lets an application change the voice and the job independently while using Moshi's existing dialogue loop.\
<https://arxiv.org/abs/2602.06053>

**MiniCPM-o 4.5: Towards Real-Time Full-Duplex Omni-Modal Interaction**. Cui et al. 2026\
**Context** `[video features] [microphone features] [listen or speak] [variable-length text if speaking]` per one-second window.\
**Input** Each one-second window adds video and microphone features to one sequence. Earlier windows retain the assistant's control and text tokens.\
**Output** The main LLM emits a `listen` or `speak` token and, when speaking, a variable number of text tokens.\
**Text** The generated text records the assistant's words for the next window. A separate decoder uses that text and the LLM's hidden states to produce speech tokens.\
**Distinctive design** MiniCPM-o aligns vision, sound, and speech on one clock. Its time-aligned interleaving (TAIL) varies how much text the LLM writes per window. If playback has fallen behind, the model can generate fewer words while the audio catches up.\
<https://arxiv.org/abs/2604.27393>

**DuplexSLA: A Full-Duplex Spoken Language Model with Synchronized Speech, Language, and Action**. Zhang et al. 2026\
**Context** `[2 caller audio features] [1 assistant text anchor + 4 assistant audio tokens] [0–10 action text tokens]` per 160 ms chunk in the paper's configuration.\
**Input** Every 160 ms the model receives two audio feature vectors from the caller, along with the history of the assistant's speech and actions.\
**Output** After the caller's features, the model appends one text anchor and four audio tokens for its own speech, then any action-channel text. The next chunk can attend to that whole history.\
**Text** The anchor helps generate speech. In the user-transcription task, the model writes words heard in chunk *k* into the action text of chunk *k + 2* (320 ms later). For assistant transcription, it aligns the text to when the word is audible, since the anchor can precede playback.\
**Distinctive design** The speech slots have fixed width, while ten tokens is a configurable ceiling for action text. A long tool call continues across chunks, so each new chunk can carry fresh caller audio and another piece of assistant speech before the next fragment of the call. Later calls wait until the current call's closing marker.\
<https://arxiv.org/abs/2605.20755>

[lk-turns]: https://docs.livekit.io/agents/logic/turns/
[lk-tuning]: https://docs.livekit.io/agents/logic/turns/tuning/
[lk-interrupt]: https://docs.livekit.io/agents/logic/turns/adaptive-interruption-handling/
[gpt-engineering]: https://openai.com/index/continuous-voice-interaction-with-gpt-live/
[vap]: https://arxiv.org/abs/2205.09812
[cascade]: https://arxiv.org/html/2603.09180v1
[moshi]: https://arxiv.org/html/2410.00037v2
[moshi-code]: https://github.com/kyutai-labs/moshi
[step]: https://arxiv.org/html/2609.14005v2
[minicpm]: https://openbmb.github.io/MiniCPM-o-Demo/site/en/model.html
[alignment]: https://arxiv.org/html/2606.11167v1
[gpt-delegation]: https://developers.openai.com/api/docs/guides/live-delegation
[gpt-corrections]: https://developers.openai.com/api/docs/guides/live-migration
[venus]: https://arxiv.org/html/2609.13814v3
[span]: https://arxiv.org/html/2609.33443v1
[duplexsla]: https://arxiv.org/html/2605.20755v1
[gpt-card]: https://deploymentsafety.openai.com/gpt-live-1-1
[muse]: https://research.meta.ai/blog/bringing-your-muse-to-life
