---
title: "AI 雷达日报：2026-11-18"
date: 2026-11-18
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: false
tags: []
description: "英伟达数据中心收入翻番，微软尝试授权权重，GPT‑6.2 分为复杂任务和日常任务两条路线。"
coverImage: /images/radar/daily-ai-radar-2026-11-18-infographic.webp
---

回溯补编｜本期覆盖 2026 年 11 月 17 日 12:00 至 18 日 12:00（日本时间）。延伸阅读单列，不计入当日新事件。

## 本期重点

- [英伟达数据中心收入同比增长 110%，下季预测多算一周](#radar-nvidia-fy27-q3)
- [微软为企业提供自己部署获授权模型的选择](#radar-mai-licensed-weights)
- [GPT‑6.2 的两款模型分别面向复杂工作和日常任务](#radar-gpt62-astra-sol)

## 产业与治理

### 英伟达季度营收 1,158 亿美元，数据中心占近 93%

<a id="radar-nvidia-fy27-q3"></a>

- 来源：NVIDIA
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-17
- 链接：https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027
- 摘要：截至 10 月 25 日的 2027 财年第三季度，英伟达营收同比增长 103%，其中数据中心收入 1,076 亿美元，同比增长 110%。读下一季指引还要注意两个条件：该季比平时多一周，公司预计营收约 1,300 亿美元、上下浮动 3%，且预测没有计入来自中国的数据中心计算收入。后一个数字是预测，不是已经交付的订单。

[向美国证监会提交的财报附件](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/0001045810-26-000088-index.htm)

### Isomorphic Labs 完成 50 亿美元 C 轮融资

<a id="radar-isomorphic-series-c"></a>

- 来源：Isomorphic Labs
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-17
- 链接：https://www.isomorphiclabs.com/articles/isomorphic-labs-announces-series-c-investment-round
- 摘要：Isomorphic Labs 宣布完成 50 亿美元 C 轮融资，Greenoaks 和红杉资本共同领投，Alphabet 继续投资。公司打算把资金用于扩展 AI 制药平台和候选药物开发。这里能确认的是一家公司获得了扩大研发投入的资金，融资额本身不代表产品销售收入，也不能回答候选药物能否通过临床验证。

## 产品与真实采用

### 微软在 Ignite 提出模型权重授权，企业可以在自己的 Azure 环境运行

<a id="radar-mai-licensed-weights"></a>

- 来源：Microsoft AI
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-17
- 链接：https://microsoft.ai/news/microsoft-ignite-2026/
- 摘要：微软在 Ignite 介绍七款 MAI 模型，并公布 MAI Licensed Weights。按照微软的方案，企业可用自有数据调整获授权的模型，部署在自己的 Azure 环境中，自行控制访问。这和按次调用托管 API 的差别，在于企业多了一种掌握部署和定制的方式。商业授权不等于公开下载，也不能由此推断能在任意云平台运行。

### Suno 让已有歌曲直接生成短片，视频额度与歌曲分开

<a id="radar-suno-visuals"></a>

- 来源：Suno
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-17
- 链接：https://suno.com/blog/introducing-visuals
- 摘要：Suno 在网页、iOS 和 Android 推出 Visuals。把曲库中的歌拖进去，就能生成最长 15 秒的初始片段，再延长、修改，或用文字重新描述画面。公司称画面会跟随歌曲结构和歌词，是否对得准要看具体作品。歌曲与视觉内容的额度分别购买，已有的歌曲额度不能当作视频制作预算。

### Gemini 代办：分开看任务执行和操作授权

<a id="radar-gemini-tasks-authorization"></a>

- 来源：Google
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-17
- 链接：https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/
- 摘要：Google 宣布基于 Gemini 4 Hydrogen 的免费更新在美国、日本、韩国、加拿大、澳大利亚和印度逐步推出，更高级的能力从美国开始。按官方描述，执行任务使用独立虚拟机；某些操作仍需确认或事先授权。虚拟机隔离解决的是任务在哪里运行，不等于应用已获授权，也不保证任务必定成功。

<!-- radar-visual:gemini-channels -->
[![Gemini 设置中的 Channels 入口和短信、邮件选项](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/resized_Gemini_Tasks_-_Text__Ema.width-1200.format-webp.webp>)](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/resized_Gemini_Tasks_-_Text__Ema.width-1200.format-webp.webp>)

*左图选中 Channels，右图展示从短信或邮件发起任务、接收进度的选项。能从哪里发起任务，和允许它代做哪些操作，是两件事。 图片来源：[Google](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/)。点击图片查看原尺寸。*
<!-- /radar-visual:gemini-channels -->

### ChatGPT for Sales：把客户背景带到会前准备和跟进

<a id="radar-chatgpt-sales-plugins"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-17
- 链接：https://openai.com/index/introducing-chatgpt-for-sales/
- 摘要：OpenAI 推出 Sales 插件，并宣布超过 30 个新增或增强的合作伙伴插件，用客户关系管理系统、通话等资料辅助会前准备、提案与跟进。实际可用范围取决于套餐、地区、管理员设置与账号授权；支持回写的流程也要看具体插件和审核环节。公告说明的是工作流接入，不是成交率提升的证据。

<!-- radar-visual:sales-workflows -->
[![ChatGPT for Sales 按六类销售工作列出的工具](<https://images.ctfassets.net/kftzwdyauwt9/48BvXASnmKpi0EzXrUaWyG/5dc54e82256fe60ad4fe6431d3a6412e/introducing-chatgpt-for-sales-connected-tools.png>)](<https://images.ctfassets.net/kftzwdyauwt9/48BvXASnmKpi0EzXrUaWyG/5dc54e82256fe60ad4fe6431d3a6412e/introducing-chatgpt-for-sales-connected-tools.png>)

*左下是会议记录，上方中间是客户管理，右下是报价与合同。跟进一个客户可能要跨三组工具，清单本身并不代表已经获得每个系统的写入权限。 图片来源：[OpenAI](https://openai.com/index/introducing-chatgpt-for-sales/)。点击图片查看原尺寸。*
<!-- /radar-visual:sales-workflows -->

## 能力与证据

### GPT‑6.2：Astra 面向复杂任务，Sol 面向日常工作

<a id="radar-gpt62-astra-sol"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-17
- 链接：https://openai.com/index/introducing-gpt-6-2-astra-sol/
- 摘要：OpenAI 把 Astra 定位于复杂、持续多步的工作，把 Sol 定位于日常任务。公告明确覆盖开发者 API，以及 ChatGPT Work 和 Codex 的 Plus、Pro、Enterprise 和 Edu 用户。发布方称，在部分评测中，新模型能用更少的输出 token 完成任务。输出变短不等于整套工作流更省：实际比较还要计入输入、缓存、工具往返和重试。

## 构建与运行

### Datasette Lite：在浏览器运行 Python，并给演示固定版本

<a id="radar-datasette-lite-workers"></a>

- 来源：Simon Willison
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-17
- 链接：https://simonwillison.net/2026/Nov/17/datasette-lite/
- 摘要：新版 Datasette Lite 由 Service Worker 拦截请求，经父页面转给运行 Pyodide 和 Datasette 的 Web Worker。演示链接可固定 Datasette、SQLite 及插件版本，分享复现用数据时不必另起应用服务器。这次改动的是浏览器里的应用运行方式，不是给某个地图插件增加功能；远程数据仍须允许跨源读取。

<!-- radar-visual:datasette-worker -->
[![Datasette Lite 在浏览器内转发请求并返回查询结果的路径](<https://static.simonwillison.net/static/2026/datasette-lite-diag.webp>)](<https://static.simonwillison.net/static/2026/datasette-lite-diag.webp>)

*沿实线看，请求经 Service Worker 和页面脚本转送到右侧绿色区域，Python 在那里查询 SQLite。虚线是结果回到页面的路线，整个往返都发生在浏览器里。 图片来源：[Simon Willison](https://simonwillison.net/2026/Nov/17/datasette-lite/)。点击图片查看原尺寸。*
<!-- /radar-visual:datasette-worker -->

## 延伸阅读

### Cloudflare 访谈：先选动作，或按类型提取字段

<a id="radar-cloudflare-clef-clairic"></a>

- 主题：构建与运行
- 来源：Latent.Space／Richard MacManus
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-11-17
- 链接：https://latent.space/p/cloudflare/
- 摘要：Cloudflare 的 AI 平台产品负责人在访谈中区分两类模型：Clef 负责决策，Clairic 则从输入按类型提取字段。这样的区分有助于判断一个环节究竟需要开放式生成，还是只需要选项或结构化值。访谈提到正在尝试更广泛的模型，也强调后训练方向；这不等于那些模型已发布。

### 外部沙箱：隔离执行代码，不等于隔离整个代理

<a id="radar-external-sandboxes-code"></a>

- 主题：构建与运行
- 来源：Simon Willison／Prime Radiant
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-17
- 链接：https://blog.primeradiant.com/external-sandboxes-for-coding-agents/
- 摘要：作者用三个原型说明，编码代理可以留在原环境，把部分执行交给外部运行环境。边界由实际经由沙箱的工具决定：如果编辑等操作仍在宿主机执行，就不受这个沙箱约束。原文早于本期窗口，因窗口内的作者补充介绍而重读；三个原型也不等同于完整安全评估。

### 推理芯片解说：为什么单请求解码关注内存往返

<a id="radar-rdu-decode-dataflow"></a>

- 主题：构建与运行
- 来源：Daily Dose of Data Science
- 来源渠道：Newsletter
- 证据性质：作者说明
- 原始日期：2026-11-17
- 链接：https://blog.dailydoseofds.com/p/the-next-ai-inference-architecture
- 摘要：这篇解说明确披露有 SambaNova 参与合作，以其 RDU 为例，对比 GPU 解码中部分算子之间经主显存传递中间结果，以及数据流芯片把部分中间结果留在片上流水线的做法。值得看的是中间数据在哪一层交接，不是标题里的倍数：文中涉及不同硬件和模型的数字，不能当作同等条件下的 GPU 对照。
