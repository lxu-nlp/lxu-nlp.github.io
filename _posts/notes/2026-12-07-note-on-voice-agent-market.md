---
layout: post
title: "Notes on Voice Agent Market"
description: "从个人助理、企业外呼与呼入到陪伴、口语陪练和门店点单。重点比较外呼公司的商业模式、报价和真实部署。"
date: 2026-12-07
categories: [Notes]
tags: [llm,agent]
---

你想约一次汽车保养。你让手机助理替你问哪家店周五有空，这是**个人助理**。你自己打给门店，AI 前台查到空位并替你预订，这是门店采购的**呼入坐席**。你先在网站留了联系方式，门店的 AI 再打给你确认车型和时间，这是**企业外呼**。三通电话听起来可以一模一样，付钱的人、采购时比较的产品、判断成功的标准却各不相同。

本文把能听人说话、理解上下文并用声音继续对话的产品称为语音智能体（voice agent，简称 VA）。它可以订下一个时间，也可以陪人练习如何用外语订时间。以下按**谁委托它、要它做什么**来读这个市场。资料截至 **2026 年 12 月 7 日**，以海外商业化案例为主，并用中国云厂商作对照。价格采用公开美元报价，客户成绩保留各自的统计口径。

## 一张表看懂六类需求

| 类别 | 谁买，买来做什么 | 怎样算做好了 | 代表产品或公司 |
| --- | --- | --- | --- |
| 个人助理 | 个人借助手机、音箱或账号，把查询、预约等日常事务交给 AI | 任务办成、节省时间，关键操作得到本人授权 | Google Gemini、Amazon Alexa+ |
| 企业外呼（outbound） | 销售或运营团队委托 AI 主动联系客户、合作方，跟进询价、改约或确认交付 | 每次有效转接、实际到场或有效状态更新的成本 | Regal、Retell AI、Bland AI、Aircall、HappyRobot |
| 企业呼入（inbound，接听来电） | 门店买前台，客服部门买能查订单、办理业务和转人工的坐席 | 来电被接起、问题一次解决、客户无需再打一次 | ElevenLabs Reception.ai、Sierra、Decagon、PolyAI |
| 陪伴与社交 | 个人付费与熟悉的角色持续交流，家庭或养老机构也会购买带语音的设备 | 用户愿意再来、记忆准确，互动符合用户偏好 | Replika、Intuition Robotics 的 ElliQ |
| 教育与陪练 | 学习者为角色扮演、纠错和反复开口的机会付费 | 练习持续，换一个情境也能独立表达 | Duolingo、Speak |
| 门店与设备内的语音交易 | 连锁品牌把点单能力装进车道对讲机等设备，顾客当场开口下单 | 高峰期出单快、改配准确、需要店员接手的订单少 | Wendy’s FreshAi、SoundHound AI |

这里分类的是**一项任务**。同一家车商可以同时买呼入和外呼，一家物流公司打电话问司机到哪儿了，也属于外呼。至于提供声音的公司，既能给上述六类供货，也可能自己做应用。估算市场规模时要区分终端支出和上游收入。例如门店付给坐席平台的一美元，可能已经包含平台采购声音的费用。

## 企业外呼，一通电话背后的生意

### 哪些电话值得打

| 用途 | 通话前已经知道什么 | 说完后要留下什么 |
| --- | --- | --- |
| 销售回拨 | 某人刚申请保险报价、咨询汽车或家装服务，企业知道咨询时间和意向 | 合格客户接通销售，或预约进入日历。最终要追到到场、投保或成交 |
| 预约和服务运营 | 已有订单、预约或服务关系，企业知道原定时间，以及可以提供哪些备选时间 | 客户确认、取消或改约，后台同步更新。可以衡量少了多少爽约和空档 |
| 账务提醒 | 财务系统里有一笔待处理账单，需要找到正确联系人 | 确认收到、登记争议或交给专员。承诺付款和资金到账是两个指标 |
| 企业间协同 | 某票货物已发运，运输系统缺少最新到达时间 | 找到承运方，取得带时间戳的新预计到达时间，写回对应运单 |

