---
title: "[ACMMM2026] HyperSketch：让同一段视频的线条随时间由繁到简"
description: "解读 HyperSketch: Controllable Video Sketching in a Style Hyperspace。从徒步视频的可操作示例理解四维 Bernstein 多项式如何驱动 Bézier 笔画，核对墨迹目标、分阶段拟合、消融及用户研究。"
pubDate: "2026-12-02T18:44:00+08:00"
badge: "Paper"
tags: ["HyperSketch", "ACM MM 2026", "视频素描", "矢量动画", "风格控制", "Bernstein 多项式", "Bézier 曲线", "点轨迹", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />

<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**全文与演示**　[arXiv HTML 全文][html] · [论文 PDF][pdf] · [直接试用作者的徒步视频播放器][demo] · [官方代码][code]

<details class="paper-meta"><summary>论文信息与阅读范围 · ACM Multimedia 2026</summary>

*HyperSketch: Controllable Video Sketching in a Style Hyperspace*，作者 Xinding Zhu、Xinye Yang、Yingping Yang、Mengjian Li、Fei Gao、Jiazhou Chen，发表于 ACM Multimedia 2026，第 16316–16324 页。本文对照 arXiv v1、作者代码及徒步演示的公开参数；下文标明的控制点坐标来自本文复算，实验表和用户评分来自论文。本次没有重新运行 GPU 拟合。[ACM 出版记录][venue] · [作者出版页][author] · [项目页][project]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**HyperSketch 把一段视频拟合成一套可以反复编辑的矢量笔画。** 先让笔画学会跟着画面里的对象运动，再让同一批笔画学会在三条风格轴上变化。于是，创作者可以让徒步视频开头画得细，走到一半逐渐减少墨迹，结尾加重铅笔画风；人物何时迈步仍由源视频提供。[论文图 1][fig1] · [徒步演示][demo]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　静态图像素描已能控制抽象程度和细节。视频多了一层要求：这一帧画袖口的线，下一帧还应随着袖口走，否则单帧都画得像，连起来却会闪。[相关工作][related] · [跨帧对照，图 5][qualfig]

**现有痛点**　逐帧优化给了笔画很大自由度，也容易让它们在帧间跳位。已有矢量视频素描可以保持轮廓连贯，但通常为一段视频生成一种画法。创作者想让一个镜头中途从写实变抽象，就得重新处理，或者自己解决两种结果怎样接上。[引言][intro]

**核心矛盾**　控制要求笔画可以改变，一致性要求它别乱跑。如果把“笔画跟着对象移动”和“画风改变导致笔画移动”混成一件事，拉高简洁度时，袖口就有可能滑到手背上。[时间一致性][temporal] · [跨风格一致性][cross]

**本文目标**　给定源视频与风格提示词，将每个时间位置和每组风格设置映射到一帧矢量素描。视频拟合完成后，用户可以改写随时间变化的风格曲线，在浏览器中预览。[播放器设计][ui]

**切入角度**　记录每一笔的几何形状。同一笔由四个二维控制点定义，只要这些点在时间和风格变化时连续移动，系统就有一套可以求值、插值和缩放的动画表示。[笔画表示][representation]

**核心 idea**　为每个控制点的横、纵坐标各学一个四变量函数。它同时接收时间、保真度、简洁度和文字引导强度；通过原视频、跟踪点、目标墨量和风格文字约束函数的系数。编辑风格曲线，相当于在这套已拟合的函数上选择另一条播放路径。[原文图 2][fig2]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

这里有两个速度差异很大的环节。**离线**为当前视频拟合笔画：用 CoTracker 得到点轨迹，用 CLIP 和运动信息初始化笔画，经过多次可微渲染更新系数。**在线**读取该视频保存的系数，在时间滑块和三条风格曲线给定的位置求值，画出当前帧。换一条播放曲线可以沿用这份文件；换一段源视频则要重新拟合。[原文图 2][fig2] · [实现细节][impl] · [官方代码][code]

<figure class="reading-figure"><a href="/paper-notes/hypersketch/architecture.svg" target="_blank" rel="noopener"><img loading="lazy" src="/paper-notes/hypersketch/architecture.svg" alt="上半部展示源视频跟踪、笔画初始化、离线四阶段优化与五项损失，下半部展示时间与三条风格曲线怎样通过已学系数得到四个控制点并绘制一笔。" /></a><figcaption>依据原文图 2–4 重绘，点击可放大。上半部回答模型怎样为这段视频学到系数，下半部回答拖动一条曲线时画布上到底改了什么。</figcaption></figure>

### 关键设计

1. **区分“沿一笔画线”和“让这一笔动起来”。** 在单帧里，三次 Bézier 笔画有两个端点、两个内部控制点。沿曲线从头走到尾，是在画一笔。换到另一帧或另一种风格时，HyperSketch 用四变量 Bernstein 多项式重新计算这四个点的坐标。论文的 50 帧设置里，时间轴次数为 11，三个风格轴各为 1，因此**每个控制点的每个坐标**有 12 × 2 × 2 × 2 = 96 个系数。优化时在 50 个时间位置、每个风格轴的 3 个锚点上取样，共有 1,350 种组合。[表示与公式][representation] · [采样设置][impl]
2. **让每个风格旋钮对应一种可计算的目标。** 保真度 β 改变与原帧比较时所用的 CLIP 视觉层：低值更看重抽象形状与整体语义，高值更看重细节。简洁度 γ 控制墨迹覆盖率，目标是同一时刻和其他风格条件下的参考墨量乘以 0.25 的 γ 次方。例如 γ 取 0、0.5、1，目标分别是参考墨量的 100%、50%、25%。文字强度 δ 调节素描与指定提示词的 CLIP 对齐损失，三个锚点的训练权重为 0、1、2。播放器可以连续改变这条已拟合提示词的作用强度。[保真度][sem] · [墨迹目标][ink] · [文字引导][textloss]
3. **时间跟踪和跨风格稳定分别约束。** 假设袖口笔画上的一个采样点，比参考帧里最近的 CoTracker 点向右偏 3 像素。到另一帧，时间损失希望它仍在这条跟踪轨迹右侧约 3 像素。跨风格损失则在同一帧比较同一笔画采样点的位置，把不同画法下过大的位置方差压下来。前者利用视频说明袖子往哪走，后者避免改画风时把袖子画到别处；两项都是软约束。[时间损失][temporal] · [跨风格损失][cross]
4. **按照时间、保真、简洁、文字的顺序拟合。** 初始位置由 CLIP 注意力和运动热图共同指导，默认布置 32 笔，再以岭回归从轨迹初始化系数。每增加一条轴，将前一阶段的系数复制到新增维度，加少量扰动，以梯度掩码限定这一阶段可更新的部分。默认四阶段分别迭代 1,000、500、200、100 次。这样在尚未画稳运动轮廓时，不必同时求解全部风格组合。[分阶段图 3][stagefig] · [训练细节][impl]

### 用作者的徒步示例检查“简洁”改了什么

打开演示、暂停播放，把时间停在中点，保持保真度与文字引导不变，只拖动简洁度曲线。播放器始终逐条绘制同一组 32 笔。用页面自带的 224 × 224 坐标和系数复算，在时间 α = 0.5、保真度 β = 0.5、文字强度 δ = 0 时，第一笔起点随 γ 从 0 经 0.5 到 1，依次约为 **(120.04, 17.04) → (120.30, 17.13) → (120.56, 17.22)**。中点恰落在两个端值的平均位置，与这条风格轴使用一次多项式吻合。这个核验说明单笔端点怎样移动；整幅图的墨量还取决于所有笔画的弯曲、长度和重叠，未必精确达到训练目标。[可操作的徒步示例][demo] · [播放器求值与绘制源码][playercode]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 与原视频的外观差距有多大？

作者使用 DAVIS 的 10 段视频，每段最多 50 帧。HyperSketch 与 CLIPascene 都取 3 档保真度、4 档简化程度；其余三种方法通过设定 4、8、16、32 条笔画得到四档结果。因此，各方法的“简化”操作并不相同。下表直接采用原表 **AVE** 汇总行；部分基线的 AVE 与四个展示值的简单平均有出入，论文没有说明这个差别。[评估协议与表 1][table1]

| 方法 | CLIP 误差 ↓ | LPIPS 感知误差 ↓ |
|---|---:|---:|
| HyperSketch | **6.91** | 1.57 |
| CLIPascene | 7.09 | 2.32 |
| DMTSketch | 7.69 | 1.43 |
| SketchVideo | 8.27 | 1.85 |
| CLIPasso | 7.78 | **1.37** |

HyperSketch 在 CLIP 特征上与源画面的平均差距最小；在 LPIPS 上，CLIPasso 和 DMTSketch 更低。两列衡量的都是与画面的差距。要判断一条轮廓会不会闪，还得看跨帧视频与时间一致性评价。另一项实验把文字强度 δ 从 0 到 1 取 11 档，在 50 帧及其余两条风格轴各 3 档的组合上测试；图 7 中，与“铅笔素描”提示词的 CLIP 余弦距离随 δ 上升而下降。[原表 1][table1] · [动态对照][qualfig] · [文字响应曲线][textfig]

### 消融：四维函数和分阶段优化分别有什么用？

| 作者改变了什么 | 保持什么一致 | 观察到的结果 |
|---|---|---|
| 用四个一元多项式相加，替换四维张量积 | 训练目标和损失相同，同看 9 组保真度 × 简洁度 | 加法模型的九组图彼此更像；完整模型能呈现更清楚的组合差异。[图 8][ablbasis] |
| 一开始就同时优化四个维度 | 总优化时间相同 | 一阶段方案约完成 150 次迭代，仍留有杂线、轮廓不稳定；分阶段方案的结构更清楚。[图 9][ablstage] |

第一项对照检验的是**交互项**。在加法模型里，调简洁度给控制点带来的位移与当前保真度无关；张量积则允许同样的简化操作在抽象画法和写实画法下产生不同位移。第二项对照检验的是有限时间内的收敛效果。这两项在正文中都是视觉比较，图中没有对应的消融误差或收敛耗时。[消融分析][abl]

### 用户实际能感受到哪些控制？

20 名参与者有计算机图形学背景且用过动画工具，之前没有制作素描动画的经验。每人约用 10 分钟探索示例，再以 5 分制打分。下表按图 10 的标签抄录。[用户研究及图 10][userfig]

| 评价项 | 均值 ± 标准差 |
|---|---:|
| 时间一致性 | 4.85 ± 0.36 |
| 保真度可控性 | 4.45 ± 0.67 |
| 简洁度可控性 | 4.65 ± 0.59 |
| 文字引导可控性 | 4.40 ± 0.70 |
| 界面易用性 | 4.85 ± 0.44 |
| 总体满意度 | 4.60 ± 0.49 |

时间一致性和界面易用性并列最高；文字强度的均值最低、意见也最分散。这项实验衡量短时使用体验，没有测量动画师完成指定风格修改需要几分钟或几次操作。[研究设置][userstudy]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **把风格变成可编排的时间曲线。** 徒步者在同一时刻可以有多种画法，保真、简洁和文字强度分别由曲线指定。要让结尾少几笔墨，只需编辑后段的简洁度曲线；没必要改变源视频的人物轨迹。这让“发生什么”和“此刻怎么画”在编辑界面上有了不同的入口。[用户界面][ui] · [实机示例][demo]
- **能独立拖动，不代表感知属性已完全分离。** 四个输入坐标让作者可以固定其余值，只改一个值做对照；乘积项又允许它们共同影响同一个笔画控制点。图 6 展示了单轴变化的外观，表 1 和图 7 没有进一步量化“简洁度变化让保真度下降多少”。要验证这类串扰，可以固定时间，遍历 β、γ 网格，同时记录墨量和原图特征距离。[单轴展示][axisfig] · [量化结果][table1]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **跟踪错了，平滑的线也可以画错地方。** 快速运动或长时间遮挡会让二维点对应失准，时间损失可能沿着错误轨迹移动笔画。一个连续多项式能让坐标连续变化，但无法单凭连续性识别“这已经是另一个人的袖口”。[作者局限讨论][limits]
- **实时的是已拟合视频的播放与改参。** 为新视频拟合时，每次优化要在许多时间和风格组合上反复可微渲染，作者将 DiffVG 缺少批量渲染支持列为瓶颈。正文报告了迭代设置，未给出每段视频的离线耗时或播放器实测帧率。用户研究中的 10 分钟是体验时长。[实现][impl] · [局限][limits]
- **风格词也有适用范围。** 演示中的 δ 控制已经参与拟合的“铅笔素描”引导强度。现有结果支持在三个风格参数内插值；临时换用一个从未参与拟合的新提示词，或要求人物改做另一个动作，均超出了该播放器展示的能力。[文字损失][textloss] · [播放器][demo]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **DMTSketch** 是理解本文最直接的前作，同一团队用可微多项式表示笔画控制点随时间的运动。HyperSketch 将其扩展为“时间与风格共同决定笔画位置”，并额外约束同一时刻在多种画法下的几何一致性。[DMTSketch 作者项目][dmt] · [HyperSketch 表示][representation]
- **CLIPascene** 研究单张场景图的抽象类型和程度。将它用于视频时，可以问每一帧画得像不像；HyperSketch 多问了一步，风格逐渐改变时，同一条轮廓能不能稳定走过整段。原表保留了两者的外观比较，动态差异可对照图 5。[CLIPascene 作者项目][clipascene] · [原文对照][qualfig]
- **与站内 TCAM 对读。** 两者都用现成的二维点轨迹，读出的东西完全不同。TCAM 为一句动作描述选出支持它的轨迹；HyperSketch 用跟踪位移指导屏幕上的线条怎么走。因而它能启发人体动画里的风格曲线设计，但不能据此推出骨骼关节、动作语义或三维接触已被恢复。[站内 TCAM 解读](/blog/wacv2027-tcam/) · [HyperSketch 的轨迹约束][temporal]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[ACM 出版记录][venue] · [arXiv HTML 全文][html] · [PDF][pdf] · [作者项目与播放器][project] · [源码与运行入口][code]

</div>

[venue]: https://doi.org/10.1145/3767308.3835664
[html]: https://arxiv.org/html/2609.00919v1
[pdf]: https://arxiv.org/pdf/2609.00919v1
[author]: https://californiachen.github.io/publications/2026MM-HyperSketch/
[project]: https://xinjunzi.github.io/HyperSketchWeb/
[demo]: https://xinjunzi.github.io/HyperSketchWeb/players/hike.html
[code]: https://github.com/xinjunzi/HyperSketch
[playercode]: https://github.com/xinjunzi/HyperSketchWeb/blob/main/players/hike.html#L584-L664
[dmt]: https://xinjunzi.github.io/DMTSketchWeb/
[clipascene]: https://clipascene.github.io/CLIPascene/
[fig1]: https://arxiv.org/html/2609.00919v1#S0.F1
[intro]: https://arxiv.org/html/2609.00919v1#S1
[related]: https://arxiv.org/html/2609.00919v1#S2.SS1
[fig2]: https://arxiv.org/html/2609.00919v1#S2.F2
[representation]: https://arxiv.org/html/2609.00919v1#S3.SS1
[sem]: https://arxiv.org/html/2609.00919v1#S3.SS2.SSS1
[ink]: https://arxiv.org/html/2609.00919v1#S3.SS2.SSS2
[textloss]: https://arxiv.org/html/2609.00919v1#S3.SS2.SSS3
[temporal]: https://arxiv.org/html/2609.00919v1#S3.SS2.SSS4
[cross]: https://arxiv.org/html/2609.00919v1#S3.SS2.SSS5
[stagefig]: https://arxiv.org/html/2609.00919v1#S3.F3
[ui]: https://arxiv.org/html/2609.00919v1#S3.SS4
[impl]: https://arxiv.org/html/2609.00919v1#S3.SS5
[qualfig]: https://arxiv.org/html/2609.00919v1#S3.F5
[axisfig]: https://arxiv.org/html/2609.00919v1#S4.F6
[table1]: https://arxiv.org/html/2609.00919v1#S4.T1
[textfig]: https://arxiv.org/html/2609.00919v1#S4.F7
[ablbasis]: https://arxiv.org/html/2609.00919v1#S4.F8
[ablstage]: https://arxiv.org/html/2609.00919v1#S4.F9
[abl]: https://arxiv.org/html/2609.00919v1#S4.SS3
[userfig]: https://arxiv.org/html/2609.00919v1#S4.F10
[userstudy]: https://arxiv.org/html/2609.00919v1#S4.SS4
[limits]: https://arxiv.org/html/2609.00919v1#S4.SS5
