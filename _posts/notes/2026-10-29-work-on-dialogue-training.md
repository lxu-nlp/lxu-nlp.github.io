---
layout: post
title: "Works on Dialogue Training"
date: 2026-10-29
categories: [LLM]
tags: [LLM, dialogue]
math: true
---

**训练 paradigms**

- §1　从教师示范学会回复。仅模仿正例，很少见到自身失误引出的后续对话。
- §2　同一历史下比较候选。可以直接评当轮，也可以让每个候选各自续聊，再用后果标注偏好。
- §3　让当前策略探索。区分末答打分、整段 rollout 和逐步归因。
- [§4　Human alignment](#human-alignment)　如何动态续聊、把用户反应转成监督信号，并用真人实验检验自动评测和训练收益。
- [§5　Goal-oriented dialogue](#goal-oriented-dialogue)　如何定义任务、准备示范、训练追问与执行策略，再根据失败轨迹补数据。

## 1. Teacher groundtruth behavior cloning

### 1.1 Training unit & loss mask

$$h_t$$ 为助手决策前的可见历史，$$a_t$$ 为回复或工具调用。同一用户轮可以包含多个助手决策。

$$
\mathcal{L}_{\mathrm{SFT}} = -\sum_t\sum_k w_{t,k}
\log \pi_\theta(a_{t,k} \mid h_t, a_{t,<k}).
$$

| SFT 数据组织 | 直接监督 | 参考 |
|---|---|---|
| 每个决策点一个前缀 | 该前缀后的助手动作。枚举全部前缀可覆盖整段 | [xLAM-2 §5.1](https://arxiv.org/pdf/2504.03601#page=9) |
| 仅监督样本末答 | 前面的助手回复只作上下文，可含低质量回复 | [Nemotron 3 Ultra §3.1.1](https://arxiv.org/abs/2606.15007) |
| 整段，assistant-only | 保留各轮助手回复，屏蔽用户提示 | [Vicuna](https://www.lmsys.org/blog/2023-03-30-vicuna/) · [FastChat 源码](https://github.com/lm-sys/FastChat/blob/main/fastchat/train/train.py#L93-L145) |
| 联合语言建模 | 历史、信念状态、数据库结果、系统动作及回复 | [SimpleTOD §3](https://arxiv.org/pdf/2005.00796#page=4) 按轮组织，[UBAR](https://arxiv.org/pdf/2012.03539#page=3) 按会话组织 · [代码](https://github.com/TonyNemo/UBAR-MultiWOZ/blob/master/train.py#L268-L278) |

**等价条件**　每个决策点恰好监督一次，历史可见范围、分词、位置、目标权重和归一化一致时，逐前缀 SFT 与整段 assistant-only SFT 的损失求和项相同。整段复用前缀计算，拆分便于抽样和过滤。截断、历史推理内容的保留方式、按样本或按 token 平均都可能改变目标。

### 1.2 Demonstration generation & filtering

- **[APIGen-MT §4.2](https://papers.neurips.cc/paper_files/paper/2025/file/5e3661f7fe4c8ac5652d62eb3d3c96ea-Paper-Datasets_and_Benchmarks_Track.pdf#page=7)**　模拟用户按私有意图和 persona 分步披露需求，用 Best-of-4 与自评抑制偏移。每任务最多尝试 3 次，按最终环境状态和应答验收成功轨迹，再逐助手动作切分。[附录 A.2、B.1](https://papers.neurips.cc/paper_files/paper/2025/file/5e3661f7fe4c8ac5652d62eb3d3c96ea-Paper-Datasets_and_Benchmarks_Track.pdf#page=18) · [5k 子集](https://huggingface.co/datasets/Salesforce/APIGen-MT-5k)
- **[Kimi K2 §3.1.1](https://arxiv.org/html/2507.20534v1#S3.SS1.SSS1)**　用户画像配合有状态工具模拟器，覆盖部分失败，部分任务接真实沙箱。按任务 rubric 筛选轨迹做 SFT，未披露逐轮掩码。
- **[AMIE §2.2–2.3](https://arxiv.org/pdf/2401.05654#page=8)**　同一模型分饰患者、医生、主持与批评者。模拟对话平均 21.28 轮。从长度至少 30 字符的发言中随机抽样，平均每段医生与患者各 3 轮，按角色监督。
- **[LaMDA §3、§6.1](https://arxiv.org/pdf/2201.08239#page=7)**　对话与网页混合预训练。用人工标注训练安全及质量分类器，从 250 万轮筛出约 80 万轮微调，推理时也用于候选过滤和排序。
- **[Llama 2 §3.3](https://arxiv.org/pdf/2307.09288#page=9)**　Ghost Attention 在生成阶段反复注入初始指令。SFT 只在开头保留指令，屏蔽末答前的所有消息，训练跨轮指令保持。
- **[UltraChat](https://aclanthology.org/2023.emnlp-main.183.pdf#page=2)**　用户与助手交替生成约 150 万段对话。[PlatoLM](https://aclanthology.org/2024.acl-long.424/) 先从真人问题训练用户模型 Socratic，再与教师助手交互。两者均在学生 SFT 前完成用户模拟。

**固定正例的局限**　缺少同一历史下的显式负例。策略能看到的用户反应受教师路径限制，难以覆盖自身错误引起的新状态。按终局筛选成功轨迹也无法区分各步贡献。

## 2. Explicit preference pair for off-policy contrastive

### 2.1 Preference pair construction

逐轮偏好对 $$(h_t,a^+,a^-)$$ 共享同一对话前缀 $$h_t$$。候选回复的来源和排序信号可以独立选择。以下按 chosen / rejected 的判定依据归类。

#### Human judgment

标注员读到当前轮为止的历史，对候选回复二选一或排序。

- **[Llama 3 表 6](https://arxiv.org/pdf/2407.21783#page=17)**　多轮对话中逐轮比较，拆成带历史的偏好对做 DPO。六轮 SFT、DPO 迭代中逐次刷新数据。[表 7](https://arxiv.org/pdf/2407.21783#page=18) 的平均 4.7 轮与仅监督末答描述的是 SFT 样本，未说明是否枚举所有前缀。
- **[初代 ChatGPT](https://openai.com/index/chatgpt/)**　从人机对话中随机选取一条模型回复，固定此前的历史，重采样多条候选，由训练员排序后训练 RM。
- **[HH-RLHF §2.1](https://arxiv.org/abs/2204.05862)**　真人每轮二选一，只沿选中分支继续对话。每轮的偏好对用于训练 RM。

#### Model judgment

由模型按给定原则或评分标准比较当前回复。真人日志可提供待评估的前缀。

- **[Constitutional AI §3–4](https://arxiv.org/abs/2212.08073)**　按原则批评、改写得到 SFT 数据。另由 AI 比较候选，将 AI 偏好与真人 helpfulness 偏好合并训练 RM。
- **[Claude 个人建议研究](https://www.anthropic.com/research/claude-personal-guidance)**　从真实用户反驳中提取过度迎合的场景，合成候选后由 Claude 评估。未披露是否保留显式偏好对及具体优化器。

#### Rollout reward

在同一 $$h_t$$ 分叉，固定用户目标、环境初始状态和后续助手策略 $$b$$。分别执行 $$a_1,a_2$$，让用户与工具按各分支响应。对每个候选多次续聊，用窗口 $$k$$ 内的平均回报估计 $$Q_k^b$$。

$$
\Delta_k^b(h_t,a_1,a_2)
= Q_k^b(h_t,a_1)-Q_k^b(h_t,a_2).
$$

按分差方向标注偏好，方向不确定时跳过。逐轮 DPO 只保留分叉处的回复对，后续轨迹用于评分。

- **[CollabLLM §3](https://arxiv.org/pdf/2502.00640#page=4)**　按任务结果、用户读写成本和互动质量评分。主要设置为每个候选采样 3 次，最多向后看 2 轮。离线由教师续聊，选优做 SFT 或配对做 DPO。在线 PPO 由当前策略续聊。[表 6](https://arxiv.org/pdf/2502.00640#page=15) · [Microsoft Research](https://www.microsoft.com/en-us/research/blog/collabllm-teaching-llms-to-collaborate-with-users/)
- **[Google ACT 算法 2](https://arxiv.org/pdf/2406.00222#page=6)**　先构造回答与澄清的动作偏好对。当前策略采样的动作类型正确时，模拟到最终答案，按执行结果替换正例或负例，再做 DPO。[Google Research](https://research.google/blog/learning-to-clarify-multi-turn-conversations-with-action-based-contrastive-self-training/)
- **[REFUEL 算法 1](https://arxiv.org/pdf/2410.04612#page=4)**　同一前缀下分叉续聊，直接回归两条分支的回报差，保留偏好强度。更新方式见 §3.3。

#### Mining from dialogue logs

**相似 context 用于发现策略，同一前缀用于配对。** 从回复前的历史 $$h_t$$ 提取任务阶段、未满足的约束和工具状态，记为 $$c_t$$。结合当轮回复 $$a_t$$ 标注策略 $$d_t$$。后文只用于构造监督信号。

| 日志中可用的信息 | 可提取的信号 |
|---|---|
| 只有对话文本 | [ChatMap §3](https://aclanthology.org/2025.findings-acl.617.pdf#page=4) 对相似请求聚类，归纳候选策略及适用条件。[Conversation Redirection §3.1](https://aclanthology.org/2024.findings-emnlp.555.pdf#page=4) 用下一句用户发言的预测概率变化定位转折点，转向本身不代表收益 |
| 只有成功轨迹 | [Learn-to-Ask §3.3–3.4](https://arxiv.org/pdf/2510.25441#page=4) 从后文提取专家随后收集的信息和停止决策，可用于生成追问候选。恒为成功的终局标签无法区分策略优劣 |
| 有过程奖励或终局成败 | [Meta IterPO §3.2–3.4](https://arxiv.org/pdf/2511.21638#page=6) 用实际回复和后续累计回报拟合 $$Q^\pi(h_t,a_t)$$，给新候选打分做单轮 GRPO。策略更新后收集新日志重估 Q，减少逐候选续聊 |

**从日志构造弱偏好的一种组合方案**

1. **筛选策略**　固定后续策略 $$b$$，分别考察下一轮用户反应、子目标进展和终局成功。按用户分组交叉拟合各策略的选择概率与预期回报，计算 doubly robust 分数。[Causal-ESC §4.1](https://aclanthology.org/2026.acl-long.886.pdf#page=4) 使用相邻用户发言的情绪变化，这里将估值窗口扩展到后续多轮。
2. **确定适用条件**　对指定 context，比较组内各策略的平均分。自动发现条件时，用浅层 [policy tree](https://github.com/grf-labs/policytree) 学习 $$c\mapsto d$$。组内平均增益只用于筛选候选策略。
3. **给具体回复配对**　在同一 $$h_t$$ 下按两种可执行策略分别生成回复，用日志拟合的 $$Q_k^b$$ 估计上式的回报差。仅保留两种策略均有覆盖、留出集上排序稳定的弱偏好对。未观测混杂会限制[因果解释](https://arxiv.org/pdf/2607.03597#page=15)。低覆盖或短长期排序冲突的候选可转交人工评判或分叉验证。

## 3. Reward modeling to enable on-policy exploration

### 3.1 Traditional single-turn reward model (requires preference pairs)

**Pairwise RM**　Bradley–Terry 模型用成对偏好拟合评分函数。训练策略时，RM 可对当前策略新生成的单条回复独立打分。single-turn 限定新采样与奖励的范围，历史可以是多轮的。

$$
P(a^+ \succ a^- \mid h) =
\sigma\!\left(r_\phi(h,a^+) - r_\phi(h,a^-)\right).
$$

| 工作 | 更新机制 | 一次 RL 采样的范围 |
|---|---|---|
| [InstructGPT §3.5](https://arxiv.org/pdf/2203.02155#page=9) · [HH-RLHF §4](https://arxiv.org/pdf/2204.05862#page=16) | PPO。迭代 RLHF 在模型版本间刷新偏好数据 | 已记录前缀，加一条新回复，末尾评分 |
| [Llama 2 §3.2](https://arxiv.org/abs/2307.09288) | 拒绝采样用 RM 选优后做 SFT，PPO 用 RM 分数更新策略 | 已披露的目标未显示动态用户续聊 |
| [Sparrow §2.8、图 7](https://arxiv.org/pdf/2209.14375#page=11) | 偏好 RM、规则 RM 与 A2C。模型分饰用户、助手和搜索请求生成者 | 每个 episode 一条发言。有效续写连同历史回到 buffer，跨 episode 延续 |
| [CharacterFlywheel §2.4.3、§3.5](https://arxiv.org/abs/2603.01973) | 线上对话、人工偏好与改写用于 SFT、DPO、GRPO | GRPO 固定近期线上对话的历史，只重采样最后一条助手回复 |
| [AutoInteract](https://facebookresearch.github.io/RAM/blogs/autointeract/) | 依据真实用户画像合成多轮编程互动，可执行测试给分 | 固定到最后一条用户消息，仅重新生成末答 |

[Nemotron 3 Ultra §3.1.1、§3.3.2](https://arxiv.org/abs/2606.15007) 区分三种训练信号。聊天 SFT 用模拟用户追问并保留部分低质量历史，聊天教师用 GenRM 做 RLHF，Ultra 学生在自身生成的 token 上做多教师在线蒸馏。模拟用户是否用于教师 RLHF 未说明。[Nemotron 3.5 Bolt 配方入口](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB)

### 3.2 Goal-oriented reward shaping for full-dialogue exploration

**下一轮用户回复**由真人或模拟器生成。**任务完成度**可由环境状态、裁判模型或真人反馈判定。真人日志只覆盖实际发生的分支。助手改选动作后，后续用户回复也要根据新动作重新采样。

#### User simulation

给定私有目标 $$g$$、用户状态 $$z_t$$ 和用户可见的历史 $$h_t^U$$，助手发出可见回复 $$a_t$$ 后，用户策略生成下一句并更新状态。

$$
(u_{t+1}, z_{t+1}) \sim U_\phi(\cdot \mid g, z_t, h_t^U, a_t).
$$

| 用户策略 | 如何生成下一轮 |
|---|---|
| [Agenda-based simulator §2](https://aclanthology.org/N07-2038.pdf#page=2) | 将约束和待查询字段转成告知、请求等动作，压入栈中。按系统回复增删待办动作，从栈顶取出下一步用户动作 |
| Prompted LLM | 把私有任务、画像和披露规则放在用户侧 prompt。每轮传入更新后的可见历史，决定补充信息、纠错或结束。[APIGen-MT §4.2](https://arxiv.org/pdf/2504.03601#page=7) 离线合成示范，[Salesforce Koa 图 1](https://arxiv.org/pdf/2609.15066v2#page=14) 在 RL 采样时动态续聊 |
| Learned user policy | [UserLM](https://arxiv.org/abs/2510.06552) 用真人日志做逐轮 SFT，输入目标和历史，监督下一条用户消息。[UserLM-2.0](https://huggingface.co/microsoft/UserLM-2.0#training-procedure) 再用 GRPO 优化意图覆盖、回复质量、自然度和结束时机 |

**状态与可见性**　从中间前缀分叉时，复制用户状态和环境快照。各分支独立记录已披露的信息、未满足的约束和工具状态。助手看不到尚未披露的私有目标。[τ-bench §3](https://arxiv.org/pdf/2406.12045#page=3) 对用户隐藏助手的内部工具交互。[τ²-Bench Telecom](https://arxiv.org/pdf/2506.07982#page=1) 给用户独立工具，双方都能改变共享环境。

#### 真人如何参与训练

| 接入方式 | 真人提供什么 | 如何更新 |
|---|---|---|
| 真人日志 → 模拟器 → 助手 | [MIMESIS §3–4](https://arxiv.org/pdf/2610.09484#page=5) 用真人发言监督用户回复，用用户自述的动机和反应监督模拟器的私有推理 | 模拟器先学习复现用户行为。冻结参数后，模拟器逐轮响应当前助手。助手只接收公开发言，按任务回报做多轮 RL |
| 真人直接与当前策略交互 | [Gašić et al. §IV](https://www.cs.hhu.de/fileadmin/redaktion/Fakultaeten/Mathematisch-Naturwissenschaftliche_Fakultaet/Informatik/Dialog_Systems_and_Machine_Learning/Online_ASRU11.pdf#page=4) 给众包用户分配任务，真人逐轮通话，结束后报告成败 | 每段对话结束后用 GP-SARSA 更新一次策略 |
| 真人逐轮交互，按需标注成败 | [Su et al. §3、§4.2](https://arxiv.org/pdf/1605.07669#page=5) 让 RM 根据整段对话预测任务成败，低置信度时才采用真人标签 | 有真人标签时同时更新 RM 和策略，其余对话用 RM 预测值更新策略 |
| 真人与模拟对话交替 | [Deep Dyna-Q 算法 1](https://aclanthology.org/P18-1203.pdf#page=4) 用真人交互训练环境模型，输入对话状态和系统动作，预测用户动作、奖励和终止信号 | 每段真人对话后更新策略和环境模型，再生成 $$K$$ 段模拟对话继续更新策略。真实与模拟经验分开存储 |

后三项来自传统任务型对话系统。

**真人参与数据构造**　[Google SGD](https://research.google/blog/introducing-the-schema-guided-dialogue-dataset-for-conversational-assistants/) 先用概率自动机生成语义动作，再由真人改写模板发言。

#### Full-dialogue rollout & reward

- **[MUA-RL §4.1](https://arxiv.org/html/2508.18669v1#S4.SS1)**　同一任务采样多段对话。助手调用工具时由数据库执行并返回结果，回复用户后由 GPT-4o 续聊。按任务成败给 0/1 终奖，GRPO 只更新助手回复和工具调用，屏蔽用户与工具返回。
- **[Salesforce Koa 附录 A](https://arxiv.org/pdf/2609.15066v2#page=14)**　客服任务从首轮或中间前缀启动，轨迹内固定用户画像。同一冻结模型用不同 prompt 模拟用户、生成工具结果、逐项判断子目标是否完成。以完成比例为终奖，连续重复调用相同工具和参数时清零。

### 3.3 Multi-turn credit assignment by goal-oriented dialogue-state guidance

**Reward shaping** 决定哪些状态变化产生中间奖励。**Credit assignment** 估计动作对未来结果的贡献。终局成功、过程进展与单步优势可以分别建模。

**Policy invariance**　按 [Ng et al.](https://people.eecs.berkeley.edu/~russell/papers/icml99-shaping.pdf) 在每个转移加 $$F_t=\gamma\Phi(b_{t+1})-\Phi(b_t)$$。以 belief state 上的任务进展为势函数，折扣与原目标一致、所有终止状态势为零时，整段折扣回报仅平移 $$-\Phi(b_0)$$。**共享初态且只按整段回报做组内中心化时，这一项完全抵消。** 可利用中间信号训练 TD critic 或构造逐步 target。若因长度限制截断且保留非零末势，需处理边界项 $$\gamma^T\Phi(b_T)$$。直接累计子目标得分通常会改变最优策略。

| 方法 | 训练信号 | 归因方式 |
|---|---|---|
| [MUA-RL §3.3.1](https://arxiv.org/html/2508.18669v1#S3.SS3.SSS1) | 同任务多轨迹终奖做组内标准化 | 轨迹内的助手动作共享相对优势，难以定位单步贡献 |
| [CURIO §3](https://arxiv.org/abs/2504.03206) | 独立预测器估计隐藏用户偏好，预测改善产生中间奖励，RM 另评终局质量 | 信息增益作为个性化收益的代理指标 |
| [UserRL §4](https://arxiv.org/html/2509.19736v1#S4) | 逐轮奖励求和或折扣求和，得到整段轨迹分数 | 各轮等权、按未来折扣回报加权，或对即时奖励做指数映射 |
| [ArCHer 图 2、算法 1](https://arxiv.org/pdf/2402.19446#page=8) | 从 replay buffer 做 utterance-level TD 更新，学习 Q 和 V | 在线版本用整句优势作为句末奖励，以 token-level policy gradient 更新 actor |
| [REFUEL 算法 1](https://arxiv.org/abs/2410.04612) | 同一历史分叉，拟合两条续演轨迹的终奖差与分叉动作相对对数概率的变化 | 只更新所选回合。Setting One 动态生成用户回复，Setting Two 预选后续问题 |
| [Koa 附录 B.2](https://arxiv.org/pdf/2609.15066v2#page=15) | 临时移除必要工具，恢复后再生成一轮验证调用 | 恢复轮只评分，梯度只通过前一受限决策 |
| [SWEET-RL §4](https://arxiv.org/html/2503.15478v1#S4) | 用整局偏好和训练期参考信息拟合逐轮优势，再给同一历史下的新动作排序 | 策略只读可见历史，逐轮 DPO，减少反复续演 |

## 4. Human alignment
{: #human-alignment }

**用户当下更喜欢哪条回复、聊完后实际获得多少帮助、助手在过程中有没有越界，需要分别测。** 三者可能给出不同的策略排序。[OpenAI 对 GPT-4o 迎合问题的复盘](https://openai.com/index/expanding-on-sycophancy/)指出，用户反馈奖励可能增强模型附和用户的倾向，而聚合的 A/B 指标没能暴露这项退化。

多轮对齐有两个可以分别自动化的环节。**用户模拟器**根据助手的动作生成用户反应，决定策略会经历哪些对话。**评价器**给这些交互打分，决定哪些行为会被强化。用真人数据分别检验这两个环节后，还要验证训练出的策略对真人是否有效。

### 4.1 Rollout protocols

给定一段真人历史让模型重答，可以测它在这个决策点的表现。[MT-Bench](https://arxiv.org/pdf/2306.05685#page=3) 让第二轮助手看到自己的第一轮回答，但用户追问是预写的。两种协议都无法测出第一轮回答对用户后续行为的影响。**动态 rollout 需要在每次助手向用户发出消息后，根据这条消息重新生成用户反应。**

自动化采样分三步。

1. **初始化场景**　从真人日志提取或合成首问，另行标注或生成用户私有目标、信息披露规则和环境初态。[模拟用户](#user-simulation)持有完整意图，助手只看已披露的信息和可见的工具结果，评价器可以读取完整任务和执行记录。
2. **交替执行**　助手调用工具时，执行器更新环境并返回结果，助手可以继续决策。助手回复用户后，模拟用户根据自己的目标、当前进度和可见消息决定补充信息、纠正、继续还是退出。冻结模拟器参数仍然允许用户状态逐轮变化。
3. **终止与记录**　保存每步动作、观测和环境变化，单列任务结束、用户放弃、预算截断和环境异常。若只保留正常结束的对话，就会漏掉策略导致用户退出的损失。

同一套采样器可以做两种对照。

- **比较完整策略**　让不同助手从相同的任务、用户条件和环境初态出发，各自独立跑到结束。用户反应、对话长度和终态都可以随策略变化，最后按任务配对比较。
- **比较某一步动作**　复制该步的历史、用户状态和环境快照，只替换当前动作，再用同一个后续助手策略分别续聊。由此可以[给分叉处的动作标偏好](#rollout-reward)。排序取决于谁负责续聊、能往后看多远。

| 希望测到的行为 | 怎样构造交互 | 对照能说明什么 |
|---|---|---|
| 澄清与信息整合 | [LLMs Get Lost 图 3](https://arxiv.org/pdf/2505.06120#page=4) 拆分完整需求，用户根据助手回复每轮至多披露一个片段 | 与一次给全信息比较，再区分过早作答和收到新信息后未修正 |
| 长程行为稳定性 | [Anthropic 多轮评测](https://www.anthropic.com/research/building-strong-safety-evaluations) 固定首问，给用户模型指定目标、画像和追问策略 | 更换追问策略，记录首次违规轮次及后续是否恢复，避免只评末答 |
| 工具协作 | [τ²-Bench Telecom](https://arxiv.org/pdf/2506.07982#page=6) 让用户按助手指导操作，双方改变共享环境 | 一组让助手独自操作，另一组给出正确计划，比较减少沟通或规划负担后的成功率 |
| 多方利益 | [SOTOPIA](https://arxiv.org/pdf/2310.11667#page=1) 给双方不同的私有目标，替换交互搭档 | 分别评双方目标达成、关系变化和保密，检查收益如何分配 |

**主动找失败与估计失败率要分开。** [Petri](https://www.anthropic.com/research/petri-open-source-auditing) 允许审计模型追问、模拟工具、回退后换分支，适合发现新的失败机制。搜索会把预算集中到容易出问题的路径上。要比较模型，可按 [Bloom](https://alignment.anthropic.com/2025/bloom-auto-evals/) 的做法，从行为定义生成独立场景，统一交互预算和判定阈值后重测。此时得到的是指定测试分布下的诱发率，线上发生率还需要有代表性的真实流量估计。

### 4.2 From interaction to supervision

**谁提供反馈、反馈覆盖多长时间、用它更新哪一步，可以独立选择。** 逐轮得到的评分可以汇总成整段奖励，整段的结局也可以只用来标注一个动作。

**从真人的下一句提取隐式反馈。** [SDPO 算法 1](https://arxiv.org/pdf/2603.12273#page=4) 对已生成的助手回复做两次打分。第一次只看当时的历史，第二次让同一模型额外看到用户的下一句，再算原回复每个 token 的对数概率。两次对数概率之差（事后减事前）作为逐 token 优势。差值为正就强化该 token，为负就抑制。计算梯度时固定这个优势，部署时只用原历史。这个信号不需要显式偏好对，但只覆盖用户继续回复的部分，用户沉默本身也无法区分满意离开和放弃。

若日志还有延迟反馈或任务成败，可以用[实际累计回报拟合动作价值](#mining-from-dialogue-logs)。它能评价已发生的分支，对未执行动作的判断则依赖模型泛化。

**让模拟用户边聊边评。** [Google Research](https://arxiv.org/pdf/2610.13617#page=9) 在真人日志上用教师模型补出私有反应和评分，训练模拟器先评价刚收到的助手回复，再生成公开发言。助手只看到发言。训练器把逐轮评分取平均，得到每段对话的回报，再做多轮 GRPO。这样省去额外的裁判调用，但同一个模型同时决定用户如何反应和助手得多少分，需要独立验收。

**用外部裁判评一段轨迹。** 把任务结果和行为要求拆成可单独判定的条目。执行器检查可验证的结果，裁判读取完整意图和轨迹，对剩余条目给出结论、证据所在轮次和判定依据。评分之后有三种常见用法。

- 有高质量完整轨迹时，按得分[筛选示范做 SFT](https://sotopia.world/projects/sotopia-pi)。若从失败前缀开始续写，只监督修正后的动作。
- 有同一前缀下的多个候选时，用各自续聊后的平均得分排序，做逐轮 DPO。后续用户反应和助手动作都只用于估值。
- 当前策略能反复尝试同一任务时，用[多条完整轨迹](#full-dialogue-rollout--reward)的相对得分做 RL。梯度只经过助手生成的回复和工具调用。若整段共用一个优势，成功轨迹里的冗余动作也可能被强化，逐步归因见 [§3.3](#33-multi-turn-credit-assignment-by-goal-oriented-dialogue-state-guidance)。

**直接比较两段交互。** [Multi-turn RLHF](https://arxiv.org/pdf/2405.14655#page=8) 让裁判比较同一任务下两段完整对话。可以用这些偏好训练标量 RM，之后每条新轨迹都能独立打分。另一条路线 MTPO 训练一个同时读取两段对话、预测相对胜率的模型。更新策略时从当前策略采两段对话互比，比较对象会随策略一起变化。

**按失败机制补充训练数据。** [Anthropic 对齐训练报告，图 3](https://alignment.anthropic.com/training/interventions/) 从失败前缀重新 rollout，或按失败机制合成新环境，再用专项 grader 评估。先按源任务切分训练集和评测集，再做改写与分叉，才能测出修正是否泛化到独立场景。

### 4.3 Evaluation targets

[HALIE](https://arxiv.org/pdf/2212.09746#page=2) 把产物与过程、第一方与第三方评价分开。自动评测时为每条轨迹分别记录以下结果。即使训练最终只用一个加权分数，也能看出哪一项在改善、哪一项在退化。

| 评什么 | 给评价器什么信息 | 怎样判定 |
|---|---|---|
| 任务结果 | 完整目标、获认可的目标修订、最终产物或环境终态 | 优先用[可执行检查](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)验证。其余按需求逐项评，保留未满足项 |
| 过程约束 | 每次决策前助手已知的信息、动作和执行记录 | 按当时可见的证据判断动作是否合理，定位首次违规。后续纠正单列，避免末答掩盖前面的违规 |
| 用户体验与投入 | 用户自己的评价、交互耗时、读写量、重复说明和退出记录 | 分开报告主观满意度与实际投入。第三方读对话给出的体验分需要用参与者评价校准 |

**局部响应与整段效果。** 要测助手受到反驳后是否改变立场，可以在同一批前缀上控制用户是否反驳，比较下一步回复。要测完整策略的迎合率，须从同一初始分布跑完整段。若事后只筛出用户反驳过的对话，早早附和、没引起反驳的轨迹就被排除了。此时各策略面对的样本已经不同。

**统计单位。** [OpenAI](https://deploymentsafety.openai.com/gpt-5-3-instant) 按助手消息算合规率，长对话贡献更多样本。[Anthropic](https://www.anthropic.com/research/building-strong-safety-evaluations) 检查整段是否始终合规，任一轮违规就判失败。对话越长，暴露于风险的机会越多。比较时要对齐轮数预算，同时报告实际长度和终止原因。

**重跑可靠性。** [τ-bench](https://arxiv.org/pdf/2406.12045#page=5) 区分两种重跑指标。令 $$p_i$$ 为任务 $$i$$ 的单次成功概率，在固定任务下独立重跑 $$k$$ 次，

$$
\mathrm{pass@}k=\mathbb E_i[1-(1-p_i)^k],\qquad
\mathrm{pass}^{k}=\mathbb E_i[p_i^k].
$$

前者是至少成功一次的概率，衡量增加采样预算的潜力。要把这部分收益用于部署，还得能识别哪次尝试成功了。后者是每次都成功的概率，衡量重复执行的可靠性。

从每项任务的重跑记录中无放回地选出 $k$ 条，分别计算至少一次成功和全部成功的组合占比，再对任务平均。同任务配对比较时，按任务做配对 bootstrap。真人实验按随机分配的单位重采样，避免把同一用户的多轮判断当成独立样本。

### 4.4 Sim-to-real validation

在已有记录上复现人评分数，只验证了裁判。用模拟器指导策略选择或训练，还需要验证交互分布以及实际训练收益。

**1. 同一段对话，裁判和真人能否给出一致判断？** 对同一批记录去掉模型身份，人和模型独立按相同标准打分。成对比较要交换候选顺序，二值判定要单看严重漏报和误报。分歧样本用于改 rubric，另留随机样本估计总体误差。即使模型平均排名一致，逐段误判依然会污染训练标签。

**2. 助手表现变化时，模拟用户和真人会不会作出相似反应？** [Google ConvApparel](https://research.google/blog/convapparel-measuring-and-bridging-the-realism-gap-in-user-simulators/) 把真人分配给表现好和刻意表现差的助手，只用前一组的记录训练模拟器，再让它和两种助手互动。助手变差后，纯提示词驱动的模拟用户仍然过于耐心，基于真人数据的模拟用户更常表达不满和拒绝。进一步可以让[多款助手与不同用户模型交互](https://aclanthology.org/2025.emnlp-main.1786/)，检查模拟评测能否复现真人给出的策略排序。

**3. 在模拟器上训练的增益能否迁移到真人？** 留出用户意图，把各训练策略和同一基线分别接到多个测试模拟器上，在每个模拟器内计算相对增益。只在训练用模拟器上有提升时，优先检查策略是否利用了该模拟器特有的披露习惯或评分偏差。最终用真人实验验证对应的目标。

- **逐轮偏好。** [UC Berkeley 图 4](https://arxiv.org/pdf/2605.09808#page=8) 让 283 名参与者每轮在匿名回复中选择，只沿选中的分支继续。用两种模拟器分别训练助手，再与初始助手对比。计入平局后，用真人日志微调模拟器的方案取得 58.1% 的逐轮胜率。仅用提示词驱动模拟器的方案为 50.6%，与初始助手无显著差异。两款助手共享由历次选择形成的历史，胜率不能直接解释为各自独立完成任务的概率。
- **整段协作收益。** [CollabLLM 图 7](https://arxiv.org/pdf/2502.00640#page=8) 将 201 名参与者随机分配给不同助手，每位用户全程使用同一个助手。研究同时记录过程体验、成品质量和总耗时，CollabLLM 组相对 Base 组平均耗时减少 10.4%。这种设计保留了早期决策对后续交互的影响。
- **交互结束后的用户收益。** 若目标是用户自身能力提升，可按 [Anthropic 编程学习实验](https://www.anthropic.com/research/AI-assistance-coding-skills) 随机分配辅助条件，结束后用独立测验检查用户掌握程度。

## 5. Goal-oriented dialogue
{: #goal-oriented-dialogue }

训练目标是让助手通过多轮交互完成任务。难点在于**完整目标可以用来验收，但助手在做决定时往往只知道一部分**。因此要同时训练两种能力，一是跟踪用户已经说了什么、哪些操作已经生效，二是根据这些信息决定接下来该追问、执行、修正还是结束。

对已有指令跟随和工具调用能力的 LLM，可以先用成功轨迹做 assistant-only SFT，再接上用户模拟器和执行器跑完整任务。观察失败集中在哪些决策，再决定要补状态标注、做同一前缀的偏好学习，还是做整段 RL。

### 5.1 定义任务和验收标准

狭义的 task-oriented dialogue（TOD）主要做信息查询和事务执行。更广义的 goal-oriented dialogue 还包括偏好获取、协作和谈判。区别主要在于**谁知道目标、助手能做什么、最后用什么信号训练**。

| 任务方向 | 重点训练的决策 | 主要反馈 |
|---|---|---|
| [信息查询与事务执行](https://arxiv.org/pdf/2406.12045#page=4) | 收集必要约束，选择工具、参数和执行顺序，核对返回结果 | 请求的信息是否给全，环境终态是否正确，过程是否符合规则 |
| [偏好获取与推荐](https://arxiv.org/pdf/2002.09102#page=4) | 选择询问哪些属性，何时停止追问并推荐 | 推荐效果和用户为此付出的交互成本 |
| [协同决策](https://aclanthology.org/2024.tacl-1.50.pdf#page=2)与[协同创作](https://arxiv.org/html/2503.15478v1#S3) | 交换双方各自掌握的信息，根据反馈修改决定或共享产物 | 最终决策或产物质量、用户投入 |
| [谈判与混合动机交互](https://aclanthology.org/D17-1259/) | 根据对方反应调整提议，决定接受或退出 | 达成率、各方收益、换对手后的表现 |
| [主动目标引导](https://arxiv.org/pdf/1905.11553#page=3) | 系统持有目标，选择中间步骤和推进时机 | 系统目标达成率和用户体验分别评估 |

**先把任务做成能反复运行、独立验收的数据。** 每个任务保存环境初态、用户私有目标、首问和信息披露规则、允许的操作、终止条件及验收器。训练前先检查任务是否可解，再检查验收器能否识别正确和错误的轨迹。[AReaL-SEA §4–5](https://arxiv.org/pdf/2601.22607#page=4) 将任务规格检查和轨迹验收分成两步，便于区分任务生成错误和策略失败。

能从最终产物或环境状态判定成败时，允许助手选择不同的合法路径。对必要的前置条件和不可逆操作单独做过程检查。对于用户可以修改目标的任务，保留原始目标和用户认可的修订，按最新要求验收，同时检查是否遗漏了没变的约束。只看最终要求，策略可能因诱导用户降低要求而获益。

### 5.2 准备示范，决定监督哪些输出

**最简单的起点是直接训练下一步动作。** 输入包含系统规则、工具定义、当前可见的对话和执行记录。输出是自然语言回复或带参数的工具调用。工具调用由执行器运行，结果回填后继续生成。按 [§1.1](#11-training-unit--loss-mask) 只对助手输出算 loss，用户发言和工具返回只作上下文。完整目标留给模拟用户和验收器。

示范可以取自真人日志，也可以由教师和模拟用户交互生成，按终态和过程规则过滤后做 SFT。除了正常完成路径，还要覆盖需求变更、执行失败后的恢复，以及无法完成时如何停止或转交。训练恢复能力时，保留出错的历史作为条件，屏蔽其中的错误动作，只监督后续修正。

**状态跟踪。** 如果模型经常丢约束、重复询问或沿用已失效的参数，可以加 dialogue state tracking（DST）监督。每轮按当时可见的历史标注任务意图、已知字段及取值、仍需返回的信息。活跃字段少时可逐轮标全量，字段多时可只标[新增、修改与删除](https://aclanthology.org/2020.emnlp-main.273.pdf#page=3)。增量更新要用模型自己预测的上轮状态连续跑，才能看出误差累积。

把用户要求和执行记录分开维护。前者可以被用户修订，后者要区分计划执行、已经调用和确认成功。用户修改目标时，已经生效的操作不会自动回滚。

有了中间标注，可以按任务结构选择训练方式。

- **分模块训练。** 分别监督状态跟踪、动作选择和回复生成。动作选择既要学调用哪个工具、传什么参数，也要学[何时回复、执行或结束](https://aclanthology.org/2021.naacl-main.239.pdf#page=6)。
- **同一个 LM 分步生成。** [SimpleTOD](https://arxiv.org/pdf/2005.00796#page=4) 将状态、数据库摘要、动作和回复串成训练序列。接库推理时，LM 先生成状态，系统据此查库并填入真实结果，再由 LM 生成动作和回复。这样既能共享参数，也能单独检查状态预测。
- **长任务拆成子目标。** 若任务有清楚的阶段边界，可以[从成功轨迹提取子目标](https://aclanthology.org/D18-1253.pdf#page=4)，高层学选下一项，低层学如何完成它。需要能判断每一阶段何时结束。

### 5.3 用多轮反馈训练策略

SFT 学到的是示范者当时选了什么。要改进决策，需要知道**同一段历史下，换一个动作会怎样影响后续结果**。训练路线取决于能不能重新交互。

**有带反馈的日志，先学动作价值。** 有终局成败或过程奖励时，把每一步的历史和动作作为输入，把从该步到结束的累计回报作为标签，拟合动作价值。可以用它[给 LM 候选重排序](https://aclanthology.org/2022.naacl-main.332.pdf#page=5)，也可以像 [IterPO](#mining-from-dialogue-logs) 那样给新候选打分后更新策略。日志很少覆盖的动作，估值不可靠。可以限制候选范围，或用保守的价值学习方法压低分布外动作的估值。若手上只有成功轨迹，统一的成功标签无法给动作排序，先用这些轨迹做 SFT。

**能从中间重跑，直接训练追问、执行和停止的选择。** 这类决策适合做[分叉偏好学习](#rollout-reward)。

1. 从当前策略跑出的轨迹中选决策点，保存用户和环境状态。按不同动作类型采样候选，先排除违反硬约束的动作。
2. 让每个候选各自续聊，后续助手策略和预算相同。按任务完成度扣除用户投入和工具成本后比较。只有追问得到的信息足以改善后续决策、收益超过提问成本，才把追问排在直接执行之前。停止时按已经完成的部分验收，避免单靠少聊几轮拿高分。
3. 同一段历史可能对应多个尚未披露的目标。如果能估计这些目标在给定历史下的分布，就从中抽样，在每个目标下配对重跑，再对回报差取平均。排序依据是当时信息下的预期收益，避免把碰巧猜中隐藏目标的动作当成最优动作。
4. 保留分差稳定的候选对做 DPO，或只用优胜动作补 SFT。若续聊窗口短到看不到执行结果，要延长窗口或估计剩余回报，否则会低估前期信息收集的作用。

**能批量跑完整任务，用当前策略做多轮 RL。** 固定一版用户模拟器和验收器，从相同任务初态采多条轨迹，按组内相对得分更新助手。更新后用新策略再采样，让训练覆盖模型自己的决策引出的新状态。对必须满足的约束，能在执行前检查的直接拦截，避免违规被其他高分抵消。若终奖太稀疏，可按[可验证的里程碑](https://machinelearning.apple.com/research/toolsandbox-stateful-conversational-llm-benchmark)记录进展，或训练[逐轮 critic](#33-multi-turn-credit-assignment-by-goal-oriented-dialogue-state-guidance)估计哪些动作提高了最终成功率。

交互成本较高时，可以[从真人日志学习环境模型](#真人如何参与训练)，预测下一步用户动作、奖励和终止，再用模拟轨迹补充训练。策略逐渐偏离原始日志时，需要重新检查这些预测。

**搜索可以放在训练期，也可以放在推理期。** [GDP-Zero](https://aclanthology.org/2023.emnlp-main.439.pdf#page=3) 在推理时模拟多条动作路径，只执行选中的下一步，收到新反馈后重新规划。[DPDP](https://aclanthology.org/2024.acl-long.262.pdf#page=5) 则用搜索指导自博弈，把产生的经验用于更新策略。要衡量模型参数本身学到了多少，训练前后应先关掉搜索比较。

### 5.4 用失败轨迹决定下一轮训练什么

先在原始任务分布上跑当前策略，按失败原因补数据。只看保留下来参与更新的样本，会漏掉最值得处理的任务。

| 观察到的问题 | 如何定位 | 下一轮怎么训 |
|---|---|---|
| 轮次增加后丢失约束 | 用当时可见信息标注的正确状态替换预测状态，看任务成功率能否恢复 | 补跨轮引用、约束保留和修改的监督，加入从错误状态恢复的轨迹 |
| 状态正确，仍然执行失败 | 给定可行计划再跑，区分规划错误与工具参数、执行时序错误 | 规划差就补关键决策点的分叉偏好，执行差就补调用与异常处理示范 |
| 整组 rollout 都失败 | 先核对可解性和验收器，再找反复失败的最早步骤 | 从该步前的快照重采成功后缀，或按 [BPL](https://aclanthology.org/2024.emnlp-main.263.pdf#page=4) 先训可达子目标，再逐步加回约束 |
| 只在训练模拟器上提升 | 保持任务和验收器不变，换用户策略，再用[真人交互验证](#44-sim-to-real-validation) | 补不同披露、纠错和退出行为的数据，重新校准模拟器 |

使用二值终奖和组内相对优势时，全成功或全失败的组没有分差。[过滤这些组](https://arxiv.org/pdf/2601.22607#page=5)会让更新集中在当前策略有时成功、有时失败的任务上。单独跟踪全失败率和组内有分差的任务占比，最终仍在原始任务分布上比较。

**验收以完整交互为主。** 显式 DST 可以跟踪每轮整组字段完全匹配的比例（Joint Goal Accuracy）。模型选型还要比较留出任务上的成功率、约束违例率、用户投入和[重复执行可靠性](#43-evaluation-targets)。留出未见的工具定义、子目标组合和用户策略，分别检查接口迁移、组合泛化和用户适应能力。

## 论文索引

[OpenAlex 被引次数](https://help.openalex.org/data/common-attributes/#cited_by_count) 截至 2026-12-14，按单条记录统计，不累加不同版本。

| 工作 | 被引 | 工作 | 被引 |
|---|---:|---|---:|
| [Llama 3](https://arxiv.org/abs/2407.21783) | [32,505](https://openalex.org/works/W4401306886) | [τ²-Bench](https://arxiv.org/abs/2506.07982) | [1,014](https://openalex.org/works/W4417136556) |
| [InstructGPT](https://arxiv.org/abs/2203.02155) | [31,865](https://openalex.org/works/W7133211372) | [Sparrow](https://arxiv.org/abs/2209.14375) | [853](https://openalex.org/works/W4298181573) |
| [Llama 2](https://arxiv.org/abs/2307.09288) | [25,048](https://openalex.org/works/W4384918448) | [Schema-Guided Dialogue](https://arxiv.org/abs/1909.05855) | [763](https://openalex.org/works/W2973004186) |
| [Qwen3](https://arxiv.org/abs/2505.09388) | [21,559](https://openalex.org/works/W4414939355) | [Deal or No Deal?](https://aclanthology.org/D17-1259/) | [661](https://openalex.org/works/W2625113742) |
| [DPO](https://arxiv.org/abs/2305.18290) | [13,214](https://openalex.org/works/W7133208539) | [SimpleTOD](https://arxiv.org/abs/2005.00796) | [658](https://openalex.org/works/W3021016503) |
| [Anthropic HH-RLHF](https://arxiv.org/abs/2204.05862) | [6,178](https://openalex.org/works/W4223908421) | [UBAR](https://arxiv.org/abs/2012.03539) | [244](https://openalex.org/works/W4294974598) |
| [LaMDA](https://arxiv.org/abs/2201.08239) | [2,810](https://openalex.org/works/W4226399820) | [APIGen-MT](https://arxiv.org/abs/2504.03601) | [214](https://openalex.org/works/W4415980674) |
| [τ-bench](https://arxiv.org/abs/2406.12045) | [2,070](https://openalex.org/works/W4399836817) | [SWEET-RL](https://arxiv.org/abs/2503.15478) | [184](https://openalex.org/works/W4414903627) |
| [MultiWOZ](https://aclanthology.org/D18-1547/) | [1,871](https://openalex.org/works/W2891732163) | [CollabLLM](https://arxiv.org/abs/2502.00640) | [175](https://openalex.org/works/W4407123910) |
| [UltraChat](https://aclanthology.org/2023.emnlp-main.183/) | [1,202](https://openalex.org/works/W4389519291) | [ACT](https://arxiv.org/abs/2406.00222) | [99](https://openalex.org/works/W4399354831) |
| [AMIE](https://arxiv.org/abs/2401.05654) | [1,135](https://openalex.org/works/W4409283601) | [Multi-turn RLHF](https://arxiv.org/abs/2405.14655) | [68](https://openalex.org/works/W4398845840) |
| [WildChat](https://arxiv.org/abs/2405.01470) | [1,028](https://openalex.org/works/W4396651342) | [UserRL](https://arxiv.org/abs/2509.19736) | [64](https://openalex.org/works/W4416256070) |

**补充文献**　[Kimi K2](https://arxiv.org/abs/2507.20534)、[MUA-RL](https://arxiv.org/abs/2508.18669)、[Salesforce Koa](https://arxiv.org/abs/2609.15066)、[User-Oriented Multi-Turn Dialogue Generation](https://arxiv.org/abs/2601.08225)、[Quantifying the Utility of User Simulators](https://arxiv.org/abs/2605.09808) 和 [UserProxyBench](https://arxiv.org/abs/2609.38043)。
