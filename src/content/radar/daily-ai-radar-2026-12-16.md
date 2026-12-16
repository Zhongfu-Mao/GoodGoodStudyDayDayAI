---
title: "AI 雷达日报：2026-12-16"
date: 2026-12-16
category: radar
cadence: daily
radarFormat: 2
lang: zh
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-16.mp3
audioDuration: 926
audioSize: 7408997
coverImage: /images/radar/daily-ai-radar-2026-12-16-infographic.webp
plainSummary: "路透称英伟达暂停向中国交付部分 AI 芯片，原因与期限不明。Allstate 披露疑似 AI 驱动的网络攻击，部分服务因公司的遏制措施中断。Google Flow 开始向符合条件的 Ultra 用户分批开放多镜头视频制作预览。"
draft: false
tags: []
---

## 本期重点

- [路透称英伟达暂停向中国交付部分按现行规则可供货的 AI 芯片。对采购方而言，能出口与能按期交货是两回事。](#radar-nvidia-china-shipments-pause)
- [Allstate 披露，11 月发现的异常疑似由 AI 驱动的网络攻击所致；部分业务中断源于公司主动断开应用和系统。](#radar-allstate-incident-disclosure)
- [Google Flow 向符合条件的 Ultra 用户分批开放预览，用户可在同一对话里规划、配音和修改最长 60 秒的多镜头视频。](#radar-google-flow-creative-agent)

## 产业与治理

### 持续追踪｜路透：英伟达暂停向中国交付部分可出口的 AI 芯片

<a id="radar-nvidia-china-shipments-pause"></a>

- 来源：Reuters
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-15
- 链接：https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/
- 摘要：路透 12 月 15 日援引两名未具名的知情人士称，英伟达已通知中国客户，暂停交付四款按现行美国出口规定可供货的 AI 芯片，其中包括 L20、RTX Pro 5000 和 RTX Pro 6000D。报道未说明暂停原因或将持续多久；英伟达当时未立即回应置评请求。

  此次披露的是部分型号的交付变化，不是美国出台新禁令，也不代表英伟达停止向中国交付所有产品。对已经安排算力采购的客户，出口规则允许供货，并不保证原定交付时间不变。

### Allstate 披露疑似 AI 驱动的网络攻击，调查仍在进行

<a id="radar-allstate-incident-disclosure"></a>

- 来源：Allstate（SEC 8-K）
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-15
- 链接：https://www.sec.gov/Archives/edgar/data/899051/000089905126000166/all-20261215.htm
- 摘要：美国保险公司 Allstate 在 12 月 15 日提交的 8-K 中披露，自 11 月 18 日起陆续发现技术系统出现可疑活动，目前认为是 AI 驱动的网络攻击。公司在应对过程中主动下线部分应用、暂停访问部分系统，导致客户服务、保险代理人支持和新业务销售暂时受阻；理赔和道路救援则启用了备用方案。

  公司的调查还在进行，事件的完整范围、性质及影响尚不清楚。按当时掌握的信息，Allstate 判断事件未对财务状况或经营业绩产生重大影响，且不太可能产生此类影响。这是公司在调查未结束时的判断。

### Manifest 获 6000 万美元种子轮融资，Harbor Hub 正式开放

<a id="radar-manifest-harbor-hub-launch"></a>

- 来源：Alex Shaw（Manifest）、Latent Space
- 来源渠道：X、播客
- 证据性质：公开披露
- 原始日期：2026-12-15
- 链接：https://x.com/alexgshaw/status/2132898562648539598
- 摘要：联合创始人 Alex Shaw 宣布，Manifest 在 Harbor 项目基础上成立，完成由 a16z 与 Laude Ventures 共同领投的 6000 万美元种子轮融资。首款产品 Harbor Hub 同时正式开放，让团队集中管理强化学习环境、智能体的试跑过程和评测结果。

  在 [Latent Space 访谈](https://latent.space/p/harbor/)里，Shaw 用一道数学题演示了如何把任务说明、智能体运行的隔离环境，以及核查答案的验证器分开。这样可以在相同任务和评分规则下比较多次试跑，而不只是看一段演示结果。融资与开放是此次公布的动作；访谈用于说明工作原理，节目主持人 swyx 披露自己是 Manifest 的天使投资人。

### Goodfire 完成 2 亿美元 C 轮，为模型可解释性研究扩充资源

<a id="radar-goodfire-series-c"></a>

- 来源：Goodfire、Semafor
- 来源渠道：官方、新闻报道
- 证据性质：公开披露
- 原始日期：2026-12-15
- 链接：https://www.goodfire.com/blog/our-series-c
- 摘要：Goodfire 宣布完成 2 亿美元 C 轮融资，由 NEA 领投，Juniper Ventures 等参投。Goodfire 向 [Semafor](https://www.semafor.com/article/12/15/2026/goodfire-raises-200-million-in-bid-to-finally-understand-ai) 披露的投后估值为 21 亿美元；这一数字是估值，不是融资额。

  公司计划用新资金增加算力和人员，研究能否把模型的输出追溯到内部运算机制。长期目标之一是利用内部信号发现不符合预期的行为，并在训练时找到成因。融资扩充了研究资源，不代表公司已经解释了一整个大模型，也不证明现有模型因此更安全。

## 产品与真实采用

### Google Flow 开放新版制作智能体预览，在同一对话里完成多镜头视频

<a id="radar-google-flow-creative-agent"></a>

- 来源：Google Labs
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-15
- 链接：https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-agent-preview/
- 摘要：Google Flow 开始向年满 18 岁且符合条件的 Google AI Ultra 用户分批提供桌面网页版抢先体验。新版智能体可以在同一对话里做分镜、生成画面与旁白、把音乐对齐剪辑点，并编辑最长 60 秒的多镜头视频。比如做一支产品短片，可以上传品牌标志，先敲定镜头表，再只换一个镜头或调整旁白时机，不必重做整条视频。

  符合条件的用户会自动加入，并可在设置里切回经典版。功能和可用性因地区等条件而异，生成图片和视频仍消耗标准 Flow 点数。Google 计划在 2027 年初扩大开放，但当前并非所有 Flow 用户都能使用。

### OpenAI 企业用量报告：头部与中间组的差距从 4.9 倍扩大到 8.1 倍

<a id="radar-openai-enterprise-output-tokens"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-15
- 链接：https://openai.com/index/enterprise-ai-in-2027/
- 摘要：OpenAI 按每位活跃用户的输出 token 数对符合条件的企业逐月排序，比较排在前 10% 和居于中间 10% 的两组。前者的人均用量是后者的 4.9 倍（2026 年 5 月）和 8.1 倍（11 月）。这是每月重新分组后的比较，衡量的是 OpenAI 产品里的用量差异，不是生产率，也不是固定一批企业的增长率。

  OpenAI 将 Codex、ChatGPT Work 和 Dots 归为智能体产品，与 ChatGPT 对比，不计入其他产品。按这个口径，智能体产品在企业输出 token 中的占比从半年前的 38% 上升到 11 月底的 76%。产品分类只是使用方式的近似指标，不能据此断定有多少员工在用智能体，或多少工作已被自动化。

### Amazon Bedrock 在印度开通 Claude Haiku 5.5 跨区域推理

<a id="radar-bedrock-haiku-india-inference"></a>

- 来源：AWS
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-15
- 链接：https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-claude-haiku-india-cris/
- 摘要：Amazon Bedrock 现在可通过印度地理范围的跨区域推理提供 Claude Haiku 5.5，覆盖孟买和海得拉巴两个 AWS 区域。选择这一方式时，推理请求在印度境内处理，但不保证固定在一个城市。

  这为有数据驻留要求的公共部门和受监管行业提供了额外的部署选项，例如处理客服请求或批量抽取数据。公告说明的是推理处理的地理边界，不等于应用整条数据链路已经合规。

## 能力与证据

### Nemotron 3.5 Decision：让智能体从给定选项里做决定

<a id="radar-nemotron-35-decision-model"></a>

- 来源：NVIDIA Developer Blog
- 来源渠道：博客
- 证据性质：官方宣称
- 原始日期：2026-12-15
- 链接：https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/
- 摘要：NVIDIA 发布了 80 亿参数的 Nemotron 3.5 Decision，并开放模型下载。与生成一段解释文字不同，它读入证据、问题和候选选项，直接返回各选项的概率。例如给客服请求选择处理工具时，应用可以把模型置信度低的请求交给更大的模型或人工。

  快速模式读取证据一次，一次回答多个问题；准确模式则把每个问题与证据一起读，适合问题不同、需要从长材料中找不同线索的情况。概率是给应用做路由或复核的输入，不能替代权限检查，也不保证模型选对。

<!-- radar-visual:nemotron-ticket-options -->
[![结账故障工单、紧急性问题和两个备选答案输入模型，右侧显示概率条](<https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/fig1-what-is-decision.gif>)](<https://developer-blogs.nvidia.com/wp-content/uploads/2026/12/fig1-what-is-decision.gif>)

*先看左侧，应用已经给出「是」和「否」两个选项。右侧的 98% 是模型对这张工单选「是」的概率，不是它处理所有工单的准确率。 图片来源：[NVIDIA Developer Blog](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)。点击图片查看原尺寸。*
<!-- /radar-visual:nemotron-ticket-options -->

### Ash 在 8 GB Jetson 上控制实体机械臂，演示两项从仿真学来的任务

<a id="radar-ash-jetson-sim-to-real"></a>

- 来源：Multiverse Computing（Hugging Face）
- 来源渠道：博客
- 证据性质：作者实测
- 原始日期：2026-12-15
- 链接：https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm
- 摘要：Multiverse Computing 演示了 Ash-Droid 在 8 GB 的 Jetson Orin Nano Super 上就地运行，控制 SO-101 机械臂把笔放进杯子，以及把零食棒递到人的手掌。两段演示都由模型根据桌面摄像头、腕部摄像头和文字指令完成，没有云端推理或人工遥控。

  团队用 MuJoCo 模拟两项任务，让脚本产生包括抓取失败后重试在内的轨迹，再用 NVIDIA Cosmos 把部分训练素材重渲染成更像实拍的视频。这两项任务没有实体示范训练数据，但此前的通用微调使用过公开的 SO-100/101 社区数据。结果只覆盖一台机械臂、一张桌子上的两项演示；实机多轮成功率尚未公布，SO-101 专用权重也尚未发布。

<!-- radar-visual:ash-sim-training -->
[![上半部标出 Ash-Droid 的通用微调与任务微调，下半部展示如何生成仿真训练数据](<https://cdn-uploads.huggingface.co/production/uploads/68aea9113e6515ab6246bc1a/_csNR6STuTKJBgEQGMBbQ.png>)](<https://cdn-uploads.huggingface.co/production/uploads/68aea9113e6515ab6246bc1a/_csNR6STuTKJBgEQGMBbQ.png>)

*上排橙色框用到了公开数据，紧接着的绿色框才是纯仿真训练。下排把这一步展开：脚本在虚拟桌面上操控机械臂，部分画面再由 Cosmos 重绘。 图片来源：[Multiverse Computing](https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm)。点击图片查看原尺寸。*
<!-- /radar-visual:ash-sim-training -->

## 构建与运行

### Meesho 让 AI 批准低风险代码变更，但先要求审查发现有据可查

<a id="radar-meesho-mreview-low-risk-prs"></a>

- 来源：OpenAI / Meesho
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-15
- 链接：https://openai.com/business/customer-stories/meesho-code-review-codex/
- 摘要：印度电商 Meesho 用 GPT-6.1 Sol 和 Codex SDK 构建了 mReview。多个智能体先从行为、安全和性能角度报出疑点，再由另一智能体沿调用代码和关联服务核对证据；找不到代码依据的疑点不发到拉取请求里。只有低风险且所有评论均已解决的请求才会被自动批准；系统拿不准时会提高风险等级。自动批准不等于自动合并。

  一次改动要测试商品价格是否对应正确的商品，却给所有测试商品填了同一个价格：交换顺序，测试也会通过。mReview 将它标为阻塞项；工程师在合并前改用不同价格，并补上对应关系的断言。这是厂商客户案例里的具体示例，不是对审查质量的独立评估。

### 持续追踪｜Datasette Agent 用 Fly Sprites 演示隔离的数据整理

<a id="radar-datasette-agent-fly-sprites"></a>

- 来源：Simon Willison、Fly.io
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-12-15
- 链接：https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/
- 摘要：Simon Willison 演示了新插件 `datasette-agent-sandbox-sprites`，让 Datasette Agent 可在隔离环境里运行代码，处理无法只靠 SQL 完成的数据导入或清洗。Fly Sprites 是他计划中的通用沙箱接口的第一个后端。这是一段插件演示，不是大规模生产部署或隔离效果的实证。

  同一天，[Fly.io 宣布 Sprites 2.0 正式可用](https://fly.io/blog/sprites-2/)。新版本可以从检查点复制独立环境，也能给一次性任务分配临时磁盘。Willison 披露，Fly.io 曾赞助他的工作，但没有为这段视频付费。

## 延伸阅读

### Dia 的分屏很适合边看边记，但可靠的助理还需要什么？

<a id="radar-dia-every-prelaunch-review"></a>

- 主题：产品与真实采用
- 来源：Every
- 来源渠道：博客
- 证据性质：作者实测
- 原始日期：2026-12-15
- 链接：https://every.to/vibe-check/vibe-check-dia-update
- 摘要：Every 团队在新版 Dia 正式推出前体验了四天。编辑 Laura Entis 一边看同事的演示文稿，一边在分屏里记笔记，之后让 AI 按指定模板整理成 Slack 反馈，不用把材料复制到另一个聊天工具。另一位编辑则发现，旨在清理闲置标签页的定时任务把正在编辑的草稿也归入了闲置标签。相同的浏览器上下文可以省掉准备材料的工夫，却不等于智能体知道哪些东西不能动。

  这篇评测更适合用来分开看两件事：分屏和笔记是否改善眼前的工作，以及历史记忆与后台任务能否长期信赖。测试时间短，Every 团队也已习惯并行使用多个智能体，不是 Dia 面向的入门用户。The Browser Company 提供了抢先试用；Every 的 CEO 在该公司被 Atlassian 收购前做过一笔小额天使投资。

<!-- radar-visual:dia-notes-split -->
[![Dia 浏览器并排展示课程网页、反馈笔记和带 Slack 操作记录的聊天栏](<https://cdn.every.to/uploads/editor/post/4697/optimized_a95bf0dd-6adf-4e2e-b2fd-d810f4269dd7.jpg>)](<https://cdn.every.to/uploads/editor/post/4697/optimized_a95bf0dd-6adf-4e2e-b2fd-d810f4269dd7.jpg>)

*从左往右看，编辑可以对照课程内容写笔记，再在右侧指定要发到 Slack 的反馈段落。中间的笔记仍然可见，发送前可以对照原文。 图片来源：[Every](https://every.to/vibe-check/vibe-check-dia-update)。点击图片查看原尺寸。*
<!-- /radar-visual:dia-notes-split -->
