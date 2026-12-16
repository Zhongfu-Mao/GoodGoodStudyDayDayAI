---
title: "AI 雷达日报：2026-11-17"
date: 2026-11-17
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: false
tags: []
description: "远程使用受控算力的新规、macOS 的授权变化，以及 Ask Maps 各地区可用的功能。"
coverImage: /images/radar/daily-ai-radar-2026-11-17-infographic.webp
---

回溯补编｜本期覆盖 2026 年 11 月 16 日 12:00 至 17 日 12:00（日本时间）。延伸阅读单列，不计入当日新事件。

## 本期重点

- [美国新规看数据中心向谁提供算力，也看客户的最终母公司](#radar-bis-remote-compute)
- [Mac 桌面代理要能在只获部分授权时工作](#radar-apple-mac-permissions)
- [Ask Maps 扩大行程规划，查询预约空档仍有地区限制](#radar-ask-maps-itinerary)

## 产业与治理

### 美国把部分受控算力的远程访问纳入出口管制

<a id="radar-bis-remote-compute"></a>

- 来源：BIS
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-16
- 链接：https://www.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology
- 摘要：美国商务部工业与安全局（BIS）11 月 16 日公布临时最终规则，定于 11 月 19 日生效。按第 744.24 条，无论数据中心位于何处，若出口、再出口或境内转移特定先进芯片时已知该中心正向或将向特定企业直接或间接提供超过门槛的算力，原则上须获许可。这里看企业本身或最终母公司的总部是否在澳门或 D:5 组国家。单一或相互连接的数据中心合计计算，门槛为总处理性能（TPP）超过 1,200 万，并非所有云服务一律受限。

[规则原文与生效日](https://www.federalregister.gov/documents/2026/11/19/2026-23529/addressing-remote-access-to-advanced-semiconductors)（11 月 16 日公开查阅，19 日正式刊登）。

### 四家外部机构将进入模型训练和内部使用环节做评估

<a id="radar-embedded-assessments"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-16
- 链接：https://openai.com/index/our-first-phase-of-embedded-assessments
- 摘要：OpenAI 与 Apollo Research、METR、Transluce 和 Goodfire 签约，首阶段把评估范围延伸到模型训练和内部使用。相较于只测试公开接口，评估人员可按需查看部分模型检查点、训练和评测数据，并向工程团队核实情况。四家机构的任务和访问范围各不相同；签约意味着可以展开调查，还没有给出模型通过独立检验的结论。

### 美国 403 座超大规模数据中心一年耗电多少？

<a id="radar-harvard-data-center-scope"></a>

- 来源：Harvard T.H. Chan School of Public Health
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-11-16
- 链接：https://hsph.harvard.edu/news/hyperscale-data-centers-energy-consumption-carbon-emissions-newly-estimated-by-researchers/
- 摘要：哈佛团队用卫星图像识别美国 403 座超大规模数据中心，按不同运行负载估算，这批设施从 2024 年 5 月至 2025 年 4 月合计耗电 68 至 99 太瓦时。区间反映研究者对设备利用程度的不同假设。机房同时承载云计算、模型训练和在线服务等负载，不能把整个区间写成 AI 的用电量，也不能拿它代替 2026 年的实测。

### 儿童保护机构可申请免费使用图像初筛服务

<a id="radar-safety-review-priority"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-16
- 链接：https://openai.com/index/strengthening-online-child-safety
- 摘要：OpenAI 向通过审核的机构免费提供一项图像分类服务，协助儿童保护团队安排人工复核的先后顺序。服务也会对可能由 AI 生成的内容给出提示。对人手有限的团队，变化在于可以先排查需要优先处理的材料。分类结果不是最终认定，也没有向所有开发者无条件开放。

## 产品与真实采用

### Ask Maps 能安排行程，但代查预约先从美国开始

<a id="radar-ask-maps-itinerary"></a>

- 来源：Google
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-16
- 链接：https://blog.google/products-and-platforms/products/maps/ask-maps-holiday-travel-features-2026/
- 摘要：Google 开始在 Android 和 iOS 推送 Ask Maps 更新。规划多日行程时，地点会按日期和顺序标在地图上，出发时还能再查路况和营业状态。行程规划与已保存地点搜索适用于提供 Ask Maps 的地区；出发前的路线提示、上网或致电商家查找空档则先在美国推出。找到可选时间之后，用户仍须决定是否预约。

### macOS 27.3 测试版让用户按应用或文件夹授权

<a id="radar-apple-mac-permissions"></a>

- 来源：Apple Developer
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-16
- 链接：https://developer.apple.com/news/?id=oqng0zjk
- 摘要：Apple 在 macOS 27.3 beta 2 中把「设备控制与数据访问」拆成系统与应用保护覆盖（System & App Protection Override）和辅助功能两项设置。前者可只授权操作特定应用，另一项独立的「完全磁盘访问」则可限于选定文件夹。用户也可选择每次询问。桌面代理要能处理只拿到部分权限的情况。变化适用于新申请，此前的授权继续有效。

### 跨系统办理 MRI 申请，医生与保险授权专员分别审什么？

<a id="radar-mri-review"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-16
- 链接：https://openai.com/index/advancing-computer-use-for-healthcare-teams
- 摘要：在 OpenAI 用合成病历做的演示里，患者只发了一条消息，背后却有两次交接。代理从电子病历调取既往检查和理疗记录，把检查申请、就诊记录和回复草稿交给医生；再到保险门户填写事前授权申请，交给授权专员复核。两边用的是同一份病历，审核责任却不同。演示展示了草稿如何流转，不能据此判断真实申请的获批率。

同日的[产品公告](https://openai.com/index/more-ways-to-move-care-forward-with-chatgpt-for-healthcare/)还介绍了临床检索的改进和 20 多个新插件，不能据此推断这些流程都已在医院投入使用。

## 能力与证据

### 试点中 68% 的科学家用 ChatGPT 构思，谁先提出问题？

<a id="radar-research-ideation"></a>

- 来源：OpenAI Economic Research
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-11-16
- 链接：https://openai.com/index/science-at-the-frontier
- 摘要：OpenAI 用自动分类器分析了暑期试点中 1,819 名科学家的逾 58 万条科研消息。68% 的科学家曾用 ChatGPT 构思研究。换成只看构思类消息，36% 是研究者带着已有想法请模型完善，23% 是请模型提出研究问题。前一个比例数的是人，后两个数的是消息，不能据此说大多数研究问题出自模型。

同日的[研究者计划公告](https://openai.com/index/expanding-chatgpt-for-academic-researchers/)另有一组数字：11 月 23 日拟开放 5 万份新资助，每份覆盖申请者和最多两名合作者，提供 Plus。最多 15 万人是这轮的名额上限，并非上面那项研究的样本数。

### 暂停一段视频会错过什么？从 FLUX 3 看声音的作用

<a id="radar-flux-three-signals"></a>

- 来源：Latent.Space／Black Forest Labs
- 来源渠道：播客
- 证据性质：观点推演
- 原始日期：2026-11-16
- 链接：https://latent.space/p/bfl
- 摘要：拍一张照片能看见球的位置，连起来播放才能看出轨迹。球在镜头外撞上物体，声音还能提示碰撞发生的时刻。Black Forest Labs 的开发者借此解释，为什么让 FLUX 3 一起学习图像、视频和声音。评估生成的视频，不妨观察镜头绕到人物背后时，发型和动作能否与前一幕接上。这是访谈给出的观察角度，不能据此断言模型已经理解物理规律。

<!-- radar-visual:flux-horse -->
[![灰马在草地上奔跑的三格连续画面](<https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/349354cd-819f-4893-a1cf-c7bae8662f05/flux3-strip.jpg>)](<https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/349354cd-819f-4893-a1cf-c7bae8662f05/flux3-strip.jpg>)

*从左到右看马腿的伸展和收拢。静帧能展示动作变化，却没法告诉你蹄声是否恰好落在触地那一刻。 图片来源：[Latent.Space / Black Forest Labs](https://latent.space/p/bfl)。点击图片查看原尺寸。*
<!-- /radar-visual:flux-horse -->

## 构建与运行

### LLM 0.37.3：日志里的数组为什么多了一层引号

<a id="radar-sqlite-array-log"></a>

- 来源：Simon Willison
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-16
- 链接：https://simonwillison.net/2026/Nov/16/llm/
- 摘要：Simon Willison 发布 LLM 0.37.3，修复 Homebrew 包遇到的日志兼容问题。SQLite 从 3.54.0 升到 3.54.1 后，子查询返回的 JSON 数组按 SQL 文本处理。外层再构造对象时，字段值就从 `[1]` 变成了字符串 `"[1]"`。作者给出的办法是先用 `json()` 解析子查询结果，再把它传给外层函数。若测试只看日志能否写入，就会漏掉字段类型的变化。

### 纳德拉谈模型切换：企业要能带走哪些东西

<a id="radar-nadella-agent-portability"></a>

- 来源：Gergely Orosz／The Pragmatic Engineer
- 来源渠道：播客
- 证据性质：观点推演
- 原始日期：2026-11-16
- 链接：https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes
- 摘要：在 Gergely Orosz 的访谈中，萨提亚·纳德拉建议把模型、代理的运行框架和长期记忆分开，避免三者绑在同一供应商手里。可以用一次假想迁移来检验这个建议：换掉模型，原来的任务记录还能读取吗？调用工具的规则还有效吗？这是访谈引出的设计问题，节目没有给出迁移成本的对照测试。

## 延伸阅读

### 重读 Instacart 搜索：同一批标签为什么既进缓存又进训练集

<a id="radar-instacart-query-cache"></a>

- 主题：构建与运行
- 来源：ByteByteGo
- 来源渠道：Newsletter
- 证据性质：作者说明
- 原始日期：2026-11-16
- 链接：https://blog.bytebytego.com/p/how-instacart-uses-llms-to-make-people
- 摘要：ByteByteGo 在 11 月 16 日用一个含混的搜索词重讲了 Instacart 于 2025 年 11 月 13 日公开的设计。搜“verdant machine”，只看字面像在找机器，结合商品目录和购买记录，指向的却是果蔬饮品。离线模型生成的标签经目录校验后，一份供高频查询直接命中，另一份用来训练处理未命中查询的小模型。值得重看的是同一份数据如何服务两条路径，并非本周才上线的新功能。

<!-- radar-visual:instacart-tagging -->
[![离线生成的搜索标签分流到缓存和实时模型训练的流程图](<https://substack-post-media.s3.amazonaws.com/public/images/a9de85e3-e787-4ccd-91ea-21c55cf6c9be_3100x2022.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/a9de85e3-e787-4ccd-91ea-21c55cf6c9be_3100x2022.png>)

*从左侧蓝色标签库出发，一条线通向黄色缓存，另一条通向下方的模型训练。新查询只有没命中缓存，才会沿红色箭头交给实时模型。 图片来源：[ByteByteGo](https://blog.bytebytego.com/p/how-instacart-uses-llms-to-make-people)。点击图片查看原尺寸。*
<!-- /radar-visual:instacart-tagging -->
