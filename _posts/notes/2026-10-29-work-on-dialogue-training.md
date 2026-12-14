---
layout: post
title: "Works on Dialogue Training"
date: 2026-10-29
categories: [LLM]
tags: [LLM, dialogue]
math: true
---

**训练 paradigms**

teacher groundtruth behavior cloning: starting point
- 问题：没有负例，cannot explore, not diverse，长期要 enable contrastive, by:
  - explicit preference pair for off-policy contrastive
  - reward modeling to enable on-policy exploration
    - traditional single-turn reward model (still requires preference pairs)
    - goal-oriented reward shaping for full-dialogue exploration
    - multi-turn credit assignment by goal-oriented dialogue-state guidance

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

[LLMs Get Lost in Multi-Turn Conversation §3、§6–7](https://arxiv.org/abs/2505.06120) 将完整需求拆成多轮逐步披露，用于评测助手的跨轮信息整合与纠错。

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
| 有过程奖励或终局成败 | [Meta IterPO §3.2–3.4](https://arxiv.org/pdf/2511.21638#page=6) 用每轮的前缀、实际回复和后续累计回报拟合逐轮 Q 值。原文用 Q 做 single-turn RL |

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

**状态与可见性**　从中间前缀分叉时，复制用户状态和环境快照。各分支独立记录已披露的信息、未满足的约束和工具状态。助手看不到尚未披露的私有目标。[τ-bench §2](https://arxiv.org/pdf/2406.12045#page=3) 对用户隐藏助手的内部工具交互。[τ²-Bench Telecom](https://arxiv.org/pdf/2506.07982#page=1) 给用户独立工具，双方都能改变共享环境。

#### 真人如何参与训练

| 接入方式 | 真人提供什么 | 如何更新 |
|---|---|---|
| 真人日志 → 模拟器 → 助手 | [MIMESIS §3–4](https://arxiv.org/pdf/2610.09484#page=5) 用真人发言监督用户回复，用用户自述的动机和反应监督模拟器的私有推理 | 模拟器先学习复现用户行为。冻结参数后，模拟器逐轮响应当前助手。助手只接收公开发言，按任务回报做多轮 RL |
| 真人直接与当前策略交互 | [Gašić et al. §IV](https://www.cs.hhu.de/fileadmin/redaktion/Fakultaeten/Mathematisch-Naturwissenschaftliche_Fakultaet/Informatik/Dialog_Systems_and_Machine_Learning/Online_ASRU11.pdf#page=4) 给众包用户分配任务，真人逐轮通话，结束后报告成败 | 每段对话结束后用 GP-SARSA 更新一次策略 |
| 真人逐轮交互，按需标注成败 | [Su et al. §3、§4.2](https://arxiv.org/pdf/1605.07669#page=5) 让 RM 根据整段对话预测任务成败，低置信度时才采用真人标签 | 有真人标签时同时更新 RM 和策略，其余对话用 RM 预测值更新策略 |
| 真人与模拟对话交替 | [Deep Dyna-Q 算法 1](https://aclanthology.org/P18-1203.pdf#page=4) 用真人交互训练环境模型，输入对话状态和系统动作，预测用户动作、奖励和终止信号 | 每段真人对话后更新策略和环境模型，再生成 $$K$$ 段模拟对话继续更新策略。真实与模拟经验分开存储 |

后三项来自传统任务型对话系统。

**真人参与数据构造或校验**　[Google SGD](https://research.google/blog/introducing-the-schema-guided-dialogue-dataset-for-conversational-assistants/) 先用概率自动机生成语义动作，再由真人改写模板发言。[Google ConvApparel](https://research.google/blog/convapparel-measuring-and-bridging-the-realism-gap-in-user-simulators/) 用真人对不同质量助手的反应校验模拟器，比较耐心、纠错和偏好一致性。

#### Full-dialogue rollout & reward

- **[MUA-RL §4.1](https://arxiv.org/html/2508.18669v1#S4.SS1)**　同一任务采样多段对话。助手调用工具时由数据库执行并返回结果，回复用户后由 GPT-4o 续聊。按任务成败给 0/1 终奖，GRPO 只更新助手回复和工具调用，屏蔽用户与工具返回。
- **[Salesforce Koa 附录 A](https://arxiv.org/pdf/2609.15066v2#page=14)**　客服任务从首轮或中间前缀启动，轨迹内固定用户画像。同一冻结模型用不同 prompt 模拟用户、生成工具结果、逐项判断子目标是否完成。以完成比例为终奖，连续重复调用相同工具和参数时清零。
- **[Multi-turn RLHF §5–6](https://arxiv.org/pdf/2405.14655#page=8)**　分别拟合教学助手和模拟学生。强模型对两段完整对话标注偏好，用整段偏好训练 RM，再优化助手策略。

### 3.3 Multi-turn credit assignment by goal-oriented dialogue-state guidance

**Reward shaping** 决定哪些状态变化产生中间奖励。**Credit assignment** 估计动作对未来结果的贡献。终局成功、过程进展与单步优势可以分别建模。

| 方法 | 训练信号 | 归因方式 |
|---|---|---|
| [MUA-RL §3.3.1](https://arxiv.org/html/2508.18669v1#S3.SS3.SSS1) | 同任务多轨迹终奖做组内标准化 | 轨迹内的助手动作共享相对优势，难以定位单步贡献 |
| [CURIO §3](https://arxiv.org/abs/2504.03206) | 独立预测器估计隐藏用户偏好，预测改善产生中间奖励，RM 另评终局质量 | 信息增益作为个性化收益的代理指标 |
| [UserRL §4](https://arxiv.org/html/2509.19736v1#S4) | 逐轮奖励求和或折扣求和，得到整段轨迹分数 | 各轮等权、按未来折扣回报加权，或对即时奖励做指数映射 |
| [REFUEL 算法 1](https://arxiv.org/abs/2410.04612) | 同一历史分叉，拟合两条续演轨迹的终奖差与分叉动作相对对数概率的变化 | 只更新所选回合。Setting One 动态生成用户回复，Setting Two 预选后续问题 |
| [Koa 附录 B.2](https://arxiv.org/pdf/2609.15066v2#page=15) | 临时移除必要工具，恢复后再生成一轮验证调用 | 恢复轮只评分，梯度只通过前一受限决策 |
| [SWEET-RL §4](https://arxiv.org/html/2503.15478v1#S4) | 用整局偏好和训练期参考信息拟合逐轮优势，再给同一历史下的新动作排序 | 策略只读可见历史，逐轮 DPO，减少反复续演 |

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
