---
title: "AI 雷达日报：2026-12-11"
date: 2026-12-11
category: radar
cadence: daily
radarFormat: 2
lang: zh
plainSummary: "Anthropic 上调对自动研发风险的不确定性判断。英国发布三份自愿 AI 安全实践草案。Claude Duet 取消候补，日本计费的符合条件账号可用。"
coverImage: /images/radar/daily-ai-radar-2026-12-11-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-11-0dbf8c0a26e5e1bba764b6711e125ce3c0094937d41c64211d1088856107fd42.mp3
audioDuration: 1129
audioSize: 9028798
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
draft: false
tags: []
---

覆盖窗口：2026-12-10 12:00 至 2026-12-11 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [Claude Duet 取消候补名单，适用日本计费的 Pro、Max、Ultra，以及由管理员开启的 Team 账号。](#radar-claude-duet-waitlist-ended)
- [Anthropic 仍把模型偏离预期的灾难性风险列为「低」，但把 AI 自动参与研发的风险由「低」改为「不确定」。](#radar-anthropic-risk-report-updates)
- [英国发布三份自愿草案，建议把监测、研发进度披露和独立复核提前到训练和内部使用阶段。](#radar-aisi-voluntary-frontier-practices)

## 产业与治理

### Anthropic 更新两项内部模型风险判断，下一次前沿预训练仍延至 1 月

<a id="radar-anthropic-risk-report-updates"></a>

- 来源：Anthropic
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-10
- 链接：https://www.anthropic.com/news/risk-report-updates
- 摘要：Anthropic 根据内部模型 Model 7 的评估修订两项灾难性风险判断：模型行为偏离预期的风险仍列为「低」，但比 8 月更高；AI 自动参与研发的风险由「低」改为「不确定」，这不等于评为「中」或「高」。公司称后者有一个原因是难以确信最强模型的权重能得到充分保护，也没有证明 AI 已能自行完成整个下一代模型的研发。此前披露的安排不变：下一次前沿预训练延至 2027 年 1 月，期间加强权重保护与对齐；这不是宣布 Model 7 上线，也没有停止小规模实验和现有基模的后训练。

### 英国 AI 安全研究所发布三份自愿实践草案，把审查提前到训练和内部使用

<a id="radar-aisi-voluntary-frontier-practices"></a>

- 来源：UK AI Security Institute
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-10
- 链接：https://www.aisi.gov.uk/blog/towards-safer-frontier-ai-development-our-first-technical-best-practices
- 摘要：英国 AI 安全研究所（AISI）公布三份自愿实践草案：验证高风险内部使用中的监测是否能及时发现并阻断异常；用可比较的指标报告 AI 自动开展研发的程度与进展；在大型训练或新的内部部署启动前记录风险、安排独立复核，并明确由谁承担批准责任。这让外部评估不必只盯着模型对外发布的那一天。[英国政府](https://www.gov.uk/government/news/uk-drives-global-conversation-on-ai-safety-as-aisi-sets-out-best-practice)明确这些讨论稿不产生新的法律义务，遵循草案也不是获得安全认证。

### 持续追踪｜NVIDIA 拟保留供云商整机的产权，核查最终用户

<a id="radar-nvidia-compliance-plan"></a>

- 来源：TechCrunch
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-10
- 链接：https://techcrunch.com/2026/12/10/here-is-jensen-huangs-plan-to-stop-nvidia-chip-diversion/
- 摘要：据 TechCrunch 引述黄仁勋在美国众议院情报委员会闭门作证时的开场陈述，NVIDIA 拟向云商供应完整的 AI 计算系统，而非单独出售零部件，并在使用期间保留系统产权。云商须向 NVIDIA 披露最终用户，在依法需要许可时先取得美国商务部许可，再向这些用户开放访问。NVIDIA 还打算实地检查设备。这会让下游使用者和设备去向成为交付后的合规核查对象。

  [委员会主席的公开声明](https://intelligence.house.gov/2026/12/10/chairman-crawford-statement-on-jensen-huang-testimony-before-house-intel-committee/)确认了闭门听证及仍有问题待查，但没有确认方案细节。报道未给出实施时间或适用合同；这不是已全面实施的做法，也不构成新出口规则或新的对华出口许可。

### 路透社：DeepSeek 讨论以约 2500 亿美元估值在上海上市

<a id="radar-deepseek-ipo-exploration"></a>

- 来源：Reuters
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-10
- 链接：https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/
- 摘要：路透社援引两名知情人士称，DeepSeek 内部讨论约 2500 亿美元的 IPO 估值目标，拟争取于 2027 年 2 月 6 日前提交上海科创板上市材料。报道区分了公司设想的估值和筹资额；估值和日程都未敲定，公司未回应置评。下一步看是否出现公司披露或交易所受理记录，不能把这个目标写成已提交、获批或已融资。

### Conduct 完成 1 亿美元 B 轮，押注企业旧系统的变更分析

<a id="radar-conduct-series-b"></a>

- 来源：Conduct
- 来源渠道：官方、博客
- 证据性质：公开披露
- 原始日期：2026-12-10
- 链接：https://conduct.ai/blog/conduct-raises-100-million
- 摘要：Conduct 公布完成 1 亿美元 B 轮融资，投后估值 13.5 亿美元。ICONIQ 领投，现有投资者 Index Ventures 和 Creandum 跟投。它瞄准企业 ERP、CRM 变更中发生在写代码之前的工作：读代码和业务流程，查清现行逻辑以及改动会影响哪些环节，减少人工摸排，再由团队设计、测试和审批。公司列举了 Rio Tinto 和 Continental 的使用案例；这些是公司披露的案例，不代表普遍成效。融资额和投后估值均不是营业收入。

## 产品与真实采用

### Claude Duet 结束候补，日本计费的符合条件账号也能用

<a id="radar-claude-duet-waitlist-ended"></a>

- 来源：Anthropic / Claude
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-10
- 链接：https://claude.com/changelog/claude-duet-out-of-research-preview
- 摘要：Anthropic 将主动助手 Claude Duet 移出研究预览，在 150 多个国家和地区取消候补名单，适用 Pro、Max、Ultra 和 Team。[官方支持页](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)明确以订阅的计费地区为准，日本在名单里，英国、欧洲经济区和瑞士仍未开放。Team 默认于 12 月 17 日启用，管理员可以提前开启或维持关闭。Duet 可在用户同意接入的邮箱、日历等应用中准备工作，不等于所有操作都免确认；厂商称发邮件、付款等重要动作默认会请求批准，而预定任务可在后台运行。

### Meta 在澳洲推出小企业版 Muse，为经营工具增加连接器

<a id="radar-meta-muse-business-australia"></a>

- 来源：Meta Newsroom
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-10
- 链接：https://about.fb.com/news/2026/12/muse-for-small-business-launches-in-australia/
- 摘要：Meta 向澳洲小企业推出 Muse for Small Business，并在既有 Shopify、Canva 之外加入 Xero、Hootsuite、HubSpot、Adobe、Gusto 和 Zendesk 连接器。商家可以通过 Meta Business Manager 一次关联 Instagram 专业账号、Facebook 专页和 Meta 广告账户，再结合自己选择接入的经营数据，例如对照 Xero 财务数据与广告表现。

  Meta 表示，用户决定共享哪些账号和资料，Muse 在代为发布、发送或支出前须获批准。可用功能和连接器因市场和账号而异；可免费开始不意味着无限量免费使用。

### SynthID Detector 合看水印和来源凭证，Verify AI API 仅核验图片

<a id="radar-google-synthid-verify"></a>

- 来源：Google / Google Cloud
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-10
- 链接：https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/
- 摘要：谷歌的 SynthID Detector 现在可对上传的图片、视频和音频同时检查 C2PA 内容凭证和谷歌及伙伴的 SynthID 隐形水印；HeyGen 是此次点名的新伙伴。另一个产品 Google Cloud Verify AI API 宣布图片功能正式可用（GA），但[技术文档](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/ai-content-detection)仍要求提交申请并获准列入许可名单。API 只接收 JPEG、PNG、WebP 图片，仅有全球端点，不保证在指定地区处理数据，也不支持音视频。

  API 的像素统计结果是有误报和漏报的概率信号；有效的 C2PA 凭证说明谁签了名、声明了什么，不能证明画面所示真实发生。没有凭证也不代表不是 AI 生成。

<!-- radar-visual:synthid-credentials-and-watermark -->
[![SynthID Detector 检查一张小狗照片，右侧显示检测到水印，中央弹窗列出内容凭证和修改时间](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/SynthID_Detector_-_Content_Crede.width-1200.format-webp.webp>)](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/SynthID_Detector_-_Content_Crede.width-1200.format-webp.webp>)

*右侧回答“有没有检测到 SynthID 水印”，中间的凭证则记录这张图经生成式 AI 修改及修改时间。示例显示的是修改记录，不代表整张照片都由 AI 生成。 图片来源：[Google / SynthID Detector](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/)。点击图片查看原尺寸。*
<!-- /radar-visual:synthid-credentials-and-watermark -->

### Chrome 的 Gemini 技能可加参考文件，并按任务自动套用

<a id="radar-gemini-chrome-skills"></a>

- 来源：Google Chrome
- 来源渠道：官方、博客
- 证据性质：官方宣称
- 原始日期：2026-12-10
- 链接：https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/
- 摘要：谷歌开始在桌面 Chrome 已支持 Gemini 的地区和语言分批推出三项能力：给技能附参考文件、在聊天中创建技能，以及按当前页面和用户正在做的任务匹配已保存的技能。自动应用可逐个技能关闭，手动调用仍保留。谷歌称技能保存前会由 VirusTotal 扫描，但扫描不等于安全保证；发送邮件、添加日程等敏感操作仍须确认。

### Search Live 边对话边显示步骤、比较和网页链接

<a id="radar-search-live-visual-responses"></a>

- 来源：Google Search
- 来源渠道：官方、博客
- 证据性质：官方宣称
- 原始日期：2026-12-10
- 链接：https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/
- 摘要：谷歌通过 Gemini 4 Live 给现有 Search Live 加入随语音对话更新的屏幕内容，查询流程时可以看步骤，比较选项时可以看要点，也能打开相关网页。谷歌给出的用法是在 Android 或 iOS 的 Google 应用中点 Live 图标并启用视频。公司称这一更新已在全球提供，但未逐项列明各地区、语言与账号的适用条件。

### Gemini 把实时听写和长录音转写分开，八小时录音不等于能全程分清八个人

<a id="radar-gemini-transcribe-split"></a>

- 来源：Google
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-10
- 链接：https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/
- 摘要：谷歌向开发者开放两种语音转文字模型，均可从 Google AI Studio 和 Gemini API 使用。面向实时对话的 Gemini Transcribe Live 1 支持 88 种语言，重点处理带背景杂音的 8 kHz 电话音频。转写已有录音的 Gemini Transcribe 1 支持 93 种语言，单次最长八小时，可为每个词标出时间。两款模型每次都能接收最多 1,000 个自定义术语。

  如果要整理一场两小时的圆桌讨论，逐词时间戳便于回听，但还要单独核对每句话是谁说的。谷歌给出的「最多区分八名说话人」有两个前提：使用批处理模型，录音短于 15 分钟。不能把这项能力直接套到整场会议上。

## 能力与证据

### Ai2 预告下一版 Olmo，披露 TPU 预训练和专家路由调整

<a id="radar-ai2-next-olmo-tpu"></a>

- 来源：Ai2 / Google Cloud
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-12-10
- 链接：https://huggingface.co/blog/allenai/google-cloud-neurips
- 摘要：Ai2 在 Google Cloud 提供算力和工程支持的合作研究中，披露下一版混合专家模型 Olmo 总计 726 亿参数、每个 token 激活 41 亿参数；团队用 3,072 颗 TPU v4 处理 14 万亿个训练 token，用时 17.8 天。团队称初步测评结果与 Olmo 3 32B 相当或更好，所用训练算力少约 70%；这不是总成本或推理速度的对比。

  预训练到第六天，团队把专家池选择改为只依据已读入的文本，纠正训练时能看到后文、生成时看不到的差异。强化学习仍在进行，目标是 2027 年初发布；非商业研究者可申请提前访问检查点，权重尚未公开发布。

### OpenAI 与 Ligo 用 100 项任务评估冷冻电镜分析

<a id="radar-openai-cryoanalysisbench"></a>

- 来源：OpenAI / Ligo Biosciences
- 来源渠道：官方、博客
- 证据性质：作者研究
- 原始日期：2026-12-10
- 链接：https://openai.com/index/reconstructing-molecular-structures-with-ai/
- 摘要：OpenAI 与 Ligo Biosciences 公布 CryoAnalysisBench，100 项任务覆盖从原始冷冻电镜数据重建密度图、由给定密度图和蛋白序列建立原子模型等环节。研究团队在隔离、无外网的 Codex 环境中评估 GPT-6.2 Astra，比较有无 RELION、Coot 等专用软件的条件，并以专家结构为参照；没有专用软件不等于不使用任何计算工具。

  作者报告，模型在部分较容易的复合体上接近专家结果；有些任务则因早期判断失误而拖累后续分析。这是基准上的初步结果，不是 100 项均通过，也不是临床验证或替代专家的证明。

### Qwen-SVG 研究演示用一个可编辑的 SVG 表达画面、字幕和声音

<a id="radar-qwen-svg-media-as-code"></a>

- 来源：Qwen / Qwen-Image Team
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-12-10
- 链接：https://github.com/QwenLM/Qwen-SVG
- 摘要：通义千问团队公布 Qwen-SVG 技术报告和样例：研究把画面、动作、字幕和声音组织成同一个可渲染和编辑的 SVG。声轨以压缩后的系数形式放入文件，经浏览器端脚本重建；改字幕、调整绘图对象或动作时间点，可以改源代码，而不是再生成整段视频。这是可检查的示例和研究流程；首发仓库没有提供可自行运行的生成模型权重或推理代码，不能当成已开放的通用视频生成 API。

### QVAC 发布两档可本地运行的欧语语音识别模型

<a id="radar-qvac-transcribepsy2"></a>

- 来源：Tether AI Research / QVAC
- 来源渠道：博客
- 证据性质：作者实测
- 原始日期：2026-12-10
- 链接：https://huggingface.co/blog/qvac/transcribepsy2
- 摘要：Tether AI Research 发布 TranscribePsy2 的两个版本：6.27 亿参数版覆盖 25 种欧洲语言，2.54 亿参数版覆盖 8 种；均不包括中文或日语。两档都提供可在本地 CPU、GPU 上运行的 GGUF，以及 NeMo 权重和 TensorRT 示例。当前处理完整语段，不支持流式转写；大档默认逐字转写，可选的清理模式会删去填充词和重复。

  团队按截至 12 月 2 日的 Open ASR Leaderboard 规程内测，大档多语词错误率较同级的 Parakeet-TDT-0.6B-v3 相对降低 17%，正式榜单提交仍在进行。发布说明将用途指向研究和教育，不为商用资格背书，也不建议在无人监督的高风险场景使用。

<!-- radar-visual:qvac-transcribepsy2-size-error -->
[![TranscribePsy2 动图以横轴表示六种欧洲语言的平均错误率，纵轴表示模型参数量，两个青绿色圆点标出大小两款模型](<https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/0Si12n5CVrCV8XBd0AI6p.gif>)](<https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/0Si12n5CVrCV8XBd0AI6p.gif>)

*动画最后，两个青绿色点中，左上方的大模型平均错误率为 4.39%，右下方的小模型为 4.89%。这是团队对德、法、意、西、葡、荷六种语言的测试，不是对全部支持语言的平均。 图片来源：[Tether AI Research / QVAC](https://huggingface.co/blog/qvac/transcribepsy2)。点击图片查看原尺寸。*
<!-- /radar-visual:qvac-transcribepsy2-size-error -->

### 工具调用防护对照：常规集 99.7%，困难集仍有漏放

<a id="radar-decision-models-security"></a>

- 来源：Katrina Rai / Latent Space
- 来源渠道：博客、Newsletter
- 证据性质：作者实测
- 原始日期：2026-12-10
- 链接：https://latent.space/p/decision-models-security/
- 摘要：Katrina Rai 用 1,135 条标注工具调用评估三款负责放行或阻拦的决策模型，分为 1,019 条常规样本和 116 条困难样本，后者有 58 对，每对各含一条应放行和一条应拦截的调用。能看到工具返回时，Gemini Decision 1、Jev 1.14、Clef 在常规集的正确率均为 99.7%；在困难集用默认阈值时，三者对不应放行调用的漏放率分别为 13.8%、43.1%、20.7%。隐藏工具返回后，误拦合法调用与漏放之间又有不同取舍。

  这是作者对固定样本的测试，不是生产安全评级。部署前应在自己的场景分别度量误拦和漏放，不宜用单一准确率代替权限约束。

## 构建与运行

### LangSmith Managed Agents 将持久运行和人工接管打包

<a id="radar-langsmith-managed-agents"></a>

- 来源：LangChain
- 来源渠道：官方、博客
- 证据性质：官方宣称
- 原始日期：2026-12-09
- 链接：https://www.langchain.com/blog/langsmith-managed-agents
- 摘要：LangChain 将 Deep Agents 的代理运行框架与 LangSmith Agent Server 打包，面向要部署长期运行代理的团队，提供持久执行和状态、定时与触发、故障恢复和人工中断。团队可以先在 Studio 用自然语言起草配置，再导出为 Python 或 TypeScript 项目，添加团队自己的工具和中间件。厂商列出 LangSmith Cloud、自带云（BYOC）与自托管三种部署形态；网络访问、工具权限等限制仍要由团队配置。

<!-- radar-visual:langsmith-managed-agents-bundle -->
[![LangSmith 架构图中，左侧的渠道与触发器经队列接入 Deep Agents，持久状态在其下方，工具授权与沙箱在右侧](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b18c6fbcf3ce0d5b1523563_6b18c51fdb0815dd2e5cf448_managed-agents-bundle.png>)](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b18c6fbcf3ce0d5b1523563_6b18c51fdb0815dd2e5cf448_managed-agents-bundle.png>)

*从左侧的请求沿箭头看，任务先进入队列，再由中间的 Deep Agents 执行。下方的持久状态与右侧的工具授权分开，能从中断处继续执行，不等于自动获得工具权限。 图片来源：[LangChain / LangSmith Managed Agents](https://www.langchain.com/blog/langsmith-managed-agents)。点击图片查看原尺寸。*
<!-- /radar-visual:langsmith-managed-agents-bundle -->

### ByHand 用两个浏览器演示拆解文本采样和 LoRA

<a id="radar-byhand-workflows"></a>

- 来源：AI by Hand / Tom Yeh
- 来源渠道：Newsletter
- 证据性质：作者说明
- 原始日期：2026-12-10
- 链接：https://www.byhand.ai/p/introducing-byhand-workflows
- 摘要：Tom Yeh 公布前两个 ByHand Workflows。按作者说明，Generate Text 在浏览器本机加载四款小模型之一（1.35 亿至 6 亿参数），展示每一步的候选 token 和概率，供学习者调整温度或 top-k 来观察采样。Swap LoRA Adapters 则固定基模和提示词，切换或卸载几 MB 的适配器，比较回答风格。这里演示的是适配器如何改变输出，不是在浏览器里训练模型；首次加载仍须下载权重，设备与浏览器兼容性也不宜想当然。

## 延伸阅读

### Lovable CTO 谈并行开发：编译通过不等于客户愿意付钱

<a id="radar-lovable-engineering-interview"></a>

- 主题：构建与运行
- 来源：Latent Space × Syntax.fm / Fabian Hedin
- 来源渠道：播客
- 证据性质：作者说明
- 原始日期：2026-12-10
- 链接：https://latent.space/p/lovable
- 摘要：Lovable 联合创始人兼 CTO Fabian Hedin 在访谈中把两种反馈分开：编译和类型检查能快速淘汰有错的代码，却不能回答新方案是否给用户创造价值。要让多个代理并行探索产品方向，他建议先定义能比较方案的信号，比如产品指标或实际付费。约第 17 分 33 秒，他介绍如何用 Drafts 从预览环境开出分支，在不改动主版本的情况下比较不同方向。

  约第 30 分钟，他以团队自己的预览负载为例：工程师约一周做出 Vite 相关流程的 Rust 原型，可以拿输入、输出和现有测试来对照，对高密度运行的预览，单实例内存才成为值得优化的指标。这是自家特定负载的例子，不是全量迁移或通用性能结论。

### 跟踪 vLLM 的一个请求：首个输出慢和流中停顿要分开查

<a id="radar-vllm-request-lifecycle"></a>

- 主题：构建与运行
- 来源：Daily Dose of Data Science
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-12-10
- 链接：https://blog.dailydoseofds.com/p/the-life-of-one-request-inside-vllm
- 摘要：这篇 vLLM V1 教程沿一条请求串起 API 服务、引擎调度、GPU 执行，再到 token 转回文本后用 SSE 发给客户端。调度每步要同时满足批处理的 token 预算和 KV 缓存空间；长提示可切成多块做预填充，与其他请求的逐步生成同批运行，已完成的请求则可让出位置给排队请求。

  首个输出慢，先分开看排队和提示预填充；流中出现间歇，再比对 GPU 单步耗时、缓存不足引起的抢占和网络或代理缓冲。一个 SSE 事件可以包含多个 token，不能直接当成模型生成一个 token 的耗时。这是运行机制与诊断教程，不是 vLLM 新版本或通用性能测试。
