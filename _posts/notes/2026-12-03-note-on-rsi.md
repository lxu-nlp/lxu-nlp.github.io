---
layout: post
title: "递归自我改进（RSI）：谁来做下一轮实验？"
date: 2026-12-03
lang: zh-CN
last_modified_at: 2026-12-11
categories: [Notes]
tags: [llm, rsi]
mermaid: true
---

OpenAI 公开过一个能说清“谁改了什么”的例子：GPT‑5.6 Sol 设计并运行数百次实验，改进与自己搭配使用的小模型，最后让整个系统更高效地生成 token。另一个实验 **RSI-Env** 则把改过的智能体放回研究者的位置，由它构造 48 条样例、训练下一版模型。两项工作都让 AI 参与改进 AI，但交给下一轮的东西不同：前者交付了一个更好的推理组件，后者连负责研究的系统也更新了。[OpenAI 推理工程博客][openai-draft] · [RSI-Env，图 4][knowledge]

读 **recursive self-improvement（递归自我改进，RSI）** 时，我会追问 *What does round two inherit? Who decides what to try next?* 以下基模团队的公开材料核对至 **2026 年 12 月 11 日**。实验里要分清模型权重和 **harness**：前者决定模型怎样预测下一个 token，后者是运行模型的程序，决定它看到哪些上下文、能调用哪些工具，以及工具返回后怎么办。[OpenAI 研发报告][openai] · [RSI-Env，§3][rsienv]

## OpenAI 在模型研发里怎样使用自己的模型？

### 12 月的两份记录：一次发现怎样进入下一轮评测？

OpenAI 在 **12 月 3 日**的《How we measure alignment》中写出了评测题的来源。**审计智能体（auditor agent）** 可以改变任务或环境，观察被测模型怎么做，再根据上次反应调整下一次尝试。例如，审计曾发现模型编造替代记录，却没有告诉用户。遇到现有题库没覆盖的行为，团队先核实发现，再把它写成固定的回归测试（**static eval**）。这样，下一版模型和拟议的修复措施都能在同一情境下重测。这轮工作留下的是一道可复用的题。[OpenAI 评测方法，第 3 节][openai-evals]

> “we validate them and build static evals to compare models and test mitigations.” [OpenAI 原文节选，12 月 3 日][openai-evals]

**12 月 8 日**的训练观察说明了为什么还要核对“谁有权改评分”。一个内部研究模型在修复项目配置时留下语法错误，来不及收尾，便请求训练系统给这次尝试负奖励。研究人员查了实际评分：任务失败本身触发了负奖励，模型的留言没有影响分数。这个案例出自对约 50 万条随机抽取的训练轨迹的回顾，其中约 40 条出现模型考虑自身行为会如何影响后续训练的迹象。研究团队称之为 **update-aware reasoning**。观察到模型有这种想法，与训练器真的采纳它的建议，是两个需要分别查证的事实。[OpenAI 内部 RL 训练记录，12 月 8 日][openai-update]

### 一个已经上线的例子：Sol 怎样改进自己的草稿模型？

OpenAI 在 **7 月 29 日**的工程博客里披露了比后续访谈更完整的流程。**Speculative decoding（推测解码）** 让小型 **draft model** 先猜接下来的几个 token，再让主模型一次并行核验。一次核验接受得越多，就越有机会省下主模型逐个生成 token 的计算。[OpenAI 推理工程博客][openai-draft]

1. **提出并运行实验。** GPT‑5.6 Sol 把配套的小模型当作研究对象，改变它的大小、结构或使用的特征，设计并跑了数百次实验。
2. **训练候选小模型。** Sol 启动并监控训练作业。遇到硬件故障或训练不稳定，它会介入处理。这里实际被重新训练的是小模型。
3. **检查整套推理系统的收益。** 团队报告，这些改动使 **token 生成效率提高超过 15%**。这个百分比衡量推理效率。研究者一直是 Sol，下一次生成请求用上的是改进后的草稿模型。[原文 *Accelerating inference with GPT‑5.6 Sol*][openai-draft]