**先看企业凭什么打这通电话。** 刚刚询价的人、已预约的客户、陌生名单上的号码，对来电的预期不同。保险回拨的接通率不能直接套到陌生开发。美国 FCC 在 2024 年明确将 AI 生成的人声纳入《电话消费者保护法》有关人工语音的规则。评估一批外呼时，要按地区、号码和用途确认适用的同意与退出要求，把可联系名单、允许时段和退订状态落实在拨号前。[FCC 裁定][fcc] · [美国 FTC 电话营销指引][ftc]

**真正的产品包含挂断之后的工作。** 以保险公司 Pumpkin 为例，客户先在网上索取报价，Regal 的 Poppy 回拨并了解需求，有意继续的人由持牌坐席接手。这里的“暖转接”是让客户在同一通电话中接上合适的人。假如持牌人员都在忙，提高 AI 同时拨打的数量反而会让客户等待。谁有空接、哪些问题已经问过、没接通时何时再试，都会影响这笔销售预算的价值。[Regal 与 Pumpkin 案例][pumpkin]

同样是外呼，物流的验收方式完全不同。DHL Supply Chain 与 HappyRobot 合作处理运输状态查询、预约等工作。在承运商跟踪流程中，AI 打电话收集提货或交货的预计时间，写回运输管理系统。即便一通电话聊得很顺，日期记错或写到了另一票货上，调度员仍然要重做。调度团队愿意付费的环节，是把通话中的时间准确对应到运单，并将异常交给调度员。[DHL 合作公告][dhl] · [承运商跟踪流程][happyrobot]

### 买家会把哪些公司放进同一张候选名单

下面按采购时要做的选择排列。表中的单价对应不同的交付内容。

| 公司 | 谁会考虑它，为什么 | 公开收费口径 |
| --- | --- | --- |
| **Vapi** | 有工程团队，要自己选语音识别、语言模型和声音，自己定义回拨逻辑。直接比较对象是 Retell，也可能自行接电话线路和模型 | 自助版托管费 **0.05 美元/分钟**，另计模型和电话线路。企业支持另有套餐。[Vapi 定价][vapi] |
| **Retell AI** | 希望在同一平台搭建坐席、测试对话、运行回拨。2026 年 11 月 18 日推出 Dialer，把电话、短信、约定时间再拨和结果回写客户关系管理系统（CRM）连成一个流程，也开始与 Regal 争取运营预算 | 自助语音产品标示 **0.07–0.31 美元/分钟**。具体组合要查声音、模型、线路及可选收费项。[Retell 定价][retell-price] · [Dialer 发布说明][dialer] |
| **Bland AI** | 想批量回拨、按业务流程筛选并转人工，又希望一家供应商打包语音识别、模型和合成。与 Vapi、Retell 竞争企业自建电话坐席的预算 | Start 收 **0.14 美元/通话分钟**，无月平台费。Build 收 **299 美元/月 + 0.12 美元/通话分钟**。线路另计，自助客户使用 Bland 线路外呼，每次拨号最低收费 0.015 美元。[外呼产品][bland-sales] · [价目][bland-price] · [拨号计费说明][bland-billing] |
| **Regal** | 面向有人工销售队伍的企业。买家关心的是何时回拨、何时转给销售、运营人员能否调整规则，与采购一个拨号 API 的需求不同 | 按企业配置报价。Regal 给出的参考值约 **0.20 美元/分钟**，实施成本随项目变化。[Regal 成本说明][regal-cost] · [Pumpkin 案例][pumpkin] |
| **Aircall** | 已用云电话和 HubSpot 的团队，可以把外呼加进现有销售流程。它在 2026 年 5 月收购语音公司 Vogent，10 月的产品更新已支持持续运行的外呼任务 | 11 月公告将 AI 坐席按量价调到 **0.29 美元/分钟**，另有分钟包。核算时还要看原有电话系统合同。[收购公告][vogent] · [外呼功能][aircall-campaigns] · [11 月费率][aircall-price] |
| **Aloware** | 已能定义合格线索或有效预约、希望按结果付费的团队。采购时会与按分钟的平台以及人工预约服务一起比较 | 先按分钟试点，再约定结果单价和每月最低承诺。厂商列举的典型预约价格为 **8–40 美元/个**。合同要写清重复预约、改期和爽约怎样处理。[Aloware 结果定价][aloware] |
| **HappyRobot** | 运输、仓储等团队要买一段能直接运行的行业流程。它的替代方案包括通用平台加内部集成，也包括让原调度团队继续处理 | DHL 的公开材料披露了部署任务和业务范围，未披露合同单价。可以按每次正确回写的成本与人工方案比较。[DHL 合作公告][dhl] |

