---
title: "AI 雷达日报：2026-12-08"
date: 2026-12-08
category: radar
cadence: daily
radarFormat: 2
lang: zh
plainSummary: "Meta 向欧盟成年人开放 Muse。加州议员提议对前沿 AI 设置部署前评估和研发算力监督。CBS 追查 NVIDIA 收购 Mellanox 时的承诺和高速网络在中国的用途。"
tags: []
coverImage: /images/radar/daily-ai-radar-2026-12-08-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-08-f60dca95f0c888f638ff70891390fa89fd4c653de38b26ec2dce78e056af1c64.mp3
audioDuration: 847
audioSize: 6776416
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
draft: false
---

覆盖窗口：2026-12-07 12:00 至 2026-12-08 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [Meta 向欧盟成年人开放 Muse：可以把订行程之类的任务交给它，发邮件和付款仍由用户点头。](#radar-meta-muse-eu)
- [CBS 追查 NVIDIA 当年收购 Mellanox 时作出的承诺：评估出口管制的实际影响，不只要看芯片，也要看连接芯片的网络。](#radar-nvidia-mellanox-cbs)
- [加州议员提出两项 AI 安全法案，一项要求部署前评估风险，另一项要求大型前沿模型开发商公开算力分配。两案尚未生效。](#radar-california-frontier-ab1-sb27)

## 产品与真实采用

### Meta 把个人代理 Muse 开放给欧盟成年用户

<a id="radar-meta-muse-eu"></a>

- 来源：Meta Newsroom
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-07
- 链接：https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/
- 摘要：Meta 宣布，欧盟年满 18 岁的用户已可在 iOS、Android 和网页上使用 Muse，也可以通过 WhatsApp 和它对话。Muse 能利用用户授权连接的服务准备行程或整理购物清单，关闭应用后也能继续处理任务。Meta 称，发邮件、付款等重要操作会先请用户批准；上线时有全球通用的连接服务，也有因市场而异的本地合作方。大部分日常功能可免费使用，另有订阅方案；支持 Meta AI 眼镜仍是未来几个月的计划。

### Cohere 开放两档语音转写权重，加入词级时间戳

<a id="radar-cohere-transcribe-2"></a>

- 来源：Cohere
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-07
- 链接：https://cohere.com/blog/transcribe-2
- 摘要：Cohere 以 Apache 2.0 开放 Transcribe 2（20 亿参数）和 Transcribe 2 Nano（4.5 亿参数）的权重。两款都覆盖中文普通话、日语等 14 种语言，可自动识别语种，为每个词标注时间，并在保留语气词和重复内容的逐字转写与省略这类内容的清理模式之间切换。词级时间戳让读者能从字幕或文字稿跳回原音。模型不原生支持流式转写；[Simon Willison 的近实时演示](https://simonwillison.net/2026/Dec/7/transcribe-2/)是在说话停顿时反复转写逐渐变长的音频片段，因此刚出现的文字还可能被改写。

<!-- radar-visual:cohere-transcribe-long-form-throughput -->
[![使用单张 H100 处理长音频的吞吐量对比图，Transcribe 2 Nano 为 8,120 RTFx，Transcribe 2 为 4,310 RTFx。](<https://cdn.sanity.io/images/rjtqmwfu/web3-prod/11638e830e0c08093addca625307621b5ea93229-3140x1444.png?auto=format&fit=max&q=80&w=800>)](<https://cdn.sanity.io/images/rjtqmwfu/web3-prod/11638e830e0c08093addca625307621b5ea93229-3140x1444.png?auto=format&fit=max&q=80&w=800>)

*横条越长，表示每秒能处理的音频总时长越长，不代表单句字幕出现得更快。Cohere 在单张 H100 上测试长音频，自家模型用官方 vLLM 镜像，其余模型用上游 vLLM 0.33。 图片来源：[Cohere / Transcribe 2, Fig. 12](https://cohere.com/blog/transcribe-2)。点击图片查看原尺寸。*
<!-- /radar-visual:cohere-transcribe-long-form-throughput -->

### Instinct 接入 DoorDash，代下单前核对三件事

<a id="radar-instinct-doordash"></a>

- 来源：Instinct / Noah Shinn
- 来源渠道：X
- 证据性质：官方宣称
- 原始日期：2026-12-07
- 链接：https://x.com/noahrshinn/status/2130037682730590613
- 摘要：Instinct 首席执行官 Noah Shinn 宣布，DoorDash 下单功能当天已向所有 Instinct 用户开放。连接 DoorDash 账户后，用户可以发消息，让代理从餐厅、超市或零售店备好购物车，例如把一张购物清单截图转成待购商品。按 Shinn 的说明，代理发出订单前会请用户确认订单内容、总价和送达地址。开放对象是 Instinct 用户，公告没有给出 DoorDash 的地区覆盖清单。

### Suno 计划让创作者用只读链接向发行方展示人工创作投入

<a id="radar-suno-liner-notes"></a>

- 来源：Suno / Mikey Shulman
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-07
- 链接：https://suno.com/blog/promoting-human-artistry-and-a-healthy-music-ecosystem
- 摘要：一首歌用了生成工具，发行方还能看到人做了哪些工作吗？Suno 首席执行官 Mikey Shulman 预告，未来几周将推出 Liner Notes。创作者可自行决定是否生成私密的只读链接，向发行商、合作伙伴或平台展示创作中的人工投入。达到最低可核验门槛的歌曲，还可由创作者选择加上人工创作标记。Suno 没有在公告中给出门槛的具体数值。这套工具提供的是向平台解释创作过程的材料，不能替平台决定能否分成，也不能判定版权归属。

## 产业与治理

### 加州议员提出两道 AI 安全关口：部署前评估，研发算力接受监督

<a id="radar-california-frontier-ab1-sb27"></a>

- 来源：California Department of Justice
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-07
- 链接：https://oag.ca.gov/news/press-releases/attorney-general-bonta-sponsors-ai-bills-urgently-needed-respond-evolving-risks
- 摘要：加州司法部长支持的一组法案里，两项提案瞄准了不同环节。[AB 1](https://bauer-kahan.asmdc.org/press-releases/20261207-assemblymember-bauer-kahan-introduces-ab-1-ai-safety-standards-uniform) 要求开发商在部署前评估和处理严重风险，上线后持续监测，并要求大型前沿模型开发商引入独立评估人员。[SB 27](https://sd13.senate.ca.gov/news/press-release/december-7-2026/senator-becker-introduces-first-its-kind-legislation-to-ensure) 则要求这类开发商按月公开研发、服务客户和降低风险各用了多少算力，接受独立核验。如果能力增长快到危及风险控制，州应急部门还可按法定条件限制部分研发算力。两案都处在提案阶段，加州并未据此叫停训练。

### 持续追踪｜CBS 调查 NVIDIA 收购 Mellanox 的承诺与高速网络去向

<a id="radar-nvidia-mellanox-cbs"></a>

- 来源：CBS News
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-07
- 链接：https://www.cbsnews.com/news/nvidia-secret-agreement-china-jensen-huang/
- 摘要：CBS 查阅中国企业与政府文件，并引述 NVIDIA 法务主管 Tim Teter 接受美国国会问询的材料（[众议院公开的 12 月 2 日宣誓访谈记录](https://foreignaffairs.house.gov/news/press-releases/chairmen-mast-and-moolenaar-release-complete-transcript-of-tim-teter-transcribed-interview)），报道 NVIDIA 为取得 2020 年收购 Mellanox 的批准，曾承诺不把相关关键技术迁往美国。报道把这个并购条件与过去中国企业的集群实例放在一起：一些集群用 Mellanox 高速网络把 H800 加速卡连起来，说明网络互联和芯片型号都关系到集群的实际能力。公开文件未能确定这些芯片是在美国限制生效前还是生效后售入中国；NVIDIA 表示一直遵守出口规定。新增的是对历史承诺和设备用途的调查，并没有新的违规裁定。

### DoorDash 泄露新增规模披露：约 2.74 亿个邮箱地址

<a id="radar-doordash-breach-disclosure"></a>

- 来源：Have I Been Pwned
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-07
- 链接：https://haveibeenpwned.com/Breach/DoorDash2026
- 摘要：泄露查询服务 Have I Been Pwned 在 12 月 7 日收录这起事件，记录了 273,905,108 个不同的电子邮箱地址。这是地址数，不是人数，也不表示每条记录都有实体地址。该服务把事件日期列为 10 月 22 日；[DoorDash 的公告](https://help.doordash.com/en-us/consumers/article/november-2026-security-incident)称公司 11 月发现未经授权的访问，调查显示攻击者用了自动化 AI 工具。DoorDash 称，受影响的主要是联系资料，密码、完整银行账户资料和支付卡资料未被访问。即使一条配送短信能说出你的姓名或地址，也不宜把它当成真的；有疑问时可从应用内查询。

### Tesla 与 SpaceX 结束业务合并谈判，估值等条件未谈拢

<a id="radar-tesla-spacex-talks"></a>

- 来源：Tesla / SEC EDGAR
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-07
- 链接：https://www.sec.gov/Archives/edgar/data/1318605/000162828026077532/tsla-20261207.htm
- 摘要：Tesla 在提交美国证交会的 8-K 文件中披露，双方特别委员会未能就潜在业务合并的条件达成一致，分歧包括估值，因此两家公司终止了合并谈判。Tesla 同时解散自己的特别委员会，并结束对该委员会顾问的委聘。文件说的是尚未谈成的合并，不是撤销已签协议，也没有披露其他合作项目有何变化。

### 英国公开推理硬件采购细节：三家本土企业合同合计 1.468 亿英镑

<a id="radar-uk-ai-chip-early-procurement"></a>

- 来源：UK Government
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-07
- 链接：https://www.gov.uk/government/news/british-ai-hardware-pioneers-backed-with-over-140-million-in-further-support-for-industries-of-the-future
- 摘要：英国政府 12 月 7 日发布采购细节，Fractile、OLIX 和 Lumai 通过竞争性采购获合计 1.468 亿英镑合同，为英国国家 AI 基础设施开发和交付推理硬件。公告正文把最初公布日期写为 12 月 6 日；[12 月 7 日提交议会的书面说明](https://questions-statements.parliament.uk/written-statements/detail/2026-12-07/HLWS548)确认了采购结果。政府扮演的是早期客户，给企业把设备做出来并验证规模运行的机会。合同总额不代表已经付款、交付或验证了厂商的性能指标。

### Bloomsbury 确认收到 Anthropic 版权和解首笔款项

<a id="radar-copyright-payment"></a>

- 来源：Bloomsbury Publishing
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-07
- 链接：https://www.bloomsbury-ir.co.uk/media/press_releases/2026/071226.asp
- 摘要：英国出版商 Bloomsbury 披露，已收到 Bartz v. Anthropic 集体诉讼和解向该公司支付的首笔款项，为 720 万英镑（930 万美元）。和解涉及下载盗版书籍建立内部资料库；[和解管理方](https://www.anthropiccopyrightsettlement.com/faq)将款项按合格申报作品分配。Bloomsbury 正继续办理后续款项，未披露最终所得或作者如何分账。这是和解资金已付到一个申报方的证据，不是新判决，也不能据此判断所有模型训练的合法性。

### 持续追踪｜MiniMax 区分 M4 常规 API 与受限研究能力

<a id="radar-minimax-m4-safety-access"></a>

- 来源：South China Morning Post / Minxiao Chang
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-07
- 链接：https://www.scmp.com/tech/tech-trends/article/3377176/restricted-closed-source-ai-may-be-needed-amid-encryption-concerns-minimax-safety-head
- 摘要：据《南华早报》报道，MiniMax 新任 AI 安全负责人 Atum Li 表示，公司开始将 M4 的部分高风险研究能力限制在符合条件的研究人员和机构范围内。12 月 3 日已经开放普通 API；这次明确的是谁能使用受限能力，不是整个 API 都被关闭，也不是发布了可自行部署的权重。权重仍要经过内部和第三方安全评估，报道没有确认公开日期。

### DatologyAI 获 1 亿美元 B 轮融资，用于扩大训练数据筛选业务

<a id="radar-datologyai-series-b"></a>

- 来源：DatologyAI / PR Newswire
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-07
- 链接：https://www.prnewswire.com/news-releases/datologyai-raises-100m-series-b-at-a-1b-valuation-to-help-every-business-build-and-own-intelligence-powered-by-its-own-data-302958381.html
- 摘要：DatologyAI 公布完成 1 亿美元 B 轮融资，估值达 10 亿美元，由 Bain Capital Ventures 和 New Enterprise Associates 共同领投。公司计划用这笔资金扩大研究、工程和商业团队，并推进在全球的客户部署。它卖的不是通用模型 API，而是帮企业把自有、授权或公开资料筛成面向特定任务的训练数据，例如剔除重复内容、挑出相关材料。公告提到，参与本轮投资的 Hudson River Trading 也是既有客户；单凭融资公告还不能判断这些做法有多大成效。

### Cerebras 签约在巴西部署首批推理设备

<a id="radar-cerebras-brazil-inference"></a>

- 来源：Cerebras / Scala Data Centers
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-07
- 链接：https://www.cerebras.ai/press-release/scala-data-centers-to-host-cerebras-first-ai-inference-deployment-in-brazil
- 摘要：Cerebras 与 Scala Data Centers 宣布达成协议，准备在大圣保罗地区的 Tamboré 园区部署 Cerebras 在巴西的首批推理设备。双方称，初期部署的关键容量为 32.5 兆瓦。这个数字是项目公布的容量，不是已经上线的算力或实际耗电；公告未给出客户开始使用的日期。

## 构建与运行

### Claude Code 恢复会话前核对账号和组织，修复误删工作树的问题

<a id="radar-claude-code-account-prompt"></a>

- 来源：Anthropic / Claude Code
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-07
- 链接：https://github.com/anthropics/claude-code/releases/tag/v2.1.339
- 摘要：在公司账号里开了一个会话，回家后切到个人账号再继续，终端应该接着用哪份上下文？Claude Code 2.1.339 遇到账号或所属组织与会话开始时不同时，会先让用户选择退出、切换登录，或在副本里继续。这个提示可以关闭，不能代替组织的权限管控。同一版还修复了工作树被过早清理的问题：刚保存过工作、仍有流程在运行，或会话本身从该工作树启动时，都曾可能被误删。升级后要分别验证会话归属和本地改动是否保留。

### OpenAI、Notion、微软和 NVIDIA 联名倡议，让代理的技能和资料可迁移

<a id="radar-interoperable-agent-context-letter"></a>

- 来源：Interoperable Context / OpenAI, Notion, Microsoft, NVIDIA
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-07
- 链接：https://interoperable-context.org/letter
- 摘要：四家公司在《Interoperable Context》公开信中提出沿用和扩展 MCP、AGENTS.md、Agent Skills、Agent Plugins 等已有规范，减少在更换代理工具时重写项目指令、技能和知识库的成本。比如同一份团队约定应能由多个编码代理读取，而不是每换一个产品就重录一遍。公开信也承认聊天记录、记忆和个性化设置不一定要跨平台共享。发布的是合作方向，不是新标准已经定稿，也没有给出各产品可互相导入的时间表。

### 持续追踪｜datasette-llm 0.3a0 给管理员增加按用途选模型的入口

<a id="radar-datasette-llm-03a0"></a>

- 来源：Datasette
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-07
- 链接：https://github.com/datasette/datasette-llm/releases/tag/0.3a0
- 摘要：上一个 0.2a0 让 Datasette 能在自身环境运行 LLM 命令行；这次 0.3a0 仍是预发布，改的是应用里怎么选模型。拥有 `manage-llm-models` 权限的人可以在 `/-/llm` 为各用途选默认模型，设定允许或禁用哪些模型，并查看谁改过什么。网页配置写入 Datasette 内部数据库；若与 `datasette.yaml` 配置冲突，以文件为准。因此，即使把日常调整交给网页管理员，部署方仍可通过配置文件保留决定权。

### OpenUI 的 Vue 包升级到 1.3.0，与 React 版共用渲染运行时

<a id="radar-openui-vue-lang-130"></a>

- 来源：OpenUI / Thesys
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-07
- 链接：https://github.com/thesysdev/openui/releases/tag/%40openuidev/vue-lang%401.3.0
- 摘要：`@openuidev/vue-lang` 1.3.0 改用 `lang-core` 的共用渲染运行时，给 Vue 版补上 React 版已有的状态管理、查询与写入、动作计划、表单校验和结构化报错；元素出错时，可保留上一次有效的渲染结果。已有项目若直接依赖 `lang-core`，也要升到 1.3；流式响应中还没有根组件时，新版不渲染。若把新建的组件库对象传给渲染器，它会按一条新消息处理，重置状态并重新执行查询。组件库不需要变化时，应复用同一个对象。

## 延伸阅读

### 约束解码怎样让模型写出合法 JSON，却不保证值是对的

<a id="radar-dailydose-constrained-decoding"></a>

- 主题：构建与运行
- 来源：Daily Dose of Data Science / Avi Chawla
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-12-07
- 链接：https://blog.dailydoseofds.com/p/how-constrained-decoding-works
- 摘要：这篇教程用工单状态说明约束解码。推理服务每生成一个 token，就根据已生成的前缀更新语法状态，把下一步会破坏语法的 token 在 softmax 前屏蔽。模型仍按分数在合法选项中采样，既不用改权重，也不用等 JSON 写坏再修。使用同一分词器和语法的请求可以共用编译结果，但每个并发请求都要保存自己的匹配器和前缀状态。

  落地时可以把首次编译与缓存命中的延迟分开测。更重要的是把格式检查与业务检查分开：`closed` 可以是合法值，但工单未必真的关闭。应用仍要查实际状态、处理截断或拒答，并给证据不足的情况留出「未知」选项。这是机制讲解，不是 vLLM 的新版本或性能实测。

<!-- radar-visual:json-decoding-allowed-status -->
[![普通解码有四个状态候选；约束解码划掉 maybe 和 done 后，open 和 closed 的概率变为 0.58 和 0.42。](<https://substackcdn.com/image/fetch/$s_!7pr7!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe969104c-4cfd-4329-a148-f4af3fbae069_2048x2048.jpeg>)](<https://substackcdn.com/image/fetch/$s_!7pr7!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe969104c-4cfd-4329-a148-f4af3fbae069_2048x2048.jpeg>)

*右图先排除不合格式的两个值，再把剩余的概率按原比例放大到合计为 1。即使模型选中了合法的 closed，工单是否真已关闭仍要查业务系统。 图片来源：[Avi Chawla / Daily Dose of Data Science](https://blog.dailydoseofds.com/p/how-constrained-decoding-works)。点击图片查看原尺寸。*
<!-- /radar-visual:json-decoding-allowed-status -->

### 团队推广 AI：先让大家就什么算一份好记录达成一致

<a id="radar-every-ai-adoption"></a>

- 主题：产品与真实采用
- 来源：Every / Natalia Quintero
- 来源渠道：Newsletter、博客
- 证据性质：观点推演
- 原始日期：2026-12-07
- 链接：https://every.to/p/the-secrets-to-getting-your-company-to-adopt-ai
- 摘要：盘点重复的自动化之后，还有一个容易跳过的问题：如果各部门对「做完」的定义不同，哪一份结果算合格？Natalia Quintero 以一家招聘公司的咨询经历为例：团队先就怎样的记录算合格达成共识，为建立统一流程打下基础。她也建议让熟悉 AI 的倡导者与用得少、对风险较谨慎的同事结对，例如请合规负责人参与设计，而不是等工具做完才请对方批准。

  试行时可以先选一份大家都读过的记录，共定哪些事实必须保留、哪些缺漏需要退回补写，用同一份标准验收人工与 AI 的输出，再决定是否推广。文章给的是咨询经验，不是对照实验；系列由 Jira 赞助，Every 称赞助方未参与编辑。

<!-- radar-visual:every-sharing-ai-skills -->
[![三排圆点从一个人掌握技巧，到一人分享给同事，再到所有成员互相分享。](<https://every.to/_next/image?url=https%3A%2F%2Fd24ovhgu8s7341.cloudfront.net%2Fuploads%2Feditor%2Fpost%2F4645%2Foptimized_42c8c502-7c06-4001-aafb-8131aa24d1f0.png&w=1200&q=75>)](<https://every.to/_next/image?url=https%3A%2F%2Fd24ovhgu8s7341.cloudfront.net%2Fuploads%2Feditor%2Fpost%2F4645%2Foptimized_42c8c502-7c06-4001-aafb-8131aa24d1f0.png&w=1200&q=75>)

*中间一排的连线从一个人出发，最下面一排则人人都能贡献做法。拿同一份记录互相试用，能更快看出大家对哪些内容不能漏还有分歧。 图片来源：[Every / Natalia Quintero](https://every.to/p/the-secrets-to-getting-your-company-to-adopt-ai)。点击图片查看原尺寸。*
<!-- /radar-visual:every-sharing-ai-skills -->

### 一名患者对应一个批次，细胞疗法制造怎样借助自动化扩大产量？

<a id="radar-latent-multiply"></a>

- 主题：产品与真实采用
- 来源：Latent Space / Multiply Labs
- 来源渠道：播客、Newsletter
- 证据性质：观点推演
- 原始日期：2026-12-07
- 链接：https://latent.space/p/multiply/
- 摘要：Multiply Labs 联合创始人兼首席执行官 Fred Parietti 在访谈里解释了个体化细胞疗法制造的一个难题：一名患者对应一个批次，扩大产量靠的是并行处理更多批次，而不是把不同患者的材料合成一批。他描述的分工是让固定专机做反复出现的主流程，轮式双臂机器人在平坦厂房里搬运物料、衔接工位；可预测的动作按规则执行，只给少数难以写成规则的例外任务引入模仿学习。

  可迁移到其他工厂的问题是：哪一步该为节拍做专机，哪一步需要灵活衔接，哪一步才值得训练模型？Parietti 也谈到公司按批次或使用量收费。制造成本即便下降，降幅能否传到患者仍取决于药企的定价等环节；访谈没有证明患者价格已下降。
