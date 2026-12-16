---
title: "AI 雷达日报：2026-11-30"
date: 2026-11-30
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-30-infographic.webp
---

覆盖窗口：2026-11-29 12:00 至 2026-11-30 12:00（日本时间，起点不含、终点含）。MeMo 的本期材料是新教程，原论文发表于 2026 年 5 月。

## 本期重点

- [购物助手可以结账，谁来确认商品和总额？](#radar-agentcore-payment-consent)
- [Rocket 计划年底停服，用户除了代码还要带走什么？](#radar-rocket-planned-closure)
- [SageMaker 让新旧模型同场比较，部署后继续检查质量](#radar-sagemaker-model-criteria)

## 产品与真实采用

### AI 编程平台 Rocket 计划年底停服，提醒用户事先导出代码和数据

<a id="radar-rocket-planned-closure"></a>

- 来源：TechCrunch / Jagmeet Singh
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-11-29
- 链接：https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/
- 摘要：TechCrunch 11 月 29 日报道，印度 AI 编程平台 Rocket 已停止接受新的购买，通知用户将在 12 月 31 日关闭，并提醒他们提前下载自己的代码和数据。对把应用留在托管平台上的团队，拿到代码只是第一步，还要确认数据能否一并取回、应用能否在别的环境重新运行。公司发言人称计划中的融资未能继续。有关财务数据的报道受到公司质疑，不能当作已经查明的停服原因。报道时停服仍是计划，并非服务已经关闭。

### AgentCore 把结账放进购物对话，每次收费仍须确认商品和总额

<a id="radar-agentcore-payment-consent"></a>

- 来源：Amazon Web Services
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-29
- 链接：https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-payments-agentic-e-commerce/
- 摘要：AWS 为商家自己的购物助手接入了 Stripe、PayPal 和 Amazon Pay。买家不必跳出对话，但每笔收费都要批准具体商品和总额。AgentCore 留下代理无法改动的签名记录，支付表单由支付服务商提供，卡和钱包资料不经过助手。商家可以设消费上限，仍然是交易中的销售方，继续处理欺诈和争议。首批区域为美国弗吉尼亚北部、俄亥俄、俄勒冈和欧洲的爱尔兰、巴黎，不包括东京。

### Quick 可以把业务需求交给 Kiro，点数在同一账户和区域内共享

<a id="radar-quick-kiro-brief"></a>

- 来源：Amazon Web Services
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-30
- 链接：https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-kiro-integration-shared-license/
- 摘要：AWS 公布 Quick 与 Kiro 的集成预览。运营人员在 Quick 桌面端查明报表缺了什么，可以把调查结果整理成任务说明，在同一台电脑上启动 Kiro。超出既有权限的动作仍需审批。共享许可下，每个每月 20 美元的 Kiro 席位为同一 AWS 账户、同一区域的公共池增加每月 500 点，管理员另设用量上限。首批面向使用 IAM Identity Center 的 Quick 新客户和已用 Kiro 点数池的客户，预告区域为弗吉尼亚北部和法兰克福，需由管理员申请试用。

## 能力与证据

### SageMaker AI optimizer 把现用模型也放回候选名单，上线后继续抽查

<a id="radar-sagemaker-model-criteria"></a>

- 来源：Amazon Web Services
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-29
- 链接：https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-ai-optimizer-agent-guided/
- 摘要：换模型之前，先让现在的模型与替代方案一起做同一套题。AWS 的 SageMaker AI optimizer 从业务需求整理出质量、延迟和成本标准，为候选模型排序。没有一款达标时，它会列出改提示、微调等路径及费用比较，由使用者选择执行哪一种。部署后，系统抽取真实请求评分，质量下降时告警。这里的关键是能把上线前后的判断用同一套标准串起来；若样本漏掉少见但重要的任务，排行榜也无法替团队发现它们。首批支持弗吉尼亚北部和俄勒冈。

## 构建与运行

### Bedrock Guardrails 限定预览：结合前文判断一次工具调用是否合适

<a id="radar-bedrock-session-review"></a>

- 来源：Amazon Web Services
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-29
- 链接：https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/
- 摘要：“忽略自动生成的文件”放在代码评审任务里很正常，单看“忽略”二字却容易误判。新版有状态检查由应用提交系统指令和此前的对话，Bedrock 选择与当前请求相关的上下文。工具运行前，应用还能检查这次调用是否符合会话中的安全约束，再按自身策略拦截、请用户确认或只留记录。应用需要提供前文并接入判断结果，这不是所有请求都已自动受到保护。预览只面向弗吉尼亚北部和俄勒冈两个区域内获准的客户。

### OpenClaw 搜索知识库先用现有索引，刚导入的内容可能下一次才出现

<a id="radar-openclaw-index-freshness"></a>

- 来源：OpenClaw
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-29
- 链接：https://github.com/openclaw/openclaw/releases/tag/v2026.11.12
- 摘要：大批资料导入时，等索引全部更新完再搜索，可能直接等到超时。OpenClaw 2026.11.12 调整了 memory-wiki 的处理顺序：搜索先从当前索引回答，资料同步在后台继续，刷新完成后的下一次搜索才会看到改动。因此，刚更新文件就提问，拿到旧答案不能直接断定导入失败。单次命令行查询和 wiki_get 仍会等待同步。对需要核对最新条款或刚改完的说明书的场景，应分清自己用的是哪一种读取路径。

### MeMo 教程：把跨文档关系训进独立记忆模型，主 LLM 保持冻结

<a id="radar-memo-tutorial"></a>

- 来源：Daily Dose of Data Science / Avi Chawla
- 来源渠道：Newsletter、博客
- 证据性质：作者说明
- 原始日期：2026-11-29
- 链接：https://blog.dailydoseofds.com/p/rag-vs-memo-rag-clearly-explained
- 摘要：11 月 29 日的新教程重新讲解 MeMo，依据是 2026 年 5 月 14 日提交、5 月 20 日更新的论文，不是当天的新模型发布。流程先让 LLM 把文档转成问答，尤其构造需要跨文档线索的问题，再微调独立的小型记忆模型；查询时主 LLM 保持冻结，拆分问题、询问记忆模型，再综合其文本短答。论文称该接口不需要访问主模型权重或 logits，因此也可接闭源模型。边界在于训练需要算力，知识更新也有再训练成本；教程建议稳定、关联密集的资料进入记忆模型，鲜活信息继续检索。论文所称查询成本不随语料规模增长，只针对推理阶段，不能推成总训练或维护成本恒定，也不代表答案总是正确。

<!-- radar-visual:memo-training-query -->
[![MeMo 教程将文档转问答、记忆模型训练与冻结主模型查询分为三栏](<https://substack-post-media.s3.amazonaws.com/public/images/1362ff7b-712a-48fe-90f5-4b1757e0044f_1280x720.jpeg>)](<https://substack-post-media.s3.amazonaws.com/public/images/1362ff7b-712a-48fe-90f5-4b1757e0044f_1280x720.jpeg>)

*左侧把文档转成包含跨文档关系的问答，中间用问答微调独立记忆模型，右侧冻结的主模型拆分问题、询问记忆模型并组织短回复。图里的“不看文档”指记忆模型的这项训练输入，不表示训练免费、知识永远正确或查询无需计算。 图片来源：[Daily Dose of Data Science / Avi Chawla](https://blog.dailydoseofds.com/p/rag-vs-memo-rag-clearly-explained)。点击图片查看原尺寸。*
<!-- /radar-visual:memo-training-query -->

### Willison：手工输入代码减少，不等于工程判断退场

<a id="radar-simon-engineering-judgment"></a>

- 来源：Simon Willison’s Weblog
- 来源渠道：博客
- 证据性质：观点推演
- 原始日期：2026-11-29
- 链接：https://simonwillison.net/2026/Nov/29/lennys-podcast/
- 摘要：Simon Willison 在 11 月 29 日的博客中回顾了一场 11 月 16 日录制的访谈。他摘出的重点不是“软件工程已经解决”，而是编码 Agent 让手工敲代码这一环变轻，却没有消除工程责任：判断什么值得做、理解可行边界、权衡取舍，并保证性能与安全。他认为，长期积累的工程知识使自己更快地判断 Agent 产物是否可用；个人使用的试作软件与供他人使用的产品，也不能混为一谈。这是开发者对自身工作变化的观点，不是所有岗位已被替代或非技术人员无法创造软件的统计结论。对团队更有用的提问是：代码交付变快后，谁来定义目标、检查风险并承担结果，而不只是数生成了多少行。

## 产业与治理

### 持续追踪 · AI 工作如何考核：资格底线之外，用付费试单观察能力

<a id="radar-luke-assessment"></a>

- 来源：老范讲故事 / Luke Fan
- 来源渠道：博客
- 证据性质：观点推演
- 原始日期：2026-11-30
- 链接：https://lukefan.com/2026/11/30/meritocracy-ai-exams/
- 摘要：Luke Fan 延续 11 月 27 日关于 AI 与就业的讨论，11 月 30 日把焦点转向考核与长期排名。文章区分两类问题：资格考试判断是否达到基本要求，争夺有限岗位的排名却未必能预测谁更会干活。对于变化快、考题尚未稳定的 AI 工作，作者主张让新人做一单有报酬的真实项目，给带教者留出工时，再根据客户反馈反复改进；这比用一次榜单决定一生更贴近实际能力。他同时主张为转岗培训者提供生活支持，反对把“人人带几个 AI 就能创业”包装成成功学。这是评价与转型支持的观点，不是就业总量或试单成效的实验，也不否定安全关键岗位的严格训练；采用时仍要考虑机会、报酬和失败成本如何分配。

<!-- radar-visual:assessment-exam-trial -->
[![作者用考试阶梯与 AI 样片试做对照两种评价路径的示意插画](<https://pictures.lukefan.com/meritocracy-ai-exams/meritocracy-ai-exams-01.jpg>)](<https://pictures.lukefan.com/meritocracy-ai-exams/meritocracy-ai-exams-01.jpg>)

*左边是以试卷和排名进入既定位置，右边是把样片交给客户、再听取反馈。它表达作者对选拔方式的比较，不是招聘实验或真实客户成交截图，也不表示安全资质可以取消。 图片来源：[老范讲故事 / Luke Fan](https://lukefan.com/2026/11/30/meritocracy-ai-exams/)。点击图片查看原尺寸。*
<!-- /radar-visual:assessment-exam-trial -->
