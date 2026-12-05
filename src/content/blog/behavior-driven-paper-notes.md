---
title: "[CVPR2021] Behavior-Driven Synthesis：换一个起始姿态，怎样保留原来的动作？"
description: "解读 Behavior-Driven Synthesis of Human Dynamics。以抬手和弯腰起步为例，拆解三维骨架、行为潜变量和目标起姿怎样共同生成动作，以及如何用对照实验辨别照抄姿态和忽略源行为。"
pubDate: "2026-12-05T23:17:00+08:00"
badge: "Paper"
tags: ["Behavior-Driven Synthesis", "CVPR 2021", "动作迁移", "行为表示", "起始姿态", "条件变分自编码器", "归一化流", "Human3.6M", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML 全文][html] · [CVPR 终稿 PDF][pdf] · [附录 HTML][appendix] · [作者动态演示][project] · [代码与权重][readme]

<details class="paper-meta"><summary>论文信息 · CVPR 2021</summary>

*Behavior-Driven Synthesis of Human Dynamics*。作者为 Andreas Blattmann、Timo Milbich、Michael Dorkenwald 和 Björn Ommer，来自海德堡大学。论文发表于 CVPR 2021，页码 12236–12246。下文以会议终稿核对数值，同时链接含附录的 arXiv v2；两版的采样实验表号有所不同。[CVF 出版记录][cvf] · [arXiv 版本][abs]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

让一个双手垂着的人和一个双手已在头边的人，分别模仿同一段「把双手抬到头边」的动作，合理的两段输出理应不同。本文把源骨架序列压成一个**行为向量**，再由**目标人物的起始姿态**决定该怎样把这个行为做出来。作者的示例中，前一个人抬手，已经到位的人几乎不动。[论文图 3 与案例说明][transfer]

<figure class="reading-figure"><video controls playsinline preload="none" style="display:block;width:100%;height:auto" poster="https://compvis.github.io/behavior-driven-video-synthesis/images/first-page.png" aria-label="作者的动作迁移矩阵，上方是源行为，左侧是目标起始姿态，内部是合成的视频"><source src="https://compvis.github.io/behavior-driven-video-synthesis/images/behavior_transfer1_RGB.mp4" type="video/mp4" /><a href="https://compvis.github.io/behavior-driven-video-synthesis/images/behavior_transfer1_RGB.mp4">观看作者的 RGB 演示</a></video><figcaption>作者的动作迁移演示，约 4 秒。沿一列往下看，同一个源行为遇到不同起姿；沿一行往右看，同一个起姿执行不同源行为。要把衣着与姿态分开观察，可以切到同组的<a href="https://compvis.github.io/behavior-driven-video-synthesis/images/behavior_transfer1.mp4">骨架演示</a>。</figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　已有方法可以预测一段人体姿态接下来会怎样变化，也可以保留整条姿态轨迹、把画面中的人物换成另一种外观。本文关心第三种操作：给定一个新的起点，同时指定「接下来照哪段示范动」。[引言][intro] · [原图 1][overview]

**现有痛点**　把源人物的骨架逐帧搬过来，目标人物很快就会跳回源姿态；只让模型从目标姿态预测合理的未来，动作又可能与源示范无关。两种输出都可能看起来像真的人，却不一定服从读者选定的两个输入。[基线行为与视频说明][extra]

**核心矛盾**　训练集中有某个人从某种姿态做出一次动作的记录，却没有同一行为从每一种目标起姿出发的配套真值。训练时只能让模型从该片段自己的第一帧重建后续。这样一来，编码器最容易学会把原片段整段记住，解码器也可能只靠第一帧猜下去。[训练配对与式 1][conditional]

**本文目标**　给定源行为序列和一帧无关的目标骨架，生成既从该姿态出发、又保留源动作特征的三维骨架序列。另一种用法是只给起姿，从学到的行为分布里采样，得到多种不同的后续。[训练与推理图 2][arch]

**切入角度**　解码器本来就能直接看到新起姿。作者额外训练一个看不到起姿的网络，让它尝试从行为向量猜出源人物某一帧的精确姿势。如果这个任务太容易，说明行为向量中还藏着足以复原源姿态的信息。[姿态解耦目标，式 2–3][disentangle]

**核心 idea**　训练行为向量同时应对两个相反的要求：配合起姿时，应足以重建源动作；单独使用时，应让精确源姿态难以还原。同时给向量保留一定的信息容量，以免连「怎样动」也被压掉。需要生成全新行为时，再学习怎样采到解码器熟悉的向量。[式 3–5][budget] · [随机采样][flow]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

