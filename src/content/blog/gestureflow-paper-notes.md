---
title: "[SIGGRAPHAsia2026] GestureFlow：虚拟人怎样接着自己刚做的动作，边说边比划？"
description: "从回复音频到滚动生成的全身动作，读懂 GestureFlow 怎样用模型自己的历史训练。核对 BEAT2 主表、消融、后续块耗时和一分钟动作漂移，并区分计算延迟与音频前瞻。"
pubDate: "2026-11-30T16:30:00+08:00"
badge: "Paper"
tags: ["GestureFlow", "SIGGRAPH Asia 2026", "共语手势", "流式动作生成", "全身动作", "Diffusion Forcing", "Flow Matching", "时序上下文重采样", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">
<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[本站 HTML 阅读版（可翻译）][reader] · [原文 PDF](/paper-notes/gestureflow/fulltext/source.pdf) · [ACM 出版页][acm] · [会议摘要][program] · [作者示意图][teaser]

<details class="paper-meta" open><summary>论文信息与阅读范围 · SIGGRAPH Asia 2026</summary>

*GestureFlow: Streaming Co-Speech Gesture Generation Model*。作者为北京航空航天大学的 Menghuan Li、Shuai Shen、Yang Li。ACM 于 2026 年 11 月 30 日出版，会议论文集第 46 篇，共 9 页。2026 年 11 月 30 日的初稿依据会议摘要；本次已用九页会议终稿核对模型、主表、消融与计时，并提供作者以 CC BY 4.0 许可发布的原文及其 HTML 阅读版。[ACM 出版记录][acm] · [会议记录][program]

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

首先区分两种“时间”。**动作时间**指虚拟人先起手、再伸手、最后收手的顺序；**去噪进度**指其中一块在模型内部已经被确定到什么程度。GestureFlow 允许窗口内多个动作块处于不同去噪进度。时间上靠前的低噪声块为后续提供动作上下文，尚处高噪声的块表示正在形成的后续动作。模型把上身、手、下身与脸部交给四个区域因果 VAE，再以流匹配训练带有空间和时间注意力的去噪器。共享的去噪器协调各区域，最后分别解码并拼回全身 SMPL-X 动作。[原文 §3 及图 3](/paper-notes/gestureflow/fulltext/#section-86)

<figure class="reading-figure"><a href="/paper-notes/gestureflow/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/gestureflow/architecture.svg" alt="回复语音和已生成的动作历史进入活动去噪窗口；低噪声动作块为后续高噪声块提供上下文，训练通过时序上下文重采样引入模型历史误差。" loading="lazy" /></a><figcaption>依据出版摘要与会议材料绘制的机制示意。读图时先看语音和动作历史如何进入窗口，再看已生成动作如何回到下一轮。图中的块用于解释相对去噪进度，实际配置为五块活动窗口，每块三个潜变量，见原文图 3 与 §4.2。点击可放大。</figcaption></figure>

### 关键设计

1. **在动作块上安排不同的去噪进度。** 若把上一个块完全做完，再从头单独生成下一个块，新块要在接缝处直接接住过去的状态。GestureFlow 把多个块放在同一活动窗口，靠后块在变得更确定以前就有较可靠的前文可用。这里的“未来块”指动作序列中较晚的位置；每个高噪声块都需要对齐的音频条件，因此窗口会引入语音前瞻。[原文 §5](/paper-notes/gestureflow/fulltext/#section-142)

2. **Diffusion Forcing 与流匹配解决不同的问题。** 前者规定窗口里的块可以处于不同噪声水平。后者是训练目标，直观上让模型学习怎样把含噪的运动状态向干净动作推进。作者在五块活动窗口中安排十个去噪子步，同一块里的三个动作潜变量共享噪声水平。[模型设置](/paper-notes/gestureflow/fulltext/#section-105) · [Diffusion Forcing 原论文][df]

3. **用时序上下文重采样练习接住自己的错误。** 真实动作里的历史轨迹通常自洽；模型连续生成时留下的误差还可能跨帧相关。例如一只手连续数帧都停得略高，与每帧关节独立抖动，需要不同的应对方式。作者明确说训练中引入由模型产生、具有时间结构的历史误差。训练先使用真实历史，再用当前模型产生的上下文练习纠正偏差。作者的 *teacher-free* 指没有外部教师模型，训练仍使用配对的语音与动作。[原文 §3.2.2](/paper-notes/gestureflow/fulltext/#section-76)

### 一个完整例子

作者的会议示意图从一名真人与对话代理交谈开始。图里的箭头先从代理连到它的**回复音频**，再连到 GestureFlow。上方展示了回复中的几段语音以及灰色虚拟人的多个姿态。这个接口关系很重要：手势要配合的是虚拟人自己正在说的话，回复内容已经由上游生成。[作者示意图][teaser]

沿着这个例子，设想虚拟人正在说图中出现的 *right now*，后来又说到 *memories*。当后一句到达时，生成器能利用已经形成的上身和手势作为上下文，继续生成后面的动作。若前一块手臂收得比预期慢，时序上下文重采样针对的就是这种带偏差的衔接条件。后半段是对机制的教学说明；图中没有逐词对齐标注，无法据此说某个词必然触发某个手势。[会议摘要与示例][program]

### 训练与推理

被冻结的 wav2vec 2.0 提供分层语音特征，动作端使用 128 维区域潜变量。去噪器含八个 DiT 块，音频条件送入第 0、3、7 块。两阶段各训练 5,000 步：先用真实历史，再做时序上下文重采样。开始说话时，从短噪声窗口逐步扩展，无需指定起始姿态。稳定生成时复用一个历史块，以 30 FPS 每次输出 12 帧。[原文 §3.2–4.2](/paper-notes/gestureflow/fulltext/#section-105)

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

作者在 BEAT2 的 Standard Speaker-2 设置下评测，按 85% / 7.5% / 7.5% 划分训练、验证与测试。下表摘取原表 1 的流式方法，BC 越接近真实动作 **0.703** 越好。“+ Face”表示同一系统连面部一起生成。[完整表 1，含离线方法](/paper-notes/gestureflow/fulltext/#section-107)

| 流式方法 | FGD ↓ | BC → 0.703 | Diversity ↑ | 面部 MSE ↓ |
| --- | ---: | ---: | ---: | ---: |
| LiveGesture | 4.51 | 0.783 | 13.31 | — |
| GestureFlow | 4.28 | 0.786 | 13.66 | — |
| LiveGesture (+ Face) | 4.57 | 0.794 | 13.91 | 1.241 |
| GestureFlow (+ Face) | 4.573 | 0.788 | 12.941 | 3.476 |

只评身体时，GestureFlow 的 FGD 更低；加入面部后，两者的 FGD 接近，面部误差则是 LiveGesture 更低。原表 3 单卡、批量 1 的完整生成与解码耗时为首块 **0.329 秒**、后续每块 **0.119 秒**，每块对应 0.4 秒动作，稳定阶段实时因子为 **0.298**。这些数字未包含等待未来块对应音频到达的时间。[原文表 3、§5](/paper-notes/gestureflow/fulltext/#section-129)

### 消融实验

原表 2 分别改变架构、训练历史和时间步采样。以下摘取历史与架构对照的 FGD。直接给历史加入人工噪声的结果比只用真实历史更差，而使用模型产生的历史取得最低 FGD，说明模拟实际滚动时的误差类型很重要。[完整表 2](/paper-notes/gestureflow/fulltext/#section-119)

| 设置 | FGD ↓ |
| --- | ---: |
| 移除空间注意力 | 9.644 |
| 移除时间注意力 | 25.232 |
| 仅用真实历史 | 5.409 |
| 使用人工扰动历史 | 9.961 |
| 完整模型 | 4.28 |

原文还生成了十段 60 秒的全身动作，排除面部，使用 10 秒滑窗计算局部 FGD。图 6 中，时序上下文重采样的曲线较为稳定，固定真实历史训练的曲线则在后段上升。这项测试直接观察长段漂移，其分段 FGD 与表 1 的全测试集数值不能直接横比。[图 6 与评测口径](/paper-notes/gestureflow/fulltext/#section-137)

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
- **阅读版本。** 本次按九页会议终稿核对表 1–3 和图 6，数值均为作者报告，未在本机重跑模型。[英文全文 HTML][reader] · [会议终稿 PDF](/paper-notes/gestureflow/fulltext/source.pdf)

</div>

[reader]: /paper-notes/gestureflow/fulltext/
[acm]: https://doi.org/10.1145/3829340.3842355
[pdf]: https://dl.acm.org/doi/pdf/10.1145/3829340.3842355
[program]: https://sa2026.conference-schedule.org/presentation/?id=papers_2457&sess=sess132
[teaser]: https://sa2026.conference-schedule.org/wp-content/linklings_snippets/representative_images/WZZKkg45o84jotdV.jpg
[df]: https://papers.neurips.cc/paper_files/paper/2024/hash/2aee1c4159e48407d68fe16ae8e6e49e-Abstract-Conference.html
[rdla]: https://arxiv.org/html/2503.10488v3
[far]: https://arxiv.org/abs/2609.21576
