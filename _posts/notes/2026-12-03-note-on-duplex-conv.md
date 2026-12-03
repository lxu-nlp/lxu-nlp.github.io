---
layout: post
title: "Notes on Duplex Conversation"
date: 2026-12-03
categories: [Notes]
tags: [llm]
math: true
mermaid: true
---

Suppose a voice agent is reading out train options. Halfway through the first option you say “mm-hm.” It should probably keep going. Say “wait, **Sunday**” at exactly the same point and it should stop, hear the correction, and search again. Both inputs trigger a speech detector. Only one changes the task. A recording of the agent's next sentence tells us what it said. To tell whether it listened, we also need the two audio tracks, their timing, and the search it actually ran.

This is the problem of **full-duplex conversation**. For someone coming from LLM agents, the conceptual shift is that the user can change the evidence *during an assistant action*, and the assistant chooses when to speak as well as what to say. Three questions organize the field. What can the system hear while its speaker is active? Which component decides who should speak next? Where does work run if it takes longer than a conversational pause?

## From messages to two audio tracks

In a text chat, the submit button provides a reliable boundary. In speech, the **floor** is the conversational right to continue. A pause in “I need a train on … Sunday” usually leaves the floor with the user. Falling pitch, a completed question, and a pause together may invite a reply. In a study of question–answer exchanges across ten languages, the most frequent answer offsets in each language lay between 0 and 200 ms. The distributions also had long tails. This makes anticipation worth learning and a single fixed silence timeout a poor model of human timing. [Stivers et al., 2009][stivers]

| During the exchange | What the listener has to infer |
| --- | --- |
| The user trails off while forming a thought | **Hold.** Stay quiet through a within-turn pause. |
| The user finishes a question | **Take the floor.** Start a substantive reply. |
| The user says “right” over the assistant's explanation | **Backchannel.** An acknowledgment can invite the assistant to continue. The assistant can also backchannel while the user speaks. |
| The user says “wait, Sunday” over that explanation | **Barge-in and repair.** Yield, understand the correction, and update the answer or action. |
| A second person in the room says “wait” | **Addressee detection.** Decide whether the speech was meant for the agent. |

At the transport level, full duplex means microphone and playback can run together. A *full-duplex model* goes further. Incoming evidence remains available to its decision process during generation, so a new sound can change the upcoming output. An application can deliver some of the same behaviors by running a separate listener alongside an ordinary LLM. An interruption demo alone leaves both explanations open. [OpenAI's account of three voice architectures][gpt-engineering] · [Empirical audit of duplex systems][audit]

## The architectural choices

| Design | What happens while the assistant speaks? | Main trade-off |
| --- | --- | --- |
| Turn-based ASR → text LLM → TTS | A simple implementation waits for playback to end. An interruptible version lets a detector cancel it and start another turn. | A strong text agent, explicit transcript and replaceable components. The turn boundary delays the answer and plain text discards some acoustic cues. |
| Streaming cascade with a floor policy | A parallel listener consumes microphone audio or partial ASR. A controller or adapted LLM chooses to wait, continue, acknowledge, or interrupt. | Preserves text tools and observability. Timing depends on how often evidence reaches the policy and what the ASR retained. |
| Turn-based native speech model | Audio goes directly into a multimodal model. A session-level endpoint decision can still gate response generation. | Prosody reaches the model, while the scheduler controls when it gets to answer. |
| Native full-duplex dialogue model | The model repeatedly consumes new user frames and generates assistant frames, including stretches of silence. Overlap fits the representation. | Learns timing and delivery together. Requires synchronized training data and inference that keeps pace with live audio. |
| Duplex frontend with an asynchronous agent | A live voice policy keeps listening, can speak, delegates a task, then incorporates a result when it arrives. | Gives reasoning and tools more time. The application has to reconcile results with intervening user speech. |

The last row is a system design that can be combined with the others. “Hybrid” can mean a speech encoder attached to a frozen LLM, an external turn-taking policy, or an entire backend agent behind a voice model. To interpret the word in a paper, find the arrow crossing the boundary. Does it carry partial words, acoustic features, speech tokens, or a task with a result? [LiveKit turn handling][livekit] · [Freeze-Omni][freeze] · [GPT-Live API][gpt-api]

## What production systems disclose

The examples below use information public by **December 3, 2026**. Product documentation can establish the behavior an application can depend on. An engineering report can additionally establish where a decision is made. The distinction matters particularly for Muse and GPT-Live.

### OpenAI ChatGPT Voice and GPT-Live

OpenAI describes three generations of ChatGPT voice interaction. A serial speech-to-text pipeline gave way to native speech-to-speech behind a turn detector. With **GPT-Live-1** in July 2026, a voice model began receiving and emitting audio continuously and deciding when to speak. The October **GPT-Live-1.1** family retains that design. The API voice frontend can delegate work to a developer-selected backend, so a caller can add a constraint while a lookup is running. [Engineering report][gpt-engineering] · [July system card][gpt-card] · [October system card][gpt-card-11] · [Delegation API][gpt-api]

One revealing detail is how the chat history is made. The application assembles discrete messages from partial transcripts, speaker activity, and timestamps *after* observing the live streams. Recent messages can still change. This lets the UI show a conversation and the backend consume text without forcing the voice model to wait for a committed transcript. OpenAI also describes prefilling backend context ahead of a delegation. The account establishes a scheduling and serving design. The codec, codebook layout, and frame-level training loss remain undisclosed in these sources. [GPT-Live engineering report][gpt-engineering]

### Meta Muse Realtime Voice

Meta's November rollout documents an interruptible voice conversation, background task execution while the user talks, and an optional expressive avatar. Its research report identifies a concrete interface. **Muse Realtime Voice emits a stream of quantized speech tokens**. An audio decoder turns those tokens into sound. The avatar consumes the same tokens to animate the character, giving the voice and face a shared timing signal. Meta's roughly 870 ms figure for the avatar path measures the end of a user turn to the **first byte of synchronized voice and video**. It measures a different interval from a speech codec's frame delay. [Muse voice rollout][muse-product] · [Meta's architecture and latency measurement][muse-tech]

