---
title: "AI 雷达日报：2026-11-29"
date: 2026-11-29
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-29-infographic.webp
---

覆盖窗口：2026-11-28 12:00 至 2026-11-29 12:00（日本时间，起点不含、终点含）。末尾两篇为延伸阅读，保留原始日期或观察日期，与本期新发布区分。

## 本期重点

- [Sakana AI 为什么打算从可在本地部署的小模型做起？](#radar-sakana-sawara-local)
- [调度服务中断后，助手凭什么接着跑而不从头再来？](#radar-qwen-broker-resume)
- [用代码画图：文字和组件可以单独修改，实际画面仍要检查](#radar-simon-editable-visuals)

## 产业与治理

### Sakana AI 计划先推小型 Sawara，让客户能在自己的机房运行

<a id="radar-sakana-sawara-local"></a>

- 来源：TechCrunch / Kate Park
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-11-28
- 链接：https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/
- 摘要：11 月 28 日，Sakana AI 联合创始人兼首席执行官 David Ha 在 TechCrunch 访谈中谈到日本客户的三项要求：能核查训练数据，按用途调整模型，在自己的环境部署。现有 Fugu 负责按任务组合不同模型，Namazu 则基于开放权重做日语适配。筹备中的 Sawara 把工作往前推进到基础模型预训练。团队计划在 2027 年初先推出适合本地部署的小型版，再做大型版，并希望长期服务于制造业。Ha 也承认，自行训练模型并不会消除对海外技术的依赖。

## 构建与运行

### Qwen Code 0.29.0 在调度服务切换后，从核对过的那一轮继续

<a id="radar-qwen-broker-resume"></a>

- 来源：Qwen Code
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-28
- 链接：https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0
- 摘要：工具已经返回结果，负责协调任务的服务却在此时中断。若助手简单重跑整轮，有副作用的操作就可能被执行两次。Qwen Code 为托管任务增加了另一条恢复路径：仍在运行的执行端先把工具结果写进日志，核对原始提示、返回结果和检查点，满足条件后从原来的对话轮次继续。这里修复的是调度服务故障切换时的中断恢复；外部系统是否能识别重复请求，仍是另一项需要验证的能力。

### LiteLLM 修复失败请求在用量报表里留下零费用记录的问题

<a id="radar-litellm-failed-usage"></a>

- 来源：BerriAI / LiteLLM
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-28
- 链接：https://github.com/BerriAI/litellm/releases/tag/v1.108.21
- 摘要：运维人员对照请求日志和每日用量时，可能会看到一些费用为零的记录。LiteLLM 的长期支持版 1.108.21 修正了失败请求被写成零费用行的行为，项目说明同一修复也包含在 1.111.1 里。按行数统计调用量的报表，可能会把这类失败混进成功调用。核对历史数据时，应先分清请求结果，再看是否产生费用。这次改动针对日志和统计口径，没有宣布供应商改变收费规则，也未承诺自动重算旧账。

### Deep Agents 0.7.43 让权限规则也能匹配点号开头的文件

<a id="radar-deepagents-dotfiles"></a>

- 来源：LangChain / Deep Agents
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-28
- 链接：https://github.com/langchain-ai/deepagents/releases/tag/deepagents%3D%3D0.7.43
- 摘要：目录里的普通文件能被权限规则识别，换成点号开头的隐藏文件，结果可能就不同。Deep Agents 修正了文件系统权限规则对这类文件的匹配。更新的是规则适用范围，并没有统一把隐藏文件改成允许读取或一律拒绝。团队可以拿不含真实配置的样例，分别确认允许与拒绝两种预期。同一版还修正了记忆文件的读取：Markdown 代码中的 HTML 注释语法会保留下来，避免示例代码在读入时被改写。

### OpenClaw 把数据库备份检查移到副本上，给运行中的写入让路

<a id="radar-openclaw-sqlite-backup"></a>

- 来源：OpenClaw
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-29
- 链接：https://github.com/openclaw/openclaw/releases/tag/v2026.11.11
- 摘要：OpenClaw 2026.11.11 修正了一处备份期间的资源占用。旧流程复制完 SQLite 数据库后，完整性检查和整理仍占用线上数据库的读事务。此时服务可以继续写入，但写前日志中的变更难以及时归并回数据库。新版在复制结束后就释放读取事务，接下来的校验改在独立副本上做。发现损坏的数据页，备份仍不会交付。这项改动缩短了对线上数据库的占用，没有省掉备份检查。

### Simon Willison：代码生成视觉的核心优势是可编辑，而非取代所有图像模型

<a id="radar-simon-editable-visuals"></a>

- 来源：Simon Willison’s Weblog
- 来源渠道：博客
- 证据性质：观点推演
- 原始日期：2026-11-28
- 链接：https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/
- 摘要：Simon Willison 在 11 月 28 日的文章中，以一张由文本模型生成的 SVG 鸮鹦鹉保育海报说明代码驱动视觉的价值：文字、图层和构图能在 SVG 工具或代码中继续精确修改，也可扩展到 Canvas、Blender、WebGPU 与 PDF。案例同时暴露了实际摩擦——AI Studio 当时不渲染 SVG，模型无法自行发现视觉错误，作者必须用截图指出文字溢出等像素问题。与直接输出位图相比，这种方法更适合他关心的图解、海报、界面和游戏资产；但作者也明确保留摄影写实图像模型的用途，因此这是一种面向可编辑交付物的实践观点，不是对所有视觉任务的普遍胜负结论。

<!-- radar-visual:editable-svg-poster -->
[![作者反复修改后完成的鸮鹦鹉SVG海报的位图预览](<https://static.simonwillison.net/static/2026/kakapo-poster-neon.webp>)](<https://static.simonwillison.net/static/2026/kakapo-poster-neon.webp>)

*这是 SVG 成品的预览：标题、鸟形、边框和说明文字仍可回到代码或矢量工具中分别修改。作者曾用截图纠正文字溢出，并不是一次生成便无需检查；画面中的保育数字是演示作品文案，不是本期另行发布的种群统计。 图片来源：[Simon Willison / Gemini SVG poster example](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)。点击图片查看原尺寸。*
<!-- /radar-visual:editable-svg-poster -->

## 延伸阅读

### 深读GigaChat 4：用3∶1的GDN与稀疏注意力组合百万上下文

<a id="radar-gigachat4-hybrid"></a>

- 主题：能力与证据
- 来源：GigaChat team
- 来源渠道：博客
- 证据性质：项目说明
- 原始日期：2026-11-26
- 链接：https://giga.chat/blog/en/posts/gigachat-4
- 摘要：11 月 28 日的 AINews 再次引出这组模型，值得回看 11 月 26 日的原始设计，而不是把它当作今天的新发布。GigaChat 4 将 Gated DeltaNet 与 DSA 按 3∶1 交错：前者维护固定大小的循环状态，后者先为每个 query 从前文选择最多 2,048 个位置，再计算主要注意力，以组合顺序处理与远距参照。训练 Agent 时，团队也区分“调用了工具”和“真正改对状态”：例如在模拟商店改送货日期后，由代码检查器核对订单、日期和规则。README 的 1,048,576 token 上下文指最终 base 与指令模型，中间检查点可能更短；作者评测不等于独立复现。708B-A41B 标为 MIT，37B-A4B 则是 Noncommercial License for Individuals 1.0，不能把两种权重都概括成同一开放许可。

<!-- radar-visual:gigachat-sparse-selection -->
[![全注意力与DSA对照：索引器先选上下文位置，再计算主要注意力](<https://cdn-app.sberdevices.ru/misc/0.0.0/assets/common/60c46272_gigachat4-habr-6.png>)](<https://cdn-app.sberdevices.ru/misc/0.0.0/assets/common/60c46272_gigachat4-habr-6.png>)

*左侧连接全部可见位置；右侧由索引器挑出部分位置，再做主要注意力计算，原图注明每个 token 最多选择 2,048 个位置。它解释的是 DSA 支路，不是把整段上下文或所有 GDN 层裁成 2,048 token，也不是跨硬件速度基准。 图片来源：[GigaChat team / original release article](https://giga.chat/blog/en/posts/gigachat-4)。点击图片查看原尺寸。*
<!-- /radar-visual:gigachat-sparse-selection -->

### 深读Benny无障碍Hub：桌面壳、有限按键扫描与分层游戏回退

<a id="radar-benny-switch-hub"></a>

- 主题：产品与真实采用
- 来源：NARBEHOUSE
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：未确认
- 观察日期：2026-11-29
- 链接：https://github.com/NARBEHOUSE/Benny-s-Accessibility-Hub-2.0
- 摘要：11 月 28 日的 AINews 介绍了这个既有项目，重读价值在于看少量开关输入如何被做成可用的工具链。桌面仓库以 Electron（Node.js＋Chromium）组织界面，部分系统功能另启 Windows 专用的 Python 进程；不要与可直接打开的浏览器站点混为一谈。两按钮键盘和可扫描的沟通卡片，把复杂选择压缩成逐项移动与确认，游戏、沟通和工具共用入口。游戏优先加载网站实时版本，联网失败后只回退到已经同步的特定本地副本，两者都没有便明确显示不可用。这个分层设计既保留更新能力，也诚实暴露离线边界。作者开放代码并介绍 AI 辅助开发经验，但它仍是定制软件示例，不是对所有辅助设备、平台或隐私属性的普遍适配保证。
