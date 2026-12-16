---
title: "AI 雷达日报：2026-12-09"
date: 2026-12-09
category: radar
cadence: daily
radarFormat: 2
lang: zh
plainSummary: "欧盟首次指定云服务守门人，涉及 AWS 和 Azure。三星电子签约收购数据中心散热设备商 Modexus，股权价值约 145 亿美元。谷歌开始推出可局部编辑、可拆图层的 Nano Banana 3。"
tags: []
coverImage: /images/radar/daily-ai-radar-2026-12-09-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-09-664dea06b67151d3b9ac13db6cbcc9f4f4f5600b2cab25e522662782e4a62504.mp3
audioDuration: 1195
audioSize: 9561696
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
draft: false
---

覆盖窗口：2026-12-08 12:00 至 2026-12-09 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [欧盟对云服务作出首批守门人指定：Amazon 和 Microsoft 有六个月让 AWS 和 Azure 符合适用义务。](#radar-dma-cloud)
- [三星电子签约收购数据中心散热设备商 Modexus，股权价值约 145 亿美元，交易仍待股东和监管部门批准。](#radar-samsung-modexus-cooling)
- [Nano Banana 3 开始推出：设计师可以指定要改的对象，或把一张平面图拆成可分别修改的图层。](#radar-nano-banana-3)

## 产业与治理

### 欧盟首次指定云服务守门人，AWS 和 Azure 有六个月合规期

<a id="radar-dma-cloud"></a>

- 来源：European Commission
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-08
- 链接：https://digital-strategy.ec.europa.eu/en/news/commission-designates-amazons-and-microsofts-cloud-services-under-digital-markets-act
- 摘要：欧盟委员会根据《数字市场法》（DMA）正式指定 Amazon 和 Microsoft 为首批云服务守门人，涉及的服务分别是 AWS 和 Azure。今年 6 月的初步意见至此变为正式决定，两家公司有六个月使相关服务履行适用义务。欧委会指出，专有技术使企业难以换用其他云；对采购和运维团队来说，后续要看两家如何落实义务，而不是把指定本身当成已降价或已经更容易迁移。欧委会另行调查现有 DMA 义务能否妥善应对云市场的竞争问题，这项调查仍未结束。

### 三星电子签约收购 Modexus，约 145 亿美元押注数据中心散热

<a id="radar-samsung-modexus-cooling"></a>

- 来源：Samsung Electronics
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-09
- 链接：https://news.samsung.com/global/samsung-electronics-to-acquire-modexus-solutions-expanding-ai-data-center-cooling-solutions-for-future-growth
- 摘要：三星电子签署协议，拟以约 145 亿美元的股权价值收购 Modexus Solutions 全部股份。Modexus 向北美大型云厂商和数据中心提供风冷、液冷和冷水机组。随着机柜功率上升，机房不仅要把热量从芯片带走，还要把热量排出建筑。三星希望把这套产品与既有的欧洲业务结合起来。双方董事会已批准协议，交割还需持有至少三分之二有表决权流通股的 Modexus 股东同意、监管批准等条件。双方预计在 2027 年年中完成交易。

### 持续追踪｜美国服务器对华转运案公布补充起诉书，新增一名被告

<a id="radar-megaspeed-indictment"></a>

- 来源：U.S. Department of Justice / SDNY
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-08
- 链接：https://www.justice.gov/usao-sdny/pr/three-defendants-charged-superseding-indictment-conspiring-divert-us-technology-china
- 摘要：美国纽约南区联邦检方公布补充起诉书，指控 Shuwei「Sam」Shao 与他人共谋，将搭载 NVIDIA GPU 的高性能服务器违规转运至中国。Shao 是此次新增的被告；Yih-Shyan「Wally」Liaw 和 Ruei-Tsang「Steven」Chang 在今年 3 月已被起诉。按检方公告，Liaw 等待审判，Chang 和 Shao 仍在逃。案件的新进展是下游转运案的被告范围扩大；NVIDIA 不是本案被告，三人均受无罪推定保护。

### 持续追踪｜Claude 收紧密码分析用途，排查加密代码仍属允许范围

<a id="radar-claude-cryptanalysis-policy"></a>

- 来源：Anthropic / Claude
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-08
- 链接：https://claude.com/changelog/cyber-safeguards-cryptanalysis
- 摘要：Anthropic 更新 Claude 使用政策，禁止用 Claude 研发或改进破解广泛用于现实系统的密码技术的方法，或求解这些技术的安全性所依赖的数学问题。模型防护已在 Opus 5.5、Fable 5.2 和 Mythos 5.2 上启用，通过网络安全用途验证的用户也不例外。这是供应商的使用规则；为应用添加加密、检查加密实现中的缺陷仍属允许范围。Anthropic 提醒，与密码学相邻的合法数学研究也可能被误拦。

### 英国就聊天机器人监管缺口征求意见，独立生成工具可能要承担违法内容责任

<a id="radar-uk-chatbots-consultation"></a>

- 来源：UK Department for Digital, Culture, Media and Sport
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-08
- 链接：https://www.gov.uk/government/consultations/ai-chatbots-closing-gaps-and-updating-the-online-safety-acts-illegal-content-duties
- 摘要：不实时搜索网页，也不让用户互发内容的聊天机器人，可能落在英国《网络安全法》现有服务分类之外。英国政府启动技术咨询，拟把相关生成式 AI 服务纳入违法内容防范义务。[咨询文件](https://www.gov.uk/government/consultations/ai-chatbots-closing-gaps-and-updating-the-online-safety-acts-illegal-content-duties/ai-chatbots-closing-gaps-and-updating-the-online-safety-acts-illegal-content-duties)讨论的不只是文字对话，也包括生成图像、音频和代码的工具；政府还就如何处理能代用户行动的代理征求意见，考虑为用途受限的客服工具设置例外。咨询截至英国时间 2027 年 1 月 26 日 23:59。具体哪些服务适用、义务怎样调整，仍待确定。

### 微软总裁建议对最高风险的前沿模型引入政府安全评估

<a id="radar-microsoft-frontier-safety-proposal"></a>

- 来源：Microsoft / Brad Smith
- 来源渠道：官方、博客
- 证据性质：观点推演
- 原始日期：2026-12-08
- 链接：https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/
- 摘要：微软总裁 Brad Smith 发文建议，最高风险的模型不应只由企业自行评估；应建立政府安全评估，并对云端高风险能力和前沿算力采用与风险相称的客户核验。文章还建议让政府和企业共享事件信息、协调国际措施。这里的变化是大型云商公开支持对一部分模型和访问施加监管，不是美国已经立法，也不是对所有模型、开发者或普通 API 调用一律审批。

### 《纽约时报》起诉 Grok 运营方，争议既涉及训练也涉及回答时取用报道

<a id="radar-nyt-spacexsi-grok-complaint"></a>

- 来源：Reuters / U.S. District Court, N.D. Cal.
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-08
- 链接：https://www.reuters.com/world/new-york-times-sues-musks-spacexsi-copyright-infringement-over-ai-training-2026-12-08/
- 摘要：《纽约时报》12 月 7 日在美国加州北区联邦法院起诉 SpaceX Super Intelligence；路透社随后报道。[起诉书](https://chatgptiseatingtheworld.com/wp-content/uploads/2026/12/COMPLAINT-Dec-7-2026-New_York_Times_Company_v_Space.pdf)指控被告未经许可复制文章用于模型训练，也指控 Grok 回答时提取和重现付费报道。训练数据从哪里来，与在线回答如何取得和展示内容，是两项不同的事实问题。这些是原告主张，不是法院已认定侵权，也不是另案和解的结果。

### SEMI 预计全球半导体制造设备销售额 2028 年达 2790 亿美元

<a id="radar-semi-equipment-forecast"></a>

- 来源：SEMI / PR Newswire
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-09
- 链接：https://www.prnewswire.com/news-releases/global-semiconductor-equipment-sales-projected-to-reach-a-record-of-279-billion-in-2028-semi-reports-302959902.html
- 摘要：行业协会 SEMI 在 SEMICON Japan 发布年末预测，按原始设备制造商（OEM）口径，全球半导体制造设备销售额预计从 2026 年的 1820 亿美元增至 2028 年的 2790 亿美元。协会把 2026 年晶圆厂设备分项预测较年中上调，归因于先进 DRAM 和前沿逻辑工艺的投资强于此前预期。它也预计测试与封装设备将继续增长。这里衡量的是设备商销售，2026 年数据也是全年预测，不是已经实现的营业收入或芯片销售额。

### Inco AI 获 4500 万美元种子融资，要用代理优化托管推理

<a id="radar-inco-seed"></a>

- 来源：TechCrunch
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-12-08
- 链接：https://techcrunch.com/2026/12/08/inco-ai-wants-to-speed-up-ai-inference-using-you-guessed-it-ai-agents/
- 摘要：Inco AI [宣布完成 4500 万美元种子轮融资](https://inco.ai/blog/introducing-inco-ai/)。据 TechCrunch 对联合创始人的采访，本轮由 B Capital、E14 和 Tectonic 领投。Inco 托管客户的推理任务，据公司介绍，它以推测解码等技术为起点，让代理根据真实流量找出瓶颈，再从 GPU 内核到推理服务逐层调优。它卖的是为客户负载调过的算力；采购方是否能从中获益，要用自己的任务和硬件条件比较，而不能把一家客户的提速当成普遍结果。

## 产品与真实采用

### Nano Banana 3 开始推出，可选中对象改图，也能把平面图拆层

<a id="radar-nano-banana-3"></a>

- 来源：Google
- 来源渠道：官方、博客
- 证据性质：官方宣称
- 原始日期：2026-12-08
- 链接：https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- 摘要：谷歌发布 Nano Banana 3，开始在全球向 Gemini 应用、Google 搜索和 Gemini Notebook 等入口推出。用户可以点选、涂画或用文字指定一个对象，只改海报标题或产品颜色，不必重做整张图。模型也能把平面图拆成背景、对象和文字，支持透明背景；被遮挡的部分由模型生成补齐，并非找回原图。带可编辑文字和随场景变化效果的 SVG 要通过 API 或 Google Flow 请求，其中 Gemini API 需使用付费层。Gemini 应用面向 18 岁及以上用户，限额随订阅不同；其他入口的功能和开放条件也各有区别。

<!-- radar-visual:nano-banana-3-transparent-stickers -->
[![六枚贴纸叠在棋盘格上，圆章、邮票和四角星的外轮廓各不相同](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/04_-_Transparent_stickers.width-1200.format-webp.webp>)](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/04_-_Transparent_stickers.width-1200.format-webp.webp>)

*看左下角邮票的齿边和中间星形的凹角，棋盘格一直延伸到轮廓边缘。这里展示的是透明背景效果，不能据此判断模型能否还原被遮挡的原图。 图片来源：[Google / Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)。点击图片查看原尺寸。*
<!-- /radar-visual:nano-banana-3-transparent-stickers -->

### QuickBooks 接入 Claude，账务变更仍由用户确认后写入

<a id="radar-quickbooks-claude-ledger"></a>

- 来源：Intuit / Anthropic
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-08
- 链接：https://investors.intuit.com/news-events/press-releases/detail/1336/intuit-and-anthropic-announce-quickbooks-in-claude-frontier-ai-meets-the-trusted-financial-platform-behind-millions-of-businesses
- 摘要：Intuit 宣布 QuickBooks 插件在美国正式推出，面向会计事务所的 Accountant Suite 插件在美国开启测试。不同于 4 月只能做分析和报表的连接器，这次 Claude 可从对话准备交易分类和对账等账务操作，由 Intuit 验证，用户审批后才写入 QuickBooks。审计 ID 将模型提议、Intuit 核对与用户批准串起来；收据、对账单等通过专门扩展进 QuickBooks，不经过模型。功能取决于 QuickBooks 方案，部分支付功能另需支付账户；未宣布在日本可用。

### ChatGPT 的 dot 可以有自己的邮箱，不连接整个收件箱也能接手指定邮件

<a id="radar-chatgpt-dotmail"></a>

- 来源：OpenAI / ChatGPT
- 来源渠道：X
- 证据性质：官方宣称
- 原始日期：2026-12-08
- 链接：https://x.com/ChatGPT/status/2130424188087533570
- 摘要：ChatGPT 开始向 Pro 和 Business 用户推出 dotmail，Enterprise 先行预览，Plus 稍后跟进。用户可以给自己的 dot 开通独立邮箱，直接发任务、转发一封邮件，或在往来邮件中抄送它，让它用自己的地址回复。[官方举例](https://x.com/ChatGPT/status/2130424190591533396)，协调会议时，可以把 dot 抄送进那一串讨论，请它找出大家都方便的时间。这个用法不需要把个人收件箱接入 ChatGPT。发给它的邮件仍包含正文和可能附带的历史往来，转发前可以先删去与任务无关的部分。

### Canva 推出 Cora，由一个代理处理跨格式设计项目

<a id="radar-canva-cora"></a>

- 来源：Canva
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-08
- 链接：https://www.canva.com/newsroom/news/cora-ai-creative-partner/
- 摘要：Canva 开始在全球推出 Cora，Free 和 Pro 用户已在公告正文的开放范围内；摘要另列 Business，正文则称更多方案将陆续开放，Business 管理员应核对账号是否已开通。以往由多个代理分别做不同任务；这次一个代理可以在同一项目里处理演示文稿、海报等不同格式。它直接生成 Canva 的原生设计文件，团队拿到的是可以继续改字、调布局的设计，而不只是压平的图片。Canva 提供 Standard、Premium 和 Ultra 三档能力，供用户按任务复杂度选择；Ultra 仅限付费方案。

### Roblox Build 开始向符合资格的美国玩家开放

<a id="radar-roblox-build-us"></a>

- 来源：Roblox
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-08
- 链接：https://about.roblox.com/newsroom/2026/12/scaling-build-for-the-us-and-beyond
- 摘要：Roblox 把此前在五国试行的游戏制作工具 Build 逐步开放给符合资格的美国玩家，计划 2027 年扩至全球。玩家描述玩法后，由一个领队代理做规划，脚本、3D 场景和界面代理并行处理，再由创作者试玩、修改和发布。已发布游戏初期面向年满 16 岁的玩家；要让 Roblox Kids 或 Select 账户也能玩，仍需额外审核。这里的年龄限制说的是谁能玩已发布的游戏，不是公告对创作者资格的定义。

### 持续追踪｜WhatsApp 将诈骗提醒从有限测试扩大到更多用户

<a id="radar-whatsapp-scam-rollout"></a>

- 来源：Meta / WhatsApp
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-08
- 链接：https://about.fb.com/news/2026/12/introducing-scam-alert-on-whatsapp/
- 摘要：继 8 月有限测试后，WhatsApp 开始逐步推出可选的 Scam Alert，先覆盖英语广泛使用的国家。用户开启后，陌生人发来的消息若被判断为可疑，应用会暂停聊天并提示共同群组等背景，用户可屏蔽并举报，也可以标记信任后继续。Meta 表示，检测在手机上运行，个人消息仍受端到端加密保护；如果遇到误报，用户可选择向 WhatsApp 分享误报对话中的消息，帮助改进识别。

<!-- radar-visual:whatsapp-scam-alert-payment -->
[![WhatsApp 在索要 200 美元背景调查费的消息下方显示诈骗警告，并提供屏蔽和暂时继续聊天两个选项](<https://about.fb.com/wp-content/uploads/2026/12/WA-Scam-Alert__Header.jpg>)](<https://about.fb.com/wp-content/uploads/2026/12/WA-Scam-Alert__Header.jpg>)

*示例中的招聘方要求先付 200 美元，并承诺退款再返 20 美元。下方提示的是“可能有诈”，用户仍可点开详情，再决定屏蔽还是继续聊。 图片来源：[Meta / WhatsApp](https://about.fb.com/news/2026/12/introducing-scam-alert-on-whatsapp/)。点击图片查看原尺寸。*
<!-- /radar-visual:whatsapp-scam-alert-payment -->

## 能力与证据

### OpenRouter 实测：每 token 均价降了 84%，总支出却涨到 8.4 倍

<a id="radar-openrouter-inference-usage-study"></a>

- 来源：OpenRouter / Peter Walker
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-12-08
- 链接：https://openrouter.ai/state-of-ai/2026/
- 摘要：OpenRouter 公布其平台 2025 年 12 月至 2026 年 11 月的统计，覆盖 3130 万亿个 token 和 2090 亿次请求。1 月初至 11 月末，付费 token 用量增至 52 倍，每 token 均价降 84%，付费总支出仍增至 8.4 倍。11 月被平台归为代理的 API 密钥产生了 79% 的 token。做代理的成本预算时，除了单价，还要看一次业务任务的请求数，以及有多少长输入能复用缓存。这是一个中转平台的流量样本和分类口径，不是全行业使用占比或所有模型的降价幅度。

### Ai2 开放 SPECTER3，让科学检索从标题摘要扩展到更长的全文

<a id="radar-specter3"></a>

- 来源：Ai2
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-12-08
- 链接：https://huggingface.co/blog/allenai/specter3
- 摘要：Ai2 发布面向论文与专利检索的四款 SPECTER3 嵌入模型，从 2.7 亿到 40 亿参数，并开放 SPECTER-Bench 训练与评估数据及评估代码。三种单向量（dense）版本能读取最长约 3.2 万 token 的论文，late-interaction 版上限为 8192 token。做文献检索时，任务指令放在查询一侧，文献只需预先编码一次。团队在其英文任务中测得检索表现较前代改善，但并非独立复现。若要用逐 token 匹配的 late-interaction 版本做细粒度检索，则要为每个 token 保存向量，索引开销更高。

<!-- radar-visual:specter-bench-ranking -->
[![SPECTER-Bench 排序测试的横向条形图，浅绿色标出 SPECTER3 的 large、base 和 small 三款模型](<https://www.datocms-assets.com/64837/1796702454-specter-bench-ranking-results-dec07.png>)](<https://www.datocms-assets.com/64837/1796702454-specter-bench-ranking-results-dec07.png>)

*浅绿色三条从上到下分别为 0.845、0.828、0.802。这里比较的是 54 个测试集上前十条结果的平均排序得分（nDCG@10），越高越好，不是检索命中率。 图片来源：[Ai2 / SPECTER-Bench](https://huggingface.co/blog/allenai/specter3)。点击图片查看原尺寸。*
<!-- /radar-visual:specter-bench-ranking -->

## 构建与运行

### vLLM 0.35.0 的官方镜像默认改用 Python 3.14，CUDA 和 ROCm 也升级

<a id="radar-vllm-035-runtime"></a>

- 来源：vLLM Project
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-08
- 链接：https://github.com/vllm-project/vllm/releases/tag/v0.35.0
- 摘要：把推理服务的容器标签换成 vLLM 0.35.0，变的可能不只是模型服务。CUDA、ROCm、XPU 和 CPU 四类官方发布镜像都把默认 Python 从 3.12 升至 3.14；默认 CUDA 构建由 13.0 升至 13.2.1，ROCm 发布镜像和安装包升至 10.1。旧镜像里额外安装的二进制扩展，未必能在新解释器和运行库上加载。升级前可先用同一模型跑通扩展导入、权重加载和首个请求，再比较性能。这是镜像默认值的变化，不能据此断定所有安装方式都要求 Python 3.14。

### Codex CLI 把云端任务并入 exec，原有脚本要检查两条旧命令

<a id="radar-codex-exec-cloud"></a>

- 来源：OpenAI / Codex
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-09
- 链接：https://github.com/openai/codex/releases/tag/rust-v0.175.0
- 摘要：Codex CLI 0.175.0 允许脚本用 `codex exec --cloud` 发起云端任务，也能续接已有云端线程，以 JSON 流接收结果。同时移除了 `codex cloud` 和 `codex apply` 两条旧命令。原来由定时脚本发起任务、再把修改应用到本地的团队，要分别确认任务如何提交、返回的改动如何进入工作树，不能只替换命令名。交互界面的 `/diff` 也扩大了范围：即使从子目录打开，显示的也是整个工作树中已暂存、未暂存及尚未跟踪的改动。

### OpenAI 公布 NemesIIS 处置案例：共享组件不等于受影响范围相同

<a id="radar-openai-coordinated-vulnerability-response"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-08
- 链接：https://openai.com/index/vulnerability-response-with-ai/
- 摘要：OpenAI 披露与 Searchlight Cyber 协同处置 NemesIIS 的过程。团队用 Codex 辅助判断 Windows 上的 .NET 问题影响哪些产品，再在自有的受控环境里核验。受测的 Exchange Server 和 SharePoint Server 虽共用相关组件，暴露条件却不同，因此不能只按组件名单排修复顺序。团队把结果报给 Microsoft 并通知美国网络安全和基础设施安全局（CISA），还在补丁开发期间测试了临时防护。这是一次协作处置复盘，结果不代表每种版本和配置。

### 持续追踪｜Simon Willison 在 iPhone 上跑通 Earshot，浏览器可以就地转写

<a id="radar-earshot"></a>

- 来源：Simon Willison
- 来源渠道：博客
- 证据性质：作者实测
- 原始日期：2026-12-08
- 链接：https://simonwillison.net/2026/Dec/8/earshot/
- 摘要：Simon Willison 在自己的 iPhone 上用 Safari 打开 Earshot 演示，成功在浏览器中实时转写。前一天他还在 Mac 上运行 Cohere 的 Transcribe 2 Nano；这次试用的差别在于，手机浏览器也能在本地处理音频。[开发者 Robert Wittams 解释](https://robert.wittams.com/posts/earshot/)，他用 4 位量化把 ONNX 模型压到约 290 MB，用 WebGPU 加速解码，并改动加载方式以减轻 WebAssembly 的内存压力。这是一次手机实测，不代表所有设备都能流畅运行，也不等于 Cohere 为原模型增加了原生流式能力。

### 持续追踪｜Unsloth 0.1.931-beta 更新 Qwen4 的推测解码

<a id="radar-unsloth-931"></a>

- 来源：Unsloth
- 来源渠道：GitHub
- 证据性质：作者实测
- 原始日期：2026-12-08
- 链接：https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta
- 摘要：Unsloth 随 0.1.931-beta 重发带新版多 token 预测层（MTP）的 Qwen4-35B-A3B GGUF。使用新文件且模型完整放在单张 NVIDIA 卡或支持 ROCm 的单张 AMD 卡时，默认一次草拟三个 token，仍由主模型核验后才接纳。团队在 RTX 5090 上对比 UD-Q4_K_XL 的新旧 GGUF，测得速度从每秒 269.2 个 token 增至 298.4 个。这是特定配置的测试；旧文件和其他配置不会自动获得同样的草拟深度或提速。

## 延伸阅读

### Miro 怎样用代理收完 AngularJS 迁移：先锁住增量，再验证删除

<a id="radar-miro"></a>

- 主题：构建与运行
- 来源：Miro / Ahmed El Gabri
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-23
- 链接：https://miro.com/articles/engineering/how-miro-got-rid-of-angular-in-thirty-working-days/
- 摘要：Miro 工程师复盘了 7 月 1 日至 9 月 2 日间收尾的 AngularJS 迁移。团队先用语法树扫描把遗留引用变成一个可量化的清单，再让 CI 拒绝引用数回升，随后按依赖顺序拆除。另一组代理专门找反例，把 19 个「可安全删除」判断推翻了 10 个。一名资深工程师协调并逐项审阅改动，另有 50 多名工程师参与 PR 审查；约 30 个工作日指这段收尾工作，不是整个多年迁移的耗时。

  更值得借用的是拆旧路径前的验证办法。Miro 把行为变更放在功能开关后，逐步放量，等新路线全量运行一段时间后才删旧路线。端到端测试默认关闭开关，一度只测到旧实现，于是作者另开不合并的验证 PR，强制打开开关跑整套端到端测试。做类似迁移时，可以分别检查两件事：遗留用量是否还在增加，以及测试是否真的走到了用户将使用的新路径。

### 预测模型不能偷看答案：怎样用历史网页做训练和回放

<a id="radar-latent-time-travel"></a>

- 主题：能力与证据
- 来源：Latent Space
- 来源渠道：Newsletter
- 证据性质：记者调查
- 原始日期：2026-12-08
- 链接：https://latent.space/p/time-travel/
- 摘要：Latent Space 用此前发布的 Parallel Lookback、Perplexity Time Machine 和 Exa Snapshot 等工具说明，预测系统怎样在保留网页搜索的同时避免查到事后答案。做法是给每个问题设预测截止点，让模型检索那个时点之前可见的网页版本；事后结果只交给评分器。仅按文章的发布日期过滤并不够：一篇早已发布的报道，可能在事件结束后补上了结果。

  做历史回放时，可以分别核查网页版本、检索排序信号和基础模型的训练截止。报道指出，Exa 能返回历史文本，但检索仍使用当前信号；较新的模型本身也可能记得答案。可用截止点相同、未参加训练的问题对照测试，并单独记录无法取得历史快照的样本。这样的测试能帮助判断得分从何而来，不能单凭高分断言整个系统没有泄漏，或能在真实环境里取得同样的预测表现。