This locates the representation on Muse's **output** side. The cited reports leave open how often new microphone input conditions speech generation, where the floor policy lives, and what loss trains it. A synchronized nod establishes that the avatar got a timing cue. It gives little evidence about whether the voice model understood a correction. That calls for a test of the next answer or backend action. [Meta's technical report][muse-tech]

### Other deployed designs worth comparing

| System | What the provider discloses |
| --- | --- |
| LiveKit Agents | A production framework for composing streaming STT, LLM, and TTS. Its adaptive interruption model distinguishes a genuine interruption from a backchannel. Preemptive generation can begin before the turn is committed. A modular pipeline can therefore exhibit selective barge-in with an ordinary text LLM. [Turn tuning][livekit] · [Adaptive interruptions][livekit-adaptive] |
| Google Gemini 3.8 Live | Google describes native live dialogue and an Extended Thinking variant that can work on tools and reasoning while conversation continues. The Live API also exposes interruption and cancellation events. Those events are part of the application contract. They do not specify how speech is tokenized inside the model. [Google release][gemini] · [Live API reference][gemini-api] |
| ByteDance Doubao | ByteDance reports deploying **Seeduplex** in Doubao. Its account explicitly describes continuous listening during speech, joint acoustic and semantic endpoint decisions, speech pretraining, and reinforcement learning. Its examples include ignoring side conversations and waiting through hesitation. [Deployment report][doubao] · [Model overview][seeduplex] |
| Amazon Nova Sonic | Amazon's original 2025 report describes a unified speech–text model that conditions voice output on the user's delivery and supports streaming and interruptions. It is a useful early commercial example of acoustic conditioning. The report's product behaviors alone do not establish a Moshi-style two-track decoder. [Technical report and model card][nova] |

