---
title: "AI 雷达日报：2026-12-13"
date: 2026-12-13
category: radar
cadence: daily
radarFormat: 2
lang: zh
plainSummary: "美国版权局局长的任命程序改变。OpenAI 增补 12 篇数学手稿，独立核查覆盖其中部分形式化材料。两名前 AI 实验室安全人员倡议设立研发等待期。"
coverImage: /images/radar/daily-ai-radar-2026-12-13-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-13-d0fe1edb7b730ffc671e985042a19ef083462f13b3d9af10767aa0e8fa225ec1.mp3
audioDuration: 817
audioSize: 6535880
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
draft: false
tags: []
---

补刊范围：2026-12-12 12:00 至 2026-12-13 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [美国签署拨款法案，改变版权局局长的任命程序。它没有改判 AI 训练使用版权材料是否侵权。](#radar-us-copyright-register-hr1520)
- [前 Anthropic 和 OpenAI 安全人员解释为何转向立法。争议落在一个具体节点：改过权重的模型，多久后可以参与下一代模型的研发？](#radar-encode-research-pacing)
- [OpenAI 新增 12 篇数学手稿。MIT 数学家对其中两部分的形式化材料作独立检查，全部 2,008 个模块通过重跑；这不是逐篇论文验收。](#radar-openai-math-verification-scope)

## 产业与治理

### 美国拨款法案改变版权局局长任命程序，AI 训练版权争议并未定论

<a id="radar-us-copyright-register-hr1520"></a>

- 来源：The White House / U.S. Copyright Office / U.S. Congress
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-12
- 链接：https://www.whitehouse.gov/briefings-statements/2026/12/congressional-bill-h-r-1520-signed-into-law/
- 摘要：白宫确认特朗普于 12 月 12 日签署 H.R. 1520。[美国版权局的立法记录](https://www.copyright.gov/legislation/)指出，其中第 211 节将众议院通过的 H.R. 10204 条文纳入法律。[该条文](https://www.govinfo.gov/content/pkg/BILLS-119hr10204eh/xhtml/BILLS-119hr10204eh.html)把版权局局长的任命从国会图书馆馆长改为由总统提名并经参议院同意，也调整了版权局与国会图书馆的隶属关系。改变的是人事与管理架构，并没有直接裁定训练模型使用受版权保护的材料是否合法。涉及训练数据的具体争议仍要看适用法律、个案事实和法院裁决。

### 前 Anthropic 和 OpenAI 安全人员加入 Encode，倡议为模型参与研发设等待期

<a id="radar-encode-research-pacing"></a>

- 来源：TechCrunch / Rebecca Bellan
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-12
- 链接：https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/
- 摘要：在 TechCrunch 发表的采访中，曾分别在 Anthropic 和 OpenAI 从事安全工作的 Gavin Weinberg 和 Jasmine Wang 解释了为何加入非营利组织 Encode，为立法提供技术建议。两人担心，各家都想抢先用 AI 加快下一代模型的开发，即使一家愿意放慢速度，也难以约束竞争对手。

  Encode 参与推动的加州 SB 27 法案提出，从前沿模型最后一次调整权重起，要等一段时间才能用它推进前沿 AI 研发。报道时，等待期有多长还没定。这和推迟向公众发布模型是两件事：即使一个模型只在实验室内部使用，也可能加快下一轮研发。OpenAI 回应称，管理层曾两次暂停前沿模型训练，也曾因安全标准未达标而推迟发布 GPT-6.1 Astra。这些公司内部决定与法案拟设的强制等待期不同。

## 能力与证据

### OpenAI 增补 12 篇数学手稿，怎样看哪些主张已有形式化材料？

<a id="radar-openai-math-verification-scope"></a>

- 来源：OpenAI / math
- 来源渠道：GitHub
- 证据性质：作者研究
- 原始日期：2026-12-12
- 链接：https://github.com/openai/math/pull/8
- 摘要：OpenAI 在数学仓库合并第 8 号变更，增加三组、共 12 篇由未具名内部模型产生的手稿。议题包括 abc 猜想、尚纽尔猜想，以及针对戴德金 ζ 函数的扩展黎曼猜想。论文文件标的是 12 月 11 日，12 月 12 日合并的公开版本则把原稿、辅助材料和核查范围放在了一起。

  新三组中，团队选取部分数学命题，增加 27 项供 Lean Comparator 比对的任务。一个任务对应一个特定陈述，不对应一整篇论文。以[第 384 组的范围说明](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/docs/384.md)为例，可以先核对形式化陈述对数域和零点作了哪些限定。提交者注明，整理这次变更时没有运行 Lean 和 Comparator。不能把文件数量当成已通过核验或同行评议的成果数。

  同日 [MIT 数学家 Andrew Sutherland 的独立记录](https://math.mit.edu/~drew/erh/index.html)补上了一部分核查结果：他针对同一提交重新编译并检查形式化材料，共有 2,008 个模块通过复查，其中 1,081 个属于扩展黎曼猜想相关部分，927 个属于 abc 猜想相关部分。他核对的是挑战文件提出的陈述和提交的形式化证明；论文里的命题是否与这些形式陈述完全对应，以及其余手稿是否成立，仍需分别核对。

### Raschka 追溯大模型架构：哪些有论文引用，哪些只是设计相似？

<a id="radar-raschka-architecture-lineage"></a>

- 来源：Sebastian Raschka / Ahead of AI
- 来源渠道：Newsletter、博客
- 证据性质：作者研究
- 原始日期：2026-12-12
- 链接：https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on
- 摘要：Sebastian Raschka 按组件梳理了中美研究团队如何借鉴彼此的设计。一个例子是旋转位置编码（RoPE）：它根据词元的位置旋转查询和键向量，让注意力分数反映两个词元的相对距离。最初的 LLaMA 论文明确引用了提出这项设计的 RoFormer。反过来，小米的 MiMo-V2-Flash 在介绍滑动窗口注意力时也引用了美国研究团队的 Longformer。

  有些联系就没这么确定。Primer 和 Kimi Linear 都对查询、键和值做短卷积，但 Kimi Linear 作者在这里引用的是 Gated DeltaNet。仅凭两种实现相似，还不能断定技术直接从 Primer 传到 Kimi Linear。这张时间线只追踪公开的架构设计，不涵盖许多实验室未披露的训练方法。

<!-- radar-visual:raschka-architecture-lineage -->
[![中美模型架构时间线，左列是美国团队，右列是中国团队，实线箭头与虚线表示不同依据](<https://substack-post-media.s3.amazonaws.com/public/images/a8592ecc-e30b-4597-b341-5c0dca72be6e_4000x3520.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/a8592ecc-e30b-4597-b341-5c0dca72be6e_4000x3520.png>)

*沿上方红色 RoPE 实线从右侧的 RoFormer 读到左侧的 LLaMA，可以找到明确引用。Primer 与 Kimi Linear 之间的虚线只表示设计相似。 图片来源：[Sebastian Raschka, Ahead of AI, Figure 1](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on)。点击图片查看原尺寸。*
<!-- /radar-visual:raschka-architecture-lineage -->

## 构建与运行

### LangChain 给内部助手分派模型：先问用户是否已经知道要怎么做

<a id="radar-langchain-robin-routing"></a>

- 来源：LangChain / Sydney Runkle, Daniel Shea, Harrison Chase
- 来源渠道：博客
- 证据性质：作者实测
- 原始日期：2026-12-12
- 链接：https://www.langchain.com/blog/second-frontier-of-intelligence
- 摘要：「按天列出上周的注册人数」和「查清上周注册人数为什么下降」都涉及同一份数据，后者要先寻找原因。LangChain 团队回看内部助手 Robin 的 658 段真人发起的会话，发现按修故障或做功能分类看不出明显差距；改按问题的开放程度分组后，Claude Opus 5.5 在需要探索的任务上较少被用户纠正。

  团队随后让 Jev 只看每段会话的第一条消息，约七成会话交给中等推理档的 GPT-6.1 Sol，三成交给高推理档的 Opus。相比全用 Opus，线上每段会话平均费用从 1.94 美元降到 1.13 美元，含分派成本，降幅约 42%。完成任务、用户纠正和代码合并几项指标没有明显退步，但测试还没衡量合入的代码质量。

<!-- radar-visual:langchain-robin-routing-source -->
[![Jev 依据第一条消息判断是否需要探索未知答案，以及任务是否超出已知解法，分别分流到 Opus 或 Sol](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627afb_6b1d90926c97b3c603870140_fig5-router.png>)](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627afb_6b1d90926c97b3c603870140_fig5-router.png>)

*两个问题都答「是」，请求才交给 Opus。只要其中一个答「否」，就交给 Sol。整段会话只在开头判断一次。 图片来源：[LangChain / Robin](https://www.langchain.com/blog/second-frontier-of-intelligence)。点击图片查看原尺寸。*
<!-- /radar-visual:langchain-robin-routing-source -->

### 持续追踪｜Datasette 新插件支持用 Bluesky 登录，数据权限仍需另设

<a id="radar-datasette-atproto-identity"></a>

- 来源：Datasette / Simon Willison
- 来源渠道：GitHub、博客
- 证据性质：项目说明
- 原始日期：2026-12-12
- 链接：https://github.com/datasette/datasette-auth-atproto/releases/tag/0.1
- 摘要：Datasette 新增身份验证插件 `datasette-auth-atproto` 0.1。用户输入 Bluesky 或其他 AT Protocol 账号的用户名或标识符，再到自己的账号服务批准登录。站点管理员不必先到第三方控制台登记 OAuth 应用；在生产环境中，授权服务器仍要能通过标准 HTTPS 端口读取站点的客户端元数据。

  如果要让团队成员登录同一个数据分析站点，先要分清「来的是谁」和「他能看哪些表」。按[该版本的说明](https://github.com/datasette/datasette-auth-atproto/tree/0.1)，插件核实身份后就丢弃访问令牌。管理员写访问规则时，应使用稳定的账号标识符 DID，而非可能改名的用户名。安装插件本身不会把原先公开的数据变成私有数据。

## 延伸阅读

### 代理排查网页故障，先接浏览器还是先接数据库？

<a id="radar-bytebytego-mcp-boundaries"></a>

- 主题：构建与运行
- 来源：ByteByteGo
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-12-12
- 链接：https://blog.bytebytego.com/p/ep236-9-popular-mcp-servers-every
- 摘要：ByteByteGo 按任务把九种 MCP 服务器分成四组：浏览器与网页、代码与文件、文档与设计、生产环境与数据。拿「点了保存却没反应」来说，先让代理用 Playwright 重现点击，再用 Chrome DevTools 看有没有发出请求。如果请求根本没有离开浏览器，就有理由先查前端代码，而不必一开始就开放生产数据库。

  这是用分类图推演的一条排查路径。原图列出各工具能做什么，没有比较成功率，也没有替团队决定哪些读写权限应该开放。

<!-- radar-visual:bytebytego-mcp-boundaries -->
[![九种 MCP 服务器按任务分成四组，左上并列展示 Playwright 和 Chrome DevTools](<https://substack-post-media.s3.amazonaws.com/public/images/c16da429-0988-47ba-81ba-b0391d845c4b_1695x2048.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/c16da429-0988-47ba-81ba-b0391d845c4b_1695x2048.png>)

*左上两张卡片把操作和观察分开：Playwright 可以重现用户动作，Chrome DevTools 则帮助查明浏览器发出了什么请求。 图片来源：[ByteByteGo, EP236](https://blog.bytebytego.com/p/ep236-9-popular-mcp-servers-every)。点击图片查看原尺寸。*
<!-- /radar-visual:bytebytego-mcp-boundaries -->

### 同一段 AI 视频，做出一版和做到能交付各要花多少钱？

<a id="radar-lukefan-cost-of-retakes"></a>

- 主题：产品与真实采用
- 来源：老范讲故事
- 来源渠道：博客
- 证据性质：观点推演
- 原始日期：2026-12-13
- 链接：https://lukefan.com/2026/12/13/paid-ai-accounts-compute-gap-ai-anxiety/
- 摘要：老范用一段学生作业说明，生成视频按秒明码标价，做完一个镜头却未必有固定成本。人物起身走到窗边时，衣服换了颜色。学生看出了问题，但还要为后面的镜头预留积分，最后索性删去起身的动作，直接切到窗外。

  比较订阅方案时，可以把每个合格镜头用掉的总积分、重试次数和人工修改时间记在一起。只看最后交出的片子，就看不到那些失败的尝试和因预算不足而放弃的镜头。这个例子来自作者转述，不能用来估计学生的平均开销，也无法证明更贵的账号能提高学习效果。

### 车里没有司机，谁来提醒乘客别坐错车、别落下手机？

<a id="radar-rivian-d2-design"></a>

- 主题：产品与真实采用
- 来源：TechCrunch / Tim De Chant
- 来源渠道：新闻报道
- 证据性质：观点推演
- 原始日期：2026-12-12
- 链接：https://techcrunch.com/2026/12/12/can-rivians-adventurous-spirit-survive-the-robotaxi-era/
- 摘要：Rivian 在[12 月 9 日的展示](https://rivian.com/stories/rivian-autonomy-and-ai-day-2026)中介绍了为 Uber 设计的无人网约车 D2。TechCrunch 的 Tim De Chant 在 12 日换了个角度：一辆平常由许多陌生人轮流乘坐的车，还该不该保留私家车的设计？例如同一地点同时来了几辆相似的车，D2 让前后灯带变色，在后侧车窗亮出乘客姓名首字母，方便认车。

  打车的人不会长期把东西存在车里，手套箱和座椅后的置物袋反而变成遗忘物品的死角。设计团队去掉这些空间，打算由车内摄像头发现遗留物，再通过 Uber 应用提醒乘客。D2 计划在 2028 年仅通过 Uber 提供服务。实际能少多少误乘和失物，还要等运营数据。

<!-- radar-visual:rivian-d2-design-source -->
[![Rivian 首席执行官指着 D2 后侧车窗上亮起的姓名首字母 RJ](<https://techcrunch.com/wp-content/uploads/2026/12/rivian-d2-rider-initials.jpg?w=680>)](<https://techcrunch.com/wp-content/uploads/2026/12/rivian-d2-rider-initials.jpg?w=680>)

*几辆车同时抵达时，乘客先看灯带颜色，再到后侧车窗核对姓名首字母。这里演示的是上车前的认车环节。 图片来源：[Rivian / TechCrunch](https://techcrunch.com/2026/12/12/can-rivians-adventurous-spirit-survive-the-robotaxi-era/)。点击图片查看原尺寸。*
<!-- /radar-visual:rivian-d2-design-source -->
