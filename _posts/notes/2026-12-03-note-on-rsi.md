---
layout: post
title: "Notes on RSI"
date: 2026-12-03
categories: [Notes]
tags: [llm, rsi]
math: true
mermaid: true
---

A calendar agent handles ordinary bookings but creates a duplicate when someone changes the time zone. A team could fix the tool wrapper, train the model on successful repairs, or ask a researcher agent to discover which intervention works. All three might improve the calendar score. Only the last one even tests who can do the research, and a successful researcher can still be the same frozen model in every round.

I use **recursive self-improvement (RSI)** here for the question *how does the result of one improvement round help produce the next improvement?* Papers use the term at different strengths. Three observations help read the claims:

- **A model produced training material.** An earlier model wrote examples for a successor. This establishes where the data came from. A fixed teacher and a fixed recipe are sufficient.
- **Feedback changed the training process.** The student's errors determined what the teacher generated, selected, or scored next. The teacher can stay frozen while the curriculum adapts.
- **The improved system became an improver.** An accepted successor took over part of the next round's research. To find out whether it became *better at improving*, give the old and new researchers the same starting student, budget, and unseen research problem.

As of December 2026, foundation labs have documented the first two patterns in considerable detail. The third has direct, smaller-scale demonstrations. For a team that already fine-tunes models, data is a promising entry point when a trustworthy check can be reused across many attempts. The difficult part is deciding which examples will teach a particular student something it can use elsewhere. [OpenAI's data disclosure][terra] · [Anthropic's automated research experiment][aar] · [Sakana AI's two-round experiment][mass] · [DataSense-Bench][datasense]

## What changes between rounds?

The paradigms overlap. A model can generate a curriculum and then update its weights on it. The useful distinction is which decision the improvement process is allowed to change. Here is one round of each design, followed by what survives into the next.

| What can change | How one round works | What the next round inherits |
| --- | --- | --- |
| **Agent harness** | Keep the LLM frozen. Try edits to its prompts, memory, tools, or control flow. In **RRSI**, a critic screens for edits specific to the benchmark and a pruner removes changes whose benefit does not justify their cost. | The selected harness. The same model can now do a better job because it gets different context or can use a tool differently. [RRSI][rrsi] |
| **Training tasks and curriculum** | A proposer writes tasks, a solver attempts them, and a checker scores the attempts. In **Skill Self-Play**, those attempts influence which sorts of tasks the proposer should write next. | An updated solver and proposer, plus reusable instructions for constructing tasks. We walk through this loop below. [Skill Self-Play, §3][skillsp] |
| **The model that does the improving** | In **MASS**, copies of the same model design a team workflow, execute it, and judge the result. The team searches for a better workflow with weights fixed, then trains on selected executions. | The new checkpoint returns as worker, workflow designer, and judge. After two rounds it won 69.9% of comparisons against the base under external judges on three held-out synthetic research tasks. Transfer was uneven. [MASS, Table 1][mass] |
| **The learning algorithm** | Give an agent candidate update rules to edit. Train fresh learners with each proposal and use their game performance to select the rule. DeepMind applied **AlphaEvolve** to how game-playing algorithms weight the consequences of past decisions. | An algorithm that can train future learners. The search objective and evaluation games still come from the researchers. [DeepMind's algorithm-discovery study][evolve] |

A system can also leave the choice of intervention to the agent. **RSI-Env** lets an agent edit its harness, design data, or train a checkpoint. A separate host evaluates and versions the candidates. In its *Self* condition the accepted model and harness take over the research record. One run improved GPQA Diamond from 65.2% to 73.2% through a harness change alone. A higher agent score can therefore be real even when the underlying weights have learned nothing new. [RSI-Env, §4][rsienv]

## Inside a data improvement loop

For the calendar agent, a training episode can include the user's request, the starting calendar, the sequence of actions the agent takes, and a check on the final state. Each is a different place to intervene. A realistic request exercises understanding. A starting calendar with an existing meeting makes duplicates possible. A corrected action sequence demonstrates a repair. A final-state check lets the agent discover a repair for itself.

```mermaid
flowchart LR
    A[Current student] --> B[Attempts on development tasks]
    B --> C[Choose tasks or revise the checker]
    C --> D[Generate and score fresh attempts]
    D --> E[Train a candidate student]
    E --> F[Evaluate the candidate]
    F -->|Accepted student| A
    F -->|Remaining failures| C
```

### Start with a fixed task and checker

Suppose the student handles a time-zone correction correctly on one attempt in five. Run it several times, check the final calendar, and train on the successful attempts. For a fixed task $$x$$, if the student samples a trajectory $$y$$ from $$\pi_t$$ and the checker accepts it with probability $$v(x,y)$$, the distribution of retained trajectories is

$$
q_t(y\mid x) = \frac{\pi_t(y\mid x)\,v(x,y)}{\mathbb{E}_{y'\sim\pi_t(\cdot\mid x)}[v(x,y')]}.
$$

This assumes at least some attempts can pass. The checker concentrates training on a behavior the student already produces occasionally. If every attempt fails, filtering gives an empty dataset. The classic **STaR** recipe gives the model the known answer as a hint on failed problems. It tries the reasoning again and trains on accepted rationales with the hint removed from the student's input. Both approaches depend on information beyond the student's first guess. [STaR][star]

The same environment supports different training methods. With **supervised fine-tuning**, a successful or corrected trace is the target to imitate. With **reinforcement learning**, the current student takes new actions and the checker rewards the outcome. With **on-policy distillation**, the student generates a continuation and a teacher scores tokens along the path the student actually took. This distinction matters if the duplicate has *already* been created. A pristine demonstration may never visit the state where the student needs to recover. [Anthropic's supervised training study][claude] · [GLM-5, §§3.4–3.5][glm5]

### Then let the student change what it practices

The Qwen application team's **Skill Self-Play** is a concrete 2026 design for this step. Its proposer receives a reusable skill for constructing a family of tasks. It writes both a problem that the solver sees and a hidden verification contract, such as a set of tests. Multiple solver attempts estimate the success rate. Among valid tasks, the proposer gets most credit near a 50% solve rate. Easy tasks offer little practice, and tasks nobody can solve offer little usable feedback. The system also generates open-ended proposals to explore beyond the current skill library. [Skill Self-Play, §§3.1–3.3][skillsp]

There are two feedback paths. A stronger solver changes which tasks count as moderately difficult. Separately, execution feedback helps revise the skills used to generate future tasks. Both paths need a validity check because a broken problem can make a competent solver look challenged. In the calendar example, a useful escalation after mastering simple edits would be a recurring meeting whose single occurrence moves across time zones. The calendar is an illustrative example. Qwen evaluated the method on tool use and reasoning. [Skill Self-Play, §§3.2–3.4][skillsp]

## What foundation-model teams have demonstrated

### OpenAI — an earlier model supplies data for a successor

OpenAI's training disclosure names **GPT-5.4 and GPT-5.5** as synthetic-data producers for **GPT-6.1 Terra**. That establishes a producer–student relationship. The disclosure gives no controlled comparison from which to estimate the value of either producer or whether Terra later improved the generation recipe. [Training-content summary, §2.5][terra]

**GPT-Red** documents a stronger feedback link. OpenAI trained a specialist model against a population of defenders, then used examples from the trained specialist in GPT-5.6's robustness training. A changing population of models supplies new challenges, and the resulting data reaches a named production release. OpenAI reported roughly one-sixth as many failures on its hardest direct prompt-injection benchmark for GPT-5.6 Sol as for its best production model four months earlier. Several things changed between those releases, so that ratio measures the overall release improvement. [OpenAI's GPT-Red report][gptred]

### Anthropic — improve a target answer, then search for a better recipe

In **Teaching Claude Why**, Claude drafted advice for a user facing a difficult choice. It then received the transcript and a relevant passage from Anthropic's constitution and rewrote the answer. The revised answer became the training target. The model supplied a draft and a correction. People supplied the principles it could consult while correcting the draft. Removing the final rewrite raised the measured misalignment rate from about **1% to 19%** in the Sonnet 4 ablation. Anthropic reports using the broader techniques in production beginning with Opus 4.5. The numerical comparison belongs to the Sonnet experiment. [Training procedure, ablation, and production scope][claude]

Anthropic's **automated alignment researcher** closes a different loop. A Claude researcher proposed a data or training intervention, trained a target model, inspected the benchmark feedback, and decided what to try next. In a frontier-scale experiment, **Sonnet 5 tried more than 50 interventions on an early Opus 4.8 checkpoint in 60 hours**. The winning recipe used just over 2,000 training examples. The researcher saw the consequences of its earlier choices and changed its next proposal. Sonnet remained the researcher throughout. The released Opus model served as a comparison for this experiment on an early checkpoint. [Frontier-checkpoint experiment][aar-frontier] · [Methods and held-out evaluations][aar]

### Z.ai — improve the environment that supplies the reward

For **GLM-5.3**, research agents turned patterns from real work into executable, multi-step tasks. Another agent attempted each task to test solvability. The team generated verifiers without exposing the reference solution to the verifier author, then used solver trajectories to find cases in which the checker rewarded incomplete work. It tested the checkers against known solutions, doing nothing, and unfinished states. Z.ai describes meaningful human involvement in this pipeline. [GLM-5.3 release report, environment scaling][glm53]

Here the most useful training artifact can be a *revised test*. A calendar checker that asks only “does an event exist at the new time?” rewards creating a duplicate. A trajectory that passes that test while leaving the original meeting untouched reveals exactly which assertion is missing. Checking the original event's identity repairs the reward for **every future attempt** on that task. A model-written failure can improve training even if nobody ever imitates it.

The earlier **GLM-5** report shows a complementary use of model-generated data. Later training stages can erode skills from earlier ones. Earlier stage checkpoints serve as teachers on their respective prompts, the current student samples continuations, and the teacher and student token probabilities provide a distillation signal. This uses the model family's own history to preserve skills and has a different purpose from generating new environments. [GLM-5, §3.5][glm5]

## When is data the easiest place to start?

**If a team can train a student and cheaply check a consequential outcome, data is often the easiest intervention to isolate.** The same calendar simulator can score many corrections while the optimizer and serving code stay fixed. For a team limited to a hosted model API, a tool-wrapper fix that updates the original event may be cheaper still. And if a reviewer must judge every answer personally, generating more examples merely moves the bottleneck to review.

Two 2026 results put a bound on the claim. **DataSense-Bench** had agents rank groups of training trajectories and then actually fine-tuned on those groups. On multi-turn tool use, their first choices beat random selection by 0.35–1.78 percentage points. On terminal tasks some first choices underperformed random. **RSIBench-Data** allowed researchers to revise the strategy after training. Across four agents and six benchmarks, 58.33% of settings improved on the first valid attempt, but 78.26% of searches that continued past their best score ended below that peak. Checkpoint selection and official scoring also used the same task subset. These experiments show why the last researcher proposal, its best development score, and a fresh test result are three different measurements. [DataSense-Bench, Table 1][datasense] · [RSIBench-Data, §5 and limitations][rsidata]

**The comparison I would run.** Split off entire calendar scenario families before generating data. Start each arm from the same checkpoint, retain the same original examples, and match training steps, rollout budget, and model-selection rules.

| Training arm | What changes between rounds? | What the comparison measures |
| --- | --- | --- |
| Original mixture | Resample existing examples under the same training budget. | The gain available from additional training alone. |
| Fixed synthetic expansion | Generate the full synthetic pool from the initial student's failures. Draw each round's batch from that pool. | Whether targeted synthetic examples help beyond more training on the original mixture. |
| Adaptive synthetic expansion | Use the same generation recipe, but refresh each batch using the latest student's development failures. | Whether access to *current* failures pays for regenerating the curriculum. |

Evaluate all arms on the untouched families and on routine bookings. Report the change in correct final calendars and duplicate rate, alongside the cost of generation, checking, and training. If refreshing the data wins, the result supports an adaptive curriculum even with a fixed researcher. If the researcher itself was updated, run a separate experiment. Give the original and updated researchers identical fresh students and equal budgets. Evaluate both resulting students on unseen cases. The difference tests whether the system got better at *finding* useful training data.

[star]: https://arxiv.org/abs/2203.14465
[mass]: https://pub.sakana.ai/mass/
[rrsi]: https://arxiv.org/abs/2609.24972
[skillsp]: https://arxiv.org/html/2607.22529v1
[evolve]: https://arxiv.org/abs/2602.16928
[rsienv]: https://arxiv.org/abs/2611.01736
[terra]: https://cdn.openai.com/pdf/gpt-6-1-terra-eu-ai-act-public-summary-of-training-content.pdf#page=6
[gptred]: https://openai.com/index/unlocking-self-improvement-gpt-red/
[claude]: https://alignment.anthropic.com/2026/teaching-claude-why/
[aar]: https://alignment.anthropic.com/2026/automated-alignment-researchers/
[aar-frontier]: https://www.anthropic.com/research/automated-researchers-mitigate-alignment-failures
[glm53]: https://z.ai/blog/glm-5.3
[glm5]: https://arxiv.org/html/2602.15763v1
[rsidata]: https://arxiv.org/html/2607.25886v1
[datasense]: https://arxiv.org/html/2610.12190v1
