---
title: "AI 雷达日报：2026-12-04"
date: 2026-12-04
category: radar
cadence: daily
radarFormat: 2
lang: zh
coverImage: /images/radar/daily-ai-radar-2026-12-04-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-04.mp3
audioDuration: 1184
audioSize: 9472044
plainSummary: "美国新法明确，新并网的 AI 数据中心等计算设施须承担相应的新增用电成本。通义千问开放 Qwen4 权重，MiniMax 开放 M4 API。3M 计划把已在销售团队使用的 AWS Quick 推向 3 万名员工。"
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
draft: false
tags: []
---

覆盖窗口：2026-12-03 12:00 至 2026-12-04 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [美国新法要求新并网的 AI 数据中心等设施承担新增供电成本，其他零售用户的电费受到保护。](#radar-data-centers-grid-costs)
- [通义千问公开 Qwen4 的首个权重版本，开发者可下载支持文本、图像和视频输入的模型。](#radar-qwen4-open-weights)
- [3M 计划把 AWS Quick 面向 3 万名员工推广。销售团队已在用它准备客户会谈。](#radar-3m-aws-quick)

## 产业与治理

### 美国新法明确，新并网 AI 数据中心的增量供电成本由谁承担

<a id="radar-data-centers-grid-costs"></a>

- 来源：U.S. Congress / The White House
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-03
- 链接：https://www.govinfo.gov/content/pkg/BILLS-119hr2347enr/html/BILLS-119hr2347enr.htm
- 摘要：美国总统 12 月 3 日签署能源许可改革法。第 2107 节新增的零售用电规则覆盖以 AI 训练、部署或服务为主要用途的数据中心，以及其他符合法定定义的计算站点。普通工商业设施的附带计算设备除外。对签署当日或之后新并网的适用站点，电力公司须向该站点收取为其供电而增加的零售成本，其他零售客户的电费不得分摊这部分开支。若要为该站点新建或升级发电、输电或配电设施，电力公司还须先要求业主或运营方提供合理的财务保证或出资。联邦输电费率的具体规则将由联邦能源监管委员会另行制定。 [白宫签署公告](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/)

### 美国参院质询 NVIDIA：出口合规如何追到芯片最终使用者？

<a id="radar-nvidia-senate-export-oversight"></a>

- 来源：TechCrunch
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-03
- 链接：https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huangs-credibility-takes-a-beating-in-the-senate/
- 摘要：据 TechCrunch 现场报道，12 月 3 日，美国参议院银行委员会两党议员质询 NVIDIA CEO 黄仁勋，焦点之一是先进芯片是否经第三国中间商流向中国，以及远程提供算力时如何确认实际使用者。议员追问公司何时掌握相关情况、如何审查下游客户。黄仁勋承认存在芯片走私，但否认 NVIDIA 曾向其认为会违规转移芯片的客户供货，并称公司将加强合规与追踪。对芯片经销商和云服务商来说，这场质询把供应链上的责任问得更具体：账面买家、设备所在地和实际使用者可能并不是一回事。听证属于国会监督，不等于认定违规或有新的出口规则生效。

### Aikido 获 3.7 亿美元 C 轮融资，要把安全告警和修复接起来

<a id="radar-aikido-series-c"></a>

- 来源：Aikido Security
- 来源渠道：博客
- 证据性质：公开披露
- 原始日期：2026-12-03
- 链接：https://www.aikido.dev/blog/funding-series-c
- 摘要：比利时安全公司 Aikido Security 宣布完成 3.7 亿美元 C 轮融资，由 PSG 领投，披露估值为 40 亿美元。公司认为，检测工具即使能更快报出问题，如果告警仍要在应用、云基础设施和终端团队之间层层转交，修复就未必更快。它打算用新资金扩展企业云、终端设备及员工安全，并把更多修复工作接入同一平台。对安全团队来说，值得比较的是发现问题后多久能完成修复，而不只是收到多少条告警。40 亿美元是本轮融资估值，不是营收；扩展计划也不代表这些能力都已交付。

### Docusign 季报：智能协议管理占总 ARR 的比例从 15.1% 升至 17.4%

<a id="radar-docusign-q3-iam"></a>

- 来源：Docusign / SEC EDGAR
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-03
- 链接：https://www.sec.gov/Archives/edgar/data/1261333/000126133326000108/q327ex-991er.htm
- 摘要：Docusign 公布截至 2026 年 10 月 31 日的 2027 财年第三季度业绩：营收 8.969 亿美元，同比增长 9.6%。智能协议管理（IAM）占总年度经常性收入（ARR）的 17.4%，高于 7 月底的 15.1%；第四季度末达到 19%–20% 是公司指引，并非已实现结果。ARR 是有效客户合同的年化口径，IAM 也包含 AI 以外的功能，因此这个占比反映协议管理产品线在订阅业务中的分量，不是 AI 单独贡献的营收。公司还称，使用 Iris、预置代理或 Agent Studio 自建代理的月活跃账户数，10 月达到 7 月的 10 倍以上，但未披露账户基数。

## 产品与真实采用

### 通义千问开放 Qwen4-35B-A3B 权重，可在自己的设备上部署

<a id="radar-qwen4-open-weights"></a>

- 来源：Qwen
- 来源渠道：官方
- 证据性质：项目说明
- 原始日期：2026-12-04
- 链接：https://huggingface.co/Qwen/Qwen4-35B-A3B
- 摘要：通义千问团队发布了 Qwen4 系列首个开放权重的模型 Qwen4-35B-A3B。模型能读文本、图像和视频，输出文本，原生上下文为 100 万 token。权重文件已可下载，许可证为 Apache 2.0。对需要在自有基础设施上处理材料的团队，这次发布提供了可部署的检查点；实际需要多少显存，还取决于整套权重和推理配置。 [团队发布说明](https://x.com/Alibaba_Qwen/status/2128672205282435077) · [权重许可证](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/LICENSE)

### MiniMax M4 已开放 API，权重仍待发布

<a id="radar-minimax-m4"></a>

- 来源：MiniMax
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-03
- 链接：https://platform.minimax.io/docs/release-notes/models
- 摘要：MiniMax 于 12 月 3 日开放原生多模态模型 M4 的 API，M Plan 和 MiniMax Code 也可使用。公司给出的上下文上限是 100 万 token。开发者现在可以把应用接到托管服务；要在自有服务器部署，还得等 MiniMax 完成内部和第三方安全评估，再按计划公开权重。 [提供服务时的官方说明](https://x.com/MiniMax_AI/status/2128508504067436763)

### 3M 计划把 AWS Quick 从已有销售场景推向 3 万名员工

<a id="radar-3m-aws-quick"></a>

- 来源：3M / Amazon Web Services
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-03
- 链接：https://press.aboutamazon.com/aws/2026/12/3m-expands-its-collaboration-with-aws-to-scale-enterprise-ai
- 摘要：3M 与 AWS 公布扩大合作的安排，计划将工作助手 AWS Quick 推广到 3 万名员工。3M 的销售人员已经用它汇集客户资料、准备会谈和建立工作流程。本次公告给出了内部推广的目标人数，没有披露完成日期或当前活跃人数。面向工业客户的问答工具 Ask 3M 则已在 6 月推出。 [AWS 对 3M 既有用法的记录](https://aws.amazon.com/solutions/case-studies/3m-aws-quick/)

### Meta Muse Charm 开始在美国门店限量销售

<a id="radar-meta-muse-charm-stores"></a>

- 来源：Meta
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-03
- 链接：https://about.fb.com/news/2026/12/meet-muse-charm-the-on-the-go-device-made-just-for-your-muse/
- 摘要：Meta 宣布，从 12 月 3 日起，面向美国年满 18 岁用户的 Muse Charm 也在 Meta Lab 门店限量供应，售完为止。此次新增的是线下购买渠道，不是原有 Muse 助手首次推出。用户按下带指纹感应器的按钮，就能通过语音或按需拍照向同一个 Muse 交代事项；设备可用 Verizon 5G 或 Wi‑Fi 联网，因此不必先拿出手机，也不必戴 AI 眼镜。对用户而言，实际变化是在应用和眼镜之外多了一个专用入口。Meta 的公告说明已经开始供货，不代表每家门店都有库存。

<!-- radar-visual:muse-charm-carried-with-keys -->
[![黑色 Muse Charm 与钥匙挂在一起，设备屏幕上显示 Muse 角色](<https://about.fb.com/wp-content/uploads/2026/12/01_Muse-Charm-goes-everywhere-you-go_Carousel-02.jpg?w=1200>)](<https://about.fb.com/wp-content/uploads/2026/12/01_Muse-Charm-goes-everywhere-you-go_Carousel-02.jpg?w=1200>)

*把钥匙和设备放在一起，就能看出 Muse Charm 的随身挂件形态。设备自己的屏幕显示 Muse 角色，这是 Meta 给同一个助手增加的独立硬件入口。 图片来源：[Meta Newsroom](https://about.fb.com/news/2026/12/meet-muse-charm-the-on-the-go-device-made-just-for-your-muse/)。点击图片查看原尺寸。*
<!-- /radar-visual:muse-charm-carried-with-keys -->

### Automattic 收购 Miles：AI 生成的站点仍能用 WordPress 编辑

<a id="radar-automattic-miles"></a>

- 来源：Automattic / Matt Mullenweg
- 来源渠道：博客
- 证据性质：公开披露
- 原始日期：2026-12-02
- 链接：https://ma.tt/2026/12/miles/
- 摘要：Automattic CEO Matt Mullenweg 在美国西岸 12 月 2 日晚宣布收购 WordPress AI 设计代理 Miles，当时已是日本时间 3 日下午。创办人 Andy Peatling 随之回归。Miles 用区块主题搭建 WordPress 站点，站长随后还能在熟悉的后台改内容、调版式。Mullenweg 表示 Miles 会继续运营，团队也会把经验带到 WordPress.com 等产品。交易金额和这些后续功能的上线时间尚未公布。

### Flyme 计划在中国通过 OTA 引入三家办公代理

<a id="radar-ecarx-flyme-ota"></a>

- 来源：ECARX
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-04
- 链接：https://www.prnewswire.com/news-releases/flyme-aios-integrates-three-leading-ai-agents-into-flyme-ai-assistant-in-major-over-the-air-update-302956986.html
- 摘要：ECARX 宣布，Flyme AIOS 计划从 12 月初开始在中国推送系统更新，把腾讯云 WorkBuddy、阿里 QwenWork、百度 DuMate 接入 Flyme AI 助手的工作模式。日常轻量请求由原生助手处理；碰到需要整理资料和分析表格的多步办公任务，用户可在同一个系统入口选择第三方代理，指定材料和产出，例如生成可继续编辑的报告。WorkBuddy 的远程电脑操作以设备连接和用户授权为前提。此次变化是系统入口的整合计划；公告未列出具体覆盖机型，也不能证明已经全量推送。

## 能力与证据

### Ai2 开放 Molmo 3 的两档权重，让视觉模型定位不同视角下的同一点

<a id="radar-ai2-molmo3"></a>

- 来源：Ai2 / AllenAI
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-12-03
- 链接：https://allenai.org/blog/molmo3
- 摘要：Ai2 发布 Molmo 3 的 4B、8B 两档视觉语言模型。看同一间屋子的两张照片时，模型可以尝试找出同一物体上的对应点，也能估计画面中一点的深度。普通图片描述只需说出「这里有一把椅子」，跨视角定位还得判断换个角度后椅子的同一部位在哪里。两档权重已可下载，项目页把训练代码和数据列为后续发布。 [模型与发布状态](https://allenai.org/molmo)

### OpenAI 的三种对齐测量：回归测试、实际观察与受控审计

<a id="radar-openai-alignment-measurement"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-12-03
- 链接：https://openai.com/index/how-we-measure-alignment/
- 摘要：OpenAI 公开说明了怎样测量代理是否按预期行事。固定题集适合比较模型和复查已知问题，但模型可能识别自己正在受测；训练与内部实际使用中的观察更贴近任务，却会受工作负载变化和监控盲区影响；受控对抗审计可以找出日常难见的严重失败，但发现一个案例，并不能推算它在生产中的发生率。团队也用去标识的实际对话，在相同起点下模拟不同模型的后续表现；模拟工具仍可能露出人工环境的痕迹。对评估团队而言，三类证据各有用途，经过验证的新失败可以变成回归测试，不能用一个综合分数证明对齐已解决。

## 构建与运行

### Gemini API：长会话可以中途改规则，不必改写已缓存的开头

<a id="radar-gemini-mid-conversation"></a>

- 来源：Google
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-03
- 链接：https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/
- 摘要：Google 在 Gemini API 的 Interactions API v1beta 为 Gemini 4 全系开放预览：开发者保留顶层系统指令和工具定义，在当前用户消息前追加一个 `system_input`，就能中途修改规则或增减函数工具。这一步与顶层系统指令同级；规则冲突时，模型优先采用较新的指令。比如长任务进入只读阶段，可以撤下写入函数，而不因这次变更重写历史前缀；此前符合条件的输入仍可按缓存费率计费，并非保证命中。该能力目前不支持以同样方式更新 MCP 服务端工具，Gemini Enterprise Agent Platform 的支持尚未推出。调整模型能看到的工具，也不代替后端逐次授权。

<!-- radar-visual:gemini-mid-turn-system-input -->
[![Google 示例中，初始指令和前 12 轮保留在缓存前缀，第 13 轮通过 system_input 撤下发布工具并加入日志工具](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/inline_option_2_infra_2352x1458.width-1200.format-webp.webp>)](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/inline_option_2_infra_2352x1458.width-1200.format-webp.webp>)

*上半部的原指令和前 12 轮保持原样。演示在第 13 轮用 system_input 撤下 create_release、加入 get_logs，随后助手回复可以查日志，展示了工具变更怎样与早先的缓存前缀共存。 图片来源：[Google / The Keyword](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)。点击图片查看原尺寸。*
<!-- /radar-visual:gemini-mid-turn-system-input -->

## 延伸阅读

### LangSmith Engine Goals：生成没出错，为什么用户还是不用成品？

<a id="radar-langsmith-engine-goals"></a>

- 主题：构建与运行
- 来源：LangChain / Ben Tannyhill
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-12-03
- 精确时刻：未确认
- 观察日期：2026-12-04
- 链接：https://www.langchain.com/blog/goal-oriented-agent-improvement-langsmith-engine
- 摘要：LangChain 的文章介绍了 Engine Goals：把「生成的内容最终被发布」这类业务目标变成与每次代理执行记录相关联的指标，再比较相似请求为何走向不同结果。在自家的 Content Studio 中，团队发现，用户只要求改片尾，代理却会重新生成整段视频，连已经确认的镜头、节奏和素材也一并改掉。有些修改虽然成功执行，用户最后还是放弃了项目。修复方式是保留已有工程，只改相关镜头，并把这类请求加入回归集，同时检查改动是否生效、其他部分是否保持不变。这个例子来自厂商内部，未给出发布率提升幅度，也不是独立对照实验。

<!-- radar-visual:langsmith-content-studio-revision -->
[![LangSmith Engine 的案例界面，显示修改片尾时重新生成了原已批准的镜头，底部列出此次运行记录](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b11ac94b89702bf3acd2ecf_Content%20Studio%20Goals%202.png>)](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b11ac94b89702bf3acd2ecf_Content%20Studio%20Goals%202.png>)

*看底部的运行记录：用户要求改片尾，生成过程却连已经通过的镜头、节奏和画面也改了。界面把这次运行与内容是否发布联系起来，团队据此把修改范围缩到相关镜头。 图片来源：[LangChain / LangSmith Engine](https://www.langchain.com/blog/goal-oriented-agent-improvement-langsmith-engine)。点击图片查看原尺寸。*
<!-- /radar-visual:langsmith-content-studio-revision -->
