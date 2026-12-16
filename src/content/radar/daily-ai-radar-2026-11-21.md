---
title: "AI 雷达日报：2026-11-21"
date: 2026-11-21
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: false
tags: []
description: "Anthropic 公开发行与私募的实际交割金额，日本零售试验，以及文档抽取的人工核查线索。"
coverImage: /images/radar/daily-ai-radar-2026-11-21-infographic.webp
---

回溯补编｜本期覆盖 2026 年 11 月 20 日 12:00 至 21 日 12:00（日本时间）。延伸阅读单列，不计入当日新事件。

## 本期重点

- [Anthropic 公布交割结果：公开发行、老股和私募如何拆分](#radar-anthropic-ipo-close)
- [全家与富士通用门店试验检验 AI 的分析](#radar-familymart-causal-pilot)
- [Textract 抽取字段，也标出对应原文供复核](#radar-textract-insights-ga)

## 产业与治理

### Anthropic 完成交割，1,195 亿美元不全是公司的 IPO 收入

<a id="radar-anthropic-ipo-close"></a>

- 来源：Anthropic
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-20
- 链接：https://www.anthropic.com/news/ipo-close
- 摘要：Anthropic 确认承销商全额增购 1.47 亿股，公开发行合计 11.27 亿股，发行价仍为每股 83 美元。公开发行总额约 935 亿美元，其中约 916 亿归公司，其余归出售股份的原股东。另有约 260 亿美元来自面向七家企业的同步私募。两项合计约 1,195 亿美元，既包含老股出售，也没有扣除承销折扣和费用，不能全算作公司净融资。

### OpenAI 用请求级与活动级防线对抗未授权蒸馏

<a id="radar-adversarial-distillation"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-20
- 链接：https://openai.com/index/combatting-adversarial-distillation
- 摘要：OpenAI 公布的防御组合包括对抗训练、输入与输出分类器、工具调用参数检查、推理与会话历史绑定，以及对协调账号网络的调查、处置和跨供应商情报共享。其内部自适应评估称，提取先前请求受保护推理的平均攻击成功率，从使用原有防护的 GPT-6 Astra 的 54.0%，降至使用更新防护的 GPT-6.2 Astra 的 0.2%。这同时涉及模型版本与防护变化，仍是厂商内部测量，不能当作单独防护措施的独立效果；公开说明没有披露可复用的攻击细节。

## 产品与真实采用

### 全家和富士通试验：顾客买下环保内衣，究竟受什么影响？

<a id="radar-familymart-causal-pilot"></a>

- 来源：富士通
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-20
- 链接：https://prtimes.jp/main/html/rd/p/000000641.000093942.html
- 摘要：富士通与全家将在日本的「ファミマ!!」门店测试，怎样展示商品的环保信息才会改变购买行为。双方先用因果 AI 分析销售记录和会员应用问卷，考察价格、功能和宣传方式等因素，再到门店验证促销方案。项目从 2026 年 11 月持续至 2027 年 2 月。此时能看到的是试验设计，不能把商品本身的减排比例写成 AI 带来的销量增幅。

<!-- radar-visual:fujitsu-causal -->
[![已有数据推导的关系图与语言模型补出的中间因素](<https://prcdn.freetls.fastly.net/release_image/93942/641/93942-641-cf8cd9f2439347d747c70c05e9997523-3077x1093.jpg>)](<https://prcdn.freetls.fastly.net/release_image/93942/641/93942-641-cf8cd9f2439347d747c70c05e9997523-3077x1093.jpg>)

*右图从 a 到 d 的实线旁，多了一条经过 h 和 i 的紫色虚线。它表示模型提出的可能解释，是否真的影响购买还要另找证据。 图片来源：[富士通](https://prtimes.jp/main/html/rd/p/000000641.000093942.html)。点击图片查看原尺寸。*
<!-- /radar-visual:fujitsu-causal -->

### 乐天调查：企划岗位的 AI 使用率，和使用者的感受要分开

<a id="radar-rakuten-planning-ai"></a>

- 来源：楽天インサイト
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-11-20
- 链接：https://corp.rakuten.co.jp/news/press/2026/1120_01.html
- 摘要：乐天 Insight 在 7 月调查了日本 994 名企划人员，其中 63.1% 表示积极或部分采用 AI。再问有过 AI 使用经验的 775 人，67.0% 认为企划质量或创意广度有所改善。前一个问题问的是现在用不用，后一个问的是用过的人怎么看。两者的分母不同，也没有通过盲评测量方案质量。

<!-- radar-visual:planning-ai-survey -->
[![994 名受访者在企划工作中使用 AI 的程度和年龄分布](<https://corp.rakuten.co.jp/news/assets/img/press/2026_press_jp/1120_01/%E2%91%A0%E4%BC%81%E7%94%BB%E6%A5%AD%E5%8B%99%E3%81%AB%E3%81%91%E3%82%8BAI%E3%81%AE%E6%B4%BB%E7%94%A8%E7%8A%B6%E6%B3%81.jpg>)](<https://corp.rakuten.co.jp/news/assets/img/press/2026_press_jp/1120_01/%E2%91%A0%E4%BC%81%E7%94%BB%E6%A5%AD%E5%8B%99%E3%81%AB%E3%81%91%E3%82%8BAI%E3%81%AE%E6%B4%BB%E7%94%A8%E7%8A%B6%E6%B3%81.jpg>)

*首行的 63.1% 来自深蓝色的积极使用者（29.1%）与蓝色的部分使用者（34.0%）。仅仅试过的 12.4% 没有算进去，这一行也没有衡量效率提升。 图片来源：[楽天インサイト](https://corp.rakuten.co.jp/news/press/2026/1120_01.html)。点击图片查看原尺寸。*
<!-- /radar-visual:planning-ai-survey -->

## 能力与证据

### GRH 候选证明进入公开审阅，而非已经证实

<a id="radar-grh-draft-review"></a>

- 来源：Ravi Vakil
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-20
- 链接：https://math216.wordpress.com/2026/11/20/hurried-announcement-alessandro-masullo-grh/
- 摘要：Ravi Vakil 于 11 月 20 日 18:18（UTC）公开 Alessandro Maria Masullo 的广义黎曼猜想候选证明。他说，草稿由人类独立写成，Brian Conrad 已审阅数月，反馈仍在写入。Vakil 希望数学界检查论证、尝试形式化并填补缺口。公开征求检查不等于证明成立。

同一时段另有一份[Levent Alpöge 本人的声明](https://alpo.ge/remark.pdf)。他称自己与 Claude 合作提出了黎曼猜想的证明并做了形式化。这和 Masullo 的草稿是两套不同的论证。作者声称完成形式化，仍需他人检查写入验证器的命题是否对应原猜想。

补编注：Vakil 标为“约八小时后”的追记提到，有人借助不同 AI 模型发现论证中的问题，他本人不为策略的正确性背书。追记时刻不能精确定位，未将它计作截稿前进展。

## 构建与运行

### Textract 在单次异步请求中拆分文件、分类并提取字段

<a id="radar-textract-insights-ga"></a>

- 来源：AWS
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-20
- 链接：https://aws.amazon.com/about-aws/whats-new/2026/11/textract-insights-ga/
- 摘要：AWS 在美国弗吉尼亚北部和俄勒冈两个区域正式提供 Textract Insights。混合文件可在一次异步请求中拆成子文档，按预设字段模板分类和提取。每个字段带置信度及其在原页的位置。处理发票时，比起只给出金额，复核人员可以直接回到对应位置检查。哪些值能自动放行，仍取决于业务允许的误差。

### AWS DevOps Agent 可以运行团队已有的排查脚本

<a id="radar-devops-agent-scripts"></a>

- 来源：AWS
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-20
- 链接：https://aws.amazon.com/about-aws/whats-new/2026/11/aws-devops-agent-adds-agent-sandboxes/
- 摘要：AWS DevOps Agent 新增沙箱。团队可以把已有的诊断脚本放进技能包，交给代理直接运行，也可以让代理为临时问题编写脚本。以排查延迟为例，前者能反复按同一口径统计，后者便于临时关联几段日志。审查结果时要先分清是哪一种：能运行脚本，不代表新写的统计方式已被团队验证。

### 形式验证的关键不是多跑测试，而是先写清需求

<a id="radar-formal-verification"></a>

- 来源：Latent.Space / Richard MacManus
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-11-20
- 链接：https://latent.space/p/formal-verification/
- 摘要：Latent.Space 采访 &Truth 联合创始人 Clark Barrett，并梳理 Lean、SMT/cvc5 与多家验证工具。核心差异是：测试只能发现已触达的问题，形式证明则检查实现是否满足明确规格；AI 可协助构造证明，证明助手负责逐步核验。文章是产业访谈和厂商说明，不是独立测评，也不能保证错误需求自动变正确；实际瓶颈转向规格表达、证明成本与适用范围。

## 延伸阅读

### Inkling 2 Mini 用循环层压缩本地多模态模型

<a id="radar-inkling-2-mini"></a>

- 主题：能力与证据
- 来源：Thinking Machines Lab
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-20
- 链接：https://huggingface.co/thinkingmachines/Inkling-2-Mini
- 摘要：模型卡把 Inkling 2 Mini 定义为 26.4B 总参数、3.4B 激活参数的多模态 MoE：24 个物理层中，中间 12 层共享权重循环三次，形成每 token 48 次层应用和约 5.4B 有效激活参数。页面只给出 11 月 20 日，精确发布时刻未确认。发布方还提示循环会增加计算量，本地运行速度取决于新近适配的运行时与硬件，激活参数量不能单独代表实际推理成本。

### Harness adapter 把强化学习放回真实 agent 运行环

<a id="radar-harness-adapters"></a>

- 主题：构建与运行
- 来源：Hugging Face
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-11-20
- 链接：https://huggingface.co/blog/harness-adapters-at-scale
- 摘要：Hugging Face 团队在 Pi、OpenCode、Hermes Agent 的真实运行环内，用 AsyncGRPOTrainer 为 Qwen3.8-27B 训练专用 LoRA，并用 verifier、错误答案控制和难度筛选构造任务。对应 harness、thinking 开关和基准分布内，专用 adapter 提升通过率并减少工具调用；但跨环境只部分迁移，300 个 AutomationBench 分布外任务多数接近基线，不能泛化成所有 agent 都更省成本。页面只标注 11 月 20 日，精确发布时刻未确认。

<!-- radar-visual:adapter-difficulty -->
[![每题尝试四次或八次时，按解出次数统计的任务分布](<https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/images/difficulty-check.png>)](<https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/images/difficulty-check.png>)

*绿色柱表示有时能解出、有时会失败的题。左边四次尝试组筛出 113 道，右边八次组筛出 58 道；两组题目总数不同，不能据此判断多试几次会让表现变差。 图片来源：[Hugging Face](https://huggingface.co/blog/harness-adapters-at-scale)。点击图片查看原尺寸。*
<!-- /radar-visual:adapter-difficulty -->

### e-means 用小批量 EMA 更新提高每轮数据扫描的利用率

<a id="radar-e-means-explainer"></a>

- 主题：能力与证据
- 来源：Daily Dose of Data Science / Avi Chawla
- 来源渠道：Newsletter、论文
- 证据性质：观点推演
- 原始日期：2026-11-20
- 链接：https://blog.dailydoseofds.com/p/k-means-vs-e-means-clearly-explained
- 摘要：Daily Dose 于 11 月 20 日重新讲解 11 月 6 日提交的 e-means 论文：算法按小批量更新指数移动平均质心，采用预定衰减与批量缩放规则，并定期拆分拥挤簇来复活空簇。论文报告在其嵌入数据集、GPU 实现和目标 loss 下取得 10–45 倍墙钟加速；解说日期不改变原研究日期，也不能简化成任意数据、硬件和聚类规模都能提速 45 倍。

另见 [e-means 的论文原文](https://arxiv.org/abs/2611.09501)。

### SIM 为 harness 优化器保存“为何这样改”的历史

<a id="radar-sim-memory"></a>

- 主题：构建与运行
- 来源：Self-Improvement Memory Enables Continual Recursive Self-Improvement
- 来源渠道：论文
- 证据性质：作者研究
- 原始日期：2026-11-13
- 链接：https://arxiv.org/abs/2611.18856
- 摘要：与 harness adapter 一起阅读，这篇旧研究有助于区分单次训练得到的适配，与跨轮优化继承的经验。论文摘要提出 Self-Improvement Memory：按反复出现的 harness 问题组织编辑，记录修改理由、预期与实际结果、模型和评测上下文，供后续优化继续使用。它服务的是 harness 优化器，不是执行任务的 agent 记忆；据摘要，在代码任务的十次独立初始运行后，作者分别配对比较两种继续优化的方式，使用 SIM 的最终得分平均比仅继承 harness 高 2.36 分。摘要细节仍不足以判断跨任务普适性，不能视为普遍结论。
