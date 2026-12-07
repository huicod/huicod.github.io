---
title: "[CVPR2025] DiTFlow：怎样把参考视频的图块位移交给一个新主体？"
description: "解读 Video Motion Transfer with Diffusion Transformers。用奔跑的狗换成熊的例子拆解注意力运动流、硬匹配和软匹配，比较更新视频潜变量与复用位置编码的差异。"
pubDate: "2026-12-07T17:00:00+08:00"
badge: "Paper"
tags: ["DiTFlow", "Video Motion Transfer with Diffusion Transformers", "CVPR 2025", "视频运动迁移", "CogVideoX", "Attention Motion Flow", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML][html] · [CVPR 原文 PDF][pdf] · [作者逐段视频对照][demo] · [代码][repo]

<details class="paper-meta"><summary>论文信息 · CVPR 2025</summary>

正式题名为 <em>Video Motion Transfer with Diffusion Transformers</em>，方法名 DiTFlow。作者为 Alexander Pondaven、Aliaksandr Siarohin、Sergey Tulyakov、Philip Torr 和 Fabio Pizzati。本文按 CVPR 2025 论文与 arXiv v2 核对，附录中的新提示复用、扩展消融可直接在 HTML 中阅读。[会议记录][venue] · [作者项目][project]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

给一段狗在花园里奔跑的视频，再写下「一只在花园里奔跑的熊」。DiTFlow 从冻结的视频扩散 Transformer 中读取**图块从一帧到另一帧的二维位移**，在生成熊的过程中反复校正这些位移。新视频因此可以继承原片的行进方向、画面布局和部分局部动态，外观则由文字和生成模型提供。[方法图 2][fig2] · [原文的狗与熊对照][comparison]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　文生视频模型能从「奔跑」生成许多种跑法。用实拍片段作参考，可以把文字难以交代的启动、转向和镜头移动传给生成器。[引言][intro]

**现有痛点**　同一帧里，狗、背景和相机运动会留下不同信号。只告诉模型「这一处随时间有变化」，难以说明刚才在画面左下方的狗，此刻究竟跑到了哪里。原文对照里，有些方法把运动交给了画面里不合适的区域。[图 4][comparison]

**核心矛盾**　生成时需要保留空间位移，又要能换主角和场景。直接移植参考视频的内部特征，也可能把实验服、草地等本来想换掉的内容带入新视频。[新提示复用实验][reuse]

**本文目标**　在已有的 CogVideoX 上实现参考视频加新文字的运动迁移，同时检验同一次提取的运动能否反复用于不同提示。[引言][intro] · [§5.3][reuse]

**切入角度**　视频 DiT 允许不同帧、不同空间位置的 token 相互注意。对一帧中的图块，可以专门问「它最关注另一帧的哪个位置」，再把两个位置相减。[§4.1][attn]

**核心 idea**　固定参考片的图块位移，让目标片在去噪早期产生相近位移。监督只要求两个画面中的运动向量接近，从而给改变主体外观留下空间。[§4.2–4.3][amf]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

左路分析干净参考片，右路生成目标片，两路共用冻结的 CogVideoX。参考路以硬匹配给出「应该移多少」，目标路以软匹配给出「目前大概移了多少」。两者的差距用于更新目标潜变量，更新后的潜变量继续去噪并解码为视频。[算法 1][alg]

<figure class="paper-figure"><a href="/paper-notes/ditflow/architecture.svg"><img src="/paper-notes/ditflow/architecture.svg" width="780" height="730" alt="参考片硬匹配和目标片软匹配分别给出图块位移，用两者的误差校正早期去噪，再解码为新视频。" /></a><figcaption>本站按原文图 2、图 3 和算法 1 绘制。先横向对读两条路径，再向下看哪一部分接收梯度。参考支线提供的 K/V 还用于辅助确定画面布局。<a href="/paper-notes/ditflow/architecture.svg">放大架构图</a></figcaption></figure>

### 关键设计

