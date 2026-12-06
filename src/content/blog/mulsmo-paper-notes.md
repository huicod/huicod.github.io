---
title: "[TIP2026] MulSMo：同样是张开双臂，怎样让模型区分平举和上下扑动？"
description: "用绕圈走和拍翅膀的案例读懂 MulSMo / BiFlow 的双向控制、三种风格输入与风格强度的代价，对照 100STYLE 和 Xia 原表。"
pubDate: "2026-12-06T12:45:00+08:00"
badge: "Paper"
tags: ["MulSMo", "BiFlow", "IEEE TIP 2026", "动作风格迁移", "多模态条件", "100STYLE", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**全文阅读**　[可翻译的 arXiv HTML（含附录）][html] · [原文 PDF][pdf] · [IEEE 期刊记录][doi] · [作者主页][author]

<details class="paper-meta"><summary>论文信息 · IEEE Transactions on Image Processing 2026</summary>

*MulSMo: Multimodal Stylized Motion Generation by Bidirectional Control Flow*，IEEE TIP 第 35 卷，8719–8733 页。期刊记录署名 Zhe Li、Yisheng He、Lei Zhong、Weichao Shen、Qi Zuo、Lingteng Qiu、Shenhao Zhu、Zilong Dong、Laurence T. Yang、Chang Xu 和 Weihao Yuan。下文方法、图表号与数值对应公开可读的 arXiv v2。MulSMo 是整套方法，BiFlow 是其中连接内容与风格的双向控制模块。[期刊元数据][record] · [论文图 2][fig2]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

给一句「绕圈走」以及一个「扑动翅膀」的参考，MulSMo 在每个去噪步骤都让内容与风格互相传递特征，生成一边绕圈、一边上下挥臂的人体动作。风格可以取自一段三维动作、一个风格词或一张图片。论文对动作和词给出了定量结果，对图片展示了生成案例。[图 6][fig6] · [图 7][fig7] · [表 1][t1]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　文本生成模型可以表达绕圈、倒走、坐下等动作。SMooDi 又增加了参考动作入口，让同一个内容提示能用多种风格演绎。[相关工作][related]

**现有痛点**　把双臂张开的一帧单独截出来，「像飞机」和「扑动翅膀」可能几乎一样。放回时间轴才看得出，一个以保持姿势为主，另一个靠手臂反复起落。作者观察到，单向注入风格时，两类结果容易趋同。[引言][intro] · [图 7][fig7]

**核心矛盾**　参考片段本身也包含一种动作。例如示范者向前走，内容却要求绕圈。复制整段会把路径一并带入，只抓最明显的静态姿势又会丢失扑动。模型需要在当前内容下判断哪些风格特征适用。[图 2][fig2]

**本文目标**　让生成结果同时保留文本内容和参考中的动态风格，并让没有三维示范的用户也能通过风格词或图片输入意图。[原文 §3.1][overview]

**切入角度**　每一层风格分支都可以读取生成分支已经形成的内容特征，这样送往下一层的风格提示会随生成内容调整。输出端仍沿用预训练文本生成主干。[图 4][fig4]

**核心 idea**　先把风格提取成统一表示，然后在去噪器编码端逐层双向交换信息，最后用相互独立的内容和风格引导权重调节力度。[原文 §3.3–3.5][biflow]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

生成有两个输入位置。内容文字告诉主干要完成什么动作；风格入口接受动作、词或图片三者之一。去噪器以高斯噪声为起点，让预训练的内容分支与新增的风格分支在编码阶段交换特征，再由中间层和解码侧预测噪声。采样结束后，动作 VAE 将干净潜变量解码为逐帧的 263 维 HumanML3D 动作特征。[图 2][fig2] · [§3.1][overview]

<figure class="reading-figure"><a href="/paper-notes/mulsmo/architecture.svg"><img src="/paper-notes/mulsmo/architecture.svg" alt="MulSMo 架构。动作、文字或图片产生风格条件，内容文字和带噪动作进入生成支路。两边在编码器逐层互传，经重复去噪和 VAE 解码输出 3D 动作。下方是对齐及训练监督。" /></a><figcaption>依据论文图 2–5、附录 E 重绘。先沿上半部读一次去噪，再看下半部训练信号。两分支间的两条箭头对应两套独立线性投影。<a href="https://arxiv.org/html/2412.09901v2#S1.F2">作者原图</a></figcaption></figure>

### 关键设计

1. **先保留压缩前的时间差异。** 基础模型 MLD 把变长动作压成一个潜在 token。MaTLD 的 VAE 在各层自注意力前用 MLP 和 softmax 给输入特征分配权重，减轻不重要帧对压缩结果的影响。同时用 InfoNCE 将潜在动作表示对齐到 LaMP 的动作编码，配合重建和 KL 损失训练。生成端由此得到更有辨别力的动作空间，具体改善也需与双向控制分别检验。[§3.2 与式 1][vae] · [附录表 8][t8]
2. **内容与风格在编码器中双向相加。** 在同一层，一套线性投影将风格特征投到内容特征后相加，另一套将内容特征投回风格分支。两套投影都从零权重开始，新增分支刚接上时对已有主干的扰动较小。共有四个风格 Transformer 编码块；作者最后把跨分支连接限定在编码端。这里的 *flow* 指特征传递方向，实际采样器使用 DDIM。[§3.3、式 2–3][biflow] · [附录算法 1][transfer]
3. **把风格词和图片接入动作风格空间。** 动作参考经过动作编码器。训练时以 100STYLE 风格标签为文本，经 CLIP 和小型 MLP 投影，用对比损失拉近风格词与对应动作的表示。推理时图片沿用 CLIP 已学到的图文对齐，再经过同一适配器。因而一张恐龙图片能提供「恐龙式姿态」的类别线索，一段动作参考则实际包含关节变化的顺序和速度。[§3.4 与图 5][modal] · [图片示例][fig6]
4. **把「遵循描述」与「强化风格」做成两个调节量。** 同一去噪步分别计算无条件、仅内容和内容加风格三种噪声预测。第一个差值描述加入文本后的变化，第二个差值描述在该文本上再加入风格的变化。对动作参考，作者还可解码预测的干净动作，用风格分类器倒数第二层的特征距离引导采样。增强风格的收益与代价在表 1 可直接对照。[§3.5 与式 4–6][guidance]

### 一个完整例子

看作者图 7 的第二列。内容要求人物「绕圈走」，参考动作是 *Flapping*。在生成端，文本约束行走路径；风格编码器读取示范中手臂上下起落的过程。双向连接让每一层都能结合另一侧的当前表示，再逐步更新带噪动作。检验输出要跟踪两个随时间变化的量：根节点的轨迹是否真的绕圈，以及手臂有没有从高处回落并再次抬起。仅看一帧手臂张开的截图，会把作者的 *Aeroplane* 示例也误判成扑动。这是原图的定性案例，轨迹闭合和扑动频率没有独立的硬约束。[原图 7][fig7]

### 训练与推理

100STYLE 提供风格示范，作者把骨架重定向到 HumanML3D 使用的骨架，并用 MotionGPT 为动作生成伪文本。训练风格网络时冻结 MaTLD，同时混入 HumanML3D 的内容保持损失，减轻模型随训练逐渐复刻风格示范的倾向。论文报告 8 张 V100、批量 256、600 个 epoch，另以对比学习训练 MLP 适配器 500 个 epoch；未报告相应训练时长。常规生成训练使用 1000 个扩散步、推理使用 50 步。若输入的是内容骨架，则先用 DDIM 反演得到噪声起点，再以风格条件去噪，附录 F 对该迁移任务使用 30 步。[训练目标][train] · [数据][data] · [附录 E][impl] · [附录 F][transfer]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**内容文本与风格参考。** 从 HumanML3D 取内容文本，从 100STYLE 取风格。SRA 是分类器识别目标风格的比例。Top-3 是文本动作检索准确率，FID 衡量生成分布与评测参照的特征距离。下表节选原表 1。「加强」对应原表星号，表示作者调高风格力度。图片输入的结果见图 6、12。[原表 1][t1] · [指标定义][metrics] · [图片结果][fig6]

| 风格输入 | 方法 | SRA ↑（%） | Top-3 ↑ | FID ↓ | 滑脚比 ↓ |
| --- | --- | ---: | ---: | ---: | ---: |
| 动作 | MLD + Motion Puzzle | 63.769 | 0.290 | 6.127 | 0.185 |
| 动作 | SMooDi | 72.418 | 0.571 | 1.609 | 0.124 |
| 动作 | BiFlow + MLD | 77.042 | 0.613 | 1.527 | 0.118 |
| 动作 | BiFlow + MaTLD | 78.029 | 0.676 | 1.511 | 0.116 |
| 动作，加强 | SMooDi | 81.298 | 0.439 | 3.066 | 0.155 |
| 动作，加强 | BiFlow + MaTLD | 87.324 | 0.543 | 2.977 | 0.149 |
| 风格词 | 合并描述后送入 MLD | 4.819 | 0.605 | 0.614 | 0.131 |
| 风格词 | 适配器 + MaTLD | 52.307 | 0.710 | 0.749 | 0.114 |

**内容骨架与风格骨架。** 在训练时未使用的 Xia 数据上，目标是保留内容动作类别并改变其风格。原表 3 分别报告风格识别率 SRA 与内容识别率 CRA。即使 MulSMo 的风格识别率接近 68%，内容识别率仍低于 50%；二者回答的是两个问题。[原表 3][t3]

| 方法 | SRA ↑（%） | CRA ↑（%） | FID ↓ | 滑脚比 ↓ |
| --- | ---: | ---: | ---: | ---: |
| MLD + Motion Puzzle | 67.778 | 25.556 | 5.360 | 0.0316 |
| SMooDi | 61.111 | 45.555 | 4.663 | 0.0317 |
| BiFlow + MLD | 67.870 | 47.071 | 4.582 | 0.0304 |
| BiFlow + MaTLD | 67.962 | 47.635 | 4.533 | 0.0304 |

### 消融实验

作者改变图 4 中允许两个分支交换信息的位置，原表 5 如下。这里选中的配置 (b) 使用 MLD 对照底座。原表给 (a) 用 SMooDi 的最优引导参数，(b)–(d) 之间的引导参数相同。[图 4][fig4] · [原表 5][t5]

| 交换位置 | SRA ↑（%） | Top-3 ↑ | FID ↓ |
| --- | ---: | ---: | ---: |
| (a) 编码端单向输入风格 | 72.418 | 0.571 | 1.609 |
| (b) 编码端双向交换 | 77.042 | 0.613 | 1.527 |
| (c) 双向连接延伸到中间块 | 78.623 | 0.393 | 3.620 |
| (d) 双向连接延伸到解码侧 | 51.527 | 0.508 | 4.869 |

**交互位置。** (c) 的风格识别率最高，但文本检索和 FID 同时变差。作者据此选择 (b)。**基础模型。** 固定 BiFlow 后，从 MLD 换成配 LaMP 的 MaTLD，Top-3 从 0.613 到 0.676；中间对照使用 CLIP 时为 0.629。这样可以区分双向连接和更好的底座各自贡献了多少。[表 5][t5] · [附录表 8][t8]

### 关键发现

1. 普通设置下，双向控制配 MaTLD 同时提高风格识别和文本检索。继续调强风格使 SRA 从 78.029% 升到 87.324%，而 Top-3 从 0.676 降到 0.543，滑脚比从 0.116 升到 0.149。实际选强度时应先确定要保住哪项动作要求。[表 1][t1]
2. 有独立风格入口时，单个词也能明显改变动作。图片对未知风格的展示集中在图 12，因此评价图片输入时，仍需逐例观察生成动作中的具体特征。[表 1][t1] · [图 12][fig12]
3. 作者以 A5000、批量 1 测得完整模型平均每句 3.041 秒，SMooDi 为 3.1133 秒，计时排除模型和数据加载。这里测的是生成一整段所花的时间。[附录表 7][t7]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **同一种姿势可以包含两种动态。** 「飞机 / 扑动」把重点放在可观察的运动上。若要检验模型是否迁移了动态，可以固定内容文字和起始姿势，另量手臂高度随时间的振幅与周期。后两项是由论文案例引出的评测思路。[原图 7][fig7]
- **强对照需要固定生成底座。** SMooDi、BiFlow + MLD、BiFlow + MaTLD 三行相邻，读者可以分别观察双向交换和更换底座后的差异；只对比第一行和最后一行容易把所有改进都归给 BiFlow。[表 1][t1] · [表 5][t5]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **风格与内容发生竞争时，仍要取舍。** 100STYLE 的部分标签本身就在指动作，如作者分类中的 ACT 组。按附录 B，计算 HumanML3D 内容文本对应的 SRA 时排除了这组标签。因此主要分数没有覆盖全部内容冲突，也没有测试强制某一只手遵循哪一路条件。[附录 B][data] · [作者局限][limitations]
- **静态图片提供的时间线索有限。** 图片经 CLIP 取出风格相关特征，由动作生成先验补足时间变化。若研究问题是复制某个人扑动的具体节奏，需要动作序列或时间标注才能做对应检验。[§3.4][modal] · [图 12][fig12]
- **可复现性。** 第一作者的公开论文列表目前给出原文，论文摘要仍表述为将公开代码。本解读核对了公开全文、附录伪代码和作者记录；表中数字均为作者报告。[作者主页][author] · [附录算法 1][transfer]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **SMooDi** 提供「内容文本 + 风格骨架」的直接参照。对读时先看相同 MLD 底座，再看 BiFlow 加入从内容回到风格的通路后发生什么变化。[站内解读](/blog/eccv2024-smoodi/) · [双向对照][t5]
- **Motion Puzzle** 可以把不同骨架参考分配给不同身体部位。原表中的 MLD + Motion Puzzle 是先从文本生成内容动作，再做风格迁移的串联系统。[站内解读](/blog/siggraph2022-motion-puzzle/) · [基线设置][baselines]
- **Style-SALAD / HyperLoRA** 同样接收文本与参考动作，通过超网络把整段参考风格转成低秩适配权重。对比这两篇，可以区分更换参数来表达风格与在采样中持续交换两路特征。[站内解读](/blog/siggraph2026-hyperlora/) · [MulSMo 原图 2][fig2]
- **ClusterStyle** 的表 1 将对手简写为 BiFlow。按数值逐项对齐，77.042% SRA、0.613 Top-3 对应这里的 **BiFlow + MLD** 行。若拿它与自己的 MaTLD 底座结果对读，对照的是两个不同的配置。[ClusterStyle 解读](/blog/eccv2026-clusterstyle/) · [ClusterStyle 原表 1](https://arxiv.org/html/2512.02453v2#S4.T1) · [MulSMo 原表 1][t1]
- **启发。** 选择方法前先把需求写成可观察的问题。「整体像恐龙」「绕圈时持续扑臂」「只让左臂改变」要用不同指标检验。MulSMo 的证据主要覆盖前两类，对第三类应另测目标区及保留区。[主实验][t1] · [定性对照][fig7]

<span id="reading-8" class="reading-anchor"></span>

## 来源

出版信息核对 IEEE 登记的书目记录；正文与附录依据 arXiv v2，图号与数值均按该版本。核对日期为 2026 年 12 月 6 日。[期刊 DOI][doi] · [期刊元数据][record] · [可翻译 HTML][html] · [PDF][pdf] · [作者主页][author]

</div>

[html]: https://arxiv.org/html/2412.09901v2
[pdf]: https://arxiv.org/pdf/2412.09901v2
[doi]: https://doi.org/10.1109/TIP.2026.3719481
[record]: https://pubmed.ncbi.nlm.nih.gov/42579591/
[author]: https://gentlefress.github.io/
[intro]: https://arxiv.org/html/2412.09901v2#S1
[related]: https://arxiv.org/html/2412.09901v2#S2.SS3
[overview]: https://arxiv.org/html/2412.09901v2#S3.SS1
[vae]: https://arxiv.org/html/2412.09901v2#S3.SS2
[biflow]: https://arxiv.org/html/2412.09901v2#S3.SS3
[modal]: https://arxiv.org/html/2412.09901v2#S3.SS4
[guidance]: https://arxiv.org/html/2412.09901v2#S3.SS5
[train]: https://arxiv.org/html/2412.09901v2#S3.SS6
[fig2]: https://arxiv.org/html/2412.09901v2#S1.F2
[fig4]: https://arxiv.org/html/2412.09901v2#S3.F4
[fig6]: https://arxiv.org/html/2412.09901v2#S3.F6
[fig7]: https://arxiv.org/html/2412.09901v2#S3.F7
[t1]: https://arxiv.org/html/2412.09901v2#S3.T1
[t3]: https://arxiv.org/html/2412.09901v2#S4.T3
[t5]: https://arxiv.org/html/2412.09901v2#S4.T5
[limitations]: https://arxiv.org/html/2412.09901v2#S5
[data]: https://arxiv.org/html/2412.09901v2#A2
[metrics]: https://arxiv.org/html/2412.09901v2#A3
[baselines]: https://arxiv.org/html/2412.09901v2#A4
[impl]: https://arxiv.org/html/2412.09901v2#A5
[t7]: https://arxiv.org/html/2412.09901v2#A5.T7
[t8]: https://arxiv.org/html/2412.09901v2#A5.T8
[transfer]: https://arxiv.org/html/2412.09901v2#A6
[fig12]: https://arxiv.org/html/2412.09901v2#A10.F12