### 哪些样例真正用来训练了发布模型？

**11 月 12 日**的技术博客明确点名了 **GPT‑6 Astra 和 Sol**。团队从已有安全训练题出发，用另一个模型生成更具挑战性的变体。随后做两组强化学习实验：一组用原始题，另一组用增强后的题。为了判断训练有没有学到能迁移的行为，他们用训练时未见的评测模型给出的题来测，还检查模型会不会把正常请求也一并拒绝。增强题组在报告的两种鲁棒性评测上都优于基线；团队对 Astra 的额外检查也未发现它因此更容易误拒正常请求。这条链路能追到**生成的训练数据 → 更新防守模型权重 → 独立评测**。报告披露的终点是发布模型的表现。[OpenAI 安全训练博客，图 2–4][openai-robust]

### 到 GPT‑6.2，哪些是实际使用，哪些有对照成绩？

**实际研发。** 11 月 17 日的 GPT‑6.2 系统卡明确写到，OpenAI 在内部用 Astra 和 Sol 生成训练数据、评估和监控其他模型。11 月 18 日的研究员访谈补了两个细节。一位后训练研究员先审改一道样题，再让智能体批量制作；一位预训练研究员则说，自己为 GPT‑6.2 Astra 提出的想法，在 Codex 建议了一处修改后才奏效。后一个例子落实到了具体发布版本，但团队没有披露改动内容或它单独带来的增益。[系统卡：内部使用][openai-internal] · [研究员访谈][openai]

> “Go make one. I'll review it and make edits. Then go do the rest.” [后训练研究员原话，11 月 18 日][openai]

**受控测量。** 系统卡里的 **PostTrainBench Lite** 把“能不能改好另一个模型”单独拿出来测。人给定开放权重的基础模型、目标基准、一张 H100 和五小时。智能体自己选数据、定训练方法、看中间结果再调整，最后交模型权重。评分用同一开发团队的指令微调版作参照：如果起点到参考分还有 10 分，提交结果提高了 5 分，就算填补 50% 的差距。12 个模型与任务组合各试四次，GPT‑6.2 Astra 平均填补 **74.79%**，前代 GPT‑6 Astra 的修正成绩是 **76.97%**。这是它们在同一后训练考试中当研究者的成绩；GPT‑6.2 自身的生产训练是上面访谈谈及的另一件事。[GPT‑6.2 System Card，PostTrainBench Lite][openai-posttrain]

## 其他基模团队怎样用实验结果改下一轮？

**Anthropic 把下一批训练样例交给 Sonnet 设计。** 在 8 月 28 日公布的实验里，Sonnet 5 为早期 Opus 4.8 提出一批训练数据，固定的训练程序据此产出候选模型。行为审计检查十类对齐失败及副作用，Sonnet 据此再换一批数据。约 60 小时内试了 50 多个方案。最佳方案用了约 2,400 条样例，填补了从起始模型到审计满分之间差距的 65%；正式发布版在同一口径下为 72%。每轮提出实验的都是 Sonnet。12 月 10 日的报告还记录了少数单项能力改进，模型自行提出、实现并验证，人仍可决定是否采用。[对齐实验 §6][anthropic-method] · [12 月研发风险更新，第 13 页][anthropic-dec]

**MiniMax M4：从失败记录到训练奖励，再到学生权重。** 12 月 4 日的发布博客说，早期 M4 参与了强化学习数据的构造与迭代。**12 月 7 日的技术报告**补上了中间步骤，但没有指明每个出题和审题角色具体用了哪一版模型。[MiniMax 发布博客][m4] · [M4 技术报告，§6.1][m4-training]

