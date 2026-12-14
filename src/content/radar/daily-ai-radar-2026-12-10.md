---
title: "AI 雷达日报：2026-12-10"
date: 2026-12-10
category: radar
cadence: daily
radarFormat: 2
lang: zh
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-10.mp3
audioDuration: 1388
audioSize: 11100830
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
coverImage: /images/radar/daily-ai-radar-2026-12-10-infographic.webp
plainSummary: "博通季度 AI 半导体营收达 223 亿美元。谷歌为部分 Workspace 新客户开放 Gemini 代理。NVIDIA 补交季报，披露云伙伴融资与履约风险。"
tags: []
---

## 本期重点

- [博通第四财季 AI 半导体营收达 223 亿美元，同比增长 245%；这是已实现收入，不是下季指引。](#radar-broadcom-fy26-q4)
- [谷歌分批开放企业 Gemini 代理；先预览的团队 minis 用独立账号工作，不会自动获得员工的私有资料。](#radar-gemini-workspace-minis)
- [NVIDIA 补交季报：部分云伙伴已经遇到融资和建设困难；项目投运后，未被第三方消化的约定算力可能要由 NVIDIA 承购。](#radar-nvidia-q3fy27-10q)

## 产业与治理

### 博通第四财季 AI 半导体营收达 223 亿美元

<a id="radar-broadcom-fy26-q4"></a>

- 来源：Broadcom
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-09
- 链接：https://investors.broadcom.com/news-releases/news-release-details/broadcom-inc-announces-fourth-quarter-and-fiscal-year-2026
- 摘要：博通公布截至 11 月 1 日的 2026 财年第四财季业绩。公司披露，AI 半导体收入为 223 亿美元，同比增长 245%，约占当季合并营收的 63%。这部分收入计入半导体解决方案分部的 265.34 亿美元，合并营收则为 354.42 亿美元。对照下季，管理层预计 2027 财年第一财季 AI 半导体营收为 260 亿美元，合并营收约 387 亿美元；两项都是指引。

### 持续追踪｜NVIDIA 补交季报，披露云伙伴融资与履约风险

<a id="radar-nvidia-q3fy27-10q"></a>

- 来源：NVIDIA / SEC EDGAR
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-09
- 链接：https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm
- 摘要：NVIDIA 向美国证交会补交截至 2026 年 10 月 25 日的 2027 财年第三财季 10-Q。公司披露，一些 GPU 云合作伙伴已遇到融资延期或计划变动，以及取得土地、电力或按期完工的困难。部分合同要等伙伴融到资、算力投用并经 NVIDIA 验收才生效；届时，未卖给第三方的约定算力可能要由 NVIDIA 承购。另有一项单独披露的数字：各类担保的最高总风险敞口为 1,180 亿美元，涵盖 SB Energy 的信用支持等安排。该金额不是已计提损失，公司称尚未因这些担保付款。

  NVIDIA 还在复核与一名客户有关、涉及台湾的部分受管制产品交付。公司认为潜在罚款有合理可能发生，金额也可能重大，但目前无法估算，亦无违规裁定。公司确认，先前有关财报内控及披露控制有效性的部分结论已不能依赖；按本次申报，这些缺陷没有造成以前或本季度财报错报。

### 美国参议员提议暂停 AI 数据中心新建和升级一年

<a id="radar-hawley-moratorium"></a>

- 来源：U.S. Senator Josh Hawley
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-09
- 链接：https://www.hawley.senate.gov/hawley-introduces-ai-data-center-moratorium-bill-to-protect-american-families/
- 摘要：美国参议员 Josh Hawley 提出法案，拟对新建 AI 数据中心及现有设施的升级暂停一年，满足五项条件可例外。据议员办公室，州公用事业委员会须确保设施在服务合同期内承担水、电等公用事业费用；为项目或供电线路征收土地须按公平市价的 150% 补偿。其余条件是举行地方听证并让社区参与、公开所有财务激励，以及不得要求签署让居民和相关方无法在批准前审视项目的保密协议。这是提案，暂停尚未生效。

### OpenAI 公布推理用电和耗水样本：用电中位数与均值相差近九倍

<a id="radar-openai-inference-footprint"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-12-09
- 链接：https://openai.com/index/how-much-water-and-electricity-does-ai-use/
- 摘要：OpenAI 抽样分析了 2026 年 7 月的 ChatGPT 和 Codex 实际请求，覆盖其略多于四分之一的推理容量。一次请求包含为回答它而执行的多步操作、搜索、图像或音频处理等，也分摊冷却和备用设备用电。样本中每次请求的用电中位数为 0.33 瓦时、均值为 2.9 瓦时，少数高耗能请求抬高了均值；数据中心直接耗水的中位数为 0.002 毫升、均值为 0.97 毫升。

  各项中位数来自不同分布，不能相加成一条典型请求的资源账。发电端耗水和排放只统计美国；上述数字也不含训练、API 流量、数据中心建设或芯片制造。它们可以帮助理解推理请求之间的差异，不能代表公司的总足迹，或判断某个社区的水电压力。

### Exa 融资 5 亿美元，搜索范围延伸到航班和金融资料

<a id="radar-exa-series-d"></a>

- 来源：Exa
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-09
- 链接：https://exa.ai/blog/announcing-series-d
- 摘要：Exa 宣布完成 5 亿美元 D 轮融资，由 Menlo Ventures 领投，本轮估值为 70 亿美元。公司同时说明代理搜索正从网页扩展到专门的数据源，例如通过 Search API 查询计划航班与实时状态，或搜索金融文档；也提到公共交通时刻、天气和赛事比分。对开发者，变化在于部分任务不必只从网页摘取信息；覆盖范围是 Exa 的披露，不代表结果完整无误，也不会让代理自动获得访问客户私有资料的权限。

## 产品与真实采用

### Gemini 代理进入 Workspace，团队 minis 用自己的账号工作

<a id="radar-gemini-workspace-minis"></a>

- 来源：Google Workspace
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-09
- 链接：https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace
- 摘要：谷歌开始分批向新开通的自助 Business Standard 和 Plus 客户提供 Gemini 代理，可在 Workspace 应用内及独立网页版、移动端使用；Business Starter 仅有独立网页和移动端。符合条件的既有 Business 和 Enterprise 客户未来几周陆续加入，也可通过从 Plus 开始的 Beta 提前获得。原生桌面端随后推出；首轮不含 Enterprise Starter、Education 或个人 Google One。

  专门做某类工作的 minis 另有预览节奏：先开放团队 mini，个人 mini 和团队 mini 在 Chat、Docs、邮件里的多人协作随后分批推出。个人 mini 以用户本人身份运行，只接触授权的工具和文件，对外发消息前须经本人确认。团队 mini 则有独立的 Workspace 账号和邮箱，默认看不到员工私有资料，须有人把所需材料明确分享给它。企业组织默认不让用户创建团队 mini，管理员可以按组开启。

<!-- radar-visual:gemini-admin-setup -->
[![Gemini 管理控制台将连接数据、分配许可和设置支出上限列为三项独立操作](<https://storage.googleapis.com/gweb-cloudblog-publish/images/Admin_console_for_Gemini.max-2200x2200.png>)](<https://storage.googleapis.com/gweb-cloudblog-publish/images/Admin_console_for_Gemini.max-2200x2200.png>)

*中间三行分别管理数据源、人员许可和支出上限。给员工开通 Gemini 和把某份私有文件分享给团队 mini，是两件要分开处理的事。 图片来源：[Google Workspace / Gemini](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace)。点击图片查看原尺寸。*
<!-- /radar-visual:gemini-admin-setup -->

### 个人 Google AI Ultra 试点允许部分第三方编程工具调用 Gemini

<a id="radar-google-ultra-third-party"></a>

- 来源：Google DeepMind
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-09
- 链接：https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/
- 摘要：谷歌启动截至 2027 年 1 月 9 日的试点。符合条件的个人 Google AI Ultra 用户，可以在 Amp、OpenCode 等列名工具里用内置的 Ultra 连接调用 Gemini 推理。有单独的月额度，不占 Antigravity、Gemini 应用或 AI Studio 的现有额度。连接只授权推理，不开放 Gmail、Drive、Chat、Gemini 对话、云账单或 API 密钥。

  在 Ultra 和 Gemini API 都受支持的地区，个人 `@gmail.com` 的 Ultra 订阅者及符合条件的家庭套餐管理员可用；家庭共享成员、Pro、Plus、Workspace、Education 和 Ultra for Business 不在试点内。谷歌要求工作或商业代码改用付费 Gemini API 密钥；第三方工具也可能单独收费。

### Claude Explore 让员工发现和复用已有权限的同事作品

<a id="radar-claude-explore"></a>

- 来源：Anthropic
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-09
- 链接：https://claude.com/resources/articles/explore-artifacts
- 摘要：Claude 在网页版和桌面端推出 Explore 测试版，让员工查找同事共享的仪表板、计算器等 Artifacts，可以直接使用，也可以另存为私有副本。组织内的页面只显示成员本来就有权打开的作品；分享给某个组的作品仍只对该组可见。副本可能带上原件的文件和复制者有权查看的已保存数据，分享前值得检查作品包含了什么。

  Team 默认开启，Enterprise 由组织所有者开启，HIPAA-ready 组织暂不支持。另设可不登录浏览的公共页面；不在欧盟和英国开放的是公共页面和公开个人主页。

<!-- radar-visual:claude-explore-klaviyo -->
[![Claude Explore 页面左侧展示 Klaviyo 的购物季接口调用仪表板，右侧并列增长计算器等作品](<https://assets.claude.com/0dd1572dac37f5e1c2fe60460c25532074485c7a.png>)](<https://assets.claude.com/0dd1572dac37f5e1c2fe60460c25532074485c7a.png>)

*左边的大卡片跟踪黑色星期五至网络星期一期间的接口调用，右上角则是增长计算器。两种工具可以在同一页找到，但能看到哪些作品仍取决于已有权限。 图片来源：[Anthropic / Claude Explore · Klaviyo](https://claude.com/resources/articles/explore-artifacts)。点击图片查看原尺寸。*
<!-- /radar-visual:claude-explore-klaviyo -->

### ChatGPT 开始分批引入针对持续暴力风险的分级干预

<a id="radar-openai-moonshot-interventions"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-09
- 链接：https://openai.com/index/violence-interventions-in-chatgpt/
- 摘要：OpenAI 与专注线上安全和暴力预防的机构 Moonshot 合作，为 ChatGPT 分批加入会话内警告和终止对话等干预。措施针对持续出现、令人担忧的风险行为；讨论暴力新闻本身不是关闭对话的理由。如果风险在多次对话中持续，账号可能被暂停访问 24 小时；被关闭的相关对话仍无法访问，严重违反使用政策的账号还可能被另行停用。若关联的青少年账号因严重暴力风险被关闭对话或暂停访问，已绑定的监护人可能收到通知。OpenAI 的初步比较衡量的是潜在风险消息，并没有测量现实中的暴力事件是否减少。

## 构建与运行

### 持续追踪｜Datasette 的新插件可在本机启动模型，供 Agent 使用

<a id="radar-datasette-local-llama"></a>

- 来源：Datasette / Simon Willison
- 来源渠道：GitHub、博客
- 证据性质：项目说明
- 原始日期：2026-12-09
- 链接：https://github.com/datasette/datasette-llama-server/releases/tag/0.1a0
- 摘要：Datasette 此前的插件更新让管理员能选择模型，这次新增的 `datasette-llama-server` 0.1a0 则负责在本机运行它。用户可从界面下载和加载 GGUF 模型，由本机的 `llama-server` 子进程提供推理，接给已有的 Datasette Agent。同日公布的 Mac 打包插件 1.1.1a0 内置 Apple Silicon 版服务器程序。两者均为 alpha；Simon Willison 演示了用已下载的 Qwen 模型离线查数据和生成仪表板，首次下载仍需网络，模型和原有 Agent 并非这次才发布。

### MFlashKV 源码新增 CUDA GPU 直驱同机 NVMe 的路径

<a id="radar-minimax-mflashkv-local-nvme"></a>

- 来源：MiniMax
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-09
- 链接：https://github.com/MiniMax-AI/MFlashKV/commit/f58813da3003a5a789750e679d200106dac604dd
- 摘要：MiniMax 在 MFlashKV 主分支加入一条新路径：CUDA GPU 可以直接向同一台机器里的 NVMe 队列提交读写，访问推理所需的 KV 缓存块，原有的跨节点路径仍可用。项目文档列出的环境是 Linux x86-64、Hopper 或更新的 GPU、C++17、CUDA 12.2 及以上，以及专用 SSD，且 GPU 须能访问其 NVMe 队列的门铃寄存器（doorbell）。发起端须受信，并具备 `CAP_SYS_RAWIO` 权限。这次是源码提交，不是模型权重或 API 上新；项目没有随该提交给出同机路径的性能实测。

### IBM CUGA 的仓库监看案例：先判断有没有变化，再调用模型

<a id="radar-ibm-cuga-events"></a>

- 来源：IBM Research
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-12-09
- 链接：https://huggingface.co/blog/ibm-research/cuga-agents-that-wake-up
- 摘要：IBM Research 发布工程报告，介绍如何用已有的 CUGA Events 和 Channels 搭一个只读的 GitHub Watcher。它把定时汇总、Webhook、轮询和聊天提问分开处理。事件服务负责校验、去重和处理凭据，不跑模型；轮询先用程序检查，没变化也不调用模型。需要生成摘要或回答时，才由代理调用模型，把结果发往对应的 Discord 频道。示例不会给 PR 留评、加标签或执行合并。当前一次触发只运行一轮，跨触发、能保存进度的多步工作流仍是后续计划。

<!-- radar-visual:cuga-poll-precheck -->
[![CUGA 架构图中，定时器预检直接通往工具层，主管代理和子代理用绿色高亮](<https://cdn-uploads.huggingface.co/production/uploads/649d9ad1500fd8d51a675a93/MB2nCExtLoGpRmi5lamIU.png>)](<https://cdn-uploads.huggingface.co/production/uploads/649d9ad1500fd8d51a675a93/MB2nCExtLoGpRmi5lamIU.png>)

*从 Timers 沿着 pre-check 的箭头走，程序可以直接查询工具，绕过绿色的模型调用区。这样，即使定时器反复触发，仓库没变化时也不必调用模型。 图片来源：[IBM Research / CUGA](https://huggingface.co/blog/ibm-research/cuga-agents-that-wake-up)。点击图片查看原尺寸。*
<!-- /radar-visual:cuga-poll-precheck -->

## 延伸阅读

### Railway 的存储访谈：代理写实现，团队用形式化方法做验证

<a id="radar-railway-validation"></a>

- 主题：构建与运行
- 来源：The Pragmatic Engineer / Railway
- 来源渠道：播客
- 证据性质：作者说明
- 原始日期：2026-12-09
- 链接：https://newsletter.pragmaticengineer.com/p/building-a-bare-metal-cloud-provider
- 摘要：在 12 月 9 日的访谈里，Railway 创始人 Jake Cooper 回顾了团队做裸金属云的过程。他说，自研 Rust 文件系统的当前版本由代理编写，并用形式化方法验证。约在节目第 59 分 45 秒，他解释了写入流程：先写本机 NVMe，再写入其他节点；足够多的节点确认后，达到写入所需的法定数量（quorum），之后再把数据转入网络附加存储（NAS）。

  这段访谈值得听的是：把某个分布式写入规则说清楚，才能区分代理完成了哪些实现、团队要验哪些行为。嘉宾讲的是一个存储组件和它的验证做法，没有给出生产系统的验证覆盖率，也不是在宣布当天完成裸金属迁移。

### Spotify Shunt：把批读交给另一个模型，主模型保留判断与编辑

<a id="radar-spotify-shunt"></a>

- 主题：构建与运行
- 来源：Spotify
- 来源渠道：博客
- 证据性质：作者实测
- 原始日期：2026-09-03
- 链接：https://portal.spotify.com/blog/portal-by-spotify-cut-my-claude-code-token-usage-by-90
- 摘要：重读 Spotify 9 月 3 日的原文，可以看到「让主模型少读」很依赖任务类型。8 月 14 日已经合并的 Shunt 插件会把需要批读的大文件交给 Portal 上的另一个模型，例如 Gemini 2.5 Flash，只把针对问题的窄答交回 Claude。在一个约 16.2 万行的 Java 仓库里，作者测了三种批读任务，Claude 用到的 token 平均减少约 90%。按样例生成重复代码时，另一种模式可直接写文件，但作者没有报告同口径的节省比例。

  被转交的文件仍要由另一个模型全文读取，每次远程调用通常花 10–30 秒，因此 Claude token 变少不等于总体成本下降。实际编辑前，主模型仍要直接读相关代码；作者测试中，负责批读的模型就漏掉了一个细微的并发问题。大量找资料可交给批读，判断与改动则需要保留原文。