一笔外呼预算也可以留给内部团队、电话外包商或原有的短信提醒服务。一个有参照价值的例子来自 Penn Medicine。2026 年发表的随机试验覆盖 59,994 名高爽约风险患者。仅用短信提醒的一组爽约率为 11.3%，加上可确认、取消或改期的传统交互式语音电话（IVR）后为 9.6%。这给生成式外呼设置了一个有意义的比较对象。要为自由对话多付费，值得单独测试它能多处理多少复杂改期或例外请求。[试验摘要与研究设计][penn]

**中国市场也有两种采购入口。** 阿里云伶鹊把智能外呼、语音热线和联络中心放在同一产品体系中。百度智能云客悦提供人群筛选、批量外呼、话术配置和通话结果分析。对已经使用这些云服务的企业，能用现有线路和客户数据迅速上线，本身就是与独立外呼平台比较的理由。[阿里云伶鹊][aliyun] · [百度智能云客悦][baidu]

### 从每分钟报价算到每次实际到场

假设一家门店要回拨 **1,000 位**已同意联系的询价客户。下表所有数量和费率均为教学假设。观察窗口相同，一人只算一次预约和到场。

| 这一批回访发生了什么 | 怎样核算 |
| --- | --- |
| 共拨 1,200 次，联系到 400 人，累计计费 1,200 分钟 | 每人平均拨 1.2 次，名单触达率 40%。语音信箱可能产生计费分钟，不能算成触达本人 |
| 语音、模型和线路合计每分钟 0.15 美元，另有每次拨号 0.01 美元 | 通话费 180 美元，拨号费 12 美元。实际合同若设每通最低收费，要按其规则逐通计算 |
| 本批次分摊平台与实施费 48 美元，人工接手和核查 60 美元 | 总成本为 **300 美元** |
| 60 人预约，最终 40 人到店 | **每次预约 5 美元，每次实际到场 7.50 美元**。到场数来自门店记录 |

这 40 人里，多少人本来就会来？假设随机分出的另一组同样有 1,000 位询价客户，沿用原流程花 180 美元，30 人到场。新流程多花 120 美元，多带来 10 人，**每新增一次到场花 12 美元**。如果财务部门要判断是否扩量，就用这个数与一次到场带来的预期贡献毛利比较。两组从同一来源的名单中随机抽取，用相同标准记录到场、费用和观察期限。

公开案例有时只披露了其中一段。澳大利亚购车经纪商 Rodar 使用 Aircall 后，新询价到首次回拨的中位等待时间从约 16 小时降到上线首周约 5 小时，后来稳定在约 7 小时。这说明客户更快收到回电。要估计多卖了多少辆车，还需要同一批客户的到场、成交和对照组数据。[Aircall 与 Rodar 案例][rodar]

### 如何判断外呼市场发展到了哪一步

2026 年 11 月，Retell 披露公司收入按当时水平年化达到 **1 亿美元**，平台每月处理 **超过 1 亿通电话**。两个数字均涵盖呼入和外呼，年化收入按当期水平折算，外呼收入占比尚未单列。更直接的外呼信号是，同月 Retell 把批量拨号升级为持续跟进的 Dialer，Aircall 也开始报告外呼结果和转人工失败情况。运营人员可以查到一条线索在哪一步中断，再决定是让 AI 重拨、改发短信，还是让人工接手。[Retell 公司披露][retell-scale] · [Retell Dialer][dialer] · [Aircall 更新][aircall-price]