1. **只在被比较的那一帧里找对应。** 视频编码器先得到参考潜变量，空文本、去噪时间 <i>t = 0</i> 下读取指定 DiT 层的查询 Q 和键 K，无需先将实拍视频反演回噪声。若每个潜帧有 <i>S</i> 个图块，帧 <i>i</i> 的查询与帧 <i>j</i> 的键形成一张 <i>S × S</i> 匹配表。对目标帧中的位置归一化后，每一行都回答「源图块在这帧最像落在哪里」。公开实现先按头计算匹配分数、跨头平均，再对每个被比较帧做 softmax。[§4.1][attn] · [匹配实现][corecode]
2. **参考路取最强匹配，生成路保留多个候选。** 参考路取每行最大值所在位置，用目标坐标减去出发坐标。一对帧产生 <i>S × 2</i> 个数，所有帧对合起来就是 Attention Motion Flow（AMF）。生成路用匹配概率加权坐标差，因此某个候选的概率略有改变时，位移也会随之改变，误差可以反传。AMF 的单位是潜空间图块，包含物体运动也包含镜头运动。[式 3–8][guidance]
3. **只在去噪早期纠正位移。** 主设置共 50 步，前 10 步各做 5 次 Adam 更新，缩小目标 AMF 与参考 AMF 的平方误差；后面的去噪由原模型完成。5B 主干在 block 20 计算 AMF，2B 用 block 15。第一个块另有参考 K/V 注入，论文还单独评估了仅使用这条结构支线的效果。[推理设置][settings] · [作者配置][config]
4. **为同一运动换多条提示时，可以改为优化位置编码。** 默认更新 <i>zₜ</i>，对当前视频有效。另一路把梯度传给位置编码，把拟合得到的编码用于新的提示和生成。CogVideoX-2B 使用加到 token 上的三维正弦编码，5B 则将旋转位置编码施加于 Q/K。复用的是此前已经拟合过的运动条件，第一次拟合仍有开销。[§5.3][reuse] · [附录 A][appendix]

### 一个完整例子

