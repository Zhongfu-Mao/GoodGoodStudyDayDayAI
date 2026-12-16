---
title: "AI 雷达日报：2026-11-08"
date: 2026-11-08
category: radar
cadence: daily
radarFormat: 2
lang: zh
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-08-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-11-08.mp3
audioDuration: 930
audioSize: 7438608
audioNotice: "封面与 AI 播客保留首发版的 2 条选题。正文另补 7 条，共 9 条。"
draft: false
plainSummary: "上海在港航物流里试验智能体，DeepSeek 公布部分中断记录。工具返回前后，系统怎样保留上下文、问题和结果？"
---

覆盖窗口：2026-11-07 12:00 至 2026-11-08 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [上海港航中试基地纳管 54 个业务智能体，离生产应用还有哪些检验](#radar-shanghai-transport-trials)
- [DeepSeek 记录 45 分钟部分中断，网页和 API 都在影响清单里](#radar-deepseek-partial-outage)
- [Qwen Code 并行子任务各自提问，用户可以换个顺序回答](#radar-qwen-child-questions)

## 产业与治理

### 上海把港航任务搬进中试基地，54 个智能体先纳入管理

<a id="radar-shanghai-transport-trials"></a>

- 来源：劳动观察 / 李高立
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-11-07
- 链接：https://www.51ldb.com/shsldb/sz/content/01a1b472dbfac001000066d533acd97d.html
- 摘要：11 月 7 日，上海在进博会上发布交通领域的人工智能行动方案，并启动航运物流枢纽人工智能中试基地建设。港口装卸、货物进出港和多种运输方式之间的交接，是要在这里验证的三类任务。现场报道提到，基地基础设施已大体建成，纳管了 54 个业务智能体。这个数是管理范围，不是已有 54 条生产线无人值守。以改船期为例，给出一份新调度表和让码头、车队都按新表执行是两件事。要判断中试能否进入生产，还得看异常指令能否交回人工，以及换班组后能否重现同样的结果。

## 产品与真实采用

### DeepSeek 记录了 45 分钟的部分中断，API 和网页均受影响

<a id="radar-deepseek-partial-outage"></a>

- 来源：DeepSeek Status
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-07
- 链接：https://status.deepseek.com/incidents/7219383236287
- 摘要：11 月 7 日 16:11 至 16:56（日本时间），DeepSeek 把 V4 Pro 和 V4.1 Flash 两项 API，以及对话、搜索服务列为部分中断。16:11 的记录已经写明修复已实施、正在观察，16:56 才确认恢复。因此这 45 分钟对应状态页标出的影响区间，不是从第一次报错到工程师动手的时间，也不代表每位用户都连续失败了 45 分钟。对同时依赖网页和 API 的团队，两个入口同时在影响清单里，单把操作从程序改到网页并不能保证恢复。公告没有给出故障根因。

### “妈祖”气象方案公布十个场景：从修正当地降水预报，到确认提醒送达

<a id="radar-mazu-local-forecasting"></a>

- 来源：上观新闻（东方财富转载）
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-11-07
- 链接：https://finance.eastmoney.com/a/202611073925562620.html
- 摘要：11 月 7 日，上海进博会配套活动公布十个气象智能预警应用场景。上观新闻对入选方案的梳理里，一支团队在现有气象模型上结合区域地形和物理条件做偏差修正，给出未来六天的降水预测；另一套方案统计收到警报后主动确认的人数，回应太少就再次提醒。两者改善的是不同环节。前者要比较修正前后的预报误差，后者要看消息触达和响应。一个项目入选，并不能证明预报一定更准；即使有人确认收到警报，也不等于已经采取了避险行动。

## 构建与运行

### Agent编排：把控制流、权限与执行结果分开检查

<a id="radar-orchestration-control"></a>

- 来源：ByteByteGo
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-11-07
- 链接：https://blog.bytebytego.com/p/ep232-6-frequently-used-orchestration
- 摘要：ByteByteGo的系统设计复习把六种Agent框架放在同一张图中，适合比较控制流的表达方式，而不是据此给框架排性能名次。图式编排强调共享状态、节点和边；角色与任务抽象强调分工；handoff则转移当前执行控制。LangGraph官方文档将持久执行、流式输出和人工介入列为运行时能力，OpenAI Agents SDK文档把handoff表示成模型可调用的工具；这些机制并不互斥，也不保证任务正确。文章另一张Claude Code请求图把模型提出编辑、权限检查、工具执行、结果返回与状态保存分开：提出动作不是动作已经执行，工具返回也需要检查实际结果。该图是作者的架构解释，不是对所有版本逐行验证的调用追踪；文中赞助内容的省token数字不构成独立对照结论。

<!-- radar-visual:agent-permission-execution-loop -->
[![Claude Code请求示意图，显示权限检查、工具执行、结果回传与状态保存](<https://substack-post-media.s3.amazonaws.com/public/images/e22c1706-e217-45fb-9156-72ce11785cc1_1270x1536.jpeg>)](<https://substack-post-media.s3.amazonaws.com/public/images/e22c1706-e217-45fb-9156-72ce11785cc1_1270x1536.jpeg>)

*从右侧Permissions沿箭头看，动作获准后才交给Tools与Execution，结果再回到Agent Loop，下方另有状态保存。图中的测试通过是示例输出，不能证明任意一次工具调用或整项任务都正确。 图片来源：[ByteByteGo](https://blog.bytebytego.com/p/ep232-6-frequently-used-orchestration)。点击图片查看原尺寸。*
<!-- /radar-visual:agent-permission-execution-loop -->

### Datasette问题报告：Firefox会沿分页响应头预取下一页

<a id="radar-firefox-prefetch"></a>

- 来源：Simon Willison
- 来源渠道：博客、GitHub
- 证据性质：作者实测
- 原始日期：2026-11-07
- 链接：https://github.com/simonw/datasette/issues/3046
- 摘要：Simon Willison在Firefox网络面板中发现，打开Datasette表格页还会请求下一页，原因是响应携带了`Link: <下一页地址>; rel="next"`。问题报告中的额外响应约为80KB HTML，服务器也要渲染这份可能没有人看的页面；80KB是该示例的大小，不是所有预取请求的固定成本。作者提出对Firefox的HTML页面停止发送这种响应头，但报告本身不证明修复已经合并或发布。这个案例说明，检查浏览器Agent或数据页面的成本时，需要看网络请求和服务端实际工作，不能只按用户点击次数估计；这里没有Agent性能提升的对照实验，也不意味着应删除所有客户端或格式的分页信息。

### Xinference 4.2：工具返回前，优先保留可复用的上下文

<a id="radar-xinference-agent-cache"></a>

- 来源：Xorbits / Xinference
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-07
- 链接：https://github.com/xorbitsai/inference/releases/tag/v4.2.0
- 摘要：智能体等外部工具时，GPU 可能已经转去处理别的请求。工具返回后，如果之前的上下文缓存被挤掉，模型就要重新计算那段输入。Xinference 4.2 让 Xavier 在等待期间优先保留相应的 KV 缓存，还能借助 Mooncake Store 扩展存储。上一版已接入跨后端的前缀复用，这次改变的是等待时的保留策略。它不保证缓存命中，更不能复用上一次的工具答案。评估收益时，可以固定提示词和并发量，改变工具等待时间，比较恢复后的首个词元延迟，同时看其他请求是否因此排队。

### Qwen Code 允许并行子任务各自等答案

<a id="radar-qwen-child-questions"></a>

- 来源：Qwen Code
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-07
- 链接：https://github.com/QwenLM/qwen-code/releases/tag/v0.27.0
- 摘要：一个子任务问“用哪个测试库”，另一个问“是否更新文档”，用户可能先答第二个。Qwen Code 0.27.0 让受管理的会话同时保留多个子任务的提问，答复不必遵循提问顺序，各自的草稿和错误也分开保存。Web Shell 还允许另开一个侧任务解释选项，原来的问题仍未作答。这个区别对需要人作决定的工作流很重要：请求说明不能被记成同意，晚到的回复也不能发给错误的任务。项目说明没有声称这会提高模型本身的判断能力。

### LiteLLM 修复大于 1 MiB 的 MCP 工具结果接收失败

<a id="radar-litellm-large-mcp"></a>

- 来源：BerriAI / LiteLLM
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-07
- 链接：https://github.com/BerriAI/litellm/releases/tag/v1.108.3
- 摘要：同一工具查一页数据能成功，改成导出整份结果却报事件流结束，问题未必出在工具本身。LiteLLM 1.108.3 长期支持版修复了从 1.103.0 起出现的问题：超过 1 MiB 的 MCP 返回值可能无法通过服务器发送事件流交给调用方。1 MiB 是这次故障的边界，不是 MCP 协议的统一上限。团队可以在同一链路上分别检查工具端完成记录、网关收到的字节数和客户端实际拿到的结果；对会写入数据的工具，先确认原操作是否完成，再决定要不要重试。

### Vercel AI SDK 收紧追踪记录，关闭输出采集时也排除逐词时间

<a id="radar-ai-sdk-trace-output"></a>

- 来源：Vercel AI SDK
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-07
- 链接：https://github.com/vercel/ai/releases/tag/ai%407.0.165
- 摘要：一段语音转写除了整段文字，还可能带有每个词和对应的起止时间。如果只去掉全文，逐词记录仍可能暴露原话。Vercel AI SDK 7.0.165 改为在关闭输出记录时，也不把这类逐词时间信息送入遥测。另一个改动是清理文本生成结果中供追踪系统接收的服务请求网址，避免连带传出凭据。两处改动约束的是 SDK 传给观测系统的内容，不会清除平台此前留存的日志，也不覆盖应用另行打印的数据。
