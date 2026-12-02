---
title: "[ACMMM2026] StickFree：在指定帧画一个火柴人，怎样让前后动作也接得上？"
description: "从走路时抬手的手绘例子，讲解 StickFree 怎样在扩散采样后期联合调整动作与文本编码。对照两套数据集、四张原表和手绘示例，区分草图对齐、动作平滑和三维位置控制。"
pubDate: "2026-12-02T18:55:00+08:00"
badge: "Paper"
tags: ["StickFree", "ACM MM 2026", "文本生成动作", "火柴人草图", "姿态控制", "扩散引导", "StickMotion", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />

<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**读原文**　[可翻译的 HTML 全文][html] · [PDF][pdf] · [ACM 出版记录][acm]

<details class="paper-meta"><summary>论文信息与阅读范围 · ACM Multimedia 2026</summary>

*StickFree: Fine-grained Motion Generation via Freely Compatible Stickman Guidance*，作者 Yiwei Fang、Tao Wang、Ke Jin、Jiawei Du、Lei Jin。发表于第 34 届 ACM Multimedia，页码 1900–1909。本站 HTML 由作者署名的 CC BY 4.0 正式版 PDF 转换，可跳转至图、表及原页。本篇核对正文、公式 (1)–(6)、图 1–5 与表 1–4。数值来自原文，表 1–2 的跨条件均值另行注明；本次未运行生成模型。[出版记录][acm] · [许可][license]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

给模型一句“一个人向前走”，再在选定帧画出手臂的姿势，StickFree 就用这张草图引导预训练扩散模型生成整段三维动作。**它同时调整两样东西：关键帧附近的动作，以及模型内部对这句话的编码。** 前者让抬手有过渡，后者让常见步态给文字未提到的手臂动作留出余地。[手绘示例，图 4][fig4] · [整体框架，图 2][fig2]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　文本能说明在走路、踢腿或下跪，画几根线则能说明两臂张开多大、哪条腿弯着。已有模型分别尝试了详细文字、三维关节坐标和二维草图三种控制接口。[图 1 与引言][p2]

**现有痛点**　一句“单腿站立”容许许多姿态，补写左右、角度和前后关系很费力。输入三维坐标需要用户先确定深度和坐标系。即使能准确指定一帧，前一帧和后一帧也可能突然变形。[图 1][p2]

**核心矛盾**　草图要求“这一刻像我画的”，整段动作要求“身体自然地进入和离开这个姿势”。如果只改正中一帧，动画可能跳变；如果把附近每帧都拉成草图的样子，动作又会停住。[方法 §3.2][p4]

**本文目标**　让用户为一个或多个任意帧指定草图，在同一条文字描述下生成符合这些姿态的动作，并使这一控制方式能复用到不同的文本动作扩散模型。[任务定义][p3]

**切入角度**　扩散采样后期已经看得出大致动作。此时可以比较“这几帧三维姿态”和“用户的二维草图”相差多少，把差异传回当前预测，再继续去噪。[采样流程][p4]

**核心 idea**　先学一个草图与三维姿态共用的特征空间，允许一幅二维图对应一组相似姿态。采样时将中心帧拉得最强、相邻帧拉得稍弱，同时限制文本编码该往哪些方向更新。[CIG 与 STSG][p4] · [文本更新公式][p5]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

**用户交给系统的是一句话，以及若干“草图、帧号”对。** 草图由相连的二维肢段构成，每条肢段均匀采样若干点。扩散骨干从噪声生成长度为 N 的动作序列；计算引导时，先从骨盆相对的动作表示恢复绝对三维姿态，再与草图比较。最终输出连续的三维动作。指定了哪一帧是确定的，那一帧具体有多像草图则取决于优化结果。[任务定义][p3] · [公式 (1)–(4)][p4]

<figure class="reading-figure"><a href="/paper-notes/stickfree/architecture.svg" target="_blank" rel="noopener"><img loading="lazy" src="/paper-notes/stickfree/architecture.svg" alt="StickFree 架构图：预先对齐二维草图和三维姿态的编码器；采样后期用同一对齐误差更新邻近动作和文本编码，再由扩散骨干生成动作。" /></a><figcaption>依原文图 2 和公式 (1)–(6) 重绘。读图时可以沿草图误差往回追两条路，一条改动作，另一条改此次采样使用的文本条件。</figcaption></figure>

### 关键设计

1. **两个编码器让二维图与三维姿态可以比较。** 草图编码器 Eₛ 与姿态编码器 Eₐ 用配对样本一起训练。均方误差拉近同一姿态的两种表示，三元组损失让相近姿态在特征空间聚集。推理时用草图编码作锚点，当前姿态向这个邻域移动。论文所说的“免重训”指可以沿用动作扩散骨干的权重；草图与姿态的对齐能力来自这一步训练。[§3.2][p4]
2. **CIG 给姿态调整留出前后过渡。** 假设在第 40 帧画了抬手。默认半径为 2，系统会把第 38–42 帧的预测姿态与草图比较，用对齐误差的梯度调整动作。按原式的衰减率 0.1，从第 38 到 42 帧，梯度乘数依次为 **0.8、0.9、1.0、0.9、0.8**。这些数是对已有梯度的缩放，五帧最终会移动多少还取决于各自的误差。窗口外乘数为 1；由于绝对姿态依赖此前根关节运动，窗口前的根轨迹仍可能收到梯度。[时间加权，式 (1)–(4)][p4]
3. **STSG 调整文本编码，让“向前走”容得下抬手。** 模型先计算约束帧的预测动作特征范数之和，再求它对文本编码的梯度，用来衡量各编码分量对这些帧的影响。草图对齐误差也会对文本编码给出一个更新方向，前一个梯度对后一个方向加权。采样时保留原句，更新的是数值向量。这里的显著性并没有直接标出哪个词管左手，也没有预设草图与文字冲突时谁总能胜出。[§3.3，式 (5)–(6)][p5]
4. **在去噪后期反复修正。** 早期先让文本骨干形成粗略动作，后期每个启用引导的时间步都反复预测、修正并按扩散日程重新加噪，随后进入下一个时间步。实验采用 50 步 DDIM，HumanML3D 和 KIT-ML 的引导启动阈值分别为 10 和 5，每个引导步内迭代 10 次。文本编码用 Adam 更新，动作序列用 SGD 更新，两者学习率都为 1.0。这些是**推理期**的优化设置。[图 2][fig2] · [实现细节][p5]

<figure class="reading-figure"><a href="/paper-notes/stickfree/fulltext/assets/0091-picture.png" target="_blank" rel="noopener"><img loading="lazy" src="/paper-notes/stickfree/fulltext/assets/0091-picture.png" alt="原文图 4：向前走时控制手臂，给动作补间提供多个草图，以及从不同视角画鞠躬姿势。" /></a><figcaption>原文图 4，Yiwei Fang 等，CC BY 4.0。左列上下两排都在向前走，重点看中间黄色人偶的手臂。中列给出动作补间，右列展示从不同视角画鞠躬。这组输入由用户绘制。</figcaption></figure>

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 草图画出的姿态出现了吗？

原表 1、2 从每个文本–动作对的真实动作中随机抽一帧，用 StickMotion 的 SGA 算法生成草图，每条描述重复 20 次取平均。HumanML3D 测跳、跑、舞蹈和下跪；KIT-ML 测推、挥手、舞蹈和下跪。其中 GMD 只评了 HumanML3D。下面列出几组可直接比较的均值，每对箭头都是**同一骨干加引导前 → 加引导后**。StiSim 越大表示越符合草图；MPJPE 越小表示越接近真实三维姿态，原表未标该列单位。滑脚比例与抖动越低越好，后者单位为 m/s³。[设置][p5] · [完整表 1][t1] · [完整表 2][t2]

| 数据集 / 动作 | 扩散骨干 | StiSim ↑ | MPJPE ↓ | 滑脚比例 ↓ | 抖动 ↓ |
|---|---|---:|---:|---:|---:|
| HumanML3D / 跳 | GMD | 0.05 → 0.15 | 0.18 → 0.13 | 0.082 → 0.064 | 20.68 → 19.43 |
| HumanML3D / 跳 | ReMoDiffuse | 0.06 → 0.29 | 0.16 → 0.12 | 0.085 → 0.079 | 20.90 → 20.58 |
| HumanML3D / 跳 | StickMotion | 0.10 → 0.54 | 0.14 → 0.10 | 0.052 → 0.049 | 18.66 → 16.90 |
| HumanML3D / 跑 | StickMotion | 0.08 → 0.22 | 0.17 → 0.13 | 0.133 → 0.144 | 13.19 → 12.21 |
| HumanML3D / 下跪 | StickMotion | 0.39 → 0.60 | 0.21 → 0.16 | 0.041 → 0.039 | 4.63 → 6.52 |
| KIT-ML / 挥手 | StickMotion | 0.25 → 0.37 | 0.05 → 0.04 | 0.092 → 0.088 | 5.22 → 4.95 |

在两张表列出的所有骨干–动作组合中，StiSim 都提高了。按表中已四舍五入的数值逐组合等权复算，HumanML3D 的 12 组从 0.105 升到 0.318（约 **+0.213**），KIT-ML 的 8 组从 0.235 升到 0.361（约 **+0.126**）。对照跑步的滑脚和下跪的抖动，可以看到草图画得更像与整段动作更平滑是两种不同结果。[原表 1][t1] · [原表 2][t2]

### 整段动作还符合文本吗？

原表 3 评估 HumanML3D 测试集。StickMotion 和 StickFree 各接收三幅火柴人，OmniControl 接收三帧显式三维坐标，原始 ReMoDiffuse 只用文本。下面摘录原表均值。R@1、R@3 看生成动作与正确文本的检索匹配；FID 衡量整批生成动作与真实动作的分布距离；MM Dist 衡量文本与动作嵌入的距离。[评估条件][p6] · [含各列误差的完整表 3][t3]

| 方法 | R@1 ↑ | R@3 ↑ | FID ↓ | MM Dist ↓ | MultiModality ↑ |
|---|---:|---:|---:|---:|---:|
| OmniControl | 0.315 | 0.591 | 2.643 | 5.528 | — |
| StickMotion | 0.518 | 0.797 | 0.107 | 2.953 | 2.256 |
| ReMoDiffuse | 0.510 | 0.795 | **0.103** | 2.974 | 1.795 |
| ReMoDiffuse + StickFree | **0.519** | **0.802** | 0.127 | **2.950** | **2.434** |

ReMoDiffuse 加引导后，检索与文本–动作距离有小幅改善，FID 却由 0.103 增至 0.127。更有力的结论是关键姿态变得可控，同时文本匹配得以保持；各项生成质量指标的变化方向并不一致。[表 3][t3]

### 消融：哪一步在起作用？

作者固定 ReMoDiffuse 和 HumanML3D。下表摘录原表 4；除列出的改动外，采用默认设置（半径 2、启动阈值 10、内循环 10 次）。[完整表 4][t4]

| 引导方式或改动 | StiSim ↑ | MPJPE ↓ | 滑脚比例 ↓ | 抖动 ↓ |
|---|---:|---:|---:|---:|
| 直接以绝对三维姿态引导 | 0.19 | 0.193 | 0.120 | 9.02 |
| 只看中心帧，半径 0 | 0.25 | 0.147 | 0.119 | 9.07 |
| **完整模型，半径 2** | **0.30** | **0.131** | **0.113** | **8.92** |
| 扩到半径 3 | 0.32 | 0.134 | 0.116 | 8.98 |
| 更早引导，阈值 15 | 0.32 | 0.127 | 0.121 | 9.76 |
| 每步内循环增至 15 次 | 0.33 | 0.127 | 0.120 | 8.81 |
| 更新文本，去掉显著性加权 | 0.28 | 0.146 | 0.117 | 12.29 |
| 只用 CIG，固定文本编码 | 0.26 | 0.151 | 0.103 | 9.55 |

- **看邻帧有效，范围也有代价。** 从单帧扩到五帧，草图对齐和三维误差都改善；再扩到七帧，StiSim 略升，但三维误差、滑脚和抖动均较五帧回升。
- **更早介入或多算几轮，换来不同代价。** 阈值从 10 调到 15 后，三维误差更低，抖动升到 9.76。内循环从 10 加到 15 后，对齐继续提高，滑脚比例也随之上升。
- **文本显著性主要防止更新跑偏。** 去掉显著性后，抖动由 8.92 升至 12.29。图 5 另取四类动作各 20 例、每例重复 100 次，跟踪文本向量到同动作关键词样本中心的距离；加权后向量更靠近原类别。这支持“嵌入漂移减小”，至于每个语义细节是否保留，还要看动作本身。[表 4][t4] · [图 5][fig5]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **最有说服力的比较是把 StickFree 加到 StickMotion 上。** StickMotion 本来就会读火柴人，跳跃的 StiSim 仍从 0.10 升至 0.54。这组对照比“有草图”对“只有文字”更能说明，采样时如何使用草图也会影响控制效果。[表 1][t1]
- **帧号给了明确的时间接口，二维草图给姿态留下余地。** 用户可以确定“在哪一帧举手”，不必为肘部深度和过渡轨迹逐一填数。放到动作创作里，最合适的需求是“走到这里时把手抬成这个样子”；若要求“手掌准确贴在某个三维表面”，还缺少目标几何和接触约束。[任务定义][p3] · [手绘应用][fig4]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **真实手绘与自动草图之间，还有一段没有量化的差距。** 表 1–2 的草图和真值姿态同源。图 4 展示人画的姿态也能起作用，十页正文没有列出随笔画缺失、左右颠倒、视角偏差变化的成功率；用户研究细节列在另附材料。[实验设置][p5] · [图 4][fig4]
- **保住其他部位、满足接触、解决文字冲突，是三个额外要求。** 走路改手臂的示例可以看见局部变化，但没有未编辑关节误差表。同样，文本写“手臂下垂”而草图要求举手时，文中没有给出固定的优先级。若用它搭建编辑器，可以分别记录目标关节误差、非目标部位漂移和接触误差，判断用户改一处牵动了哪些地方。[应用示例][fig4] · [显著性机制][p5]
- **可插拔省下的是重训骨干的成本。** 新的骨干仍需提供可求导的去噪预测，并能将输出恢复为姿态。每个引导步多次前后向计算带来采样开销；正文给出步数和迭代数，未给出单段耗时或实时帧率。[实现细节][p5] · [消融讨论][p8]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **StickMotion（CVPR 2025）** 提出火柴人表示、自动草图生成和 StiSim 评估，也训练模型学习文字与草图条件。StickFree 继承了它的输入语言和指标，把新的控制机制放到已有骨干的采样过程中。两篇连读，容易看清哪些能力来自草图表示，哪些来自后期引导。[StickMotion 原文][stickmotion] · [StickFree 表 1][t1]
- **CondMDI（SIGGRAPH 2024）** 在训练阶段用随机关键帧与关节条件学习动作补间。若已经掌握部分真实三维动作，要观察这些值如何被保留，可以从 CondMDI 读起；若只有画出的关键姿态，StickFree 更接近这个输入条件。[站内 CondMDI 解读](/blog/siggraph2024-condmdi/) · [StickFree 任务定义][p3]
- **ProjFlow（CVPR 2026）** 在流匹配采样中对指定的线性空间约束做投影。比较两者时，可以固定同一个问题：究竟是要“抬手形状像草图”，还是“指定关节到给定坐标”？前者可用二维外形相似度衡量，后者需要直接检查坐标残差。[站内 ProjFlow 解读](/blog/cvpr2026-projflow/) · [StickFree 评价指标][p5]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[可翻译的 HTML 全文][html] · [10 页正式版 PDF][pdf] · [ACM 出版记录][acm] · [ACM Multimedia 2026 官方日程][program] · [CC BY 4.0 许可][license]

</div>

[html]: /paper-notes/stickfree/fulltext/
[pdf]: /paper-notes/stickfree/fulltext/source.pdf
[acm]: https://doi.org/10.1145/3767308.3834948
[license]: https://creativecommons.org/licenses/by/4.0/
[program]: https://2026.acmmm.org/site/ACMMM2026_Full_Programme.pdf#page=155
[stickmotion]: https://openaccess.thecvf.com/content/CVPR2025/html/Wang_StickMotion_Generating_3D_Human_Motions_by_Drawing_a_Stickman_CVPR_2025_paper.html
[p2]: /paper-notes/stickfree/fulltext/#page-2
[p3]: /paper-notes/stickfree/fulltext/#page-3
[p4]: /paper-notes/stickfree/fulltext/#page-4
[p5]: /paper-notes/stickfree/fulltext/#page-5
[p6]: /paper-notes/stickfree/fulltext/#page-6
[p8]: /paper-notes/stickfree/fulltext/#page-8
[fig2]: /paper-notes/stickfree/fulltext/#figure-2
[fig4]: /paper-notes/stickfree/fulltext/#figure-4
[fig5]: /paper-notes/stickfree/fulltext/#figure-5
[t1]: /paper-notes/stickfree/fulltext/#table-1
[t2]: /paper-notes/stickfree/fulltext/#table-2
[t3]: /paper-notes/stickfree/fulltext/#table-3
[t4]: /paper-notes/stickfree/fulltext/#table-4
