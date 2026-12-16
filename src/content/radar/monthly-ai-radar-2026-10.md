---
title: "AI 雷达月报：2026 年 10 月"
date: 2026-11-01
category: radar
cadence: monthly
draft: false
plainSummary: "沿着一次委托从授权、路由、执行到验收，回看十月的代理工程：省下了谁的工作，又把成本移到了哪里？"
difficulty: intermediate
tags: [AI Engineering, Agents, Evaluation]
lang: zh
coverImage: /images/radar/monthly-ai-radar-2026-10-infographic.webp
---

## 本期范围

2026-10-01 至 2026-10-31（日本时间），按十月31期日报的收录窗口回看。引用日期为日报收录日，不把旧文、仓库观察或教学实验当成本月首发。

## 月度综述

想象一份拖到第二天才获批的采购申请。昨晚运行的代理能否在电脑合盖后读到附件？今天的审批人看到的仍是同一版报价吗？如果最终送出了两次，昨晚省下的推理费还值不值？把十月的材料顺着这份假想申请排开，能发现各篇文章里“完成”的含义并不一样：有的算一次调用，有的算一份提交，真正接手的人却需要一份有依据、只执行一次的结果。

## 月度主线

### 1. 谁可以打开文件，和任务在哪台机器跑，是两道问题

十月初，Cowork 把新任务移到云端，但要取用关联文件夹里的本地文件，仍须桌面应用保持连接。月末的 OpenBot 给出了反向案例：即使服务就在本地，单用户示例也把能连进来的人都视为管理员。再看 OpenAI 的训练环境，模型可以在预先缓存的网页上练习浏览，接触的内容由环境限定。三个例子分别在问文件是否可达、调用者是谁、运行时能连向哪里。上线前，最好把“电脑断线”“换个用户进入”“改用实时网页”各试一次，观察系统会停下、报错，还是沿用旧资料。

关键佐证：