There are also two instructive historical comparisons. **Google Duplex** started in 2018 with task-specific recurrent models for calls such as reservations. Google later combined generative phrasing with deterministic state tracking and now describes Gemini-based calling with specialized acoustic and cadence components. **Sesame's published CSM** is a contextual speech generator. Given text and conversation history, it can pronounce a line in a way that fits the exchange. Expressive synthesis and deciding when to take the floor are skills that can be studied independently. [Google's retrospective on deployed calls][google-duplex] · [Sesame's CSM report and audio comparisons][sesame]

## How to build the live loop around an agent

The diagram shows one possible implementation of the train assistant. The upper path has a playout deadline on every frame. A read-only search on the lower path may take seconds.

```mermaid
flowchart TD
    M[Microphone] --> E[Echo control and encoder]
    E --> V[Live dialogue policy]
    V --> P[Decoder and playout buffer]
    P --> S[Speaker]
    P -. Playback reference .-> E
    V -->|Task| A[Agent and tools]
    A -->|Result and request ID| V
```

**Keep the microphone usable during playback.** On speakerphone the microphone captures the user plus a delayed, room-filtered copy of the assistant. Acoustic echo cancellation uses a playback reference to reduce that copy while preserving a person speaking over it. Muting the mic would also remove the correction. A small jitter buffer absorbs irregular packet arrival. Growing it improves continuity at the cost of later playout and potentially more obsolete speech to discard. [WebRTC audio requirements][webrtc-audio] · [WebRTC NetEq][neteq]

**Distinguish speech onset from turn completion.** Voice activity detection (VAD) estimates whether speech is present. Endpointing estimates when an utterance has finished. A floor policy decides what the assistant should do about either event. In a cascade, partial ASR can prime the LLM and TTS while the endpoint is provisional. If “Saturday” becomes “Saturday or Sunday,” the speculative answer may need replacing. An acknowledgment, room noise, and a real correction should exercise three different paths. [LiveKit turn tuning][livekit] · [Voice Activity Projection][vap]

**Track what the listener actually heard.** Suppose the model has generated “Saturday at nine, or Sunday at ten,” but the device has played only “Saturday at nine” when the user interrupts. Cancel pending generation, clear unplayed audio, and use the played prefix when constructing history. Otherwise an agent can later refer to “the second option” even though it never reached the listener. OpenAI's Realtime WebSocket API illustrates the bookkeeping with `conversation.item.truncate` and a played duration in milliseconds. [Realtime conversation events][realtime-events]

**Give slower work an identity.** Suppose search A is looking up Saturday when the user says “Sunday.” A practical implementation records a new intent revision, submits search B, and checks the request ID and date when each result returns. A late result for A should never supply the Sunday fare. An already executed booking requires checking the booking record before promising a change. Audio cancellation can stop the sentence “I've booked it.” Only the booking backend knows whether a reservation exists. This is an illustrative design. GPT-Live and Realtime-Venus both document live dialogue continuing while delegated work runs. [GPT-Live delegation][gpt-api] · [Realtime-Venus harness][venus]

**Measure the critical path at the device.** In a fully serial baseline, five delays contribute to the gap $$G$$ from the end of user speech to the first audible reply.

$$
G \approx E + A + L + S + B .
$$

Here $$E$$ is endpointing, $$A$$ is the remaining ASR work, $$L$$ is the LLM time to produce a speakable prefix, $$S$$ is synthesizer startup, and $$B$$ is the remaining transport and playout buffering. With illustrative delays of 400, 80, 180, 120, and 70 ms, the gap is 850 ms. Precomputing a valid prefix can hide the 180 ms behind earlier stages, but offers no saving if the final words invalidate it. In a native duplex model, measure the time at which the policy chooses to speak separately from the codec and playout delay. A deliberate wait and a stalled GPU look identical in a log that records only first-token latency.

## What a duplex model predicts

### The clock and the training example

Start with two synchronized recordings, one per speaker. Let $$u_t$$ be the newest available user frame and $$a_t$$ the assistant's output frame at decision step $$t$$. A schematic causal policy is

$$
p_\theta(a_t \mid u_{\leq t}, a_{<t}, c_t).
$$

Here $$c_t$$ is other information already available, such as the role prompt or a tool result. The indexing assumes the newest input has arrived before this decision. An actual model can impose a fixed frame delay. The assistant makes another prediction when the next input arrives, including while its previous audio plays. If both people talk, both tracks contain speech at the same wall-clock time. If the assistant waits, its track still spans that interval. Deleting all the quiet frames during preprocessing would remove precisely the behavior we want to learn.

There are two ways to teach that policy. **Explicit actions** assign a target such as *wait*, *backchannel*, or *yield* at a decision point. A downstream synthesizer realizes the chosen speech. **Implicit timing** trains the model to generate the actual assistant audio track. Low-energy frames can realize waiting and a brief voiced sound can realize acknowledgment. The latter approach needs fewer hand-designed labels, but maximum likelihood rewards whatever timing the training speakers exhibited. A corpus of people talking over one another teaches a different listening style from a corpus of patient tutors. [DuplexCascade][cascade] · [Moshi paper, §§3–4][moshi]

### Moshi, one frame at a time

Moshi (Kyutai, 2024) is a particularly good model to read alongside a text Transformer. You can follow the whole path from microphone samples to the next piece of assistant audio in the released implementation. [Model and inference code][moshi-code]

1. **Encode the sound.** Mimi converts each 80 ms of 24 kHz audio into eight discrete indices in Moshi's configuration. An index selects a learned embedding from a *codebook*. Mimi uses a split quantizer. Its first codebook is trained with a speech-representation teacher, WavLM, to retain linguistic information. The acoustic branch supplies detail for waveform reconstruction. This gives the language model a more useful first prediction than asking it to choose among raw amplitudes. [Mimi model card][mimi-card] · [Moshi paper, §3.3][moshi]
2. **Spend the large Transformer step on time.** The 7B temporal Transformer integrates the history across frames. A smaller *depth* Transformer handles dependencies between codebooks within a step. One channel already carries $$8 \times 12.5 = 100$$ indices per second. Over five minutes that is 30,000 indices, but only 3,750 positions on the temporal clock. There is still work to predict the indices. The hierarchy moves much of it off the expensive long-context path. [Architecture and reference implementation][moshi-code]
3. **Give speech a linguistic target.** A third stream carries time-aligned text for the **assistant's own words**. At a step, this text conditions speech-token generation. Padding occupies times when there is no new subword. The paper calls this the *Inner Monologue*. Reading it as an aligned transcript makes sense of the name. It contains the words the assistant is voicing, and its training target comes from transcription. [Moshi paper, §3.4.4][moshi]
4. **Close the loop with the real microphone.** In training the joint sequence includes both speakers. In live inference the user stream is supplied by Mimi on incoming audio. The assistant samples its own text and audio, decodes a short piece of sound, then advances the clock. A stretch of listening can decode to natural low-level room sound. The implementation reports 160 ms theoretical latency from an 80 ms codec frame and one frame of acoustic delay, with about 200 ms achievable on an L4 GPU in the reported setup. A person's chosen turn gap is a separate measurement. [Kyutai inference notes][moshi-code] · [Moshi paper, inference details][moshi]

A useful self-check is to draw two versions of the same 80 ms. In the first, the microphone carries a word while the assistant's channel reconstructs silence. In the second, the microphone carries the same word while the assistant finishes a syllable. Both examples fit the same tensor shapes and prediction rule. An alternating transcript would need an extra convention to recover which portion of that syllable overlapped the word.

### From a text LM to a conversational partner

Kyutai's curriculum explains why attaching a codec to an instruction-tuned LLM is only a starting point. Each stage supplies evidence missing from the preceding one. [Moshi training recipe, §§4.2–4.4][moshi]

| Stage | Supervision and the behavior it can teach |
| --- | --- |
| Text and single-stream audio | Initialize the temporal network from Helium and learn audio on a collection of 7 million hours with automatic transcripts. Interleave text-only batches to retain language ability. Single mixed audio teaches speech modeling but provides weak evidence about who listened during an overlap. |
| Construct two streams | Estimate who spoke when (*diarization*), select a speaker, and use the resulting mask to split the waveform. This cheaply teaches the input format. A binary partition of a mixed signal cannot recover both voices at an overlapping sample. |
| Learn real conversational timing | Fine-tune on about 2,000 hours of Fisher telephone conversations, with the two sides recorded separately. The relative timing of a backchannel, a pause, or overlapping words survives the recording process. |
| Learn the assistant role | Synthesize over 20,000 hours of instruction dialogue with a consistent assistant voice. Kyutai used 170 hours of separately recorded conversational material in developing its multi-stream TTS. Noise, gain, echo and room-response augmentation on the user stream help bridge the gap from curated tracks to a real microphone. |

For an LLM reader, the training loop is recognizable teacher forcing over several aligned streams. A schematic loss, with $$z_{t,k}$$ the target for stream or codebook $$k$$ and $$h_{t,k}$$ its available causal context, is

$$
\mathcal{L} = -\sum_{t,k} w_{t,k}\log p_\theta(z_{t,k}\mid h_{t,k}).
$$

The weights matter. A transcript has many padding positions, and there are several acoustic indices per linguistic one. If every symbol got equal weight, acoustic refinement and padding could dominate word choice. Moshi reweights semantic and acoustic targets and downweights text padding. At deployment the assistant also hears the consequences of its own sampled timing. If it takes the floor early, the user may abandon the rest of a sentence. A held-out next-frame loss cannot tell us how that changed the exchange. [Moshi loss and ablations][moshi] · [Interactive alignment experiments][alignment]

## Other research designs and what they teach

### Learning when to speak

**Voice Activity Projection (VAP, 2022)** isolates the timing problem. Given the conversation so far, it predicts future activity for both speakers in a set of short time bins. Labels come from speech activity in the rest of the recording. Probability mass on different futures can signal a likely speaker change, a hold, or a backchannel. **dGSLM (2022 preprint)** goes a step further. Two Transformer towers with cross-attention learn to generate discrete speech units on the two Fisher channels. Sampled conversations can reproduce overlap and laughter. VAP provides a floor predictor one could plug into a cascade. dGSLM demonstrates that dialogue rhythm can emerge from a generative objective even without text or task instructions. [VAP paper and event definitions][vap] · [dGSLM paper][dgslm]

**Freeze-Omni (2024)** asks how much can be added to a frozen instruction model. A streaming speech encoder and adapter learn to present speech to Qwen2-7B-Instruct. A speech decoder learns to vocalize its outputs. For turn-taking, an acoustic VAD starts a listener and a classifier reads the LLM's hidden state at the end of each chunk. Its labels distinguish more input, an endpoint requiring interruption, and an endpoint that can be ignored. Training includes paired audio/transcripts and synthesized multiround examples derived from the backbone's own answers. The classifier and runtime make the interruption decision inspectable while retaining the original language weights. [Freeze-Omni, §§2–3][freeze]

### Keeping time with an ordinary token sequence

**SyncLLM (2024)** interleaves the speakers' speech units in chunks synchronized to the wall clock. Consecutive identical units can be collapsed, and periodic synchronization tokens preserve how time advanced. The model predicts short chunks ahead to allow for processing delay. Its recipe combines 212,000 hours of synthetic dialogue generated from text with about 2,000 hours of real conversation. The attraction is compatibility with a conventional autoregressive LM. The cost of committing a chunk is that input arriving halfway through cannot rewrite speech already played. [SyncLLM paper and audio examples][syncllm]

**DuplexCascade (2026)** poses a more radical question. How far can a text LLM go if it receives a clock? Streaming ASR flushes partial words at intervals, 0.6 s in the illustrated configuration. Each *micro-turn* lets the LLM emit words or a control token for behaviors such as waiting through hesitation or continuing through a user backchannel. An assistant backchannel can trigger a prerecorded clip. Training transforms 50,000 text dialogues into timed examples by simulating interaction events. The assumption is testable. If ASR maps a doubtful “right?” and an encouraging “right” to the same partial text and timing, the text policy has little evidence left to tell them apart. [DuplexCascade method and ablations][cascade]

The authors varied the flush interval from 0.3 to 1.8 seconds. In their simulation, average turn-taking accuracy peaked at 1.2 seconds, while reply latency increased with the interval. They chose 0.6 seconds as a compromise. A shorter interval gives the model more chances to act, but each decision sees a shorter new speech fragment. This is also why the unit attached to a latency claim matters. Mimi's 80 ms measures a codec frame. DuplexCascade's 600 ms sets how often partial text reaches the dialogue policy. Neither number alone tells you when the user hears a correct answer. [DuplexCascade, Figure 3][cascade] · [Mimi model card][mimi-card]

**Word-level adaptation (Chen et al., November 2026 preprint)** pushes text control to an 80 ms clock. A frozen multimodal *thinker* with trainable adapters emits a text or timing token per frame. A finite-state machine masks illegal transitions. A separately trained *talker* turns the resulting stream into audio. The authors teach the thinker four skills in order. It first learns to read codec input, then place pauses inside its own answer, then converse on two time-aligned tracks, and finally yield or backchannel during overlap. When the input format changes, the previous model's answer distribution provides a distillation target. This gives the new stage an incentive to preserve *what* the model says while learning *when* to say it. The reported 30.5 B200 GPU-hours cover the thinker's adaptation. Data generation, evaluation, and training the speech renderer fall outside that figure. [Training curriculum and compute accounting, §4 and Table 1][word-level]

### Controlling the voice, the interaction, and the tools

**PersonaPlex (NVIDIA, 2026)** keeps Moshi's duplex backbone and adds two distinct conditions, a text role prompt and a voice sample. The training mix gives them meaning. Synthetic assistant and customer-service conversations provide roles, instructions, and task vocabulary. Real Fisher calls supply timing and vocal behaviors that scripted TTS rarely produces spontaneously. At inference the same prompt format can ask for a particular role in a particular voice. Role adherence, speaker similarity, and interruption handling are three separate things to evaluate. [PersonaPlex training report and audio samples][persona]

**Post-training interaction with rewards.** One recorded pause has one observed continuation, although several responses could sound appropriate. A 2026 study samples alternative continuations from Moshi or PersonaPlex for the same two-channel conversation excerpt and updates the policy with GRPO. On within-turn pauses it penalizes substantive speech. On completed turns it rewards shorter response delay. Separate rewards score backchannels and interruptions, and an LLM judge scores content. The ablation is particularly informative. Removing pause examples produced the quickest replies but frequent premature starts. Removing turn-taking examples made the model too reluctant to speak. Measuring latency on completed turns alone would have favored the first failure. [Reward definitions in §3.4 and ablations in Table 3][alignment]

**Extending the clock to vision.** MiniCPM-o 4.5's Omni-Flow aligns vision, listening, and speaking on one timeline, so an event in view can prompt a remark during an ongoing session. Thinking Machines Lab's research preview interleaves 200 ms of input and output. It embeds audio features on input and trains a flow-based head to synthesize output, providing an alternative to predicting a series of discrete codebook indices. A separate reasoning model can work in the background. [MiniCPM-o 4.5][minicpm] · [Interaction Models research preview][tml]

## How models learn to reason and use tools during speech

The train example contains three decisions with different deadlines. The agent can say “I'll check Sunday” as soon as it understands the correction. It can request a search once the date and route are specified. It can quote a fare only after the search returns. Three research systems make different parts of that sequence learnable.

### DuplexSLA learns to emit an action on time

DuplexSLA starts from the 7B-scale Step-Audio 2 mini and places three channels on a 160 ms clock. The user channel carries continuous audio features. The assistant channel produces discrete speech representations. The third channel can emit planning text, interaction labels, and structured tool calls while speech continues. During data preparation, each action gets the timestamp of the evidence that licenses it. A budget of ten action tokens per chunk means a long call can spill into later chunks. Its trigger time, the end of its serialized arguments, and its external execution are three distinct events. [DuplexSLA, §§2–3][duplexsla]

The authors report about 500,000 hours of audio in continued pretraining, combining two-party dialogue and transcription of each side, alongside text examples. Post-training shifts to about 36,000 hours targeting pauses, backchannels, and interruptions and 14,000 hours targeting tool use. Cross-entropy trains the assistant output and the action channel with position-specific masking and weighting. An example can therefore teach the model to continue explaining one topic aloud while emitting a request for a secondary task. A transcript containing only the explanation would give the action head no training target. [Training mixture and objective, Table 2 and §4][duplexsla]

### Realtime-Venus learns when to delegate and when to say the result

Realtime-Venus serializes three streams in one-second units. User observations arrive even during assistant speech. The frontend can emit a private delegation request, and the backend inserts its result as input at a later boundary. In a train search, the fare first becomes available to the model at the boundary carrying the returned search result. Training on a flattened transcript that puts the fare in context earlier would reward an answer the deployed system could only guess. [Realtime-Venus, Figure 6 and §4.3][venus-report]

Only the *Thinker* is updated in this post-training recipe. The acoustic decoder stays fixed. The targets include the listen/speak decision at each second and the assistant's words. Each example's loss is normalized by its supervised weight, so one long answer cannot outweigh many short decisions merely because it has more tokens. The data distinguishes an interruption that changes how an answer should be *delivered* from one that changes the *underlying task*. “A little slower” may preserve the search. “Sunday instead” changes its arguments. [Training objective and trajectory construction, §§4.6 and 6][venus-report]

The harness records which observations were available when a request was made and which assistant audio had played. A result can be ready before there is a good opening to speak. A speech-bearing result counts as delivered only after playback acknowledgment. These distinctions give the model reliable evidence for the next exchange if the user interrupts a second time. [Realtime-Venus harness, Figure 7 and §5][venus-report]

### StepAudio 3 separates reasoning progress from speaking progress

StepAudio 3 Realtime uses two concurrent calls to the **same audio model**. One works through the problem privately. The other formulates short spoken segments from the reasoning available so far and the words already spoken. The scheduler releases segments according to playback progress. Starting immediately lets the model acknowledge a request quickly. Waiting for an initial reasoning prefix gives it more evidence for the first substantive sentence. Once a sentence has been heard, a later correction must be made aloud. [StepAudio 3 Realtime technical report, §6.3][stepaudio]

The training signals span three levels. Midtraining combines streaming transcription, speech activity, and utterance-completeness prediction with over 10,000 hours of synthetic duplex interaction. Post-training targets pauses, interruptions, acknowledgments, and background speech. For tool use, targeted dialogues and multi-step agent trajectories teach clarification, updates while work is pending, and reporting a result grounded in a tool response. “I’m checking the fare” and “the fare is £42” can be equally fluent sentences. Only the second requires the backend to have supplied a price. [Duplex and agent training, §§5.3 and 7.3][stepaudio]

## How to evaluate timing and task success

A quick experiment is to record the same assistant explanation three times. Inject “mm-hm,” “wait, Sunday,” and a background voice at the same point in each playback. Repeat with the user pausing halfway through an unfinished sentence. Keep separate tracks for the incoming mic and the audio actually played, plus timestamps for ASR revisions, policy events, tool requests, results, and final database state. In a black-box API, device recordings still expose much of the behavior. The missing internal events limit which component can be blamed.

| Question | Measurement |
| --- | --- |
| Does it take the floor appropriately? | Measure the signed gap from the end of user speech to the start of audible assistant speech. Negative means overlap. Report premature starts *inside* held turns separately from the median and tail latency of valid replies. |
| Does it handle overlap selectively? | On genuine interruptions, measure the fraction honored and the time from user onset to actual playout stop. Include only trials where the assistant was speaking at onset. On backchannels and background speech, measure the false-stop rate. Score whether the next answer uses the correction. |
| Is the speech intelligible and expressive? | Score critical names, dates, and numbers against what was spoken. Use word error rate for transcripts and listener judgments for prosody and naturalness. A correct transcript of a sarcastic “great” can still miss the meaning. |
| Does the agent complete the task? | Check tool arguments, committed state, and what the user heard. In the train example the Sunday itinerary, the reported fare, and any actual booking must agree. Track time to the first **useful** answer as well as time to the first sound. |

Three benchmarks make good companions. **Full-Duplex-Bench** isolates pauses, backchannels, turn-taking, and interruption using controlled stimuli. **Full-Duplex-Bench v2** adds an automated examiner, multi-turn corrections, entity tracking, and different pacing conditions. **τ-Voice** tests grounded tasks with a simulated voice user, including realistic accents and noise. Across its 278 tasks, the paper reported 31–51% clean-audio pass@1 for the voice agents it tested and 26–38% in its realistic setting. Those figures describe that evaluation cohort. They illustrate why a smooth handoff in one audio clip is weak evidence for reliable task completion. [Full-Duplex-Bench][fdb] · [Full-Duplex-Bench v2][fdb2] · [τ-Voice, ICML 2026][tau]

For a shared room, a fourth question comes first. *Who was being asked?* **Duplex-MPE** pairs explicit and implicit versions of the same request across 2,000 scenarios involving three or four people and an assistant. It separately scores starting an answer, getting it right, staying quiet, and stopping when a person resolves the request. This exposes a failure that two-speaker data hides. An agent can transcribe everyone perfectly and still answer a question meant for someone else. [Duplex-MPE paper][mpe]

For an apples-to-apples study, fix the endpoint settings, model version, transport, injected cue, playback device, and tool latency. Report both misses and false alarms. Open-loop replay asks how systems respond to identical evidence. A live human or closed-loop simulator also tests how an assistant's timing changes what the other person says next. Use both when comparing a pipeline with a native model. [GPT-Live evaluation guide][gpt-eval] · [Duplex systems audit][audit]

## A reading and listening route

1. **Learn to hear a turn.** Listen to a few VAP examples and try to predict who takes the floor at a pause. Then listen for the difference between the user's “okay” as acknowledgment and as a new turn in the PersonaPlex examples. [VAP demonstrations][vap-demo] · [PersonaPlex demonstrations][persona]
2. **Reconstruct one forward pass.** With Moshi §3.4 and the reference code open, identify which stream the microphone supplies, which stream the sampler supplies, and how many temporal steps represent a second. Then read §4 and assign each dataset to the behavior it supervises. [Moshi paper][moshi] · [Reference code][moshi-code]
3. **Replace one design choice.** Read DuplexCascade's Figure 1 next to Moshi's architecture. Trace the two versions of “right” through both systems. Mark the first point where pitch, timing, and word identity are available together. [DuplexCascade][cascade]
4. **Follow a correction all the way to a tool.** Read the GPT-Live deployment report next to the Realtime-Venus delegation diagram. For the Saturday-to-Sunday example, mark when the first result becomes stale, when the corrected fare becomes known, and when the user actually hears it. Then choose a benchmark that can observe each failure. [GPT-Live serving design][gpt-engineering] · [Realtime-Venus][venus] · [τ-Voice][tau]

[stivers]: https://pmc.ncbi.nlm.nih.gov/articles/PMC2705608/
[moshi-code]: https://github.com/kyutai-labs/moshi
[gpt-engineering]: https://openai.com/index/continuous-voice-interaction-with-gpt-live/
[audit]: https://github.com/MM-Speech/DuplexSurvey
[livekit]: https://docs.livekit.io/agents/logic/turns/tuning/
[livekit-adaptive]: https://docs.livekit.io/agents/logic/turns/adaptive-interruption-handling/
[freeze]: https://arxiv.org/abs/2411.00774
[gpt-api]: https://developers.openai.com/api/docs/guides/live
[gpt-card]: https://deploymentsafety.openai.com/gpt-live
[gpt-card-11]: https://deploymentsafety.openai.com/gpt-live-1-1
[muse-product]: https://about.fb.com/news/2026/11/introducing-muse-ai-voice-expressive-avatars/
[muse-tech]: https://research.meta.ai/blog/bringing-your-muse-to-life
[gemini]: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-8-live-gemini-3-8-live-extended-thinking/
[gemini-api]: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/live-api
[doubao]: https://seed.bytedance.com/en/blog/introducing-seed-full-duplex-speech-llm-attentive-listening-robust-interference-suppression-enabling-more-natural-interaction
[seeduplex]: https://seed.bytedance.com/en/seeduplex
[nova]: https://www.amazon.science/publications/amazon-nova-sonic-technical-report-and-model-card
[google-duplex]: https://research.google/blog/how-google-duplex-evolved-to-also-call-businesses-for-you-in-gemini/
[sesame]: https://www.sesame.com/journal/crossing-the-uncanny-valley-of-voice
[webrtc-audio]: https://www.rfc-editor.org/rfc/rfc7874
[neteq]: https://webrtc.googlesource.com/src/+/ba84c3bc7edaaa4ebdef997fec009dfa116a5ba3/modules/audio_coding/neteq/g3doc/index.md
[vap]: https://arxiv.org/abs/2205.09812
[realtime-events]: https://developers.openai.com/api/docs/guides/realtime-conversations
[venus]: https://realtime-venus.github.io/
[venus-report]: https://arxiv.org/html/2609.13814v3
[cascade]: https://arxiv.org/html/2603.09180v1
[moshi]: https://arxiv.org/html/2410.00037v2
[mimi-card]: https://huggingface.co/kyutai/mimi
[alignment]: https://arxiv.org/html/2606.11167v1
[dgslm]: https://arxiv.org/abs/2203.16502
[syncllm]: https://arxiv.org/abs/2409.15594
[word-level]: https://arxiv.org/html/2611.14774v1
[persona]: https://research.nvidia.com/labs/adlr/personaplex/
[minicpm]: https://arxiv.org/abs/2604.27393
[tml]: https://thinkingmachines.ai/blog/interaction-models/
[duplexsla]: https://arxiv.org/html/2605.20755v1
[stepaudio]: https://arxiv.org/html/2609.14005v2
[fdb]: https://arxiv.org/abs/2503.04721
[fdb2]: https://arxiv.org/abs/2510.07838
[tau]: https://proceedings.mlr.press/v306/ray26a.html
[mpe]: https://arxiv.org/abs/2609.31948
[gpt-eval]: https://developers.openai.com/cookbook/examples/audio/voice_agent_evaluation
[vap-demo]: https://erikekstedt.github.io/VAP-pages/