从供应商看，分钟计费把接通率、转化率的波动留给买家，模型与线路采购价则影响供应商每分钟能赚多少。结果计费把一部分转化风险移给供应商，这也解释了为什么 Aloware 要先用客户自己的流量试点，再确定单价和最低量。行业厂商多承担了系统集成，能否把同一流程复用到下一个客户，会影响实施成本。公开的分钟价可以解释各家靠什么赚钱，无法直接反推出毛利率。[Vapi 定价][vapi] · [Aloware 合同口径][aloware] · [HappyRobot 行业部署][happyrobot]

## 企业呼入，从接起电话到办完业务

小门店最先遇到的问题是忙起来漏接电话。ElevenLabs 将声音能力做成现成前台 Reception.ai，Basic 版月付 **29 美元**起，套餐带使用额度。门店可以配置哪些服务允许直接预约、哪些只收集询价。连锁航空公司的难点则是旅客在同一句话里切换语言，坐席要从订座系统取到正确记录，复杂请求还要带着上下文转给人工。[Reception.ai 套餐][reception] · [可预约服务设置][reception-services] · [菲律宾航空案例][pal]

菲律宾航空于 **2026 年 4 月**在三条菲律宾热线部署 Sierra 的语音坐席，能听英语、他加禄语和两者混用的 Taglish，并接入订座与航班状态系统。上线后，团队发现旅客容易混淆两个会员等级。改写一个问题后，该转接流程的错转率从 **15.5% 降到 7.2%**。这项改进来自通话记录和实际转接结果，单听一段演示很难发现。[Sierra 与菲律宾航空案例][pal]

采购整套企业客服时，**Sierra 和 Decagon 是直接竞对**。Sierra 按约定业务结果收费，Decagon 允许按会话或解决件数收费，并由客服团队维护自然语言操作规程。现有联络中心 Genesys、NiCE 也可以在同一套人工坐席和路由系统内提供 AI。另一方向来自企业语音厂商 PolyAI，12 月 1 日宣布向企业自己的业务和技术团队开放搭建平台。客服团队现在既可以采购办结结果，也可以保留流程设计权。比较解决率时要约定客户在几天内再次来电算重开，否则挂断也容易被当成办结。[Sierra 商业模式][sierra] · [Decagon 商业模式][decagon] · [Genesys][genesys] · [NiCE][nice] · [PolyAI 公告][poly]

## 个人助理、陪伴与陪练，用户为什么回来

### 个人助理靠账户和办事权限

2026 年 11 月 17 日，Google 展示了 Gemini 替车主同时致电两家维修店、找到合适时段、订好后写入日历的流程。代打电话率先在美国部分地区提供。这里有两段不同的交互，用户对助理交代偏好，助理再向商家说话。能够读日历、取得必要授权、确认商家真的接受预订，决定了它能替人省几步。[Google 任务功能与地区说明][gemini] · [Gemini Live 语音入口][gemini-live]

Amazon 的 Alexa+ 从家庭音箱、Alexa 应用和既有账户切入，在美国是 Prime 会员权益，可通过对话管理家庭设备和预约。这个市场的商业回报可以体现在会员续费和服务使用上，每次语音对话都可能没有单独标价。评价个人助理，可以抽查十件用户委托的事，看有几件办对、几件仍要用户再打一通电话。[Amazon Alexa+][alexa]

### 陪伴产品卖的是下一次交谈

Replika 可以和用户通话，高阶订阅强调记忆和个性化。到了第二周，可以观察它还记不记得用户上次提到的人，以及用户是否愿意接着聊。ElliQ 面向居家长者，会员费含设备租赁、软件和支持，纽约州老龄事务办公室也有合作项目。前者通过应用订阅获得收入，后者还需要家庭或机构接受设备的租赁和维护安排。[Replika 通话][replika] · [Replika 订阅][replika-ultra] · [ElliQ 会员模式][elliq] · [纽约州项目进展][nysofa]

