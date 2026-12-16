---
title: "AI 雷达日报：2026-11-20"
date: 2026-11-20
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: false
tags: []
description: "Anthropic 开始交易，AWS 让代理按次购买服务，日本 LegalBrain 进入 Copilot。"
coverImage: /images/radar/daily-ai-radar-2026-11-20-infographic.webp
---

回溯补编｜本期覆盖 2026 年 11 月 19 日 12:00 至 20 日 12:00（日本时间）。延伸阅读单列，不计入当日新事件。

## 本期重点

- [Anthropic 以 111.50 美元开盘，发行融资不随初价重算](#radar-nasdaq-ant-first-trade)
- [AWS 代理能按次购买服务，客户可指定卖家和预算](#radar-marketplace-agent-payments)
- [日本法务团队能在 Copilot 中核对 LegalBrain 的引用](#radar-legalbrain-copilot)

## 产业与治理

### Anthropic 开始交易，111.50 美元开盘价和 83 美元发行价各指什么

<a id="radar-nasdaq-ant-first-trade"></a>

- 来源：Nasdaq
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-19
- 链接：https://www.nasdaq.com/newsroom/anthropic-marks-ipo-at-nasdaq
- 摘要：纳斯达克确认，Anthropic 的股票 11 月 19 日以 ANT 开始交易，开盘价为 111.50 美元。这是公开市场上首笔交易的价格。前一天公布的每股 83 美元才是发行定价，开盘后市场愿意出更高的价格，不会让公司按差价多收一笔钱。发行最终交割多少股、承销商是否增购，仍要以交割披露为准。

## 产品与真实采用

### AWS Marketplace 允许代理按次购买部分 API 服务

<a id="radar-marketplace-agent-payments"></a>

- 来源：AWS
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-19
- 链接：https://aws.amazon.com/about-aws/whats-new/2026/11/marketplace-agentic-payments-agentcore/
- 摘要：研究代理只需要做一次付费搜索时，可以通过 AgentCore payments 在 AWS Marketplace 购买支持这项功能的服务，费用以美元计入现有 AWS 账单。客户能预设支出上限和允许交易的卖家，原有私有市场政策仍适用。按次结算不等于代理获得无限采购权；服务只覆盖指定商品，且所在区域必须支持 AgentCore payments。

### Amazon Connect 把退款流程中的审批例外写进工作计划

<a id="radar-connect-approval-rules"></a>

- 来源：AWS
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-19
- 链接：https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-connect-resolutions/
- 摘要：AWS 宣布 Amazon Connect 的 Resolutions 正式可用。管理者上传操作手册或描述流程，系统通过追问，把需要人工判断的例外和审批门槛写成工作计划。以交易争议为例，查记录、补收据和批准处理是不同环节，不能把资料收齐当成已经批准。银行案例是厂商给出的流程示例，未披露真实客户的平均办理时长。

### 日本 LegalBrain 接入 Copilot，查询结果可回查原文

<a id="radar-legalbrain-copilot"></a>

- 来源：弁護士ドットコム
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-19
- 链接：https://prtimes.jp/main/html/rd/p/000000614.000044347.html
- 摘要：日本弁護士ドットコム把 LegalBrain 接入 Microsoft Copilot。企业法务和律所可以在 Copilot 中检索日本法令、判例与指南，并点回引用处核对。继 9 月的 Claude 连接器之后，这次新增的是基于 MCP 的 Copilot 入口。即使企业已经部署 Copilot，仍需要有效的 LegalBrain 合同和管理员许可。

<!-- radar-visual:legalbrain-sources -->
[![LegalBrain Agent 示例中带编号的回答和右侧参考文献栏](<https://prcdn.freetls.fastly.net/release_image/44347/614/44347-614-92a4fc6047b911a6675b2300ed9c342b-2048x1152.png>)](<https://prcdn.freetls.fastly.net/release_image/44347/614/44347-614-92a4fc6047b911a6675b2300ed9c342b-2048x1152.png>)

*顺着回答中的蓝色编号，可以对照右边列出的参考文献。图中展示的是 LegalBrain Agent 本身的界面，不是 Copilot 的操作截图。 图片来源：[弁護士ドットコム](https://prtimes.jp/main/html/rd/p/000000614.000044347.html)。点击图片查看原尺寸。*
<!-- /radar-visual:legalbrain-sources -->

## 构建与运行

### Gemini 工具检索：名称和描述常驻，参数定义按需加载

<a id="radar-gemini-tool-retrieval"></a>

- 来源：Google
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-19
- 链接：https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/
- 摘要：Gemini Interactions API 预览推出 Tool Retrieval。延迟加载的工具仍提供名称和描述，模型需要时再取完整参数定义，而非每次发送整个工具库。客户端自管检索会增加一次往返；检索本身有固定输入开销，加载后的定义也继续计入输入。是否节省，要比较实际未加载的定义与新增开销，不能只数工具数量。

### LangSmith 工具网关：把身份、凭据、策略和追踪接在一次调用上

<a id="radar-langsmith-tool-gateway"></a>

- 来源：LangChain
- 来源渠道：博客
- 证据性质：官方宣称
- 原始日期：2026-11-19
- 链接：https://www.langchain.com/blog/langsmith-tool-gateway
- 摘要：LangSmith Tool Gateway 在 Agent Platform 进入公开测试，将工具访问、调用者身份与凭据管理集中到网关，并将调用结果接入 trace。工具出现在模型列表中，不等于当前用户已获操作权限；模型调用的预算治理则由配套的 LLM Gateway 负责。统一接入可以减少逐个代理重复实现授权的工作，但仍需配置真实权限与必要的审核，不能代替业务安全设计。

<!-- radar-visual:tool-gateway -->
[![LangSmith 工具网关的身份识别、凭据、策略和调用记录流程](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6afe621e80523ccef7ddb24f_image.png>)](<https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6afe621e80523ccef7ddb24f_image.png>)

*上排从左到右依次确认身份、附加令牌、检查策略，最后才转发调用。向下的两条线分别指向凭据库和调用记录，能区分凭据从哪里来、事后去哪里查。 图片来源：[LangChain](https://www.langchain.com/blog/langsmith-tool-gateway)。点击图片查看原尺寸。*
<!-- /radar-visual:tool-gateway -->

### Performance Factory：调查、提修复、部署后核验共用一个任务

<a id="radar-performance-factory-closure"></a>

- 来源：OpenAI
- 来源渠道：官方
- 证据性质：作者说明
- 原始日期：2026-11-19
- 链接：https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/
- 摘要：OpenAI 介绍其云端性能回归工作流：告警创建任务，代理调查并记录结论、提出修复，工程师审阅和部署后，再由另一个代理接手同一任务核对性能是否恢复。三个月内调查及根因定位的数量是内部运行记录，不代表每个建议都准确。关键是修复提交不被当成完成，部署后的指标检查仍是闭环的一部分。

<!-- radar-visual:worker-regression -->
[![工作进程启动耗时回归的调查报告和回滚前后曲线](<https://images.ctfassets.net/kftzwdyauwt9/5w8KpwlFR3tNfJbAStImkG/ee5f1df65a302cb09dde0a7d52d09138/performance-factory-worker-startup-report.png>)](<https://images.ctfassets.net/kftzwdyauwt9/5w8KpwlFR3tNfJbAStImkG/ee5f1df65a302cb09dde0a7d52d09138/performance-factory-worker-startup-report.png>)

*左图绿线从约 20 秒升到 45 秒以上，回滚后落回黄色基线附近。右下角的预防性修复仍是草案，服务恢复和永久修复完成是两个不同的结论。 图片来源：[OpenAI](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/)。点击图片查看原尺寸。*
<!-- /radar-visual:worker-regression -->

### 代理生成的数据应用：权限不能只写在界面里

<a id="radar-data-app-resource-permissions"></a>

- 来源：Daily Dose of Data Science
- 来源渠道：Newsletter
- 证据性质：作者说明
- 原始日期：2026-11-20
- 链接：https://blog.dailydoseofds.com/p/vibe-coding-has-a-blind-spot
- 摘要：这期包含 Deepnote 和 Retool 合作演示，讨论多个代理制作的数据应用如何共用可审查的执行后端与数据权限。Retool 示例让不同用户执行相同的查询，再由资源层的身份与行过滤控制返回内容。它说明权限应在数据到达界面前执行，不是让每个生成的应用各写一套判断；小型示例不等于生产安全审计或规模测试。

## 延伸阅读

### PostgreSQL 19：等副本重放到指定位置，再读取

<a id="radar-postgresql-wait-lsn"></a>

- 主题：构建与运行
- 来源：PostgreSQL Global Development Group
- 来源渠道：官方
- 证据性质：作者说明
- 原始日期：2026-11-19
- 链接：https://www.postgresql.org/about/news/postgresql-19-released-3449/
- 摘要：PostgreSQL 19 新增 `WAIT FOR LSN`，可让应用等待副本的 WAL 重放到目标 LSN，再进行后续读取。等待“写入”或“落盘”与等待“重放”不同，需选对模式并处理超时。这为先写主库、再读副本的应用提供构建 read-your-writes 路径的工具，不会自动让所有副本读取都变成强一致，也不消除复制延迟。

补充文档：[WAIT 的模式与超时](https://www.postgresql.org/docs/19/sql-wait.html)。

### Vercel Board：用共享线程保存跨代理任务与交接

<a id="radar-vercel-board-coordination"></a>

- 主题：构建与运行
- 来源：Vercel
- 来源渠道：博客
- 证据性质：官方宣称
- 原始日期：2026-11-18
- 链接：https://vercel.com/blog/introducing-vercel-board
- 摘要：这项实验把任务、认领、状态、更新和结果留在共享线程，供不同代理工具通过 CLI 或 SDK 协作；事件可以唤醒处理程序，访问由 grants 等机制控制。它是协调与消息存储原语，不保证代理产出已经验收。原公告早于本期窗口，随本期 Every 的讨论重读，适合对照“任务已提交”和“结果已验证”的差别。

### 让代理挑选商品，不等于让它决定付款

<a id="radar-shopping-agent-human-choice"></a>

- 主题：产品与真实采用
- 来源：Every／Grant Harvey
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-11-19
- 链接：https://every.to/context-window/what-we-let-our-agents-buy
- 摘要：Every 汇集团队成员对购物代理的使用经验，区分查找、比较、加入购物车与最终购买判断。文中也明确，团队尚未测试所谈的新钱包功能，因此个人经验不能算该功能的实测。值得借鉴的是按商品熟悉程度、出错代价和人是否愿意接受第一个合理选项来划定边界，而不是把支付流程顺畅视为选购正确。

### Linear 访谈：工作项由代理创建，协调仍需要人参与

<a id="radar-linear-agent-coordination"></a>

- 主题：产品与真实采用
- 来源：Latent.Space／Cristina Cordova
- 来源渠道：Newsletter、播客
- 证据性质：观点推演
- 原始日期：2026-11-19
- 链接：https://latent.space/p/linear-scaling/
- 摘要：Linear 的 COO 在访谈中表示，代理创建的工作项占比上升，但人仍回到产品中协调；客服流程也区分 AI 草拟和人决定发送。访谈把业务扩张与代理使用放在一起讨论，却没有证明前者由后者造成。工作项更多不等于有效交付更多，营收和留存数字也不是代理效率的通用评测。
