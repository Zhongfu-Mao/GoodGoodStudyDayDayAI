---
title: "AI 雷达日报：2026-11-24"
date: 2026-11-24
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-24-infographic.webp
---

覆盖窗口：2026-11-23 12:00 至 2026-11-24 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [黄仁勋恢复原职，董事会的调查并未结束](#radar-nvidia-board-reinstatement)
- [亚马逊签约购买 Decart 优化技术，仍待交割](#radar-amazon-decart-stack)
- [GLM-5.4 与 RoboTrack：分别检验计算深度和真实操作场景](#radar-glm-loop)

## 产业与治理

### NVIDIA 董事会恢复黄仁勋职务，独立董事调查继续

<a id="radar-nvidia-board-reinstatement"></a>

- 来源：NVIDIA
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-23
- 链接：https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director
- 摘要：NVIDIA 11 月 23 日宣布，董事会一致表决，黄仁勋即日恢复总裁、首席执行官和董事职务。Harvey Jones 留任董事长，曾代理首席执行官的 Colette Kress 继续担任首席财务官。人事安排已经确定，调查却没有就此结束。公司表示，由独立董事组成的委员会会继续调查涉及黄仁勋的报道；另设的国家安全与出口管制委员会负责监督贸易合规等风险。公司还开始物色首席合规官，由其向董事会下设的提名与公司治理委员会汇报。

### 亚马逊签约购买 Decart 的优化技术，交易仍待监管放行

<a id="radar-amazon-decart-stack"></a>

- 来源：Amazon
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-23
- 链接：https://www.aboutamazon.com/news/company-news/amazon-decart-ai-optimization
- 摘要：亚马逊 11 月 23 日宣布，已签署协议购买 Decart Optimization Stack 背后的专有技术，同时计划引进三位联合创始人及其研究和工程团队。双方从 2025 年起就围绕 Trainium 合作。这次协议要把模型执行方式与芯片特点放在一起优化，目标是让同样的硬件更快地完成训练和推理。公告列明的是技术购买和人员安排，交易仍有监管许可等交割条件；也没有给出客户可直接套用的降本幅度。

## 产品与真实采用

### Ladybird 首个 alpha：Agent 补全测试仍不能替代浏览器安全验证

<a id="radar-ladybird-alpha"></a>

- 来源：Simon Willison
- 来源渠道：博客
- 证据性质：作者实测
- 原始日期：2026-11-23
- 链接：https://simonwillison.net/2026/Nov/23/ladybird/
- 摘要：Ladybird 发布首个可直接安装的 macOS、Linux alpha。Simon 测试了多个 WebAssembly 工具，包括视频压缩和 Pyodide，记录了可用体验，也发现 Datasette Lite 因缺失的 Service Worker 方法无法启动。文章回顾项目在10月让编码 Agent 针对 Web Platform Tests 补齐功能，积累了大量通过项；这是此前开发工作的背景，不是今天新增的测试成绩，也不能证明整个浏览器已比其他浏览器更可靠。项目明确表示 alpha 仍会崩溃、部分网站无法工作，目前不承诺安全性。新版本让独立浏览器引擎更容易试用，但不宜把功能测试通过直接升级为登录敏感账户的安全保证。

### Google Personal Intelligence：先接 Wallet，Drive 和 Gemini 上下文随后推进

<a id="radar-personal-search"></a>

- 来源：Google / Robby Stein
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-23
- 链接：https://blog.google/products-and-platforms/products/search/google-search-personal-intelligence-apps/
- 摘要：Google 宣布为搜索 AI Mode 的 Personal Intelligence 扩展可选择连接的应用：Wallet 从公告日起开始推出，Drive 与 Gemini 应用的上下文连接则计划在接下来数周跟进，而不是三项已同时全面可用。连接可在个性化设置中逐项开启或关闭；官方称 Wallet 连接只读取账户信息，不能移动、管理或投资用户的钱。Drive 用于文档、表格和 PDF 背景，Gemini 与搜索则计划让两侧对话上下文衔接。产品价值在于减少重复解释个人背景，但输出的账单分析或权益建议仍需对照原始记录与适用条款，不能把可读取个人数据当成结论可靠或代为交易的授权。

### Richpanel 客户案例：深度推理建工具，经济模型处理客服对话

<a id="radar-richpanel"></a>

- 来源：OpenAI / Richpanel
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-23
- 链接：https://openai.com/business/customer-stories/richpanel-ai-customer-support/
- 摘要：OpenAI 发布的客户案例介绍 Richpanel 的 Boss AI：先把客服所需工具和工作程序搭好，再由前线 Agent 执行对话。案例称，配置层采用 GPT-6 Astra 与 GPT-6.1 Sol，前线大量对话使用 GPT-6 Luna 等模型，在准确性与单次交互成本之间分工。受访 CEO 在2026年10月采访时称，过去六个月约完成300次部署，并表示均达到公司“30天内50%自动化，否则退款”的承诺。这个数字是厂商与客户自述，日期也不是11月新测得的结果；没有披露统一任务难度、自动化分母和独立对照，不能据此保证其他企业能得到同样效果。

## 能力与证据

### GLM-5.4：共享层循环加深计算，开放权重仍待发布

<a id="radar-glm-loop"></a>

- 来源：Simon Willison / Z.ai
- 来源渠道：博客、官方
- 证据性质：作者实测
- 原始日期：2026-11-23
- 链接：https://simonwillison.net/2026/Nov/23/glm-54/
- 摘要：Z.ai 发布 GLM-5.4，采用 Loop Transformer，让一组共享权重的层运行多轮、继续细化隐藏状态，以增加有效计算深度而不增加相应参数。Simon 实际通过 Coding Plan 的密钥调用兼容 Responses API，并制作了 LLM 插件；这证明的是所示调用路径，不是全面编码能力测评。他比较了不同推理档位的 SVG 鹈鹕，认为与上一代画质相近，不能据此推出通用性能排名。官方列出 Coding Plan、ZCode 与聊天入口，普通 API 尚待开放，权重也计划在安全加固后发布；因此不能把“已能订阅使用”写成“开放权重已经可下载”。更深的循环仍消耗计算，官方也承认可能陷入过长思考。

### RoboTrack：把点追踪放到杂乱、遮挡的机器人操作视频中测试

<a id="radar-robotrack"></a>

- 来源：Ai2 / Hugging Face
- 来源渠道：博客、官方
- 证据性质：作者研究
- 原始日期：2026-11-23
- 链接：https://huggingface.co/blog/allenai/robotrack
- 摘要：Ai2 发布面向机器人操作的点追踪基准、模拟训练数据与模型。RoboTrack-Bench 包含307段真实视频、2522条人工核验轨迹，覆盖机器人与人手、不同视角和遮挡；RoboTrack-15M 则从 MolmoSpaces 模拟交互生成1500万条训练轨迹，而非1500万段视频。作者报告，现有追踪器在新基准上的表现低于较早的真实机器人基准；混合模拟操作数据训练后，模型在真实操作视频上有所改善。移液演示中，点追踪完成20次布局试验中的17次，对象掩码和光流分别为8次和5次。这是特定任务的小样本作者实验，不是普适机器人成功率；长遮挡、小物体和重现定位仍有困难，RoboTracker-Warp 权重仅限非商业使用。

<!-- radar-visual:robotrack-overview -->
[![RoboTrack 模拟轨迹训练、真实视频基准与移液应用的三部分关系图](<https://www.datocms-assets.com/64837/1795407698-robotrack-blog-draft-google-docs-image-2.png>)](<https://www.datocms-assets.com/64837/1795407698-robotrack-blog-draft-google-docs-image-2.png>)

*左上是用于训练的模拟点轨迹，右上是人工核验的真实视频评估，下方展示从示范到执行的移液任务。训练数据与测试视频是不同角色；箭头不表示模拟结果能无条件迁移到所有真实机器人。 图片来源：[Ai2 / RoboTrack](https://huggingface.co/blog/allenai/robotrack)。点击图片查看原尺寸。*
<!-- /radar-visual:robotrack-overview -->

## 构建与运行

### Codex 0.172.0 恢复任务时一并恢复工作目录和权限

<a id="radar-codex-resume-roots"></a>

- 来源：OpenAI / Codex
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-24
- 链接：https://github.com/openai/codex/releases/tag/rust-v0.172.0
- 摘要：一段中断的编码任务即使找回了聊天记录，也可能从错误的目录继续。新版 codex exec resume 默认恢复已保存的沙箱权限、工作目录和工作区根目录，启动时显式指定的新设置优先。工具启动也有变化：通过标准输入输出通信、标为可选且已有工具清单缓存的 MCP 服务，默认等到第一次调用才启动。看到缓存里的工具名，并不说明服务进程已经运行，首次实际调用仍是检验它能否工作的时点。

### Shirudo：用经批准的 eBPF shield 临时阻断漏洞路径

<a id="radar-shirudo"></a>

- 来源：OpenAI / Cisco
- 来源渠道：官方、GitHub
- 证据性质：官方宣称
- 原始日期：2026-11-23
- 链接：https://openai.com/index/introducing-shirudo/
- 摘要：OpenAI 与 Cisco 开源 Linux 运行时 Shirudo，目标是在永久补丁测试、部署期间，先为运行中的系统附加临时防护。团队用 Codex 生成输入检查，并在受控 Java4Shell 测试中挂到运行中的 Elasticsearch 进程，阻断所示攻击而未重启服务。机制是通过 eBPF 观察和约束特定行为：先评估对合法负载的影响，再由安全团队决定是否部署；shield 加载前验证签名，结合内核检查与 TPM 记录支持核验。它不是绕过测试的自动打补丁系统，也不能从一个演示推断能拦截所有漏洞。临时 shield 与修复根因的永久补丁仍是两项工作。

### Switch AI 演示：把修复和独立工作目录中的评审放回同一 Slack 线程

<a id="radar-switch-room"></a>

- 来源：Daily Dose of Data Science / Avi Chawla
- 来源渠道：Newsletter、博客
- 证据性质：作者实测
- 原始日期：2026-11-23
- 链接：https://blog.dailydoseofds.com/p/youre-using-coding-agents-at-half
- 摘要：这篇与 Switch AI 合作的教程，把 Claude Code 修复者和 Codex 评审者接到同一 Slack Bug Triage 房间：同事报错后，修复者复现、加回归测试、改分支，再让使用另一份 checkout 的评审者检查，报告、改动与结论对团队可见。Socket Mode 连接本地主机，不需要为此暴露公网 URL；Agent 使用该机器上既有登录，主机休眠或控制台关闭便停止响应。作者在预置分页错误的小型演示仓库上跑通流程，但“评审者不编辑”仅是房间指令约定，不是技术强制只读。价值是减少人工搬运上下文，不应把演示成功误写成生产修复正确性或权限隔离保证。

<!-- radar-visual:switch-shared-thread -->
[![左侧人工搬运终端 diff 和评审意见，右侧在同一 Slack 房间串联报错修复与评审](<https://substack-post-media.s3.amazonaws.com/public/images/02a95fad-d546-49e7-8319-eef58ab7a29d_2752x1536.jpeg>)](<https://substack-post-media.s3.amazonaws.com/public/images/02a95fad-d546-49e7-8319-eef58ab7a29d_2752x1536.jpeg>)

*左侧的人在两个终端之间传递改动与意见，同事看不到完整过程；右侧把报错、分支修复和 Codex 评审放入同一线程。这里改善的是工作可见性，不表示图中的评审指令已经变成技术只读隔离。 图片来源：[Daily Dose of Data Science / Avi Chawla](https://blog.dailydoseofds.com/p/youre-using-coding-agents-at-half)。点击图片查看原尺寸。*
<!-- /radar-visual:switch-shared-thread -->

### DoorDash Dispatch：拆开协调与计算，保留跨分区的全局协调

<a id="radar-dispatch"></a>

- 来源：ByteByteGo
- 来源渠道：Newsletter、博客
- 证据性质：观点推演
- 原始日期：2026-11-23
- 链接：https://blog.bytebytego.com/p/doordash-dispatch-building-a-lightning
- 摘要：ByteByteGo 复盘 DoorDash 的调度架构：协调层维护全局物流状态、业务规则和任务划分；无状态计算节点接收自包含的局部载荷，分头生成、评估候选路线，最后通过全局协调与评分形成派单。地理预聚类及细化降低单块优化规模，但不能任意切断相邻订单和骑手之间的关系。高频模型评估在节点内用 ONNX Runtime 执行，较重而低频的策略评估交给远端服务。上线先做影子测试，再做真实生产 switchback 实验：前者不执行新系统决定，不能代替真实结果检验。文章依据公开工程材料整理，并非本文独立复现；这里的学习重点是状态归属、分区边界及渐进验证，而非套用某个容量数字。

<!-- radar-visual:dispatch-parallel -->
[![单体串行派单与协调层分配多个计算节点再合并优化的架构对比](<https://substack-post-media.s3.amazonaws.com/public/images/901e9894-e76a-4af9-91d7-0e2a1badd0f5_4776x2152.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/901e9894-e76a-4af9-91d7-0e2a1badd0f5_4776x2152.png>)

*左侧把候选生成、路线评估和优化串在单节点，右侧先由协调层分工，再并行计算，最后做跨分区合并与全局优化。增加节点只解决部分问题，图中保留的全局协调正是避免局部选择互相冲突的关键。 图片来源：[ByteByteGo](https://blog.bytebytego.com/p/doordash-dispatch-building-a-lightning)。点击图片查看原尺寸。*
<!-- /radar-visual:dispatch-parallel -->

### Every：多 Agent 并行后，需要管理的是人的注意力和决策入口

<a id="radar-agent-attention"></a>

- 来源：Every / Arielle Shipper
- 来源渠道：Newsletter、博客
- 证据性质：作者说明
- 原始日期：2026-11-23
- 链接：https://every.to/p/your-ai-agents-can-multitask-can-you
- 摘要：Arielle 采访九位同事，记录多 Agent 工作的收益与频繁切换上下文的代价。可借鉴的共同做法不是统一增加线程数，而是维护“任务、运行位置、等待事项”清单，提前区分自动测试可判断的工作与依赖个人审美或战略判断的工作，再把需要人作决定的事项汇入一个入口。有人只保留一个主项目加一个副项目，也有人并行更多任务；这些是不同角色的经验，不是最佳并发数实验。发布、购买等有外部影响的决定仍由人确认；进度简报应说明已产出什么、哪里卡住、需要决定什么，而不是让人不断巡查全部会话。文章还记录了状态轮询消耗过多 token 的尝试，并未证明某套编排系统已解决所有问题。
