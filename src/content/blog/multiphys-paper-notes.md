---
title: "[CVPR2024] MultiPhys：从单目视频还原拥抱，怎样减少两个人体之间的穿透？"
description: "解读 MultiPhys: Multi-Person Physics-aware 3D Motion Estimation。从 SLAHMR 的三维初值出发，看单人控制器、共享 MuJoCo 仿真和同帧两次跟踪怎样修正双人动作，以及为什么穿透变少了，手的位置却可能更不准。"
pubDate: "2026-12-05T17:15:00+08:00"
badge: "Paper"
tags: ["MultiPhys", "CVPR 2024", "单目三维人体重建", "双人交互", "SLAHMR", "MuJoCo", "物理动作跟踪", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML][html] · [CVPR 正式版 PDF][pdf] · [补充材料 PDF][supp] · [作者演示][project] · [代码][repo]

<details class="paper-meta"><summary>论文信息 · CVPR 2024</summary>

*MultiPhys: Multi-Person Physics-aware 3D Motion Estimation*。作者为 Nicolas Ugrinovic、Boxiao Pan、Georgios Pavlakos、Despoina Paschalidou、Bokui Shen、Jordi Sanchez-Riera、Francesc Moreno-Noguer、Leonidas Guibas。研究任务是从单目 RGB 视频恢复多人在世界坐标系中的动作。以下对照会议终稿、补充材料及公开实现。[CVF 出版页][cvf] · [arXiv 记录][abs]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**两个人拥抱时，单个视角可以把一只穿进对方后背的手拍得像是贴在背上。** MultiPhys 先从整段视频估计两人的三维动作，再让两个有体积的虚拟人体在同一物理环境里跟踪这些动作。三个双人数据集上的人体间累计穿透都降至初始估计的约七分之一，关节位置和运动平滑度则要分别检验。[论文图 1][teaser] · [原表 1][table]

<figure class="reading-figure"><video controls playsinline preload="none" style="display:block;width:100%;height:auto" poster="https://nicolasugrinovic.github.io/multiphys/figures/teaser_cam_ready.png" aria-label="作者的穿透对照演示，上排为 SLAHMR，下排为 MultiPhys"><source src="https://nicolasugrinovic.github.io/multiphys/figures/inter-penet_mark.mp4" type="video/mp4" /><a href="https://nicolasugrinovic.github.io/multiphys/figures/inter-penet_mark.mp4">观看作者对照视频</a></video><figcaption>作者演示。上排是 SLAHMR，下排是 MultiPhys。先看输入相机视角，再看旋转后的视角：比较两个人交叠的部位到底是贴在体表，还是已经陷入身体。<a href="https://nicolasugrinovic.github.io/multiphys/">作者项目及更多动作</a></figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　从移动相机拍摄的视频恢复人体，需要同时估计镜头怎么走、人怎么动。SLAHMR 把整段视频放到同一世界坐标系，结合二维投影、姿态与动作先验、地面接触等信息，得到每个人的三维轨迹。这给了后续物理修正一组已经与视频大致吻合的参考。[SLAHMR 作者项目][slahmr] · [本文 §3.1][slahmr-section]

**现有痛点**　拥抱时，镜头可能很久都看不到一只手。把手放在背上或放进躯干里，都可能与可见的二维关节点吻合。单人的手臂形状看着合理，两个人放在一起才会暴露问题。同样，脚底略微沉入地板，在输入视角里也不容易察觉。[原图 1][teaser] · [原图 6][placement]

**核心矛盾**　视觉估计要忠实于视频，物理角色则要在重力和碰撞作用下把动作做出来。若参考已经互相穿插，控制器不可能同时精确命中两个身体的位置。若两帧之间动作幅度太大，物理角色还可能来不及跟上舞者。[方法 §3.4][loop] · [补充材料图 6–7][failure]

**本文目标**　对同一段视频里的每个人，输出逐帧的世界坐标三维姿态和根部轨迹，同时减少身体间穿透、脚底入地和滑步。评测要回答两个问题：人的空间关系是否更合理，以及修正后是否仍像视频里实际发生的动作。[问题定义 §3.2][problem] · [评测 §4][eval]

**切入角度**　让控制器追踪整段视频估出来的三维目标，一些暂时看不见的部位仍有可追踪的轨迹；再把所有人放入同一个仿真，碰到对方就会改变自身的状态。表示深度的视觉线索与检验碰撞的几何信息由此各有用处。[总览图 2][pipeline] · [修正模块图 3][correction]

