---
title: "AI 雷达日报：2026-11-22"
date: 2026-11-22
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-22-infographic.webp
---

覆盖窗口：2026 年 11 月 21 日 12:00 至 11 月 22 日 12:00（日本时间）。

## 本期重点

- [AI 短剧用上真人肖像，首个案例和平台招募是两回事](#radar-shortical-actor-consent)
- [同一份权重可以跑不同轮数，只比层数会漏掉什么？](#radar-transformers-loop-support)
- [知识工厂：让执行者报告缺口，由专门的维护者更新知识](#radar-knowledge-factory)

## 产品与真实采用

### 真人授权给 AI 短剧，Shortical 的首例靠单独签约

<a id="radar-shortical-actor-consent"></a>

- 来源：TechCrunch / Lucas Ropek
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-11-21
- 链接：https://techcrunch.com/2026/11/21/is-selling-an-ai-version-of-your-face-to-this-microdrama-startup-the-future-of-hollywood/
- 摘要：短剧《Inevitable》里，演员 Aki Avni 扮演把肖像授权给制片方的自己，出镜的却是他的数字替身。11 月 21 日，TechCrunch 刊出对演员和制作方的采访。Shortical 称，这次直接和本人签了协议，是公司第一次在 AI 作品中使用真人肖像。网站另外招募愿意授权肖像的创作者，但公司向记者确认，当时还没有通过这条渠道签下一份合同。首部作品由此有了清楚的授权来源，平台能否让其他人以同样方式参与、获得多少报酬，仍要看各自的合同。

## 能力与证据

### Transformers 5.24.0 接入循环模型，推理时能调几轮要看具体权重

<a id="radar-transformers-loop-support"></a>

- 来源：Hugging Face / Transformers
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-21
- 链接：https://github.com/huggingface/transformers/releases/tag/v5.24.0
- 摘要：只数神经网络有多少层，可能低估一次推理的工作量。Transformers 新接入的 Inkling 2 Mini 有 24 个解码层，但第 6 至第 17 层要反复执行三遍；另有研究版权重允许改变循环次数。NVIDIA 的 Dory 则允许同一份权重在推理时调整循环次数，用更多计算换取可能的质量提升。比较这类模型的延迟时，需要同时记录用的哪版权重、跑了几轮。这次更新的是框架支持，不能把这些模型都算作同日首次发布。

### 持续追踪：两套黎曼假设候选证明，先区分声明与核验

<a id="radar-riemann-proof-claims"></a>

- 来源：Latent.Space / AINews
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-11-21
- 链接：https://latent.space/p/ainews-riemann-hypothesis-proved-twice-independently/
- 摘要：AINews 将 Levent Alpöge 所称的 Claude 协作论证，与 Alessandro Masullo 的人类候选草稿并列讨论：前者强调 Lean 材料，后者强调长期人工推导。报道本身仍列出模型型号、人工引导程度及验证进度等未知项，不能把标题中的“proved”直接当作数学界已接受的结论。与此前的人类草稿公告相比，新增焦点是 AI 协作论证如何被检查，以及超长形式材料怎样对应自然语言命题。公开代码、完成编译和确认命题及公理边界不是同一阶段；这些候选声明仍需独立验证。

## 构建与运行

### FastMCP 4.2.4 修正授权状态，单个工具适配失败也不再拖垮整个列表

<a id="radar-fastmcp-proxy-and-listing"></a>

- 来源：PrefectHQ / FastMCP
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-21
- 链接：https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.4
- 摘要：一个工具的参数定义无法按要求转换，客户端却连其他工具都看不到。FastMCP 在这个版本里缩小了故障范围：转换规则无法应用时，只隐藏受影响的那个工具，其余工具仍可列出。另一组修复落在 OAuth 代理上，处理并发请求下授权凭据的重复兑换问题，并让已经撤销的访问令牌在刷新后继续失效。前者维护工具的可用性，后者维护授权决定，升级验收时两种情况需要分别确认。

### 知识工厂：执行 agent 报告缺口，curator 维护知识

<a id="radar-knowledge-factory"></a>

- 来源：LangChain / Harrison Chase
- 来源渠道：官方、博客
- 证据性质：作者说明
- 原始日期：2026-11-21
- 链接：https://www.langchain.com/blog/knowledge-factory
- 摘要：LangChain 将组织知识分成操作技能、相对稳定的领域知识、访问实时数据的方法，而不是把所有数据复制进一份不断膨胀的记忆。执行 agent 在工作中标记缺失或错误；独立的 curator agent 结合这些标记、运行轨迹和原始资料，定期更新知识。文中的收入报告案例把数据库列名变化与人类提出的新格式要求分别写回相关技能。关键分工是“发现问题”与“维护知识”分开，避免执行者为了完成眼前任务随意改写共享事实。这是 LangChain 的内部实践说明，不是已经证明适用于所有组织的标准。

### Muru：把请求内部的 SQL 与外部调用展示出来

<a id="radar-muru-tracing"></a>

- 来源：Simon Willison / Graham Dumpleton
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-21
- 链接：https://simonwillison.net/2026/Nov/21/muru/
- 摘要：Simon Willison 介绍 mod_wsgi 作者借助 AI 开发的 Rust 服务端 Muru，并指向其持续公开的工程记录。最新一篇用 Flask 书店示例说明：结合 wrapture 的插桩，开发工具栏可将请求拆成 SQL、外部请求和异常，暴露“查一次书单、再逐本查询作者和库存”的 N+1 模式；改成 JOIN 与批量库存查询后，示例变为一次 SQL 和一次外部调用。工具栏用于开发运行，不等于生产模式也注入页面；追踪需 Python 3.12 及相应依赖，且有开销。这里的 AI 信号是辅助开发与专家判断相结合，不是又一个 agent 模型发布。

[追踪工具栏详解：Graham Dumpleton 原文](https://grahamdumpleton.me/posts/2026/11/muru-tracing-in-the-toolbar/)

<!-- radar-visual:muru-request-trace -->
[![Muru 的请求追踪树中，获取书单之后交替出现作者查询和外部库存请求](<https://grahamdumpleton.me/posts/2026/11/muru-tracing-in-the-toolbar/trace.png>)](<https://grahamdumpleton.me/posts/2026/11/muru-tracing-in-the-toolbar/trace.png>)

*先看缩进：books 下面的作者查询与库存调用反复出现，右侧时间条显示它们在同一请求中依次执行。这是作者书店示例修改前的追踪画面，不是修复后的一次查询结果，也不是通用性能基准。 图片来源：[Graham Dumpleton](https://simonwillison.net/2026/Nov/21/muru/)。点击图片查看原尺寸。*
<!-- /radar-visual:muru-request-trace -->

### ByteByteGo：用版本、部署与运维责任比较开放权重和 API

<a id="radar-open-weights-tradeoffs"></a>

- 来源：ByteByteGo
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-11-21
- 链接：https://blog.bytebytego.com/p/ep234-docker-vs-kubernetes
- 摘要：本期系统设计周刊中，AI 相关图解比较开放权重与托管模型的七类取舍。持有模型文件便于自己固定版本、检查权重与安排部署，但也要承担运行环境和运维；调用托管 API 则需关注供应商的快照退役、接入方式与服务条款。成本不能只看一次请求报价，还要计入利用率和运营负担。它适合作为逐项询问的选型框架，而不是所有厂商的统一规格表；微调能力、商用许可和私有部署范围仍须按具体模型及服务确认。

## 产业与治理

### 算力供应链评论：融资、采购与长期租约的连锁风险

<a id="radar-compute-contract-chain"></a>

- 来源：老范讲故事
- 来源渠道：博客
- 证据性质：观点推演
- 原始日期：2026-11-22
- 链接：https://lukefan.com/2026/11/22/us-china-chip-decoupling-taco-tech-selloff/
- 摘要：老范这篇产业评论将算力生意拆成许可、GPU 采购、银行融资、机房建设与长期租约等环节，认为其中一处受阻，会影响后续交付与现金流，恢复交易也不只是改变商品报价。其分析提醒读者区分“已经建好机房”和“有稳定、可执行的客户合同”。文中企业案例与政策判断来自作者引用的媒体报道，不能外推成所有客户都受同一限制，也不是对股市下一步走势的确定预测。这里的价值是观察合同与融资之间的依赖关系，而非把评论当作法规原文。
