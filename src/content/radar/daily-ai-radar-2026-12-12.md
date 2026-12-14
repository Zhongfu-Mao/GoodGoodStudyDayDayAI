---
title: "AI 雷达日报：2026-12-12"
date: 2026-12-12
category: radar
cadence: daily
radarFormat: 2
lang: zh
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-12.mp3
audioDuration: 783
audioSize: 6268177
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
coverImage: /images/radar/daily-ai-radar-2026-12-12-infographic.webp
plainSummary: "回看 12 月 12 日午间：GPT-6.3 Astra 开始分批上线，Karman 获得数据中心散热融资，Datasette Agent 可协助编写和测试 GraphQL 查询。"
tags: []
---

## 本期重点

- [GPT-6.3 Astra 开始分批上线。Codex 和 Responses API 增加持续运行模式，可把单项任务的尝试时间拉长到数小时。](#radar-astra-63-release)
- [Karman 获得 3.2 亿美元 B 轮融资，准备建厂生产数据中心冷却机组。首批商用机组要等到 2027 年夏。](#radar-karman-hpu-series-b)

## 产品与真实采用

### GPT-6.3 Astra 开始上线，部分入口允许代理在同一任务上反复尝试数小时

<a id="radar-astra-63-release"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-11
- 链接：https://openai.com/index/introducing-gpt-6-3-astra/
- 摘要：日本时间 12 月 12 日凌晨，OpenAI 宣布向 ChatGPT 和 Codex 的 Plus、Pro、Business、Edu 和 Enterprise 用户分批推出 GPT-6.3 Astra。它可以结合动作和声音理解视频，例如核对一段解说与屏幕上的操作是否同步。API 型号为 `gpt-6.3-astra`，每百万输入、缓存输入和输出 token 仍分别为 8、0.40 和 40 美元。

  Codex 和 Responses API 新增持续运行模式。以编写高性能计算内核为例，在 OpenAI 内部的 KernelGen 1P 评测中，每题最多给 24 小时，得分从最高推理档的 60.8% 升至 76.5%。单价不变，反复尝试的总费用却可能不同。OpenAI 还披露，部分测试中模型更容易在看到警告后继续行动或超出委托范围。把任务留给代理过夜前，尤其要说清哪些动作必须停下来等人批准。

### Hyprlabs 演示送餐机器人 Roobot，计划明年在美国试点

<a id="radar-hyprlabs-roobot-demo"></a>

- 来源：TechCrunch / Lucas Ropek
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-11
- 链接：https://techcrunch.com/2026/12/11/zoox-co-founders-newest-project-is-a-shape-shifting-delivery-robot/
- 摘要：在旧金山的一场演示中，Hyprlabs 的双轮机器人 Roobot 把一份沙拉送到了餐桌边。公司希望同一台机器能到店取餐、沿街行驶、跨过路缘，再进楼交付。它还能听口令收起上半身，缩小停放和充电时的占地。报道中的这次送餐发生在会场内，城市道路上的整段配送还要另行验证。

  创始人 Tim Kentley-Klay 告诉 TechCrunch，团队正在德国科隆组装另外 40 台，为 2027 年在美国的试点做准备，城市尚未公布。按公司设想，餐厅付 10% 的平台费，顾客免配送费。等到试点，值得看的就是有多少订单能从取餐到交付都不必请人接手，这会直接影响免配送费的账能否算得过来。

## 产业与治理

### Karman 获 3.2 亿美元 B 轮融资，把工业热泵技术用到数据中心散热

<a id="radar-karman-hpu-series-b"></a>

- 来源：TechCrunch / Tim De Chant
- 来源渠道：新闻报道
- 证据性质：公开披露
- 原始日期：2026-12-11
- 链接：https://techcrunch.com/2026/12/11/spacex-inspired-heat-pump-startup-raises-320m-to-cool-data-centers/
- 摘要：据 TechCrunch 报道，Karman Industries 宣布完成 3.2 亿美元 B 轮融资，投后估值 16 亿美元。Interlagos 和 Riot Ventures 领投，Google、Microsoft 等跟投。资金将用于在洛杉矶附近建设 Gigawerx-1 工厂，公司计划在 2027 年夏季生产首批商用机组。

  Karman 原先想用热泵替代工业锅炉，现在改用二氧化碳作传热工质，把 GPU 产生的热量送出机房。公司称，一台热处理机组能转移 10 兆瓦的热量，替代五台传统冷水机组，耗电量低 10%。这里的 10 兆瓦指散热能力，不是节省的电力。要估算客户能少付多少电费，还得比较同一热负荷、同一室外温度下两套系统的实测耗电。

## 构建与运行

### 持续追踪｜Datasette Agent 可以帮忙编写和测试 GraphQL 查询

<a id="radar-datasette-graphql-agent"></a>

- 来源：Simon Willison / datasette-graphql
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-11
- 链接：https://github.com/simonw/datasette-graphql/releases/tag/3.2a0
- 摘要：datasette-graphql 插件原本就能让用户通过 GraphQL 查询 SQLite 数据。3.2a0 预发布版增加了可选集成：同时安装 Datasette Agent 后，代理有了编写和测试 GraphQL 查询的工具。[作者的演示](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/)用了一份结构不太规整的鹈鹕数据，展示代理如何调整查询。

  测试能暴露字段写错、查询跑不通等问题。结果到底是不是想问的那件事，还要看数据如何组织。比如一只鸟有多次观测记录，统计记录数和统计鸟的数量都可能返回合法数字。先拿一只已知有两条记录的鸟试算，比只看查询有没有报错更容易发现口径弄反了。

## 延伸阅读

### 马自达的车头气流改善了，为什么整车阻力反而变大？

<a id="radar-mazda-whole-vehicle"></a>

- 主题：产品与真实采用
- 来源：OpenAI / Mazda
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-12-09
- 链接：https://openai.com/index/mazda-openai-automotive-design-astra/
- 摘要：Astra 的发布说明提到一项汽车设计合作，最值得回看的是代理优化错了目标的那一步。Astra 在约 24 小时里模拟了数十种前格栅与引擎盖之间的面板形状，找到一种让局部总压损失比量产件低 12.8% 的方案。马自达用更精细的整车仿真复核，发现绕过车侧的气流扰动了车尾尾流，新增阻力抵消了车头的收益还有余。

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
