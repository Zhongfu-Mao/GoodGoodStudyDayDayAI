---
title: "AI 雷达日报：2026-12-06"
date: 2026-12-06
category: radar
cadence: daily
radarFormat: 2
lang: zh
plainSummary: "OpenAI 和 Anthropic 将自家系统的后量子密码迁移提前至 2027 年上半年。英国军情六处负责人呼吁发布前接受独立测试。GitHub Agentic Workflows 的旧路由配置会导致编译失败。"
tags: []
coverImage: /images/radar/daily-ai-radar-2026-12-06-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-06-48a359f6687b8699579a13673f2ea835df299737be574035a7294ed77c0f9ab7.mp3
audioDuration: 1037
audioSize: 8295070
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
draft: false
---

覆盖窗口：2026-12-05 12:00 至 2026-12-06 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [OpenAI 和 Anthropic 提前迁移自家系统：两家公司计划在 2027 年上半年完成后量子密码迁移，关键系统还会更早。这是两家公司的时间表。](#radar-cryptography-migration-followup)
- [英国军情六处负责人呼吁，前沿模型发布前应接受独立测试，开放权重模型也不例外。](#radar-doha-pre-release)
- [GitHub Agentic Workflows 更新了配置校验：共享配置中的旧路由选项也会让编译失败。](#radar-gh-aw-routing)


## 产业与治理

### 持续追踪｜OpenAI 和 Anthropic 将自家系统的后量子密码迁移提前至 2027 年上半年

<a id="radar-cryptography-migration-followup"></a>

- 来源：OpenAI / Anthropic
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-05
- 链接：https://openai.com/index/joint-statement-recent-advances-cryptography/
- 摘要：继美国政府 12 月 2 日提到相关发现后，OpenAI 和 Anthropic 联合说明，两家公司近几个月在测试各自尚未发布的模型时，分别发现了部分现用互联网密码技术中原本就存在的数学弱点。这次给出的具体变化是迁移时间表：两家公司原定几年后完成自家系统的后量子密码迁移，现在计划提前到 2027 年上半年，关键系统更早完成。这不是对其他运营方设定的新期限。两家公司称，这些发现不影响美国国家标准与技术研究院（NIST）的后量子密码标准，与 Anthropic 近期的格密码论文无关，也未给公众带来迫在眉睫的威胁。声明没有公开研究方法或发现的确切时间，不能把这份企业披露视为现用密码已被独立证实可破解的证据。

### 英国军情六处负责人呼吁：开放权重模型也应在发布前接受独立测试

<a id="radar-doha-pre-release"></a>

- 来源：GOV.UK / Blaise Metreweli
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-05
- 链接：https://www.gov.uk/government/speeches/speech-by-blaise-metreweli-chief-of-sis-5-december-2026
- 摘要：英国秘密情报局（MI6）负责人 Blaise Metreweli 在多哈论坛呼吁，开发前沿和先进模型的团队应在发布前就让独立评估者接触模型，而不是每次发布再单独决定是否开放测试。她特别把开放权重模型列入其中：权重一旦散发，开发者就很难再收回。她还主张在监督下逐步扩大系统的自主权限，对后果重大的决定保留明确的人类责任人。这是向开发者提出的倡议，不是英国已经生效的准入规定。

## 产品与真实采用

### Antigravity 周活达到 500 万，Gemini 用量配额重置

<a id="radar-antigravity-usage-reset"></a>

- 来源：Varun Mohan / Sundar Pichai
- 来源渠道：X
- 证据性质：官方宣称
- 原始日期：2026-12-05
- 链接：https://x.com/_mohansolo/status/2129336314948681895
- 摘要：参与开发 Antigravity 的 Varun Mohan 称，这款编程工具的周活跃用户达到 500 万，并宣布重置 Gemini 用量配额。Google 首席执行官 Sundar Pichai [随后转发](https://x.com/sundarpichai/status/2129340863381942277)，也提到了自己的配额重置。500 万是开发团队公布的周活，不是付费人数；这次重置也不意味着永久提高用量上限。

### Ollama 0.40.22：MLX 长对话可在重启后接着算，默认会写入磁盘

<a id="radar-ollama-mlx-cache"></a>

- 来源：Ollama
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-05
- 链接：https://github.com/ollama/ollama/releases/tag/v0.40.22
- 摘要：在 Ollama 的 MLX 运行时里，切换模型或重启 Ollama 后再打开一段长对话，如果上次的检查点还在，模型就能从那里继续计算，不用从头处理整段提示。代价是闲置对话的计算状态默认会缓存到磁盘。缓存闲置 24 小时后过期，所有模型和构建版本合用的空间上限是文件系统总容量的 10%，同时至少留出 5% 的空闲空间。按[该版本的使用说明](https://github.com/ollama/ollama/blob/v0.40.22/docs/faq.mdx)，可将 `OLLAMA_KV_CACHE_DISK_SIZE` 设为 `0` 关闭这项磁盘缓存。这里的过期时间针对推理缓存，不代表聊天记录会在一天后删除。

## 构建与运行

### GitHub Agentic Workflows 1.4.8：共享配置也要查，旧路由选项会让编译失败

<a id="radar-gh-aw-routing"></a>

- 主题：构建与运行
- 来源：GitHub Agentic Workflows
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-05
- 链接：https://github.com/github/gh-aw/releases/tag/v1.4.8
- 摘要：工作流里仍有 `goal: cost-speed` 的团队，升级前要连同引用的共享文件一起查。GitHub 在这个版本移除了该选项，即使它只出现在共享文件中，编译也会失败。仓库范围若同时写了旧字段 `repos` 和 `allowed-repos`，校验也不再放行，应移除前者。另一个变化影响任务队列：项目模式改用带标签的任务 Issue，不再调用 Projects API，因此不能再搭配 `issues: false`。

### Xinference 5.0.0：在控制台直接用自然语言启动模型

<a id="radar-xinference-five"></a>

- 主题：构建与运行
- 来源：Xorbits / Xinference
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-05
- 链接：https://github.com/xorbitsai/inference/releases/tag/v5.0.0
- 摘要：集群管理员可以先问“现在哪些资源空闲”，再让内置助手推荐部署方案、启动模型并跟踪进度。按项目说明，这个由 Xagent 驱动的助手沿用当前登录用户的权限。对有启动权限的人来说，问可用资源和实际占用资源如今可以在同一段对话里完成，部署前值得用权限不同的账号分别验证两种操作。

### LocalAI 5.2.0：文件到达能触发多步流程，发送前的审批要手动开

<a id="radar-localai-automation"></a>

- 主题：构建与运行
- 来源：LocalAI
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-12-05
- 链接：https://github.com/mudler/LocalAI/releases/tag/v5.2.0
- 摘要：以收到一份报告为例，LocalAI 的 Automations 现在可以读取文件，把内容交给代理提炼，再按条件决定要不要发送。每一步的结果都能交给下一步，也能逐项循环处理。项目特别说明，审批默认关闭。若希望让代理自动准备草稿、由人决定是否发出，就要在发送这一步启用审批。原有的单步触发器仍可使用。

### datasette-llm 0.2a0：在 Datasette 的安装环境里运行 LLM 命令行

<a id="radar-datasette-llm-02a0"></a>

- 来源：Datasette / Simon Willison
- 来源渠道：GitHub、博客
- 证据性质：项目说明
- 原始日期：2026-12-05
- 链接：https://github.com/datasette/datasette-llm/releases/tag/0.2a0
- 摘要：Datasette 的 `datasette-llm` 插件发布 0.2a0（alpha 版），新增 `datasette llm` 子命令。用 `uv tool` 或 `pipx` 安装 Datasette 时，即便独立的 `llm` 命令不在 `PATH`，也能在 Datasette 的环境里用原有的 LLM 命令行工具配置模型服务的 API 密钥。这是插件更新；同日 Simon Willison 的 SQLite 演示用的是此前已发布的 Datasette Agent，并非 Agent 的新版本。

  接入 OpenTelemetry 后，可以跟踪 `prompt()` 和 `chain()` 调用：记录用途、模型 ID、是否有关联的操作者，以及取消、放弃调用或失败异常类型等信息，并用直方图按用途和模型统计输入、输出 token。这些跟踪记录（span）不含提示词、模型回复或操作者详情；应用的其他日志和模型服务商如何处理数据，仍需另行确认。

## 能力与证据

### OpenAI 研究员补充 11 个模型的预训练指标

<a id="radar-openai-clark-log-perplexity"></a>

- 来源：OpenAI / Aidan Clark
- 来源渠道：X
- 证据性质：公开披露
- 原始日期：2026-12-05
- 链接：https://x.com/_aidan_clark_/status/2129076217538367724
- 摘要：Aidan Clark 在原有曲线上[补了 11 个数据点](https://pbs.twimg.com/media/HYv-vbLbgAAWH08?format=jpg&name=large)。例如，GPT-6 Sol、GPT-6.1 Sol 和 GPT-6.2 Sol 的对数困惑度分别为 0.838、0.788 和 0.772。按 [OpenAI 此前公布的口径](https://openai.com/index/perplexity-and-intelligence/)，数值越低，模型在预留的内部代码评估集上预测下一个词元越准。这不是编程任务的成功率，也不能拿来给不同厂商的模型排名。

<!-- radar-visual:aidan-clark-log-ppl-graph -->
[![预训练对数困惑度随模型发布时间变化的图。蓝线连接先前公布的点，橙色菱形是新补的点。](<https://pbs.twimg.com/media/HYv-vbLbgAAWH08?format=jpg&name=large>)](<https://pbs.twimg.com/media/HYv-vbLbgAAWH08?format=jpg&name=large>)

*看右侧橙色表格，Sol 系列三代的对数困惑度依次降低。这里量的是同一内部代码评估集上的词元预测，不是写完整程序的成功率。 图片来源：[Aidan Clark / OpenAI](https://x.com/_aidan_clark_/status/2129076217538367724)。点击图片查看原尺寸。*
<!-- /radar-visual:aidan-clark-log-ppl-graph -->

### Google DeepMind 分批公开既有论文的 Lean 4 形式化成果

<a id="radar-deepmind-formal-papers-import"></a>

- 来源：Google DeepMind
- 来源渠道：GitHub
- 证据性质：公开披露
- 原始日期：2026-12-05
- 链接：https://github.com/google-deepmind/formal-papers-2026/commit/18792c65c1a00793f457747d168fb4eef3dd5513
- 摘要：Google DeepMind 的 [Formal Papers](https://github.com/google-deepmind/formal-papers/blob/642cfe616ff9cac7357068d0bb3f4043ef4a7be6/README.md) 项目用 AI 将既有论文转写成 Lean 4 可以检查的形式。窗内可核对 [2025 年分库](https://github.com/google-deepmind/formal-papers-2025/commit/dbf4993261a477ad5c76c1189d1617b5ef27e5e4)和 2026 年分库的首批导入。它公开的是既有论文的形式化材料，不是同期产生的新数学成果。通过 Lean 内核检查，也不等于形式化内容准确对应原论文。

## 延伸阅读

### MiniMax 的金融代理评测：工作步骤做对了，主管就能签字吗？

<a id="radar-minimax-fle"></a>

- 主题：能力与证据
- 来源：MiniMax
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-12-05
- 链接：https://www.minimax.io/blog/finance-last-exam
- 摘要：重读 MiniMax 署期 12 月 5 日的 Finance Last Exam，值得看的是同一批作业换一套评分规则，结论会差多少。团队让八个模型在离线环境中完成 28 项金融任务。只给简短任务说明时，按各项表现加权，八个模型平均拿到 49.8 分。资深从业者为其中 27 项任务设定了合计 89 条必须满足的审查条件。把这些条件也算进去，平均分就降到 27.6，最高也只有 38.3。这些是百分制得分，不是主管同意签字的比例。

  评估这类代理时，可以先问哪些错误会让整份报告不能用，再看其他步骤做得多好。团队公开了评测方法、脱敏任务简介和榜单，没有公开可直接运行的完整任务包，外部人员还无法据此复现整套结果。

### FantasticML：准确率同样提高一个百分点，离上限近了多少？

<a id="radar-fantasticml-gap"></a>

- 主题：能力与证据
- 来源：Berkeley AI Research
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-12-05
- 链接：https://bair.berkeley.edu/blog/2026/12/05/fantasticml/
- 摘要：准确率从 90% 到 91%，消除了原有错误的十分之一；从 98% 到 99%，消除的却是一半。这是理解 FantasticML 评分思路的例子。团队分析了 490 个基准上的 5,967 条纪录，发现随着成绩逼近上限，每次刷新纪录的绝对增幅会变小，但缩短的剩余差距占比大致稳定。

  [预印本](https://arxiv.org/abs/2612.03329)已于 12 月 2 日提交，5 日作者在 BAIR 详解了怎样设定比较基线。48 项任务每项都有至少两名领域专家参与，团队先复现竞争方法，再判断代理有没有推进现有水平。按作者估算，仅评完一个模型的全部任务就要约 3,000 个 H100 GPU 小时。

<!-- radar-visual:bair-fantasticml-expert-workflow -->
[![FantasticML 构造任务的四步流程：专家定范围，写实验方案，在 GPU 上复现并比较，专家复审。](<https://bair.berkeley.edu/static/blog/fantasticml/workflow_build.png>)](<https://bair.berkeley.edu/static/blog/fantasticml/workflow_build.png>)

*顺着四栏看，模型和实验工具可以辅助实现与运行，但问题怎么选、比较怎么设，以及结果是否可信，需要专家分别把关。这张图解释的是任务怎么做成，不是最终排行榜。 图片来源：[Berkeley Artificial Intelligence Research / FantasticML](https://bair.berkeley.edu/blog/2026/12/05/fantasticml/)。点击图片查看原尺寸。*
<!-- /radar-visual:bair-fantasticml-expert-workflow -->

### ByteByteGo：GraphRAG 决定怎样找资料，Agentic RAG 决定要不要继续找

<a id="radar-bytebytego-rag-paths"></a>

- 主题：构建与运行
- 来源：ByteByteGo
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-12-05
- 链接：https://blog.bytebytego.com/p/ep235-classic-rag-graphrag-and-agentic
- 摘要：ByteByteGo 用三种例子解释检索增强生成（RAG）。传统 RAG 的例子是把文档切成片段，做向量检索，再把找到的片段交给模型；GraphRAG 的例子是用实体和关系组织知识，检索相关节点、关系或子图；Agentic RAG 则让代理选择工具、判断证据够不够，必要时调整查询，再找一轮。图谱改变的是知识怎样组织和检索，代理循环改变的是何时继续找、何时停。两者可以组合，例如让代理把图检索作为一种工具。文章没有发布新架构，也没有实测哪种方案更快或更准。选型时，可以用自己的问题集比较：多维护一份图谱，或多做几轮检索，能否找全回答所需的证据，又会增加多少延迟和成本？

<!-- radar-visual:bytebytego-three-rag-paths -->
[![三栏流程图：传统 RAG 检索文档片段，GraphRAG 检索图谱，Agentic RAG 检查结果后可返回规划步骤。](<https://substackcdn.com/image/fetch/$s_!zwWQ!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8790e606-3b83-43d9-85e6-b3fb3d056fcc_1695x2048.png>)](<https://substackcdn.com/image/fetch/$s_!zwWQ!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8790e606-3b83-43d9-85e6-b3fb3d056fcc_1695x2048.png>)

*看右栏从结果检查绕回规划的虚线：证据不足，代理可以换个查法再试。中栏的图谱也出现在右栏的工具箱里，所以两种方法可以一起用。 图片来源：[ByteByteGo / EP235](https://blog.bytebytego.com/p/ep235-classic-rag-graphrag-and-agentic)。点击图片查看原尺寸。*
<!-- /radar-visual:bytebytego-three-rag-paths -->
