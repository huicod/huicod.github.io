---
title: "[CVPR2026] InterPhys：给定物体轨迹，怎样把手上的力和脚下的支撑算进人体动作？"
description: "从客厅里伸手提包的例子，拆解 InterPhys 怎样从物体轨迹反推接触力、用两阶段扩散生成人体动作，并用 OMOMO、TRUMANS 的接触、穿透和脚滑结果检验物理建模的作用。"
pubDate: "2026-12-04T16:29:00+08:00"
badge: "Paper"
tags: ["InterPhys", "CVPR 2026", "人景交互", "人与物体交互", "物体轨迹控制", "接触力", "逆动力学", "运动扩散", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML 全文][html] · [CVPR 正式 PDF][pdf] · [补充材料 PDF][supp] · [会议海报与报告视频][poster]

<details class="paper-meta"><summary>论文信息 · CVPR 2026</summary>

*InterPhys: Physics-aware Human Motion Synthesis in a Dynamic Scene*。作者为澳大利亚国立大学的 Chaoyue Xing、Wei Mao 和 Miaomiao Liu。发表于 CVPR 2026，页码 30729–30739。下文实验数据按会议终稿表 1–3 核对；接触点怎样选、训练用的力从哪里来，可对照补充材料第 4–5 节。[CVPR 出版记录][cvf] · [arXiv 版本记录][abs] · [补充材料][supp]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**把人从一段提包动画里擦掉，只留下房间和包的运动。InterPhys 要补出一个人，让他的手能跟住包、身体能承受包施加的反作用力、脚下也有支撑。** 它先生成双手轨迹、关节力矩和接触参数，再用第二个扩散模型生成全身动作。两步共用同一段已知的物体运动。[原文图 1][fig1] · [方法图 3][fig3]

<figure class="reading-figure"><a href="https://arxiv.org/html/2605.01036v1#S0.F1" style="display:flex;flex-wrap:wrap;gap:.5rem"><img loading="lazy" src="https://arxiv.org/html/2605.01036v1/sec/imgs/render_object.png" style="flex:1 1 16rem;width:48%;min-width:0;max-width:100%;height:auto;object-fit:contain" alt="作者图 1 左图：白色房间中的粉色物体，人物被隐藏" /><img loading="lazy" src="https://arxiv.org/html/2605.01036v1/sec/imgs/render_human_object.png" style="flex:1 1 16rem;width:48%;min-width:0;max-width:100%;height:auto;object-fit:contain" alt="作者图 1 右图：同一房间加入蓝色人体，展示弯腰接触提包和坐在沙发上的姿势" /></a><figcaption>作者图 1。先在左图找到沙发前的粉色包，再对照右图中弯腰人物的手、包的位置和两只脚。这样的并排展示正好区分了用户给定什么、模型需要补出什么。多个人形用于展示不同姿态，本文的生成任务是单人交互。<a href="https://arxiv.org/html/2605.01036v1#S0.F1">打开原图与图注</a></figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　OMOMO 已经能根据一件物体的运动生成搬动物体的人。把双手位置作为全身动作的中间条件，能让生成器较容易地找准抓握位置。[OMOMO 作者项目][omomo]

**现有痛点**　手离包足够近，可以在接触指标上得分；但抬包时脚悬空，或坐下后臀部穿过椅面，整段动作仍然缺乏可信的支撑。手与物体的几何距离只回答了其中一个问题。[OMOMO 定性对照][fig4] · [TRUMANS 定性对照][fig5]

**核心矛盾**　动画给出的是位置和姿态；要解释“包为什么会加速、身体为什么没有倒下”，还需要知道力的大小、方向和作用点。动捕序列一般不带这些接触力的逐帧测量，同一段轨迹也可能对应多种用力方式。[正文 §3.1][dynamics] · [补充材料 §4][supp]

**本文目标**　给定静态房间和一件刚性物体随时间的移动与转动，生成单人全身动作，让人体同时与物体、背景场景形成合理的接触。物体轨迹在生成前已经确定。[原文任务定义][task]

**切入角度**　已知物体运动提供了额外线索。给定质量、惯量、运动轨迹和候选接触点，先估计什么样的手部作用力可以解释物体的加速与转动，再把反方向的力放回人体方程中。[正文公式 2–3][dynamics]

