---
title: "[CVPR2025] SemGeoMo：只看箱子怎样移动，能推回人怎样抬手和迈步吗？"
description: "以搬塑料箱为例，拆解 SemGeoMo 怎样从物体的时序点云生成搬运者的全身动作。对照双腕轨迹、物体表面接近度、两次语言标注和采样引导，并用实验区分接触改善与动作重建精度。"
pubDate: "2026-12-05T13:10:00+08:00"
badge: "Paper"
tags: ["SemGeoMo", "CVPR 2025", "人–物交互", "时序点云", "可供性", "接触引导", "运动扩散", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML 全文与附录][html] · [CVPR 正式论文][cvf] · [PDF][pdf] · [作者演示][project] · [作者代码][repo]

<details class="paper-meta"><summary>论文信息 · CVPR 2025</summary>

*SemGeoMo: Dynamic Contextual Human Motion Generation with Semantic and Geometric Guidance*。作者为 Peishan Cong、Ziyi Wang、Yuexin Ma 和 Xiangyu Yue，来自上海科技大学和香港中文大学。前两位为共同第一作者。论文发表于 CVPR 2025，第 17561–17570 页。下文的表号与会议正文及 arXiv 附录对应。[会议记录][cvf] · [版本与附录][html]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**把搬箱子的视频想象成只剩下一串移动的箱子点云。SemGeoMo 先推测两只手怎样靠近箱子，再生成能跟上这两只手的身体和脚步。** 中间有两次语言标注：先从物体的形状和轨迹猜人在做什么，再结合预测的手和物体的相对位置，描述搬运的不同阶段。在 FullBodyManipulation 上，给参考文字时接触 F1 为 **0.77**；让系统自行生成描述时为 **0.74**，全身平均关节误差为 **17.98 cm**。这里评估的是给定同一段物体运动，能生成多合理的人体响应。[任务与架构][fig] · [主实验表 1][t1]

<figure class="reading-figure"><a href="https://4dvlab.github.io/project_page/semgeomo/gif/ours/sub16_plasticbox_009.gif"><img loading="lazy" width="800" height="600" style="display:block;max-width:100%;height:auto;margin:auto" src="https://4dvlab.github.io/project_page/semgeomo/gif/ours/sub16_plasticbox_009.gif" alt="作者的塑料箱演示。蓝灰色人物俯身接近粉色箱子，转身搬动，最后在新的位置将它放下。" /></a><figcaption>作者的 6.4 秒塑料箱演示。约 1.6 秒看人怎样俯身，约 3.2 秒看人怎样随箱子转向，末段看双腿怎样配合放下。观看时可先遮住人，只看粉色箱子的运动，再想象还有哪种站位也能完成同一件事。<a href="https://4dvlab.github.io/project_page/semgeomo/">作者项目页可并排观看多个方法</a></figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　文字可以说明“搬箱子”，物体运动记录则精确到某一帧箱子处在何处、转向哪边。OMOMO 已经展示，可以从物体运动推生成人的手和身体。这给虚拟角色提供了一种实用的动画接口：已有一段道具动画，可以为它配上操作者。[相关工作][related] · [OMOMO 作者项目][omomo]

**现有痛点**　只看物体中心的一条弧线，很难判断人用哪只手、抓箱子的哪一边。同样，文字说“双手搬起箱子”，也没有告诉模型箱子移动后的下一帧，手该落在哪个空间位置。[引言][intro] · [手物关系定义][repr]

**核心矛盾**　给定物体的运动，合理的人体解可能有多个；但一旦选定某个解，手与箱子在接触阶段就必须持续协调。模型需要同时保留站姿、步法的多样性，以及手相对物体的局部精度。[与真实动作并排的图 7][fig7] · [采样引导][stage2]

**本文目标**　输入交互目标逐帧的三维点云，输出响应者逐帧的全身动作。主要定量任务是已知道具怎么动，合成人怎么配合；人的输入动作、未来的真实手轨迹都无须在常规测试时提供。作者另用移动的人体点云与尺寸变化的物体作扩展示例。[任务定义][intro] · [扩展实验][ext]

**切入角度**　手是连接两端的中间量。在人体一侧，它有清楚的三维位置；在物体一侧，能用“哪些表面点接近左腕、哪些接近右腕”描述同一关系。两者同时预测，后面的全身模型就有了可以落到具体帧和空间位置的条件。[表示][repr] · [阶段一][stage1]

