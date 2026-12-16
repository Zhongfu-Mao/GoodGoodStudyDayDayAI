---
title: "AI 雷达日报：2026-12-02"
date: 2026-12-02
category: radar
cadence: daily
radarFormat: 2
lang: zh
plainSummary: "亚马逊开放 Ergo 权重，并对部分模型服务商设定单独的许可要求。AWS 正式提供 Rubin 算力，Aries 获 5 亿美元融资。另看团队怎样接手编码任务，以及同一模型为何得到三种不同的成功率。"
coverImage: /images/radar/daily-ai-radar-2026-12-02-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-02.mp3
audioDuration: 1264
audioSize: 10113820
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
draft: false
tags: []
---

覆盖窗口：2026-12-01 12:00 至 2026-12-02 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [亚马逊开放 Ergo 权重。是否需要另签协议，既看营收门槛，也看企业怎样向第三方提供模型。](#radar-amazon-ergo)
- [AWS 正式提供两种 Rubin 算力。2.3 倍和 2.6 倍比较的是不同硬件，并非推理提速承诺。](#radar-ec2-rubin-ga)
- [Aries 获 5 亿美元融资，选择买下现有软件公司，再把 AI 带进它们的客户业务。](#radar-aries-growth-financing)

## 产品与真实采用

### 亚马逊开放 Ergo 权重，哪些服务商还需要另签协议？

<a id="radar-amazon-ergo"></a>

- 来源：Amazon
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-01
- 链接：https://www.aboutamazon.com/amazon-ergo
- 摘要：亚马逊发布面向软件开发和智能体任务的 Ergo。这个混合专家模型有 1.1 万亿个参数，每个 token 激活约 550 亿个；本地存放完整权重，仍须按总量估算。使用权还取决于业务方式。[许可证第 3 条](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md)规定，若被许可方或其关联方经营模型即服务业务，且合计总营收在任意连续 12 个月内超过 2,000 万美元，要在该业务中向第三方提供 Ergo 或定制版的推理、微调服务，须先与亚马逊另签书面协议。这里的服务指通过 API 或托管端点提供模型，由第三方控制输入或训练数据并接收输出。内部使用、研究及不构成模型即服务的自有产品功能不受这项另签要求约束，其他许可条件仍适用。

### Shared Kiro Crew 让团队接手同一批编码任务

<a id="radar-kiro-shared-crew"></a>

- 来源：Amazon / Kiro
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-30
- 链接：https://www.aboutamazon.com/news/aws/kiro-crew-shared-ai-agent-enterprise
- 摘要：一名开发者让智能体更新依赖，下班后任务卡住了，同事能否接着处理？亚马逊在 11 月 30 日美国当地晚间公布 Shared Kiro Crew。获得权限的同事可以看到任务进度、补充指示，也能阅读、修改或停用团队共享的技能文件。每个工作区有自己的身份和预算。[Kiro 的说明](https://kiro.dev/blog/crew-for-teams/)明确，个人会话记忆与团队记忆分开，一名开发者在私聊中形成的偏好不会因此成为全组的规则。

### OpenAI 与 AWS 扩大合作，托管智能体仍是公开预览

<a id="radar-openai-aws-defensive-workflow"></a>

- 来源：OpenAI / AWS
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-01
- 链接：https://openai.com/index/openai-aws-reinvent-2026/
- 摘要：OpenAI 公布在 Amazon Bedrock 上推进企业应用的合作计划，包含面向符合条件客户的额度和联合工程支持。Amazon Bedrock Managed Agents for OpenAI 已进入公开预览；公告对 GPT-6.2 Cyber 的表述仍是即将提供。在双方介绍的软件维护场景中，团队可在 Codex 里查看建议改动和测试结果，是否合并仍由人决定。两项产品的开放阶段和客户资格不能混为一谈。

### 三菱日联选择 AWS 为主要 AI 供应商之一，客服中心拟先面向企业客户引入 AI

<a id="radar-mufg-aws-banking"></a>

- 来源：Amazon Web Services / MUFG
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-01
- 链接：https://press.aboutamazon.com/aws/2026/12/mufg-works-with-aws-to-drive-transformation-toward-an-ai-native-financial-group-where-all-employees-use-ai-to-accelerate-generative-ai-adoption
- 摘要：三菱日联金融集团将 AWS 列为主要 AI 供应商之一。三菱日联银行的全球业务规划部门已经与 AWS 搭建了智能体架构，用知识图谱把数千页交易银行业务文档里的流程提取出来，供团队查看。客服中心则处在另一个阶段：银行计划在拥有 2,500 个坐席的中心分批引入 Amazon Connect Customer，先服务企业客户。2,500 是中心的坐席规模，并非已经启用 AI 的坐席数。

### 机场多开几个检查口有用吗？设计团队用 Copilot 比较客流

<a id="radar-daa-airport-flow"></a>

- 来源：Microsoft / daa International
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-01
- 链接：https://news.microsoft.com/source/emea/features/designing-tomorrows-airport-journeys-with-the-help-of-microsoft-copilot/
- 摘要：微软披露，机场咨询公司 daa International 在越南嘉平国际机场的规划中使用 Copilot 和 Copilot Studio。工程师改变检查口数量等条件，用图形展示人流可能在哪里堆积，供客户比较不同方案。交付前，专业人员仍会逐项核算。这个案例展示了设计团队怎样改变讨论方案的方式，模拟里的拥堵缓解不能当作机场投入运营后的实际通行时间。

## 产业与治理

### 加州公布 ChatGPT Enterprise 采购条件，免去每个席位的平台月费

<a id="radar-california-sites-chatgpt"></a>

- 来源：California Department of Technology
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-01
- 链接：https://www.cdt.ca.gov/newsroom/2026/12/california-department-of-technology-advances-responsible-generative-artificiai-intelligence-adoption-across-state-government/
- 摘要：美国加州技术厅公布了通过全州统一采购平台 SITeS 与 OpenAI 签订的协议。州和地方政府机构使用 ChatGPT Enterprise 时，免去按席位收取的平台月费，实际用量按五折计费，没有最低席位数或消费承诺。小部门因此可以先让少数人试用，仍需为用量付费。州技术厅还说明，州政府部门在部署生成式 AI 前要评估风险，审查力度取决于风险高低。

### AWS 正式提供搭载 NVIDIA Rubin 的 EC2 P7 算力

<a id="radar-ec2-rubin-ga"></a>

- 来源：NVIDIA / AWS
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-01
- 链接：https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/
- 摘要：NVIDIA 和 AWS 宣布 EC2 P7-VeraRubin UltraServer 与 P7-Rubin 实例正式可用。两组官方数字的比较对象不同：前者的 GPU 算力是上一代 P6e-GB300 UltraServer 的 2.3 倍，后者是 P6-B300 实例的 2.6 倍。对准备迁移训练和推理任务的团队来说，这两组数字描述的是硬件算力。实际请求能快多少、每次推理便宜多少，还取决于模型、并发和实例价格。

### Hut 8 公布 18 年 AI 数据中心租约，基础租期金额 72 亿美元

<a id="radar-hut8-ai-campus-lease"></a>

- 来源：Hut 8 / SEC
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-01
- 链接：https://www.sec.gov/Archives/edgar/data/1964789/000110465926133026/tm2630922d1_ex99-1.htm
- 摘要：Hut 8 披露，已和一家未具名的前沿 AI 模型开发商签署 18 年数据中心租约。基础租期内合同金额合计 72 亿美元，包含每年 3% 的基础租金递增。约 200 MW 指已通电并网的公用电力容量，公司首次自行负责 AI 数据中心改造，目标是 2027 年第二季度完成。72 亿美元不是已确认收入，电力容量也不代表今天就有 GPU 可用。

### Aries 获 5 亿美元融资，计划收购已有客户的企业软件公司

<a id="radar-aries-growth-financing"></a>

- 来源：Aries Global / PR Newswire
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-01
- 链接：https://www.prnewswire.com/news-releases/aries-global-raises-500-million-from-general-catalyst-to-acquire-technology-businesses-and-transform-them-with-ai-302952991.html
- 摘要：伦敦的 Aries Global 宣布获得由 General Catalyst 旗下 Customer Value Fund 牵头的 5 亿美元成长融资。它选择买下已有长期客户的企业软件公司，再派工程师把 AI 引入这些公司的产品和服务，并计划长期持有。资金还将用于已有业务的改造。5 亿美元是融资额，并非已经完成的收购金额，也不能反映改造后的利润。

### 一家公司做了 32 份相同的自动化，谁来决定保留哪一份？

<a id="radar-every-ai-ambassadors"></a>

- 来源：Every / Natalia Quintero
- 来源渠道：Newsletter、博客
- 证据性质：观点推演
- 原始日期：2026-12-01
- 链接：https://every.to/p/what-ai-ambassadors-need-from-their-leaders
- 摘要：Every 的咨询团队曾在一家公司发现，同一种自动化有 32 个版本。他们建议先列出各部门的流程、负责人和最费时的步骤，让不同版本处理同一批真实任务，再比较结果，保留更可靠、便于其他团队复用的一套。推广前还要明确谁来检查异常。这是一次咨询经历，32 不是行业平均数。该系列由 Jira 赞助，文章称赞助方未参与编辑。

## 能力与证据

### DR Tulu 2 用模拟检索环境训练研究助手

<a id="radar-dr-tulu2-simulated-research"></a>

- 来源：Ai2 / AllenAI
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-12-01
- 链接：https://huggingface.co/blog/allenai/dr-tulu2
- 摘要：Ai2 发布 40 亿参数的 DR-Tulu2-4B 和 DR-Anything。后者把文档、问题、评分规则和容易分散注意力的网页放在本地，模型得练习改写检索词、打开全文并排除无关证据。团队报告，在实验中使用模拟环境，搜索 API 费用为 17.52 美元，直接检索网络则为 4,548 美元。这一项不是训练总成本。团队在十个基准中有九项领先所比较的开放研究助手，各系统可用的网页摘要工具并不一致。

<!-- radar-visual:dr-anything-environment -->
[![DR-Anything从水豚问题种子出发，经搜集事实、编写问题和评分项、扩展网页集，组成三部分本地训练环境](<https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/yxcwV102u-L9aGm0FXy6G.png>)](<https://cdn-uploads.huggingface.co/production/uploads/638e39b249de7ae552d977b5/yxcwV102u-L9aGm0FXy6G.png>)

*顺着四步箭头看：先搜集证据，再写问题和评分项，最后加入可能分散注意力的检索页；底部的文档集、BM25检索器、题目与验证器共同构成训练环境。35次搜索、20个评分项等数字只属于这一个水豚示例，不是所有任务的固定配置。 图片来源：[Ai2 / DR Tulu 2](https://huggingface.co/blog/allenai/dr-tulu2)。点击图片查看原尺寸。*
<!-- /radar-visual:dr-anything-environment -->

### NVIDIA 发布 Model Risk Bench，把风险和误拒问题一起看

<a id="radar-nvidia-model-risk-bench"></a>

- 来源：NVIDIA
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-01
- 链接：https://blogs.nvidia.com/blog/open-model-risk-management-framework/
- 摘要：NVIDIA 公布 Model Risk Bench，沿用与微软共同制定的风险分类和评估指引，涉及数据保护、人与 AI 互动、偏见等问题。独立机构 Artificial Analysis 另将其中部分方法用于自己的 Safety Index，首批聚焦网络安全和内容风险，同时测试危险请求和正常请求。两份评估各有范围；只统计拦下了多少危险请求，就看不出加强限制后还有多少正常工作能完成。

### DeepMind 发布 CellGemma，研究重点是细胞反应的差异

<a id="radar-cellgemma-cell-response"></a>

- 来源：Google DeepMind
- 来源渠道：官方、博客
- 证据性质：作者研究
- 原始日期：2026-12-01
- 链接：https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
- 摘要：Google DeepMind 发布研究模型 CellGemma，团队称训练数据覆盖超过 5.64 亿个细胞状态。它关注的不是所有细胞共有的平均变化，而是哪一类细胞的反应偏离平均水平。这能帮助研究人员判断哪些差异值得进一步研究。团队报告的是实验室里的概念验证，不能据此判断对患者的疗效或安全性。

### DeepMind 的引文核查把查书目和读原文分成两步

<a id="radar-deepmind-citation-checker"></a>

- 来源：Google DeepMind
- 来源渠道：官方、博客
- 证据性质：作者研究
- 原始日期：2026-12-01
- 链接：https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/
- 摘要：DeepMind 给 Antigravity 的科研文献插件加入 Citation Checker。它先核对参考文献是否真实存在、书目信息是否匹配，再检查被引原文能否支持文中的论断。团队用 17 篇论文中的 969 条参考文献评估第一项检查，其中 8 篇事先因可能有问题被选入。用 Gemini 4 Argon 标出书目异常时，精确率为 90.2%，召回率为 70.1%。这两项指标不衡量被引原文是否支持论断。

### T-Decision-1 给一组候选答案分配概率，分数该怎样读？

<a id="radar-t-decision-1-choice-models"></a>

- 来源：T-Tech
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-12-01
- 链接：https://huggingface.co/blog/t-tech/t-decision-1
- 摘要：T-Tech 发布五种规模的 T-Decision-1，从 8 亿到 270 亿参数。Choice 和 Score 支持 2 至 256 个选项或刻度。模型只在获准的答案标签之间分配概率，适合分类或排序。例如，把候选项从两项增至五项，同一个标签的概率就可能变化。它不会解释判断依据；把分数用于自动审批前，需要在自己的标注样本上检验这些概率与实际命中率是否一致。

## 构建与运行

### 同一个模型，多步任务成功率为什么有 19%、27.9% 和 52.8% 三个数？

<a id="radar-cuga-vakra-configurable-harness"></a>

- 来源：IBM Research / CUGA
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-12-01
- 链接：https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra
- 摘要：IBM 用同一款 GPT-OSS-120B 做 VAKRA 多步任务。CUGA 最初成功率为 19%，换作 LangGraph ReAct 参考实现是 27.9%。团队让 CUGA 每次调用一个工具、按实际返回决定下一步，先缩小相似接口的选择范围，再统一答案格式与重试条件，最终得到 52.8%。与初版 CUGA 相比增加 33.8 个百分点，与另一套参考实现相比则是 24.9 个百分点。各项只跑了一次，没法分清三项改动各贡献多少。

### Datasette 让大 CSV 分批入库，长整数和邮编不再被悄悄改写

<a id="radar-datasette-streaming-csv"></a>

- 来源：Simon Willison / Datasette
- 来源渠道：博客、GitHub
- 证据性质：项目说明
- 原始日期：2026-12-01
- 链接：https://simonwillison.net/2026/Dec/1/datasette-2/
- 摘要：整理模型评测数据时，样本编号缺一位，就可能把输出配错原题。[Datasette 1.0a46](https://github.com/simonw/datasette/releases/tag/1.0a46) 对大于 1 MB 的 CSV 和 TSV 改用浏览器流式解析、分批写入，也处理了 JavaScript 对 64 位整数的舍入和邮编开头的零丢失问题。导入前可预览前 100 行，程序用前 1,000 行推断类型。这仍是测试版，JSON 仍需一次读入，受 50 MB 限制。

### 模型文件名里的总参数、激活参数和量化精度，分别管什么？

<a id="radar-llm-filename-memory-budget"></a>

- 来源：Daily Dose of Data Science
- 来源渠道：Newsletter、博客
- 证据性质：作者说明
- 原始日期：2026-12-01
- 链接：https://blog.dailydoseofds.com/p/how-to-actually-read-an-llms-name
- 摘要：Ergo 每个 token 激活 550 亿个参数，为什么下载时还要看总参数量？Daily Dose of Data Science 用另一组模型的文件名拆开这几个概念。总参数量影响完整权重的存储规模，激活参数量更接近每步计算经过的部分。Q4 表示四比特量化这一类方法，实际文件还包含缩放因子和精度较高的部分；GGUF 则是文件格式。即使权重装得下，生成长文本仍需要给中间结果和上下文缓存留出内存。

<!-- radar-visual:llm-filename-layers -->
[![Qwen示例文件名以蓝色标出模型、紫色标出UD-Q4_K_M权重编码、棕色标出GGUF文件格式](<https://substack-post-media.s3.amazonaws.com/public/images/e524de5c-d5e7-48ed-a426-f25050f44fc1_1500x760.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/e524de5c-d5e7-48ed-a426-f25050f44fc1_1500x760.png>)

*三条括号分别回答“哪个模型”“权重怎样存储”“哪个文件格式”。同一模型可以有多种文件体积；GGUF不是量化精度，Q4也不等于所有权重恰好四比特，更不能仅凭文件体积估计运行所需总内存。 图片来源：[Daily Dose of Data Science](https://blog.dailydoseofds.com/p/how-to-actually-read-an-llms-name)。点击图片查看原尺寸。*
<!-- /radar-visual:llm-filename-layers -->

## 延伸阅读

### Gemini API 的旧模型名还在，背后运行的是谁？

<a id="radar-gemini-api-routes-pricing"></a>

- 主题：构建与运行
- 来源：Google AI Studio
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-01
- 精确时刻：未确认
- 观察日期：2026-12-02
- 链接：https://aistudio.google.com/docs/changelog#12-01-2026
- 摘要：Google 在 12 月 1 日的更新记录中写明，Gemini API 里原本发往 2.5 Pro 的请求已转到 3.8 Flash，2.5 Flash 则转到 3.5 Flash-Lite，均按接收请求的模型计费。另一次切换定在 12 月 15 日：Argon 请求将转给 Carbon。两者的标准费率相同，每百万输入与输出 token 分别为 4 和 20 美元。但 Carbon 解复杂题时可能多用推理 token。复查迁移成本时，除了单价，还要看每次请求实际使用的输出量和响应时间。

### Pinterest 怎样把大模型的判断交给低延迟的搜索服务

<a id="radar-pinterest-search-teacher-student"></a>

- 主题：产品与真实采用
- 来源：ByteByteGo / Pinterest Engineering
- 来源渠道：Newsletter、博客、论文
- 证据性质：作者说明
- 原始日期：2026-12-01
- 链接：https://blog.bytebytego.com/p/how-pinterest-built-llm-powered-search
- 摘要：12 月 1 日的 ByteByteGo 教程重访了 Pinterest 的[研究论文](https://arxiv.org/abs/2410.17152)和[工程实践](https://medium.com/pinterest-engineering/improving-pinterest-search-relevance-using-large-language-models-4cd938d4e892)。教师模型离线读取搜索词、图片说明等信息，给出五级相关性的概率分布。团队用约 3,000 万个这样的标签训练轻量模型，由它在线排序，避免每次搜索都调用教师模型。原团队报告排序指标 nDCG@20 提升 2.18%。这是 2024 年论文和 2025 年工程文章中的旧实验，重读的价值在于看清模型成本被放到了哪一步。

<!-- radar-visual:pinterest-online-student -->
[![Pin特征、查询特征和文本匹配统计进入嵌入层与MLP，输出五级相关性，并与离线LLM教师预测计算损失](<https://substack-post-media.s3.amazonaws.com/public/images/e65844f3-bf2a-495b-b2db-80971c5b0728_2662x1408.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/e65844f3-bf2a-495b-b2db-80971c5b0728_2662x1408.png>)

*从下往上看，在线学生把Pin、查询和二者匹配特征合成五级相关性分；右侧教师提供训练目标，交叉熵连接的是训练中的两组分布。它不表示每次在线搜索都调用大模型，也不是2026年新上线系统的测量图。 图片来源：[ByteByteGo / Pinterest](https://blog.bytebytego.com/p/how-pinterest-built-llm-powered-search)。点击图片查看原尺寸。*
<!-- /radar-visual:pinterest-online-student -->

### Gemini 4 团队谈评估：测试通过的补丁，工程师愿意合并吗？

<a id="radar-gemini4-posttraining-interview"></a>

- 主题：能力与证据
- 来源：Latent Space / Google DeepMind
- 来源渠道：播客
- 证据性质：观点推演
- 原始日期：2026-12-01
- 链接：https://latent.space/p/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero/
- 摘要：Latent Space 12 月 1 日发布的访谈里，DeepMind 团队把评估拆成能力、行为和可用性。以代码为例，测试是否通过只覆盖第一层；还要看智能体有没有反复调用工具、能否在给定时间内完成，以及工程师最终愿不愿合并。节目在 AI Engineer CODE 预录，录制时 Neon 尚未发布。Jira 赞助节目，DeepMind 也赞助了会议。这是开发团队的评估思路，不能当作新模型的独立测试。

### Python 类型检查器 ty 1.0：怎样在旧项目中逐步启用检查

<a id="radar-ty-python-stable"></a>

- 主题：构建与运行
- 来源：Astral
- 来源渠道：博客
- 证据性质：项目说明
- 原始日期：2026-12-01
- 精确时刻：未确认
- 观察日期：2026-12-02
- 链接：https://astral.sh/blog/ty-1.0
- 摘要：Astral 发布了用 Rust 开发的 Python 类型检查器和语言服务器 ty 1.0。对大型项目尤其有用的是迁移基线：先记录已有问题，让团队优先处理此后新增的错误。OpenAI 报告，迁移后其中位检查速度提高到原来的 24 倍，峰值内存降低 73%。这是该公司数百万行 Python 代码的内部结果，不能套用到每个仓库。发布页注明 12 月 1 日，未列具体时刻。

### 格密码的新数学结果，离实际参数还有多远？

<a id="radar-lattice-cryptography-formalization"></a>

- 主题：产业与治理
- 来源：Anthropic / Cryptography Incident Review Group
- 来源渠道：GitHub、博客
- 证据性质：作者研究
- 原始日期：2026-11-30
- 精确时刻：未确认
- 观察日期：2026-12-02
- 链接：https://cirg.org/statements/1/
- 摘要：密码事件评估组织 CIRG 在 11 月 30 日评估了 Anthropic 围绕格问题公布的研究。新的数学结果改变了特定条件下，问题规模变大时所需计算量的增长方式。不过 CIRG 判断，在当前 ML-KEM 和 ML-DSA 采用的参数下，所需资源仍远超现有不可行的方法，不能据此中止后量子迁移。[形式化证明材料](https://github.com/anthropics/formal-math/tree/main/lattices)还列出了已证明的陈述与论文表述间的差异。读这份评估，关键是分清理论趋势、证明范围和现实风险。
