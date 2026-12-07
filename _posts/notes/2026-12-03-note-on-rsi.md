---
layout: post
title: "Notes on RSI"
date: 2026-12-03
last_modified_at: 2026-12-07
categories: [Notes]
tags: [llm, rsi]
---

A simulated customer asks an agent to cancel a booking. Several bookings fit the request. If the agent guesses the right one, should it get credit? In **EnvOpt**, the first version of the scoring program would reward that guess. A review agent caught the problem before training. Fixing the scorer changed what *every subsequent attempt* would teach the model. [EnvOpt, Figure 12][envopt-case]

In that experiment, a model's mistakes help determine what it practices next. Some teams go a step further with **recursive self-improvement (RSI)** and give the updated system responsibility for improving its successor. Two questions help distinguish the experiments. **What does round two inherit? Who decides what to try in round two?** [EnvOpt, §3][envopt] · [RSI-Env, §3][rsienv] · [Inherent Laboratories' December 4 research post][editor]

## EnvOpt trains a student on the mistakes it is making now

In their December 3 paper revision, researchers from Fudan, Microsoft, Shanghai Jiao Tong, and Harvard describe two agents with different jobs. A Qwen **student** learns to use tools. A separate **data agent** reads its attempts and builds practice environments for it. Here is how one round works. [EnvOpt paper][envopt] · [Team's implementation][envopt-code]

1. **Choose a behavior to teach.** The data agent reads the student's tool calls and their results on public validation tasks. It identifies a failure and specifies the behavior a new training exercise should elicit. In the booking exercise, the agent should establish which reservation the customer means *before* taking action.
2. **Build and test the exercise.** A builder writes a simulated service, a task with a starting state, and a program that scores the attempt. The student tries it. A separate reviewer inspects the code and the trial runs. In the booking example, the first repair required the agent to clarify, but insisted on a literal question mark. After another review, the scorer accepted natural phrasing and checked that the agent clarified, retrieved the invoice, canceled the intended booking, and issued exactly one refund to the original card. [Booking example, Figure 12][envopt-case]
3. **Update the student.** A fixed training service runs the student several times on each accepted task. Reinforcement learning uses differences in reward among those attempts to update the student's weights. If every attempt earns the same reward, that group offers no signal about which behavior to favor. [Training procedure][envopt-code] · [EnvOpt, Appendix D][envopt]
4. **Choose the next batch.** The data agent compares the behavior it wanted to teach with the training rewards and the updated student's development runs. It can repair an exercise, reuse it, or target another failure. The student keeps its new weights. The data agent keeps the environments and experiment record. The researchers reserve the private splits for the final evaluation. [EnvOpt, §§4–5][envopt]

The team compared this with generating 1,000 tasks once from the starting student's behavior. With Qwen3-4B, the initial model averaged **22.08%**, training on the fixed pool gave **22.10%**, and EnvOpt reached **38.30%** with a budget of 96 tasks per round for ten rounds. These are averages over the held-out splits of three tool-use benchmarks, with a separate training run for each. The result measures the whole process of diagnosing errors, checking the exercises, and refreshing the data. The same researcher model chose the exercises throughout. [Results and baselines, Table 1][envopt-table]

Other teams make different decisions at this step. Alibaba's **Qwen** team rewards its task proposer most for valid problems that the current solver gets right about half the time. As the solver improves, the proposer has to find harder problems to earn the same reward. For **GLM-5.3**, Z.ai used agents to write scoring programs and inspected solver attempts for ways that unfinished work could still earn credit. A scoring program had to accept a known solution and reject both an empty attempt and an unfinished one before the team used it for training. [Qwen's Skill Self-Play, §3][qwen] · [Z.ai's GLM-5.3 release report][zai]

## In RSI-Env the revised agent takes over the research

What changes if the student also chooses the next experiment? In a November 1 study, Fudan, Shanghai AI Laboratory, and collaborators gave an agent a broad goal of improving its knowledge. The agent could edit its **harness** (the prompts and code that run the model) or train new model weights. The team withheld the benchmark name and scores from the agent. [RSI-Env, §§3–4][rsienv]

| Stage | Who acted and what changed | SimpleQA accuracy |
| --- | --- | --- |
| Starting point | The original model ran with a minimal harness. | 82% |
| First update | The agent edited its harness and kept the original weights. A separate controller checked that the submitted version could run, then handed it the experiment records. | 85% |
| Second update | **The agent running the new harness** wrote 48 prompt–answer pairs, including examples about units and definitions. It trained the model on them for two passes through the data. | 88% |

The researchers measured each version on 500 sampled factual questions, averaging three evaluations. The controller's check only established that a version could run. The final version also fell from **65.2% to 53.0%** on GPQA Diamond, a science reasoning benchmark. The run establishes who made the second change and where that change helped. Whether the first agent could have devised an equally good training set remains open. [Knowledge run, Figure 4 and Table 1][knowledge]

## Sakana AI trains one model to design, execute, and judge the next workflow

Sakana AI and UC Berkeley's October 12 **MASS** experiment starts with copies of one 27-billion-parameter model. One copy writes a plan for a research team, others carry it out, and another judges the work. For example, one plan required the data specialist to check that a simulated historical trade used only information available on the trade date. The check became part of what the specialist had to deliver to the next worker. [Sakana AI's walkthrough][mass-blog]

