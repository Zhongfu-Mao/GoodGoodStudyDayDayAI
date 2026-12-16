---
title: "AI 雷达日报：2026-12-12"
date: 2026-12-12
category: radar
cadence: daily
radarFormat: 2
lang: zh
plainSummary: "GPT-6.3 Astra 开始分批上线，Amazon Bedrock 同日开放。白宫给联邦民事机构定下风险评估期限。日立与 Sakana AI 签约探索基础设施用 AI。"
coverImage: /images/radar/daily-ai-radar-2026-12-12-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-12-732373bb7dea2443caed20ee68534a8e50ec087aaaa2018d073a8be86ac985b7.mp3
audioDuration: 775
audioSize: 6199423
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
draft: false
tags: []
---

覆盖窗口：2026-12-11 12:00 至 2026-12-12 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [GPT-6.3 Astra 开始分批上线。Codex 和 Responses API 增加持续运行模式，可把单项任务的尝试时间拉长到数小时。](#radar-astra-63-release)
- [日立和 Sakana AI 签署战略合作，要验证 AI 如何在铁路、电力和制造环境里安全运行。国内预训练的 Sakana Sawara 小模型计划于明年春公开。](#radar-hitachi-sakana-sovereign-physical-ai)
- [白宫要求联邦民事机构 30 天内建清单、90 天内评风险。使用 AI 的授权条件和企业自愿参与的范围各有规定。](#radar-nspm19-federal-deadlines)

## 产品与真实采用

### GPT-6.3 Astra 开始上线，部分入口允许代理在同一任务上反复尝试数小时

<a id="radar-astra-63-release"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-11
- 链接：https://openai.com/index/introducing-gpt-6-3-astra/
- 摘要：日本时间 12 月 12 日凌晨，OpenAI 宣布向 ChatGPT 和 Codex 的 Plus、Pro、Business、Edu 和 Enterprise 用户分批推出 GPT-6.3 Astra。它可以结合动作和声音理解视频，例如核对一段解说与屏幕上的操作是否同步。API 型号为 `gpt-6.3-astra`，每百万输入、缓存输入和输出 token 仍分别为 8、0.40 和 40 美元。[AWS 同日宣布](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-gpt-6-3-astra-on-amazon-bedrock/) 在 Amazon Bedrock 正式提供 Astra，可从控制台和支持的 API 调用，费用另按 Bedrock 定价。

  Codex 和 Responses API 新增持续运行模式。以编写高性能计算内核为例，在 OpenAI 内部的 KernelGen 1P 评测中，每题最多给 24 小时，得分从最高推理档的 60.8% 升至 76.5%。单价不变，反复尝试的总费用却可能不同。OpenAI 还披露，部分测试中模型更容易在看到警告后继续行动或超出委托范围。把任务留给代理过夜前，尤其要说清哪些动作必须停下来等人批准。

### 日立与 Sakana AI 签署战略合作，瞄准受控环境中的基础设施 AI

<a id="radar-hitachi-sakana-sovereign-physical-ai"></a>

- 来源：Hitachi / Sakana AI
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-11
- 链接：https://prtimes.jp/main/html/rd/p/000000665.000067590.html
- 摘要：日立和 Sakana AI 宣布签署合作协议，探索在日本产业和基础设施中怎样安全使用 AI。计划在铁路、电力、制造环境中验证防护措施，由专家判断哪些修改适合应用到现场。双方还将研究在本地或符合数据主权要求的云环境中提供按行业适配的模型，包括从预训练着手的 Sakana Sawara。Sakana AI 计划于 2027 年春公开小规模版本。签约不是产品上线，也没有披露哪些客户已经部署。

### Hyprlabs 演示送餐机器人 Roobot，计划明年在美国试点

<a id="radar-hyprlabs-roobot-demo"></a>

- 来源：TechCrunch / Lucas Ropek
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-11
- 链接：https://techcrunch.com/2026/12/11/zoox-co-founders-newest-project-is-a-shape-shifting-delivery-robot/
- 摘要：在旧金山的一场演示中，Hyprlabs 的双轮机器人 Roobot 把一份沙拉送到了餐桌边。公司希望同一台机器能到店取餐、沿街行驶、跨过路缘，再进楼交付。它还能听口令收起上半身，缩小停放和充电时的占地。报道中的这次送餐发生在会场内，城市道路上的整段配送还要另行验证。

  创始人 Tim Kentley-Klay 告诉 TechCrunch，团队正在德国科隆组装另外 40 台，为 2027 年在美国的试点做准备，城市尚未公布。按公司设想，餐厅付 10% 的平台费，顾客免配送费。等到试点，值得看的就是有多少订单能从取餐到交付都不必请人接手，这会直接影响免配送费的账能否算得过来。

<!-- radar-visual:hyprlabs-roobot-demo-source -->
[![三台带宽轮的双轮 Roobot 并排站立，左侧机器人的载物架上放着纸箱](<https://techcrunch.com/wp-content/uploads/2026/12/HYPRLABS-Roobot-20-hypr-crew-san-francisco.jpg?w=1024>)](<https://techcrunch.com/wp-content/uploads/2026/12/HYPRLABS-Roobot-20-hypr-crew-san-francisco.jpg?w=1024>)

*两只宽轮分居机身两侧，货物放在轮轴上方。照片展示的是载物布局，能不能带着餐盒越过路沿，还要看街头试验。 图片来源：[Hyprlabs / TechCrunch](https://techcrunch.com/2026/12/11/zoox-co-founders-newest-project-is-a-shape-shifting-delivery-robot/)。点击图片查看原尺寸。*
<!-- /radar-visual:hyprlabs-roobot-demo-source -->

## 产业与治理

### 白宫给联邦民事机构划定盘点和评估期限，AI 工具使用有前提

<a id="radar-nspm19-federal-deadlines"></a>

- 来源：The White House
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-11
- 链接：https://www.whitehouse.gov/presidential-actions/2026/12/national-security-presidential-memorandum-nspm-19/
- 摘要：美国白宫公布第 19 号国家安全总统备忘录。针对联邦民事机构，文件要求在 30 天内建起并持续更新一份清单，涵盖对互联网开放的两类系统：信息系统，以及控制实体设备的运行系统；在 90 天内，对清单上的各个系统做全面风险评估。两段期限都从备忘录签发日起算，不能相加。

  机构可以在获得授权、适合任务且确有成效的条件下使用文件所称的「超级智能」模型与工具。对关键基础设施，文件另要求国家网络主管在 60 天内向总统报告与业界自愿开展技术合作的情况。这是行政部门的工作安排，没有给每家民营企业设立同一套采购或交付期限。

### 持续追踪｜加州签署行政令，先准备 AI 应急停机规则并更新州系统加密

<a id="radar-california-ed-n1626"></a>

- 来源：Office of the Governor of California
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-11
- 链接：https://www.gov.ca.gov/wp-content/uploads/2026/12/N-16-26-AI-Implementation.FINAL-SIGNED.pdf
- 摘要：加州州长 Gavin Newsom 签署 N-16-26，要求州机关着手拟定自动化 AI 研发的披露指标和模型应急停机指引，以便在相关法案获授权后实施。与仍待立法的安排不同，州系统的防御工作现在启动：州科技部门须在命令发布 72 小时内指示各州机构淘汰被认定薄弱的加密方式，并换用能抵御 AI 和量子计算威胁的方式。72 小时是发出指令的期限，不是迁移完成期限；这份行政令也没有直接对私营企业颁发停机命令或实施新研发上限。

### 马里兰州宣布网络安全紧急状态，失业保险门户暂时下线

<a id="radar-maryland-cyber-emergency-beacon"></a>

- 来源：Office of the Governor of Maryland
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-11
- 链接：https://governor.maryland.gov/news/press-releases/governor-moore-declares-state-emergency-protect-marylanders-against-recent-ai-driven-cyber-inc
- 摘要：州长 Wes Moore 就近期网络安全事件宣布紧急状态。州政府称，为保护数据并调查事件，失业保险平台 BEACON 暂时离线。紧急令启用跨部门应急安排，州国民警卫队协助防御和恢复。州方把这一波威胁描述为有 AI 参与；公告并未公布该门户事件中所用模型或技术归因的证据。对申领人来说，门户维护不等于福利取消，应通过州劳工部门的官方渠道确认进度。

### OpenAI 确认在上海设供应链公司，并未宣布向大陆开放 ChatGPT

<a id="radar-openai-shanghai-supply-chain"></a>

- 来源：Reuters / Eduardo Baptista
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-11
- 链接：https://www.reuters.com/world/china/openai-sets-up-first-mainland-china-subsidiary-2026-12-11/
- 摘要：路透社报道，OpenAI 首家中国大陆子公司于 10 月 12 日在上海自贸区登记，经营范围包括工业设计、软件开发和销售电子产品。OpenAI 发言人向路透社确认，奥链（上海）供应链管理有限公司是为了支持供应链业务，部分专用零部件需要向中国供应商采购。新增信息是这家硬件供应链实体及公司的确认，不是 12 月新注册，也不代表 ChatGPT 在中国大陆的可用范围有变化。

### Forbes：Google 暂停与 AI 训练数据供应商 Mercor 合作

<a id="radar-google-mercor-supplier-pause"></a>

- 来源：Forbes / Rashi Shrivastava、Richard Nieva
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-11
- 链接：https://tollbit.forbes.com/sites/rashishrivastava/2026/12/11/google-pauses-work-with-ai-data-labeler-mercor/
- 摘要：Forbes 援引两位知情人士报道，Google 暂停与训练数据供应商 Mercor 合作。Google 是 Mercor 的主要客户之一；Mercor 雇用软件工程、法律和金融等领域的人为模型制作专门的数据。双方没有公开说明暂停多久、涉及哪些项目，或是否要终止合同。中国业务争议与此事时间接近，但报道没有证实两者存在因果关系，其中一位知情人士称无关。

### Karman 获 3.2 亿美元 B 轮融资，计划明年夏天交付首批数据中心冷却机组

<a id="radar-karman-hpu-series-b"></a>

- 来源：Karman Industries
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-11
- 链接：https://www.globenewswire.com/news-release/2026/12/11/3419919/0/en/karman-industries-raises-320-million-to-build-modern-thermal-and-power-infrastructure-with-over-3gw-of-data-center-orders.html
- 摘要：Karman Industries 宣布完成 3.2 亿美元 B 轮融资，投后估值 16 亿美元。Interlagos 和 Riot Ventures 领投，Google、Microsoft 等参投。公司披露，将扩大加州托伦斯的 Gigawerx-1 工厂生产，向每年可生产总散热能力 2 吉瓦的机组迈进。首批机组计划在 2027 年夏天发往客户现场。公司所说的超过 3 吉瓦是客户需求，不能当作已签约或已交付的数量。

  [TechCrunch 追溯了这项技术的工业热泵背景](https://techcrunch.com/2026/12/11/spacex-inspired-heat-pump-startup-raises-320m-to-cool-data-centers/)。Karman 称，一台以超临界二氧化碳为工质的机组可转移 10 兆瓦热量，替代五台传统冷水机组，移除同样热量时耗电少一成以上。这里的 10 兆瓦是散热能力，不是省下的电力。实际节电幅度还要看机房负荷和室外气温相近时的运行记录。

## 构建与运行

### Cloudflare 开源 Rust 推理引擎 Infire，拆开看读入提示和生成回答的速度

<a id="radar-cloudflare-infire-open-source"></a>

- 来源：Cloudflare
- 来源渠道：官方、博客
- 证据性质：作者实测
- 原始日期：2026-12-11
- 链接：https://blog.cloudflare.com/open-sourcing-infire/
- 摘要：Cloudflare 公开了用 Rust 编写的推理引擎 [Infire 源码](https://github.com/cloudflareresearch/infire)。这套研究系统可以让一组 GPU 读完提示并生成缓存，再由另一组 GPU 接手，逐个生成后续词元。前者影响读者要等多久才见到第一个字，后者决定随后文字出现的速度。

  Workers AI 团队在隔离环境中用 Kimi K2.7 Code 测试，每台机器配八张 H200。并发较高时，相比 SGLang 0.5.18，预填充吞吐量最高多约 44%，解码吞吐量最高多约 14%。两个峰值不能相加，也不是单次请求节省的时间。团队把 Infire 当作参考实现，说明目前没有用它部署新模型的计划。它支持的新模型和服务功能仍落后于主流引擎。

### 持续追踪｜Datasette Agent 可以帮忙编写和测试 GraphQL 查询

<a id="radar-datasette-graphql-agent"></a>

- 来源：Simon Willison / datasette-graphql
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-11
- 链接：https://github.com/simonw/datasette-graphql/releases/tag/3.2a0
- 摘要：datasette-graphql 插件原本就能让用户通过 GraphQL 查询 SQLite 数据。3.2a0 预发布版增加了可选集成：同时安装 Datasette Agent 后，代理有了编写和测试 GraphQL 查询的工具。[作者的演示](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/)用了一份结构不太规整的鹈鹕数据，展示代理如何调整查询。

  测试能暴露字段写错、查询跑不通等问题。结果到底是不是想问的那件事，还要看数据如何组织。比如一只鸟有多次观测记录，统计记录数和统计鸟的数量都可能返回合法数字。先拿一只已知有两条记录的鸟试算，比只看查询有没有报错更容易发现口径弄反了。

### 持续追踪｜Unsloth 让 Qwen4 的 GGUF 训练在 Kaggle 双 T4 上跑起来

<a id="radar-unsloth-gguf-training-933"></a>

- 来源：Unsloth
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-11
- 链接：https://github.com/unslothai/unsloth/releases/tag/v0.1.933-beta
- 摘要：此前 Unsloth 对 Qwen4 的更新集中在生成速度，这次 v0.1.933-beta 解决的是训练还没开始就加载失败的问题。项目组称，在 Kaggle 的两张 T4 上，启用自动分配模型层的选项后，Qwen4-35B-A3B 的 UD-Q4_K_XL 量化版本可以载入并训练。

  同一份发布说明还列出每步从 12.6 秒降到 8.8 秒的数字，那是另一种配置：单卡显存为 22 GB，空余显存现在可以留住过去要从系统内存反复调入的模型层。这不是双 T4 的训练耗时，更不是生成一段回答要等多久。评估这个测试版时，加载成功和每步用时需要分别记录。

## 延伸阅读

### 马自达的车头气流改善了，为什么整车阻力反而变大？

<a id="radar-mazda-whole-vehicle"></a>

- 主题：产品与真实采用
- 来源：OpenAI / Mazda
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-12-09
- 链接：https://openai.com/index/mazda-openai-automotive-design-astra/
- 摘要：Astra 的发布说明提到一项汽车设计合作，最值得回看的是代理优化错了目标的那一步。Astra 在约 24 小时里模拟了数十种前格栅与引擎盖之间的面板形状，找到一种让车头局部压力亏损（local pressure deficit）比量产件低 12.8% 的方案。马自达用更精细的整车仿真复核，发现绕过车侧的气流扰动了车尾尾流，新增阻力抵消了车头的收益还有余。

  团队于是把目标改成降低整车阻力，用内部模型组成四支各有四个代理的小组，测试 2017 款 CX-5 的不同改法。一个小组借用了另一组的尾翼和后角方案，再配上自己改过的车头与车轮。较长时间的 OpenFOAM 仿真估算，整车阻力较基准设计降低 9.3%。两次实验衡量的指标不同，不能把两个百分比直接比较；后一个也是仿真结果，尚非实车道路测试。

<!-- radar-visual:mazda-agent-shared-memory -->
[![车头、车底和车顶的三种改法分头做气流仿真，结果汇入下方的共享留言板](<https://images.ctfassets.net/kftzwdyauwt9/4Wec3v9DYaFOTV5L22dR3z/2fb339a114e5c0052d009a32e00d029c/mazda-04-agent-team-workflow-textured-2026-12-01.png?w=1200&q=90&fm=webp>)](<https://images.ctfassets.net/kftzwdyauwt9/4Wec3v9DYaFOTV5L22dR3z/2fb339a114e5c0052d009a32e00d029c/mazda-04-agent-team-workflow-textured-2026-12-01.png?w=1200&q=90&fm=webp>)

*沿箭头看，橙色区域是各组尝试修改的部位，底部卡片把阻力估计和设计代价放在一起，供下一轮参考。图中用三组方案示意流程，文中整车实验实际有四组。 图片来源：[OpenAI / Mazda](https://openai.com/index/mazda-openai-automotive-design-astra/)。点击图片查看原尺寸。*
<!-- /radar-visual:mazda-agent-shared-memory -->

### 多个代理共享线索，能比各自答题再投票多答对几题？

<a id="radar-hf-hiddenbench-facts"></a>

- 主题：能力与证据
- 来源：Hugging Face / Ben Burtenshaw、Kashif Rasul
- 来源渠道：博客
- 证据性质：作者实测
- 原始日期：2026-12-11
- 链接：https://huggingface.co/blog/training-swarms-part-2
- 摘要：马自达的代理会交换设计经验。要单独测出交换信息的作用，可以看 Hugging Face 两位作者在 HiddenBench 上做的 60 道题。四个代理各拿一部分线索，共用每题 128 个生成 token 的上限。它们可以指定一条线索，由程序把原话抄上公共留言板，然后再投票。与各自独立作答后投票相比，开留言板多答对 15 题，也把原本答对的 5 题改错了，净增 10 题。

  换成每个代理一开始就能看到全部线索，留言板没有带来新事实，团队仍答对 29 题，独立投票只对了 18 题。保留发送动作、但不让队友读到留言，成绩降到 17 题。这提示共享信息还可能把注意力拉回容易忽略的证据。实验用的是短选择题，不能据此断定开放式任务也值得增加沟通轮次。

<!-- radar-visual:hiddenbench-fact-forwarding -->
[![HiddenBench 分散线索条件下，普通留言板的点在零线左侧，事实转发的点在右侧](<https://huggingface.co/buckets/huggingface/training-swarms-blog-assets/resolve/part-2/hiddenbench-protocols.png>)](<https://huggingface.co/buckets/huggingface/training-swarms-blog-assets/resolve/part-2/hiddenbench-protocols.png>)

*横轴衡量各协议相对于等量生成预算下独立尝试至少一次答对的比例差。图是 He 等人的实验，不能把横轴读成正文提到的 60 道题里多答对的题数。 图片来源：[He et al. / Figure 5(b) via Hugging Face](https://huggingface.co/blog/training-swarms-part-2)。点击图片查看原尺寸。*
<!-- /radar-visual:hiddenbench-fact-forwarding -->

### 吴恩达：关掉聊天工具后再考一次，才能看出学会了多少

<a id="radar-ng-unaided-test"></a>

- 主题：能力与证据
- 来源：Andrew Ng / The Batch
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-12-11
- 链接：https://www.deeplearning.ai/the-batch/issue-383
- 摘要：吴恩达在《The Batch》回顾了[一项数学教学研究](https://pnas.org/doi/10.1073/pnas.2422633122)。能用常规 GPT-4 聊天界面的学生，练习成绩比对照组高 48%；到了不能用工具的闭卷考试，成绩却比对照组低 17%。两组学生对自己学得如何的判断没有显著差异。这是特定教学环境下两组成绩的相对差距，不是所有 AI 辅导都会造成的损失。

  同样的区别也值得带进编程练习。可以先让代理帮忙写一个重试函数，隔天关掉工具，换一道题：如果服务端已经完成操作，只是响应丢了，再试一次会发生什么？前一天的代码能跑，和第二天能独立说清哪些请求可以安全重试，检验的是两种能力。