**核心 idea**　让生成器显式预测一组能计算接触力的参数。生成全身姿态时，既衡量它与动捕有多接近，也衡量该姿态的加速度能否由预测的关节力矩、手上的反作用力和场景支撑共同解释。[正文 §3.3][pipeline]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

沿两条路径读图。**训练前**，作者从成对的人体与物体动捕中反推物理参数，给第一阶段提供学习目标。**生成时**，场景和物体轨迹分别编码成条件。第一个扩散 Transformer 从噪声生成双手和用力信息；第二个扩散 Transformer 同时读取这些信息及原始条件，从另一份姿态噪声生成整段人体运动。[作者架构图 3][fig3] · [补充材料 §4][supp]

<figure class="reading-figure"><a href="/paper-notes/interphys/architecture.svg"><img loading="lazy" src="/paper-notes/interphys/architecture.svg" alt="InterPhys 中文架构。根据动捕逆推接触监督；从静态场景和物体轨迹先生成双手与物理参数，再生成全身动作，并以人体动力学残差指导训练。" /></a><figcaption>点击放大。读图时区分两组“两阶段”：离线优化先解物体、再解人体；运行生成器时，先采样双手和物理量，再采样全身。<a href="https://arxiv.org/html/2605.01036v1#S3.F3">对照作者图 3</a></figcaption></figure>

### 关键设计

1. **人和物体共用同一组手部接触力。** 人体方程中，关节力矩、场景对身体的力和物体对手的力共同解释人体运动。物体方程中，同一组手部力反号出现，并按手的位置换算成物体质心处的力和力矩。想象包被向上提起，手必须向包施力，包同时向手施加等大反向的力；如果提的是偏离质心的把手，还要解释包为什么会转。这一步将物体的已知运动与人体用力关联起来。[公式 2–3][dynamics]

2. **每个接触点都使用所在表面的法线。** 对一个候选皮肤点，找物体或场景上最近的表面点，以该处法线为基准，把相对位移、速度分成垂直和平行于表面的两部分。法向力采用带阻尼的弹簧；低速时用静摩擦项，滑动摩擦项沿相对滑动的反方向，大小与法向力成正比。双重平滑门控使相距太远或已经深度穿入的点贡献很小。因此手贴侧壁、脚踩地面、臀部落到椅面可以使用同一套计算，各处的受力方向随表面改变。[作者图 2 与公式 4–12][contact]

3. **用逆动力学生成训练标签。** 补充材料把人体分段、计算质量与惯量，也用网格和均匀密度估算刚体属性。每一帧先解一个有界优化问题，让手部参数 B 对应的力尽量解释物体运动；固定这组力，再解身体–场景参数 A 与广义力矩 τ，使人体方程的残差尽量小。作者使用 CVXPY 求解。身体沿用 PhysPT 的候选顶点，每只手选 5 个掌部或指端顶点。这样得到的是在这些假设下与运动相容的解，力传感器读数并未参与监督。[补充材料 §2、§4–5][supp]

4. **第一阶段同时生成“手到哪里”和“可能怎样用力”。** 场景占据体素压成一个场景 token；物体的平移与基点集几何表示（BPS）编码为逐帧 token。第一阶段联合去噪的目标有四项：每帧 6 个数的双手三维位置 H、75 维广义力矩、身体–场景参数 A 和手–物参数 B。A、B 的每个候选点、每一帧各有 4 个系数，分别控制法向刚度、阻尼、静摩擦项和动摩擦项。系数还要和接触几何、相对运动结合，才能算出三维力。[正文 §3.2–3.3][pipeline]

5. **第二阶段生成姿态，用受力残差约束训练。** 输出每帧 75 维，包括 23 个关节各 3 维旋转，加上根部旋转与平移各 3 维。对预测姿态序列求速度和加速度，再比较“实现这段运动所需的广义力”与“预测的内力矩和外力之和”。训练损失是姿态重建误差加上加权的动力学残差。推理时由第二阶段去噪得到姿态，论文没有在每帧输出后再做硬接触投影。[公式 1、15–17][pipeline] · [CVPR 正文第 6 页][loss-pdf]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### OMOMO 上，手更接近物体，脚滑分数却更高

