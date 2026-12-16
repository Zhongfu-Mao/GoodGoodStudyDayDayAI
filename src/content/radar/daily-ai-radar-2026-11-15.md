---
title: "AI 雷达日报：2026-11-15"
date: 2026-11-15
category: radar
cadence: daily
radarFormat: 2
lang: zh
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-15-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-11-15.mp3
audioDuration: 996
audioSize: 7968527
audioNotice: "封面与 AI 播客保留首发版的 6 条选题。正文另补 4 条，共 10 条。"
draft: false
plainSummary: "Cybercab 月费回应和正式价格有何区别？再看抓取仿真的时间步长、浏览器任务里的阻碍和文档引用的实际落点。"
---

覆盖窗口：2026-11-14 12:00 至 2026-11-15 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [马斯克提出约 115 美元的月费参照，订单价格还没有据此改变的证据](#radar-cybercab-fee-response)
- [Motphys 放大仿真步长，抓取测试的 100% 说明了什么](#radar-motrixsim-step-size)
- [Browser Use 从成功记录里找阻碍，先分清 13 次运行与 39 次判定](#radar-browser-use-gotchas)

## 产品与真实采用

### 马斯克认为 Cybercab 月费太高，约 115 美元仍只是他提出的参照

<a id="radar-cybercab-fee-response"></a>

- 来源：Elon Musk / Tesla
- 来源渠道：X
- 证据性质：作者说明
- 原始日期：2026-11-14
- 链接：https://x.com/elonmusk/status/2121492849002987844
- 摘要：特斯拉此前已开始邀请部分用户预订个人使用的 Cybercab。受邀者 Marques Brownlee [展示的下单条件](https://x.com/MKBHD/status/2121420350160302304)包括在得州指定城市交车、限区域运行和每月约 300 美元的订阅费。新的进展是马斯克在回复中说，他认为月费过高，理应接近其他车型 FSD 与联网服务合计每月约 115 美元的水平，全国可用则取决于监管批准。这段回复表达了他想改成什么价格，没有给出新合同、执行日期或扩大运行区域的时间表。

### Plannotator：Agent 尚未收到时，撤回回复并继续编辑

<a id="radar-plannotator-undelivered"></a>

- 来源：Plannotator
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-15
- 链接：https://github.com/backnotprop/plannotator/releases/tag/v0.28.65
- 摘要：v0.28.65 允许撤回尚未送达 Agent 的回复，并将文字和附件恢复到输入框。改完再发是新消息。这解决的是等待队列里的纠错，不等于取消已运行的任务，也不能收回 Agent 已经收到的指令。

## 产业与治理

### Grok Imagine：团队调整报道引出算力分配问题

<a id="radar-grok-imagine-compute"></a>

- 来源：老范讲故事
- 来源渠道：博客
- 证据性质：观点推演
- 原始日期：2026-11-15
- 链接：https://lukefan.com/2026/11/15/elon-musk-cuts-grok-imagine-team-compute/
- 摘要：作者援引媒体对 Grok Imagine 团队缩减的报道，推测图像、视频生成可能在与其他业务竞争算力。团队调整报道和算力去向推测是两回事；文中没有可核验的内部资源分配，也不能据此推断产品已经停止运营。

## 能力与证据

### Motphys 披露抓取仿真对比：把时间步长从 2 毫秒拉到 10 毫秒

<a id="radar-motrixsim-step-size"></a>

- 来源：Motphys
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-14
- 链接：https://www.prnewswire.com/news-releases/chinese-team-drops-a-game-changer-motphys-launches-motrixsim-1-0--sparking-industry-buzz-302939513.html
- 摘要：机器人模拟器把连续运动切成许多小步。步长放大五倍，同样一秒钟内的计算步数就从 500 次降到 100 次，物体受扰后会不会悄悄滑脱也更值得检查。Motphys 在介绍 MotrixSim 1.0 时报告，让 Franka 机械臂抓取不同形状物体并施加扰动，在 2 毫秒和 10 毫秒两种步长下，这项仿真测试的通过率都为 100%。这是厂商设计的单项测试，不能由此得出整套训练快了五倍，更不能换算成真机抓取成功率。

## 构建与运行

### Browser Use 让评审模型记录成功途中的阻碍，39 次判定只来自 13 次运行

<a id="radar-browser-use-gotchas"></a>

- 来源：Browser Use
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-14
- 链接：https://github.com/browser-use/browser-use/releases/tag/1.0.5
- 摘要：Browser Use 1.0.5 默认多调用一次用户配置的模型，对照任务检查轨迹、页面和截图，也可关闭评审。即使最后成功，表单曾拒收输入、网站曾限流等经历也会被记下。项目组把 13 次真实运行分别评了三遍。在网站确实造成阻碍的 15 次判定中，新版全部记下了问题，原先只有 6 次；另外 24 次顺利运行的判定中，也有 2 次报出问题。最终成败判定不变。改进在于留下更多排错线索，不能把复评次数当作独立任务数。

### Docling 转换 Word 文档时保留脚注里的链接和外链的段落定位

<a id="radar-docling-word-links"></a>

- 来源：Docling
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-14
- 链接：https://github.com/docling-project/docling/releases/tag/v2.150.1
- 摘要：Docling 2.150.1 修复了 DOCX 转换中的几处细节：脚注、尾注中的链接不再丢掉目标地址，外链末尾指向具体小节的片段也会保留，段落自身的大纲级别可用于识别标题。对知识库而言，能打开一份上百页的规范，和点击回答里的引用就落到正确条款，使用成本差得很远。升级后可以拿一份脚注指向外部规范小节的文档，沿着转换结果实际点回去，检查标题层级和落点有没有一起保住。

### TensorFold：同一推理引擎增加 Ollama 兼容入口

<a id="radar-tensorfold-ollama"></a>

- 来源：TensorFold
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-15
- 链接：https://github.com/ashhart/TensorFold/releases/tag/v1.2.9
- 摘要：TensorFold v1.2.9 新增 Ollama 兼容接口，覆盖聊天、生成、嵌入和部分模型查询，与已有的 OpenAI 风格接口走同一推理引擎。入口兼容不等于后端行为相同，迁移时仍宜检查流式响应、工具调用和错误返回。新版也支持把服务启动参数放进 TOML 文件，便于记录和复用部署配置。

### Datasette：用兼容端点把本地模型接入数据代理

<a id="radar-datasette-local-llm"></a>

- 来源：Simon Willison
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-14
- 链接：https://simonwillison.net/2026/Nov/14/datasette-llm/
- 摘要：datasette-llm 为其他 Datasette 插件提供模型配置，新版支持 OpenAI 兼容端点。作者用 LM Studio 托管 Qwen，让本机 Datasette Agent 使用该模型处理数据请求。这是本地服务器演示，不代表 Datasette Lite 能在浏览器里直接运行同一个模型，也没有评估查询正确率。

<!-- radar-visual:datasette-lm-studio -->
[![Datasette Agent 界面显示 lmstudio-qwen、用户查询及 SQL 工具](<https://static.simonwillison.net/static/2026/lmstudio-datasette-agent.webp>)](<https://static.simonwillison.net/static/2026/lmstudio-datasette-agent.webp>)

*顶部标出所选模型，下方显示用户请求和 SQL 工具的运行过程。截图说明本地模型能接入此演示，不是查询正确率测试。 图片来源：[Simon Willison](https://simonwillison.net/2026/Nov/14/datasette-llm/)。点击图片查看原尺寸。*
<!-- /radar-visual:datasette-lm-studio -->

### datasette-vega：在浏览器里给表格和查询结果画图

<a id="radar-datasette-vega"></a>

- 来源：Simon Willison
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-14
- 链接：https://simonwillison.net/2026/Nov/14/datasette-vega/
- 摘要：插件更新以兼容较新的 Datasette alpha；由于 Datasette Lite 已能运行这类 JavaScript 插件，作者把示例搬到了 Lite。用户可从表或自定义查询结果选择列，交给 Vega-Lite 渲染。这是独立于语言模型的数据可视化路径，不需要先让 Agent 生成图表。

<!-- radar-visual:datasette-vega-browser -->
[![Datasette Lite 中选择字段生成柱状图的界面](<https://static.simonwillison.net/static/2026/datasette-vega.webp>)](<https://static.simonwillison.net/static/2026/datasette-vega.webp>)

*图中在界面选择柱状图、航空公司列和一项死亡人数列。它演示如何映射字段，不应用来给航空公司作安全排名。 图片来源：[Simon Willison](https://simonwillison.net/2026/Nov/14/datasette-vega/)。点击图片查看原尺寸。*
<!-- /radar-visual:datasette-vega-browser -->

### ByteByteGo：需要并行或独立复核时，再拆成多个 Agent

<a id="radar-agent-control-loops"></a>

- 来源：ByteByteGo
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-11-14
- 链接：https://blog.bytebytego.com/p/ep233-kubernetes-explained-for-busy
- 摘要：这一期用两种结构解释任务怎么拆：线性任务可让一个 Agent 在同一循环中规划、选工具、读结果；能并行的子任务或需要与作者分开的复核，可以交由协调者分配。拆分会引入协调成本。这是架构取舍，不是多 Agent 更准确或更便宜的普遍实测。

<!-- radar-visual:agent-control-loops -->
[![上方是单 Agent 的循环，下方是协调者分配多个角色的结构](<https://substack-post-media.s3.amazonaws.com/public/images/5233378c-3c59-40b1-9de2-6515b9d3e928_2484x3002.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/5233378c-3c59-40b1-9de2-6515b9d3e928_2484x3002.png>)

*上半图由同一个 Agent 往返调用工具；下半图把研究、写作等工作分给不同角色，再由协调者衔接。结构图不比较实际费用或准确率。 图片来源：[ByteByteGo](https://blog.bytebytego.com/p/ep233-kubernetes-explained-for-busy)。点击图片查看原尺寸。*
<!-- /radar-visual:agent-control-loops -->
