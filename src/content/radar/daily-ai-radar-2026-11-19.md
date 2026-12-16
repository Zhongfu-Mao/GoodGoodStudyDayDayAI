---
title: "AI 雷达日报：2026-11-19"
date: 2026-11-19
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: false
tags: []
description: "Anthropic 公布发行价，微软与英特尔细分 Azure 供应合作，Gemini 4 Neon 公布缓存定价。"
coverImage: /images/radar/daily-ai-radar-2026-11-19-infographic.webp
---

回溯补编｜本期覆盖 2026 年 11 月 18 日 12:00 至 19 日 12:00（日本时间）。延伸阅读单列，不计入当日新事件。

## 本期重点

- [Anthropic 每股定价 83 美元，出售老股的收入不归公司](#radar-anthropic-ipo-price)
- [Azure 自研芯片选英特尔封装，多年 CPU 供应另有约定](#radar-azure-intel-packaging)
- [Gemini 4 Neon：95% 折扣指已缓存输入](#radar-gemini-neon-pricing)

## 产业与治理

### Anthropic 把发行价定为每股 83 美元，基础发行 9.8 亿股

<a id="radar-anthropic-ipo-price"></a>

- 来源：Anthropic
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-18
- 链接：https://www.anthropic.com/news/anthropic-prices-initial-public-offering
- 摘要：Anthropic 公布 A 类普通股发行价为每股 83 美元。基础发行的 9.8 亿股里，约 9 亿 5,635 万股由公司发行，另有约 2,365 万股由原股东出售，这部分款项不进入公司。承销商另有权增购最多 1.47 亿股。按当时安排，股票拟于美国时间 11 月 19 日以 ANT 在纳斯达克开始交易，交割仍有前提条件。

### 微软为 Azure 自研芯片选用英特尔封装，同时锁定多年处理器供应

<a id="radar-azure-intel-packaging"></a>

- 来源：Intel／Microsoft
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-18
- 链接：https://www.intel.com/content/www/us/en/newsroom/news/corporate/microsoft-azure-infrastructure-collaboration.html
- 摘要：英特尔与微软公开了两项不同的安排。其一，微软将为 Azure 自研芯片采用英特尔的 EMIB 先进封装，把多个芯片单元连接起来。其二，双方约定多年期至强处理器供应能力，包含下一代服务器处理器。前者是封装技术的选择，不能据此推断英特尔也拿到了整颗芯片的晶圆制造订单；公告也没有给出交付量。

另见[微软公告](https://news.microsoft.com/source/2026/11/18/microsoft-and-intel-deepen-collaboration-to-deliver-differentiated-azure-infrastructure/)。微软网页的日期与英特尔公告同为 11 月 18 日，正文电头写作 17 日；这里用双方公布日期，不推断签约时间。

### 腾讯三季度自由现金流净流出 691 亿元，算力预付款影响有多大？

<a id="radar-tencent-compute-prepayments"></a>

- 来源：腾讯控股
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-18
- 链接：https://www1.hkexnews.hk/listedco/listconews/sehk/2026/1118/2026111800448.pdf
- 摘要：腾讯在三季报中披露，当季经营活动现金净流入 26 亿元人民币。扣除 651 亿元资本开支付款、46 亿元媒体内容付款和 20 亿元租赁负债付款后，自由现金流为负 691 亿元。经营活动现金流已包含为混元模型升级、WorkBuddy 推理和云服务等预付的算力采购款。公司估算，若剔除这笔预付，自由现金流会是正 169 亿元。这个假设值不能替代当季实际发生的净流出。

### Meta 说明网页抓取条款如何重议，原提案仍暂停

<a id="radar-meta-publisher-consultation"></a>

- 来源：Meta
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-18
- 链接：https://about.fb.com/news/2026/11/our-approach-to-updating-our-commercial-terms-of-service/
- 摘要：出版商质疑拟议的商业服务条款将如何适用于网页爬虫后，Meta 已暂停原先的更新。这次公布的是重新协商的步骤：先听取出版商和行业组织的意见、改写条款，预计 2027 年初再向出版商和监管方征求反馈。对内容提供者而言，协商时间表还不是一套已经生效的新授权条件。

## 能力与证据

### Gemini 4 Neon：百万上下文和缓存折扣说的是两件事

<a id="radar-gemini-neon-pricing"></a>

- 来源：Google
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-18
- 链接：https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
- 摘要：Google 于 11 月 18 日开始分批推出 Gemini 4 Neon。开发者可通过 Gemini API 付费层接入，个人用户中的 Google AI Pro 和 Ultra 订阅者可在 Gemini 应用中选择该模型。上下文窗口为 100 万 token。按发布时单价，每百万 token 的普通输入为 3 美元，已缓存输入为 0.15 美元，输出为 15 美元。所谓节省 95%，比的是已缓存输入与普通输入。即使反复询问同一份长文档，也不能把这项折扣套到新增问题和每次生成的答案上。

<!-- radar-visual:neon-pricing -->
[![Gemini 4 三款模型的对照表，蓝框标出 Neon](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-4-neon__comparison-graphi.width-1200.format-webp.webp>)](<https://storage.googleapis.com/gweb-uniblog-publish-prod/images/gemini-4-neon__comparison-graphi.width-1200.format-webp.webp>)

*中间蓝框的 Price 一行按每百万 token 分列输入和输出，Neon 分别是 3 美元和 15 美元。不能把这两个数当成缓存命中前后的价格。 图片来源：[Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)。点击图片查看原尺寸。*
<!-- /radar-visual:neon-pricing -->

### DaisyRose‑27B：用长任务后训练，推理窗口仍为 256K

<a id="radar-daisyrose-long-horizon"></a>

- 来源：RadixArk
- 来源渠道：博客
- 证据性质：官方宣称
- 原始日期：2026-11-18
- 链接：https://www.radixark.com/blog/daisyrose-27b
- 摘要：RadixArk 在 Qwen3.8‑27B 上用 Miles 进行强化学习，发布 DaisyRose‑27B 的多种精度权重。训练会话可通过摘要跨越多段轨迹，最长达到百万 token，但模型保留的原生上下文窗口是 256K，不能把两者混同。团队报告 Terminal‑Bench 4.1 的 pass@1 从基座的 5.6% 升至 12.0%；成绩取 BF16 与 FP8 运行中较高者，不是外部独立复测。

补充：[开发团队对原生上下文长度和评分方法的说明](https://huggingface.co/blog/RadixArk/daisyrose-27b-pushing-the-frontier-of-post-trainin)。

### 微调耗时：评测和保存开销，不能只用 FLOPs 估计

<a id="radar-finetuning-duration-overheads"></a>

- 来源：Dharma-AI
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-11-18
- 链接：https://huggingface.co/blog/Dharma-AI/predicting-fine-tuning-time
- 摘要：作者用共享 H200 集群的 272 次监督微调记录，预测从分配 GPU 到任务完成的耗时，不包括排队时间。除模型和训练量，输入还包含评测频率、保存策略等派生特征。文中五折交叉验证的 CatBoost 平均绝对误差为 1.71 小时；这是单一生产环境的论文预告，不能直接套到其他 GPU、强化学习或稀少的超长任务。

<!-- radar-visual:tuning-importance -->
[![微调耗时预测中各项特征的重要性排名](<https://cdn-uploads.huggingface.co/production/uploads/6a725daa5ca641a21ab61956/MHyGZSFJZ6HXmwAUCTAnF.png>)](<https://cdn-uploads.huggingface.co/production/uploads/6a725daa5ca641a21ab61956/MHyGZSFJZ6HXmwAUCTAnF.png>)

*最上面两条分别是评测样本数和可训练参数量。横轴表示各轮交叉验证的平均特征重要性，不能用条形长度推算评测占了多少训练时间。 图片来源：[Dharma-AI](https://huggingface.co/blog/Dharma-AI/predicting-fine-tuning-time)。点击图片查看原尺寸。*
<!-- /radar-visual:tuning-importance -->

### OpenAI 研究加速报告：使用强度、过程和结果要分开看

<a id="radar-research-acceleration-measures"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-11-18
- 链接：https://openai.com/index/research-acceleration-jagged-frontier/
- 摘要：报告分别记录代理运行投入、研究人员的工作方式和能力进展指标。代理运行时长、代码改动或实验数量增加，不自动证明研究进展以相同比例加速；不同研究任务的可委派程度也不一致。文中混合内部记录、模型判读、调查和访谈，属于机构自报的局部观察，不是随机对照实验，也不是已经实现完全自主递归改进的证据。

## 产品与真实采用

### IBM 时间序列模型：通过 Flink SQL，把预测接到实时数据

<a id="radar-ibm-streamhouse-timeseries"></a>

- 来源：IBM Research
- 来源渠道：博客
- 证据性质：官方宣称
- 原始日期：2026-11-18
- 链接：https://huggingface.co/blog/ibm-research/time-series-powered-streamhouse
- 摘要：IBM 介绍与 Confluent 的集成，让时间序列预测与异常检测通过 Flink 内置函数在云端或本地运行，模型可使用 CPU。预测随后还要与库存、业务规则和人工判断结合，才形成操作。文章中的制造、零售等流程是说明性场景，部分图明确使用模拟数据，不能把它们当成真实客户已实现的收益或自动决策成果。

<!-- radar-visual:streamhouse-time -->
[![同一笔支付事件经过流式预测和批量评分的两条路径](<https://cdn-uploads.huggingface.co/production/uploads/64e8143f6de557454220921e/Rcda03VYTPUiq9sh5zW1B.webp>)](<https://cdn-uploads.huggingface.co/production/uploads/64e8143f6de557454220921e/Rcda03VYTPUiq9sh5zW1B.webp>)

*上方蓝色路径把支付事件和最新客户记录合并，随即用 Flink 和 Granite 预测；下方灰色路径要等数据复制、特征加工和批次运行。图中的时间差用于说明等待发生在哪里，不是延迟承诺。 图片来源：[IBM Research / Confluent](https://huggingface.co/blog/ibm-research/time-series-powered-streamhouse)。点击图片查看原尺寸。*
<!-- /radar-visual:streamhouse-time -->

### 住友生命：管理者先使用，再把 AI 纳入提案流程

<a id="radar-sumitomo-adoption-workflow"></a>

- 来源：OpenAI／住友生命
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-18
- 链接：https://openai.com/business/customer-stories/sumitomo-life/
- 摘要：案例介绍住友生命从试点转向 ChatGPT Enterprise，用于资料研究、分析代码草拟和管理层提案，规划团队仍结合一手信息作判断。文中 ROI 来自员工自报节省时间的估算；高频使用者的结果不能代表全部员工，更不能解释成经审计的利润增长。核保和理赔等专业用途仍是后续探索，不是已全面部署。

### Gemini 进入低内存 Android：应用适配，不是手机端模型的新发布

<a id="radar-gemini-lower-memory-android"></a>

- 来源：Google
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-18
- 链接：https://blog.google/innovation-and-ai/products/gemini-app/gemini-lower-memory-devices/
- 摘要：Google 宣布 Gemini 应用支持符合条件的 Android Go 设备，介绍 Gemini Live、相机交互与图像生成功能。公告把变化归于应用架构适配低内存硬件，没有说在这些手机上离线运行一个新的小模型；设备资格和功能可用性仍需按实际支持范围判断。

## 构建与运行

### SageMaker 可以跨区调度推理，先要备好其他区域的端点

<a id="radar-sagemaker-regional-routing"></a>

- 来源：AWS
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-18
- 链接：https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-cross-region-routing/
- 摘要：AWS 给 SageMaker AI 增加跨区域推理路由。开发者先把已部署的端点注册到路由器；本地错误增多时，新请求转到其他区域的健康端点，本地恢复后流量逐步切回。资源所有者可以限制跨区流量，为本地请求保留容量。这一功能不用重建模型，但不自动提供备用算力；路由本身不另收费，端点和监控仍按各自费率计费。

### Codex 沙箱：限制现有环境中的命令，而非另造一台开发机

<a id="radar-codex-sandbox-boundaries"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：作者说明
- 原始日期：2026-11-18
- 链接：https://openai.com/index/inside-the-codex-sandbox/
- 摘要：官方解释 Codex 用各操作系统的设施，限制在原开发环境执行的命令。典型 workspace 配置允许工作区写入，但保护特定配置目录，并默认限制网络；读取范围可比工作区更广。它不是容器式全环境隔离，也不等于所有连接器或宿主程序都受同一层保护。实际边界仍由所选权限配置和具体工具执行路径决定。

### LangSmith：按 PR 归因成本，调查和审阅另记

<a id="radar-langsmith-cost-outcomes"></a>

- 来源：LangChain
- 来源渠道：博客
- 证据性质：官方宣称
- 原始日期：2026-11-18
- 链接：https://www.langchain.com/blog/langsmith-coding-agents-roi
- 摘要：LangSmith Cloud 的公开测试功能把编码代理 trace 的花费归到其参与的 PR，支持一个会话对应多个 PR、一个 PR 对应多个会话。看板区分打开、关闭和合并状态，没有形成 PR 的调查或代码审阅则留在未归因花费中，并可回看会话。每个合并 PR 的成本是分析入口，不等于净投资回报，也不能把未归因支出一律叫作浪费。

## 延伸阅读

### Redis Iris 演示：复用处理步骤，不缓存已经过时的退款状态

<a id="radar-iris-playbook-live-state"></a>

- 主题：构建与运行
- 来源：Daily Dose of Data Science
- 来源渠道：Newsletter
- 证据性质：作者说明
- 原始日期：2026-11-19
- 链接：https://blog.dailydoseofds.com/p/gpu-architecture-clearly-explained
- 摘要：该期与 Redis 合作的演示先询问退款，再更新状态并换一种说法提问。语义答案缓存命中了旧结果；Iris 路径复用的是处理步骤，再读取当时的数据并回答。这个两轮小示例说明“复用程序”与“复用答案”的差别，不证明所有查询都无须重新推理，也不构成普遍速度、准确率或 token 节省评测。

### 《The Silent Consensus》：把可撤销权限和人的责任放进制度讨论

<a id="radar-silent-consensus-human-authority"></a>

- 主题：产业与治理
- 来源：OpenAI／Dean Ball
- 来源渠道：博客
- 证据性质：观点推演
- 原始日期：2026-11-18
- 链接：https://openai.com/index/the-silent-consensus/
- 摘要：这篇改编自讲座的文章讨论，即使每一步技术选择看似合理，累积结果也可能削弱人的实际决定权。作者提出让代理权限可理解、行为可审计、授权可撤销，并将人的责任与代理行为关联。文首明确这是作者观点，不代表 OpenAI 全体立场；它是制度主张，不是新法律、已实现的产品功能或实验结论。

### AI 评估的三个缺口：理解数据、写清要求、检验泛化

<a id="radar-evals-three-gulfs"></a>

- 主题：构建与运行
- 来源：ByteByteGo／Hamel Husain、Shreya Shankar
- 来源渠道：Newsletter
- 证据性质：作者说明
- 原始日期：2026-11-18
- 链接：https://blog.bytebytego.com/p/evals-for-ai-engineers
- 摘要：这篇书摘用“三个缺口”解释应用开发：先理解真实输入，再把目标写成明确要求，最后验证模型在新样本上能否持续做到。示例中的邮件摘要问题，可能来自需求模糊或覆盖不足，不能一律归咎于模型能力。它是评估方法的介绍，不是一个新的自动评分器；文章开头的赞助内容与书摘本体应分开理解。

### CodeRabbit 访谈：检验计划和发布结果，不只数 PR

<a id="radar-software-factory-review-layers"></a>

- 主题：构建与运行
- 来源：The Pragmatic Engineer／Gergely Orosz
- 来源渠道：Newsletter、播客
- 证据性质：观点推演
- 原始日期：2026-11-18
- 链接：https://newsletter.pragmaticengineer.com/p/software-factories-and-code-reviews
- 摘要：Harjot Gill 介绍 CodeRabbit 把代理产出接到形式方法、确定性模拟测试、开发环境和渐进发布等反馈环节，并主张人更多审计划和最终结果。主持人也指出，靠新 AI 产品扩大业务的开发工具公司，不代表预算与客户需求固定的企业。访谈中的 PR 数量和支出不是生产力的统一标尺，也不是取消人工责任的理由。