源片段进入编码器，产出代表整段变化的向量 *z*β；目标人物只提供一帧起始骨架 *x*ₜ。解码器从这帧开始，用同一个行为向量逐帧生成新动作。想看彩色视频时，再把生成的骨架和一张外观参考图交给独立渲染模型。衣服、脸和图像纹理都在这一阶段处理。[原图 2][arch] · [网络与图像合成][implementation]

<figure class="reading-figure"><a href="/paper-notes/behavior-driven/architecture.svg"><img loading="lazy" src="/paper-notes/behavior-driven/architecture.svg" alt="中文架构图。训练时源骨架产生行为向量，主解码器还读第一帧，辅助网络尝试从向量恢复源姿态。推理时用源行为或反向流采样的向量配合目标起姿生成三维骨架，另可解码为 RGB 视频。" /></a><figcaption>依据原图 2 和 §3–4 重绘，可点击放大。先沿行为迁移路线走一遍，再看没有源示范时怎样取得行为向量；两条路共用同一个动作解码器。<a href="https://arxiv.org/html/2103.04677v2#S1.F2">对照作者原图</a></figcaption></figure>

### 关键设计

1. **一整段行为和一帧起姿从两个入口进入。** 论文输入为 50 帧、17 个三维关节，即每帧 51 个坐标。单层 LSTM 编码器读完整段，用最终状态预测高斯后验的均值与方差，得到 1024 维行为向量。解码器用它初始化循环状态，第一步直接读目标骨架。以后每一步都在上一步姿态上加预测的关节坐标变化，再把新姿态送回去。这样，目标的弯腰或抬臂状态能从第一步起影响后续生成。[原文 §4.1][implementation] · [实际解码循环][decoder]

2. **用一个试图「猜回源姿态」的网络，检验并减少姿态泄漏。** 辅助网络尝试从行为编码恢复源序列的关节坐标。公开实现用后验均值，并给它待预测的帧号，例如「请猜第 20 帧」；它看不到该帧的骨架。辅助网络学着猜准，编码器则在保持主解码器重建能力的同时，让辅助网络猜得更难。训练结束，辅助网络可以拿掉。测试时论文另外训练回归探针，量化还剩多少姿态信息。[原文式 2–3][disentangle] · [训练中的随机帧回归][regcode] · [评估探针][probere]

3. **放宽 KL 约束，避免源行为也被丢掉。** 自回归解码器很擅长凭上一帧续写：即使 *z*β 没有有用信息，它也可能生成一段通顺的动作。作者把后验相对标准高斯的 KL 散度约束在给定预算内，用可调的拉格朗日乘子平衡重建与正则化；主设置为 *I*<sub>KL</sub> = 100、姿态对抗项系数 0.1。预算放宽后，辅助回归才尤其重要，否则增加的容量也可用来记住源姿态。[原文式 4–5][budget] · [原表 1][table1]

4. **迁移用编码器；随机生成才需要另学一个可逆映射。** 给定示范时，编码器直接提供解码器熟悉的 *z*β。缺少示范时，若直接从标准高斯抽一个向量，可能落在训练编码很少出现的区域。作者在行为模型训练之后拟合归一化流，正向将已有行为编码映到标准高斯空间；生成时先抽高斯噪声，再沿流的反方向变成行为编码，最后从目标起姿解码。这个可逆变换每次处理整段的 1024 维行为编码。[原文 §3.4][flow] · [后验与先验的可视化][umap] · [逆向采样代码][samplecode]

5. **RGB 外观是可替换的下游条件。** 外观编码器从参考照片提取人物外观；U-Net 读取骨架，并在瓶颈处接入外观特征，逐帧合成图像。因此可以固定一段生成骨架，只换衣着，也可以绕开整个图像模块，只观察三维动作。DeepFashion 和 Market-1501 的图像结果检验的是这一外观模块。[外观模型附录][appearance] · [图像重建表][image-table]

### 一个完整例子

图 3 同时给了「抬手到头边」和「从弯腰姿态开始走」两组例子。以抬手为例，观察三个位置就能检验迁移是否工作。[作者图 3][fig3]

