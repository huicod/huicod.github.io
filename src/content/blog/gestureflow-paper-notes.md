---
title: "[SIGGRAPHAsia2026] GestureFlow：虚拟人怎样接着自己刚做的动作，边说边比划？（摘要导读）"
description: "GestureFlow 流式共语动作生成导读。沿代理的回复音频解释分块 Diffusion Forcing、流匹配和时序上下文重采样，并区分长期漂移、音频前瞻与首个动作的等待时间。"
pubDate: "2026-11-30T16:30:00+08:00"
badge: "Paper"
tags: ["GestureFlow", "SIGGRAPH Asia 2026", "共语手势", "流式动作生成", "全身动作", "Diffusion Forcing", "Flow Matching", "时序上下文重采样", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">
<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[ACM 出版页][acm] · [出版社 PDF 入口][pdf] · [会议摘要][program] · [作者示意图][teaser]

<details class="paper-meta" open><summary>论文信息与阅读范围 · SIGGRAPH Asia 2026</summary>

*GestureFlow: Streaming Co-Speech Gesture Generation Model*。作者为北京航空航天大学的 Menghuan Li、Shuai Shen、Yang Li。ACM 于 2026 年 11 月 30 日出版，会议论文集第 46 篇，共 9 页。此次导读依据 ACM 出版摘要、正式会议摘要及作者示意图。出版社 PDF 入口在本次访问中返回摘要页，尚未取得可核对的全文、实验原表或 arXiv HTML。[ACM 出版记录][acm] · [会议记录][program]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

GestureFlow 研究的是语音持续到来时，虚拟人怎样一段接一段地生成身体、手、面部和整体运动。它在一个活动窗口中让前后动作块处于不同去噪进度，还让模型在训练时见到自己可能留下的历史误差，从而学习怎样接着一个不完美的姿态继续动。[ACM 出版摘要][acm] · [会议摘要][program]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　整句语音已知时，模型可以同时估计一段动作的起势、重音和收势。对话中的虚拟人则要在后面的语音还没全部到齐时开始动，前面已经播出的动作也不能随意改写。[会议摘要][program]

**现有痛点**　假设上一块结束时，虚拟人的右手比预期停得略高。下一块从它自己实际留下的姿态开始。如果模型训练时只见过干净、连贯的真实动作历史，就缺少练习怎样从这种偏差继续的机会。这个例子用来解释论文所说的训练与推理条件错位。[ACM 出版摘要][acm]

**核心矛盾**　过去的动作越可靠，后续动作就越容易衔接；可在实际生成中，最可靠的过去也带着模型此前的误差。长时间生成还会让一个块的偏差成为多个后续块的条件。[会议摘要][program]

**本文目标**　在流式语音条件下持续产生协调的共语动作，同时兼顾块与块之间的连续性及长段生成的稳定性。[ACM 出版摘要][acm]

**切入角度**　同一个时刻，不同动作块需要确定的程度不同。靠前、即将被后续动作依赖的块应当更确定；靠后、还在生成的块可以暂时保留更多噪声，让它在后续更新中逐步成形。[会议摘要][program]

**核心 idea**　作者分别处理两个问题。推理时，用分块 Diffusion Forcing 和活动窗口安排哪些动作先确定；训练时，用时序上下文重采样让模型适应自身造成的历史误差。[ACM 出版摘要][acm]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

首先区分两种“时间”。**动作时间**指虚拟人先起手、再伸手、最后收手的顺序；**去噪进度**指其中一块在模型内部已经被确定到什么程度。GestureFlow 允许窗口内多个动作块处于不同去噪进度。时间上靠前的低噪声块为后续提供动作上下文，尚处高噪声的块表示正在形成的后续动作。出版摘要明确写到采用流匹配目标，模型输出涵盖身体、手部、面部与全局运动。[ACM 出版摘要][acm]

<figure class="reading-figure"><a href="/paper-notes/gestureflow/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/gestureflow/architecture.svg" alt="回复语音和已生成的动作历史进入活动去噪窗口；低噪声动作块为后续高噪声块提供上下文，训练通过时序上下文重采样引入模型历史误差。" loading="lazy" /></a><figcaption>依据出版摘要与会议材料绘制的机制示意。读图时先看语音和动作历史如何进入窗口，再看已生成动作如何回到下一轮。图中的块用于解释相对去噪进度，块数和块长不代表论文超参数。点击可放大。</figcaption></figure>

### 关键设计

1. **在动作块上安排不同的去噪进度。** 若把上一个块完全做完，再从头单独生成下一个块，新块要在接缝处直接接住过去的状态。GestureFlow 把多个块放在同一活动窗口，靠后块在变得更确定以前就有较可靠的前文可用。这里的“未来块”指动作序列中较晚的位置；仅从它的存在，推不出模型提前听到了多长的未来音频。[会议方法说明][program]

2. **Diffusion Forcing 与流匹配解决不同的问题。** 前者规定窗口里的块可以处于不同噪声水平。后者是训练目标，直观上让模型学习怎样把含噪的运动状态向干净动作推进。仅凭这一点还不能推出单步就能生成整段动作；具体采样多少步、每步更新几块，需要看原文设置。[ACM 出版摘要][acm] · [Diffusion Forcing 原论文][df]

3. **用时序上下文重采样练习接住自己的错误。** 真实动作里的历史轨迹通常自洽；模型连续生成时留下的误差还可能跨帧相关。例如一只手连续数帧都停得略高，与每帧关节独立抖动，需要不同的应对方式。作者明确说训练中引入由模型产生、具有时间结构的历史误差。怎样取得这些历史、以什么比例和真实历史混用，摘要未披露。作者把整套框架称为 *teacher-free*，这也不能推出训练无需配对语音和动作数据。[ACM 出版摘要][acm] · [会议摘要][program]

### 一个完整例子

作者的会议示意图从一名真人与对话代理交谈开始。图里的箭头先从代理连到它的**回复音频**，再连到 GestureFlow。上方展示了回复中的几段语音以及灰色虚拟人的多个姿态。这个接口关系很重要：手势要配合的是虚拟人自己正在说的话，回复内容已经由上游生成。[作者示意图][teaser]

沿着这个例子，设想虚拟人正在说图中出现的 *right now*，后来又说到 *memories*。当后一句到达时，生成器能利用已经形成的上身和手势作为上下文，继续生成后面的动作。若前一块手臂收得比预期慢，时序上下文重采样针对的就是这种带偏差的衔接条件。后半段是对机制的教学说明；图中没有逐词对齐标注，无法据此说某个词必然触发某个手势。[会议摘要与示例][program]

### 训练与推理

训练时可确认的两项信息是流匹配目标，以及模型自身历史误差参与训练。推理时可确认的接口是语音、模型生成的动作历史和持续输出的整体动作。现有资料没有给出骨架或脸部参数维度、音频编码器、活动窗口长度、语音前瞻量或采样器设置。这些细节会影响和其他流式系统的比较。[ACM 出版摘要][acm]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

作者在摘要中报告，系统在流式条件下能实时持续生成较长动作，并称动作质量具有竞争力。现可核实的资料只支持定性结论。下表标出读论文原表时最值得分开的三项。[会议摘要][program]

| 要回答的问题 | 需要的测量 | 出版摘要能确认什么 |
|---|---|---|
| 听到回复后，多久看见第一个动作？ | 音频缓冲或前瞻、首块计算时间、实际首帧等待时间 | 作者报告实时生成，未列首帧延迟 |
| 已经开始播放后，能否持续跟上语音？ | 每块处理耗时、每块覆盖的动作时长、硬件 | 作者报告支持流式长段生成，未列相应数值 |
| 生成越久，接缝和姿态是否越不自然？ | 测试时长和各时段质量，最好另有块边界指标 | 作者将漂移与跨块不连续列为问题，摘要未列分时段结果 |

### 消融实验

最能区分两项设计贡献的对照，是固定窗口和采样预算，仅改变训练时是否使用带模型误差的历史，再检查后期生成的质量。若还要判断不同块去噪进度的作用，则需固定历史处理方式，比较窗口调度。这里列出的是如何检验这些解释；尚未核实作者实际采用的消融设置、指标与数值。[ACM 论文入口][acm]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **一个接缝有两类成因。** 下一块可能因为没得到足够的前文而衔接生硬，也可能因为已有前文偏离了训练分布而接错。活动窗口改善的是可用上下文，历史重采样改善的是模型训练时见过的上下文类型。这一区分解释了为什么作者需要两项设计。[会议摘要][program]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **实时吞吐和交互响应要分别计时。** 即使生成一秒动作的计算时间短于一秒，用户仍可能要等足够的音频到达。对于示意图中的对话代理，端到端等待还取决于上游何时给出第一段回复音频。[ACM 出版摘要][acm] · [作者应用示意][teaser]
- **协调动作与执行语义指令是两个评测问题。** 作者图展示说话时人体在动。若要求说到某个词时准确指到屏幕左上角，还需要目标位置、命中时刻与手部误差等证据；目前资料只能支持语音驱动的整体动作生成。[作者示意图][teaser]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **Diffusion Forcing（NeurIPS 2024）。** 原方法允许序列中的不同位置处于不同噪声水平。GestureFlow 把这个思路用在共语动作块上，并在长段生成时额外处理模型自己的历史误差。[Diffusion Forcing 原文][df] · [GestureFlow 出版摘要][acm]
- **RDLA（AAAI 2026）。** 两者都让时间上相邻的位置处于不同去噪进度。RDLA 研究滚动噪声阶梯和多帧并行去噪带来的加速；GestureFlow 另强调训练时面对已带偏差的历史。RDLA 报告的采样速度只适用于其自身的设置。[RDLA 原文][rdla] · [站内 RDLA 解读](/blog/aaai2026-rdla/)
- **GestureFAR。** 它把历史动作压入因果状态，再逐个生成连续动作潜变量，并蒸馏负责采样的流模型。GestureFlow 明确采用无需教师模型的分块 Diffusion Forcing。两者的方法区别在于生成与接续动作的单位、去噪安排及训练方式；要比较响应速度还需统一计时口径。[GestureFAR 原文][far] · [站内 GestureFAR 解读](/blog/arxiv2026-gesturefar/)

<span id="reading-8" class="reading-anchor"></span>

## 来源

- **论文。** [ACM 出版页][acm] · [出版社 PDF 入口][pdf] · [会议日程与摘要][program] · [作者示意图][teaser]
- **阅读版本。** 截至 2026 年 11 月 30 日，本篇为摘要导读，架构图为机制重绘。实验原表、数值消融及公开实现未核实，未运行模型。

</div>

[acm]: https://doi.org/10.1145/3829340.3842355
[pdf]: https://dl.acm.org/doi/pdf/10.1145/3829340.3842355
[program]: https://sa2026.conference-schedule.org/presentation/?id=papers_2457&sess=sess132
[teaser]: https://sa2026.conference-schedule.org/wp-content/linklings_snippets/representative_images/WZZKkg45o84jotdV.jpg
[df]: https://papers.neurips.cc/paper_files/paper/2024/hash/2aee1c4159e48407d68fe16ae8e6e49e-Abstract-Conference.html
[rdla]: https://arxiv.org/html/2503.10488v3
[far]: https://arxiv.org/abs/2609.21576