**核心 idea**　先用粗文字约束手与表面的关系，再让预测出的关系反过来补充文字。全身生成时同时读取这两级文字和逐帧几何。于是，“先提起、再转动、最后放下”负责说明动作经过，手腕轨迹负责说明每一帧要跟到哪里。[标注器图 3][annotfig] · [总图 2][fig]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

<figure class="reading-figure"><a href="/paper-notes/semgeomo/architecture.svg"><img loading="lazy" src="/paper-notes/semgeomo/architecture.svg" alt="SemGeoMo 中文架构图。从物体时序点云、粗语言标注开始，双分支扩散生成双腕轨迹和表面接近图，经细粒度描述与时序几何融合，控制冻结的动作扩散模型，再用手和脚的约束引导采样。" /></a><figcaption>依据正文图 2、图 3、公式 1–7 和公开实现重绘，可点击放大。沿手腕这条线看：它先是第一阶段的预测目标，随后用于生成细文字、查询物体表面特征，最后又成为采样时的空间参照。<a href="https://arxiv.org/html/2503.01291v1#S2.F2">对照作者图 2</a></figcaption></figure>

图中以抬显示器为例，和上面搬箱子的演示有相同的输入输出。把一段搬箱子动作取成 **100 帧**，可以逐项检查维度。每帧先取 1,024 个箱子表面点。第一阶段生成 100 对三维手腕位置，以及每个时刻、每个表面点对两只手腕的接近程度。第二阶段输出 100 帧、每帧 263 维的人体动作特征，包含骨盆运动、局部关节的位置、旋转与速度，以及脚地接触标签。看输入与输出时应始终跟踪同一个区别：箱子的运动由外部给定，人体动作由模型生成。[表示与维度][repr] · [附录实现细节][impl] · [双腕采样代码][sample]

### 关键设计

1. **把“手在哪”和“箱子哪一面靠近手”分开表示。** 箱子的形状用基点集（BPS）编码：在半径一米的球内采样参考点，计算与物体点云的最近邻关系，补上原始点云中心，用 MLP 映射为每帧 256 维。训练时另从真实关节到表面点的距离计算接近度，距离越短，数值越高。以公开双腕配置为例，100 帧对应的接近图是 **100 × 1,024 × 2**。中文有时把 affordance 译为“可供性”，这里的具体含义就是这个连续距离场；高值只表明靠近，抓稳与否仍要另行判断。[公式 1][repr] · [数据实现][loader]

2. **让语言参与两次，两次能看到的证据不同。** 作者用动作与文本配对数据对预训练 LLaMA 做 LoRA 微调。第一次读取物体类别、包围盒尺寸、运动轨迹及预设动作词，生成一句粗描述。第一阶段预测双手后，用距离与方位推断哪只手靠近物体哪一边，再让标注器写出三个阶段。附录的白椅例子分别描述双手从下侧提椅、保持抓握转椅、调整双臂放下。关于手靠近哪侧有几何依据，关于膝盖怎么弯、腿怎么迈则属于语言模型的推断；这些句子也没有提供逐帧的阶段边界。[标注方法][annot] · [附录提示示例][prompt]

3. **第一阶段让双腕轨迹向物体表面查询。** 两个扩散分支从带噪的关节和接近图出发。接近图分支用粗文字的 CLIP 特征和扩散步作查询，用点云特征和带噪接近图作键、值。随后关节分支以自己的输出作查询，到已更新的接近图特征中取信息，修正双腕位置。训练目标是在每个扩散步恢复干净关节与接近图，用 L1 重建误差监督。这样箱子转动时，生成的手可以参考当时的表面。[阶段一与公式 2–3][stage1]

4. **第二阶段把接触条件接入已有的全身动作先验。** 粗描述经 CLIP、较长的分阶段描述经 LongCLIP，各得到 512 维特征。逐帧的点云特征和预测接近图先经三层 MLP 与时序 Transformer，手腕位置再作查询，从这段时序几何中取出相关信息。将融合结果与两种文本特征拼接，交给 Motion ControlNet。原始 MDM 与控制分支都以预训练 MDM 初始化；训练时固定原始 MDM，控制分支通过零初始化的线性连接把条件逐层注入。由此可区分全身动作先验的来源，以及本文学到的手物条件。[公式 4–5 与 ControlNet][stage2] · [训练配置][impl]

