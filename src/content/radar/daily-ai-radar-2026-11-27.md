---
title: "AI 雷达日报：2026-11-27"
date: 2026-11-27
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: false
tags: []
coverImage: /images/radar/daily-ai-radar-2026-11-27-infographic.webp
---


覆盖窗口：2026-11-26 12:00 至 2026-11-27 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [天田与日立试验工厂助手：先帮人改排程，再谈自主运行](#radar-amada-hitachi-factory)
- [网络限制无法执行，沙箱就不启动](#radar-hf-hub-network-policy)
- [文档解析的开放配方：合成数据、可验证训练与难区重读](#radar-nemotron-parse-open-data-finetuning)

## 产品与真实采用

### 交期突然改变时怎么办？天田和日立让工厂助手先提方案

<a id="radar-amada-hitachi-factory"></a>

- 来源：Hitachi / PR TIMES
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-11-26
- 链接：https://prtimes.jp/main/html/rd/p/000000084.000141666.html
- 摘要：天田与日立 11 月 26 日公布了两项验证。工厂这一侧，客户临时修改交期，助手会协助调整生产计划；机器出现异常，它会列出可能的原因、检查步骤和应对办法。负责维修服务的另一侧，团队测试了找不到相同案例时，助手能否根据已有知识提出恢复建议。双方称已完成概念验证，接下来才是把助手引入现场，以及探索能按环境变化自主动作的设备。现在完成的是给人提供决策依据的试验，不能据此认定生产线已经能自行改排程、修机器。

### Nate Grahek 用画面分类串起电视广告自动静音原型

<a id="radar-rundown-tv-ad-muter-prototype"></a>

- 来源：The Rundown AI
- 来源渠道：Newsletter
- 证据性质：作者说明
- 原始日期：2026-11-26
- 链接：https://www.therundown.ai/articles/your-ai-cheat-sheet-for-thanksgiving-dinner
- 摘要：The Rundown 的教育者 Nate Grahek 介绍个人原型：Mac 每秒截取电视画面，让模型判断正在播放比赛还是广告，再把广告判断连接到静音控制；后续还尝试在广告时段显示社交帖子、换成广播解说。它把“看见画面—做分类—触发设备动作”接成一条具体工作流，展示了小型多模态应用可以从单一、可观察任务起步。可靠性边界也很清楚：文章没有给出模型、样本量、误报漏报、端到端延迟或可复现测试协议；作者对速度、准确率和费用的描述都只是个人自报。分类错误仍可能打断比赛，个人演示不能直接当成成熟产品或通用性能基准。

## 构建与运行

### Hugging Face 沙箱可以限制外连，不支持指定策略的环境会拒绝启动

<a id="radar-hf-hub-network-policy"></a>

- 来源：Hugging Face / huggingface_hub
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-26
- 链接：https://github.com/huggingface/huggingface_hub/releases/tag/v2.5.0
- 摘要：如果一个助手只需要从模型仓库下载权重、再调用内部推理服务，它是否还应访问其他网站？huggingface_hub 2.5.0 允许创建沙箱时选择禁止所有外连，或只放行指定的网络地址和主机。限制对沙箱启动的所有进程生效。申请了网络限制而服务端无法执行时，创建操作会报错，不会悄悄退回普通联网环境。这是调用方需要主动选择的策略，并非升级后所有沙箱都会自动离线。

### Xinference 4.3.0 分配对话请求时，同时看缓存和副本负载

<a id="radar-xinference-chat-routing"></a>

- 来源：Xorbits / Xinference
- 来源渠道：GitHub
- 证据性质：项目说明
- 原始日期：2026-11-26
- 链接：https://github.com/xorbitsai/inference/releases/tag/v4.3.0
- 摘要：同一场对话的下一轮交给哪台机器？缓存里还留着上文的副本可以省去重算，但它也可能已经接了太多请求。Xinference 4.3.0 对带会话标识的对话，同时参考驻留的前缀缓存、处理中的请求和预留容量。交互请求还可给出优先级提示，倾向负载较轻的合适副本。另一项改动解决缓存如何移动：受支持的 vLLM 张量并行副本可用 NIXL 在 GPU 间直接传递前缀。选路和搬运是两笔不同的开销，实际收益取决于排队和重复输入的比例。

### Clay把GTM智能体从工具循环重构为沙盒编码智能体

<a id="radar-clay-production-gtm-agents"></a>

- 来源：Latent Space
- 来源渠道：博客、播客、Newsletter
- 证据性质：作者说明
- 原始日期：2026-11-26
- 链接：https://latent.space/p/how-clay-builds-gtm-agents-jeff-barg-head-of-ai/
- 摘要：Clay 的生产经验显示，Sculptor 从受限工具循环改成基于 Pi 的编码智能体，在云端沙盒调用 Clay CLI，并通过 Audiences 汇合 CRM 与 Gong 数据。任务仍由 BullMQ 支撑，LangSmith 用于观察轨迹；面对单表数万行触发的推理尖峰，系统加入节流、暂停恢复与租户公平控制。Clay 希望自家智能体与 Claude Code 等外部载体能力接近，使用比例也被描述为接近各半。限制是这些均为负责人访谈自述；模型仍会重复失败命令，也不能可靠诊断长轨迹，因此不少技能仍靠人工编写，后训练的成本门槛只是受访者估算。

### LMCache教程拆解独立KV缓存守护进程与非前缀复用

<a id="radar-lmcache-production-kv-cache-tutorial"></a>

- 来源：Daily Dose of Data Science
- 来源渠道：博客、Newsletter
- 证据性质：作者说明
- 原始日期：2026-11-26
- 链接：https://blog.dailydoseofds.com/p/rethinking-kv-caching-for-production-e3a
- 摘要：Daily Dose 这篇新教程解释了既有 LMCache 项目的缓存解耦：独立守护进程管理 KV 生命周期，把缓存卸载到 CPU、磁盘或远程后端，供不同请求、会话和引擎复用，避免引擎重启便丢失全部缓存。普通前缀复用依赖此前上下文一致；文档换序或组合时，不能把每份文档单独计算的 KV 原样拼接。CacheBlend 为这类非前缀复用选择性重算部分 token，以补回文档间依赖。项目 README 支持这些架构说明，但“独立进程”不意味着传输与存储没有开销，也不保证每次都命中或保持同样质量。落地时仍需测量缓存命中率、I/O 与端到端延迟，而不是只比较模型标价。

<!-- radar-visual:prefix-reuse-scope -->
[![相同系统提示和文档前缀与变化的用户问题，对应可复用与新计算KV的教学图](<https://substack-post-media.s3.amazonaws.com/public/images/9b4b874e-c487-4872-a9df-eb59252341ba_1200x900.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/9b4b874e-c487-4872-a9df-eb59252341ba_1200x900.png>)

*橙色框是重复前缀，蓝色框是每次变化的问题；复用成立的前提是模型配置及此前上下文、位置相同。图中文字把文档 KV 简写成“每次相同”，不能推广到任意换序或拼接文档；CacheBlend 正是为跨文档依赖补做选择性计算。 图片来源：[Daily Dose of Data Science / Avi Chawla](https://blog.dailydoseofds.com/p/rethinking-kv-caching-for-production-e3a)。点击图片查看原尺寸。*
<!-- /radar-visual:prefix-reuse-scope -->

### llama.cpp发布AMD基准仪表板，公开构建历史与原始结果

<a id="radar-llamacpp-amd-benchmark-dashboard"></a>

- 来源：ggml-org
- 来源渠道：博客、官方
- 证据性质：作者说明
- 原始日期：2026-11-26
- 链接：https://huggingface.co/blog/ggml-org/llamacpp-amd-bench
- 摘要：ggml-org 上线面向 AMD 本地推理的 llama.cpp 仪表板，可按硬件、模型、构建版本和量化格式查看性能。当前配置覆盖 Radeon 8060S 与 Radeon AI Pro R9700S；PP512 测 512 个输入 token 的提示处理，TG128 测零既有上下文下生成 128 个 token，另有上下文增长时的生成吞吐曲线。工作流按周运行 llama-bench，并在 Flash Attention 开关两种设置各做 10 次，图表读取公开存储桶中的 JSONL。它适合追踪测试体系内的回归与趋势，但零上下文的 token 吞吐不等于真实应用延迟，也不能代替目标机器与长上下文实测。

## 能力与证据

### NVIDIA为Nemotron Parse补齐开放数据、微调配方与DFlash2

<a id="radar-nemotron-parse-open-data-finetuning"></a>

- 来源：NVIDIA
- 来源渠道：博客、官方
- 证据性质：作者研究
- 原始日期：2026-11-26
- 链接：https://huggingface.co/blog/nvidia/building-on-nemotron-35-parse-open-data-fine-tunin
- 摘要：NVIDIA 为 Nemotron 3.5 Parse 公开三组合成数据：约 998 万图表、100 万表格及 790 万多语言 OCR 样本，并给出从配对数据生成、SFT 到 GRPO 的适配配方。训练侧先用 SFT 建立页面结构能力，再以可验证奖励约束文本、框、表格、图表事实与完成状态。推理侧 DFlash2 草稿模型最多前瞻 32 token，在单 H200、BF16 的指定测试中随并发量呈不同加速。双遍或三遍解析会重裁剪困难区域，公开结果提高 ParseBench 分数，但明确以更多请求和吞吐为代价；这些数字来自作者测试条件，不能当成所有文档、硬件或并发下的通用速度与精度结论。

<!-- radar-visual:parse-multipass-tradeoff -->
[![单遍整页解析、双遍裁切重读，以及结合独立区域检测器的三遍文档解析示意](<https://huggingface.co/datasets/nvidia/Nemotron-Parse-Blog-Assets/resolve/main/images/figure-05-multipass.png>)](<https://huggingface.co/datasets/nvidia/Nemotron-Parse-Blog-Assets/resolve/main/images/figure-05-multipass.png>)

*从上往下看：单遍直接输出整页结构；双遍重读解析器找到的表格与图表；三遍把额外检测器提出的区域也纳入重读，再合并回页面。更多局部视图有助于找回细节或漏区，但会增加请求与计算，不是三遍必然比单遍更快。 图片来源：[NVIDIA / Nemotron Parse team](https://huggingface.co/blog/nvidia/building-on-nemotron-35-parse-open-data-fine-tunin)。点击图片查看原尺寸。*
<!-- /radar-visual:parse-multipass-tradeoff -->

### ModernELECTRA用边界窗口重建兼顾小型编码器分类与嵌入

<a id="radar-modernelectra-boundary-window-reconstruction"></a>

- 来源：Knowledgator
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-11-26
- 链接：https://huggingface.co/blog/knowledgator/modernelectra
- 摘要：ModernELECTRA 保留 ELECTRA 的替换 token 检测，并增加边界窗口重建：对每个目标 token 随机取 3 至 12 token 的窗口，只用左右边界隐藏状态插值预测原 token，使末层状态保留邻域信息。31M 英文与 61M、46 语种模型均训练约一万亿 token，最长 8192。作者报告 31M 模型在 GLUE 为 86.0；但嵌入分数是在额外用 100 万 MS MARCO 三元组微调后得到，不是原始检查点直接能力。GLUE 与 XTREME 均为单次单 seed，且没有在同等一万亿 token 预算下做去掉窗口任务的受控消融，因此不足以证明增益必然来自该目标。

<!-- radar-visual:electra-boundary-window -->
[![由窗口两侧隐藏状态加权混合，预测原始词cooked而非替换词ate的动图](<https://cdn-uploads.huggingface.co/production/uploads/6405f62ba577649430be5124/0li1bf6RMNdKS6nslW9mb.gif>)](<https://cdn-uploads.huggingface.co/production/uploads/6405f62ba577649430be5124/0li1bf6RMNdKS6nslW9mb.gif>)

*动图先圈出包含目标词的窗口，再取两端状态，按与目标的距离加权混合，用来恢复原始词 cooked，而不是输入中的替换词 ate。目标词自己的状态不参与重建输入；这项辅助训练促使最终表示保留邻域信息，不代表未微调模型已是成品检索向量模型。 图片来源：[Knowledgator / ModernELECTRA](https://huggingface.co/blog/knowledgator/modernelectra)。点击图片查看原尺寸。*
<!-- /radar-visual:electra-boundary-window -->

## 产业与治理

### 能力进步与就业转型之间，还隔着部署、转行和人才培养

<a id="radar-lukefan-employment-transition-opinion"></a>

- 来源：Luke Fan / 老范讲故事
- 来源渠道：博客
- 证据性质：观点推演
- 原始日期：2026-11-27
- 链接：https://lukefan.com/2026/11/27/ai-permanent-unemployment/
- 摘要：老范的新评论回看较早的 AI 风险访谈，认为传播中的“2027 年底永久失业”混淆了能力达到专家水平的估计，与岗位真正被替代的时间。文章把问题拉回过渡过程：即使未来出现新工作，原来丢掉工作的人也未必能及时转入；如果把入门任务全部交给模型，新人又从哪里积累复核复杂结果的判断力？作者以手工织工与电话接线员等历史案例展开讨论，主张关注再培训、采用速度和责任分配，而不是用统一倒计时安排个人生活。这是对旧访谈与历史的观点整合，不是新的就业统计，也不是确认某一年会出现大规模永久失业。
