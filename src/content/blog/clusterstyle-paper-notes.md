---
title: "[ECCV2026] ClusterStyle：同一种风格，怎样走出不同的步态？"
description: "从飞机式走路的对照演示出发，解读 ClusterStyle 如何用全局与时间窗原型保留类内差别，用两路注意力融合文本和参考骨架，并比较文字生成与动作迁移的实验。"
pubDate: "2026-12-06T09:42:00+08:00"
badge: "Paper"
tags: ["ClusterStyle", "ECCV 2026", "动作风格迁移", "文本驱动动作生成", "时间局部控制", "原型学习", "100STYLE", "HumanML3D", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**全文阅读**　[可翻译的 arXiv HTML][html] · [ECCV 原文 PDF][pdf] · [含推理算法的附录 HTML][appendix] · [作者动态演示][project]

<details class="paper-meta"><summary>论文信息 · ECCV 2026</summary>

*ClusterStyle: Modeling Intra-Style Diversity with Prototypical Clustering for Stylized Motion Generation*。Kerui Chen、Jianrong Zhang、Ming Li、Zhonglong Zheng、Hehe Fan。发表于 ECCV 2026，会议论文集第 599–618 页。下文用 20 页会议稿与 arXiv v2 核对主实验，算法细节另引 arXiv v1 随文附录。作者网站提供生成、迁移和原型对照视频。截至 2026-12-06，项目的 Code 按钮尚为空链接，公开项目仓库提供网页与演示素材。[出版记录][publisher] · [公开项目文件][repo]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

给定“向前走”的文字和一段模仿飞机的骨架，ClusterStyle 能让角色一边向前走，一边保留参考的展臂方式。它为同一风格学习多个代表性特征（原型），既描述整段的表现，也描述短时间内风格怎样变化。作者把两个局部原型的先后顺序对调，用并排视频展示同一种飞机步怎样演出两种变化。[原型顺序 1→8][demo18] · [原型顺序 8→1][demo81]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　SMooDi、BiFlow 已能让文本控制“做什么”，由参考骨架提供“怎么做”。例如，内容要求向后走时，期望保留向后的运动方向，又能从步态看出指定风格。[论文 §1–2][intro]

**现有痛点**　同属“飞机”风格的参考可以用不同幅度展开手臂。作者在图 1 观察到，换两段参考，SMooDi 仍容易生成近似的姿态；参考里的移动方向也可能随风格一起迁入，和内容文字发生冲突。[图 1][fig1]

**核心矛盾**　风格标签只说两段都像“飞机”，不足以教会模型保留它们之间的差异。直接保留整段参考的细节，又会把本应由文字决定的动作内容带过来。[论文 §1][intro]

**本文目标**　同时提高生成动作与内容文字的匹配度、与参考风格的匹配度，并让同一个风格类别有多种可辨别的表现。作者另测了给定内容骨架和风格骨架的迁移任务。[原表 1–2][results]

**切入角度**　把同类训练片段放在一起比较。能贯穿整段的习惯和只在某个短时段突出的变化，分别使用一种时间尺度来学习。[论文 §3.3][hier]

**核心 idea**　让一个类别拥有几个整段原型和更多短窗原型。编码器一边区分不同类别，一边学习同类内部的差异。生成器每次去噪都分别读取内容和风格，生成时还可以选择原型来干预表现。[论文图 2][arch]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

模型沿用在 HumanML3D 上预训练的动作潜空间扩散架构。参考动作进入风格编码器，内容文字进入 CLIP。带噪动作在去噪器里分别读取这两种条件，最后由 VAE 解码成骨架。若用户已经有内容动作，则从其加噪后的潜变量起步，沿用同一套生成参数。[论文 §3.1][overview] · [迁移算法][transfer]

<figure class="reading-figure"><a href="/paper-notes/clusterstyle/architecture.svg"><img loading="lazy" src="/paper-notes/clusterstyle/architecture.svg" alt="ClusterStyle 中文示意图。上方从参考骨架提取全局与时间窗特征，并在训练中分配原型。下方文本与参考风格分别参与交叉注意力，可以按原型引导去噪，最后由 VAE 输出三维动作。" /></a><figcaption>依原图 2、式 9–11 及附录 B–C 重绘。上半部分解释原型从哪里来，下半部分从用户实际提供的条件读到骨架输出。虚线标记可选的原型引导。骨架迁移采用空文本条件。<a href="https://arxiv.org/html/2512.02453v2#S3.F2">对照原图</a></figcaption></figure>

### 关键设计

1. **同一段参考，读两种时间尺度。** 六层 Transformer 将参考序列编码成每帧 512 维的特征。全序列做平均池化得到一个全局向量；再把序列切成互不重叠的时间窗，各窗分别池化。如果一段参考被切为四窗，送入风格注意力的是五个 512 维向量（四窗为示意）。它们都来自全身骨架。[论文 §3.3、§3.5][hier]
2. **把子风格当成平衡分配问题。** 训练数据提供“飞机”等风格类别，没给每段标注“飞机的第几种演法”。编码器先算同一类样本与各原型的相似度，再用 Sinkhorn 做近似均衡的分配，避免训练样本全部挤向同一个原型。每个原型按分配给它的特征均值做动量更新，旧中心的权重为 0.95。默认每类有 3 个全局原型、30 个局部原型。[论文 §3.2、式 4 与式 8][proto]
3. **既要认对类别，也要区分同类样本。** 类间损失帮助分开“飞机”和“星形”；类内损失把当前样本分到的原型当成正例，其余原型用作负例，尤其强调同类中其他原型。这样，即使分类正确，编码器仍有理由区分两种不同的展臂表现。两个层级各自接受这两类监督。[论文式 5–7、10][proto]
4. **动作分别查询内容与风格。** 风格调制适配器 SMA 的两路交叉注意力共享来自动作隐状态的查询 Q。文本提供一组 K、V，全局与局部风格向量提供另一组 K、V。两路输出按权重相加送回去噪器。内容条件仍有独立入口，风格也能在每一步改变结果。[论文 §3.4、式 11][sma]
5. **在采样过程中也能选择原型。** 用当前去噪估计解码出一个暂定动作，重新提取它的风格特征，再依据特征与所选原型的余弦距离引导潜变量更新。全局模式选择一个整段原型；局部模式为各输出时间窗指定原型，并求各窗距离之和。这给出了按时间编排子风格的入口。[附录 B，式 16–17][proto-guide]

### 一个完整例子

作者固定文字为“一个人向前走”，固定风格为“飞机”。先看三个全局原型的演示，比较同样向前行走时双臂展开的幅度。再看两段局部原型视频，一段先用 1 后用 8，另一段顺序相反。这次改变的是时间窗的目标特征，因而应该沿同一段动作的前后观察。原型编号来自训练，每个编号都没有预先规定的关节角度。正文的补充对照还把“星形”和“飞机”放在一起，提示读者留意两腿是否张开，光看手臂容易混淆。[作者演示][project] · [论文图 5 与讨论][discussion]

### 训练与推理

训练用两路动作—文本样本。HumanML3D 的配对数据维持文字与动作的对应；100STYLE 提供风格骨架和类别，预处理包含用 MotionGPT 生成伪描述。作者沿用前作选取 47 个风格类别的划分。总损失将两路去噪损失与风格编码器的监督相加。文本编码器是冻结的 CLIP ViT-L/14，预训练 VAE 使用 5 个动作潜向量，去噪器为 9 层、隐藏维度 256。按 §3.5 的更新范围，训练集中在风格编码器和 SMA 的风格 K/V 投影上。[论文 §3.1、§3.5][impl] · [数据细节][data]

作者报告单张 NVIDIA A6000 训练约 1 小时，批量 128，学习率 2×10⁻⁵；风格编码器先训练 1,800 次迭代，随后停止更新原型。这个计时针对复用预训练模型后的训练。文本生成使用 50 步 DDIM；骨架迁移沿用 SDEdit，先把内容动作编码并加噪，再在风格引导下还原。附录中的迁移伪代码显式使用空文本，内容由加噪前的骨架提供。[论文 §3.5][impl] · [附录 C 算法 1][transfer]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**文字内容 + 风格骨架。** 内容取自 HumanML3D，风格参考取自 100STYLE。以下节选会议原表 1；Top-3 与 MM Dist 衡量内容匹配，SRA 是风格识别准确率，FSR 是滑脚比例。FID 衡量动作特征的分布差异。[表 1 与指标说明][results]

| 方法 | FID ↓ | FSR ↓ | MM Dist ↓ | Top-3 ↑ | SRA (%) ↑ |
|---|---:|---:|---:|---:|---:|
| ChatGPT + MLD | 0.614 | 0.131 | 4.313 | 0.605 | 4.819 |
| SMooDi | 1.609 | 0.124 | 4.477 | 0.571 | 72.418 |
| BiFlow | 1.527 | 0.118 | 4.292 | 0.613 | 77.042 |
| StyleMotif | 1.551 | **0.097** | 4.354 | 0.586 | 77.650 |
| ClusterStyle | 1.137 | 0.113 | **3.610** | **0.708** | **78.101** |

**内容骨架 + 风格骨架。** 这里模型从带噪内容骨架出发；以下为会议原表 2 的代表行。[表 2][table2]

| 方法 | 滑脚 FSR ↓ | FID ↓ | SRA (%) ↑ |
|---|---:|---:|---:|
| Motion Puzzle | 0.197 | 6.871 | 67.233 |
| SMooDi | 0.095 | 1.582 | 65.147 |
| BiFlow | 0.087 | 1.566 | 70.238 |
| StyleMotif | 0.094 | 1.375 | 68.810 |
| ClusterStyle | **0.078** | **0.768** | **73.849** |

### 消融实验

**原型数量。** 下表节选原表 4 的生成实验。固定 3 个全局原型，将每类局部原型从 1 个加到 30 个，内容 Top-3 从 0.685 升至 0.708，风格分类略降。继续加到 50 个，FID 和 Top-3 又有小幅改善，但 SRA 下降。作者取 3/30，兼顾指标与计算量。[原表 4][abl]

| 全局 / 局部原型数 | FID ↓ | Top-3 ↑ | SRA (%) ↑ |
|---|---:|---:|---:|
| 1 / 30 | 1.143 | 0.701 | 76.226 |
| 3 / 1 | 1.313 | 0.685 | 78.744 |
| 3 / 30 | 1.137 | 0.708 | 78.101 |
| 3 / 50 | 1.092 | 0.711 | 77.302 |

**风格损失。** 只用类间损失时 SRA 为 75.182%，只用类内损失为 67.746%，两者联合为 78.101%。只用类间损失的 Top-3 达到 0.712，略高于联合损失的 0.708；联合监督的主要增益体现在风格识别。[原表 3，与表 2 并列][table2]

### 关键发现

1. **动作分布、文字对齐和风格匹配需要一起看。** 表 1 中 ChatGPT + MLD 的 FID 为 0.614，优于 ClusterStyle 的 1.137，但 SRA 只有 4.819%。生成一批整体像真实人体的动作，对“有没有照参考演”仍缺少辨别力。[原表 1][results]
2. **直接对照 BiFlow，文字生成上的改善以内容匹配更突出。** Top-3 由 0.613 升为 0.708，绝对差为 0.095；风格准确率从 77.042% 到 78.101%，绝对差为 1.059 个百分点。在骨架迁移中，FID 从 1.566 降到 0.768，不过原表没有逐帧内容轨迹误差。[原表 1][results] · [原表 2][table2]
3. **局部时间控制的证据主要在可视化。** 表 1 的 SRA 衡量风格类别，无法单独验证“第一个窗的展臂幅度跟了哪个原型”。图 5 和原型顺序交换视频才是观察这个问题的直接材料。[原文讨论][discussion] · [作者演示][project]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **保留类别内部的结构。** 只有类别没有子类型标注时，用同一类的多个聚类中心提供比单个分类目标更细的监督。类内其他原型也成为负例，促使编码器保留同类样本之间的区别。[论文 §3.2][proto]
- **学习到的中心也能用于干预。** 同一个中心既参与训练中的样本分配，又能在推理时成为当前生成动作要接近的目标。替换一个中心、保持文字和风格类别，可以观察子风格变化，而不必重训。[附录 B][proto-guide]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **控制坐标是参考骨架的时间窗。** 模型切分的是时间轴，每窗编码全身。仅有某段 RGB 视频里的一个空间区域，或想把前臂风格单独迁移时，这篇论文的输入与评测都没有直接覆盖这种指定方式。[论文 §3.1、§3.3][hier]
- **原型的语义需要通过输出来辨认。** 论文用展臂和腿部姿态解释若干原型，训练没有给每个原型命名。若要把编号做成面向动画师的“幅度”滑杆，还需要检验跨动作的一致性、幅度单调性以及切窗处的连续性。[原文图 5–7][discussion]
- **评测集中在已有参考域。** 训练和评测都依赖经过预处理的三维风格动作，论文采用既定风格划分。其他角色骨架、视频人物以及训练类别之外的风格需要额外验证。[附录 H][data]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **SMooDi（ECCV 2024）** 建立了内容文字配风格骨架的评测方式，使用风格适配和采样引导。ClusterStyle 的对照改变了参考动作的表示与注入方式，图 1 用同类的两段参考考验模型能否做出区别。[SMooDi 原文](https://arxiv.org/abs/2407.12783) · [ClusterStyle 图 1][fig1]
- **MulSMo / BiFlow** 通过内容与风格的双向信息交互调和两种条件，并拓展风格输入模态。对照两篇的原表，这里的 BiFlow 行对应 MulSMo 的 **BiFlow + MLD** 配置。换用更强的 MaTLD 后，MulSMo 自己报告 Top-3 为 0.676。解读模型差距时要同时看清楚基础生成器。[MulSMo 站内解读](/blog/tip2026-mulsmo/) · [MulSMo 表 1](https://arxiv.org/html/2412.09901v2#S3.T1) · [ClusterStyle 表 1][results]
- **Motion Puzzle** 以肢体分区组合多个参考骨架，适合检验手臂和腿可否独立选风格。ClusterStyle 的局部原型对应时间片。如果实验要回答“何时改变哪个部位”，这两种划分可以分别成为时间控制和部位控制的对照。[Motion Puzzle 项目](https://github.com/DK-Jang/motion_puzzle) · [ClusterStyle 层级表示][hier]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[ECCV 出版记录][publisher] · [会议 PDF][pdf] · [arXiv v2 正文][html] · [arXiv v1 附录][appendix] · [作者项目与演示][project] · [作者的公开仓库][repo]。实验数值为作者报告，架构图为本解读重绘。核对日期为 2026-12-06。

</div>

[html]: https://arxiv.org/html/2512.02453v2
[pdf]: https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/2885.pdf
[publisher]: https://link.springer.com/chapter/10.1007/978-3-032-37314-4_33
[project]: https://1233chen.github.io/ClusterStyle/
[repo]: https://github.com/1233chen/ClusterStyle
[demo18]: https://1233chen.github.io/ClusterStyle/mp4/prototype/local1-8.mp4
[demo81]: https://1233chen.github.io/ClusterStyle/mp4/prototype/local8-1.mp4
[intro]: https://arxiv.org/html/2512.02453v2#S1
[fig1]: https://arxiv.org/html/2512.02453v2#S1.F1
[arch]: https://arxiv.org/html/2512.02453v2#S3.F2
[overview]: https://arxiv.org/html/2512.02453v2#S3.SS1
[proto]: https://arxiv.org/html/2512.02453v2#S3.SS2
[hier]: https://arxiv.org/html/2512.02453v2#S3.SS3
[sma]: https://arxiv.org/html/2512.02453v2#S3.SS4
[impl]: https://arxiv.org/html/2512.02453v2#S3.SS5
[appendix]: https://arxiv.org/html/2512.02453v1#A1
[proto-guide]: https://arxiv.org/html/2512.02453v1#A2
[transfer]: https://arxiv.org/html/2512.02453v1#A3
[data]: https://arxiv.org/html/2512.02453v1#A8
[results]: https://arxiv.org/html/2512.02453v2#S4.T1
[table2]: https://arxiv.org/html/2512.02453v2#S4.T3
[discussion]: https://arxiv.org/html/2512.02453v2#S4.SS4
[abl]: https://arxiv.org/html/2512.02453v2#S4.T4