OMOMO 约有 10 小时动捕，包含 15 件日常物体，背景是一块水平地面。这个设置可以同时看两件事：手有没有跟上物体，脚有没有踩住地面。表中 OMOMO 一列沿用该方法原论文的结果；作者将 InterDiff 和 CHOIS 改为只按物体运动生成人体，将 InterAct 适配到 SMPL-X。下表将原表 1 行列互换，便于逐项比较。[原表 1 与评估协议](https://arxiv.org/html/2605.01036v1#S3.T1)

| 指标 | OMOMO | InterDiff | CHOIS | InterAct | InterPhys |
| --- | ---: | ---: | ---: | ---: | ---: |
| 手部位置误差 HandJPE ↓（cm） | 24.01 | 31.76 | 28.50 | 24.62 | **20.09** |
| 关节位置误差 MPJPE ↓（cm） | 12.42 | 16.03 | 14.96 | 12.59 | **10.02** |
| 网格顶点误差 MPVPE ↓（cm） | 16.67 | 20.19 | 18.73 | 16.71 | **13.60** |
| 根平移误差 ↓ | 18.44 | 21.50 | 19.48 | 18.8 | **16.07** |
| 根朝向误差 ↓ | 0.50 | 0.61 | 0.56 | 0.47 | **0.40** |
| 人–物碰撞 ↓（原表 Coll. %） | 0.22 | 0.20 | 0.24 | 0.21 | **0.19** |
| 脚滑 FS ↓ | 0.38 | **0.35** | 0.39 | 0.39 | 0.41 |
| 接触精确率 ↑ | 0.82 | 0.69 | 0.72 | 0.82 | **0.87** |
| 接触召回率 ↑ | 0.70 | 0.58 | 0.63 | 0.71 | **0.76** |
| 接触 F1 ↑ | 0.72 | 0.63 | 0.67 | 0.73 | **0.80** |

最直接的改进发生在手和全身的位置上。与 OMOMO 相比，平均手部误差少了 **3.92 cm**，全身关节误差少了 **2.40 cm**。接触 F1 从最强对照 InterAct 的 **0.73** 升到 **0.80**。这里的“接触”以手到物体网格 **5 cm** 为阈值，对预测与动捕分别打标签；“碰撞”统计人体网格穿入物体超过 **4 cm** 的帧。根朝向误差比较旋转矩阵，不能把 0.40 读成角度。脚滑分数应另看：悬空的脚也可能取得很低的 FS，作者因此用图 4 辅助检查脚是否踏地。[指标定义](https://arxiv.org/html/2605.01036v1#S4.SS3) · [原图 4](https://arxiv.org/html/2605.01036v1#S4.F4)

### TRUMANS 上，检查人与背景家具是否穿插

TRUMANS 原始数据约 15 小时、约 160 万帧，含 20 类常见物体。作者筛选**每段恰有一个运动物体**的片段，再把 TRUMANS 基线改为接收相同的场景和物体运动编码。下表保留原表 2 的全部指标。Sc. Pen. 衡量人体与静态场景的穿透，沿用原表数值尺度。[原表 2](https://arxiv.org/html/2605.01036v1#S3.T2)

| 指标 | TRUMANS 基线 | InterPhys |
| --- | ---: | ---: |
| 手部位置误差 ↓（cm） | 47.85 | **38.00** |
| 关节位置误差 ↓（cm） | 36.20 | **31.28** |
| 网格顶点误差 ↓（cm） | 38.02 | **34.20** |
| 根平移误差 ↓ | 33.90 | **29.30** |
| 根朝向误差 ↓ | 0.45 | **0.41** |
| 人–物碰撞 ↓ | 0.25 | **0.23** |
| 脚滑 FS ↓ | **0.39** | 0.42 |
| 接触精确率 ↑ | 0.65 | **0.75** |
| 接触召回率 ↑ | 0.54 | **0.66** |
| 接触 F1 ↑ | 0.59 | **0.69** |
| 场景穿透 Sc. Pen. ↓ | 33.48 | **21.03** |

场景穿透从 **33.48 降至 21.03**，相对减少约 **37.2%**。这个指标汇总了人体与背景的穿透；坐下时身体陷进椅面，就是它要捕捉的一种错误。相反，手部误差仍有 **38.00 cm**，接触 F1 也只有 **0.69**。正文对 TRUMANS 的描述称所有指标都有改善，但表 2 的 FS 从 0.39 升到了 0.42，依照原表应把脚滑列为例外。[原表 2](https://arxiv.org/html/2605.01036v1#S3.T2) · [作者定性对照，图 5](https://arxiv.org/html/2605.01036v1#S4.F5)

### 消融：去掉物体动力学后，手还能贴住物体吗？

作者只在 OMOMO 上做这组消融。**w/o PL** 移除动力学一致性损失；**w/o OBJ** 移除物体动力学，物体运动仍作为任务条件；**w/ PT** 将接触力计算替换成 PhysPT 的接触模型。下表保留原表 3 的全部指标。[原表 3](https://arxiv.org/html/2605.01036v1#S4.T3)

| 指标 | w/o PL | w/o OBJ | w/ PT | 完整模型 |
| --- | ---: | ---: | ---: | ---: |
| 手部位置误差 ↓（cm） | 21.63 | 21.02 | 21.47 | **20.09** |
| 关节位置误差 ↓（cm） | 11.18 | 10.73 | 10.74 | **10.02** |
| 网格顶点误差 ↓（cm） | 14.05 | 13.89 | 13.96 | **13.60** |
| 根平移误差 ↓ | 18.33 | 16.52 | 16.83 | **16.07** |
| 根朝向误差 ↓ | 0.45 | 0.43 | 0.43 | **0.40** |
| 人–物碰撞 ↓ | 0.21 | 0.22 | 0.21 | **0.19** |
| 脚滑 FS ↓ | 0.43 | 0.43 | 0.44 | **0.41** |
| 接触精确率 ↑ | 0.81 | 0.80 | 0.85 | **0.87** |
| 接触召回率 ↑ | 0.67 | 0.69 | 0.70 | **0.76** |
| 接触 F1 ↑ | 0.73 | 0.74 | 0.76 | **0.80** |

去掉动力学损失，接触召回率从 **0.76 降至 0.67**，模型漏掉了更多动捕中出现的接触。去掉物体动力学，精确率从 **0.87 降至 0.80**。换回 PhysPT 接触模型后，F1 从 **0.80 降至 0.76**。三组结果支持这些设计对接触预测有贡献。表中没有实测力或关节力矩误差，不能据此量化力的大小和方向有多准。[消融与结果](https://arxiv.org/html/2605.01036v1#S4.SS7)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **有了已知的物体轨迹，训练就多了一份独立于人体姿态的证据。** 例如手在包旁边做出抬举姿势，如果按该接触位置和方向推算的力矩与包实际转动方向不符，物体方程会留下残差。表 3 去掉物体动力学后，手物接触 F1 从 0.80 降到 0.74，支持这条线索确实有助于生成。[公式 3][dynamics] · [消融表 3][tab3]
- **“接触更准”与“脚滑更少”可以朝不同方向变化。** TRUMANS 上接触 F1 提升、场景穿透下降，同时脚滑分数由 0.39 升至 0.42。作者指出，脚悬空也可能逃过贴地滑动的统计。看生成效果时，可以先在图 4 看脚是否着地，再用表中各项判断到底改善了哪里。[表 2][tab2] · [图 4][fig4]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **手物接触 F1 检验的是距离阈值。** 两只手是否接近物体，并不能确定抓握是否承重；表 1–3 也没有实测力误差。定性图 5 的红色箭头表示物体对人体的估计作用力，黄色表示静态场景对人体的估计作用力。它们帮助读者理解模型给出的解释；其绝对大小还取决于质量、几何和逆动力学假设。[指标定义][metrics] · [图 5][fig5] · [补充材料 §2–4][supp]
- **输入轨迹固定了物体会怎样动。** 如果换成同样外形却装满书的包，本文的实验没有检验“只改重量，人物就系统性地改变姿势和发力”。若要让虚拟人碰一下就把物体推向新位置，还需要能更新物体状态的交互机制。[任务定义与物体方程][task] · [两套实验协议][datasets]
- **当前范围是单人、一件运动刚体、静态背景。** 动态物体主要通过候选手点建模，身体其他候选点与场景接触；用肩膀顶移动的箱子、两人共同搬柜子、转动铰接工具都超出本文的验证范围。作者也将多运动物体、铰接工具和多人协作列为后续方向。[候选点选择][supp] · [论文结论][conclusion]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **OMOMO 适合对读“为什么先生成手”。** 两篇都从已知物体轨迹出发。OMOMO 先定位双手，引导全身跟上；InterPhys 保留这条路径，在同一阶段另外预测力矩与接触系数。读表 1 时可直接查看这项扩展对应的手误差、全身误差和接触变化。[OMOMO 作者项目][omomo] · [InterPhys 表 1][tab1]
- **PhysPT 适合对读“物理先验从哪里继承”。** PhysPT 从单目视频估计人体运动与动力学，InterPhys 借用了人体物理建模和连续接触的思路，再引入移动物体方程、局部法线和与法向力耦合的滑动摩擦。表 3 的替换实验直接比较了两套接触模型在同一生成任务中的效果。[PhysPT 原文][physpt] · [接触模型对照][contact] · [表 3][tab3]
- **两篇“动态场景”论文解决的是不同的动画问题。** 在 Dyn-HSI 里，桌子横移会改变走到沙发前的路线，模型需要重新选路；在 InterPhys 里，包怎样移动已经给定，问题是怎样补出能解释它的手和身体。研究避让与导航时看前者，研究承重接触与身体支撑时看后者。[站内 Dyn-HSI 解读](/blog/ieeevr2026-dyn-hsi/) · [InterPhys 图 1][fig1]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[CVPR 出版记录][cvf] · [正式论文 PDF][pdf] · [可翻译的 arXiv HTML][html] · [补充材料 PDF][supp] · [CVPR 官方海报与视频][poster]。正文图 2 解释力如何计算，图 3 解释如何生成动作，表 1–3 分别对应 OMOMO、TRUMANS 和消融。

**实现与数据**　作者报告用一张 RTX 4090、PyTorch、Adam 和 0.002 的初始学习率，未给出训练时长。截至 2026 年 12 月 4 日，在已核实的作者与会议入口中，未找到 InterPhys 的实现、模型权重或离线求出的接触系数。本篇按论文解读实验结果，未复跑训练。[实现细节](https://arxiv.org/html/2605.01036v1#S4.SS5) · [OMOMO 数据][omomo] · [TRUMANS 数据](https://jnnan.github.io/trumans/)

</div>

[cvf]: https://openaccess.thecvf.com/content/CVPR2026/html/Xing_InterPhys_Physics-aware_Human_Motion_Synthesis_in_a_Dynamic_Scene_CVPR_2026_paper.html
[pdf]: https://openaccess.thecvf.com/content/CVPR2026/papers/Xing_InterPhys_Physics-aware_Human_Motion_Synthesis_in_a_Dynamic_Scene_CVPR_2026_paper.pdf
[loss-pdf]: https://openaccess.thecvf.com/content/CVPR2026/papers/Xing_InterPhys_Physics-aware_Human_Motion_Synthesis_in_a_Dynamic_Scene_CVPR_2026_paper.pdf#page=6
[supp]: https://openaccess.thecvf.com/content/CVPR2026/supplemental/Xing_InterPhys_Physics-aware_Human_CVPR_2026_supplemental.pdf
[poster]: https://cvpr.thecvf.com/virtual/2026/poster/36660
[abs]: https://arxiv.org/abs/2605.01036
[html]: https://arxiv.org/html/2605.01036v1
[fig1]: https://arxiv.org/html/2605.01036v1#S0.F1
[task]: https://arxiv.org/html/2605.01036v1#S3
[dynamics]: https://arxiv.org/html/2605.01036v1#S3.SS1
[contact]: https://arxiv.org/html/2605.01036v1#S3.SS2
[pipeline]: https://arxiv.org/html/2605.01036v1#S3.SS3
[fig3]: https://arxiv.org/html/2605.01036v1#S3.F3
[fig4]: https://arxiv.org/html/2605.01036v1#S4.F4
[fig5]: https://arxiv.org/html/2605.01036v1#S4.F5
[tab1]: https://arxiv.org/html/2605.01036v1#S3.T1
[tab2]: https://arxiv.org/html/2605.01036v1#S3.T2
[tab3]: https://arxiv.org/html/2605.01036v1#S4.T3
[metrics]: https://arxiv.org/html/2605.01036v1#S4.SS3
[datasets]: https://arxiv.org/html/2605.01036v1#S4.SS1
[conclusion]: https://arxiv.org/html/2605.01036v1#S5
[omomo]: https://lijiaman.github.io/projects/omomo/
[physpt]: https://arxiv.org/abs/2404.04430