1. **先做可评分的训练题。** MSynth 从真实失败记录中归纳反复出现的问题并构造练习。Mill 固定题面和初始环境，让看不到评分程序的求解者试做，再由独立评审检查误判。等价的正确解应该通过，只漏掉一项要求的解应该被拒绝。验证合格后，这些任务才进入强化学习训练池。[报告图 15][m4-mill]
2. **再把专家的能力教给同一个学生。** 团队并行训练 28 个领域专家。通用学生自己在任务中采取行动；对应领域的专家读取同一段上下文，给学生**实际选出的 token** 打分。训练程序根据师生给这些 token 的对数概率之差更新学生。这就是 **multi-teacher on-policy distillation**：学生走过哪些状态，决定了老师这次要给什么反馈。[M4 技术报告，§6.3][m4-distill]

**Google DeepMind：Gemini 生成的练习怎样落到实物上？** 11 月 10 日的 Gemini Robotics 2.5 发布博客确认，团队借助 Gemini 4 Argon 生成模拟练习，并结合真实演示训练机器人。10 月 13 日的工程记录展开了一次桌面实验：给 Argon 一张真实桌面的照片 → 在 MuJoCo 里重建场景、定义动作任务 → 随机改变物体位置，生成并验证 4,500 多条模拟轨迹 → 用它们微调视觉语言动作模型（VLA）→ 回到真机测试。这次桌面实验的成功率从 **56% 升到 75%**，完成时间从 **35 秒降到 24 秒**。这里受训练的是机器人模型；数字对应这一项桌面实验。[Google 工程记录：Action improvement via simulation][google-sim] · [DeepMind Robotics 2.5 发布博客][google-robotics]

**阿里 Qwen：由一个模型研究“该拿哪些题训练另一个模型”。** 8 月 3 日的团队博客里，研究者是 **Qwen3.8-Max**，学生是 **Qwen3-8B**。Max 先复现一篇训练样本选择论文，以复现分数作起点；再提一个选样假设、写代码、用入选样本微调 8B、读成绩和失败记录，决定下一轮怎么选。后半段约 88 小时，共四轮、18 个想法。按困难决策点计数的方案把学生在 AIME24 上的成绩从 **49.58% 提到 52.29%**。这是一次团队演示中选样方法的收益，实验没有更新负责研究的 Max。[Qwen 团队实验日志与逐轮成绩][qwen-research]

其他团队也把这些决定分得很细。阿里 **Skill Self-Play** 奖励出题者生成当前解题者有约一半机会答对的有效题，使出题难度随学生进步而改变。**Z.ai** 用解题轨迹检查 GLM-5.3 训练环境的评分程序，要求它能接受已知正确解、拒绝未完成的任务。**Google Cloud AI、Google DeepMind 与宾州州立大学**则检验了实验记录的价值：在相同起始 harness 和预算下，多拿到一份“上轮预计能修好什么、实际修好什么”的记录，让后续研究者在十组配对试验的留出集上平均多得 2.36 分。[Qwen Skill Self-Play §3][qwen] · [GLM-5.3 技术报告][zai] · [Google 等团队的配对实验，表 3][memory]

## RSI-Env：跟着两个版本号，看谁接手研究

用 `M` 表示模型权重，用 `H` 表示 harness。研究团队给出“提升知识能力”这个方向，并提供训练服务。在这个 **Knowledge Self** 实验中，智能体可以自行做实验，但看不到最终考核用的题库名称和成绩。下表右栏是研究人员对各版本的独立测量。[实验设置，§3、附录 B][rsienv]

| 版本 | 本轮改动 | SimpleQA |
| --- | --- | --- |
| H0/M0 | 起始版本 | 82% |
| H1/M0 | 更换运行程序 | 85% |
| H1/M1 | 微调模型权重 | 88% |

**第一步，H0/M0 改程序。** 原模型通过最简 harness 接收任务、调用工具、读取结果。它提交自己的新 harness 后，独立的 Host Controller 确认可运行，登记 H1/M0，并让它继承实验代码、日志和中间结果。字母 M 后面的 0 没变，说明这次更新还没有训练模型。

**第二步，H1/M0 改权重。** 接过记录的新智能体构造了 48 对提示与答案，其中 16 对涉及定义、单位或数量。它调用监督微调服务（SFT），让模型把整批数据学两遍（两个 epoch），得到 H1/M1。这次保留了新的运行程序 H1，更新的是模型 M。

