---
title: "AI 雷达日报：2026-11-28"
date: 2026-11-28
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-28-infographic.webp
---

覆盖窗口：2026-11-27 12:00 至 2026-11-28 12:00（日本时间，起点不含、终点含）。末尾两篇为延伸阅读，保留原始日期，不计作本期新事件。

## 本期重点

- [美国 AI 出口项目允许按海外需求组队，客户已有的部分也要说明](#radar-ita-on-demand-consortia)
- [OpenAI 反诉苹果，离职时的数据处理成争议焦点](#radar-openai-apple-counterclaim)
- [芯片设计助手要找回的不只是旧图纸，还有当时的判断依据](#radar-laboro-chip-design)

## 产业与治理

### 美国公布 AI 出口项目联合体新路径，企业可以针对具体买方组队

<a id="radar-ita-on-demand-consortia"></a>

- 来源：International Trade Administration / Federal Register
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-27
- 链接：https://www.govinfo.gov/content/pkg/FR-2026-11-27/html/2026-24107.htm
- 摘要：11 月 27 日刊载于美国《联邦公报》的通知，给已有明确海外需求的企业增加了一条申报路径。按需组建的联合体可以只提供买方缺少的技术层，但须说明如何与既有或拟采购的设施、能力拼成完整的五层方案，并核实整体的内容和所有权要求。比如买方自备的部分，也不能从合规说明里直接删掉。文件 11 月 25 日已经送交备案，11 月 30 日才开始滚动受理申请。这里说的是出口项目认定，并非授予一揽子出口许可。

### OpenAI 在商业秘密诉讼中反诉苹果，争议涉及离职员工如何处理资料

<a id="radar-openai-apple-counterclaim"></a>

- 来源：CBS News / Megan Cerullo
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-11-27
- 链接：https://www.cbsnews.com/colorado/news/openai-countersues-apple-trade-secrets-lawsuit/
- 摘要：据 CBS News 11 月 27 日报道，OpenAI 在苹果 6 月提起的商业秘密诉讼中提出反诉。苹果此前指控两名前员工为 OpenAI 开发硬件而窃取资料。OpenAI 在反诉中质疑苹果的离职安排，认为这些安排让苹果很容易指控离职者及新雇主掌握了商业秘密。苹果向 CBS 回应称，争议是员工有意获取并使用未公开信息，而非无意中保留资料。双方对行为与意图的说法相反，反诉本身不能证明任何一方的主张成立。

## 产品与真实采用

### Laboro.AI 推出芯片设计助手，把老工程师的判断和当时的验证结果放在一起

<a id="radar-laboro-chip-design"></a>

- 来源：Laboro.AI / PR TIMES
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-27
- 链接：https://prtimes.jp/main/html/rd/p/000000078.000027192.html
- 摘要：仿真结果里的一处波动，为什么当年值得资深工程师停下来检查？日本 Laboro.AI 11 月 27 日发布的设计辅助方案把电路数据、验证结果、设计文档和版本履历串起来，再关联工程师当时注意到了什么、依据是什么。它可以在拟案、仿真和验证阶段提供参考，原有电子设计自动化工具仍然保留。公司把客户控制环境、只读访问原始数据和记录访问行为列为基本方针；公告没有给出量产项目缩短设计周期的实测值。

### G2i 访谈：数据交付从数量竞争走向任务与验证器设计

<a id="radar-g2i-ai-training-data-market"></a>

- 来源：Latent Space
- 来源渠道：播客
- 证据性质：作者说明
- 原始日期：2026-11-27
- 链接：https://latent.space/p/inside_the_ai_training_data_market_gabe_greenberg_g2i/
- 摘要：G2i 创始人 Gabe Greenberg 在 Latent Space 访谈中描述，前沿实验室需要的不只是更多标注，而是能定位模型短板的专业任务、种子数据、RL 环境与验证器。任务太易缺乏训练价值，太难则更像评测；交付还要经过反馈与迭代，因此工程师必须学习与生产应用不同的质量要求。采购也并非一律独占：受访者称，一些客户接受共享现成数据以降低价格，定制独占数据则更贵。这提供了观察训练数据供应链的具体视角，但不是经独立验证的行业全景。G2i 同时赞助本期节目并联合主办相关会议；其增长、客户结构和市场规模判断应视为有商业利益关系的第一方陈述，而不是采购或投资依据。

## 能力与证据

### Q.ANT 想把部分非线性计算交给光芯片，能省多少还得看整机

<a id="radar-qant-coprocessor"></a>

- 来源：WIRED / Joel Khalili
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-11-27
- 链接：https://www.wired.com/story/a-new-breed-of-chip-runs-ai-models-using-waves-of-light/
- 摘要：在 WIRED 11 月 27 日刊出的访谈里，Q.ANT 首席执行官 Michael Förtsch 给光处理器安排的是协处理器角色。常规线性运算仍交给 GPU，部分复杂的非线性运算尝试利用光波完成，少做中间步骤，就有机会减少反复读写内存的能耗。他认为芯片可以利用 90 纳米工艺制造，但也承认组装等供应环节需要时间成熟。要验证这条路线是否划算，还得在相同任务和输出质量下比较整机能耗，不能把某一步的简化直接换算成机房节电率。

### KVAE-3.0：分别为图像、视频与立体声构造潜空间

<a id="radar-kvae-3-tokenizers"></a>

- 来源：Kandinsky Lab / Hugging Face
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-11-27
- 链接：https://huggingface.co/blog/kandinskylab/kvae-3
- 摘要：Kandinsky Lab 公布 KVAE-3.0 的代码与权重，包含独立的图像、视频和音频 VAE，并不是一个统一处理所有模态的模型。图像分支保持 8×8 空间压缩、32 个潜通道，在重建之外，把加噪潜变量送进辅助预测头，对齐冻结 DINOv2 的图像特征；预测头训练后移除，不增加同样的推理支路。视频分支用更强的时空压缩与 V-JEPA 特征对齐；音频分支则联合处理左右声道，兼顾声道间相位与立体声结构。作者同时报告重建和下游生成实验，但指标并非全面领先，图像重建 PSNR 相对前代的变化也很小。选择这类编码器，需要一起看压缩预算、感知细节和后续生成任务，不能只按一项重建分数排序。

<!-- radar-visual:kvae-feature-alignment -->
[![KVAE图像训练图：重建支路与加噪潜变量对齐冻结DINOv2特征的辅助支路](<https://huggingface.co/datasets/rtyasdf/k3-blog-asset/resolve/main/image-training.svg>)](<https://huggingface.co/datasets/rtyasdf/k3-blog-asset/resolve/main/image-training.svg>)

*编码器输出一边用于解码重建，一边经归一化、加噪和预测头，与冻结 DINOv2 的图像特征计算对齐损失。预测头仅辅助训练，训练后移除；图中并不是推理时再额外运行一套 DINOv2。 图片来源：[Kandinsky Lab / KVAE-3.0 authors](https://huggingface.co/blog/kandinskylab/kvae-3)。点击图片查看原尺寸。*
<!-- /radar-visual:kvae-feature-alignment -->

## 构建与运行

### Pydantic AI 2.77.0 遇到缺失的技能库默认继续，任务成功不等于技能已加载

<a id="radar-pydantic-skills-discovery"></a>

- 来源：Pydantic AI
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-27
- 链接：https://github.com/pydantic/pydantic-ai/releases/tag/v2.77.0
- 摘要：升级后，若未显式指定处理方式，Skills 遇到不存在的技能库目录会跳过；库不可读或路径并非技能库时，会告警后继续。单个技能目录或说明文件读不了，也改为告警并跳过。需要缺库即停止的团队可显式选择报错模式。命令行工具 pax 还改为优先搜索距离当前目录最近的技能文件夹，所以从不同子目录启动，有可能选到同名技能的另一份定义。验收时查看实际加载的技能及其路径，比只看任务是否结束更能说明问题。

### Scenario：把模拟用户、被测 Agent 与裁判接入测试

<a id="radar-scenario-agent-testing"></a>

- 来源：Daily Dose of Data Science
- 来源渠道：Newsletter
- 证据性质：作者说明
- 原始日期：2026-11-27
- 链接：https://blog.dailydoseofds.com/p/test-agents-using-agents-528
- 摘要：Daily Dose 用 CrewAI 旅行规划器演示 LangWatch Scenario：模拟用户与被测 Agent 对话，裁判再按自然语言标准检查结果；把调用封装进适配器，就能通过 PyTest 运行。例子要求目的地在四小时车程内，但没有明确出发地，裁判因此无法确认条件，判为失败。这里暴露的是信息采集缺口，不能仅据这个结果断言目的地确实太远；修正方法是要求规划器先追问位置。它让测试覆盖到多轮交互，而不只比对单次回答。实际采用时，模拟用户与模型裁判仍可能共同漏掉情形；裁判的通过或失败，是待核查的评测结果，不等同于确定性的正确性证明。

<!-- radar-visual:scenario-missing-origin -->
[![旅行规划测试失败的终端截图：裁判无法确认目的地在四小时车程内](<https://substack-post-media.s3.amazonaws.com/public/images/90083405-8782-488e-8bed-1752d17a9167_1666x592.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/90083405-8782-488e-8bed-1752d17a9167_1666x592.png>)

*这是一次场景运行的失败报告，不是整体成功率调查。裁判确认了目的地、行程和预算，却因缺少出发地而无法确认四小时车程；应先追问位置，而不是把“无法判定”直接当作路线确实超时。 图片来源：[Daily Dose of Data Science / Avi Chawla](https://blog.dailydoseofds.com/p/test-agents-using-agents-528)。点击图片查看原尺寸。*
<!-- /radar-visual:scenario-missing-origin -->

### datasette-charts 0.4a0：用一次插件试作找出接口摩擦

<a id="radar-datasette-charts-0-4a0"></a>

- 来源：Simon Willison’s Weblog
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-27
- 链接：https://simonwillison.net/2026/Nov/27/datasette-charts/
- 摘要：持续追踪：继此前介绍的 0.2a0 后，Simon Willison 发布 datasette-charts 0.4a0，并为项目建立独立文档站，提供插件编写教程和可在 Datasette Lite 中运行的图表示例。这不是图表插件钩子的首次出现：钩子此前已经存在，只是作者尚未真正拿它写扩展。他让 Claude Opus 5.5 试作实验插件，借实际调用发现设计中的摩擦，再在这一版修整接口。值得借鉴的是先做一个下游消费者，再检查扩展点是否好用，而不是只凭接口定义判断可扩展性。原文是作者的简短发布说明，没有给出开发效率测量，也不足以推断整个图表运行时或底层数据架构都已重写。

## 延伸阅读

### Trainium3 跑 LTX-2.5：先消除主机端重复工作，再谈并行

<a id="radar-trainium3-video-ltx-2-5"></a>

- 主题：构建与运行
- 来源：Hugging Face
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-11-27
- 链接：https://huggingface.co/blog/video-trainium3
- 摘要：这篇工程记录值得细读，是因为它把视频生成的瓶颈拆到了主机与加速器两端，而不只列吞吐数字。AWS 为团队提供一个月的 trn3.48xlarge 使用机会；团队组合四路张量并行与八路序列并行，在 32 个 NeuronCore、模型已加载的条件下，用约 22–23 秒生成十秒、2048×1024、带音频的视频。一个关键修正是只让 rank 0 做文本编码，再分发结果，避免各进程在 CPU 重复工作；还包括通信缓冲、连续布局及 CPU 线程绑定。初次模型加载仍约三分钟，部分组件也留有问题。早期四核低分辨率与优化后的三十二核高分辨率不是同条件比较，不能据此推导硬件代际性能比。本文保留页面日期作工程深读，不将未确认的精确首发时刻当作本期新事件。

<!-- radar-visual:trainium-parallel-layout -->
[![32个NeuronCore的布局：四路权重张量分片与八路视频序列分片](<https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/video-trainium3/parallelism-layout.svg>)](<https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/video-trainium3/parallelism-layout.svg>)

*四行对应张量并行的权重分片，八列对应视频 token 的时间分片，共 32 个 rank。每个核持有部分权重并处理部分序列；不是 32 个核各自生成完整视频。图示条件为十秒、2048×1024，实际耗时还区分模型已加载与冷启动。 图片来源：[Hugging Face / Video on Trainium3 engineering team](https://huggingface.co/blog/video-trainium3)。点击图片查看原尺寸。*
<!-- /radar-visual:trainium-parallel-layout -->

### StateBridge：同基座 Agent 之间，尝试传递对齐后的隐藏状态

<a id="radar-statebridge-latent-communication"></a>

- 主题：能力与证据
- 来源：Yanwen Peng et al. / arXiv
- 来源渠道：论文
- 证据性质：作者研究
- 原始日期：2026-08-13
- 链接：https://arxiv.org/abs/2608.13317
- 摘要：11 月 27 日的 The Batch 再次介绍这篇八月论文，重读价值在于它把“Agent 之间传什么”变成可检验的接口设计。StateBridge 面向使用同一预训练权重的同构 Agent，通过闭式正交变换和范数校准，把发送方末层隐藏状态对齐到接收方输入空间，再作为连续前缀接入。项目默认传递末尾 64 个 token 的状态；发送方仍要进行生成，因此“无需训练”不等于零 token 或零计算。论文给出多任务的作者实验，但需要读取内部状态及输入嵌入，不能直接套到任意闭源 API，也没有证明跨异构基座通用。它提供了一条研究潜在通信的路径，而不是已经取代文本消息的通用多 Agent 协议。
