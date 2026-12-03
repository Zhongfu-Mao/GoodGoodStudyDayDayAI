---
title: "AI 雷达日报：2026-12-03"
date: 2026-12-03
category: radar
cadence: daily
radarFormat: 2
lang: zh
draft: true
tags: []
---

覆盖窗口：2026-12-02 12:00 至 2026-12-03 12:00（日本时间，起点不含、终点含）。

## 本期重点

- [在模拟客服通话里，日语语音代理把字母 Q 记成了数字 9。EVA 把通话和后台工单并排，找出了英语排行榜看不见的错误。](#radar-eva-multilingual-voice-agents)
- [LangChain 给自家文档助手换了主模型。新模型每千问 12 美元，旧主模型为 20 美元。用户等回答的时间约为原来的两倍。](#radar-langchain-docs-traces-answer-dpo)
- [MolmoWeb 2 的网页任务成功率在强化学习后从 64.8% 升到 75.3%。拒绝率的跃升，发生在更早的监督微调阶段。](#radar-molmoweb-2-live-rl)

## 能力与证据

### 来电者说清了是字母 Q，日语客服仍把 9 写进工单

<a id="radar-eva-multilingual-voice-agents"></a>

- 来源：ServiceNow AI Research
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-12-02
- 链接：https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual
- 摘要：在 ServiceNow 的一通模拟 IT 客服电话里，来电者念的是诊断码。字母 Q 和数字 9 在日语里都可以读作「きゅう」。来电者特意说明那一位是字母，语音代理提交工单时仍填了 9。要发现这个错误，得把通话里纠正过的字符与后台实际收到的值对一遍。

研究者把 213 个企业服务场景本地化到九种语言，测试了六套系统。EVA-A 同时衡量任务完成、对已知信息的忠实程度以及语音保真度。按单次通过率（pass@1）计算，Cartesia Managed Agents 和 ElevenAgents 在英语中以 86% 和 79% 位居前二。换成日语，两者降至 32% 和 26%，同场的 Gemini 3.8 Live Extended Thinking（Low）为 50%。英语每个场景跑三次，其他语言各一次。

<!-- radar-visual:eva-japanese-q-nine -->
[![EVA日语模拟通话中，来电者指定字母Q，代理却将数字9填进诊断代码字段](<https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/NgNwFI9wZm0I5mlQqoVsb.png>)](<https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/NgNwFI9wZm0I5mlQqoVsb.png>)

*对照两排诊断代码，唯一标红的差异是 Q 被换成 9；日语同音虽能解释混淆，但来电者已明确说是字母，工具仍提交了错误值。下方三项检查分别关注转写、事实忠实性和纠正是否推进，而非只问语音是否流利。 图片来源：[ServiceNow AI Research / EVA-Multilingual](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual)。点击图片查看原尺寸。*
<!-- /radar-visual:eva-japanese-q-nine -->

### MolmoWeb 2 的网页操作和拒绝有害请求，在不同训练阶段进步

<a id="radar-molmoweb-2-live-rl"></a>

- 来源：Ai2 / AllenAI
- 来源渠道：博客
- 证据性质：作者研究
- 原始日期：2026-12-02
- 链接：https://huggingface.co/blog/allenai/molmoweb2
- 摘要：Ai2 开放了三种规模的网页代理及其训练数据和代码。在 Online-Mind2Web 上，27B 模型经监督微调后，能在真实网站上完成 64.8% 的任务。随后让它在网站上实际尝试，再用整段操作的成败做强化学习，成功率升至 75.3%。

另一项测试给代理 111 个有害请求，区分它主动拒绝和被网站挡住等情形。27B 模型的拒绝率从 61.9% 升至 95.5%，变化发生得更早，在第二阶段监督微调之后。这一阶段同时加入了约 4,000 个拒绝样例和更难的浏览任务。后续强化学习提高了任务成功率，拒绝率仍为 95.5%。

<!-- radar-visual:molmoweb2-refusal-stages -->
[![MolmoWeb 2 27B在三个训练阶段的有害请求拒绝率：61.9%、95.5%、95.5%](<https://www.datocms-assets.com/64837/1796195576-image5.png>)](<https://www.datocms-assets.com/64837/1796195576-image5.png>)

*看横轴的三个训练阶段：拒绝率的跃升出现在加入拒绝样例的第二阶段监督微调，强化学习后保持不变；这张图测的是 WebTailBench-Refusals 上的有害请求拒绝率，不是网页任务成功率或真实部署安全保证。 图片来源：[Ai2 / MolmoWeb 2](https://huggingface.co/blog/allenai/molmoweb2)。点击图片查看原尺寸。*
<!-- /radar-visual:molmoweb2-refusal-stages -->

## 构建与运行

### LangChain 换掉了文档助手的主模型，每千问少花 8 美元

<a id="radar-langchain-docs-traces-answer-dpo"></a>

- 来源：LangChain Labs
- 来源渠道：博客
- 证据性质：作者实测
- 原始日期：2026-12-02
- 链接：https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces
- 摘要：文档助手搜了一下，就断言某项功能不存在。LangChain 在训练时淘汰的回答里，约五分之一有这个毛病。团队用自家助手的真实问答构造训练题，拿 GLM 5.3 Flash 生成的最终答案两两比较，让模型学哪一个更好。搜索步骤没有直接参与打分，微调后每题的工具调用次数却比基座多了 33%。

团队把线上流量均分给三个模型。每千问费用分别是旧主模型 Gemini 3.5 Flash Lite 的 20 美元、未微调 GLM 的 9 美元、微调 GLM 的 12 美元。微调版和旧主模型的对话中，有追问的分别占 36% 和 41%，微调版的回答耗时约为旧主模型的两倍。LangChain 最终选了微调版做主模型，理由是开发者可能真的照着一个不存在的 API 去写代码。

### 在 Ramp，AI 可以审代码，谁来按合并键？

<a id="radar-ramp-inspect-review-buddy"></a>

- 来源：The Pragmatic Engineer / Ramp
- 来源渠道：播客、Newsletter
- 证据性质：作者说明
- 原始日期：2026-12-02
- 链接：https://newsletter.pragmaticengineer.com/p/how-ramp-builds-with-ai
- 摘要：Ramp 工程师把拉取请求（PR）标为可审后，Review Buddy 会另开一个 Inspect 会话读改动、留意见，写代码的会话可以修正或解释。前端另有测试代理在演示环境实际操作应用、截取修改前后的画面。受访者说，几乎每个已合并的前端 PR 里都能看到这组对照。

据 Ramp 的两位受访者介绍，部分 PR 会进入第三个 Inspect 会话，由 Stamp Buddy 判断是否需要第二个人签字。有些代码区域始终要求人工审核。即便省了第二次签字，最后点击合并的仍是工程师。访谈从 49:32 起讲审查，52:17 起专门解释最终合并责任。

### 发票 JSON 格式合规率从 62% 升到 82%，金额还要另查

<a id="radar-dailydose-grpo-json-schema"></a>

- 来源：Daily Dose of Data Science / Avi Chawla
- 来源渠道：Newsletter、博客
- 证据性质：作者实测
- 原始日期：2026-12-03
- 链接：https://blog.dailydoseofds.com/p/training-an-llm-to-generate-reliable-897
- 摘要：Avi Chawla 用 200 条发票提取指令微调 Qwen3-8B，每题生成四个候选，用 GRPO 让模型多学奖励较高的回答。判分只看两件事。输出解析不成 JSON 得 0 分，能解析但字段不符合规定得半分，结构和类型都过关得满分。

在留下测试的 50 条指令上，符合 JSON Schema 的输出从 62% 增至 82%。假设一张发票的金额是 120，模型填成 210，只要其余字段和结构合规，这个评分器照样给满分。要知道能否把结果入账，还得逐项核对原票上的金额、币种、日期和供应商。

<!-- radar-visual:grpo-local-remote-loop -->
[![GRPO教程中本地Python循环连接策略训练器、可选参考训练器和推理部署的四步关系图](<https://substack-post-media.s3.amazonaws.com/public/images/30ecb68b-fa0c-4782-9e22-08547af1db5e_680x390.png>)](<https://substack-post-media.s3.amazonaws.com/public/images/30ecb68b-fa0c-4782-9e22-08547af1db5e_680x390.png>)

*顺着编号看，本地 Python 先采样候选，再把训练所需计算交给策略训练器，保存并同步新权重后继续采样；参考训练器在图中标为可选。本地负责控制循环，重计算在远程 H200 上，不表示笔记本电脑能独立完成这次训练。 图片来源：[Daily Dose of Data Science / Avi Chawla](https://blog.dailydoseofds.com/p/training-an-llm-to-generate-reliable-897)。点击图片查看原尺寸。*
<!-- /radar-visual:grpo-local-remote-loop -->

## 产品与真实采用

### 演讲前一天，dot 发现第 37 页把文件大小的条件写反了

<a id="radar-leave-a-nest-dot-human-approval"></a>

- 来源：OpenAI / Leave a Nest
- 来源渠道：官方
- 证据性质：官方宣称
- 原始日期：2026-12-02
- 链接：https://openai.com/business/customer-stories/leave-a-nest/
- 摘要：日本公司 Leave a Nest 的 CIO George Yoshida 已和同事确认，Slack 手机应用可以打开小于 1 MB 的 HTML 文件。可他的演讲稿第 37 页还写着「至少 1 MB」。据 OpenAI 发布的客户案例，他使用的 OpenAI 助手 dot 主动对照两处信息，给出了替换文案，还建议万一来不及改稿，上台时该怎样口头更正。dot 在提醒中写明，幻灯片仍是原稿。

同一家公司也让 dot 执行变更。员工在 Slack 申请提高 ChatGPT 使用额度，Yoshida 逐条审核，随后指示 dot 修改额度。

## 产业与治理

### OpenAI 企业用户把更多请求交给了前沿推理模型

<a id="radar-openai-frontier-reasoning-demand"></a>

- 来源：OpenAI Economic Research
- 来源渠道：官方
- 证据性质：作者研究
- 原始日期：2026-12-02
- 链接：https://openai.com/index/the-demand-for-frontier-intelligence/
- 摘要：OpenAI 统计了 4 月 20 日至 11 月 22 日自家平台的用量。样本里，每位活跃企业用户每周发给前沿推理模型的请求，期末达到期初的 3.5 倍。用同样的口径看所有模型，则为 1.4 倍。这说明在这些用户的工作里，推理模型拿到的请求份额在上升。

这种变化能否用模型进步来解释？团队比较了 19 个部门。GPT-5.6 相对 GPT-5.5 在 GDPval 上的得分提升，与对应部门推理请求份额增长的相关系数为 0.34。这 19 个部门的相关性有限，文章正文没有给出显著性检验结果，观察期内还有新模型上线。仅凭这些用量数据，无法判定性能提升促成了多少新增请求。

## 延伸阅读

### 图表里的小字，模型接收到时还剩多少？

<a id="radar-bytebytego-visual-embeddings"></a>

- 主题：能力与证据
- 来源：ByteByteGo
- 来源渠道：Newsletter、博客
- 证据性质：作者说明
- 原始日期：2026-12-02
- 链接：https://blog.bytebytego.com/p/how-llms-see-a-picture
- 摘要：ByteByteGo 这篇入门讲解适合拿一张难读的图表对照着看。在常见架构里，图像被切成小块，视觉编码器提取特征，连接层再把它们转换成语言模型能接收的向量。整个过程可以直接保留位置和形状信息，无须先为图片写一段说明。

如果分块尺寸固定，图片宽、高各翻一倍，原始块数会变成四倍。实际模型还可能先缩图或再压缩特征。排查小字识别失败时，可以把同一张图的全图和局部裁剪分别送入模型，比较哪一种输入能让它读对。

### 如果能完美预测一个细胞，研究者会改做哪项实验？

<a id="radar-sri-kosuri-experiment-selection"></a>

- 主题：构建与运行
- 来源：Latent Space / Sri Kosuri（Octant Bio）
- 来源渠道：播客
- 证据性质：观点推演
- 原始日期：2026-12-02
- 链接：https://latent.space/p/why_llms_may_get_the_scientific_method_before_they_get_biology_sri_kosuri_octant/
- 摘要：Octant 联合创始人 Sri Kosuri 在访谈里给「虚拟细胞」出了一道题。即使模型能完美预测一次干预后的基因表达，在研究经费有限的情况下，这个预测会改变哪项实验的优先级？听这段访谈时，值得留意的是他怎样区分「把已知信息整理好」和「据此作出更好的选择」。

他的团队已用内部软件汇集候选项目和测量记录，给研究者提供线索。让代理和资深研究者分别选择下一步，然后比较结果，是他提出的验证办法。他在节目 1:06:49 谈如何分配预算，1:08:33 提出与资深研究者对照，两者的胜负还有待验证。