图 4 中列使用 DAVIS 的 <i>libby</i> 片段。附录表 4 列出原片描述「花园里奔跑的狗」与替换主体的提示「花园里奔跑的熊」。假设两个潜帧之间，肩部附近的一个图块从坐标 **(8, 5)** 匹配到 **(11, 6)**，参考位移就是 **(3, 1)**。目标视频的对应位置若对偏移 (2, 1) 与 (4, 1) 分别给出 75% 和 25% 的权重，软位移就是 **(2.5, 1)**。AMF 损失会要求该处再朝右移动一些，熊的毛色则没有出现在这个位移目标中。全片会对许多图块和帧对一起做这个操作。坐标和权重为教学设定；作者展示的实际结果可在图 4 对照参考片观看。[原文图 3][fig3] · [图 4 中列][comparison] · [附录表 4 的 libby 样例](https://arxiv.org/html/2412.07776v2#A6.T4)

### 训练与推理

这项工作复用已预训练的 CogVideoX，公开了特征提取、生成和评估代码。默认每换一段参考视频和提示，都要做上述测试时优化。作者在 A40 上报告，生成 **21 帧**时，CogVideoX-5B 原生约 **5 分钟**，加入 DiTFlow 后约 **8 分钟**；2B 对应约 **3.5 和 4 分钟**。这些是单次生成时间。[推理设置][settings] · [代码说明][repo]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

作者为 DAVIS 的 50 个视频各写三条提示，分别描述原片、只换主体、换整个场景，共 150 组。MF 衡量追踪得到的运动轨迹相似度；名为 IQ 的指标在本文用逐帧 CLIPScore 衡量与提示的吻合。下表摘自表 1 的全部提示平均值。作者将基线适配到同一 CogVideoX，并对齐优化步数。[实验协议][setup] · [原表 1][t1]

| 方法 | 5B · MF ↑ | 5B · IQ ↑ | 2B · MF ↑ | 2B · IQ ↑ |
| --- | ---: | ---: | ---: | ---: |
| 仅输入提示 | 0.523 | 0.318 | 0.513 | 0.313 |
| 仅注入参考 K/V | 0.608 | **0.319** | 0.544 | **0.318** |
| MotionClone | 0.634 | 0.318 | 0.565 | 0.303 |
| SMM | 0.766 | 0.315 | 0.688 | 0.312 |
| MOFT | 0.726 | 0.318 | 0.504 | 0.312 |
| **DiTFlow** | **0.785** | **0.319** | **0.726** | 0.317 |

### 消融实验

表 2 使用 CogVideoX-5B 和 14 段参考视频，逐次改变一个设置。下列数值均为 MF，和上表的 50 段平均值采用不同样本。[表 2 与实验说明][abl]

| 改动 | 设置 → MF ↑ | 可以读出什么 |
| --- | --- | --- |
| 读取哪个块 | 0 → 0.620；10 → 0.670；20 → **0.797**；30 → 0.558 | 后面的层并不总能提供更好的运动匹配 |
| 去噪前多少步施加引导 | 0% → 0.623；20% → 0.797；40% → **0.813**；100% → 0.799 | 扩到前 40% 略有收益，全程引导没有继续提高 |
| 每步优化次数 | 1 → 0.769；5 → 0.797；10 → **0.803** | 从 5 次加到 10 次只多 0.006，默认取 5 次 |

### 关键发现

- **图块位移比仅搬运参考特征更能保住运动。** 在 5B 上，仅注入 K/V 与完整方法的 IQ 都是 0.319，MF 则从 0.608 升至 0.785。相近的逐帧文本分数，完全可以对应不同的动作保真度。[表 1][t1]
- **换提示时，复用哪种量会改变失败方式。** 把上一次优化的潜变量用于新提示，原先的白大褂可能跟着进入狮子的画面。作者报告复用潜变量时，MF 相对其逐提示优化结果约下降 0.2%，IQ 下降 4.4%；复用位置编码时，两者分别下降 5.2% 和 0.3%。位置编码在这一测试中更有利于新文本决定外观。[图 7 与说明][reuse]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **硬匹配和软匹配承担不同职责。** 参考目标提取一次，可以选一个明确坐标；生成路要让运动误差改变当前视频，必须保留可求导的路径。这也解释了为什么同一篇论文会用两种看似矛盾的匹配规则。[原文图 3][fig3]
- **镜头与主体的运动可以同时保留。** 附录用下蹲加横向摇镜的例子显示，AMF 能同时显出人物向下和背景横移的信号。若应用只想提取肢体动作，这个例子也提示需要另行控制相机。[附录图 8][squat]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- AMF 只给出画面中的图块对应。狗换飞机时，「哪一块算飞机主体」可能有多种解释；方法没有用户指定的肢体对应表。作者也列出后空翻这类预训练模型难以生成的动作。[附录 F][limitations]
- 帧对数量随潜帧数平方增长，逐步优化还有额外运行开销。论文的短片实验无法直接说明长镜头、遮挡后重新出现的主体或三维关节在世界坐标下的精度。[附录 F][limitations] · [推理设置][settings]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **SMM** 也在采样时用参考运动监督目标。本文将它适配到 CogVideoX，原本昂贵的 DDIM 反演由 K/V 注入代替；比较数值对应这项适配。[实验设置][setup] · [SMM 项目](https://diffusion-motion-transfer.github.io/)
- **RoPECraft** 从参考光流出发改变旋转位置编码。对照 DiTFlow 的可选位置编码分支，阅读时可以问得更细：运动目标从哪里来，梯度最后更新哪个张量？[RoPECraft 原文](https://arxiv.org/html/2505.13344v2)
- **Motion4Motion** 显式匹配主体上的锚点并跟踪其轨迹，适合检查某个目标部位接收了哪条源轨迹。DiTFlow 的匹配发生在每段视频的内部，靠目标位移与参考位移趋同来迁移。两者用于说明机制，本文实验未比较此后发表的 Motion4Motion。[本站 Motion4Motion 解读](/blog/siggraph2026-motion4motion/)

<span id="reading-8" class="reading-anchor"></span>

## 来源

[会议论文][venue] · [可翻译 HTML 与附录][html] · [作者演示与逐例比较][demo] · [官方代码][repo]。本文核对了论文、匹配函数与公开配置。实验数字来自作者，未重新运行生成或人工评测。

</div>

[html]: https://arxiv.org/html/2412.07776v2
[pdf]: https://openaccess.thecvf.com/content/CVPR2025/papers/Pondaven_Video_Motion_Transfer_with_Diffusion_Transformers_CVPR_2025_paper.pdf
[venue]: https://openaccess.thecvf.com/content/CVPR2025/html/Pondaven_Video_Motion_Transfer_with_Diffusion_Transformers_CVPR_2025_paper.html
[repo]: https://github.com/ditflow/ditflow
[corecode]: https://github.com/ditflow/ditflow/blob/d6f740a29bdcfc40dbead78fdbf75689af766e2e/guidance_utils/motion_flow_utils.py
[config]: https://github.com/ditflow/ditflow/blob/d6f740a29bdcfc40dbead78fdbf75689af766e2e/configs/guidance_config.yaml
[project]: https://ditflow.github.io/
[demo]: https://ditflow.github.io/supp/index.html
[intro]: https://arxiv.org/html/2412.07776v2#S1
[fig2]: https://arxiv.org/html/2412.07776v2#S3.F2
[fig3]: https://arxiv.org/html/2412.07776v2#S4.F3
[attn]: https://arxiv.org/html/2412.07776v2#S4.SS1
[amf]: https://arxiv.org/html/2412.07776v2#S4.SS2
[guidance]: https://arxiv.org/html/2412.07776v2#S4.SS3
[alg]: https://arxiv.org/html/2412.07776v2#alg1
[settings]: https://arxiv.org/html/2412.07776v2#S5.SS1.SSS0.Px3
[setup]: https://arxiv.org/html/2412.07776v2#S5.SS1
[comparison]: https://arxiv.org/html/2412.07776v2#S4.F4
[reuse]: https://arxiv.org/html/2412.07776v2#S5.SS3
[t1]: https://arxiv.org/html/2412.07776v2#S4.T1
[abl]: https://arxiv.org/html/2412.07776v2#S5.SS4
[squat]: https://arxiv.org/html/2412.07776v2#A6.F8
[appendix]: https://arxiv.org/html/2412.07776v2#A1
[limitations]: https://arxiv.org/html/2412.07776v2#A6
