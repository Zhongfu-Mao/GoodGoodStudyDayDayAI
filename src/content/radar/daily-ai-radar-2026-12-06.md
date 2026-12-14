---
title: "AI 雷达日报：2026-12-06"
date: 2026-12-06
category: radar
cadence: daily
radarFormat: 2
lang: zh
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-12-06.mp3
audioDuration: 879
audioSize: 7032625
audioNotice: 本期音频由 NotebookLM 根据本期中文定稿生成。
coverImage: /images/radar/daily-ai-radar-2026-12-06-infographic.webp
plainSummary: "OpenAI 和 Anthropic 将自家系统的后量子密码迁移提前至 2027 年上半年，关键系统更早完成。Datasette 插件的新版可在同一环境调用 LLM 命令行，并统计输入和输出 token。"
tags: []
---

覆盖窗口：2026-12-05 12:00 至 2026-12-06 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [OpenAI 和 Anthropic 提前迁移自家系统：两家公司计划在 2027 年上半年完成后量子密码迁移，关键系统还会更早。这是两家公司的时间表。](#radar-cryptography-migration-followup)
- [Datasette 插件新版把 LLM 命令行接进 Datasette 的安装环境；接入 OpenTelemetry 后，还能按用途和模型查看输入、输出 token 用量。](#radar-datasette-llm-02a0)

## 产业与治理

### 持续追踪｜OpenAI 和 Anthropic 将自家系统的后量子密码迁移提前至 2027 年上半年

<a id="radar-cryptography-migration-followup"></a>

- 来源：OpenAI / Anthropic
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-12-05
- 链接：https://openai.com/index/joint-statement-recent-advances-cryptography/
- 摘要：继美国政府 12 月 2 日提到相关发现后，OpenAI 和 Anthropic 联合说明，两家公司近几个月在测试各自尚未发布的模型时，分别发现了部分现用互联网密码技术中原本就存在的数学弱点。这次给出的具体变化是迁移时间表：两家公司原定几年后完成自家系统的后量子密码迁移，现在计划提前到 2027 年上半年，关键系统更早完成。这不是对其他运营方设定的新期限。两家公司称，这些发现不影响美国国家标准与技术研究院（NIST）的后量子密码标准，与 Anthropic 近期的格密码论文无关，也未给公众带来迫在眉睫的威胁。声明没有公开研究方法或发现的确切时间，不能把这份企业披露视为现用密码已被独立证实可破解的证据。

## 构建与运行

### datasette-llm 0.2a0：在 Datasette 的安装环境里运行 LLM 命令行

<a id="radar-datasette-llm-02a0"></a>

- 来源：Datasette / Simon Willison
- 来源渠道：GitHub、博客
- 证据性质：项目说明
- 原始日期：2026-12-05
- 链接：https://github.com/datasette/datasette-llm/releases/tag/0.2a0
- 摘要：Datasette 的 `datasette-llm` 插件发布 0.2a0（alpha 版），新增 `datasette llm` 子命令。用 `uv tool` 或 `pipx` 安装 Datasette 时，即便独立的 `llm` 命令不在 `PATH`，也能在 Datasette 的环境里用原有的 LLM 命令行工具配置模型服务的 API 密钥。这是插件更新；同日 Simon Willison 的 SQLite 演示用的是此前已发布的 Datasette Agent，并非 Agent 的新版本。

  接入 OpenTelemetry 后，可以跟踪 `prompt()` 和 `chain()` 调用：记录用途、模型 ID、是否有关联的操作者，以及取消、放弃调用或失败异常类型等信息，并用直方图按用途和模型统计输入、输出 token。这些跟踪记录（span）不含提示词、模型回复或操作者详情；应用的其他日志和模型服务商如何处理数据，仍需另行确认。

## 延伸阅读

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