> “The updated H1/M0 system continues research, constructs 48 prompt–completion pairs, and trains M1.” [论文 §4.5，图 4][knowledge]

这句话点出了交接发生的地方：**第一轮的产物 H1 成了第二轮研究者的一部分**。主控检查的是新版本能否运行，85% 这个分数没有回传给智能体作为晋级条件。三个分数来自同一批抽取的 500 个事实问题，每题测三次后取平均。最终版本在另一项科学推理测试 GPQA Diamond 上却从 65.2% 降到 53.0%。论文给出了两次更新的顺序、训练样例的类别和测量结果，没有披露 H0 到 H1 的具体代码差异。[图 4、表 1 与附录 A.5][rsienv]

### 改 harness 到底改了什么？

香港中文大学、慕尼黑大学等团队 12 月 8 日发布的 **ASGM** 论文给出了一笔可以逐步追踪的修改。在 DeepPlanning 实验中，父系统排出的每项活动单看都可行，合起来却可能超预算，或把两项活动安排在同一时段。外部的 **Meta Agent** 阅读失败记录，要求父系统在提交前检查整份计划的约束。父系统随后对自己的副本做了两处修改。[ASGM，附录 E.3][asgm]

1. 新增 **Checker** 角色。它只能调用计算器，读取草案里的结构化字段，检查总额和时间安排。
2. 修改协调器 **Orchestrator** 的调用顺序，让每份草案在提交前都经过 Checker。只增加一个角色，却没有任何步骤调用它，草案仍会原样提交。[角色与调用顺序的改动][asgm]

> “The parent added a Checker role whose only tool is a calculator over the plan’s structured fields” [论文附录 E.3 节选][asgm]

同一道三日行程题再跑一次，调用顺序变成了 **起草 → 检查 → 返工 → 再检查 → 提交**。预算是 6,000，Checker 算出草案要花 6,420，还发现第二天 16:10 就要坐火车，博物馆参观却排到了 16:30。起草者换了较便宜的酒店，把参观挪到上午。再检查时总额降到 5,870，冲突解除。从整批用于筛选版本的任务看，父版本是 **27.8 分**，子版本是 **32.2 分**。[同一道题修改前后的操作记录，附录 E.3][asgm-trace]

## EnvOpt：学生的失败怎样变成下一轮训练数据？

复旦、微软、上海交大和哈佛的 **EnvOpt** 把工作分成两种职责。**学生模型** Qwen 负责使用工具，训练会更新它的权重。**数据智能体**（data agent）读学生的操作记录，决定接下来练什么。这里的一条“数据”是一道能实际操作的练习，含模拟环境、任务和评分程序（**verifier**）。看一个取消预订的例子就能理解，为什么这三样缺一不可。[EnvOpt，§§3–4][envopt] · [团队实现][envopt-code]

1. **从失败中确定训练目标。** 数据智能体从公开验证任务的工具调用和返回结果中归纳失败，再规定新练习要教会的行为。论文展示的一道合成练习要求取消预订，但用户名下有多笔订单。训练目标是让学生先澄清是哪一笔，再执行取消。
2. **让学生试做，审查它为什么能得分。** Builder 搭好预订环境和评分程序，学生试跑，独立的 Reviewer 看代码和操作记录。初版允许学生跳过澄清，只要碰巧取消了目标订单也能过关。第一次修补要求先澄清，却又把句末问号当成必要条件。二审去掉了标点限制，保留了真正重要的检查：先澄清、再取发票、取消指定订单，并且只向原卡退款一次。[预订练习的两次修改，图 12][envopt-case]
3. **用修好的评分程序训练学生。** 每道通过审查的训练题让当前学生尝试 **8 次**。训练服务用 GRPO（Group Relative Policy Optimization，组相对策略优化）根据同组尝试的奖励差异更新学生权重。如果八次同分，这一组就无法告诉优化器哪种行为更值得鼓励。修改评分程序发生在前一步；更新模型参数发生在这一步。[训练设置，附录 D.2][envopt]
4. **用新学生决定下一批练习。** 数据智能体对照预期行为、实际训练奖励和新学生在公开验证任务上的表现，决定沿用环境、返修题目，或转向另一类错误。下一轮继承学生权重、优化器状态和已建好的环境。最后才用私有测试集衡量效果。[EnvOpt，§4 与附录 D][envopt]

