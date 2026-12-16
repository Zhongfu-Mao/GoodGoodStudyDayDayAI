---
title: "AI 雷达日报：2026-11-09"
date: 2026-11-09
category: radar
cadence: daily
radarFormat: 2
lang: zh
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-09-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-11-09.mp3
audioDuration: 1143
audioSize: 9147016
audioNotice: "封面与 AI 播客保留首发版的 3 条选题。正文另补 7 条，共 10 条。"
draft: false
plainSummary: "英伟达董事会启动独立调查。Open WebUI 把编程助手接到终端，VistaPrint 公开广告实测，CrewAI 区分评测失败和答错。"
---

覆盖窗口：2026-11-08 12:00 至 2026-11-09 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [英伟达董事会宣布独立调查，尚未作出泄密结论](#radar-nvidia-independent-review)
- [Open WebUI 让编程助手在指定终端和目录里定时工作](#radar-open-webui-terminal-agents)
- [VistaPrint 的广告成本降幅，分母是平台归因的订单](#radar-vistaprint-order-bids)

## 产业与治理

### 英伟达独立董事将调查针对黄仁勋的外国情报活动报道

<a id="radar-nvidia-independent-review"></a>

- 来源：NVIDIA
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-08
- 链接：https://nvidianews.nvidia.com/news/statement-from-nvidia-board-of-directors
- 摘要：英伟达董事会宣布，就媒体所称创始人兼首席执行官黄仁勋成为外国情报活动目标一事，启动独立调查。调查由独立董事组成的委员会监督，另聘外部独立律师协助。董事会称，目前没有理由认为美国国家安全或公司机密已受损，仍对黄仁勋的领导有信心。公司这次确认的是谁来核查、核查哪些信息。董事会的初步表态既不能当作调查结论，也不能反过来把启动调查写成已证实泄密。下一项可核实的进展将是委员会是否披露调查结果或提出治理调整。

## 产品与真实采用

### Open WebUI 把编程助手接进对话，定时运行还要指定工作目录

<a id="radar-open-webui-terminal-agents"></a>

- 来源：Open WebUI
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-08
- 链接：https://github.com/open-webui/open-webui/releases/tag/v0.13.1
- 摘要：连接提供编程助手的 Open Terminal 后，Open WebUI 0.13.1 可以在模型菜单里选 Claude Code、Codex 或 Pi，并在对话里审批工具请求。每段对话只用一个助手。终端离线时，对话会回退到默认模型，旧答复仍显示原助手的名字。同一时间窗的 [0.13.3](https://github.com/open-webui/open-webui/releases/tag/v0.13.3) 又把终端、工作目录和助手一起存进定时任务，执行前先检查终端和助手是否可用，结果发回对话。排查“昨晚谁改了哪个仓库”，现在要同时核对运行环境和助手身份，不能只看聊天标题。

### VistaPrint 把 ChatGPT 广告目标从点击换成下单，怎样看约九成的降幅

<a id="radar-vistaprint-order-bids"></a>

- 来源：OpenAI / VistaPrint
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-09
- 链接：https://openai.com/ads/customers/vistaprint/
- 摘要：OpenAI 新披露的案例比较了 VistaPrint 在美国同一品类的两段投放。6 月 10 日到 7 月 7 日优化点击，7 月 8 日到 8 月 4 日改用“订单创建”作为转化信号，仍按有效点击付费。VistaPrint 称，按平台归因计算，每笔订单的广告成本下降约 90%。投放中还调过最高出价。两组发生在不同日期，用户和竞争环境未必相同，也没有未投放的对照组。这组数字支持继续测试出价目标，却不能证明广告带来的新增订单也便宜了九成。

### ChatGPT 图像生成错误增多，缓解后又观察了 77 分钟

<a id="radar-chatgpt-image-errors"></a>

- 来源：OpenAI Status
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-08
- 链接：https://status.openai.com/incidents/2j5saecd
- 摘要：日本时间 11 月 9 日零点 11 分，OpenAI 状态页确认 ChatGPT 图像生成的错误增多。零点 43 分采取缓解措施，转入观察；凌晨 2 点标记恢复。前后约 109 分钟里，有 77 分钟处在验证恢复的阶段，不能把整个时间段都算作完全停机。受影响清单只列出 ChatGPT 的图像生成功能，没有把文字对话或整套 API 列进去。若一批图稿有的已交付、有的只收到请求回执，宜先按任务核对成品，再决定重做哪些。公告没有说明根因。

### Thesis会议回顾：共享Agent任务，保留人的共同理解

<a id="radar-thesis-shared-understanding"></a>

- 来源：Every
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-11-08
- 链接：https://every.to/context-window/what-you-may-have-missed-at-thesis-2027
- 摘要：Every对11月5日Thesis: 2027会议的回顾，记录了Notion负责人Ivan Zhao关于不要放弃理解的提醒：工程师各自通过编码Agent改动项目，可能让负责代码的人逐渐失去整体认识；Notion团队把Agent工作放入共享看板，让人能看到彼此在做什么。这里关注团队的共同可见性，与单个Bot独占更新任务板的状态管理是不同层面。回顾还提到Mike Taylor把每次人工纠偏改写为可在新模型上重跑的是非检查。前者让任务与责任可见，后者让判断积累为回归依据；二者都不能替代审查代码和实际结果。文章由活动主办方撰写，包含讲者经验与演示，不是看板或评测方法提升团队效率的独立实验。

## 能力与证据

### SQLite解析实验：四种具体实现，不是C与Rust的通用排名

<a id="radar-sqlite-parse-number"></a>

- 来源：Simon Willison
- 来源渠道：博客、GitHub
- 证据性质：作者实测
- 原始日期：2026-11-08
- 链接：https://simonwillison.net/2026/Nov/8/sqlite-parse-number-c-vs-rust/
- 摘要：Willison让Claude Opus 5.5生成同一`parse_number()` SQLite扩展的四种实现及实验报告。函数按约定清除逗号、美元符号、英镑符号和百分号，例如`12.5%`得到12.5而非0.125；这不是通用金融数据规范化器。普通C版把小数交给`strtod()`，混合数据净耗时约67纳秒/行，两个Rust封装约41—46纳秒；C版加入有条件的十进制快路径后，同组数据降至约19纳秒。报告在双vCPU Linux虚拟机上处理200万行，取15次中最快值并减去基线扫描；还报告累计800万次模糊对照检查无不匹配。生成的代码、实验和结论都来自作者组织的AI辅助过程，没有独立复现。这里比较的是特定解析器、封装与分配开销；C仍承担手工缓冲区、溢出和`strtod()`区域设置等处理，不能把结果泛化为语言优劣。

<!-- radar-visual:sqlite-parser-paths -->
[![原创解释图：相同解析规则分别交给四种实现，再经test.py和fuzz.py检查](/images/radar/2026-11-09-sqlite-parser-paths.webp)](/images/radar/2026-11-09-sqlite-parser-paths.webp)

*原创解释示意：顶部两例先确定parse_number的约定，四个目录代表可替换的实现，底部表示测试与模糊对照。百分号只被移除，12.5%仍是12.5；图中没有性能排名，也不是独立复现实验。 图片来源：[GoodGoodStudyDayDayAI（基于Simon Willison公开实验 / 公開実験に基づく）](https://simonwillison.net/2026/Nov/8/sqlite-parse-number-c-vs-rust/)。点击图片查看原尺寸。*
<!-- /radar-visual:sqlite-parser-paths -->

## 构建与运行

### CS146S访谈：先理解Agent内部，再让代码库可验证

<a id="radar-cs146s-engineering"></a>

- 来源：Latent.Space
- 来源渠道：博客、播客
- 证据性质：观点推演
- 原始日期：2026-11-08
- 链接：https://latent.space/p/cs146s/
- 摘要：Mihail Eric在新访谈中介绍CS146S的第二轮教学，课程首次开设于2025年秋季，不是本期才出现的课程。15分15秒至18分31秒的讨论，从自建编码Agent的Harness内部，依次谈到上下文工程、工具设计、技能与配置，再进入Agent可用的代码库、代码审查和安全。所谓Agent-ready不只是放一份指令文件，还包括清楚的服务边界、文档和可验证的结果；代码生成变快后，审查可能成为新的瓶颈，因此可验证性也要进入审查流程。随后课程扩展到由CI/CD或事件触发的后台Agent与团队基础设施。讲者明确说部分方法仍在探索，不能把课程大纲当作已经验证的行业标准，也没有学生学习成效或通用生产率的对照结论。

### Docling 能单独取出 PDF 内嵌图片，资料入库还要核对图注

<a id="radar-docling-embedded-images"></a>

- 来源：Docling
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-08
- 链接：https://github.com/docling-project/docling/releases/tag/v2.149.0
- 摘要：一份论文转成纯文本后，标题、正文都在，关键的实验表却可能整张消失，因为作者贴的是图片。Docling 2.149.0 新增可选的 PDF 内嵌图片提取，也修复了另外两条转换路径：JATS 科学文献里用图片刊出的表格可以保留，HTML 图片与图注不再分离。三个改动分别针对不同格式，不能理解成所有 PDF 的表格都能还原成单元格。验收时可用同一张表的三份样本，先查原图还在不在，再查脚注能否对应，最后才核对数字是否识别正确。

### CrewAI 把评测进程出错记成运行失败，和答错分开

<a id="radar-crewai-evaluation-errors"></a>

- 来源：CrewAI
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-08
- 链接：https://github.com/crewAIInc/crewAI/releases/tag/1.15.38
- 摘要：一百道题有五次执行中断，剩下九十五道答对八十道。报表只给一个百分比，就看不出问题出在模型还是执行环境。CrewAI 1.15.38 将因错误退出的评测计为 run_failed，并给用量记录加上评测目标和每次评测的标识。普通运行命令遇到项目脚本失败也会返回非零退出码。团队据此可以同时报告有效覆盖率 95% 和已完成题目的正确率约 84%，另查五次失败。这里的数字是计算示例，版本本身不替团队选择分母，也不判断失败根因。

### OpenClaw 保留定时发送所选账号，重试也要用原来的身份

<a id="radar-openclaw-delivery-identity"></a>

- 来源：OpenClaw
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-08
- 链接：https://github.com/openclaw/openclaw/releases/tag/v2026.11.2
- 摘要：在同一套助手里接了两个账号，定时报表第一次没送达，重试时该用哪个账号发？OpenClaw 在 11 月 8 日（UTC）发布的 2026.11.2 版中，修订了定时投递和跨进程重试时保留发送者与账号的逻辑，也处理了重新载入配置时 Teams 路由和允许名单的保留问题。验收不能只看收件箱有没有新消息：可在两个测试账号之间切换默认值，再让一条排队的任务恢复，核对发送者、目的地和会话都与排队时一致。这项更新并未承诺消息一定只投递一次。
