---
title: "AI 雷达日报：2026-11-16"
date: 2026-11-16
category: radar
cadence: daily
radarFormat: 2
lang: zh
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-16-infographic.webp
audioUrl: https://pub-6a0341e7aa914973bd3bf62652a20025.r2.dev/audio/radar/daily-ai-radar-2026-11-16.mp3
audioDuration: 1385
audioSize: 11077517
audioNotice: "封面与 AI 播客保留首发版的 6 条选题。正文另补 4 条，共 10 条。"
draft: false
plainSummary: "苹果为健康研究单独推出应用，MyScribe 的独立服务正逐步结束。机器人交付和模拟测试、云端临时授权和凭据保存也要分开看。"
---

覆盖窗口：2026-11-15 12:00 至 2026-11-16 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [苹果在美上架独立研究应用，参与者可选择共享哪些数据](#radar-apple-health-study)
- [Berry Street 取得 MyScribe 的技术，旧用户面临服务收尾](#radar-berry-street-myscribe)
- [FFR 向高校交付的是 Aegis Ultra，零件分拣还只在仿真中验证](#radar-ffr-sorting-simulation)

## 产品与真实采用

### 苹果在美国推出独立研究应用，让参与者选择用哪些健康数据提问

<a id="radar-apple-health-study"></a>

- 来源：Apple / App Store
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-15
- 链接：https://apps.apple.com/us/app/apple-health-ai-study-app/id6800060365
- 摘要：苹果在美国 App Store 上架 Apple Health AI Study App，供参与研究的 iPhone 用户使用。这款应用采用 OpenEvidence 的技术，参与者可以选择共享哪些 Apple 健康数据，再用自己的问题查看个性化回答。研究想了解的是人们如何借助 AI 理解健康信息，提问本身也是研究的一部分。这不是为所有 iPhone 用户打开的系统功能，苹果也明确说明，应用与研究均不提供医疗建议、诊断或治疗。

### FFR 的两项机器人进展：高校收到两台实机，工厂分拣还在仿真

<a id="radar-ffr-sorting-simulation"></a>

- 来源：FF EAI Robotics Ecosystem
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-15
- 链接：https://www.prnewswire.com/news-releases/ff-eai-robotics-ecosystem-inc-ffr-ceo-yt-jia-shares-weekly-updates-on-robots-delivery-to-central-michigan-university-brain-blocks-ai-module-and-industrial-scenario-validation-302939853.html
- 摘要：FF EAI Robotics Ecosystem 在业务更新中披露，已经向美国中密歇根大学交付两台 Aegis Ultra。公告还介绍了另一款带轮式底盘的机械臂 Faber U，团队让它根据标签给零件分类。这项工作完成的是仿真验证，公司把真机测试和现场概念验证列为下一步。两条消息放在一起容易让人误以为分拣系统已交给大学使用，实际是不同产品、不同任务；判断产线能否采用，还缺真实节拍与错误分拣记录。

## 产业与治理

### Berry Street 收购 MyScribe 的技术与知识产权，独立服务逐步结束

<a id="radar-berry-street-myscribe"></a>

- 来源：Berry Street
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-15
- 链接：https://www.prnewswire.com/news-releases/berry-street-welcomes-myscribe-founder-dr-wasif-bokhari-to-its-ai-team-and-acquires-myscribe-302939778.html
- 摘要：提供营养管理服务的 Berry Street 宣布，已收购临床助手 MyScribe 的技术和知识产权，创始人 Wasif Bokhari 加入并担任首席 AI 工程师。对已有用户，直接变化是原来的独立服务正在逐步停止。Berry Street 描述的新使用场景横跨两端：专业人员在诊疗中使用工具，患者在两次会面之间也可以使用应用。公告说清了技术和人员的去向，但没有列出旧账号、历史记录或现有订阅会自动迁移的安排。

## 能力与证据

### 标准模型的格点构造：逐级细化，找出相位修正

<a id="radar-lattice-phase-construction"></a>

- 来源：Nathaniel Craig／OpenAI
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-11-15
- 链接：https://openai.com/index/step-toward-defining-the-standard-model/
- 摘要：Nathaniel Craig 与 GPT‑6 Astra 合作提出一种有限格距下的候选构造，在格点尺度的场强满足上界时为标准模型给出费米子测度。思路是把相同的场表示在越来越细的格点上，用相邻格点的比较累积所需的相位修正。作者称 Astra 推进了构造和证明，领域专家也提出了问题；有限格距下的反射正性、现实规模模拟和完整相互作用理论的连续极限并未由这项工作解决。

<!-- radar-visual:lattice-phase-arcs -->
[![逐级细化的格点上，橙弧表示相位变化，蓝绿色箭头表示反向修正](<https://images.ctfassets.net/kftzwdyauwt9/4G0ZXdAgtYGRHIUayuw7AH/1ef11f2013114c08e706289c24b9897d/step-toward-defining-the-standard-model-diagram.png>)](<https://images.ctfassets.net/kftzwdyauwt9/4G0ZXdAgtYGRHIUayuw7AH/1ef11f2013114c08e706289c24b9897d/step-toward-defining-the-standard-model-diagram.png>)

*橙弧示意场绕一圈后积累的相位；相邻格点的比较用于找出原格点的修正量，蓝绿色箭头把相位补回去。这是机制示意，不是数值模拟结果。 图片来源：[Nathaniel Craig／GPT‑6 Astra](https://openai.com/index/step-toward-defining-the-standard-model/)。点击图片查看原尺寸。*
<!-- /radar-visual:lattice-phase-arcs -->

### 位置编码：RoPE 如何让点积感知相对位置

<a id="radar-rope-relative-shift"></a>

- 来源：Sebastian Raschka
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-15
- 链接：https://magazine.sebastianraschka.com/p/understanding-positional-embeddings
- 摘要：Raschka 对比了把位置向量加到词元表示上的方法，以及在注意力中旋转查询和键（Q、K）的 RoPE。对固定的 Q、K 特征，若两者的位置同时平移相同距离，每对特征旋转后的相对角度不变，因此点积保持一致。这个例子解释注意力里的相对位置信号，不保证整条输入换位置后输出不变，也不是长上下文能力的实测。

<!-- radar-visual:rope-shared-shift -->
[![RoPE 对比位置 2 和 5 与同移后的 5 和 8](<https://substack-post-media.s3.amazonaws.com/public/images/88495cb6-f380-43db-aeab-0f50afbd41b0_2610x888.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/88495cb6-f380-43db-aeab-0f50afbd41b0_2610x888.png>)

*左右两组位置都相差 3；固定查询和键的特征后，整体旋转不会改变两向量的相对夹角。 图片来源：[Sebastian Raschka](https://magazine.sebastianraschka.com/p/understanding-positional-embeddings)。点击图片查看原尺寸。*
<!-- /radar-visual:rope-shared-shift -->

## 构建与运行

### Qwen Code 给托管会话临时开放本机目录，终端另用短期票据

<a id="radar-qwen-managed-directory"></a>

- 来源：Qwen Code
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-15
- 链接：https://github.com/QwenLM/qwen-code/releases/tag/v0.27.4
- 摘要：Qwen Code 0.27.4 让浏览器用户把本机选定目录临时授权给托管智能体。按发版说明，这条目录授权路径不持久保存凭据和路径；新加入的交互式网页终端则用短期票据建立连接，连接期间运行环境会保持活跃。授予某个文件夹、打开终端、允许读取内容，是检查协作会话时要分开的几件事。尤其不能把“不持久保存授权信息”理解成“任务执行期间文件内容绝不会离开本机”。

### RAG 排障：先判断是检索、上下文、同步还是索引

<a id="radar-rag-four-layers"></a>

- 来源：Daily Dose of Data Science
- 来源渠道：Newsletter
- 证据性质：作者说明
- 原始日期：2026-11-16
- 链接：https://blog.dailydoseofds.com/p/moving-from-rag-apps-to-rag-systems
- 摘要：Daily Dose 的课程更新把生产检索故障拆成四层：重复搜索先看查询策略；已找到的证据没进入回答，先看上下文保留；旧文档或权限状态不对，先看数据同步和检索过滤；规模扩大后召回或延迟恶化，再分析索引与缓存。它给的是排查顺序，不是向量数据库产品比较或吞吐量测试。

### datasette-maplibre：先显示静态形状，再按需加载地图预览

<a id="radar-maplibre-lazy-preview"></a>

- 来源：Simon Willison
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-15
- 链接：https://simonwillison.net/2026/Nov/15/datasette-maplibre/
- 摘要：datasette-maplibre 0.1a0 将 MapLibre GL 和 OpenFreeMap 接入 Datasette。作者展示的 GeoJSON 形状先呈现为 SVG 预览，进入视口才加载 WebGL 预览；同一个演示地图可以显示 GeoJSON 形状及经纬度点。演示能在最新的 Datasette Lite 中运行，但原文未给出加载性能或大数据集的对比。

<!-- radar-visual:maplibre-shapes-points -->
[![Datasette 地图同时显示地区轮廓、聚合点和所选记录的详情](<https://static.simonwillison.net/static/cors-allow/2026/datasette-maplibre.webp>)](<https://static.simonwillison.net/static/cors-allow/2026/datasette-maplibre.webp>)

*彩色轮廓和点群叠在同一张地图上，点击点可查看记录详情。截图展示视图组成，不单独证明按需加载的性能收益。 图片来源：[Simon Willison](https://simonwillison.net/2026/Nov/15/datasette-maplibre/)。点击图片查看原尺寸。*
<!-- /radar-visual:maplibre-shapes-points -->

### Datasette Apps：从搜索应用直达另一应用的记录详情

<a id="radar-datasette-app-links"></a>

- 来源：Simon Willison
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-15
- 链接：https://simonwillison.net/2026/Nov/15/datasette-apps/
- 摘要：datasette-apps 0.4a0 允许沙箱里的网页应用读取 URL 中的片段（# 后的部分），并将可用的 URL 方案报告给 Datasette Agent，帮助它生成跨应用链接。作者的例子让一个应用搜索记录，另一个应用根据链接显示记录详情。这里增加的是应用导航，不是给模型扩大数据库访问权限。

### Every：解释模型里的单元，不等于能按偏好改好模型

<a id="radar-model-editing-evidence"></a>

- 来源：Every
- 来源渠道：Newsletter
- 证据性质：观点推演
- 原始日期：2026-11-15
- 链接：https://every.to/context-window/the-age-of-artisanal-ai-is-coming
- 摘要：Every 把两种工作放在一起，讨论模型能否更容易定制。Goodfire 11 月 10 日研究的是一个开放模型中部分神经元的计算模式；Cmpnd 11 月 13 日展示的是另一个原型，用较强模型直接编辑五个小型决策模型的权重，并在留出的选择任务上评估。前者解释单元何时起作用，后者测试修改后在指定任务上的表现；两者都没有证明个人审美或一般使用偏好已能可靠写入权重。

补充来源：[Goodfire](https://www.goodfire.com/research/neurons-as-an-interpretable-basis)；[Cmpnd](https://www.cmpnd.ai/blog/weight-space-programming-dspy.html)
