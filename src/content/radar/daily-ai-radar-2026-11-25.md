---
title: "AI 雷达日报：2026-11-25"
date: 2026-11-25
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-25-infographic.webp
---

覆盖窗口：2026-11-24 12:00 至 2026-11-25 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [Character.AI 破产案：账户出售后，谁负责兑现隐私承诺？](#radar-character-chat-sale-objection)
- [Google Workspace 的新接入要求，哪些代理要迁移？](#radar-workspace-agent-access)
- [沃尔玛接入 Muse，购物额度仍由用户在商家侧设定](#radar-walmart-muse-cart)

## 产业与治理

### 多州总检察长反对 Character.AI 在破产拍卖中转让私人对话

<a id="radar-character-chat-sale-objection"></a>

- 来源：California Department of Justice
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-24
- 链接：https://oag.ca.gov/news/press-releases/attorney-general-bonta-opposes-asset-sale-characterai-amid-child-safety-concerns
- 摘要：加州总检察长 11 月 24 日披露，多州已请求破产法院否决 Character.AI 的资产出售方案。按检方说明，当时排在 12 月 1 日的拍卖拟涉及逾 2,100 万个美国账户的对话记录，其中逾 210 万个账户由未成年人注册。争议在于，聊天内容还关联用户资料和 IP 地址，而拟议条款没有要求买方延续原有隐私承诺、响应删除请求。这里统计的是账户，不能直接当作独立人数。检方提出异议也不代表法院已裁定禁止出售。

### Google Workspace 正式开放两种代理入口，外部工具要预留迁移时间

<a id="radar-workspace-agent-access"></a>

- 来源：Google Workspace
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-25
- 链接：https://workspace.google.com/blog/product-announcements/built-for-trust-and-control-new-ai-agent-protections-and-developer-tools-in-google-workspace
- 摘要：Google 宣布 Workspace 的 MCP 服务器和命令行工具正式可用。前者面向云端和网页代理，后者也照顾本地桌面任务。Google 要求外部 AI 代理使用专用 OAuth 客户端标识，以便管理员区分普通应用与代人操作的工具，并按组织规则管理发信、变更共享等操作。新接入要求定于 2027 年 2 月 1 日开始技术执行。按[开发者说明](https://developers.google.com/workspace/release-notes)，企业内部的代理用途仍可选择 REST API；不能把这项调整理解为所有传统接口都将停用。

### LangSmith 的 ISO/IEC 42001 说明：把权限、测试和改进留下证据

<a id="radar-iso-governance"></a>

- 来源：LangChain / LangSmith
- 来源渠道：官方、博客
- 证据性质：作者说明
- 原始日期：2026-11-24
- 链接：https://www.langchain.com/blog/ai-governance-iso-iec-42001-langsmith
- 摘要：LangChain 称其 AI 管理体系获得 ISO/IEC 42001 认证，文中说明的范围覆盖 LangSmith 正式可用功能及其管理的模型推理，并围绕谁有权行动、上线前怎么测试、运行时发生什么、之后怎样改进四个问题给出实例。权限分工与需要人工批准的工具调用留痕；评估数据集、代码和判分规则固定版本，连“空答案必须失败”等判分器行为也要测试；线上反馈回到回归集和修复 PR，最终合并仍由人审阅。这提供了一条管理证据链，不是给每个回答盖正确章，也不使客户部署自动合规。认证状态和范围是该公司的第一方说明，具体证书与适用条件仍需另行核验。

## 产品与真实采用

### 沃尔玛向 Meta 的 Muse 开放购物，用户在零售商账户里设定额度

<a id="radar-walmart-muse-cart"></a>

- 来源：Walmart
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-24
- 链接：https://corporate.walmart.com/news/2026/11/black-friday-deals-with-meta-muse
- 摘要：11 月 24 日起，用户可让 Muse 查找沃尔玛的黑色星期五优惠并在对话里结账。双方的分工可以从一张购物单看出来：Muse 把需求传给沃尔玛的接口，由沃尔玛匹配商品。首次加购时，用户在沃尔玛账户里建立代理档案、设置消费上限，还可以审批购买，事后查看哪些订单由代理完成。结账用的是账户里已保存的卡，退货仍按沃尔玛的规定办理。换了对话入口，商家仍负责管理购物权限和售后。

### 金州勇士把 Gemini 用到场馆互动，也用来搭建内部助手

<a id="radar-golden-state-gemini"></a>

- 来源：Google
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-24
- 链接：https://blog.google/products-and-platforms/products/gemini/gemini-golden-state/
- 摘要：Google 11 月 24 日公布与金州方面扩大的合作范围，覆盖勇士队、WNBA 的 Valkyries 队以及两支球队的主场 Chase Center。对球迷，计划中的互动入口包括场内大屏和场外数字渠道；对员工，金州方面正部署企业版 Gemini，围绕球队业务和篮球运营制作专用助手。大屏上能看到什么、员工用它处理什么工作，是两套不同的验收问题。公告没有说明内部助手具体参与哪些决策，也没给出工时节省数据。

### Every 重整 Checks：先看实际作品，再把具体反馈写成检查

<a id="radar-every-checks"></a>

- 来源：Every / Context Window
- 来源渠道：Newsletter、博客
- 证据性质：作者说明
- 原始日期：2026-11-24
- 链接：https://every.to/context-window/google-s-neon-is-great-on-a-short-leash
- 摘要：Every 在这一期汇编中介绍了评估工具 Checks 的重整方向：访谈八位同事后，团队不再把分数放在体验起点，而希望先让人浏览实际输出，记录“这句话不对”“这里做得好”等反应，再将其转成明确的二元检查，并展示不同任务上的模型表现。云端执行也是需求，相关工作仍处于内部打磨阶段，不能写成已经全面发布的产品。汇编中的 Neon 使用经验提供了同一个提醒：生成漂亮的图示或分析视频，并不意味着引用文章、后续执行和无需监督也可靠。这里应先保存可观察的作品与反馈，再解释评分；这是团队经验与产品设计，不是已证明能消除评估误判的实验。

## 能力与证据

### GPT-6 蛋白设计研究：有实验结合信号，但完整流程仍依赖专用模型

<a id="radar-protein-design"></a>

- 来源：OpenAI / Onava
- 来源渠道：官方、博客
- 证据性质：作者研究
- 原始日期：2026-11-24
- 链接：https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities
- 摘要：OpenAI 展示通用模型通过推理和代码提出蛋白骨架、重设计序列及预测分子结合的研究。与 Onava 的第一组湿实验测试了基于 GPT-6.2 骨架的322个小型结合蛋白，35个对预定靶点出现结合信号，五个靶点均有命中。关键区别在于：提出骨架时未调用专用蛋白生成模型，但后续序列由 SolubleMPNN 提供，候选筛选仍使用专用结构预测模型；其他序列重设计实验也经过筛选。这不是端到端零样本取代生物模型，更不是药物疗效证据。作者还报告，单凭序列预测完整结构明显落后于专用模型，部分公共基准可能受记忆影响。价值是让自然语言约束进入设计环节，下一关仍是特异性、稳定性、功能及安全验证。

### Astra 寻找系外行星：从旧观测中筛出候选，不等于已经发现新行星

<a id="radar-exoplanet-candidates"></a>

- 来源：OpenAI / Kevin Bond / Ethan Byrd
- 来源渠道：官方、博客
- 证据性质：作者说明
- 原始日期：2026-11-24
- 链接：https://openai.com/index/searching-for-distant-planets-with-astra
- 摘要：Kevin Bond 用 Codex 编写程序分析约10万颗恒星的 Kepler 档案，Ethan Byrd 则用 Astra 分析约1900万颗恒星的公开望远镜数据。流程不是让模型凭图片猜行星，而是检索既有方法、写搜索代码、筛查周期性亮度下降，再检查候选。SETI Institute 天文学家的独立搜索找到了 Bond 的两个相同信号，这只增加了信号层面的可信度；Byrd 提交的一项候选仍待进一步分析。双星掩食、仪器温度变化等也可能造成变暗，最终还需后续观测、统计分析和研究发表。因此应把“扩大公众参与的搜索能力”“重复检出信号”与“确认行星存在”分开，不能把处理的恒星数量当作发现数量。

### 历史研究个案：模型提出作者假说，研究者调取档案完成关键验证

<a id="radar-history-archive"></a>

- 来源：Mark Humphries / Generative History
- 来源渠道：博客
- 证据性质：作者实测
- 原始日期：2026-11-24
- 链接：https://generativehistory.substack.com/p/gpt-62-astra-solves-a-historical
- 摘要：历史学者 Humphries 把耶鲁收藏的一本1808年匿名旅行画册交给预发布 GPT-6.2 Astra。按作者记录，模型约22分钟后提出 Chabot 的作者假说，并指出可以订取的旅行日记档案。真正补上证据的是后续人工工作：作者向档案馆索取材料，对照笔迹和行程，并找到日记中记载画下对应景物的段落。模型连接分散线索、提出可证伪假说，人与馆藏服务完成了它无法直接取得的档案核验。这是单个专家主持的研究案例，不是受控历史学基准，也不能把22分钟说成从搜索到档案验证的总耗时；作者关于模型推理方式和未来职业变化的解释仍是判断。

<!-- radar-visual:chabot-diary -->
[![旅行日记第36至37页的原文扫描，右页开头记载作画行为](<https://substack-post-media.s3.amazonaws.com/public/images/3308b848-1190-43ea-a105-f7b2878a688a_2000x1208.jpeg>)](<https://substack-post-media.s3.amazonaws.com/public/images/3308b848-1190-43ea-a105-f7b2878a688a_2000x1208.jpeg>)

*右页开头可见记载作画的句子，这是作者后来调取的日记材料，而非模型凭空生成的证据。将日期、地点、笔迹和对应画作放在一起核对，才把搜索所得假说推进到具体史料支持；图片本身不能代替完整的作者归属论证。 图片来源：[Generative History / Mark Humphries · Lafayette Microfilm Collection, Special Collections, Cleveland State University](https://generativehistory.substack.com/p/gpt-62-astra-solves-a-historical)。点击图片查看原尺寸。*
<!-- /radar-visual:chabot-diary -->

### Simon 的能力拐点回顾：生成代码之后，困难转向持续行动与人的判断

<a id="radar-inflection-reflection"></a>

- 来源：Simon Willison
- 来源渠道：博客
- 证据性质：观点推演
- 原始日期：2026-11-24
- 链接：https://simonwillison.net/2026/Nov/24/llm-inflection-points/
- 摘要：Simon 回顾自己的使用体验：从可靠完成编码任务，到在明确目标和工具支持下持续推进，再到制作并实际试玩较复杂的游戏。他强调，能力提升会改变人如何委派工作，却不自动回答目标是否值得做、产物是否有趣、权限该开放到哪里。文中的模型、月份和游戏体验是个人历史与主观评价，不是同日发布清单，也不是统一环境下的模型排名。对实践更有用的问题是：任务有无可观察的完成条件，工具权限与反馈是否足够，以及哪些最终判断必须由使用者保留；不能只由“能跑很久”推出自主性可靠。

## 构建与运行

### KV 缓存感知路由：少重算前缀，也要防止把热副本排满

<a id="radar-kv-routing"></a>

- 来源：Daily Dose of Data Science · Avi Chawla
- 来源渠道：Newsletter、博客
- 证据性质：作者说明
- 原始日期：2026-11-25
- 链接：https://blog.dailydoseofds.com/p/kv-cache-aware-load-balancing-clearly
- 摘要：教程解释了为什么轮询或只挑队列最短的副本会错过可复用的 KV 缓存：同一长前缀已在某个 worker 上计算过，再次路由过去可减少 prefill。但缓存命中最多的副本也可能最拥堵，因此路由要同时估计未缓存计算和排队代价，而不是把所有请求送往一个“最热”节点。前缀块的标识依赖之前的上下文，前块变化会使后续块失去相同前缀身份；worker 的缓存新增、淘汰事件则用于更新路由视图。文中的小整数代价是解释例子，不是毫秒实测。这里的机制是选择已有缓存的位置，不等于跨机器搬运 KV 张量；固定工具说明放前面可以提供复用机会，但不保证所有负载都加速。

<!-- radar-visual:kv-cache-wait -->
[![有前缀缓存但长队列的副本A，与无缓存但短队列的副本B的总等待和计算时间对比](<https://substack-post-media.s3.amazonaws.com/public/images/c4effe15-0c49-4d33-bf85-72e96c1c74ef_2528x1696.jpeg>)](<https://substack-post-media.s3.amazonaws.com/public/images/c4effe15-0c49-4d33-bf85-72e96c1c74ef_2528x1696.jpeg>)

*看下方的时间条：左侧虽然减少了 prefill，却被较长等待抵消；右侧多算一段前缀，仍可能更早结束。这是缓存收益与排队代价的机制示意，不是两台实际服务器的延迟基准，也不表示总应选无缓存副本。 图片来源：[Daily Dose of Data Science / Avi Chawla](https://blog.dailydoseofds.com/p/kv-cache-aware-load-balancing-clearly)。点击图片查看原尺寸。*
<!-- /radar-visual:kv-cache-wait -->

### 持续追踪 · Agent Lake：从执行轨迹与结果，走向存储、搜索与修复工具链

<a id="radar-agent-lake"></a>

- 来源：LangChain / LangSmith
- 来源渠道：官方、博客
- 证据性质：作者说明
- 原始日期：2026-11-24
- 链接：https://www.langchain.com/blog/the-agent-lake
- 摘要：继此前将 trace 与 PR 结果关联的成本分析后，LangChain 这次将 Agent Lake 描述为存储与智能计算相结合的产品体系：底层 SmithDB 保存执行轨迹，在线评估检查预设指标，AI Search 则支持按临时问题查询和组合筛选，而不是要求提前定义所有评价。Insights 聚合使用与失败模式，Engine 据此提出修复 PR，再经测试、评估和人工审阅；SmithTune 尝试利用较好的轨迹调优模型，并比较结果。新增重点是从可观察数据到检索、修复和训练的工具链，而非再造一个总分。用户反馈、PR 合并结果与评审模型分数仍须区分来源。文章是厂商对产品体系的说明，内部基准与客户叙述不能直接证明任意团队的收益。

<!-- radar-visual:agent-lake-flow -->
[![生产智能体的trace进入SmithDB，分流到评估搜索及智能分析自动化，再将改进反馈到生产的流程图](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b0512f552f4543358bae21f_agent-lake-flow-hires.png>)](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b0512f552f4543358bae21f_agent-lake-flow-hires.png>)

*箭头从生产轨迹进入存储，向右分成在线评估与搜索、Insights/Engine/SmithTune等改进工具，再回到生产。它表示产品体系的数据与反馈路径，不意味着评审模型的高分就是业务成功，或生成的修复可以免除人工审阅。 图片来源：[LangChain / LangSmith](https://www.langchain.com/blog/the-agent-lake)。点击图片查看原尺寸。*
<!-- /radar-visual:agent-lake-flow -->

### Microduck 避障：冻结步行策略，另训感知控制层，再监督迁移到实机

<a id="radar-microduck-navigation"></a>

- 来源：NVIDIA / Hugging Face team blog
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-24
- 链接：https://huggingface.co/blog/nvidia/microduck-obstacle-avoidance
- 摘要：这篇实现教程保留已有步行策略，用独立避障策略读取头部 ToF 距离网格与机器人状态，将操作者请求的速度改成更安全的转向指令，再交给步行策略产生关节动作。训练在 Isaac Lab 中随机化障碍布局、传感噪声和延迟，部署时必须配套原来的步行策略，而不是随意替换底层控制器。作者展示了实机绕锥桶的运行，并先安排不驱动机器人运动的数据检查，再由操作者监督低速试跑，保留松杆停止、近距刹车和陈旧传感数据停止。执行策略 actor 只读取实机可得到的输入，额外模拟状态仅供训练时的 critic 使用，部署不需要这些真值；演示也不构成任意障碍环境下的安全保证。

<!-- radar-visual:microduck-layouts -->
[![四组模拟场景在机器人与绿色目标之间重排纸箱、锥桶、垃圾桶和挡板](<https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/uesbJUW3FYJxujnhTMbxN.png>)](<https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/uesbJUW3FYJxujnhTMbxN.png>)

*比较四格中机器人到绿色目标之间的不同障碍排列：训练改变布局，避免只记住一条固定路线。这里展示的是模拟训练场景，不是四次实机成功率，也不能仅凭场景随机化推出真实环境中的安全性。 图片来源：[NVIDIA / Hugging Face team blog](https://huggingface.co/blog/nvidia/microduck-obstacle-avoidance)。点击图片查看原尺寸。*
<!-- /radar-visual:microduck-layouts -->

### Datasette Charts 0.2a0：聊天生成图表后，界面改动也能回到模型上下文

<a id="radar-datasette-charts"></a>

- 来源：Simon Willison
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-24
- 链接：https://simonwillison.net/2026/Nov/24/datasette-charts/
- 摘要：Simon 在聊天中用 #stats 选择数据表，要求绘制 sqlite-utils 下载量随时间变化的图表；智能体先在对话中生成图表，再打开图表构建器面板。使用者手动切换为 datasette 下载量后，智能体能看到更新并描述新的图表。配套的 Datasette Agent 0.7a1 修复了面板中的片段导航等问题。这比“生成一张图后结束”多了一条反馈路径：人可以在可视化工具里直接修改，模型继续围绕修改后的状态协作。这里是早期 alpha 插件的作者演示，不能由这一次流程推定所有数据正确、所有插件兼容或图表已经适合公开决策；数据来源、查询和图表表达仍需核对。