这类产品的分发还受应用商店规则影响。Apple 在 2026 年 11 月新增年龄分级描述，涉及虚拟伴侣与用户进行性或浪漫互动的应用，最低分级为 18+。研究陪伴市场时，角色娱乐、成人关系和长者陪伴应分别看目标人群、持续使用意愿和分发渠道。[Apple 分级更新][apple]

### 陪练有可以检验的学习目标

Speak 把口语对话接入课程，按订阅等级提供个性化练习和纠错。Duolingo 将与角色的视频通话放进学习路径。它在 2026 年 11 月的股东信中披露，新 Super 订户已开始获得不限次 Video Call，计划年底前覆盖所有 Super 订户，并决定逐步停用更贵的 Max 档。一次对话的成本下降后，语音练习从高价档卖点变成了扩大主力订阅价值的手段。比较两类产品时，可以让学习者一周后换个角色、脱离提示再完成同一个口语任务。[Speak 产品与订阅][speak] · [Duolingo 第三季度股东信][duolingo]

## 门店与设备，在嘈杂环境里完成一笔交易

得来速车道里，顾客说“第二份不要芝士”，系统要知道改哪一份、当地菜单是否允许、订单有没有正确传到后厨。Wendy’s 与 Google 合作开发 FreshAi 来接车道点单。SoundHound 则把点单作为服务卖给连锁品牌，在 2026 年第三季度披露一家披萨连锁又把 AI 点单扩展到近 100 家门店。前者体现品牌自建，后者体现供应商跨品牌销售。考察这类部署，要到午餐高峰看每车耗时、错单和店员接管率，单看铺了多少门店只能说明覆盖范围。[Wendy’s FreshAi][wendys] · [SoundHound 季度业务更新][soundhound] · [SoundHound 服务订阅模式][soundhound-10q]

## 回到产业链，谁给谁供货

同一通客服电话，有人卖线路，有人卖声音，有人卖搭坐席的工具，也有人对退款能否办结负责。企业把哪一步交给供应商，决定了它会收到怎样的报价。

| 企业采购什么 | 自己还要做什么 | 典型供应关系 |
| --- | --- | --- |
| 语音 API，即可嵌入软件的接口 | 工程团队将语音识别（把话转成字）、语音合成（把字读出声）或实时语音模型接入自己的业务 | Deepgram 从实时识别切入，ElevenLabs 从声音生成切入。两家也都提供整套 Agent 产品。火山引擎于 2026 年 11 月增加可同时理解画面与声音的实时模型。[Deepgram][deepgram] · [ElevenLabs][eleven] · [火山引擎产品动态][volc] |
| 电话坐席搭建平台 | 企业定义对话、业务权限、异常处理并持续测试 | Retell、Vapi 处理实时通话，可选用上游声音供应商。Retell 的价目中就有 ElevenLabs 声音。线路商 Twilio 也在 11 月公布轮次判断和语音识别故障切换能力。[Retell 组件价目][retell-price] · [Vapi 定价][vapi] · [Twilio 公告][twilio] |
| 能处理业务的应用 | 业务部门给出政策、系统权限和验收标准 | Sierra 和 Decagon 争企业客服预算，HappyRobot 争物流运营预算，Reception.ai 争门店前台预算。供应商承担的业务范围不同，对“成功一次”的约定也不同。[Sierra][sierra] · [Decagon][decagon] · [HappyRobot][happyrobot] · [Reception.ai][reception] |

**读一家新公司的时候，可以从一通电话倒着查。** 谁能在日历、订单或运单里确认事情办成了？谁为这个结果付费？这家供应商交付了其中哪一步？换了它，客户需要重接一个声音接口，还是要迁移整套预约和人工接手流程？回答这几个问题，就能找出它的直接竞争对手，也知道下一步该看每分钟价格、每次办结成本，还是用户续订。对打断、轮次判断和实时语音架构感兴趣，可接着读[双工对话技术笔记]({% post_url notes/2026-12-03-note-on-duplex-conv %})。