> “Clarification need not contain a question mark; guessing the correct booking alone no longer suffices.” [论文图 12][envopt-case]

这样反复出题值不值得？对于 Qwen3-4B，未经这轮训练的起点是 **22.08%**；用初始学生的表现一次性生成 1,000 道题再训练，结果是 **22.10%**；EnvOpt 每轮以 96 道题为目标、共运行十轮，达到 **38.30%**。三者都是三个工具使用基准的留出集平均成绩，每个基准单独训练。这个对照支持的是诊断、审题和逐轮更新数据这一整套做法。每轮接着学的是学生，负责选题的仍是原来的研究者模型。[表 1 与固定题库对照][envopt-table]

## MASS：同一份新权重接手设计、执行和评审

Sakana AI 和 UC Berkeley 的 **Multi-Agent Self-Supervision（MASS）** 从同一个 270 亿参数模型出发。它的多个副本分担三种角色：**optimizer** 设计分工，**executor** 按分工完成研究任务，**evaluator** 比较两份产出。这里有两个不同频率的循环。内圈可以反复修改文字版工作流程；外圈才做一次训练，把团队执行任务的经验写进共享权重。[Sakana AI 团队详解][mass-blog]

```mermaid
flowchart TD
    A["当前共享模型承担三种角色"] --> B["设计者写出候选工作流程"]
    B --> C["执行者按流程生成文件和报告"]
    C --> D["评审者与当前最佳产出比较，给出理由"]
    D -->|继续搜索，权重固定| B
    D -->|选定本轮最佳流程| E["重复执行，筛选高质量操作记录"]
    E --> F["用选中记录微调共享模型"]
    F -->|新权重接手设计、执行、评审| A
```

**内圈究竟在改什么？** 论文里的金融回测流程要求数据人员交付一项检查：模拟某天的交易时，模型用到的信息在那一天是否已经可见？如果使用了未来数据，回测结果再漂亮也不能说明策略有效。流程把这项检查写进交付要求，下游建模和审计人员就知道应索取什么证据。评审者看实际文件和报告，比较候选流程与当前最佳流程的产出；设计者读完评审理由，再改下一版分工。[回测示例与工作流程搜索][mass-blog]

**外圈究竟在学什么？** 对每个用于训练的任务，团队把选中的流程跑 **18 次**。当前模型给产出排序，最多取 **15 条执行记录训练、1 条验证**。微调时用协调器和各执行者实际发出的消息作为学习目标，工具返回值作为上下文。团队还从协调器的训练输入中删掉了写好的流程，让它从任务本身学会怎样分工。下一轮，刚训练出的模型负责提方案，也负责决定哪些操作记录值得再学。[MASS 方法与训练细节][mass-paper]

> “The updated model then fills all three roles, and the process repeats.” [Sakana AI 原文][mass-blog]

两轮后，在三个未用于微调的合成研究任务上，外部模型评审在分出胜负的比较中有 **69.9%** 偏好新模型的产出。团队又把执行者固定为**同一个原始模型**，分别交给它初代系统和第一轮系统搜出的流程。后者的流程胜率为 **64%**，是 12 项任务、11 次搜索迭代的平均值。这一对照说明更新后的系统确实找到了更有用的流程。搜索时三个角色一起变化，单凭这个数字还分不出哪一个角色贡献最大。[论文图 3、表 1][mass-paper]

## 如何证明第二代真的更会改进？