**核心 idea**　每人使用同一套学自单人动捕的控制器来算自己的动作，两人一起在 MuJoCo 中前进一步。对同一视频帧，先固定目标、根据更新后的状态再追一次，只把最后的姿态写回该帧。这样既能处理相互碰撞，也给高速动作多一次纠偏机会。[方法 §3.4][loop]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

整条链路有两种时间尺度。SLAHMR 看完整段视频，给出相机和所有人的初始运动。随后，仿真按视频帧依次读取这些参考；在一帧内，控制器可以更新多次，视频时间暂时停在原处。最后把各帧的模拟姿态转回人体模型表示，得到可从新视角查看的三维动作。[原图 2–3][pipeline] · [原文式 3–4][loop]

<figure class="reading-figure"><a href="/paper-notes/multiphys/architecture.svg"><img loading="lazy" src="/paper-notes/multiphys/architecture.svg" alt="MultiPhys 架构。单目视频经 SLAHMR 形成多人三维参考。每人用共享控制器算动作，在同一 MuJoCo 世界中碰撞并更新状态。同一帧重复跟踪，仅保留最后姿态，再推进到下一视频帧。" /></a><figcaption>按原文图 2、图 3 和式 3–4 重绘，点击可放大。沿主线看一段视频怎样成为两条三维轨迹，再沿回路看第二次控制使用了什么新信息。<a href="https://arxiv.org/html/2404.11987v1#S3.F3">与作者原图对照</a></figcaption></figure>

### 关键设计

1. **先恢复人和相机在同一空间的位置。** SLAHMR 用整段视频的证据估计相机和人物运动。依论文式 1–2，SLAHMR 输出 SMPL-H 参数：根部朝向和根部平移各用 3 个数，身体姿态写作 22 × 3，每个人还有 16 个体形系数。体形参数在片段中固定，物理阶段沿用这个估计。于是同样一条手臂轨迹，对应多长的手臂、离对方躯干多远，进入仿真前就已有初值。[表示与式 1–2][problem] · [方法总览][overview]

2. **共享控制器，分别观察，同时执行。** 控制器 UHC（Universal Humanoid Controller）每次读取一个人的模拟姿态、速度、下一帧自身的三维目标和体形，给出该人的控制动作。对另一个人使用同样的参数再算一次。MuJoCo 同时执行所有人的控制，并处理人物之间以及人物与地面的接触。对方施加的影响会进入下一次读取的自身状态。[原图 3][correction] · [作者实现中的逐人控制与共同仿真][inner-code]

3. **loop-N 在同一视频目标上重新计算动作。** 假设下一帧参考是一名舞者已经抬起了手臂。第一次控制后，读回身体实际到达的姿态与速度。第二次控制的目标仍是那一帧的手臂，输入状态却已经改变，所以输出也可以改变。论文主实验取两次，只将第二次的姿态作为该视频帧的输出，随后读取下一帧参考。原视频有多少帧，输出仍按原帧数记录。[原文式 3–4][loop] · [公开演示参数][demo]

### 一个完整例子

以两人拥抱的片段为例。为了读清计算流程，下面用甲和乙指代两位演员。

1. **从画面得到两条参考。** 甲向乙靠近，手臂绕到乙身后。整段优化给出两人的根部轨迹和关节姿态；从输入相机看，甲的手已经到达乙背部，但从旁边看，参考的手可能落在乙的躯干内部。[作者穿透对照][teaser]
2. **两个人尝试执行同一视频帧。** 甲的控制器试图把手移向那个目标，乙的控制器维持乙的姿态。仿真计算两个人的运动和碰撞，得到甲的手与乙的身体实际到达的位置。第二轮仍追相同参考，但两位控制器都读到第一次更新后的状态。[作者图 3][correction]
3. **从两个角度验结果。** 换视角看两人还穿不穿，再用三维标注看手到底准不准。补充材料给出一个反例：初值把两人前后深度估错，碰撞把右手推离对方躯干，右手也因此离真实位置更远。换一个初值错误，物理修正的结果就会不同。[补充图 6–7][failure]

### 训练与推理

**训练。** UHC 的模仿策略用 PPO 在 AMASS 单人动捕上学习跟踪，训练集剔除了人物与物体交互的序列。不同体形的控制能力沿用 EmbodiedPose 的设计。作者说明，组合 MultiPhys 及其实验基线时沿用已有部件，没有用 CHI3D、Hi4D 或 ExPI 的双人数据进一步训练。多人约束来自推理时共享的物理环境。[补充材料 §1–2][supp] · [正文 §3.4][loop]