[fcc]: https://docs.fcc.gov/public/attachments/FCC-24-17A1.pdf
[ftc]: https://www.ftc.gov/business-guidance/resources/complying-telemarketing-sales-rule
[pumpkin]: https://www.regal.ai/case-study/pumpkin
[dhl]: https://group.dhl.com/en/media-relations/press-releases/2025/dhl-boosts-operational-efficiency-and-customer-communications-with-happyrobots-ai-agents.html
[happyrobot]: https://www.happyrobot.ai/customer-story/dhl
[vapi]: https://vapi.ai/pricing
[retell-price]: https://www.retellai.com/pricing
[dialer]: https://www.retellai.com/changelog/retell-dialer
[bland-sales]: https://www.bland.ai/solutions/outbound-sales
[bland-price]: https://www.bland.ai/pricing
[bland-billing]: https://www.bland.ai/enterprise-ai-voice-agents
[regal-cost]: https://www.regal.ai/blog/cost-of-ai-agents
[vogent]: https://aircall.io/en-gb/blog/news/aircall-vogent/
[aircall-campaigns]: https://aircall.io/blog/features/ai-voice-agents-oct-roundup/
[aircall-price]: https://support.aircall.io/en-gb/articles/40872673673629
[aloware]: https://aloware.com/ai-voice-agent/outcome-based-pricing
[penn]: https://pubmed.ncbi.nlm.nih.gov/42418615/
[aliyun]: https://help.aliyun.com/zh/ccs/what-is-lingque
[baidu]: https://cloud.baidu.com/product/ccc.html
[rodar]: https://aircall.io/customer-stories/rodar/
[retell-scale]: https://www.retellai.com/blog/retell-100m-revenue-run-rate
[reception]: https://elevenlabs.io/docs/reception-ai/billing/plans-and-pricing
[reception-services]: https://elevenlabs.io/docs/reception-ai/scheduling/services
[pal]: https://sierra.ai/customers/philippine-airlines
[sierra]: https://sierra.ai/product
[decagon]: https://decagon.ai/vs/sierra
[genesys]: https://www.genesys.com/pricing
[nice]: https://www.nice.com/products/cxone
[poly]: https://www.prnewswire.com/news-releases/polyai-opens-its-voice-platform-and-models-to-the-builders-who-know-their-customers-best-302953454.html
[gemini]: https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/
[gemini-live]: https://blog.google/innovation-and-ai/products/gemini-app/productivity-features-gemini-live/
[alexa]: https://www.aboutamazon.com/what-we-do/devices-services/alexa-plus
[replika]: https://help.replika.com/hc/en-us/articles/5040453297293-Can-Replika-be-my-virtual-assistant
[replika-ultra]: https://help.replika.com/hc/en-us/articles/37292892831885-What-is-Replika-Ultra
[elliq]: https://elliq.com/pages/faqs
[nysofa]: https://aging.ny.gov/system/files/documents/2026/02/nysofa-elliq-project-update-2026.pdf
[apple]: https://developer.apple.com/news/?id=yxkh08us
[speak]: https://www.speak.com/
[duolingo]: https://investors.duolingo.com/static-files/237bf3ed-3e73-40ea-a08b-aaea2e291266
[wendys]: https://www.wendys.com/blog/wendysr-square-deal-blog/transforming-ordering-experience-wendys-freshai-update
[soundhound]: https://investors.soundhound.com/news-releases/news-release-details/soundhound-ai-reports-record-q3-revenue-and-guides-sustained
[soundhound-10q]: https://investors.soundhound.com/static-files/c700db69-17cf-47bc-aa9e-775940169c51
[deepgram]: https://deepgram.com/product/voice-agents
[eleven]: https://elevenlabs.io/agents
[volc]: https://docs.volcengine.com/docs/doubao-voice/product-dynamics-1?lang=zh
[twilio]: https://investors.twilio.com/news-releases/news-release-details/twilio-unveils-voice-ai-capabilities-businesses-deploy-natural
