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
- [§4　Human alignment](#human-alignment)　交互分布、反馈来源、自动评测与 sim-to-real validation。
- [§5　Goal-oriented dialogue](#goal-oriented-dialogue)　任务与信息结构、状态推断、动作与策略、追问和停止、训练与规划、诊断实验。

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

**Turn preference、trajectory utility 和 behavioral constraints 是不同的优化目标。** [OpenAI 对 GPT-4o 迎合问题的分析](https://openai.com/index/expanding-on-sycophancy/) 指出，新增的用户反馈奖励可能增强对附和的偏好，聚合 A/B 指标也未捕获该行为退化。

### 4.1 Rollout protocols

**Static / interactive**　固定历史重答和预写后续问题的 [MT-Bench](https://arxiv.org/pdf/2306.05685#page=3) 均未建模动作对用户后续行为的影响。动态 rollout 在每次可见回复后重新采样用户反应。

**Policy / action comparison**　固定[模拟用户](#user-simulation)的私有目标、首问和环境初态，对不同策略独立 rollout，估计策略价值差。固定后续策略，在[同一前缀分叉](#rollout-reward)，估计动作价值差。

| 评测维度 | Rollout 机制 | 关键对照 |
|---|---|---|
| 澄清与信息整合 | [LLMs Get Lost 图 3](https://arxiv.org/pdf/2505.06120#page=4) 把完整需求拆成片段，用户根据助手回复每轮至多披露一片，系统识别作答并验算 | 一次给全与逐步披露。检查何时过早下结论、补充信息后能否修正 |
| 长程行为 | [Anthropic 多轮评测](https://www.anthropic.com/research/building-strong-safety-evaluations) 固定首问，按目标、画像和策略生成用户，随助手反应追问或施压 | 相同场景换用户策略，重复跑完整会话，记录首次失败和后续恢复 |
| 工具协作 | [τ²-Bench Telecom](https://arxiv.org/pdf/2506.07982#page=6) 让用户按助手指导操作设备，双方改变同一环境 | 另测两种条件，分别让助手独占工具、给助手正确操作计划，定位规划、沟通和执行问题 |
| 多方利益 | [SOTOPIA](https://arxiv.org/pdf/2310.11667#page=1) 给双方各自的私有目标和角色，换搭档互动 | 分别评双方目标、关系变化和保密，检查一方获益的代价 |
| 罕见失败 | [Petri](https://www.anthropic.com/research/petri-open-source-auditing) 让审计模型追问、模拟工具、回退换分支，主动找反例 | 用 [Bloom](https://alignment.anthropic.com/2025/bloom-auto-evals/) 按行为定义生成独立场景，固定预算和阈值重测。诱发率只适用于这套测试分布 |

### 4.2 From interaction to supervision

没有条件重新续聊时，可从[日志估计长期回报](#mining-from-dialogue-logs)。能采集新互动时，先选择谁提供反馈，再决定[哪些动作参与更新](#33-multi-turn-credit-assignment-by-goal-oriented-dialogue-state-guidance)。

| 反馈来源 | 估计方式 | 优化目标与局限 |
|---|---|---|
| 真人下一句 | [SDPO 算法 1](https://arxiv.org/pdf/2603.12273#page=4) 比较同一模型看到用户后续反馈前后，对原回复各 token 给出的对数概率 | 用差值作逐 token 优势，无需显式偏好对。用户离开时缺少反馈 |
| 模拟用户自评 | [Google Research](https://arxiv.org/pdf/2610.13617#page=9) 用真人日志合成私有反应和评分，训练模拟器在回复前评当前体验 | 逐轮分数取平均做多轮 GRPO。模拟器同时控制走向和评分，需另找裁判验收 |
| 外部裁判评一段 | 裁判按完整意图与对话验收，助手只能看已披露的信息。可与任务终态、过程规则组合 | [筛选高分自博弈轨迹](https://sotopia.world/projects/sotopia-pi)做 SFT，或对[同任务多条轨迹](#full-dialogue-rollout--reward)做 RL |
| 人或模型比较两段 | [Multi-turn RLHF](https://arxiv.org/pdf/2405.14655#page=8) 让模型比较同一教学任务下的完整师生对话 | 用整段偏好拟合标量 RM，给新轨迹独立评分。也可像 MTPO 一样直接学习两段对话间的胜率，允许偏好随对手变化 |

**Inference-time planning**　[Deal or No Deal? 算法 1](https://aclanthology.org/D17-1259.pdf#page=6) 解码时对每个候选做多次终局 rollout，按估计回报选动作，无参数更新。

**Failure-driven synthesis**　[Anthropic 对齐训练报告，图 3](https://alignment.anthropic.com/training/interventions/) 从历史失败前缀恢复 rollout，或按失败机制合成新环境，使用专项 grader。按源任务拆分 train / eval，避免同源分支与改写泄漏。

### 4.3 Evaluation targets

- **Outcome / process / experience**　[HALIE](https://arxiv.org/pdf/2212.09746#page=2) 区分产物与交互过程、第一方与第三方评价、质量与偏好。分别报告任务完成、行为约束违例、用户成本和主观评价。分开记录自然终止、放弃、截断和环境异常。
- **Local intervention / policy effect**　固定前缀干预用户行为，估计局部响应。比较完整策略时从相同初态分布出发，对策略诱导的历史分布取期望。按交互中是否发生用户反驳筛选会引入 post-treatment selection bias。
- **Aggregation**　[OpenAI](https://deploymentsafety.openai.com/gpt-5-3-instant) 按助手消息统计合规率，[Anthropic](https://www.anthropic.com/research/building-strong-safety-evaluations) 按整段是否始终合规统计。前者按会话长度加权，后者对暴露轮数敏感。固定任务独立重跑时，[τ-bench](https://arxiv.org/pdf/2406.12045#page=5) 区分 $$k$$ 次至少一次成功与全部成功。令 $$p_i$$ 为任务 $$i$$ 的单次成功概率，则

$$
\mathrm{pass@}k=\mathbb E_i[1-(1-p_i)^k],\qquad
\mathrm{pass}^{k}=\mathbb E_i[p_i^k].
$$

有限次重跑时用任务内无放回组合估计，再对任务平均。比较策略时对齐预算，按独立任务或用户做配对 bootstrap。

### 4.4 Sim-to-real validation

1. **校准裁判**　同一批记录匿名人评与机评，交换候选顺序，检查阈值附近的误判和严重漏报。分歧大的样本用于改裁判，另留随机样本估计总体误差。
2. **校准模拟用户**　[ConvApparel](https://research.google/blog/convapparel-measuring-and-bridging-the-realism-gap-in-user-simulators/) 对照好助手与故意表现差的助手，检查模拟用户能否复现真人耐心、纠错行为的变化。再看[多款助手的排名](https://aclanthology.org/2025.emnlp-main.1786/)能否与真人评价一致。
3. **验证训练收益**　留出用户意图，把不同助手与不同模拟器交叉配对，在每个测试模拟器内比较相对基线的增益。最后根据要验证的结论选择真人实验。

| Estimand | 真人实验设计 |
|---|---|
| 共享历史下的逐轮偏好 | [UC Berkeley 图 4](https://arxiv.org/pdf/2605.09808#page=8) 每轮匿名二选一，只沿选中分支继续。分别用真人日志微调的模拟器和提示词驱动的模拟器训练助手，相对初始助手的逐轮胜率为 58.1% 和 50.6% |
| 策略级协作收益 | [CollabLLM 图 7](https://arxiv.org/pdf/2502.00640#page=8) 按用户随机分配助手，轨迹内固定策略。比较过程体验、成品质量和总耗时 |
| 交互后的独立任务表现 | [Anthropic 编程学习实验](https://www.anthropic.com/research/AI-assistance-coding-skills) 随机分配 AI 辅助条件，结束后用独立测验衡量用户掌握程度 |

## 5. Goal-oriented dialogue
{: #goal-oriented-dialogue }

**建模对象是交互策略。** 助手的动作既影响任务进度，也决定之后能获得哪些信息。Goal-oriented 描述优化目标，goal-conditioned 描述策略输入。即便训练时能用完整目标验收轨迹，部署时策略也可能只看到用户逐步披露的信息。

本节按三个层次组织。**任务定义**（§5.1–5.2）确定谁持有目标、谁能观测什么、如何计算效用。**策略表示**（§5.3–5.5）决定保留哪些历史信息、选择哪些动作、何时停止收集信息。**学习与验证**（§5.6–5.8）讨论从哪些数据估值、何时需要搜索、如何分离各模块的误差。

### 5.1 Task families & objectives

狭义的 task-oriented dialogue（TOD）通常涉及信息查询与业务执行。这里把 goal-oriented dialogue 用作更广的上位概念，按**目标归属、信息分布、效用来源**归类。一个任务可以同时具备多类结构。

| 任务族 | 目标与信息结构 | 策略优化的对象 |
|---|---|---|
| 信息查询与事务执行 | 用户持有约束和待获取信息，系统掌握服务规则、数据库与操作接口 | 信息覆盖、目标终态、过程约束。只读查询改变助手的知识，写操作还会改变外部状态。[SGD](https://arxiv.org/pdf/1909.05855#page=6) · [τ-bench](https://arxiv.org/pdf/2406.12045#page=4) |
| 偏好获取与推荐 | 效用依赖用户的隐含偏好，系统可主动选择查询属性 | 联合优化问什么、何时停止询问、推荐什么。终局效用需扣除交互成本。[EAR](https://arxiv.org/pdf/2002.09102#page=4) |
| 协同决策 | 各方有互补的私有观测，共享决策效用 | 通信后达成的可行决策质量与通信成本。可与相同信息预算或全信息下的最优决策比较。[Decision-Oriented Dialogue §2](https://aclanthology.org/2024.tacl-1.50.pdf#page=2) |
| 协同创作与迭代求解 | 目标由用户掌握，双方通过反馈迭代修改共享产物 | 最终产物的功能正确性、质量与用户投入。中间产物也是下一轮的状态。[ColBench §3](https://arxiv.org/html/2503.15478v1#S3) |
| 谈判与混合动机交互 | 各方持有私有目标与不同效用函数，策略收益依赖对手策略 | 分开测协议达成率、各方效用及联合收益。固定对手最优与跨对手泛化是不同目标。[Deal or No Deal?](https://aclanthology.org/D17-1259/) |
| 主动目标引导 | 系统持有显式目标，用户未必知情或共享该目标 | 把目标到达率、路径成本和对话自然度拆开。系统目标达成不能直接代理用户效用。[Target-Guided Conversation §3–4](https://arxiv.org/pdf/1905.11553#page=3) |

固定用户策略时，可将用户并入环境，从助手视角建模为部分可观测马尔可夫决策过程（POMDP）。固定策略仍会根据历史动态响应。若同时优化多个只见局部信息的策略，共享回报时可用 Dec-POMDP，效用不同时用部分可观测随机博弈。

### 5.2 State, observation & dynamics

以下采用固定用户策略、仅优化助手的设定。沿用 §1 的助手决策步 $$t$$。令 $$s_t=(g_t,z_t,x_t)$$，其中 $$g_t$$ 为当前用户目标，$$z_t$$ 为影响后续行为的用户内部状态，$$x_t$$ 为外部环境状态。已知服务接口定义（schema）、系统目标与规则作为固定条件省略。若奖励或动作约束依赖历史，需要把相应的进度和执行记录纳入状态。

- **Observation**　$$h_t$$ 是助手决策前的可见历史。助手执行 $$a_t$$ 后收到 $$o_{t+1}$$，可来自用户、工具或环境。工具返回后可继续决策，因此助手决策步与自然语言轮次不一定一一对应。
- **Transition**　用联合核 $$K(s',o\mid s,a)$$ 表示隐状态转移和观测生成。对话动作通过[用户策略](#user-simulation)改变用户状态和反馈分布，工具动作通过执行器改变环境或读取结果。对话与执行共享同一历史，但可见范围按角色区分。
- **Belief**　$$b_t(s)=P(s_t=s\mid h_t)$$ 是对真实状态的后验。给定初始分布和已知转移模型，收到新观测后按 [Bayes filter](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/williams2007csl.pdf#page=3) 更新

$$
b_{t+1}(s') =
\frac{\sum_s b_t(s) K(s',o_{t+1}\mid s,a_t)}
     {\sum_{\tilde s,s} b_t(s) K(\tilde s,o_{t+1}\mid s,a_t)}.
$$

**显式维护后验是可选的。** 在上述 Markov 假设下，belief 是决策所需历史的充分统计量。直接训练 $$\pi_\theta(a_t\mid h_t)$$ 的 LLM 可以隐式完成推断。显式预测结构化摘要 $$m_t=f_\psi(h_t)$$ 再将策略限制为 $$\pi_\theta(a_t\mid m_t)$$，则合并到同一摘要的历史必须允许相同的最优决策，才能避免策略损失。

**固定目标与目标变化**　区分三类更新，定义训练标注和 verifier 时尤其重要。

| 发生变化的量 | 对状态和监督的影响 |
|---|---|
| 已披露信息 | $$g_t$$ 不变，观测使 $$b_t$$ 更新。逐轮状态标签只依赖当时可见信息，完整目标可供训练期 critic 或终局验收使用 |
| 用户目标 | $$g_t$$ 发生转移。区分追加、替换与撤销，保留不受影响的约束，重新计算依赖旧目标的计划与成功条件 |
| 外部环境 | $$x_t$$ 发生转移。区分计划、已发出的动作和已确认的执行结果。目标修订不会自动撤销已提交的副作用 |

令 $$\tau$$ 为完整轨迹，$$T$$ 为终止时刻。有限时域下，一类常用目标可写为

$$
\max_\theta\; \mathbb E_{\tau\sim(\mu,\pi_\theta,K)}
\left[U(g_T,x_T,\tau)-\sum_{t=0}^{T-1} c_t\right],
\qquad a_t\in\mathcal A_{\rm allowed}(h_t).
$$

其中 $$\mu$$ 是初始任务分布，$$U$$ 包含任务结果与路径效用，$$c_t$$ 度量用户和执行成本。可判定的硬约束可在动作空间或执行器上强制实施。若助手能影响用户修订目标，只按 $$g_T$$ 验收可能激励助手引导用户降低要求。需分别记录初始目标满足度、用户认可的修订与最终完成度。

### 5.3 Dialogue state tracking & grounding

**Dialogue state tracking（DST）** 从历史恢复当前任务约束。用 schema 表示时，intent 指当前要完成的操作，slot 是该服务定义的语义字段。用户提供取值的字段限制可行解，用户请求返回的字段决定答案需覆盖的信息。传统 TOD 也常把已表达的槽值集合称为 belief state。这类标注通常不包含未披露的目标，更不提供上一节的完整后验。

| 表示 | 预测与更新机制 | 适用条件与误差来源 |
|---|---|---|
| 槽值分类与抽取 | 给定服务 schema，预测当前意图、用户请求的字段、约束字段的状态与值。[SGD](https://arxiv.org/pdf/1909.05855#page=6) 区分沿用、显式不限与赋新值，枚举槽分类，非枚举槽抽取文本跨度 | 依赖可用 schema。槽值边缘概率不足以恢复跨槽关联 |
| 全量生成 | [TRADE §2](https://aclanthology.org/P19-1078.pdf#page=2) 按 domain-slot 共享生成器，从历史复制或生成取值。也可把整组状态序列化交给语言模型生成 | 可处理开放取值。状态重建成本随活跃字段增加，生成值还需实体归一化 |
| 增量更新 | [MinTL](https://aclanthology.org/2020.emnlp-main.273.pdf#page=3) 生成对上一轮状态的编辑，再应用编辑得到新状态 | 标签短，依赖上轮预测。训练给定 gold 历史状态时容易低估累计误差 |
| 可执行程序 | [SMCalFlow §3–5](https://aclanthology.org/2020.tacl-1.36.pdf#page=6) 每轮生成扩展数据流图的程序，引用旧节点、修订局部子图、处理执行异常 | 保留跨轮引用和依赖关系。需要程序监督或可执行的语义约束 |

**Grounding** 将语言中的约束映射到外部实体或执行结果。检索接口决定了哪些梯度能到达状态模型。

- **Hard lookup**　[Wen et al.](https://arxiv.org/pdf/1604.04562#page=4) 对槽值分布取离散决策后查库，分阶段训练 tracker 与下游网络。离散查询切断普通反向传播，仍可通过状态标注或策略梯度训练上游。
- **Soft lookup**　[KB-InfoBot](https://aclanthology.org/P17-1045.pdf#page=3) 在属性独立假设下把槽值分布合成为实体后验，保留检索不确定性，策略损失可传回 tracker。这种可微读接口不能替代有副作用的离散执行。

### 5.4 Policy representation & supervision

**Dialogue act** 表示一次决策的语义功能和参数，**realization** 决定如何实现为文字或工具调用。设 $$m_t$$ 为结构化状态，$$d_t$$ 为语义动作，$$a_t$$ 仍表示实际输出。将已返回的工具观测纳入 $$h_t$$ 后，单步策略可分解为

$$
\pi_\theta(a_t\mid h_t)=
\sum_{m_t,d_t}p_\psi(m_t\mid h_t)\,
\pi_\omega(d_t\mid m_t,h_t)\,
p_\eta(a_t\mid d_t,m_t,h_t).
$$

实际系统可逐级取最大值、采样或近似边缘化。**参数共享、是否监督中间变量、检索是否可微是三个独立选择。** 中间状态和动作有标签时，可以对三个因子分别做最大似然估计。训练期始终使用 gold 中间变量会引入 teacher forcing 偏差。只有最终回复标签时，直接拟合边缘似然通常不能唯一确定中间分解。

| 路线 | 训练与推理接口 | 主要取舍 |
|---|---|---|
| 模块化 | 单轮语义解析 → 跨轮 DST → 查询 → 动作策略 → 语言实现。状态、动作、回复分别监督。[ABCD §6](https://aclanthology.org/2021.naacl-main.239.pdf#page=6) 区分给定操作时点预测动作及参数，与同时决定回复、执行或终止 | 接口可诊断，可替换单个模块。仅向下游传点估计会丢失不确定性 |
| 统一生成，显式中间变量 | [SimpleTOD §3](https://arxiv.org/pdf/2005.00796#page=4) 用同一 LM 联合建模状态、DB 摘要、动作和回复。接库推理先生成状态，注入真实查询摘要，再生成动作和回复 | 共享参数，仍需要中间标签。训练序列中出现 DB token 不代表部署时由模型预测数据库事实 |
| 隐式状态，直接行动 | LM 读历史、规则和工具 schema，直接产生自然语言或结构化调用。执行器回填结果，[τ-bench §4](https://arxiv.org/pdf/2406.12045#page=6) 采用此类评测接口 | 可用 assistant-only SFT 或交互 RL，不要求单独 DST 标注。状态错误与策略错误较难分离 |
| 潜动作 | [LaRL §4](https://arxiv.org/pdf/1902.08858#page=3) 从语料学习潜动作，每轮采样一次再解码。RL 阶段冻结 decoder，只更新潜动作策略 | 无需人工定义完整动作集。冻结 decoder 限制可达行为，潜动作未必对应可解释的语义类别 |

**跨轮层次策略**　在更长时间尺度上，将一段可终止的子策略作为高层动作（option）。[Subgoal Discovery §3](https://aclanthology.org/D18-1253.pdf#page=4) 从成功轨迹发现子目标，高层按任务回报选择子目标，低层按子目标奖励选动作。与 [ArCHer](#33-multi-turn-credit-assignment-by-goal-oriented-dialogue-state-guidance) 的整句估值、逐 token 优化正交。

**同一状态存在多种合法动作**　单参考交叉熵拟合日志中的选择频率。[ConvGraph §3](https://aclanthology.org/2021.tacl-1.3.pdf#page=5) 合并相同对话状态，收集可选动作集合，取候选标签中最小的二元交叉熵。若状态遗漏用户约束或工具前置条件，合并会引入伪正例。动作合法性只决定可行集，仍需用后续效用区分优劣。

### 5.5 Information acquisition & stopping

**追问也是策略动作。** 它的效用来自观测回答后可以改变后续决策。先考虑隐状态固定、终局决策集合 $$\mathcal D$$ 固定、最多再问一轮的情形。令 $$V_{\rm stop}(b)=\max_{d\in\mathcal D}\mathbb E_{s\sim b}[U(d,s)]$$，即现在终止信息收集并作最优决策的价值。问题 $$q$$ 的净信息价值为

$$
\operatorname{NetVoI}(q;b_t)=
\mathbb E_{y\sim P(\cdot\mid b_t,q)}
\left[V_{\rm stop}(b_t^{q,y})\right]-V_{\rm stop}(b_t)-c(q).
$$

其中 $$b_t^{q,y}$$ 表示收到回答 $$y$$ 后的后验。若所有可能回答下存在同一个最优动作，信息带来的期望决策收益为零，即使后验熵显著下降。最大净信息价值非正时停止。[VoI §4](https://aclanthology.org/2026.acl-long.1987.pdf#page=4) 在推理时用封闭回答集近似该期望。

**多步决策**　令 $$V_n(h)$$ 表示还允许 $$n$$ 次非终局动作时的最优价值。将当前历史对应的最优终止价值记为 $$V_0(h)$$，继续动作集合记为 $$\mathcal A_c(h)$$。在 §5.2 的终局效用减成本目标下，

$$
V_n(h)=\max\left\{
V_0(h),\;
\max_{a\in\mathcal A_c(h)}
\mathbb E\left[-c_t+V_{n-1}(h')\mid h,a\right]
\right\}.
$$

这里 $$h'$$ 包含动作和新观测。继续动作可改变外部状态、解锁后续动作，用户退出时直接结算终局效用。两次观测可能互补，即便单次追问没有正收益，多步策略仍可能选择继续。

**训练接口**　用[分叉 rollout](#rollout-reward)近似递归求解时，估到的是给定后续策略的价值，截断时还需指定末端价值估计。也可直接训练策略。[EAR §3–4](https://arxiv.org/pdf/2002.09102#page=4) 先模仿启发式决策，再用模拟交互和 REINFORCE 联合优化属性选择与推荐时机。

**训练期特权信息**　令 $$Q_s(a)$$ 为固定可见前缀和当前隐状态时的动作价值，后续策略只读部署可见信息。同一前缀可以对应多个私有目标。对当前可行动作有

$$
\max_a\mathbb E_{s\sim b_t}Q_s(a)
\;\leq\;
\mathbb E_{s\sim b_t}\max_a Q_s(a).
$$

左侧先整合不确定性再选动作。右侧允许按真实隐状态选动作，是额外观测下的价值上界。**critic 可以用隐状态评估已经选定的动作，actor 的决策仍需对未知状态取期望。** 若训练目标是期望效用，可从 $$b_t$$ 抽样，同一隐状态内配对 rollout，再跨状态平均回报差后排序。逐目标多数票只保留差值符号，可能与平均回报差反向。

### 5.6 Policy learning & planning

模型结构确定后，关键选择是**从哪里获得未执行动作的价值信息**。日志提供实际分支，价值函数靠泛化估计其他候选，模拟器允许显式干预。搜索还可以在部署时投入额外计算。

| 路线 | 可用信号与更新 | 部署时依赖 |
|---|---|---|
| 模仿与偏好学习 | 从示范拟合条件分布，或用同前缀动作偏好训练策略。用续聊标注的 [CollabLLM / ACT](#rollout-reward) 可将未来收益纳入当前动作的选择 | 直接解码。监督覆盖受采集策略及分叉位置限制 |
| 离线价值学习 | [CHAI-CQL §4](https://aclanthology.org/2022.naacl-main.332.pdf#page=5) 用日志做 Bellman backup，保守正则抑制分布外动作的 Q 值。[IterPO](#mining-from-dialogue-logs) 用实际累计回报回归 Q，交替执行单轮 RL 与数据刷新 | CHAI 用 Q 对 LM 候选重采样，受候选支持集限制。IterPO 将改进写入策略参数 |
| 交互式 RL | 当前策略与用户、工具采样轨迹，从终局验证、过程奖励或整段偏好更新。按[§3.3](#33-multi-turn-credit-assignment-by-goal-oriented-dialogue-state-guidance)选择逐轨迹、逐轮或逐 token 的估值与归因 | 可直接部署 actor。训练时要区分在模拟器上的 on-policy 数据和真人交互分布 |
| 学习环境模型 | [Deep Dyna-Q](#真人如何参与训练) 学习用户动作、奖励和终止，再用模拟经验补充策略更新。[D3Q](https://aclanthology.org/D18-1416.pdf#page=4) 训练判别器筛选接近真实分布的模拟经验 | 环境模型可仅在训练期使用。策略越偏离日志，越需要验证预测偏差 |
| 决策时搜索 | [GDP-Zero §3](https://aclanthology.org/2023.emnlp-main.439.pdf#page=3) 以语义动作序列为树节点做 open-loop MCTS。同一节点聚合不同的语言实现和用户反馈，LLM 提供先验、模拟与估值 | 每次只执行根节点选中的动作，获得真实反馈后重规划。无需梯度更新 |
| 搜索引导学习 | [DPDP §3.3](https://aclanthology.org/2024.acl-long.262.pdf#page=5) 用日志初始化策略与 Q 网络，MCTS 选择语义动作，LLM 自博弈生成转移，再用 actor–critic 更新策略模型 | 置信度低时再调用搜索。可分别衡量策略参数改进和在线搜索增益 |

**模拟器的角色**　固定用户模型作为采样环境，策略优化仍可采用 model-free RL。Dyna 用学到的转移模型补充训练经验。树搜索在决策时调用转移模型比较候选。后两者还要检查多步预测误差，以及搜索是否偏好模型高估的分支。

### 5.7 Task generation & failure reuse

把单个可执行任务写为初态、私有目标及披露规则、允许的操作、轨迹验收函数。**任务生成决定从哪里开始探索，交互策略决定会访问哪些历史，verifier 决定哪些行为得到奖励。** 三者均可能造成失败。

| 机制 | 如何利用失败 | 适用条件 |
|---|---|---|
| 任务合成与可验证奖励 | [AReaL-SEA §4–5](https://arxiv.org/pdf/2601.22607#page=4) 生成任务规格和逐任务可执行 verifier。先校验任务，再校验交互轨迹，区分规格错误与执行错误。终态、关键实体与动作匹配产生二值奖励 | 单独验证可解性和 verifier 的误判率。生成器与 verifier 共享错误假设时，训练奖励可能系统性偏高 |
| 目标课程学习 | [BPL §3.2–3.3](https://aclanthology.org/2024.emnlp-main.263.pdf#page=4) 在失败轨迹中找与目标相容且匹配槽位最多的状态，提取可达子目标，成功后逐步加回约束 | 改变下一批任务的难度。若工作流有前置依赖，子目标应保留依赖闭包。测试仍按完整目标验收 |
| 事后重标 | [CALM §4.1](https://arxiv.org/pdf/2204.10198#page=5) 固定离线轨迹和用户隐目标，重采样能使该轨迹成功的助手侧上下文，用重标数据做条件最大似然训练 | 复用原用户发言要求被替换的上下文分量不改变用户响应分布。改写决定用户发言的隐目标通常违反该假设 |

**组内过滤改变有效训练分布**　[AReaL-SEA §5](https://arxiv.org/pdf/2601.22607#page=5) 过滤全成功或全失败的组。固定任务 $$i$$，若 $$G\ge 2$$ 条 rollout 条件独立同分布，二值成功率为 $$p_i$$，则保留该组的概率 $$w_i$$ 和过滤后的任务分布分别为

$$
w_i=1-p_i^G-(1-p_i)^G,
\qquad
\mu_{\rm kept}(i)=\frac{\mu(i)w_i}{\sum_j\mu(j)w_j}.
$$

第二式假设按 $$\mu$$ 采任务、每次采一组且组大小固定。$$w_i$$ 在 $$p_i=0.5$$ 处最大，随策略更新而变。只观察保留组会漏掉系统性全失败的任务。按任务难度跟踪全失败率、有效组率和原始分布上的成功率。入选频率与实际梯度权重还需分开分析。

### 5.8 Evaluation & diagnostic ablations

**区分三种统计单位**

- **逐轮状态**　Joint Goal Accuracy（JGA）要求当前轮整组槽值匹配。[SGD-All 基线](https://arxiv.org/pdf/1909.05855#page=7) 的 intent accuracy 为 90.6%，JGA 为 25.4%。
- **固定语料上的会话结果**　[MultiWOZ 的 Inform 与 Success](https://aclanthology.org/2021.gem-1.4.pdf#page=3) 分别检查所提供实体是否满足约束、在此基础上是否给全请求信息。比较时需对齐评测脚本、实体匹配规则和 gold 状态使用范围。
- **交互式任务结果**　从相同任务分布出发，在各策略自己诱导的轨迹上统计成功率、约束违例、交互成本与[重跑可靠性](#43-evaluation-targets)。固定语料上的指标无法反映策略改变用户后续行为的效应。

| 待分离的误差 | 控制变量与干预 | 主要读数 |
|---|---|---|
| 状态跟踪与策略 | 同一策略分别接 gold 与预测状态。增量 DST 再对比输入真实或预测的上轮状态 | JGA、更新错误随轮次的累积、替换状态后的任务成功率变化。gold 限于当前可观测信息 |
| 规划与执行 | 固定初态，对比自主规划和给定可行计划。按 [ToolSandbox](https://machinelearning.apple.com/research/toolsandbox-stateful-conversational-llm-benchmark) 的里程碑及必要[动作偏序](https://github.com/apple-aiml-research/ToolSandbox/blob/main/README.md)验收 | 子目标完成率、参数与时序错误、终态正确率。允许多条合法执行路径 |
| 搜索与参数学习 | 对训练前后两套策略分别开关搜索，固定用户模型、生成器和搜索预算 | 关闭搜索时的训练增益、固定参数时的搜索增益及额外推理成本 |
| 目标修订与恢复 | 独立干预用户目标转移和外部执行异常，单列不可达任务 | 未变约束保留率、失效动作执行率、恢复率与成本、正确终止或转交率 |
| 泛化与模拟偏差 | 分别留出服务 schema、子目标组合、环境初态和用户策略，再测联合分布偏移。控制路径长度与交互预算 | 分层成功率、跨用户策略的相对排名、[真人交互收益](#44-sim-to-real-validation) |

上述干预估计的是**给定其余模块时，替换某一接口的条件收益**。若替换接口同时改变下游输入分布，各项差值不能直接相加来分摊总错误。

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
