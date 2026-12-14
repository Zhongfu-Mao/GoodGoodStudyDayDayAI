---
title: "AI 雷达日报：2026-12-13"
date: 2026-12-13
category: radar
cadence: daily
radarFormat: 2
lang: zh
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-13.mp3
audioDuration: 925
audioSize: 7398130
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
coverImage: /images/radar/daily-ai-radar-2026-12-13-infographic.webp
plainSummary: "两名前 AI 实验室安全人员转向立法倡议，主张限制模型参与下一轮研发的速度。Raschka 追溯大模型架构的技术来源，Datasette 新插件支持用 Bluesky 登录。"
tags: []
---

补刊范围：2026-12-12 12:00 至 2026-12-13 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [前 Anthropic 和 OpenAI 安全人员解释为何转向立法。争议落在一个具体节点：改过权重的模型，多久后可以参与下一代模型的研发？](#radar-encode-research-pacing)
- [两款模型采用相似设计，能否断定一方借鉴了另一方？Raschka 用两种连线，区分有据可查的引用和仅能观察到的相似。](#radar-raschka-architecture-lineage)

## 产业与治理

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
