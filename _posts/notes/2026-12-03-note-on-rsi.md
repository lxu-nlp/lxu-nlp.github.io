---
layout: post
title: "Notes on RSI"
date: 2026-12-03
categories: [Notes]
tags: [llm, rsi]
math: true
mermaid: true
---

A model writes ten thousand training examples for its successor. That establishes something useful about the origin of the data. To establish **recursive self-improvement (RSI)**, ask what changes the *next* ten thousand examples. Did the successor's failures change which problems were proposed? Did it become a better teacher or verifier? Did an improved agent take charge of the next training run? These are different claims, and the 2026 literature gives evidence for each at different scales.

**My reading of the evidence through December 3, 2026:** data is a practical place to introduce feedback into an existing training pipeline, especially when the team can cheaply check an outcome. OpenAI, Anthropic, and Z.ai describe concrete uses in released models. The stronger claim that a model can reliably choose the data that will improve its successor is much less settled. A model can be excellent at producing plausible examples and surprisingly poor at predicting which ones another model will learn from. [OpenAI's training disclosure][terra] · [Anthropic's training study][claude] · [Z.ai's interim report, pp. 27–28][zai] · [DataSense-Bench][datasense]

## The 2026 paradigms

A useful way to read an RSI paper is to identify **what persists after one round**, **who judges it**, and **who runs the next round**. More sampling or self-critique can improve today's answer. A reusable procedure, a changed training distribution, or a new checkpoint can improve tomorrow's answers. Recursion becomes a stronger claim when the improved system also performs some of tomorrow's improvement work.

| What changes | Representative 2026 work | What carries forward |
| --- | --- | --- |
| **Model weights** | Sakana AI's **MASS** searches for a productive multi-agent workflow, selects executions using its own evaluator, and trains the shared model on them. | The updated weights return in all three roles of executor, workflow optimizer, and evaluator. This tests whether a better solver also becomes a better improver. [MASS][mass] |
| **Agent harness** | **RRSI** proposes changes to the prompts, tools, memory, or control flow around a frozen LM. A critic screens edits tied to the benchmark, and a pruning step removes changes that add cost without enough benefit. | The next agent inherits the selected harness. A gain can come from a better context or tool policy with identical model weights. [RRSI][rrsi] |
| **Data and curriculum** | The Qwen application team's **Skill Self-Play** uses a proposer, a solver, and a library of skills for constructing verifiable tasks. | Solver rollouts determine which problems are worth generating next. Both policies and the library can change. [Skill Self-Play][skillsp] |
| **Learning algorithm** | Google DeepMind uses **AlphaEvolve** to search over update rules for multi-agent learning, including how a game-playing learner weights regret from past decisions. | The discovered algorithm can train fresh agents. Its benefit is tested by running those learners. The experiment establishes algorithm discovery, with a human-defined objective and evaluation. [DeepMind paper][evolve] |
| **Combined research loop** | In November's **RSI-Env**, an agent can change the harness, construct data, or train the model. An independent host handles evaluation and versioning. | In the *Self* condition, the accepted model–harness pair inherits the research record and takes over the next round. A fixed external teacher is a comparison condition. [RSI-Env][rsienv] |

Two results calibrate how far to take these claims. MASS completed two rounds. On three held-out synthetic research tasks, the second-generation model won 69.9% of comparisons against the base under external model judges. Transfer varied across domains. RSI-Env gives an especially useful attribution result: one open-ended run raised GPQA Diamond accuracy from 65.2% to 73.2% through a **harness-only** change. A separate knowledge-directed run raised SimpleQA from 82% to 88% across updates while GPQA Diamond fell to 53%. The identity of the changed component and the choice of regression tests materially change the interpretation. [MASS results][mass] · [RSI-Env, §4][rsienv]

## Where data enters the loop

“Generate better data” can mean changing the **question**, the **experience the learner sees**, or the **signal that scores the experience**. Consider a calendar agent that schedules a meeting correctly until the user changes the time zone halfway through. A synthetic transcript ending in “I've updated it” is easy to produce. A starting calendar, a sequence of user edits, and an independently computed final calendar give the trainer a way to distinguish a real fix from a convincing acknowledgment.

```mermaid
flowchart TD
    A[Current checkpoint] --> B[Attempts on development tasks]
    B --> C[Diagnose failures and coverage gaps]
    C --> D[Select or generate tasks and targets]
    D --> E[Check against a rubric or environment]
    E --> F[Train a candidate checkpoint]
    F --> G[Compare on fresh validation cases]
    G -->|Accepted checkpoint| A
    G -->|Unresolved errors| C
```

### How a model can learn from its own samples

Suppose the current policy $$\pi_t$$ solves the calendar problem once in five attempts. Sampling more attempts gives a checker more opportunities to find a successful one. If $$v(x,y)$$ is the probability that the checker accepts answer $$y$$ for task $$x$$, the distribution of retained answers is

$$
q_t(y\mid x) \propto \pi_t(y\mid x)\,v(x,y).
$$

Fine-tuning on retained answers can make a successful behavior available in a single attempt that previously needed several tries. The checker supplies the extra information. If it accepts every answer equally often, selection leaves the distribution unchanged. If it accepts duplicate meetings, training can amplify that error too. The classic **STaR** loop used known final answers to filter model-written reasoning and retried failed questions with the correct answer supplied as a hint. Modern data loops also choose *which tasks* to generate and *how to check* them. [STaR, 2022][star]

### Three choices in a data pipeline

1. **Choose what to practice.** A proposer can author a new environment, vary the starting state of an existing task, or change the sampling weights on existing data. In Skill Self-Play, a task includes a prompt and a hidden verification contract. The system checks validity and estimates difficulty from multiple solver attempts. It mixes skill-conditioned proposals with open-ended exploration, and uses execution feedback to revise the skills themselves. As the solver masters a task family, the evidence used to construct the next curriculum changes. A consensus check can improve consistency, although solvers that share a misconception can still agree on a wrong answer. [Skill Self-Play, §§3.2–3.4][skillsp]
2. **Choose what to learn from an attempt.** For supervised fine-tuning, a verified successful trace or a teacher's corrected response can become the target. For RL, keep the task and its outcome checker and sample new actions from the current policy. For on-policy distillation, the student generates the prefix and a teacher supplies token-level feedback on the states the student actually visits. The same calendar episode can thus train imitation of a repair, exploration of several repairs, or recovery after the student's own mistaken tool call. [Anthropic's supervised-data experiments][claude] · [GLM-5, §§3.4–3.5][glm5]
3. **Decide which evidence can overrule the generator.** Calendar state can settle the final time. A written policy or human reviewer may be needed to decide whether the agent should have asked for clarification. These checks serve different purposes. A generated answer that satisfies a generated rubric is only as informative as the rubric's connection to the real task. Keep the seed cases, the checker version, and the rejected examples so that a rising acceptance rate can be traced to a better solver, an easier curriculum, or a more permissive judge. [Z.ai on environment and verifier construction][zai] · [Data-centric research benchmark][rsidata]

## What foundation-model teams actually use

### OpenAI — earlier models as data producers

OpenAI's public training-content summary for **GPT-6.1 Terra** identifies **GPT-5.4 and GPT-5.5** among the models that generated synthetic data for it. The disclosure also describes specialized models used for targeted objectives where data is scarce. This gives a named producer–successor relationship. It leaves the mixture fractions, acceptance rules, and effect of each generator on Terra's final performance open. [GPT-6.1 Terra training summary, §2.5][terra]

OpenAI's **GPT-Red** report gives a more concrete production example. The team used progressively stronger internal models to produce robustness training cases for successive GPT releases. It explicitly identifies GPT-Red-generated examples in the training of GPT-5.6. OpenAI reports that GPT-5.6 Sol had roughly one-sixth as many failures on its hardest direct prompt-injection benchmark as its best production model four months earlier. The team also checked ordinary capability and unnecessary refusal, since a model that declines everything can look robust. This is a comparison across releases with other changes in play. The report establishes the use of the data more directly than it establishes the fraction of the gain attributable to that data. [OpenAI's production training report][gptred]

### Anthropic — revising the target answer

Anthropic's **Teaching Claude Why** starts with a data-coverage failure. Much of Claude 4's helpfulness and harmlessness training took the form of chat. Audits exposed problems in settings where the model could act over time. One intervention generated discussions of Claude's constitution in the style of pretraining documents. Another generated advice dialogues in which a user faces a difficult choice. In the latter pipeline, Claude drafted a response, reread the transcript with the relevant constitutional passage, then rewrote the response used as the training target. Human-authored principles supplied a reference outside the model's own preferences. [Anthropic's study][claude] · [Claude's constitution and its use in training][constitution]

The most informative comparison held the task family fixed and removed the final rewrite. In the Sonnet 4 experiment, the reported misalignment rate across three evaluation scenarios rose from about **1% to 19%**. Removing the prompt rewrite had a much smaller effect. That points to a specific intervention worth testing in another domain: give the teacher access to the authoritative rule when correcting an answer, then measure whether the student applies it in a different situation. Anthropic says the broader techniques were used in production beginning with Opus 4.5. The 1% and 19% figures belong to the controlled Sonnet experiment. The 2026 report describes training work spanning earlier releases. [Method, ablations, and production scope][claude]

### Z.ai / GLM — generating environments and repairing the verifier

Z.ai's 2026 interim report describes one model generating material and another reviewing and testing it. The team reports combining rule checks, execution results, model review, and human spot checks, and using the resulting data across pretraining, midtraining, and post-training. Its **GLM-5.3** example makes the environment loop concrete. Research agents turn recurring work patterns into runnable multi-step tasks. Other agents try the tasks to check solvability. Verifiers are authored without seeing the reference solution, and solver attempts reveal ways a nominally passing answer can miss the goal. Those attempts become evidence for revising the verifier. [Z.ai interim report, pp. 27–28][zai]

In the calendar example, a first verifier might check only that *some* event exists at the new time. A solver that creates a duplicate would pass. The trace tells the team to check the original event's identity and the absence of a duplicate. Improving that one verifier changes the reward for every subsequent rollout on this task family. This illustrates why a failed or spuriously successful attempt can be more valuable as **data about the test** than as an answer to imitate.

The **GLM-5 technical report** describes a second use of the model family's own experience. Sequential RL stages can erode a skill learned earlier. In final on-policy cross-stage distillation, earlier stage checkpoints serve as teachers, prompts come from their respective training sets, and the student samples continuations. The difference between teacher and student token log-probabilities supplies the training signal on those continuations. Here the feedback preserves earlier capabilities as the training distribution changes. Z.ai gives a concrete optimizer and teacher lineage for this mechanism. [GLM-5 technical report, §3.5][glm5]

## Is data the easier real-world entry point?

**For a team that already trains a model and can check its outputs, often yes.** The team can hold the optimizer, model architecture, and serving harness fixed and change one dataset component at a time. The economics are particularly favorable when one checker can score many independently generated tasks. For a team using a closed model through an API with no weight-update path, a prompt, retrieval, or tool-policy edit usually has a shorter route to deployment. Data still helps that team find failures and compare harness versions. For open-ended tasks with contested judgments, expert review can remain the dominant cost whichever component changes.

Two 2026 studies tested the difficult part of this hypothesis directly:

- **RSIBench-Data** (Evolvent AI and NUS) fixes the base model and LoRA fine-tuning interface. Four frontier agents designed data strategies across six benchmarks. In **58.33% of settings**, a later strategy beat the first valid attempt. Among searches that continued past their best observed score, **78.26%** finished below that peak. The authors also note that checkpoint selection and official scoring reused the same task subset. The experiment shows that an agent can discover better training data within a search. Fresh environments alone cannot establish transfer to unseen tasks. [RSIBench-Data, §§4–6 and limitations][rsidata]
- **DataSense-Bench** isolates selection even further. Agents inspected a pool of trajectories and ranked equal-sized subsets by the benefit they expected after fine-tuning. The researchers actually trained on the subsets. Gains over random selection were modest, and the agents did not rank subsets reliably across both terminal tasks and tool use. A trace may be correct, difficult, and informative to a reviewer while teaching little to a particular checkpoint. [DataSense-Bench][datasense]

**A comparison I would run.** For the calendar case, hold out entire families of calendar scenarios before generation, including some with mid-conversation corrections. Keep a separate development set for choosing the next batch. Starting from the same checkpoint, compare three training arms under matched token and rollout budgets: the original mixture, a one-time synthetic expansion, and a mixture refreshed from each round's development failures. Keep the same real seed data in all three. Score final calendar state, unnecessary clarification, and regressions on routine bookings. Use fresh families for the final comparison and record generation, verification, and training cost per additional correctly completed booking.

The difference between the second and third arms estimates the value of **closing the feedback loop** beyond the value of buying more synthetic examples. If the fixed expansion wins at the same cost, use it. If adaptation wins on unseen families, the next question is *which step earned the gain* — proposing more relevant tasks, correcting demonstrations, or repairing a misleading reward. Those are three different investments, even when all three are called RSI.

[star]: https://arxiv.org/abs/2203.14465
[mass]: https://pub.sakana.ai/mass/
[rrsi]: https://arxiv.org/abs/2609.24972
[skillsp]: https://arxiv.org/html/2607.22529v1
[evolve]: https://arxiv.org/abs/2602.16928
[rsienv]: https://arxiv.org/abs/2611.01736
[terra]: https://cdn.openai.com/pdf/gpt-6-1-terra-eu-ai-act-public-summary-of-training-content.pdf#page=6
[gptred]: https://openai.com/index/unlocking-self-improvement-gpt-red/
[claude]: https://alignment.anthropic.com/2026/teaching-claude-why/
[constitution]: https://www.anthropic.com/news/claude-new-constitution
[zai]: https://www.hkexnews.hk/listedco/listconews/sehk/2026/0924/2026092401583.pdf#page=27
[glm5]: https://arxiv.org/html/2602.15763v1
[rsidata]: https://arxiv.org/html/2607.25886v1
[datasense]: https://arxiv.org/abs/2610.12190
