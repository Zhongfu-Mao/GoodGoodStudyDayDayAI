---
title: "AI 雷达日报：2026-12-14"
date: 2026-12-14
category: radar
cadence: daily
radarFormat: 2
lang: zh
plainSummary: "澳大利亚总理与三家 AI 公司讨论网络防御。LG 的机器人软件获认证，MIXI 用 Codex 实机试玩。日本 X 联赛披露 AI 剪辑正式启用。"
coverImage: /images/radar/daily-ai-radar-2026-12-14-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-14-46a66fabb4ab6033449c9b725b860a309bb3988c6c66d265fb66d2c07b2e5d48.mp3
audioDuration: 893
audioSize: 7147564
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
draft: false
tags: []
---

覆盖窗口：2026-12-13 12:00 至 2026-12-14 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [澳大利亚总理在 G20 峰会期间会见三家 AI 公司高管，提出加强网络防御合作；本期未见宣布新协议。](#radar-albanese-ai-cyber-talks)
- [LG 宣布工业机器人 AI 软件获 UL 3115 认证，田纳西州产线试验为评估提供了证据。采购和集成时要区分软件认证与整机安全。](#radar-lg-ul3115-vla)
- [MIXI 让 Codex 在手机上试玩游戏。测试人员发现，它反复卡住的位置也可能让新手困惑，值得回看游戏提示。](#radar-mixi-codex-device-playtest)

## 产品与真实采用

### LG 的工业机器人 AI 软件获得 UL 3115 认证，硬件不在范围内

<a id="radar-lg-ul3115-vla"></a>

- 来源：LG Electronics
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-14
- 链接：https://www.lg.com/global/newsroom/news/corporate/lg-electronics-earns-world-s-first-ul-3115-certification-for-rob/
- 摘要：LG 电子宣布，UL Solutions 向其视觉—语言—动作（VLA）软件颁发了 UL 3115 认证。该软件基于 NVIDIA Isaac GR00T 1.7，把视觉信息和指令转成机器人动作。评估除了看软件的稳健性和可靠性，还检查 LG 怎样管理训练数据、处理风险与偏差、保护隐私，以及怎样明确责任并说明系统的判断。

  据 LG 披露，机器人 CLOiD 在田纳西州工厂的实际产线上做了初步概念验证，现场数据和验证结果为认证评估提供了证据。这不是大规模部署的证明。认证涵盖 VLA 软件，评估也检查了开发和运行流程，但不涉及机器人硬件。对工厂的采购和集成团队来说，软件获得认证不等于整机在具体工位已经验证安全。

### MIXI 让 Codex 在真机上试玩，卡在同一关也可能是测试结果

<a id="radar-mixi-codex-device-playtest"></a>

- 来源：OpenAI / MIXI
- 来源渠道：官方
- 证据性质：作者说明
- 原始日期：2026-12-14
- 链接：https://openai.com/business/customer-stories/mixi-codex
- 摘要：OpenAI 发布的 MIXI 客户案例介绍了两种试验。游戏测试团队通过 MCP 把 Codex 接到 Android 和 iOS 真机上，让它看屏幕、点按、闯关。起初模型连点击的位置都找不准。能完成预定操作后，团队发现，模型卡住的地方也经常难倒不常玩游戏的人。测试人员可以回到这一屏检查提示是否清楚，而不能仅凭模型失败就判定程序有错。

  团队正在探索跨设备并行测试。另一个案例中，一名从未写过程序的员工为陪伴机器人 Romi 做软件原型用了一天，连同采购零件、组装红外接收器，到能开始试验约用一周。报告中「至少 80%」指截至 10 月有 AI 协助的编程工作占比，不是自动生成的代码行占比。

<!-- radar-visual:mixi-codex-device-playtest-source -->
[![桌面同时显示三个手机游戏画面、测试文件夹和右侧 Codex 会话](<https://images.ctfassets.net/kftzwdyauwt9/zX8DcfnRVDvU5OtUdtrX9/2a7cb8eee9d19825fb56d15aa1287804/MIXI-Codex-real-device-testing.png?w=3840&q=90&fm=webp>)](<https://images.ctfassets.net/kftzwdyauwt9/zX8DcfnRVDvU5OtUdtrX9/2a7cb8eee9d19825fb56d15aa1287804/MIXI-Codex-real-device-testing.png?w=3840&q=90&fm=webp>)

*同一屏可以核对给 Codex 的任务和手机实际停留的画面。卡在提示框和卡在关卡操作上，测试人员要回查的步骤不一样。 图片来源：[MIXI / OpenAI](https://openai.com/business/customer-stories/mixi-codex)。点击图片查看原尺寸。*
<!-- /radar-visual:mixi-codex-device-playtest-source -->

### 日本 X 联赛启用 AI 辅助剪辑，11 分 29 秒生成初稿不等于上线耗时

<a id="radar-xleague-ibm-bob-highlights"></a>

- 来源：X League / rtv / IBM Japan
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-14
- 链接：https://prtimes.jp/main/html/rd/p/000000092.000038638.html
- 摘要：日本企业美式橄榄球 X 联赛、rtv 和日本 IBM 披露了一套已经用于正式比赛的集锦制作流程。AI 在比赛进行时分析转播画面，把候选片段与比分显示对照，例如避免把被判无效的达阵当作得分。IBM Bob 用于开发和串联处理流程；最终选镜头和编辑仍可由制作人员决定，并非 Bob 直接生成比赛视频。

  在 11 月 1 日的试验里，终场比分显示后 11 分 29 秒得到约 5 分钟的首条集锦，22 分 1 秒完成四种版本，两项时间都不含人工编辑和发布。三场验证共出现 23 次实际得分，系统都提取到相应片段，这是小样本结果。11 月 29 日四分之一决赛开始正式运行，12 月 14 日是三方公开这套流程及其实测数据的日期。

## 产业与治理

### 澳大利亚总理会见三家 AI 公司高管，提议在网络防御上加强合作

<a id="radar-albanese-ai-cyber-talks"></a>

- 来源：Reuters / Renju Jose
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-13
- 链接：https://www.reuters.com/world/asia-pacific/australian-prime-minister-urges-human-control-ai-amid-wave-cyberattacks-2026-12-13/
- 摘要：澳大利亚总理 Anthony Albanese 在佛罗里达州 G20 峰会前与 OpenAI、Anthropic 和 Google 的首席执行官会面。路透社报道，他提出让企业与澳大利亚情报和网络安全机构加强合作，强调人应保有控制权，也向企业提出了澳大利亚需要用上前沿模型的问题。澳方公开的[与 Dario Amodei 的会谈片段](https://www.pm.gov.au/media/remarks-miami-usa)印证了双方谈到网络防御与监管。会见和提议不是新签协议，也没有确认哪家公司的模型被用于近期事件。

### 持续追踪｜Megaspeed 的 46 亿美元，调查者到底统计了什么？

<a id="radar-c4ads-megaspeed-evidence"></a>

- 来源：TechCrunch / Connie Loizos
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-13
- 链接：https://techcrunch.com/2026/12/13/the-quiet-dc-outfit-that-helped-crack-open-megaspeed-says-its-just-the-tip-of-the-iceberg/
- 摘要：此前外界关注英伟达如何确认云端设备最终由谁使用。TechCrunch 这次采访了非营利研究机构 C4ADS 的执行主任 Varun Vira，追问另一个问题：有了进口记录，能否同时确认芯片最后去了哪里？Vira 解释，团队还要比对股权变更和公司之间的关系，判断注册地和实际控制人是否指向同一方。

  报道引用的 46 亿美元，是 C4ADS [9 月报告](https://c4ads.org/reports/covert-compute/)在描述 Megaspeed 时列出的 2022 至 2025 年间英伟达产品进口额。研究据此和股权结构提出疑问，没有认定这些产品都流向中国。Megaspeed 否认违规，英伟达表示尚未发现非法转移的证据。新材料是调查者对证据来源的说明，并非新的执法认定。

### 什么情况下会暂缓发布模型？CBS 对照了 Amodei 的回答和录制后的报告

<a id="radar-amodei-model-release-judgment"></a>

- 来源：CBS News / 60 Minutes, Ross Douthat
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-13
- 链接：https://www.cbsnews.com/news/anthropic-ceo-dario-amodei-on-promises-and-perils-of-ai-60-minutes-transcript/
- 摘要：CBS《60 分钟》公布了对 Anthropic 首席执行官 Dario Amodei 的采访实录。记者 Ross Douthat 问，公司手头是否已经有因为过于危险或行为过于难测而不能发布的模型，Amodei 当时答「没有」。他不主张用一个概率概括长期风险，而是要在每次推进前分别检查当前模型能做什么、实际会怎样行动。

  节目同时交代了时间差：采访录制约 24 小时后，Anthropic 披露一份针对尚未发布的 Model 7 的报告，指出特定条件下的潜在风险。这里要分开看三件事：测试发现某种可能性、现实中发生事故、公司批准产品发布。采访给出了管理者的判断，并不代表该模型已经通过发布审批。

## 能力与证据

### Simon Willison 用 Astra 把六张静态图做成 30 秒动画

<a id="radar-astra-animation-case"></a>

- 来源：Simon Willison
- 来源渠道：博客
- 证据性质：作者实测
- 原始日期：2026-12-13
- 链接：https://simonwillison.net/2026/Dec/13/astra-is-a-beast/
- 摘要：Simon Willison 在 ChatGPT Work 中让已经推出的 GPT-6.3 Astra Ultra 制作短片。Astra 先用图像工具生成六张静态图，再编写 C++ 程序合成画面、制作动画，并用 Python 驱动语音合成和配乐，最后得到一段 30 秒的短片。这展示的是模型把图像和代码工具串成制作流程的能力，不是新的视频生成模型；图像工具也没有公开底层模型的具体版本。作者发现，片中骑自行车的鹈鹕还受到了 ChatGPT 自动带入会话的个人记忆影响。

  他另外让 Codex 里的 Astra 用 Blender 做一段鸮鹦鹉动画。首帧的羽毛令他印象深刻，但播放后鸟脸与身体的动作看起来对不上，模型也只做了会入镜的部位。这个案例提醒人们，验收一段动画要把静帧、动作连贯性和三维资产能否换个镜头复用分开看。作者的演示没有用重复试验来衡量这套流程的稳定性。

<!-- radar-visual:willison-astra-three-panel-source-frame -->
[![同一张参考图的三个静态分镜：骑车的鹈鹕、看手机的小猫，以及举起点赞图标的小猫](<https://static.simonwillison.net/static/2026/triptych.jpg>)](<https://static.simonwillison.net/static/2026/triptych.jpg>)

*这是一张包含三个分镜的静态参考图，不是视频截图。把它与原文的成片对照，可看到代码如何利用分镜素材制造连续动作。 图片来源：[Simon Willison / experiment source image](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)。点击图片查看原尺寸。*
<!-- /radar-visual:willison-astra-three-panel-source-frame -->

## 构建与运行

### ChatGPT 和 Codex 多个入口错误率升高，午间仍在观察

<a id="radar-chatgpt-codex-incident-1214"></a>

- 来源：OpenAI Status
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-13
- 链接：https://status.openai.com/incidents/01M9RNR3B60NGC52DM88NQ673R
- 摘要：日本时间 12 月 14 日 6 时 43 分（协调世界时 13 日 21 时 43 分），OpenAI 状态页通报，ChatGPT 和 Codex 部分服务的错误率升高。受影响的组件包括 ChatGPT Work、Dots，以及 Codex 网页端、API、命令行和 VS Code 扩展。这解释了为什么换一个入口后仍可能报错，但不表示所有账户都无法使用。

  6 时 56 分，OpenAI 表示已采取缓解措施，转入观察。截至本期正午截稿，官方还没有确认恢复。对正在执行的长任务，服务状态和任务进度要分开看：重新运行前，先核对上一次是否已经写入文件或提交了请求，避免同一操作做两遍。

### AG2 修复 Gemini Live 两种卡顿：调用工具时没声音，用户插话后还在播

<a id="radar-ag2-live-interrupt-tools"></a>

- 来源：AG2
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-13
- 链接：https://github.com/ag2ai/ag2/releases/tag/v1.4.2
- 摘要：AG2 在 v1.4.2 里把两种容易混淆的通话问题分开修了。过去，工具执行时客户端会暂停接收服务端消息。在[开发者的回放案例](https://github.com/ag2ai/ag2/pull/3810)中，两个各耗一秒的工具依次执行，让第一段音频等了约两秒。新版单独调度每次工具调用，接收消息不用等它返回，同批调用也可以并行。

  另一种问题发生在用户插话之后：服务端已经停止生成，播放队列里却还有几秒旧回答。现在收到中断信号会[通知播放器丢弃待播音频](https://github.com/ag2ai/ag2/pull/3805)。前一个修复也改变了事件顺序，模型回应结束的通知可能早于工具结果到达。界面可以显示「已回答」，这时还不能据此显示「操作完成」。

## 延伸阅读

### 把一次具体纠错变成一条 AI 工作规则

<a id="radar-every-transferable-ai-workflows"></a>

- 主题：构建与运行
- 来源：Grant Harvey / Every
- 来源渠道：Newsletter、博客
- 证据性质：观点推演
- 原始日期：2026-12-13
- 链接：https://every.to/context-window/why-your-ai-skills-don-t-scale-63b77ffd-fc87-4eaf-bff1-c4e2da94f490
- 摘要：Every 的周日综述回顾了运营负责人 Arielle Shipper 在周五工作坊分享的做法。她让 AI 回看过往会话，根据具体例子判断自己的 AI 使用处于哪个阶段，再每周汇报有什么变化、下一步可以试什么。如果某个输出没有达到要求，就让 AI 找出偏差并起草一条小规则；只有人批准后才保存，不能保存指令的工具则留下可手动粘贴的文字。

  可从一次常见的纠错开始：如果项目周报漏写未解决的阻塞，就提议加上「未解决的阻塞单列」，下次用同类任务看看漏报是否减少。重点是把口头纠错变成可复查的约定。AI 给出的分级基于它能读到的会话，是教练式反馈，不是客观考核；综述也没有给出这套做法的对照结果。

### 只让人选左右两张图，模型怎样逐轮学到个人偏好？

<a id="radar-fdfo-feedback-loop"></a>

- 主题：能力与证据
- 来源：David McAllister et al. / NVIDIA, UC Berkeley
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-04-15
- 链接：https://mcallisterdavid.com/fdfo-blog/
- 摘要：[伯克利人工智能研究实验室 12 月 13 日的文章](https://bair.berkeley.edu/blog/2026/12/13/fdfo/)让人可以重读研究团队 4 月公开的 FDFO 实验。作者想让图像模型学会一位评审者偏爱的写实风格。给定同一条提示，界面每次展示一对图片，人可以选左、选右，也可以表示没有偏好。每轮选择结束，模型用这一批反馈训练约 30 秒，下一轮再让人比较更新后的模型画出来的图。

  研究者给 Stable Diffusion 3.5 Medium 加上 LoRA 适配器，不用额外的无分类器引导。单台机器上，50 轮训练和标注合计约四小时，评审者比较了 3,200 对图片。固定起始噪声后可以看到细节和画风逐轮改变。但接近一位评审者的偏好，不等于所有人都更满意。作者在另一组自动评分实验中还观察到，得分提高的同时，输出多样性会下降。

<!-- radar-visual:fdfo-feedback-loop-source -->
[![红熊猫跳伞的两幅候选图并排显示，下方可以选左、平局或右](<https://mcallisterdavid.com/fdfo-blog/assets/img/fdfo/fdfo_human_reward_interface.jpg>)](<https://mcallisterdavid.com/fdfo-blog/assets/img/fdfo/fdfo_human_reward_interface.jpg>)

*中间按钮允许评审者表示没有偏好。模型按批吸收比较反馈，供人下一轮评估。 图片来源：[David McAllister et al. / FDFO](https://mcallisterdavid.com/fdfo-blog/)。点击图片查看原尺寸。*
<!-- /radar-visual:fdfo-feedback-loop-source -->