1. **Search with the weights fixed.** The team executes a candidate plan and produces files and a report. The judge compares that work with the best result so far and explains its preference. The designer reads that feedback and revises the plan.
2. **Turn the best plan into training data.** For each training task, the team executes the selected plan 18 times. The model ranks the results. The researchers use up to 15 runs to train the shared model on what the coordinator and workers said and did. They remove the written plan from the coordinator's training prompt so it must learn how to organize the work from the task itself.
3. **Put the trained model back in all three jobs.** In the next cycle the new weights determine which plans get proposed, how well the workers carry them out, and which attempts become training data. [MASS procedure][mass-blog] · [Authors' paper, §3][mass-paper]

After two cycles, outside model judges preferred the new model's work to the original's in **69.9%** of comparisons with a winner on three synthetic tasks held out from training. To isolate the value of the plans, the researchers then gave the *same original worker* plans found by the first-round system or by the original system. The later plans won **64%** of comparisons, averaged across 12 tasks and 11 search iterations. That locates some benefit in the plans themselves. All three roles participated in discovering them, so the experiment leaves their individual contributions unresolved. [MASS paper, Figure 3 and Table 1][mass-paper]

## How foundation-model teams use these steps

**Anthropic tested whether one Claude could improve another's training data.** In a study published August 28, Sonnet 5 chose data for an early Opus 4.8 checkpoint. The team fixed the training method. Sonnet proposed a dataset, the system trained a candidate, and a behavioral audit scored ten kinds of alignment failure. Results guided the next proposal. Candidates could be rejected for side effects such as refusing harmless requests. In about 60 hours, Sonnet tested over 50 proposals. The winning set used templates and public datasets to produce roughly 2,400 examples. Training on it closed 65% of the gap from the starting checkpoint to a perfect audit score. The released Opus 4.8 closed 72% on the same measure. Sonnet remained the researcher throughout this experiment. [Anthropic's report][anthropic] · [Frontier experiment, §6][anthropic-method]

**OpenAI describes a human decision inside the loop.** In its November 18 research report, a post-training researcher described asking an agent to build one evaluation task, reviewing and editing it, then having the agent produce the rest. A pretraining researcher on GPT-6.2 Astra credited a Codex suggestion with making their idea work. The first account tells us who decides what a good example looks like. The second records a contribution to a release, although the report gives no isolated score for that change. [OpenAI's researcher interviews][openai]

**MiniMax describes how earlier checkpoints participated in M4 development.** Its December 4 release says early M4 versions helped construct and revise reinforcement-learning data, monitor training, and optimize infrastructure. The team described its day-to-day workflow in an earlier M2.7 engineering post. A researcher specifies an experiment. The agent prepares the data, launches the run, reads the logs, and tests fixes when it spots a problem. The researcher steps back in for consequential decisions. The M4 report identifies the work entrusted to earlier models but gives no controlled estimate of how much final model quality came from that work. [M4 release report][m4] · [M2.7 engineering account][m27]

**Google Cloud AI, Google DeepMind, and Penn State tested what to keep from a failed experiment.** Their agent proposed edits to a frozen model's harness and predicted which failed tasks an edit would fix. It then recorded what actually happened, including misses. When researchers moved to a new coding benchmark, they gave two runs the same starting harness and budget. One also received this record of earlier experiments. Across ten paired trials, keeping the record improved the final held-out score by an average of 2.36 points. Here the next researcher inherited evidence about which fixes had already failed. [November 29 paper revision, Table 3 and Appendix F][memory]

## Did the system get better at improving?

Inherent Laboratories and EPFL tested this directly in a December 3 paper. They froze the underlying language model and let an agent edit its own harness. Then they took the **original editor** and an **evolved editor**, gave each a fresh copy of the *same target harness*, the same experiment history, and the same editing budget. Each editor made three independent edits per target. The researchers compared the resulting agents' scores. Using identical starting code gives both editors the same opportunity to find a fix. [Study design, §§3.2–3.4][editor-paper]

Across five models and three benchmarks, every model produced a harness with better validation performance. On matched targets the evolved editors generally used fewer tokens per edit, yet their edits produced no consistent extra gain in task score. This is the question I would ask of the next RSI result. Once the improved agent takes over the research, **can it improve the same starting system more than its predecessor can, given the same budget?** [Authors' results and worked comparison][editor]

[envopt]: https://arxiv.org/html/2611.41901v2
[envopt-table]: https://arxiv.org/html/2611.41901v2#S5.T1
[envopt-code]: https://github.com/microsoft/EnvOpt
[envopt-case]: https://arxiv.org/pdf/2611.41901v2#page=23
[qwen]: https://arxiv.org/html/2607.22529v1
[zai]: https://z.ai/blog/glm-5.3
[rsienv]: https://arxiv.org/html/2611.01736v1
[knowledge]: https://arxiv.org/html/2611.01736v1#S4.SS5
[mass-blog]: https://pub.sakana.ai/mass/
[mass-paper]: https://arxiv.org/html/2610.12176v1
[anthropic]: https://www.anthropic.com/research/automated-researchers-mitigate-alignment-failures
[anthropic-method]: https://alignment.anthropic.com/2026/automated-alignment-researchers/
[openai]: https://openai.com/index/research-acceleration-jagged-frontier/
[m4]: https://www.minimax.io/blog/m4
[m27]: https://www.minimax.io/blog/minimax-m27
[memory]: https://arxiv.org/html/2611.18856v2
[editor]: https://inherentlabs.ai/research/waiting-for-godel
[editor-paper]: https://arxiv.org/html/2612.06167v1
