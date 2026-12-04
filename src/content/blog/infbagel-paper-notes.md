---
title: "[ICLR2026] InfBaGel：人搬着椅子绕过障碍时，怎样同时生成人和椅子的动作？"
description: "用搬椅子再坐下的实例，理解人体与物体如何共同生成，为什么要在去噪时反复读取场景，以及到达目标、避开穿透和实时生成之间的取舍。"
pubDate: "2026-12-04T15:25:00+08:00"
badge: "Paper"
tags: ["InfBaGel", "ICLR 2026", "人与物体交互", "人景交互", "场景条件动作生成", "一致性模型", "碰撞引导", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**原文与演示**　[可翻译的 arXiv HTML 全文和附录][html] · [原文 PDF][pdf] · [作者演示][project] · [代码与权重说明][repo]

<details class="paper-meta"><summary>论文信息与阅读范围 · ICLR 2026</summary>

*InfBaGel: Human-Object-Scene Interaction Generation with Dynamic Perception and Iterative Refinement*。作者为 Yude Zou、Junji Gong、Xing Gao、Zixuan Li、Tianxing Chen、Guanjie Zheng。论文发表于 ICLR 2026。本文依据会议论文、arXiv v1 全文与附录，并对照作者公开的测试脚本。下文数值来自论文，未在本地复跑模型。[会议正式记录][venue] · [arXiv 版本][abs] · [实现][repo]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**给定房间、椅子的形状、指令和目标位置，InfBaGel 同时生成人怎样走、怎样搬，以及椅子每一帧怎样移动和转动。** 它先试出一段粗动作，再沿着这段动作重新读取周围的障碍；如果人能通过、椅背却会撞上桌沿，下一轮就有机会把两者一起修正。[原文图 1][fig1] · [项目演示][project]

<figure class="reading-figure"><video controls playsinline preload="metadata" style="display:block;width:100%;height:auto" aria-label="作者演示搬椅子、放下、再坐上去"><source src="https://yudezou.github.io/InfBaGel-page/static/figures/demo/Fig2%28h%29-Ours.mp4" type="video/mp4" /></video><figcaption>作者图 2(h) 的视频，约 16 秒，使用混合训练版本。第一遍跟着椅子看它落在哪里，第二遍看人物怎么回到椅面坐下。<a href="https://yudezou.github.io/InfBaGel-page/static/figures/demo/Fig2%28h%29-Ours.mp4">打开原视频</a> · <a href="https://yudezou.github.io/InfBaGel-page/">与作者页面上的 LINGO 视频对照</a></figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　人–物交互生成（HOI）研究手、躯干和可移动物体怎样配合。人–景交互生成（HSI）研究人怎样在家具之间行走、坐下或起身。搬一把椅子再坐上去，把这两类任务连在了一起。[原文 §1–2][intro]

**现有痛点**　一条对空手行人足够宽的路线，对搬椅子的人可能太窄。即使骨盆和双脚始终避开墙面，椅背仍可能扫进家具。把物体简单地挂在手上，也很难表示椅子被放下后留在原地、人继续移动的情形。[原文图 2][fig2]

**核心矛盾**　为了生成下一段动作，需要知道人物和椅子届时周围有什么；要知道该去哪里读取这些空间信息，又需要先知道尚未生成的动作。只在开始时编码一次房间，无法告诉模型这一次转身会把椅背扫向哪里。[原文 §3.2][dynamic]

**本文目标**　以场景占用、操作物体的形状、文字和目标位置为条件，预测**同一段时间内的人体运动与物体刚性运动**。只有人与固定场景互动时，物体运动可以留空；需要搬动物体时，整条物体轨迹也是输出。[任务定义][repr]

**切入角度**　生成模型本来就要反复修改草稿。若每轮都能得到一段可用的动作，就可以把这一轮的预测用作下一轮读取空间的位置，不必等整段动作生成完再发现穿模。[原文 §3.2–3.3][model]

**核心 idea**　先用起点和目标附近的空间生成粗稿，再沿预测路线检查中间几个位置。模型用新读到的几何细化动作，采样时还会把挤进障碍的身体点和物体点向自由空间推回。训练时，带真实场景的人体动作与带合成障碍的人–物动作各补上另一种数据欠缺的信息。[原文方法总览][fig1]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

理解 InfBaGel，要把两种循环分开。**窗口之间**沿时间向前：前一小段的末两帧成为下一小段的开头。**窗口之内**反复修改同一批未来帧：先预测人和物的运动，再根据这个预测更新局部场景，继续调整。作者公开采样配置每窗 16 帧，窗口重叠 2 帧；论文默认窗口内做 1 次粗预测和 15 次细化。[原文图 1][fig1] · [附录 A.6–A.7][arch] · [采样配置][config]

<figure class="reading-figure"><a href="/paper-notes/infbagel/architecture.svg"><img loading="lazy" src="/paper-notes/infbagel/architecture.svg" alt="InfBaGel 架构：场景、文字、目标和物体形状进入分窗生成器。块内先生成粗动作，沿预测轨迹读取局部体素并做碰撞引导；输出人和物的动作，再送末两帧进入下一窗。下方另列训练数据与蒸馏。" /></a><figcaption>本站依据原文图 1、附录与采样代码重绘，可点开放大。绿色回箭表示在同一窗口内重估动作，虚线表示训练得到的生成器。跨窗时传给下一段的是已经生成的末两帧。</figcaption></figure>

### 关键设计

1. **把“搬什么”“搬到哪”和“怎么搬”分别输入。** 物体形状用 BPS 表示，即从 1,024 个基准点分别指向物体表面的三维向量。文字由 CLIP 编成 768 维，再投影到 512 维。人物目标编码其骨盆在地面上的两个坐标，物体目标保留三维质心坐标，因此能指定抬高或放低物体。输出的人体由根平移和 22 个关节的 6D 旋转描述，可用 SMPL-X 重建；物体由质心平移和相对初始几何的旋转描述。测试脚本另外保留关节位置及接触通道。[原文 §3.1][repr] · [附录 A.6][arch] · [输出还原代码][output]

2. **在预测将要经过的地方看环境。** 每窗取五个局部立方体。起点和目标各一个，另三个以窗口中不同时刻的预测骨盆为中心。每个立方体边长 1.2 米，分成 32³ 格，每格边长 3.75 厘米。格子区分可通行空间、障碍和正在操作的物体。第一次遮住三个动态区域，用静态条件出草稿；之后用上轮预测的人体位置和物体位姿重建动态占用。每个区域分别经 ViT 得到一个 512 维向量，再加入区域中心的位置编码。这样，同一张椅子从人的左边转到右边，即使房间没变，模型读到的条件也会变。[原文 §3.2][dynamic] · [附录 A.6][arch]

3. **让每轮都交出能检查的动作。** 先训练场景条件扩散模型，再把它蒸馏为一致性模型。学生学会把不同噪声强度下的状态直接映射回干净动作；其主干是 8 层、16 头的 Transformer，把每帧的动作表示与场景、文字、目标、物体形状一起处理。早期草稿已有可读的骨盆和椅子位姿，下一轮就能据此重新裁剪场景。窗口之间保留两帧无噪历史，避免每段重新起步。[原文 §3.3、式 1–5][model] · [附录 A.6][arch]

4. **分别处理“手要碰到椅子”和“椅子不要穿进桌子”。** 完整版保留接触引导，并另加作者提出的碰撞引导（bump-aware guidance）。若当前预测中的人体关节或物体采样点落进已占用的场景格，模型查询该处到最近自由格的距离，沿能减轻穿透的方向修改动作。场景距离图可以预计算。手–物接触与人/物–场景避障承担不同任务，原表 3 对它们做了逐项对照。[原文 §3.4、式 6–7][bump] · [引导代码][guide] · [消融原表][tab34]

### 一个完整例子：搬走椅子，放下，再坐上去

从演示中取“手上还有椅子”的一段。指令说明动作意图，椅子的形状和初始状态告诉模型搬的是多大的物体，目标给出人和椅子要去哪里。第一轮出一段粗稿；第二轮可用粗稿中的骨盆位置找到沿路局部体素，再用椅子的预测姿态检查其外缘。假设这时椅背切进桌边，即使骨盆一路通畅，物体的碰撞项也会给出修正信号。这里的“桌边”是对算法的教学示例。到了放椅子的动作，物体可以停住、人物继续转身；作者把完整结果和基线并列展示。[图 2 最下一行][fig2] · [作者视频][movie]

**长距离行走由谁选路？** 在公开 HOSI 测试脚本的行走分支，程序先用 A* 在水平占用图上寻找起点到终点的路径，再沿路径选取约 0.8 米前方的位置作为当前骨盆的局部目标。生成器在这个目标下决定步态、躯干和手臂姿态，并预测椅子的平移和旋转。读绕障视频时可以分别看两件事：从哪边绕过去，以及经过桌角时身体和椅子怎样配合。代码给前者提供了规划信息。[路径规划][astar] · [调用规划器][route] · [选择局部目标][subgoal]

### 训练用了哪些数据？

**合成 OMOMO 场景。** OMOMO 的动捕记录了真实的人–物动作，但缺少所在房间。作者先求出整段动作中人和物扫过的空间，用包围盒把它包起来，再将外围标为不可通行，构造有几何约束的训练样本。这种做法保留了动捕中的抓握、提举与拖动；合成墙壁不用于还原采集现场。[原文 §3.5][hybrid] · [附录 A.5][bench]

**混入真实人景交互。** LINGO 提供真实感较高的场景几何以及行走、坐下等动作，在本文的训练接口中用作只含人体运动的人景数据。训练时以 10% 的概率遮住动态场景条件，使同一模型能执行粗预测和细化；蒸馏时除一致性目标，还用运动学重建的手脚位置和物体顶点提供监督。附录报告 4 张 NVIDIA A100、批量 2,048、约 500 个 epoch，没有给出总训练时长。公开检查点标为仅用 OMOMO 训练，项目页的搬椅子后坐下演示标为混合训练。[附录 A.7][impl] · [仓库下载说明][repo] · [演示版本][project]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验：人和物体能否一起到达终点？

作者用 OMOMO 测试集的人物与物体初始状态、动作文字，搭配 TRUMANS 的 67 个未见室内场景、7 类大型物体，构造了 469 个任务。每个任务的起点和终点都无碰撞，中间有路可走，有时需要绕行。**成功率的判定只看终点**：人和物体到各自目标的距离都小于 10 厘米才算成功。为使条件相近，作者给 TRUMANS 和 LINGO 补了物体几何、目标与物体运动输出，TRUMANS 还适配了文字条件。[评测设置](https://arxiv.org/html/2604.04843v1#S4.SS1) · [测试集构造](https://arxiv.org/html/2604.04843v1#A1.SS5)

**在家具间搬运物体。** 下表节选原表 1。最后两列分别统计人体穿入场景的帧比例和物体穿入场景的帧比例。接触占比沿用原文的人–物接触指标。合成训练数据把真实 OMOMO 动作放进合成场景，混合训练另外加入 LINGO 的真实人–场景数据。[原表 1](https://arxiv.org/html/2604.04843v1#S4.T2) · [数据配比](https://arxiv.org/html/2604.04843v1#A1.T6)

| 训练数据与方法 | 终点成功率 ↑ | 脚滑 FS ↓ | 人–物接触占比 ↑ | 人体穿场景帧 ↓ | 物体穿场景帧 ↓ |
|---|---:|---:|---:|---:|---:|
| 合成 · TRUMANS | 1.92% | 0.71 | 46.19% | 93.81% | 34.41% |
| 合成 · LINGO | 53.09% | 0.57 | 53.83% | 96.15% | 22.93% |
| 合成 · InfBaGel | **83.16%** | **0.13** | **78.18%** | 28.19% | 22.72% |
| 混合 · LINGO | 39.45% | 0.57 | 53.43% | 91.96% | 20.56% |
| 混合 · InfBaGel | **81.45%** | **0.15** | **76.96%** | **26.74%** | 22.32% |

**把场景拿掉，只看人–物交互。** 附录在 OMOMO 上将场景置空，给 CHOIS、ROG 适配了人体路点和物体目标。下表节选原表 5；FID 衡量生成分布与真实动作的接近程度，接触 F1 衡量预测接触与标注的一致性。InfBaGel 从 1 步增至 16 步时，两项指标都有改善。1 步的 1,566.71 FPS 对应这个空场景设置。[附录 A.2 与原表 5](https://arxiv.org/html/2604.04843v1#A1.T5)

| OMOMO 空场景 | FID ↓ | 接触 F1 ↑ | FPS ↑ |
|---|---:|---:|---:|
| CHOIS | 1.01 | 0.66 | 28.01 |
| ROG | 5.46 | 0.70 | 9.07 |
| InfBaGel · 1 步 | 3.41 | 0.66 | 1,566.71 |
| InfBaGel · 8 步 | 1.78 | 0.70 | 60.94 |
| InfBaGel · 16 步 | **0.68** | **0.73** | 29.31 |

### 消融：更新场景、抓稳物体、减少穿透分别贡献多少？

下表节选原表 3。末两列是人–场景、物–场景的平均穿透指标：每帧先把穿入场景的全部网格顶点深度相加，再跨帧平均，单位为米。读作全体顶点的累计量，数值越低越好。[原表 3 与指标定义](https://arxiv.org/html/2604.04843v1#S4.T4) · [指标计算口径](https://arxiv.org/html/2604.04843v1#S4.SS1)

| 采样配置 | 终点成功率 ↑ | 人–物接触占比 ↑ | 人–场景平均穿透 ↓ | 物–场景平均穿透 ↓ |
|---|---:|---:|---:|---:|
| 静态感知，无引导 | 71.22% | 65.99% | 6.49 | 28.78 |
| 动态感知，无引导 | **86.35%** | 68.09% | 6.38 | 26.00 |
| 动态感知＋接触引导 | 85.50% | **79.34%** | 6.30 | 25.61 |
| 动态感知＋接触与防碰引导 | 83.16% | 78.18% | **3.39** | **16.62** |

- **何时重读场景。** 单独加入动态感知，成功率提升 15.13 个百分点。固定 16 步采样，把动态体素采样时刻从 1 个增到 3 个，成功率从 62.26% 升至 83.16%，脚滑从 0.15 降到 0.13。这里变化的是一个动作窗口内采样的时刻数，每张局部网格的空间分辨率保持相同。[原表 3、4](https://arxiv.org/html/2604.04843v1#S4.T4)
- **分别加入两种引导。** 接触引导最明显的收益是人–物接触占比从 68.09% 升至 79.34%。再加防碰引导，人、物的平均场景穿透分别从 6.30 降到 3.39、从 25.61 降到 16.62，终点成功率也从 85.50% 降到 83.16%。在这个设置中，调整姿势来避障有时会牺牲最后落点的精度。[原表 3](https://arxiv.org/html/2604.04843v1#S4.T4)
- **加入多少真实场景。** 合成 OMOMO 与 LINGO 的训练配比从 1∶0 调到 1∶0.5 后，物体的平均场景穿透从 16.62 降至 12.45，成功率为 81.45%。调到 1∶1 后，这两项为 16.00 与 69.72%。在这三个比例中，加入更多静态场景交互数据未能持续改善搬运表现。[附录原表 6](https://arxiv.org/html/2604.04843v1#A1.T6)

### 速度与关键发现

HOSI 测速的动作平均约 **193 帧**。AITS 是生成一条文字指令所对应整段动作的平均耗时，FPS 是每秒生成的动作帧数。下表摘自原表 2；其中扩散版本使用动态感知，按作者的对照设置关闭采样引导。[原表 2](https://arxiv.org/html/2604.04843v1#S4.T2) · [模型配置说明](https://arxiv.org/html/2604.04843v1#S4.T4)

| HOSI 测速设置 | 每句耗时（秒）↓ | FPS ↑ |
|---|---:|---:|
| TRUMANS | 5.84 | 31.57 |
| LINGO | 6.46 | 28.86 |
| InfBaGel 扩散版本，无引导 | 57.17 | 3.38 |
| InfBaGel 一致性模型，无引导 | **1.30** | **148.54** |
| InfBaGel 一致性模型，完整引导 | 6.75 | 28.75 |

1. **同一终点允许不同质量的路线。** 只用合成场景时，InfBaGel 比 LINGO 的成功率高 30.07 个百分点，但自身仍有 22.72% 的帧出现物体穿场景。要判定“椅子全程绕过桌子”，还要看沿途穿透，再对照动作视频。[原表 1](https://arxiv.org/html/2604.04843v1#S4.T2) · [原图 2](https://arxiv.org/html/2604.04843v1#S4.F2)
2. **“实时”是平均生成吞吐。** 同为动态感知且关闭引导，一致性模型比扩散模型快约 44 倍。完整设置以 28.75 FPS 生成带环境约束的人和物体运动。原文没有单列从指令到首帧显示的延迟，也没有为表 2 单列推理 GPU 型号；附录披露的 4 张 A100 对应训练。[原表 2](https://arxiv.org/html/2604.04843v1#S4.T2) · [训练与推理设置](https://arxiv.org/html/2604.04843v1#A1.SS7)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **一致性蒸馏改变了生成器何时能看见自己的错误。** 一步若能给出可读的人体和物体位置，就能立刻知道下一轮应该检查哪处空间。这是蒸馏与动态感知在此处配合的原因。只加速生成、仍让整段沿用第一帧的场景描述，会漏掉这一部分收益。[方法 §3.2–3.3][model] · [组件消融][tab34]
- **物体的外形决定一段步态能不能用。** 骨盆沿相同路线行走，手里提一只窄箱子和横搬一把宽椅子，扫过的空间不同。可迁移的思路是把正在操作的物体作为随时间变化的一类占用，在预测中途就检查它；只量人体到墙的距离会遗漏这一类错误。[动态体素][dynamic] · [物体–场景穿透指标][eval]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **到达、接触和可执行性各有自己的证据。** 主表判成功只看人和物的两个终点，途中穿透另有指标。系统产生运动学序列；夹持力、摩擦、椅子是否会滑落以及机器人能否稳定复现，还需要动力学或实体测试。附录的人–物测试还因距离场噪声，在计算人–物穿透一项时排除了六种物体。[指标定义][eval] · [附录 A.2][hoi]
- **“未见场景”有明确范围。** 测试在 67 个未见室内场景中设置起终点，预先筛掉起点或终点碰撞，并确保中间有路可通。它检验在新布局里利用几何的能力。动态感知主要跟踪预测的人和操作物体，实验没有测突然闯入的行人如何改变整条路线。[基准构造][bench] · [测试代码][route]
- **实时性要看用在哪一环。** 论文给出了动作帧的生成吞吐，公开测试在每个窗口的动作生成段计时。把系统装到交互应用后，指令到第一帧的等待时间、规划和渲染仍是不同的测量。作者发布的 OMOMO 权重与混合数据演示也应分别核对。[速度原表][tab12] · [评测计时代码][timer] · [公开权重说明][repo]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **Uni-Inter（SIGGRAPH Asia 2025）** 适合回答“椅子每一帧的位置已经给定，人物该怎么配合”。InfBaGel 接手更靠前的一步，连椅子的轨迹也一起生成。若制作流程里已有精心编好的道具动画，前者的输入更合适；只有椅子初态与目的地时，后者的任务定义更接近需求。[站内 Uni-Inter 解读](/blog/siggraphasia2025-uni-inter/) · [InfBaGel 的输入输出][repr]
- **LINGO（SIGGRAPH Asia 2024）** 为本文提供有语言标注的人景交互数据，也作为实验对照。作者为基线增补了物体几何、目标和物体运动输出，以便比较同一任务。因此表 1 中的 LINGO 对应本文的改造版本。[LINGO 正式论文][lingo] · [基线设置][eval]
- **CHOIS（ECCV 2024）** 根据初始状态与稀疏物体路点生成协调的人–物运动。InfBaGel 沿用接触引导的思路，新增针对环境的碰撞引导。比较两者时，既要看物体轨迹在推理时给了多少，也要看评测算的是人–物接触还是物–景穿透。[CHOIS 项目][chois] · [InfBaGel 原文表 3][tab34]

<span id="reading-8" class="reading-anchor"></span>

## 来源

截至 2026 年 12 月 4 日，会议论文、带附录的 arXiv HTML、演示、官方训练和评测代码均有公开入口。数据说明按 OMOMO 训练/测试数据、LINGO 人景数据和 HOSI 测试集分别列出，复现不同实验时可对应查找。[会议记录][venue] · [HTML 全文][html] · [PDF][pdf] · [视频与项目页][project] · [代码与权重][repo] · [数据入口][dataset]

</div>

[venue]: https://proceedings.iclr.cc/paper_files/paper/2026/hash/b20852ac0a083262ecc98b49bca43086-Abstract-Conference.html
[html]: https://arxiv.org/html/2604.04843v1
[abs]: https://arxiv.org/abs/2604.04843
[pdf]: https://arxiv.org/pdf/2604.04843v1
[project]: https://yudezou.github.io/InfBaGel-page/
[movie]: https://yudezou.github.io/InfBaGel-page/static/figures/demo/Fig2%28h%29-Ours.mp4
[repo]: https://github.com/YudeZou/InfBaGel-release/tree/0cff5478b37b093d191add8d7d07b04ef5d71d37
[dataset]: https://huggingface.co/datasets/xdzouyd/infbagel-data
[intro]: https://arxiv.org/html/2604.04843v1#S1
[fig1]: https://arxiv.org/html/2604.04843v1#S3.F1
[fig2]: https://arxiv.org/html/2604.04843v1#S4.F2
[repr]: https://arxiv.org/html/2604.04843v1#S3.SS1
[dynamic]: https://arxiv.org/html/2604.04843v1#S3.SS2
[model]: https://arxiv.org/html/2604.04843v1#S3.SS3
[bump]: https://arxiv.org/html/2604.04843v1#S3.SS4
[hybrid]: https://arxiv.org/html/2604.04843v1#S3.SS5
[eval]: https://arxiv.org/html/2604.04843v1#S4.SS1
[tab12]: https://arxiv.org/html/2604.04843v1#S4.T2
[tab34]: https://arxiv.org/html/2604.04843v1#S4.T4
[hoi]: https://arxiv.org/html/2604.04843v1#A1.SS2
[bench]: https://arxiv.org/html/2604.04843v1#A1.SS5
[arch]: https://arxiv.org/html/2604.04843v1#A1.SS6
[impl]: https://arxiv.org/html/2604.04843v1#A1.SS7
[config]: https://github.com/YudeZou/InfBaGel-release/blob/0cff5478b37b093d191add8d7d07b04ef5d71d37/code/config/config_sample_infbagel.yaml#L23-L43
[guide]: https://github.com/YudeZou/InfBaGel-release/blob/0cff5478b37b093d191add8d7d07b04ef5d71d37/code/guidance_loss.py#L96-L114
[output]: https://github.com/YudeZou/InfBaGel-release/blob/0cff5478b37b093d191add8d7d07b04ef5d71d37/code/test_infbagel_hosi.py#L119-L146
[astar]: https://github.com/YudeZou/InfBaGel-release/blob/0cff5478b37b093d191add8d7d07b04ef5d71d37/code/astar.py
[route]: https://github.com/YudeZou/InfBaGel-release/blob/0cff5478b37b093d191add8d7d07b04ef5d71d37/code/test_infbagel_hosi.py#L517-L524
[subgoal]: https://github.com/YudeZou/InfBaGel-release/blob/0cff5478b37b093d191add8d7d07b04ef5d71d37/code/test_infbagel_hosi.py#L80-L94
[timer]: https://github.com/YudeZou/InfBaGel-release/blob/0cff5478b37b093d191add8d7d07b04ef5d71d37/code/test_infbagel_hosi.py#L634-L639
[lingo]: https://doi.org/10.1145/3680528.3687595
[chois]: https://lijiaman.github.io/projects/chois/
