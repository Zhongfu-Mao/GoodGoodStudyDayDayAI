---
title: "AI 雷达日报：2026-12-15"
date: 2026-12-15
category: radar
cadence: daily
radarFormat: 2
lang: zh
plainSummary: "OpenAI 开始在 Mac 推出可实时操控桌面的 Skydive。Gemini 的新 Agent 先向四国开放，Live 则能在通话结束后继续任务。Oracle 云基础设施收入大增，提前交付也让资本开支前移。"
coverImage: /images/radar/daily-ai-radar-2026-12-15-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-15.mp3
audioDuration: 1370
audioSize: 10964367
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
draft: false
tags: []
---

## 本期重点

- [Skydive 开始在 Mac 上推出。用户可以一边看 ChatGPT 操作桌面，一边改指令或接手。](#radar-skydive-mac-rollout)
- [Gemini 把提问、计划和后台任务放进一个对话，新 Agent 先向四国开放；手机端 Live 的覆盖范围不同。](#radar-gemini-agent-live-rollout)
- [Oracle 提前交付数据中心容量，带动云基础设施收入增长，也让资本开支前移。已完成的融资与未来资金是否充足是两回事。](#radar-oracle-q2-capacity-cashflow)

## 产品与真实采用

### OpenAI 在 Mac 推出 Skydive：看着它操作，随时接手

<a id="radar-skydive-mac-rollout"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-14
- 链接：https://openai.com/index/meet-skydive/
- 摘要：OpenAI 开始在 macOS 版 ChatGPT 应用推出 Skydive。用户可打字或开口，让它在桌面应用里点击、输入和切换界面；执行中可以改指令、移动鼠标接手，或直接停止。此次面向欧洲经济区、英国和瑞士以外的 Pro 用户，以及全球的 Business Premium 用户；Windows 尚未开放，使用会计入现有 ChatGPT 和 Codex 的额度。

  OpenAI 用同一个 GPT-6.1 Terra 比较新旧电脑操作方式：Skydive 在默认档位下，从看到新信息到点击的响应速度是旧版 Fast 档位的 17 倍；在 OSWorld 2.1 桌面基准上，完成一项任务约需 2 分钟，旧版约需 11 分钟，完成准确率相近。这是 OpenAI 自测的两种指标，不能把单次动作的提速套到整项任务上；软件或网页加载慢时，它也得等。

<!-- radar-visual:skydive-mac-rollout-source -->
[![上方按获取截图、传图、操作和新截图依次排列，下方视频、语音与操作共用一条时间轴](<https://images.ctfassets.net/kftzwdyauwt9/kelmdpx32kKDJ1PzZTPnX/9521875fc7cd549bdc03e5a3707488ec/meet-skydive-filmstrip-desktop-light.png?w=3840&q=90&fm=webp>)](<https://images.ctfassets.net/kftzwdyauwt9/kelmdpx32kKDJ1PzZTPnX/9521875fc7cd549bdc03e5a3707488ec/meet-skydive-filmstrip-desktop-light.png?w=3840&q=90&fm=webp>)

*上方每次操作后都要再取一张截图。下方即使在点击时也能接收桌面画面，用户可以边看边改口。 图片来源：[OpenAI](https://openai.com/index/meet-skydive/)。点击图片查看原尺寸。*
<!-- /radar-visual:skydive-mac-rollout-source -->

### Gemini 把新 Agent 放进一个对话，Live 挂断后还能继续干活

<a id="radar-gemini-agent-live-rollout"></a>

- 来源：Google
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-14
- 链接：https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/
- 摘要：Google 开始向美国、加拿大、澳大利亚和韩国符合条件的用户免费推送 Gemini 的新 Agent。它在同一对话里保留提问和计划的上下文：用户可以先查博物馆的开放时间，再把后续事务交给它在后台处理。经连接的邮箱和日历也可用来生成提醒。发消息、完成购买等重要操作仍需用户确认。此前免费的日常 Tasks 能力面向 190 多个国家，但那不是此次新 Agent 的开放范围。

  Android 和 iOS 的 Gemini Live 走另一条推送路径：在 Live 已提供的市场中支持 70 多种语言和方言，暂不包括英国和欧洲经济区。用户可以通过语音、相机或共享屏幕交代任务，结束通话后后台工作仍可继续。

### Apple 27.3 扩展 Siri AI，手表的两项语音功能仍在测试

<a id="radar-apple-siri-273-beta-boundary"></a>

- 来源：Apple Newsroom、TechCrunch
- 来源渠道：官方、新闻报道
- 证据性质：公开披露
- 原始日期：2026-12-14
- 链接：https://www.apple.com/newsroom/2026/12/apple-expands-siri-ai-to-be-even-more-helpful-with-27-3-software-updates/
- 摘要：Apple 开始推送 27.3 软件更新。支持的设备上，仍处于测试阶段的 Siri AI 可以在更多 Apple 应用中完成复杂操作，比如按要求整理照片，或把一批特定邮件移到指定文件夹。iPhone、iPad、Mac、Apple Watch 和 Vision Pro 上新增繁体中文、挪威语、土耳其语和越南语；可用性仍取决于设备、语言和地区。

  但 Apple Watch 上用于总结现场对话的 Siri Recap，以及回看刚才说了什么的转录功能 Live Rewind，都没有随正式版开放。Apple [向 TechCrunch 确认](https://techcrunch.com/2026/12/14/apple-says-siri-recap-and-live-rewind-wont-ship-with-its-latest-software-update/)，两项功能仍留在开发者测试版和公开测试版，团队正在改进并处理反馈，未给出正式开放日期。

<!-- radar-visual:apple-siri-273-beta-boundary-source -->
[![iPhone 上的 Siri 对话显示，原定 12 月 8 日的会议收到 12 月 9 日早上的改期提议](<https://www.apple.com/newsroom/images/2026/12/apple-expands-siri-ai-to-be-even-more-helpful-with-27-3-software-updates/article/Apple-Siri-AI-app-intents_inline.jpg.large.jpg>)](<https://www.apple.com/newsroom/images/2026/12/apple-expands-siri-ai-to-be-even-more-helpful-with-27-3-software-updates/article/Apple-Siri-AI-app-intents_inline.jpg.large.jpg>)

*用户只说按下次空闲时间改约。Siri 找到次日 8:00 至 8:30，回复的是已提议新时间，没说另一方已接受。 图片来源：[Apple](https://www.apple.com/newsroom/2026/12/apple-expands-siri-ai-to-be-even-more-helpful-with-27-3-software-updates/)。点击图片查看原尺寸。*
<!-- /radar-visual:apple-siri-273-beta-boundary-source -->

## 产业与治理

### Oracle 云基础设施营收增长 146%，提前交付也让支出前移

<a id="radar-oracle-q2-capacity-cashflow"></a>

- 来源：Oracle / PR Newswire
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-14
- 链接：https://www.prnewswire.com/news-releases/oracle-announces-strong-q2-results-beating-revenue-guidance-by-nearly-1-billion-302966986.html
- 摘要：Oracle 披露，2027 财年第二季度总营收约 221 亿美元，同比增长 38%；云基础设施（IaaS）营收约 100 亿美元，同比增长 146%。公司称，得州阿比林的吉瓦级 AI 数据中心园区提前完工，提前交付容量支撑了云收入增长，也让相关资本开支前移。该季度经营现金流约为正 64 亿美元，但扣除资本开支后的自由现金流约为负 244 亿美元。

  Oracle 当季已完成普通股和优先票据发行，扣除发行费用前合计筹资约 200 亿美元。发行完成后，管理层表示，结合客户预付款、客户提供硬件和供应商融资等安排，2027 至 2030 财年投资周期所需资金已落实，但不包括现有债务的再融资。发行已经完成，资金能否覆盖整个投资周期仍是公司的前瞻判断；它也不代表自由现金流已经转正。

### Perplexity CEO 披露：上一轮融资的估值为 350 亿美元

<a id="radar-perplexity-valuation-disclosure"></a>

- 来源：Aravind Srinivas（Perplexity）
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-14
- 链接：https://www.linkedin.com/feed/update/urn:li:activity:7538273805308391425/
- 摘要：Perplexity 联合创始人兼 CEO Aravind Srinivas 在年末更新中说，上一轮融资已按 350 亿美元估值完成，NVIDIA 提供了重要支持。他没有披露该轮融资额、NVIDIA 的具体出资额，也没说明估值是投前还是投后。

  这次新增的是公司对上一轮估值的公开披露。350 亿美元不是 Perplexity 募到的资金，发帖日期也不等于交易交割日。

### AWS 与新加坡签署备忘录，拟新增 100 MW 数据中心容量

<a id="radar-aws-singapore-100mw-mou"></a>

- 来源：AWS、Singapore Economic Development Board
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-14
- 链接：https://press.aboutamazon.com/aws/2026/12/aws-and-edb-sign-memorandum-of-understanding-on-proposed-100mw-of-new-data-centre-capacity-in-singapore
- 摘要：AWS 与新加坡经济发展局（EDB）签署谅解备忘录，拟在新加坡向 AWS 额外分配 100 MW 的数据中心容量，服务本地企业、公共部门和面向区域市场的企业。双方也将在备忘录框架下探索如何推动 AI 应用并培养相关人才。

  双方还在敲定容量分配的条款。100 MW 是拟分配规模，不是最终批准或已经投产的容量，也不代表用户现在就能采购到相应的云资源。

### Kara 获 820 万美元种子轮融资，用人造金刚石给芯片导热

<a id="radar-kara-diamond-seed"></a>

- 来源：Aarin Jhaveri（Kara）、TechCrunch
- 来源渠道：官方、新闻报道
- 证据性质：公开披露
- 原始日期：2026-12-14
- 链接：https://www.linkedin.com/posts/aarin-jhaveri_today-were-excited-to-announce-our-82m-activity-7538299288586502144-X4_V
- 摘要：Kara 创始人 Aarin Jhaveri 宣布，公司完成 820 万美元种子轮融资，由 Initialized Capital 领投，Y Combinator 和 Paul Graham 等天使投资人参投。[据 TechCrunch 采访](https://techcrunch.com/2026/12/14/kara-raises-8-2m-to-cool-ai-chips-with-lab-grown-diamonds/)，Kara 现阶段做的是把人造金刚石制成芯片上的热扩散层，把局部热点的热量摊到更大的面积，再交给现有风冷或液冷系统带走；它并没有用金刚石制造 AI 处理器。

  Kara 已开始交付样品，并有试点协议和采购订单。芯片与金刚石能否贴合是关键：接合处即使只有很小的缝隙，也会妨碍导热。公司尚未公布自己产品的性能数据，样品和试点也不能说明方案已规模部署。

## 构建与运行

### Windows App SDK 的实验版为视频超分辨率加入 GPU 支持

<a id="radar-windows-small-vsr-models"></a>

- 来源：Microsoft Applied Sciences Group
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-12-14
- 链接：https://commandline.microsoft.com/small-models-real-time-frames-bringing-streaming-super-resolution-to-windows-11-pcs/
- 摘要：微软把视频超分辨率和增强做成七个小型非生成模型，分别处理人脸、画面中的文字、游戏串流和视频防抖等四类场景。约 200 KB 指的是其中在人脸场景使用的 INT8 CPU 模型。其 FoldNet 方法在训练时用多条并行分支，训练结束后将能线性合并的分支折叠成单个卷积，让设备在逐帧处理时不用再运行整套训练网络。

  这些模型进入了 Windows App SDK 2.6.6 实验版，除了 CPU 和 NPU 路径，这次新增 GPU 支持，具体可用的路径取决于场景和硬件。开发者仍需在应用中接入视频超分辨率（VSR）API，不是所有 Windows 应用自动获得画质提升。面向游戏的系统级 Auto SR 则是另一条交付路径，已在 11 月 10 日正式推出。

<!-- radar-visual:windows-small-vsr-models-source -->
[![同一块控制面板的两幅局部画面，红色按钮下方的小字在右图中边缘更清楚](<https://commandline.microsoft.com/wp-content/uploads/2026/12/Figure2.png>)](<https://commandline.microsoft.com/wp-content/uploads/2026/12/Figure2.png>)

*看红色按钮下方的 Munich 和右下角的 OT Network。左边是摄像头输入，右边是文字增强结果；这里比较的是字形边缘，不是文字识别率。 图片来源：[Microsoft Applied Sciences Group](https://commandline.microsoft.com/small-models-real-time-frames-bringing-streaming-super-resolution-to-windows-11-pcs/)。点击图片查看原尺寸。*
<!-- /radar-visual:windows-small-vsr-models-source -->

### ChatGPT 广告系统访谈：让模型决定怎么找，但回答不等广告

<a id="radar-chatgpt-ad-stack-interview"></a>

- 来源：ByteByteGo
- 来源渠道：Newsletter、博客
- 证据性质：记者调查
- 原始日期：2026-12-14
- 链接：https://blog.bytebytego.com/p/how-openai-built-chatgpts-ad-stack
- 摘要：ByteByteGo 在 12 月 14 日发布对 OpenAI 工程师 Ritendra Datta 和 Karthik Gopalratnam 的访谈，讲的是 ChatGPT 已有广告系统的内部设计，不是广告首次上线。系统保留多轮会话的状态，由一个专门后训练的语言模型判断有没有商业意图、何时调用检索工具，以及候选不合适时要不要换一个查询重试。点击概率这类预测仍由传统模型承担，最终竞价也仍由专门的工具执行。

  广告选择和回答生成并行。如果广告没能及时准备好，这一轮就不显示广告，回答不会等它。这个设计把「找到候选」、「选出胜者」和「实际展示」分开：赢得竞价的广告，也可能因为来不及送达而没有出现在对话里。

## 延伸阅读

### LangSmith 如何让一次对话变成持续排查

<a id="radar-langsmith-persistent-agent-design"></a>

- 主题：构建与运行
- 来源：LangChain
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-12-14
- 链接：https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent
- 摘要：LangChain 的工程文章解释了如何把 LangSmith Chat 并入 Engine，让原先回答单次提问的聊天界面，也能持续检查智能体的运行轨迹。Slack 里的身份设计尤其值得参考：同一讨论串中，不同发言者各有自己的智能体会话；每次查数据都按当前发言者的权限执行，不沿用上一位同事的访问权限。

  持续任务也不必一律交给模型。简单阈值由告警规则监测，需要判断变化才安排定时检查；定时任务绑定提出请求的人，运行时再检查权限，条件达成后可以停止。LangChain 还用 61 项以真实使用为基础的任务做内部评估，既检查最后的结果，也检查智能体是否真的完成了关键操作。

<!-- radar-visual:langsmith-persistent-agent-design-source -->
[![LangSmith 或 Slack 经身份验证连接 Ask Engine，再由 LangSmith 的 MCP 服务核查数据权限](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b20234490302890e5342a46_ask-engine-02-architecture.png>)](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b20234490302890e5342a46_ask-engine-02-architecture.png>)

*沿着图中的 as you 看：Slack 身份先关联到发言人的 LangSmith 账号，右侧服务再按该账号核查数据权限。中间负责对话的沙箱不保管凭据。 图片来源：[LangChain](https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent)。点击图片查看原尺寸。*
<!-- /radar-visual:langsmith-persistent-agent-design-source -->

### 从 agent loop 到 factory：多人并行时，难的是把结果合起来

<a id="radar-agent-loop-harness-factory"></a>

- 主题：构建与运行
- 来源：Daily Dose of Data Science
- 来源渠道：Newsletter、博客
- 证据性质：观点推演
- 原始日期：2026-12-14
- 链接：https://blog.dailydoseofds.com/p/agent-loop-vs-harness-vs-factory
- 摘要：这篇文章把编程智能体拆成三层：loop 是模型调用工具、读结果再决定下一步的循环；harness 为单个智能体接好工具、上下文和约束；factory 管的是多份工作如何隔离、审查和合并。第二个智能体加入后，同一个文件可能被两边同时修改；两个分支各自通过测试，合在一起也不一定能过。

  作者建议让每项工作进入独立的 Git worktree，由未参与编写的一方审查，再把获准的分支逐个合并，每次都对合并后的代码重跑测试，并保留对应工单的执行记录。它把已有的工程习惯用到多智能体协作上，并未提出一个新框架，也没有量化这套做法的收益。
