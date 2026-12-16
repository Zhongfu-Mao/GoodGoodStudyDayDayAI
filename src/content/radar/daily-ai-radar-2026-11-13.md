---
title: "AI 雷达日报：2026-11-13"
date: 2026-11-13
category: radar
cadence: daily
radarFormat: 2
lang: zh
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-13-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-11-13.mp3
audioDuration: 1398
audioSize: 11187231
audioNotice: "封面与 AI 播客保留首发版的 8 条选题。正文另补 5 条，共 13 条。"
draft: false
plainSummary: "英伟达高管交接，百度区分文心 API 与权重开放日。Mirendil 披露融资，Muse 代打电话，Expo 把应用验证搬到云端。"
---

覆盖窗口：2026-11-12 12:00 至 2026-11-13 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [黄仁勋即日辞职，英伟达由首席财务官暂代首席执行官](#radar-nvidia-ceo-transition)
- [百度文心预览版已上千帆，权重开放另有日期](#radar-baidu-ernie-flash)
- [Mirendil 宣布 A 轮融资 10 亿美元，训练一个模型用了多少钱](#radar-mirendil-series-a)

## 产业与治理

### 黄仁勋辞去英伟达总裁、首席执行官和董事职务，CFO 暂代 CEO

<a id="radar-nvidia-ceo-transition"></a>

- 来源：NVIDIA
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-12
- 链接：https://nvidianews.nvidia.com/news/nvidia-announces-ceo-transition
- 摘要：英伟达董事会 11 月 12 日宣布，黄仁勋辞去总裁、首席执行官及董事职务，即刻生效。执行副总裁兼首席财务官 Colette Kress 在保留原职的同时担任临时首席执行官，董事会将从公司内外寻找正式继任者，并任命 Harvey C. Jones 为首任董事长。对已按英伟达产品路线安排采购和部署的团队，公告中与交付最相关的是 Jones 表示预计运营、客户承诺和产品路线不会中断。这是董事会的预期，尚不能替代每个项目的实际到货和验收记录。

### Mirendil 宣布 A 轮融资 10 亿美元，披露一人配合智能体预训练模型的口径

<a id="radar-mirendil-series-a"></a>

- 来源：Mirendil
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-12
- 链接：https://www.prnewswire.com/news-releases/mirendil-raises-1b-to-democratize-frontier-ai-rd-302937248.html
- 摘要：Mirendil 宣布完成由 Kleiner Perkins 和 Clearlake Capital 领投的 10 亿美元 A 轮融资，计划扩展供研究人员使用的 AI 研发工具。公司用此前的 Mirendil-Base 说明它想解决的分工问题：一名研究员让智能体承担部分动手工作，用三个半月从头预训练编码模型，报告的算力花费低于 1000 万美元。这里的“一人”指这次预训练的组织方式，算力费用也不能拿来代替公司研发、后训练和产品运营的总成本。评估小团队能否照做，还要看可复用的基础设施和实验条件。

### 《持械入宋》：制作链缩短，不等于分发和结算可复制

<a id="radar-red-fruit-ai-drama"></a>

- 来源：老范讲故事
- 来源渠道：博客
- 证据性质：观点推演
- 原始日期：2026-11-13
- 链接：https://lukefan.com/2026/11/13/chi-xie-ru-song-red-fruit-ai-drama
- 摘要：文章整理公开采访，将番茄小说选书与改编、即梦生成镜头、红果上线串成一个案例；共享角色、场景和道具也便于异地小组协作。作者把这部热门漫剧视为平台展示的样板。即使制作流程可以借鉴，推荐、有效观看和结算仍是不同环节；文章没有独立核实投流账单或收入，因此不能从全网播放数字直接推算利润。

## 能力与证据

### 百度开放文心 5.5 Flash 预览版 API，模型权重另有时间表

<a id="radar-baidu-ernie-flash"></a>

- 来源：Baidu
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-12
- 链接：https://www.prnewswire.com/news-releases/baidu-unveils-latest-ernie-models-amid-broader-full-stack-ai-lineup-and-debuts-token-exchange-to-power-intelligent-organizations-302937959.html
- 摘要：百度在世界大会上发布 ERNIE 5.5 Flash Preview，千帆已经提供 API。公告列出的人民币单价按每百万 token 计算，普通输入 1 元、缓存输入 0.04 元、输出 4 元。一个反复使用长材料的应用要先把能命中缓存的部分分开，再估算新输入和每次回答的费用。对准备自行部署的团队，时间表又不同：百度承诺最迟 11 月 25 日开放权重，大会当天能调用接口并不代表已经拿到权重文件。

### Granite LLMON：把指令和数据分块，不把标签当权限

<a id="radar-granite-llmon"></a>

- 来源：IBM Granite
- 来源渠道：博客、GitHub
- 证据性质：作者研究
- 原始日期：2026-11-12
- 链接：https://huggingface.co/blog/ibm-granite/llmon-an-llm-native-markup-language-now-in-granite
- 摘要：IBM 发布两款基于 Granite 4.1 的 LLMON 实验预览模型，规格为 3B 和 8B。模型用保留的特殊 token 划分指令、数据和输出要求，并通过标识把任务指向具体的数据块。在团队报告的间接提示注入基准中，这种做法提高了抵抗力；常规能力表里，各项指标有升有降。结果来自指定模型和基准，不等同于真实工作流具备安全隔离；工具仍应在模型之外检查调用权限。

<!-- radar-visual:granite-benchmark -->
[![同规格的 Granite Instruct 与 LLMON 预览模型在七类任务上的比较表](<https://cdn-uploads.huggingface.co/production/uploads/6484ca4d5ff9a3d2ee52a83b/VMIEO4qYlmxLhK0DmMO6C.png>)](<https://cdn-uploads.huggingface.co/production/uploads/6484ca4d5ff9a3d2ee52a83b/VMIEO4qYlmxLhK0DmMO6C.png>)

*先在同一模型规格内横向比较：例如 8B 的安全类得分上升，数学类得分下降。最后一行是七类分数的平均值，不是所有指标都改善。 图片来源：[IBM Granite](https://huggingface.co/blog/ibm-granite/llmon-an-llm-native-markup-language-now-in-granite)。点击图片查看原尺寸。*
<!-- /radar-visual:granite-benchmark -->

### Jev：把文档片段排序拆成多轮选择

<a id="radar-jev-tournament-ranking"></a>

- 来源：Latent.Space
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-12
- 链接：https://latent.space/p/jev-revolution
- 摘要：在会议演示中，UiPath 把文档片段分成小组，让 Jev 选出各组更相关的候选，再让胜出的片段进入下一轮。报道转述该次演示在大量调用下仍不到一秒，但没有提供足以外推的负载和复现细节；评估自己的检索系统时，仍须比较召回、排序质量及总耗时。

## 产品与真实采用

### 美国付费用户可以让 Muse 代打电话，和上周直接与它通话不同

<a id="radar-muse-business-calls"></a>

- 来源：Alexandr Wang / Meta
- 来源渠道：X
- 证据性质：作者说明
- 原始日期：2026-11-12
- 链接：https://x.com/alexandr_wang/status/2120930586827391350
- 摘要：Meta 的 Alexandr Wang 宣布，Muse 向美国付费订阅用户开放代打电话，列出的用途包括联络保险公司和预订餐厅。上周开放的语音和视频功能让用户与助手交谈；这一次，电话另一端换成了真正的服务方。以餐厅为例，替用户询问有没有座位、接受一个替代时段、同意取消费是三件不同的事。用户交代任务时需要把哪些条件可以变动说清楚，收到对方的确认后，才能把预订看作完成。

### Google 搜索引入 Hydrogen：拆分子问题，再并行检索

<a id="radar-hydrogen-search"></a>

- 来源：Google
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-12
- 链接：https://blog.google/products-and-platforms/products/search/gemini-4-hydrogen-search-upgrade
- 摘要：Google 宣布在搜索中全球提供 Gemini 4 Hydrogen，并称它能把复杂提问拆成相关子主题，同时发起多路查询，再呈现链接、结构化回答或比较表。变化不只是生成文字，也在于模型参与决定搜什么。公告没有给出独立准确率或来源覆盖对照；多搜几路也不能保证每个子问题都拿到了可靠证据。

### Amplitude Wave：从会话回放找问题，再用 A/B 测试检验

<a id="radar-amplitude-wave"></a>

- 来源：OpenAI／Amplitude
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-12
- 链接：https://openai.com/business/customer-stories/amplitude
- 摘要：Amplitude 用 Wave 汇总行为数据、回放、反馈和代码，提出可交给编码 Agent 的改动方案。案例中，团队把通用首页建议改为与近期活动相关的建议，经人工审阅再实施。按企业披露，A/B 测试运行一天后，通过建议卡发送的消息比对照组增加 160%；这不是总参与度或长期留存增长，也不是所有产品改动的平均效果。

<!-- radar-visual:amplitude-card-proposal -->
[![Amplitude 首页的通用建议与基于近期活动的建议方案对照](<https://images.ctfassets.net/kftzwdyauwt9/3LjZcXouhYtaCOBh1oGfTt/9dc30c9597dbff3dd6174b34b4c907c6/amplitude-wave-personalized-suggestions.png>)](<https://images.ctfassets.net/kftzwdyauwt9/3LjZcXouhYtaCOBh1oGfTt/9dc30c9597dbff3dd6174b34b4c907c6/amplitude-wave-personalized-suggestions.png>)

*上半部的卡片不依赖用户近期操作；下半部的方案把每张卡与相关图表或仪表板连起来。这是界面改动示例，不是实验结果图。 图片来源：[OpenAI／Amplitude](https://openai.com/business/customer-stories/amplitude)。点击图片查看原尺寸。*
<!-- /radar-visual:amplitude-card-proposal -->

## 构建与运行

### Expo 把移动应用验证搬到云端，让审阅者从代码变更看到运行录像

<a id="radar-expo-cloud-simulators"></a>

- 来源：Expo
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-12
- 链接：https://www.prnewswire.com/news-releases/expo-launches-cloud-ios-simulators-and-android-emulators-for-ai-coding-agents-302937712.html
- 摘要：Expo 发布云端 iOS 模拟器和 Android 模拟器，供编程智能体运行应用、重现问题和复测修改。一个常见难点是智能体跑在 Linux 上，而 iOS 模拟器需要苹果硬件；现在测试可以安排到远端，不再占用开发者本机的模拟器。按 Expo 的演示，拉取请求中能留下录屏、截图和日志，队友也可以通过链接打开运行中的构建。审阅者由此能先核对问题路径是否真的走过，再决定哪些触摸、硬件或性能问题还要上真机检查。

### Omnigraph：分支保留各自修改，合并时拦下旧记录覆盖

<a id="radar-omnigraph-shared-state"></a>

- 来源：Daily Dose of Data Science、Omnigraph
- 来源渠道：Newsletter、GitHub
- 证据性质：作者实测
- 原始日期：2026-11-12
- 链接：https://blog.dailydoseofds.com/p/how-top-ai-teams-scale-to-1000-agents
- 摘要：作者演示了两个 Agent 从同一版本出发，一方变更服务存储，另一方改负责人。前一分支合并后，后者虽然改的是另一字段，仍因同一记录已变更而被拒绝；从新主分支重新提交后才保住两项修改。Omnigraph 的分支和差异记录让修改可以先检查再合并，但冲突按记录而不是字段判断。这是单开发者、双 Agent 的演示，不是对标题所称千级规模的实测。

项目：[Omnigraph](https://github.com/ModernRelay/omnigraph)

<!-- radar-visual:omnigraph-merge-refused -->
[![Omnigraph 演示：负责人字段已在分支里改动，但合并同一服务记录时冲突](<https://substack-post-media.s3.amazonaws.com/public/images/96ca1296-3220-4ef1-b3e2-50626e052d17_3200x938.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/96ca1296-3220-4ef1-b3e2-50626e052d17_3200x938.png>)

*上半部分只显示负责人字段的差异；下半部分却因同一条服务记录发生分歧而拒绝合并，显示未写入并提示刷新。 图片来源：[Daily Dose of Data Science](https://blog.dailydoseofds.com/p/how-top-ai-teams-scale-to-1000-agents)。点击图片查看原尺寸。*
<!-- /radar-visual:omnigraph-merge-refused -->

### 隐性耦合：没有直接调用，也可能共享故障边界

<a id="radar-hidden-coupling"></a>

- 来源：ByteByteGo
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-11-12
- 链接：https://blog.bytebytego.com/p/top-types-of-hidden-coupling-and
- 摘要：两个服务可以有独立的 API，却共用同一数据库容量、日志系统，或需要一起部署。只画请求如何传递的架构图容易漏掉这些关系。把这一视角用在 Agent 工作流审查时，可另外标记哪些组件共享状态、容量和发布节奏，检查其中一个出问题时，另一个能否独立运行和恢复。这是架构检查方法，不是负载测试结论。

## 延伸阅读

### Every：并行试策略以后，还要跨轮次检查稳定性

<a id="radar-every-strategy-simulation"></a>

- 主题：构建与运行
- 来源：Every／Mike Taylor
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-11-12
- 链接：https://every.to/also-true-for-humans/the-next-two-levels-of-ai-adoption
- 摘要：Taylor 把编排之后的工作拆成两步：让多个团队在共同目标与评分规则下尝试不同策略，再用相同起点重复多轮，看哪种策略胜出更稳定。它把问题从“怎样把任务交出去”转向“怎样证明策略值得用”。这是作者提出的实验框架，会增加计算开销；评分或模拟环境偏了，重复运行也不能证明方案在现实中更好。