1. **看源示范。** 取源人物抬起双手的一段 50 帧骨架，得到一个行为编码。模型收到的是关节序列，没人把「抬手到头边」这几个字作为生成指令。
2. **固定编码，只换目标起姿。** 目标双手原先垂放时，解码器要生成手从低处移动到头边的过程；若双手原本已经到位，作者展示的目标几乎不再移动。若两段输出迅速收敛成完全相同的全身骨架，说明模型有照抄源片段的嫌疑。
3. **检查需要额外过渡的情形。** 图中弯腰的人可以先调整姿态再迈步。把起点进一步换成躺姿时，作者报告模型难以完成起身再步行的长过渡。模型训练时靠片段重建学会续写，没有单独提供「翻身—起立—行走」这样的阶段计划。[原图与定性结果][transfer] · [作者讨论的失败案例][limits]

### 训练与推理

**训练。** 先对骨架坐标做零均值、单位方差标准化，用片段自己的首帧作为条件重建后续，同时训练辅助姿态预测器。论文报告行为模型训练 50 个 epoch，随后拟合归一化流 5 个 epoch；两阶段均报告使用单张 Titan Xp。动作类别标签用于评估行为编码，留出整类动作的实验也用标签筛选训练集。常规行为模型依靠骨架序列重建学习。[实现与参数][implementation] · [训练附录][training] · [留类实验][heldout]