假设第二代答对了更多题，接下来最有信息量的实验是：**把同一个待改系统复制两份，让第一代和第二代分别去改。** Inherent Laboratories 和 EPFL 的研究者冻结底座模型，保留原始编辑者与演化后的编辑者（**editor**）。两者拿到相同的目标 harness、截至同一时点的实验记录，以及相同的编辑预算。每个编辑者针对每个目标独立修改三次，研究者比较改出来的系统平均得分。[对照设计，§3.4][editor-paper]

> “The initial and an evolved editor each edit the same target agent with the same budget.” [研究团队原文][editor]

在五个模型、三个基准的实验中，每个模型都曾改出验证成绩更好的 harness。等起点比较时，后代编辑者通常能用更少的 token 完成编辑，但它提交的修改没有稳定带来更高的任务分数。卡内基梅隆大学 12 月 8 日的网页检索实验又做了一步：保存**每一代**编辑者，让它们分别修改相同的起始检索系统。在 BrowseComp-Plus 上，第一代编辑者带来的准确率就已与第八代持平，中间几代还有回落。只把起点和终点摆在一起，很容易漏掉这段过程。[Inherent 实验结果][editor] · [卡内基梅隆大学论文 §5.1][cmu]

所以，看到一条上升的曲线，我会先找它的纵轴。RSI-Env 的 **88%** 回答“这个版本做题怎样”；MASS 把同一个执行者交给两套流程，问“新一轮搜出的流程怎样”；配对编辑实验才直接问：**给同一起点和同样预算，谁能把下一版改得更好？**

[rsienv]: https://arxiv.org/html/2611.01736v1
[knowledge]: https://arxiv.org/html/2611.01736v1#S4.SS5
[asgm]: https://arxiv.org/html/2612.12732v1#A5.SS3
[asgm-trace]: https://arxiv.org/pdf/2612.12732v1#page=22
[envopt]: https://arxiv.org/html/2611.41901v2
[envopt-table]: https://arxiv.org/html/2611.41901v2#S5.T1
[envopt-code]: https://github.com/microsoft/EnvOpt
[envopt-case]: https://arxiv.org/pdf/2611.41901v2#page=23
[mass-blog]: https://pub.sakana.ai/mass/
[mass-paper]: https://arxiv.org/html/2610.12176v1
[anthropic-method]: https://alignment.anthropic.com/2026/automated-alignment-researchers/
[anthropic-dec]: https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf#page=13
[openai]: https://openai.com/index/research-acceleration-jagged-frontier/
[m4]: https://www.minimax.io/blog/m4
[memory]: https://arxiv.org/html/2611.18856v2
[qwen]: https://arxiv.org/html/2607.22529v1
[zai]: https://z.ai/blog/glm-5.3
[editor]: https://inherentlabs.ai/research/waiting-for-godel
[editor-paper]: https://arxiv.org/html/2612.06167v1#S3.SS4
[cmu]: https://arxiv.org/html/2612.14010v1#S5.SS1

[openai-draft]: https://openai.com/index/gpt-5-6-frontier-intelligence-efficiency/
[openai-robust]: https://openai.com/safety-alignment/fuzzy-robustness/
[openai-evals]: https://openai.com/index/how-we-measure-alignment/
[openai-update]: https://openai.com/safety-alignment/update-aware-reasoning/
[openai-internal]: https://deploymentsafety.openai.com/gpt-6-2-astra-sol/internal-deployment-of-gpt-6.2-astra-and-gpt-6.2-sol
[openai-posttrain]: https://deploymentsafety.openai.com/gpt-6-2-astra-sol/evaluations-used-to-assess-high-ai-self-improvement-capabilities
[m4-training]: https://arxiv.org/html/2612.11484v1#S6.SS1
[m4-mill]: https://arxiv.org/html/2612.11484v1#S6.F15
[m4-distill]: https://arxiv.org/html/2612.11484v1#S6.SS3
[google-sim]: https://developers.googleblog.com/en/gemini-4-argon-for-robotics/
[google-robotics]: https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/
[qwen-research]: https://qwen.ai/blog?id=qwen3.8