- [Cowork 转向云端执行：本地文件访问仍依赖桌面连接（2026-10-06）](https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile)
- [OpenBot观察：把电脑、动作授权与审计放进同一代理工作台（2026-10-31）](https://github.com/CopilotKit/OpenBot)
- [前沿训练隔离：模型不能随意联网，不等于基础设施完全拔掉网线（2026-10-24）](https://openai.com/index/securing-our-frontier-model-training-environment)

### 2. 三次路由选择，三种不同的账单

LangChain 的 Open SWE 按首条请求选模型，试验中每个编码任务的费用中位数下降 64%，但合并率差异不显著并不能证明质量完全相同。Asana 的 144 次浏览器实验换了一个问题：同样的网页历史，为什么每步还在重新付费？频繁删截图会破坏此前相同的前缀，批量清理反而给缓存留下了复用时间。到了多副本服务，即使前缀没变，也可能被轮询送往没有缓存的机器。于是选模型、保留历史、选择执行副本需要三种记录：任务难度、前缀变更点和副本等待时间。不能把三项实验的节省比例连乘。

关键佐证：

- [LangChain 将模型路由放在了解任务的运行框架里（2026-10-02）](https://www.langchain.com/blog/how-to-build-a-model-router-in-the-harness)
- [Asana：固定缓存前缀与批量清理截图，降低浏览器代理成本（2026-10-10）](https://openai.com/index/asana-browser-agent/)
- [前缀感知路由：让请求找到已经持有 KV 缓存的副本（2026-10-30）](https://blog.dailydoseofds.com/p/prefix-aware-llm-routing-clearly)

### 3. 提交数上升，先看仓库和沙箱在重复搬什么

GitHub 的 Octoverse 显示，含代理配置文件的新仓库平均提交量约为不含配置文件的新仓库的八倍。仓库的规模、活跃程度和开发方式可能本就不同，不能从这个比例推算个人产出。另两篇工程记录解释了活动增多会给系统带来什么：Anthropic 的 Scion 把变更元数据和文件内容分开，让使用者按需取内容；Modal 则让虚拟机内的文件系统处理元数据，减少反复跨边界查询。若一条流水线接连检出同一棵目录，可以先比对传输了多少内容、做了多少小文件查询，再判断是否真有必要增加机器。

关键佐证：

- [Anthropic：Scion把代理规模的源码控制拆成元数据与文件内容（2026-10-14）](https://www.anthropic.com/engineering/redesigning-source-control)
- [Modal沙箱架构重构：基于virtio-blk与客户机ext4优化元数据访问（2026-10-19）](https://modal.com/blog/vm-sandbox-filesystem)
- [Octoverse 2026报告：提交量激增背后的统计方法学（2026-10-29）](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)

### 4. 把“答错了”拆成遗漏、动摇和读错

FDE-Gym 的 95 个模拟交付任务里，最佳配置只有 14 个同时达到至少 0.8 分且无事故。模型往往没问出客户未明说的限制。FairStress 则固定履历内容，成对改变身份线索与说服措辞，追问原本正确的选择会不会被推翻。再往前查，日报收录的 OCR 对比只抽取 150 页，表格、手写和旋转页的错误可能完全不同。假设一份采购申请被错误退回，排查顺序就很具体：先核对金额有没有读对，再查是否问出了例外条款，最后重放相同材料看结论是否因措辞改变。

关键佐证：

- [FDE-Gym发布：模拟客户环境下的端到端交付评估基准（2026-10-19）](https://arxiv.org/abs/2610.22350)
- [FairStress：同一组强弱履历，换了身份后会更容易被游说吗？（2026-10-21）](https://huggingface.co/blog/allenai/fairstress)
- [OCR选型看文档切片：总体领先不等于表格最好（2026-10-28）](https://blog.dailydoseofds.com/p/which-ocr-solution-works-best-for)

### 5. 把一次交付交给第二个团队

OpenAI 的驻场工程案例中，一些客户专用逻辑后来被整理成技能与插件。在另一家客户那里，复用遇到的第一个问题可能是“为什么引用的是旧规则”。LangChain 在合成保险材料上的 OpenWiki 实验里，跨文档题的准确率从仅搜索时的 0.10 升至 0.52，引用却未必稳定；材料编译和更新也有成本。同一团队的异步子代理设计又引入时间差：任务返回时，主流程可能正在等人审批。真正交给第二个团队的，应包括引用的是哪版文件、哪一步已获批准、哪些结果要作废重算。

关键佐证：

- [FDE：先找出真实部署缺口，再把可以通用的部分还给产品（2026-10-23）](https://openai.com/index/forward-deployed-engineering-means)
- [LangChain发布OpenWiki与证据图谱记忆评测（2026-10-29）](https://www.langchain.com/blog/building-agent-memory-openwiki-graphs)
- [Managed Deep Agents v0.10：浏览器与异步子代理接入同一运行时（2026-10-30）](https://www.langchain.com/blog/managed-deep-agents-browser-use-and-asynchronous-subagents)

## 月内演进

### 2026-10-01〜2026-10-04

Open SWE 把模型选择放到能读懂请求的编排层。一个线程固定一种模型，后续需求变难时仍需另作处理。

### 2026-10-05〜2026-10-11

Cowork 与 Asana 把注意力从模型挪到了输入：一个要能取回文件，一个要避免反复处理已经见过的页面。

### 2026-10-12〜2026-10-18

Scion 让“所有人都保留完整镜像”的开销显形。共享元数据之后，还要说明文件内容何时下载。

### 2026-10-19〜2026-10-25

从 FDE-Gym 到 FairStress，失败开始能按交互步骤定位：一句关键限制始终没被问出来，和听到反对意见就改错答案，需要两套测试。

### 2026-10-26〜2026-10-31

月底的 OpenWiki 与异步执行让两个时间点都值得保留：当初用什么依据做决定，结果送回时它是否仍然有效。

## 仍需讨论的问题

### 电脑离线还能交付吗？

把缺失文件、过期副本和权限拒绝分成三种结果。前两种可能需要等同步，最后一种必须先核对授权。

### 更低的费用由谁承担了差额？

同样数量的验收通过件，比较模型费、维护索引的工时与人工返工时间，尤其检查低频任务能否摊薄前置投入。

### 能复现答案就够了吗？

对照旧规则和新规则分别重跑。若两次答案一致，既可能是判断稳定，也可能是根本没取到新版。

## 下月观察

十一月可以跟踪同一批跨天审批任务：多少次在断线后接上了原稿，多少次发现了原文更新，多少次需要重新请人确认。把重试和人工时间都算进去，再与只能在单次会话里完成的旧流程比较。

## 📬 Newsletter 精选

### 提示缓存与语义缓存：前者复用计算，后者需要证明旧答案仍适用

- 来源：ByteByteGo
- 日期：2026-10-21；日报收录：2026-10-22
- 链接：https://blog.bytebytego.com/p/llm-prompt-caching-versus-semantic
- 摘要：两类缓存都省重复工作，但复用的对象不同。提示缓存复用完全相同输入前缀的 KV 状态，减少 prefill 计算，仍要为新问题解码；语义缓存则寻找意思相近的问题，直接返回旧答案，因而还必须判断适用条件与时效。

### Temperature 0 只去掉采样随机性，批次仍会影响输出

- 来源：Daily Dose of Data Science
- 日期：2026-10-26；日报收录：2026-10-27
- 链接：https://blog.dailydoseofds.com/p/why-temperature-0-isnt-deterministic
- 摘要：Temperature 0 通常每步选最大 logit，不再随机抽样；但最大值的计算仍可能随服务端执行形状改变。动态批次改变归约拆分和浮点加法顺序，两个接近的 Token 分数可能互换，一次分叉又会改变后续生成的全部前缀。若线上偶发差异，除了保存提示和模型版本，还应在相同和不同负载下分别重复，定位第一次分叉。