5. **在采样时给手和脚两条不同的约束。** 当目标关节与物体最近点的距离小于阈值，手部损失才把第二阶段的关节往第一阶段预测位置拉。足部损失让较低的一只脚接近地面，并在触地时惩罚足部速度和加速度；模型在各去噪步内用 L-BFGS 更新后验均值。两项都是有权重的软约束，双手是否施加了足以抬箱的力、人体能否承受力矩，并不在损失函数的测量范围内。[公式 6–7][stage2] · [约束消融][t6]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 评测设定：物体已经动起来，人体能否合理地跟上？

测试时给定物体逐帧运动后的三维点云，评估生成的人体与真实人体相差多远、手是否在应当接触时接触物体。FullBodyManipulation 约 10 小时、17 人、15 种物体，BEHAVE 涵盖 8 人、20 种物体，两者采用各自官方划分。IMHD² 包含 10 人、10 种物体，按人物划出 1,000 段训练与 800 段测试样本。HoDome 包含 10 人、23 种物体，作者在未见物体上直接采样，单列为泛化实验。五个基线中，OMOMO 原本就以物体运动驱动人物；作者另将 SceneDiff 改为接收时序点云，为 MDM 加入点云条件得到 MDM-PC，将 CHOIS 的二维路点输入改为三维状态，并把 AffordMotion 的场景可交互区域预测用于动态目标。下表是作者在这一设定下报告的结果。[论文 §4.1–4.3](https://arxiv.org/html/2503.01291v1#S4.SS1)

### 主实验：手的位置、接触时机与动作质量

原表 1，FullBodyManipulation。摘录六项指标。两列误差都是与真值的欧氏距离，单位为**厘米**；接触 F1 综合接触判定的精确率与召回率。FID 衡量生成与真实动作在特征空间的分布距离，R-score 衡量文本与动作的匹配准确率，FS 衡量脚滑。GT 文本取自数据集，生成文本来自作者的自动标注流程。[原表 1](https://arxiv.org/html/2503.01291v1#S3.T1)

| 方法与文本条件 | 手部误差 ↓ | 全身 MPJPE ↓ | 接触 F1 ↑ | FID ↓ | R-score ↑ | FS ↓ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SceneDiff，无文本 | 95.38 | 19.84 | 0.27 | 1.64 | 0.59 | 0.38 |
| OMOMO，无文本 | 33.18 | 18.06 | 0.75 | 1.98 | 0.38 | 0.50 |
| MDM-PC，GT 文本 | 51.35 | 18.25 | 0.49 | 0.65 | 0.57 | 0.51 |
| CHOIS，GT 文本 | 31.68 | 17.12 | 0.59 | 2.27 | 0.49 | 0.47 |
| AffordMotion，GT 文本 | 98.66 | 25.34 | 0.16 | 4.71 | 0.45 | 0.43 |
| SemGeoMo，GT 文本 | 27.84 | 16.62 | 0.77 | 1.17 | 0.66 | 0.57 |
| SemGeoMo，生成文本 | 30.35 | 17.98 | 0.74 | 1.05 | 0.64 | 0.47 |

给两种方法同样的 GT 文本，SemGeoMo 相比 CHOIS 将手部误差降低了 **3.84 cm**，接触 F1 从 **0.59** 提高到 **0.77**。换成自动生成的文本后，SemGeoMo 的手部误差回升到 30.35 cm，接触 F1 为 0.74，略低于 OMOMO 的 0.75。MDM-PC 获得最低 FID（0.65），它的接触 F1 只有 0.49。若关心角色能否握住正在移动的物体，单看动作分布的 FID 容易选错模型。[原表 1](https://arxiv.org/html/2503.01291v1#S3.T1)

原表 2–4 节选。各数据集保留同任务基线 OMOMO、三维条件版 CHOIS 与采用生成文本的 SemGeoMo，误差单位均为 cm。[BEHAVE](https://arxiv.org/html/2503.01291v1#S4.T2) · [IMHD²](https://arxiv.org/html/2503.01291v1#S4.T3) · [HoDome](https://arxiv.org/html/2503.01291v1#S4.T4)

| 数据集 | 方法 | 手部误差 ↓ | 全身 MPJPE ↓ | 接触 F1 ↑ | FID ↓ | FS ↓ |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| BEHAVE | OMOMO | 45.35 | 21.56 | 0.62 | 1.94 | 0.42 |
| BEHAVE | CHOIS | 36.75 | 18.17 | 0.51 | 2.26 | 0.46 |
| BEHAVE | SemGeoMo | 27.91 | 16.22 | 0.74 | 1.47 | 0.52 |
| IMHD² | OMOMO | 39.40 | 23.36 | 0.42 | 2.09 | 0.55 |
| IMHD² | CHOIS | 44.92 | 25.09 | 0.32 | 2.67 | 0.53 |
| IMHD² | SemGeoMo | 35.43 | 20.85 | 0.52 | 1.64 | 0.49 |
| HoDome 未见物体 | OMOMO | 86.12 | 27.07 | 0.25 | 5.47 | 0.31 |
| HoDome 未见物体 | CHOIS | 76.74 | 24.17 | 0.18 | 6.12 | 0.28 |
| HoDome 未见物体 | SemGeoMo | 44.22 | 24.28 | 0.54 | 4.29 | 0.35 |

未见物体上，SemGeoMo 相比 CHOIS 将手部误差降低 **32.52 cm**，但全身误差仍稍高（24.28 对 24.17 cm），脚滑也更多。这组结果支持它在未见物体上改善手的位置和接触时机。全身姿态和脚下稳定性仍需分别检查。[原表 4](https://arxiv.org/html/2503.01291v1#S4.T4)

### 消融：哪些条件真正改变了输出？

原表 5，保留全套变体与六项指标。此处 `Full` 是本组消融的完整配置；`Full-GT` 把真实手部关节位置给第二阶段，属于额外已知答案的参照。主表 1 的「GT 文本」仅指给了原始描述，两者评价的是不同问题。[原表 5](https://arxiv.org/html/2503.01291v1#S4.T5)

| 变体 | 手部误差 ↓ | 全身 MPJPE ↓ | 接触 F1 ↑ | FID ↓ | R-score ↑ | FS ↓ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 去掉物体表面接近图 | 29.89 | 18.85 | 0.73 | 2.21 | 0.62 | 0.58 |
| 去掉手关节条件 | 31.23 | 20.60 | 0.72 | 3.52 | 0.51 | 0.74 |
| 去掉交叉注意力 | 29.18 | 19.47 | 0.70 | 9.27 | 0.44 | 0.70 |
| 去掉文本 | 30.36 | 24.44 | 0.64 | 1.78 | 0.41 | 0.61 |
| 去掉细粒度文本 | 27.84 | 16.62 | 0.77 | 1.17 | 0.66 | 0.57 |
| Full | 27.97 | 17.01 | 0.77 | 1.03 | 0.68 | 0.46 |
| Full-GT，提供真实手位置 | 6.44 | 13.61 | 0.84 | 0.97 | 0.70 | 0.58 |

- **语义条件。** 去掉全部文本，R-score 从 0.68 降到 0.41，接触 F1 从 0.77 降到 0.64。只去掉分阶段的细描述，F1 保持 0.77，手部误差由 27.97 微降到 27.84 cm，但脚滑从 0.46 升到 0.57。细粒度文本在本表里主要改善了匹配、分布距离和脚滑。[原表 5](https://arxiv.org/html/2503.01291v1#S4.T5)
- **几何条件。** 去掉手关节条件比去掉物体表面接近图带来更高的全身误差（20.60 对 18.85 cm）；再看用于融合手和物体特征的交叉注意力，移除它使 FID 从 1.03 升至 9.27。提供真实手位置时，手部误差从 27.97 降至 6.44 cm，说明第一阶段的手位置仍有相当的改进空间。

原表 6 单独开关**采样阶段**的手部关节引导与足部稳定引导。只开足部项时脚滑最低，但手部误差达到 85.28 cm。两项一起用，相比只开关节项，手部误差同为 27.84 cm，接触 F1 从 0.75 升到 0.77，脚滑从 0.61 降到 0.57。[原表 6](https://arxiv.org/html/2503.01291v1#S4.T6)

| 采样引导 | 手部误差 ↓ | 全身 MPJPE ↓ | 接触 F1 ↑ | FID ↓ | FS ↓ |
| --- | ---: | ---: | ---: | ---: | ---: |
| 仅关节 | 27.84 | 16.97 | 0.75 | 1.15 | 0.61 |
| 仅足部 | 85.28 | 29.75 | 0.22 | 0.93 | 0.31 |
| 关节与足部 | 27.84 | 16.62 | 0.77 | 1.17 | 0.57 |

补充实验提供了两个独立观察。10 位参与者对每个方法生成的 30 段动作进行 1–5 分评分，SemGeoMo 的接触稳定性与身体运动合理性分别为 **4.61、4.28**，OMOMO 为 **4.11、3.63**。第一阶段单独评估时，在 FullBodyManipulation、BEHAVE、IMHD² 上的手位置误差分别为 **28.40、28.00、35.38 cm**。主文还展示了人与人交互及物体尺度变化，两类扩展给出可视化示例；主表的接触和关节误差来自人–物数据集。[用户评分](https://arxiv.org/html/2503.01291v1#S7.T8) · [第一阶段结果](https://arxiv.org/html/2503.01291v1#S7.T10) · [扩展示例](https://arxiv.org/html/2503.01291v1#S4.F6)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **读懂表 1，先问是哪一种“对”。** 自动文本下，SemGeoMo 的手误差比 OMOMO 小（30.35 对 33.18 cm），接触 F1 却略低（0.74 对 0.75）。一只手可以比以前更接近演员的参考手位，依然在伸手或松手的某些帧跨错接触阈值。关节误差与接触识别分别衡量了交互质量的两个方面。[表 1][t1] · [指标定义][metrics]
- **接近图提供了手腕坐标缺少的信息。** 一个腕点只说明手在世界中的位置。配上一张不断更新的表面接近图，模型还能知道箱子转动过程中，哪个区域继续贴近左腕或右腕。若研究目标是“动作先规划，再生成”，这一中间量特别值得借鉴：它既能画出来，也能用真实手位替换，从而量化规划误差如何传到全身。[表示][repr] · [真实手位对照][t5]
- **同一条箱子轨迹可以对应不同步法。** 附录图 7 把生成者与动捕演员放在一起，两者可以在站位不同的情况下配合同一件物体。若系统的用途是给已有道具动画配人，接触质量和独立观察者对协调性的评价，能补足“离那一次动捕多远”遗漏的部分。[附录图 7][fig7] · [用户研究][userstudy]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **物体轨迹要预先给出。** 角色即使预测出一次偏离箱子的抓握，输入箱子仍会沿记录轨迹移动。若要研究“人没抓稳，箱子是否掉落”或角色临时绕开新出现的障碍，还需额外建模物体反馈、场景与在线观测。本文没有给出对应的闭环或实时延迟实验。[任务及采样][stage2] · [扩展设置][ext]
- **几何输入可以换对象，证据强度随任务而变。** 作者在四套人–物交互数据集上报告了数值，对人响应另一个人、物体尺寸随时间变化给出了可视化；尺寸变化由作者模拟。由这些演示还无法判断真实软物体、严重遮挡点云或双人持续协作下的精度。[数据与主实验][metrics] · [扩展图 6][ext] · [附录可视化][more]
- **论文流程与公开采样入口的差别会影响复现。** 论文画出了两次自动语言标注；公开的 OMOMO 完整采样脚本从文本文件读粗描述，并从数据样本读细描述。作者公开了训练与采样代码、文本和 MDM 初始化权重，测试还要求指定两个阶段各自的检查点。核查时未确认这两个最终检查点均可直接下载，本文未运行模型复算表中指标。[公开代码][repo] · [采样入口][sample] · [测试脚本][test]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **OMOMO → SemGeoMo：从物体运动推回操作者。** 两者有相近的输入输出，因此适合直接看手的位置误差和接触 F1。SemGeoMo 在双腕位置之外加上表面接近图和分阶段描述；如果只读“生成更真实”的主观结论，就会错过自动描述条件下 F1 与手误差的不同走势。[OMOMO 作者项目][omomo] · [SemGeoMo 表 1][t1]
- **与 Uni-Inter 对读：如何表示另一个交互实体。** SemGeoMo 保留每帧的目标表面点，对两只手分别建接近图；Uni-Inter 把人、物或场景编码进统一体素空间，预测人体各关节可能出现的位置。关注“手与哪块表面持续靠近”可先读前者，关注不同交互对象怎样共用一种条件表示可接着读后者。[本站 Uni-Inter 解读](/blog/siggraphasia2025-uni-inter/) · [SemGeoMo 表示][repr]
- **与 InterWeave 对读：谁决定箱子往哪走。** 如果已有物体动画，需要补上搬运者，SemGeoMo 直接对应这个需求。若只给房间、起点与目的地，途中人的路线与道具路径都需要规划，InterWeave 把人与物体的运动一起生成，再细化手指接触。两篇都画手物关系，但系统拿到的输入决定了可解决的问题。[本站 InterWeave 解读](/blog/arxiv2026-interweave/) · [SemGeoMo 总图][fig]

<span id="reading-8" class="reading-anchor"></span>

## 来源

- **出版与全文**　[CVPR 2025 正式记录][cvf] · [会议 PDF][pdf] · [可翻译的 arXiv HTML，含附录][html] · [会议补充材料][supp]。
- **图表与提示**　[架构图 2][fig] · [语言流程图 3][annotfig] · [主对比表 1][t1] · [核心消融表 5][t5] · [标注提示与白椅实例][prompt]。
- **演示与实现**　[作者项目页][project] · [两阶段代码][repo] · [作者公开的数据与权重目录][drive]。核对时项目页的 Paper 按钮指向另一篇论文；阅读 SemGeoMo 正文请用上面的会议版或 arXiv 2503.01291。实验数值来自论文，代码说明基于公开版本的静态核查。

</div>

[html]: https://arxiv.org/html/2503.01291v1
[cvf]: https://openaccess.thecvf.com/content/CVPR2025/html/Cong_SemGeoMo_Dynamic_Contextual_Human_Motion_Generation_with_Semantic_and_Geometric_CVPR_2025_paper.html
[pdf]: https://openaccess.thecvf.com/content/CVPR2025/papers/Cong_SemGeoMo_Dynamic_Contextual_Human_Motion_Generation_with_Semantic_and_Geometric_CVPR_2025_paper.pdf
[supp]: https://openaccess.thecvf.com/content/CVPR2025/supplemental/Cong_SemGeoMo_Dynamic_Contextual_CVPR_2025_supplemental.zip
[project]: https://4dvlab.github.io/project_page/semgeomo/
[repo]: https://github.com/4DVLab/SemGeoMo
[drive]: https://drive.google.com/drive/folders/1JiruSYZREsFrlSRF2ORSNXYI_5Akm9cv
[sample]: https://github.com/4DVLab/SemGeoMo/blob/9d2f2024bee7dee7c6119dfe9b9a5fc3b053e732/sample_pipeline.py#L711-L836
[loader]: https://github.com/4DVLab/SemGeoMo/blob/9d2f2024bee7dee7c6119dfe9b9a5fc3b053e732/manip/data/hand_contact_data.py#L1091
[test]: https://github.com/4DVLab/SemGeoMo/blob/9d2f2024bee7dee7c6119dfe9b9a5fc3b053e732/scripts/test_pipeline.sh
[omomo]: https://lijiaman.github.io/projects/omomo/
[intro]: https://arxiv.org/html/2503.01291v1#S1
[related]: https://arxiv.org/html/2503.01291v1#S2
[repr]: https://arxiv.org/html/2503.01291v1#S3.SS1
[annot]: https://arxiv.org/html/2503.01291v1#S3.SS2
[annotfig]: https://arxiv.org/html/2503.01291v1#S3.F3
[fig]: https://arxiv.org/html/2503.01291v1#S2.F2
[stage1]: https://arxiv.org/html/2503.01291v1#S3.SS3
[stage2]: https://arxiv.org/html/2503.01291v1#S3.SS4
[impl]: https://arxiv.org/html/2503.01291v1#S6.SS1
[prompt]: https://arxiv.org/html/2503.01291v1#S7.T12
[t1]: https://arxiv.org/html/2503.01291v1#S3.T1
[t5]: https://arxiv.org/html/2503.01291v1#S4.T5
[t6]: https://arxiv.org/html/2503.01291v1#S4.T6
[metrics]: https://arxiv.org/html/2503.01291v1#S4.SS2
[ext]: https://arxiv.org/html/2503.01291v1#S4.SS5
[fig7]: https://arxiv.org/html/2503.01291v1#S7.F7
[userstudy]: https://arxiv.org/html/2503.01291v1#S7.SS1
[more]: https://arxiv.org/html/2503.01291v1#S7.SS4