**推理。** 有源骨架时执行「编码源序列＋替换首姿＋自回归解码」；只给首姿时，改从归一化流抽取一个行为向量。公开仓库给出行为模型与外观模型的权重和评估入口；Human3.6M 数据需按数据集流程申请。本文核对了论文、代码与作者演示，实验数值沿用原文。[代码与预训练模型][readme] · [作者项目][project]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**同一行为换一种起姿，还剩下多少？** 作者在 Human3.6M 上使用 17 个三维关节和 50 帧片段，训练被试为 S1、S5、S6、S7、S8，测试被试为 S9、S11。迁移时，源动作与目标起姿取自不同的随机序列。数据中缺少「这个人从这个起姿做出同一个行为」的逐帧真值，所以作者从四个角度检查结果。[评测设置与架构](https://arxiv.org/html/2103.04677v2#S4) · [迁移评测协议](https://arxiv.org/html/2103.04677v2#S4.SS2)

- **TDE** 比较重演姿态与**源**姿态。若换了起姿后 TDE 很快降到接近零，生成器可能在逐帧照抄源动作。TDE 大也可能是做了别的动作。
- **RE** 让独立的回归器仅凭行为码去预测源关节位置。RE 大说明这个探针较难读出原姿态，仍需排除编码器什么也没学到的可能。
- **动作准确率**用冻结行为编码器上的线性分类器预测动作类别，衡量行为码还保有多少可辨别信息。另一个直接用真实关键点序列训练的分类器得到 0.45，作为本协议的参考。
- **dβ** 比较源序列和重演序列重新编码后的平均欧氏距离，报告均值 ± 标准差。距离小有两种可能：二者的行为相似，或者编码器把所有输入都映到了同一点。[原表 1](https://arxiv.org/html/2103.04677v2#S3.T1) · [附录 A.2 的探针训练细节](https://arxiv.org/html/2103.04677v2#A1.SS2)

**行为迁移，会议表 1。** 下表保留所有方法，展示第 1 帧与第 50 帧，原表还给出第 10、20、30、40 帧。γC 为姿态解耦项的权重，I_KL 是变分信息瓶颈的容量参数。原表图注把 RE/TDE 描述为均方误差，而公开评估片段记录的是 L2 范数的平均值。这里沿用原表数据，比较同一指标的相对变化。[会议原表 1][table1pdf] · [公开评估实现][metriccode]

| 模型 | I_KL | T=1 RE | T=1 TDE | T=50 RE | T=50 TDE | 动作准确率 | dβ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 条件 AE（cAE） | — | 0.72 | 8.30 | 0.33 | 0.23 | 0.45 | 0.92 ± 0.34 |
| 条件 VAE（cVAE） | — | 5.29 | 9.07 | 4.46 | 8.80 | 0.13 | 0.00 ± 0.00 |
| MT-VAE | — | 1.36 | 8.90 | 1.37 | 8.12 | 0.20 | 4.44 ± 2.05 |
| 去掉解耦项（γC=0） | 50 | 1.71 | 9.01 | 1.30 | 5.33 | 0.35 | 2.82 ± 0.79 |
| 去掉解耦项（γC=0） | 100 | 1.24 | 8.99 | 0.80 | 3.13 | 0.39 | 3.47 ± 0.93 |
| 去掉解耦项（γC=0） | 200 | 1.01 | 8.92 | 0.60 | 1.30 | 0.40 | 4.06 ± 1.18 |
| 完整模型 | 50 | 1.96 | 9.06 | 1.59 | 7.94 | 0.38 | 1.55 ± 0.61 |
| **完整模型（后续采用）** | **100** | **2.01** | **9.08** | **1.76** | **8.00** | **0.38** | **1.60 ± 0.78** |
| 完整模型 | 200 | 1.62 | 9.06 | 1.38 | 8.36 | 0.39 | 1.58 ± 0.71 |

**从同一姿态采样，会给出多少不同的后续动作？** ASD 是每条生成序列与其最近邻序列的平均距离，FSD 对终帧姿态做同样的计算；APD 取所有生成序列两两之间的平均距离。表中数值越大，代表对应定义下的样本更分散。N 是每组采样条数。两表的其他方法数值均由作者引用自原有基准。注意版本：终稿表 2 的最近邻多样性对应 arXiv 表 3，终稿表 4 的 APD 仅见会议版。[终稿表 4][finalapd] · [会议终稿表 2](https://openaccess.thecvf.com/content/CVPR2021/papers/Blattmann_Behavior-Driven_Synthesis_of_Human_Dynamics_CVPR_2021_paper.pdf#page=7)

| 会议表 2 | N=10 ASD ↑ | N=10 FSD ↑ | N=50 ASD ↑ | N=50 FSD ↑ |
| --- | ---: | ---: | ---: | ---: |
| cVAE | 0.25 | 0.36 | 0.16 | 0.22 |
| DSF | 0.38 | 0.62 | 0.31 | 0.42 |
| 本文 | **0.63** | **0.88** | **0.45** | **0.58** |

| 会议表 4 | Pose-Knows | HP-GAN | GMVAE | DSF | DLow | 本文 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| APD ↑ | 6.72 | 7.24 | 6.77 | 9.33 | 11.74 | **12.24** |

**生成的关节运动像真实样本吗？** 作者用 25,000 条真实序列和 25,000 条生成序列训练真假判别器。正文以判别准确率描述此项，公开评估代码对生成序列记录判别器输出的平均「真」分数。0.23 不宜换算为“23% 的动作迁移成功”。self 使用源起姿重建；transfer 换成随机目标起姿；prior 直接抽标准先验；flow 先将随机样本经可逆变换映到行为编码的分布。数值应按同一列比较。[会议终稿表 3](https://openaccess.thecvf.com/content/CVPR2021/papers/Blattmann_Behavior-Driven_Synthesis_of_Human_Dynamics_CVPR_2021_paper.pdf#page=7) · [公开计分实现](https://github.com/CompVis/behavior-driven-video-synthesis/blob/ec090009dd56926ecbccfc73b77f979a50e34af1/experiments/behavior_net.py#L1483-L1506)

| 模型 | self | transfer | prior | flow |
| --- | ---: | ---: | ---: | ---: |
| MT-VAE | 0.49 | 0.17 | — | — |
| 本文去掉解耦项 | 0.49 | 0.14 | 0.09 | 0.12 |
| 本文完整模型 | 0.49 | **0.23** | **0.13** | **0.23** |

### 消融实验

1. **去掉显式姿态解耦。** 固定 I_KL=100，第 50 帧 TDE 从 8.00 降到 3.13，RE 从 1.76 降到 0.80，dβ 从 1.60 升到 3.47，而动作分类准确率由 0.38 略升到 0.39。模型仍然认得动作类别，但更容易从行为码读出源姿态，换起姿以后也更容易靠回源姿态。[原表 1](https://arxiv.org/html/2103.04677v2#S3.T1)
2. **改变瓶颈容量。** 将 I_KL 从 50 提高到 200，去掉解耦项时，第 50 帧 TDE 从 5.33 降到 1.30；完整模型的对应值是 7.94、8.00、8.36。扩大容量让模型更有机会保留动作细节，也更有机会把整条源姿态轨迹藏进编码。本文在这三档配置下观察到显式解耦缓解了后一种倾向。[原表 1](https://arxiv.org/html/2103.04677v2#S3.T1)
3. **采样前是否做分布校准。** 完整模型直接抽先验时，判别分数为 0.13，经流模型映射后升到 0.23。这个对照针对没有源动作的随机采样；有源动作的迁移直接用编码器得到行为码。[采样实验](https://arxiv.org/html/2103.04677v2#S4.SS3) · [判别结果的 HTML 对照](https://arxiv.org/html/2103.04677v2#S4.T2)

### 关键发现

- **表 1 的两个极端要一起看。** cAE 的动作准确率达到 0.45，但 TDE 从 8.30 降到 0.23，说明生成序列迅速靠回源姿态。cVAE 得到最小的 dβ，动作准确率却只有 0.13，作者观察到后验坍塌。完整模型在保留类别信息的同时，让输出能从新的起姿展开；现有指标仍不能逐帧判定某个手部细节迁移得是否正确。[迁移评测与解释](https://arxiv.org/html/2103.04677v2#S4.SS2)
- **未见动作类别的证据来自动画。** 作者分别将行走相关动作和坐姿相关动作整组从训练集剔除，再以这些动作作源示范进行迁移。补充材料展示了两个实验的视频，未报告跨类别迁移的成功率。DeepFashion 和 Market1501 的 SSIM 与 IS 另评估静态姿态与外观重建；它们不能替代上述时序评价。[未见类别设置](https://arxiv.org/html/2103.04677v2#A1.SS3.SSS0.Px5) · [图像外观模型实验](https://arxiv.org/html/2103.04677v2#A2.T4)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **评估设计区分了两种相反的失败。** 条件自编码器能把源姿态记得很牢，换了起点也设法回到原轨迹；普通条件 VAE 却可能只看目标首帧，源示范换成什么都差不多。作者同时比较输出与源坐标的距离、行为编码之间的距离、动作类别信息，让两种表面上都「合成了一段动作」的失败可以分开诊断。[原表 1][table1] · [基线动态对照说明][extra]
- **动作迁移和动作采样对潜空间的要求不同。** 前者只会访问编码器对真实片段产生的区域；后者还要能从无到有地落入这些区域。同一个解码器可能已经会迁移，却不擅长接收随手抽出的高斯向量。把可逆流放在表示学好之后，使这两个问题有了各自对应的实验证据。[采样设计][flow] · [样本判别实验][sampletable]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **行为保留只能间接验证。** 没有同一位目标从指定新姿态执行同一行为的逐帧真值。行为距离使用模型学到的表示，类别探针主要反映粗动作类别，辅助网络猜不准坐标也仅说明这种探针读不出精确姿态。这些证据支持姿态信息减少，无法证明数学意义上的完全独立，更不能为每个动作细节提供保证。[原表 1 及指标定义][table1] · [探针协议][protocol]
- **不熟悉的过渡仍可能失败。** 作者按整个动作类别做留出测试，展示了步行类和坐姿类的定性迁移。另一方面，从躺姿转为行走明确被列作失败例子。能识别一段源行为，与能从任意身体状态规划出到达它的运动，是两种难度。[留类实验][heldout] · [论文讨论][limits]
- **这里的 dynamics 指关节随时间的变化。** 生成器预测姿态坐标的残差，评测聚焦于迁移、真实性和多样性；它未建模关节力矩、地面支撑或接触反作用。因此一个能够在 RGB 演示中自然迈步的人物，还需要其他证据来判断该动作能否由物理角色执行。[生成器结构][implementation] · [评测范围][evaluation]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **MT-VAE（ECCV 2018）** 学习动作之间的变换，并用该变换合成不同动作序列。本文把它列入直接对照：检验的问题是，目标起姿已经改变时，源动作的身体动态还能保留多少。[MT-VAE 原文][mtvae] · [迁移对照][table1]
- **MoST（CVPR 2024）** 以两条动作序列为条件，一条提供待保留的动作内容，另一条提供风格。本文的目标端只给一帧，后面做哪个动作也由源示范指定。如果手头只有一张起始骨架，两篇所需输入的区别会直接决定哪种方法可用。[本站 MoST 解读](/blog/cvpr2024-most/) · [本文推理图][arch]
- **启发。** 如果要检验一种新动作表示是否真能重用，可以安排两次干预：固定行为向量，换目标姿态，观察模型如何过渡；再固定目标姿态，换源示范，观察动作内容是否随之改变。作者项目页的行列视频正好允许做这两种比较。[作者行为迁移矩阵][project]

<span id="reading-8" class="reading-anchor"></span>

## 来源

- **全文与版本**　[CVPR 出版页][cvf] · [会议终稿 PDF][pdf] · [arXiv HTML 全文][html] · [方法、实验和图像附录][appendix]。
- **原图与实验**　[整体架构图 2][arch] · [跨起姿迁移图 3][fig3] · [原表 1][table1] · [会议终稿采样比较表 4][finalapd]。中文架构图按论文与实现重绘。
- **代码与演示**　[作者仓库][repo] · [预训练权重与测试说明][readme] · [骨架、RGB 与潜空间插值演示][project]。

</div>

[cvf]: https://openaccess.thecvf.com/content/CVPR2021/html/Blattmann_Behavior-Driven_Synthesis_of_Human_Dynamics_CVPR_2021_paper.html
[pdf]: https://openaccess.thecvf.com/content/CVPR2021/papers/Blattmann_Behavior-Driven_Synthesis_of_Human_Dynamics_CVPR_2021_paper.pdf
[finalapd]: https://openaccess.thecvf.com/content/CVPR2021/papers/Blattmann_Behavior-Driven_Synthesis_of_Human_Dynamics_CVPR_2021_paper.pdf#page=8
[abs]: https://arxiv.org/abs/2103.04677
[html]: https://arxiv.org/html/2103.04677v2
[repo]: https://github.com/CompVis/behavior-driven-video-synthesis
[readme]: https://github.com/CompVis/behavior-driven-video-synthesis/blob/ec090009dd56926ecbccfc73b77f979a50e34af1/README.md#L122-L134
[project]: https://compvis.github.io/behavior-driven-video-synthesis/
[decoder]: https://github.com/CompVis/behavior-driven-video-synthesis/blob/ec090009dd56926ecbccfc73b77f979a50e34af1/models/pose_behavior_rnn.py#L574-L624
[regcode]: https://github.com/CompVis/behavior-driven-video-synthesis/blob/ec090009dd56926ecbccfc73b77f979a50e34af1/experiments/behavior_net.py#L635-L658
[samplecode]: https://github.com/CompVis/behavior-driven-video-synthesis/blob/ec090009dd56926ecbccfc73b77f979a50e34af1/experiments/behavior_net.py#L1288-L1293
[overview]: https://arxiv.org/html/2103.04677v2#S0.F1
[intro]: https://arxiv.org/html/2103.04677v2#S1
[arch]: https://arxiv.org/html/2103.04677v2#S1.F2
[conditional]: https://arxiv.org/html/2103.04677v2#S3.SS1
[disentangle]: https://arxiv.org/html/2103.04677v2#S3.SS2
[budget]: https://arxiv.org/html/2103.04677v2#S3.SS3
[flow]: https://arxiv.org/html/2103.04677v2#S3.SS4
[table1]: https://arxiv.org/html/2103.04677v2#S3.T1
[fig3]: https://arxiv.org/html/2103.04677v2#S3.F3
[evaluation]: https://arxiv.org/html/2103.04677v2#S4
[implementation]: https://arxiv.org/html/2103.04677v2#S4.SS1
[transfer]: https://arxiv.org/html/2103.04677v2#S4.SS2
[sampletable]: https://arxiv.org/html/2103.04677v2#S4.T2
[limits]: https://arxiv.org/html/2103.04677v2#S5
[appendix]: https://arxiv.org/html/2103.04677v2#A1
[training]: https://arxiv.org/html/2103.04677v2#A1.SS1
[umap]: https://arxiv.org/html/2103.04677v2#A1.F5
[protocol]: https://arxiv.org/html/2103.04677v2#A1.SS2
[probere]: https://arxiv.org/html/2103.04677v2#A1.SS2.SSS0.Px2
[extra]: https://arxiv.org/html/2103.04677v2#A1.SS3
[heldout]: https://arxiv.org/html/2103.04677v2#A1.SS3.SSS0.Px5
[appearance]: https://arxiv.org/html/2103.04677v2#A2
[image-table]: https://arxiv.org/html/2103.04677v2#A2.T4
[mtvae]: https://arxiv.org/abs/1808.04545

[table1pdf]: https://openaccess.thecvf.com/content/CVPR2021/papers/Blattmann_Behavior-Driven_Synthesis_of_Human_Dynamics_CVPR_2021_paper.pdf#page=6
[metriccode]: https://github.com/CompVis/behavior-driven-video-synthesis/blob/ec090009dd56926ecbccfc73b77f979a50e34af1/experiments/behavior_net.py#L1481-L1515
