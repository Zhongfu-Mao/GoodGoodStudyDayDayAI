---
title: "AI 雷达日报：2026-11-26"
date: 2026-11-26
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-26-infographic.webp
---


覆盖窗口：2026-11-25 12:00 至 2026-11-26 12:00（日本时间，起点不含、终点含）。文末的视觉模型卡仅作延伸阅读，不计作本期新发布。

## 本期重点

- [SpaceX 的轨道数据中心获有条件批准，哪些事项仍待确定？](#radar-fcc-orbital-data-center)
- [Chat 与 Work 共享用量，Instant 为什么是例外？](#radar-chat-work-shared-meter)
- [从生成代码到验证生产行为：Rust迁移要比较模型调用前后，而不是调用模型两次](#radar-anthropic-rust-verification-loops)

## 产业与治理

### 美国 FCC 有条件批准 SpaceX 轨道数据中心计划的部分申请

<a id="radar-fcc-orbital-data-center"></a>

- 来源：FCC Space Bureau
- 来源渠道：官方
- 证据性质：公开披露
- 原始日期：2026-11-25
- 链接：https://docs.fcc.gov/public/attachments/DA-26-1273A1.txt
- 摘要：美国联邦通信委员会太空局 11 月 25 日公布对 Starmind 的决定，部分批准、部分暂缓。申请涉及最多 100 万颗卫星的轨道数据中心网络。这个数字是计划规模，并非在轨数量，更不能换算成已经能出租的 AI 算力。例如，SpaceX 在部署运行高度超过 600 公里的卫星之前，还须递交包含最终轨道碎片缓解方案的变更申请。对算力采购方而言，监管程序推进了一步，距离可以比较交付时间和服务成本仍有距离。

### 17 名科学家把研究 Agent 的信任拆成五个维度

<a id="radar-ai2-scientist-agent-boundaries"></a>

- 来源：Ai2
- 来源渠道：博客、官方
- 证据性质：作者研究
- 原始日期：2026-11-25
- 链接：https://huggingface.co/blog/allenai/where-scientists-draw-the-line-on-ai-agents
- 摘要：Ai2 访谈 17 名美国自然、应用与社会科学研究者，将科学 Agent 的信任归纳为验证、隐私、客观性、问责和透明度。受访者希望自动化数据处理与例行编码，却要求检查冲突文献、越权文件访问、方法可复现性及 AI 贡献披露；有人因无法区分自己与 AI 的文字贡献而重写整篇论文。团队建议由科研共同体参与制定 benchmark，让“是否遵守研究规范”与“是否完成任务”同时受测。作者明确说明这是探索性质性研究，不是代表性调查，也没有实证评测具体 Agent。

## 产品与真实采用

### OpenAI 对 Chat 与 Work 共享额度作出说明，Instant 不占用额度

<a id="radar-chat-work-shared-meter"></a>

- 来源：TechCrunch / Jagmeet Singh
- 来源渠道：新闻报道
- 证据性质：记者调查
- 原始日期：2026-11-25
- 链接：https://techcrunch.com/2026/11/25/openai-says-heavy-chatgpt-users-may-hit-limits-sooner-as-it-merges-chat-and-work/
- 摘要：11 月 25 日，OpenAI 发言人向 TechCrunch 解释了 ChatGPT 两种使用方式合并后如何计量。Chat 和 Work 共享一份额度，对话中使用 Instant 不消耗这份额度，其他用量达到上限后仍可用 Instant。公司预计大多数人的体验变化不大，但少数重度用户可能更早触及上限。此前新版界面只面向一小批 Pro 订阅者开始推送，不能据此认定所有账户都已切换，或给每种任务推算出统一的可用次数。

### Every 融资 1750 万美元，继续押注媒体、软件与培训一体化

<a id="radar-every-series-a-ai-native-company"></a>

- 来源：Every
- 来源渠道：博客
- 证据性质：作者说明
- 原始日期：2026-11-25
- 链接：https://every.to/on-every/we-raised-17-5-million-to-make-you-and-your-team-ai-native
- 摘要：Every 宣布完成 1750 万美元 A 轮融资，投后估值 1.1 亿美元，由 IA Ventures 领投；公司称将资金用于扩充写作、软件、技能与团队培训组成的订阅产品。其组织论点是：通用模型能力会逐渐变成人人可得的“地板”，差异来自团队选择真实问题、设计工作流并承担结果。公司把自己描述为 35 人的媒体与技术团队，并称每名员工如今能完成相当于 2020 年 3、5 或 10 人的工作。融资金额与估值是第一方公告；人效倍数是创始人自述，未提供受控实验或第三方审计，不能当成普遍生产率基准。

## 构建与运行

### TRL 1.19.0 让不同样本选择不同的教师模型

<a id="radar-trl-multi-teacher"></a>

- 来源：Hugging Face / TRL
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-25
- 链接：https://github.com/huggingface/trl/releases/tag/v1.19.0
- 摘要：训练一个既要算数学又要写程序的小模型，是否得让同一个大模型给所有作答评分？新版 TRL 的蒸馏训练器允许注册多位“老师”，每条训练样本通过 teacher_id 指明由哪个模型评价输出。数学题可以交给数学模型，代码题交给代码模型，并非让所有教师打分再求平均。训练器也能接入会随操作改变状态的环境，供智能体蒸馏使用。工具提供了分工机制，训练方仍需判断样本该交给谁，并在独立任务上检验效果。

### Anthropic 用生产影子流量和三层验证循环迁移核心 API

<a id="radar-anthropic-rust-verification-loops"></a>

- 来源：The Pragmatic Engineer / Anthropic
- 来源渠道：Newsletter、官方
- 证据性质：官方宣称
- 原始日期：2026-11-25
- 链接：https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in
- 摘要：Anthropic 将持续变化的 Messages API 从 Python 迁至 Rust，难点不在生成代码，而在证明新旧行为等价。团队只调用模型一次，再把同一输出回放给 Rust；通过检查点和不含请求正文的差异“指纹”聚类问题。Agent 在沙箱内复现并修复，生产影子流量负责外层复核，评审结论进入记忆循环；高风险变更仍由工程师把关。官方称迁移后单请求 CPU 约降 70%、首 token 中位延迟约降 20%，这些是其生产指标而非独立基准。

<!-- radar-visual:rust-shadow-replay -->
[![Python与Rust两路比较解析、校验、提示构造和输出处理，模型仅调用一次并回放输出的影子验证图](<https://substack-post-media.s3.amazonaws.com/public/images/e18955d2-25dd-431b-a5b9-55727dc8789f_1374x860.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/e18955d2-25dd-431b-a5b9-55727dc8789f_1374x860.png>)

*看上方的分叉与虚线：只有 Python 路径调用一次模型，结果回放给 Rust，以排除模型采样差异。下方用首个不同字节的位置、阶段与长度构成差异记录，而不是把客户请求正文存进诊断日志；图内数值是说明机制的示例。 图片来源：[Anthropic / The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in)。点击图片查看原尺寸。*
<!-- /radar-visual:rust-shadow-replay -->

### CUGA 把语音包在文本 Agent 外，跨语言检索才是关键瓶颈

<a id="radar-ibm-cuga-indic-voice-agent"></a>

- 来源：IBM Research
- 来源渠道：博客、官方、GitHub
- 证据性质：项目说明
- 原始日期：2026-11-25
- 链接：https://huggingface.co/blog/ibm-research/an-indic-voice-agent-with-cuga
- 摘要：IBM Research 展示了面向印度语言的农业语音 Agent：语音识别和合成只是文本内核两侧的薄层，真正容易静默失败的是“印地语提问检索英文手册”。默认英文嵌入仍会返回五段内容，却可能全错；改用 multilingual-e5-large 后，不同语言映射到同一语义空间，一份英文资料即可服务多语问答，并附上出处页码。工程上还移除不适合朗读的 Markdown，并用廉价前置检查拦截离题请求。当前只是 Hugging Face Spaces 原型；与 Bharat Core 的组合是扩展路径，不证明现有 Demo 已具企业级安全、隐私或合规认证。

### 个人软件的关键不是多生成，而是保留可理解、可试玩的控制面

<a id="radar-thariq-human-folder-decision-models"></a>

- 来源：Latent Space
- 来源渠道：播客
- 证据性质：观点推演
- 原始日期：2026-11-25
- 链接：https://latent.space/p/the_revolution_vs_the_renaissance_thariq_shihipar_openai/
- 摘要：Thariq Shihipar 讨论了 Agent 编程后仍保留人类控制感的两种做法。其游戏把高注释、禁单字母变量等规则写进 /human 目录，让文件既像规格又是真正可编辑的代码，底层原语交给模型，人再直接调整玩法。另一条线是 decision model：在硬编码流程与完整工具循环之间，用一次前向计算从设计者给定的动作中路由，例如客服树；遇到需要补信息或工具调用时再升级到推理。访谈同时保留疑问：这类模型可能自信地选错，也受速度、成本和能力取舍限制；Mac Dock 原型做出来后没继续用，反而暴露真正需求只是识别自己何时在刷社交媒体。

## 能力与证据

### 16 种策略优化方法的差异，落在基线、缩放、裁剪与信用分配

<a id="radar-policy-optimization-methods-map"></a>

- 来源：Daily Dose of Data Science
- 来源渠道：Newsletter
- 证据性质：作者说明
- 原始日期：2026-11-26
- 链接：https://blog.dailydoseofds.com/p/16-policy-optimization-methods-for-8e6
- 摘要：这份方法综述把 REINFORCE、PPO、RLOO、GRPO、DAPO、GSPO、CISPO、SAPO、VAPO、VinePPO 等放进同一框架：奖励与什么基线比较、优势如何缩放、更新在哪里裁剪、长轨迹的信用怎样回传。无 critic 不等于更省，往往要用更多候选或续写换取估值；组内奖励全相同时，相对方法也没有可学对比。作者最后提醒先检查轨迹、奖励、概率比和验证器漏洞，并把采样与更新的完整成本一起计算；这是一篇教学性归纳，不是统一实验下的优劣排名。

<!-- radar-visual:policy-gmpo-aggregation -->
[![GMPO将多个token概率比通过几何平均聚合为目标的教学示意](<https://substack-post-media.s3.amazonaws.com/public/images/08c5278d-9e86-4053-9301-7760faf00e4a_2528x1696.jpeg>)](<https://substack-post-media.s3.amazonaws.com/public/images/08c5278d-9e86-4053-9301-7760faf00e4a_2528x1696.jpeg>)

*这张图聚焦综述中的 GMPO：左侧 token 概率比经几何平均聚合后参与构造目标，意在降低极端比值的影响。它解释的是聚合方式，不是16种算法的实测排名，也不能只凭图示推出训练总成本更低。 图片来源：[Daily Dose of Data Science / Avi Chawla](https://blog.dailydoseofds.com/p/16-policy-optimization-methods-for-8e6)。点击图片查看原尺寸。*
<!-- /radar-visual:policy-gmpo-aggregation -->

### 作者试用 Inkling 2 Mini：速度感受与实际选型分开看

<a id="radar-luke-inkling-mini-local-test"></a>

- 来源：Luke Fan
- 来源渠道：博客
- 证据性质：作者实测
- 原始日期：2026-11-26
- 链接：https://lukefan.com/2026/11/26/mira-inkling-2-mini-qwen-local-ai/
- 摘要：Luke Fan 在 32GB M2 Max 上试跑 26.4B 的 Inkling 2 Mini，主观感受比同档 Qwen 3.8 27B 更快；但他没有给出统一计时或标准 benchmark。文章用“中间 12 层固定循环 3 次”解释发布版以重复计算换取较小内存占用，强调这不是能按题目动态加减循环的研究版。作者更愿意用它尝试离线改代码或有限选项判断，长文和客服口吻仍偏向 Qwen；两者都会让风扇持续运转，电池与能耗是实际代价。结论应是按自己的资料、网络条件与设备复测，而不是据单次体验判定模型全面领先。

<!-- radar-visual:inkling-weight-reuse -->
[![Inkling Mini前后各6层，中间12层反复3次，存24层而执行48层访问的示意](<https://pictures.lukefan.com/mira-inkling-2-mini-qwen-local-ai/mira-inkling-2-mini-qwen-local-ai-02.jpg>)](<https://pictures.lukefan.com/mira-inkling-2-mini-qwen-local-ai/mira-inkling-2-mini-qwen-local-ai-02.jpg>)

*沿着中间的回环看：前后两段各6层，中段12层走3遍，因此保存24层权重，对每个 token 却有48次层访问。它说明权重复用与重复计算的区别，是原文的机制示意，不是本机速度或内存峰值的测量图。 图片来源：[Luke Fan（原文机制示意 / 原文の仕組みの模式図）](https://lukefan.com/2026/11/26/mira-inkling-2-mini-qwen-local-ai/)。点击图片查看原尺寸。*
<!-- /radar-visual:inkling-weight-reuse -->

### Scott Aaronson 记录 AI 数学证明冲击，也划清密码学传闻边界

<a id="radar-scott-math-claims-rumor-boundary"></a>

- 来源：Shtetl-Optimized (Scott Aaronson)
- 来源渠道：博客
- 证据性质：观点推演
- 原始日期：2026-11-25
- 链接：https://scottaaronson.blog/?p=10379
- 摘要：Scott Aaronson 以个人博文记录 AI 实验室连续公开数学与复杂度证明材料带来的冲击。他对附有 Lean 证书的材料持较高信任，把这种变化比作新大陆逐渐显露；这是专家对进展的判断，不是覆盖每份证明的独立验证报告。更值得区分的是密码学部分：作者相信实验室可能掌握某种重大算法进展，却明确说，在看到细节或听到实验室直接说明前，对具体内容没有足够把握，不愿把传闻越传越实，也不回答 ECDSA 是否已被攻破。阅读这类消息，应把公开论文、形式化证书、专家认可和未披露传言分开，不能由作者的兴奋跳到“密码系统已经崩溃”。

## 延伸阅读

### NVIDIA 视觉模型卡观察：图像生成器与完整工具链分开看

<a id="radar-nvidia-nemotron-model-card-observation"></a>

- 主题：能力与证据
- 来源：NVIDIA
- 来源渠道：官方
- 证据性质：项目说明
- 原始日期：未确认
- 观察日期：2026-11-26
- 链接：https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B
- 摘要：NVIDIA 的 Pixel as Code 方案把两种表示接到共同的“生成—渲染—检查”流程：视觉 token 生成栅格图，SVG、HTML/CSS 等显式程序则保留可编辑结构。当前模型卡提供的 Nemotron-Labs-Image-30B-A3B 是其中的图像生成组件，配套视觉 tokenizer、模型定义和推理代码；完整 VisualCreation harness 与 VisionCode 仍待法律审查后发布，不能把整体框架的展示与指标当成下载单一模型即可复现的能力。参考推理示例使用四张 H100 80GB，许可限非商业研究与评估，硬件和使用范围均需留意。该条为当前公开模型卡的观察，首次发布日期未确认，不作为今日新发布。

<!-- radar-visual:pixel-as-code-two-routes -->
[![视觉token经tokenizer解码为栅格图，显式程序经渲染器生成可编辑作品的两路示意](<https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B/resolve/main/assets/pixel-as-code-overview.png>)](<https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B/resolve/main/assets/pixel-as-code-overview.png>)

*左侧是视觉 token 解码成像素，右侧是 SVG、HTML、LaTeX 等程序经过渲染形成可编辑作品；底部把两路连到生成、渲染、检查的共同接口。这是框架构想与示例，不能由右侧作品倒推出当前图像模型下载包已包含完整可编辑工具链。 图片来源：[NVIDIA / Nemotron-Labs-VisualCreation](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B)。点击图片查看原尺寸。*
<!-- /radar-visual:pixel-as-code-two-routes -->
