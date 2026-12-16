---
title: "AI 雷达日报：2026-10-26"
date: 2026-10-26
category: radar
cadence: daily
radarFormat: 2
lang: zh
tags: []
coverImage: /images/radar/daily-ai-radar-2026-10-26-infographic-imagegen-20261030.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-10-26-5b9c944b6b55e8c6a42f81a369803217aaeb6c0d871bbe831e4b7a32c20bd7b9.mp3
audioDuration: 921
audioSize: 7369018
audioNotice: "封面与 AI 播客保留首发版的 4 条选题。正文另补 5 条，共 9 条。"
draft: false
plainSummary: "Terra 的单价、AI 初面省下的排期时间和具身智能比赛的成绩，各自能说明什么？另看按需加载技能和推理服务升级。"
---

Terra 的单价、AI 初面省下的排期时间和具身智能比赛的成绩，各自能说明什么？另看按需加载技能和推理服务升级。

## 本期重点

- [AI 接手部分初面，招聘工时为什么能减半](#radar-peoplex-first-interviews)
- [Terra 的标准单价更低，一项电脑任务实际花费多少仍取决于用量](#radar-terra-visual-computer)
- [上海具身智能大赛收官，23 个赛项怎样接上产线](#radar-gdps-embodied-benchmark)

## 产品与真实采用

### 日本招聘企业 En把部分初面交给 AI，每天省下的约百分钟原本用来排期

<a id="radar-peoplex-first-interviews"></a>

- 来源：PeopleX
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-10-26
- 链接：https://prtimes.jp/main/html/rd/p/000000316.000139786.html
- 摘要：人力资源公司エン在合同制员工和部分正式员工的社会招聘中，用 AI 面试取代人事部门的第一轮面试。候选人可自行安排时间，后续面试官沿用初面的记录继续追问。供应商 PeopleX 称，原本每天约 100 分钟的排期工作不再需要，相关招聘工时减半。两家公司通过合资企业提供这套服务，数字来自导入案例。少排日程、同一时间能见更多人，可以解释招聘提速；至于是否错过合适的人，仍需另看候选人退出率、复核改判和入职后的表现。

### MarCoP 给营销助手一份汇总数据，不必逐个交出广告平台账号

<a id="radar-marcop-marketing-data"></a>

- 来源：プラウドエンジン
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-10-26
- 链接：https://prtimes.jp/main/html/rd/p/000000007.000087719.html
- 摘要：日本公司プラウドエンジン推出营销数据服务 MarCoP。按发布说明，各广告平台的认证信息留在客户的 Google Workspace 环境内，AI 通过 MarCoP 自己签发的凭据，在约定范围里调用服务。不同平台的数据先汇总加工，再随判断指标和业务规则一起提供给模型。以比较获客成本为例，若两家平台对“转化”的定义不同，先统一统计口径比让模型读两张原始表更重要。原始凭据留在客户侧，也不等于汇总数据不会送到外部，接入前仍要确认传送字段和保留期限。

### Open WebUI 加入按需加载，选中技能不再一定每轮都带上全文

<a id="radar-open-webui-skill-loading"></a>

- 来源：Open WebUI
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-10-25
- 链接：https://github.com/open-webui/open-webui/releases/tag/v0.12.4
- 摘要：在 Open WebUI 0.12.4 中，管理员可以让聊天中选定或绑定到模型的技能先只列一张清单，用到时再读完整指令。用户在消息里直接点名的技能仍会立即加载。这个选项默认关闭，启用还需要内置的 Skills 工具。对于装了很多工作流程的团队，节省多少输入量取决于每轮真正需要几个技能。可以把“按名称要求生成周报”和“请整理过去七天变动”并排测试：前者走显式加载，后者才考验模型能否自己找对流程。加载指令和获得执行权限仍是两件事。

### Seam Cutter：长截图的中间裁切，也改变了证据含义

<a id="radar-seam-cutter-tool"></a>

- 来源：Simon Willison
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-10-25
- 链接：https://simonwillison.net/2026/Oct/25/seam-cutter/
- 摘要：Simon 介绍的小工具可横向或纵向切开图片，再相对滑动两侧，移除中间一段。他的需求来自手机拼接长截图后，还想删掉转写里无关的提示词。

普通裁切保留一个矩形区域，这里则让两块原本分开的内容接在一起，适合清理长图。它是具体工作流的小工具，不是图像生成或通用视觉能力演示。分享处理后的对话截图时应说明删减，不能再把相邻段落当作原始连续记录。

<!-- radar-visual:seam-cutter-tool -->
[![长图去除中间一段后拼接上下两侧的机制示意](/images/radar/daily-ai-radar-2026-10-26-seam-cutter-tool.webp)](/images/radar/daily-ai-radar-2026-10-26-seam-cutter-tool.webp)

*左为完整长图，中间移除灰色段并滑动两侧，右为保留上下内容的较短图。此为机制示意，不是工具真实界面；裁切后的图不再是完整原始记录。 图片来源：[AI Radar illustration / Simon Willison](https://simonwillison.net/2026/Oct/25/seam-cutter/)。点击图片查看原尺寸。*
<!-- /radar-visual:seam-cutter-tool -->

## 能力与证据

### GPT-6.1 Terra：把视觉与电脑任务放到更低的标准单价上

<a id="radar-terra-visual-computer"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-10-26
- 时间说明：官方 RSS 的发布时间为 26 日 09:00（日本时间）。
- 链接：https://openai.com/index/introducing-gpt-6-1-terra
- 摘要：GPT-6.1 Terra 将视觉理解、电脑操作和写作放在同一个较低成本档位。标准 API 每百万输入 Token 1 美元、缓存输入 0.05 美元、输出 5 美元；官方称标准单价比 GPT-5.6 Terra 与 GPT-6.1 Sol 低 50%。单价下降不等于所有任务总成本都减半，还要计算实际用量、工具等待、重试与复核。

官方用 Agents’ Last Exam 的专业电脑任务说明能力与费用的组合：medium 档较 GPT-5.6 Terra 高 15 个百分点，任务成本约为三分之一。它包括从建筑图生成三维模型、逐镜头检查影片并制作时间码记录等任务，不是单独的视觉问答成绩。OSWorld 2.1 也按完成多步骤桌面任务评估；模型仍须在正确工具与权限内行动。

另两组结果应分开读：内部易诱发事实错误的提示集，在 low 档的错误率从 53.6%降到 16.7%；Terminal-Bench 4.0 在 max 档完成 50.3%的命令行软件任务，前代公布成绩为 21.5%。前者不是所有回答的错误概率，后者也不代表所有工程；官方仍建议最复杂编码使用 Sol 或 Astra。这些均是厂商报告，实际选型还需用自己的任务检验。

### Kimi 发布后的争议：把跑分、任务费用与订阅额度分开问

<a id="radar-kimi-evaluation-cost"></a>

- 来源：老范讲故事
- 来源渠道：博客
- 证据性质：观点推演
- 原始日期：2026-10-26
- 链接：https://lukefan.com/2026/10/26/kimi-k31-pr-backlash-ipo-gamble/
- 摘要：老范对 Kimi K3.1 Pro 发布后的评测展示、推广争议和用户额度体验提出批评。与 24 日的产品与权重开放进度相比，这篇评论新增的问题是：榜单分数、每 Token 报价和实际完成任务的费用，能否支持同一个“性价比”结论。

文章指出，最高思考档、不同硬件与从其他公开榜单取来的对手成绩，不能省略条件后直接拼成同场对照；每 Token 便宜，也可能被较长推理、工具调用和重试抵消。订阅显示的剩余百分比，则不足以独立解释一次任务消耗了多少资源。对使用者，更有操作性的比较是固定任务、推理档与验收标准，记录完成率、总费用、耗时和限额触发情况。

文中关于推广安排、资本压力与公司动机的说法属于作者评论，不能凭这篇文章认定其已获独立证实；作者的个人订阅体验也不是受控性能试验。它补充的是发布之后应追问的评价方法，不能把争议本身当作模型能力已被推翻。

### 上海具身智能大赛收官，23 个赛项怎样接上产线验证

<a id="radar-gdps-embodied-benchmark"></a>

- 来源：劳动观察 / 陈宁
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-10-25
- 链接：https://www.51ldb.com/shsldb/cj/content/01a172716a1ec001000066d533acd97d.html
- 摘要：10 月 25 日，全球开发者先锋大会暨国际具身智能技能大赛在上海闭幕。闭幕报道披露，本届竞赛共设九条重点赛道、23 个赛项，制造商、零售商和物流企业把现场任务带到赛场。中国电子技术标准化研究院等单位在会期发布“求索”EIBench 评测体系和五项工具。赛题给出了可反复比较的任务，评测体系则要解决不同团队如何用同一把尺子记录结果。以分拣为例，一次成功抓取之外，还得记录换包装后的失败率、人员介入次数和连续运行时间，才便于判断换到另一条产线是否可用。

## 构建与运行

### Xinference 接入 TensorRT-LLM，升级时让旧请求先跑完

<a id="radar-xinference-backend-swap"></a>

- 来源：Xorbits / Xinference
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-10-25
- 链接：https://github.com/xorbitsai/inference/releases/tag/v4.1.0
- 摘要：Xinference 4.1 把 TensorRT-LLM 接到统一的推理接口，Xavier 也把前缀缓存复用扩展到这个后端。对兼容的模型，已有输入的计算结果可以在不同推理引擎之间交接。另一项实验功能面向支持的 POSIX 部署：换服务进程时，先让已接收的请求和流式输出结束，再退出旧进程。两项功能要分别验证。让同一段长提示词重复出现，可以观察首个词元的等待时间；在升级时保持长回复不断流，测到的才是服务交接是否可靠。兼容列表之外的模型没有同样保证。

## 延伸阅读

### SAP 访谈：企业知识图谱负责理解，权限系统负责执行

<a id="radar-business-context-interview"></a>

- 主题：产品与真实采用
- 来源：The Rundown AI / SAP
- 来源渠道：Newsletter
- 证据性质：官方宣称
- 原始日期：2026-10-25
- 链接：https://www.therundown.ai/articles/sap-s-philipp-herzig-on-ai-built-for-business-data
- 摘要：这篇 SAP 合作访谈没有提供独立产品评测，但 CTO Philipp Herzig 把企业 AI 的两个问题分得很清楚：知道业务数据是什么意思，与有权据此采取行动，是两回事。

他用费用报销举例：生成一个表单应用，与在 40 个国家处理税务、权限和对账，不是同等难度。Knowledge Graph 给模型一张业务对象、关系与规则的地图，例如采购系统的供应商与财务系统中的同一主体；但规则被理解，不代表已经执行。行动仍应受用户权限和必要人工批准约束。

Company Memory 则保存异常为何批准、谁有权批准及结果。一次有效的例外不能自动成为新规则，业务负责人还要检查条件是否适用。这个设计比无区别堆文档更具体：需要保留决策的理由与作用范围，而不只是最终答案。

成本讨论也不只看 Token。访谈建议按复杂度、风险与上下文路由，简单摘要不必总用最强模型；对资产密集型企业，需求预测、维护与应收账款可能比写稿更有价值。表格模型以历史发票、到期日、实际付款日等字段预测延迟，再展示重要特征和相似案例供财务人员检查。文中的收款周期 50 天降至 45 天是收益情境举例，不是已经实现的业绩；解释特征影响也不等于证明改变付款条件一定导致某种结果。

<a id="radar-personal-shared-agent"></a>

相关阅读：Every 的 25 日[周回顾](https://every.to/context-window/anthropic-s-duet-gets-to-work)重述了[21日共享Agent的连接与权限设计](/radar/daily-ai-radar-2026-10-21/#radar-replaced-personal-agents)和[22日Duet个人体验](/radar/daily-ai-radar-2026-10-22/#radar-vibe-check-duet)。比较细节见这两篇。

[Simon 的 Terra 绘图实测与任务费用，见 27 日跟进。](/radar/daily-ai-radar-2026-10-27/#radar-terra-visual-computer)

*时间说明：窗口为 10 月 25 日 12:00 至 26 日 12:00（日本时间）。SAP 合作访谈只确认 25 日日期，时刻未核，列为延伸阅读。*