**推理。** 从自己的 RGB 视频开始时，先跑 SLAHMR 得到初值；作者的演示脚本从已算好的三维初值直接进入跟踪，并显式设置两次迭代。虽然物理模块逐帧前进，上游视觉初始化使用整段视频，因此论文的流程依赖后续帧。下面的结果采用作者报告值，本次核查了代码和演示，未独立运行模型。[作者输入说明][inputs] · [演示脚本][demo]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验 · 减少穿透之后，两个人的位置还准吗？

三组实验都从**单目视频**估计双人动作。CHI3D 以推、握手、拥抱等日常交互为主。由于该数据集的测试标注未公开，作者使用带真值的训练划分做评测，包含 3 对参与者、381 段视频序列，每段选一个相机视角。作者没有在这个划分上训练或微调模型。Hi4D 的 100 段序列覆盖更丰富的近身互动。ExPI 的 115 段双人舞包含腾空和托举，对快速姿态变化的要求最高。[补充材料 §2](https://nicolasugrinovic.github.io/multiphys/paper/CVPR_2024_Physics_Human_Pose-supplementary.pdf#page=1)

下表为论文表 1，六项指标均越低越好。SLAHMR 是 MultiPhys 实际接收的运动学初值。EmbPose-MP 是作者把 EmbodiedPose 扩展到多人的基线，它从 2D 关键点构造每人目标，并在共享仿真中跟踪。**W-MPJPE** 只在序列开头对齐一次坐标系，能反映后续世界位置的误差。**PA-MPJPE (joint)** 对全序列所有人做一次联合对齐，再计算关节误差，仍然保留两人的相对位置关系。[主文 §4.1 与表 1](https://arxiv.org/html/2404.11987v1#S4.T1)

| 数据集 | 方法 | 人体间穿透 Pen. | 地面穿透 | 滑脚 | 加速度误差 | W-MPJPE (mm) | PA-MPJPE (joint, mm) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| CHI3D | SLAHMR | 139.3 | 4.4 | **1.0** | **6.5** | 177.1 | 83.5 |
| CHI3D | EmbPose-MP | 40.2 | **2.6** | 2.8 | 7.7 | 214.7 | 96.5 |
| CHI3D | MultiPhys | **18.7** | 3.2 | 2.7 | 7.4 | **174.7** | **80.4** |
| Hi4D | SLAHMR | 367.3 | 12.2 | 4.9 | **6.9** | 121.6 | **69.1** |
| Hi4D | EmbPose-MP | **39.8** | 3.8 | **1.3** | 12.7 | 148.8 | 92.9 |
| Hi4D | MultiPhys | 51.1 | **2.4** | 3.5 | 9.6 | **118.1** | 71.2 |
| ExPI | SLAHMR | 567.3 | 18.6 | 5.4 | **8.2** | 263.3 | **159.1** |
| ExPI | EmbPose-MP | 92.1 | 0.9 | **1.9** | 27.7 | 386.4 | 207.6 |
| ExPI | MultiPhys | **73.0** | **0.6** | 2.3 | 17.1 | **250.9** | 164.3 |

Pen. 把落入另一人体表面以内的顶点的距离累加，再按人和序列汇总。它的大小同时受穿进去的顶点数和穿入深度影响。原文 §4 与图 4 图注给出的 Pen. 单位相互矛盾，表中保留原始数值。地面穿透和滑脚在图注中以 mm 表示，加速度误差以 mm/s² 表示。[指标定义](https://arxiv.org/html/2404.11987v1#S4) · [原图 4 的单位说明](https://arxiv.org/html/2404.11987v1#S4.F4)

### 消融 · 给同一帧多少次控制机会？

作者将每个视频目标的重复跟踪次数从 1 调到 5。1 次对应直接推进到下一目标的基础版本。Hi4D 从 1 次增加到 2 次时，两种关节误差均下降，继续增加次数则姿态误差回升，滑脚总体加重。CHI3D 从 1 次到 2 次也有收益，再增加次数的变化较小。主表统一采用 2 次。[Hi4D 原图 4](https://arxiv.org/html/2404.11987v1#S4.F4) · [CHI3D 和 ExPI 的补充曲线](https://nicolasugrinovic.github.io/multiphys/paper/CVPR_2024_Physics_Human_Pose-supplementary.pdf#page=3)

| ExPI 每帧重复次数 | PA-MPJPE (joint, mm) ↓ |
| --- | ---: |
| 1 | 165.7 |
| 2（主表设置） | 164.3 |
| 4 | **163.5** |

以上选取补充材料明确给出数值的三个设置。ExPI 的快速舞步在 4 次时关节误差最低，达到 5 次又回升，而且增加次数会放大加速度误差。这个结果解释了为什么作者没有把所有片段都按最高循环数处理。[补充材料 §3–4](https://nicolasugrinovic.github.io/multiphys/paper/CVPR_2024_Physics_Human_Pose-supplementary.pdf#page=4)

### 关键发现

1. **与运动学初值比较。** 三个数据集的人体间穿透均降到 SLAHMR 的约 13%–14%。ExPI 的地面穿透从 18.6 降到 0.6，世界坐标关节误差从 263.3 降到 250.9 mm。不过，加速度误差在三个数据集上均高于 SLAHMR，CHI3D 的滑脚也由 1.0 增至 2.7。物理校正对相对位置、脚底稳定和时间平滑的影响需要分开看。[原表 1](https://arxiv.org/html/2404.11987v1#S4.T1)
2. **为什么最低的穿透分有时会误导？** Hi4D 上 EmbPose-MP 的 Pen. 为 39.8，优于 MultiPhys 的 51.1，但其联合姿态误差为 92.9 mm，明显高于 MultiPhys 的 71.2 mm。作者观察到，遮挡可能让基线把本应贴近的两人估得太远。两具身体相距越远，穿透越少，拥抱却可能消失。原表没有直接检验手掌是否在正确时刻碰到正确部位。[结果分析与可视化](https://arxiv.org/html/2404.11987v1#S4.SS1)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **同一个“三维参考”，因执行环境不同，可以产生不同结果。** 把两个人分别放在空场景里追踪，即使每个人都能站稳，两条轨迹合起来仍可能彼此穿透。把两个人放进同一世界后，第二次控制就已经在处理第一次碰撞带来的偏差。这样可以把单人动捕学到的控制能力用于多人重建。[原文 §3.4][loop]
- **逐帧的仿真结果也能解释某一帧为什么更准。** 补充材料图 8–9 把真值腿部骨架、初值和修正结果叠在一起。初值的脚下沉，仿真地面把腿脚限制到更接近标注的位置；这一帧的联合对齐关节误差从 97.08 降至 91.14 mm。与前面右手被推偏的反例对读，可以看到同一个机制何时帮忙、何时带来偏差。[作者的骨架叠图与单帧结果](https://nicolasugrinovic.github.io/multiphys/paper/CVPR_2024_Physics_Human_Pose-supplementary.pdf#page=5)

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **物理约束无法独自解开单目深度歧义。** 补充图 6–7 的手部偏移说明，同一条碰撞规则可以纠正穿透，也可能把上游的深度错误传到其他关节。二维关键点严重漏检时，作者也观察到三维精度随初值恶化。[补充材料图 6–7][failure] · [论文讨论][discussion]
- **接触的“有无”和“是否正确”需要不同证据。** 原表测互穿、入地、滑步以及关节误差，缺少手掌是否在正确时刻接触正确部位、接触力是否符合真人的直接评测。公开配置还启用了残余力辅助。若研究的是握手持续时间或双人托举受力，现有结果无法直接回答。[原表 1][table] · [公开控制配置][forces]
- **三人和四人有演示，定量对照集中在双人。** 论文展示多人例子；公开命令行的人数参数接受一人或两人。拥挤场景下更多人互相遮挡时，论文没有给出相同协议下的误差或耗时曲线。作者将显式的双人交互先验列为后续方向。[三人与四人示例][more] · [人数参数][args] · [论文讨论][discussion]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **SLAHMR（CVPR 2023）** 提供 MultiPhys 的三维起点，也是最直接的实验对照。想弄清镜头移动怎样与人的世界轨迹分开，读 SLAHMR；想看初值固定后，再做物理修正会改变哪些指标，读 MultiPhys 表 1 同一数据集的两行。[SLAHMR 作者项目][slahmr] · [MultiPhys 表 1][table]
- **EmbodiedPose（NeurIPS 2022）** 提供适应不同体形的控制器。它利用二维重投影梯度引导一个模拟角色。MultiPhys 沿用控制能力，把整段优化得到的三维姿态作为跟踪目标。论文另行构造的基线 EmbPose-MP，则把 EmbodiedPose 扩成多人分支，可用来检验遮挡下参考信号的影响。[EmbodiedPose 作者项目][embodied] · [基线构造][main]
- **Physics-Based Motion Tracking of Contact-Rich Interacting Characters（Eurographics 2026）** 同样把两个人放进共享仿真。该工作从已录好的双人参考出发，难点是持续接触时控制器容易跟丢；MultiPhys 从单目视频出发，还要面对参考姿态自身就放错了手和人的问题。前者用难例和渐进专家改善执行，后者用多次跟踪修正重建。[本站双人跟踪解读](/blog/eurographics2026-interaction-tracking/) · [MultiPhys 问题定义][problem]
- **启发。** 如果想把视频重建结果用作双人交互训练数据，可以先问两个能分开验证的问题：仿真有没有减少互穿，原视频里应该相碰的部位有没有保留下来？这两个答案一起，才有助于判断接触片段能否作为监督。这个判断来自本文的误差分析，论文未进行下游训练实验。[原表 1][table] · [补充材料的深度反例][failure]

<span id="reading-8" class="reading-anchor"></span>

## 来源

- **论文与出版**　[CVPR 2024 会议记录][cvf] · [会议终稿 PDF][pdf] · [arXiv HTML 全文][html] · [补充材料 PDF][supp]。
- **原图与结果**　[总体流程][pipeline] · [仿真模块][correction] · [主实验表 1][table] · [Hi4D 消融图 4][ablation-fig] · [作者视频][project]。
- **公开实现**　[作者仓库][repo] · [双人仿真内循环][inner-code] · [示例输入和跟踪参数][demo]。中文架构图为据论文与公开实现重绘的阅读示意。

</div>

[abs]: https://arxiv.org/abs/2404.11987
[html]: https://arxiv.org/html/2404.11987v1
[cvf]: https://openaccess.thecvf.com/content/CVPR2024/html/Ugrinovic_MultiPhys_Multi-Person_Physics-aware_3D_Motion_Estimation_CVPR_2024_paper.html
[pdf]: https://openaccess.thecvf.com/content/CVPR2024/papers/Ugrinovic_MultiPhys_Multi-Person_Physics-aware_3D_Motion_Estimation_CVPR_2024_paper.pdf
[supp]: https://nicolasugrinovic.github.io/multiphys/paper/CVPR_2024_Physics_Human_Pose-supplementary.pdf
[failure]: https://nicolasugrinovic.github.io/multiphys/paper/CVPR_2024_Physics_Human_Pose-supplementary.pdf#page=4
[project]: https://nicolasugrinovic.github.io/multiphys/
[repo]: https://github.com/nicolasugrinovic/multiphys
[inner-code]: https://github.com/nicolasugrinovic/multiphys/blob/33f4d870c5a776c2fcfd4aad86c2e4aaabf38ef5/multiphys/envs/humanoid_kin_res_multi.py#L1223-L1276
[demo]: https://github.com/nicolasugrinovic/multiphys/blob/33f4d870c5a776c2fcfd4aad86c2e4aaabf38ef5/run_demo.sh#L9-L22
[inputs]: https://github.com/nicolasugrinovic/multiphys/blob/33f4d870c5a776c2fcfd4aad86c2e4aaabf38ef5/README.md#L189-L214
[forces]: https://github.com/nicolasugrinovic/multiphys/blob/33f4d870c5a776c2fcfd4aad86c2e4aaabf38ef5/config/release/uhc_explicit.yml#L87-L96
[args]: https://github.com/nicolasugrinovic/multiphys/blob/33f4d870c5a776c2fcfd4aad86c2e4aaabf38ef5/run.py#L462-L478
[teaser]: https://arxiv.org/html/2404.11987v1#S0.F1
[slahmr-section]: https://arxiv.org/html/2404.11987v1#S3.SS1
[problem]: https://arxiv.org/html/2404.11987v1#S3.SS2
[overview]: https://arxiv.org/html/2404.11987v1#S3.SS3
[loop]: https://arxiv.org/html/2404.11987v1#S3.SS4
[pipeline]: https://arxiv.org/html/2404.11987v1#S3.F2
[correction]: https://arxiv.org/html/2404.11987v1#S3.F3
[eval]: https://arxiv.org/html/2404.11987v1#S4
[main]: https://arxiv.org/html/2404.11987v1#S4.SS1
[table]: https://arxiv.org/html/2404.11987v1#S4.T1
[ablation-fig]: https://arxiv.org/html/2404.11987v1#S4.F4
[placement]: https://arxiv.org/html/2404.11987v1#S4.F6
[more]: https://arxiv.org/html/2404.11987v1#S4.F7
[discussion]: https://arxiv.org/html/2404.11987v1#S5
[slahmr]: https://vye16.github.io/slahmr/
[embodied]: https://embodiedscene.github.io/embodiedpose/
