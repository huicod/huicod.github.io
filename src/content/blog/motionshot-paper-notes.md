---
title: "[ICCV2025] MotionShot：怎样让马迈出老虎的步子，并保住自己的腿形？"
description: "解读 MotionShot: Adaptive Motion Transfer across Arbitrary Objects for Text-to-Video Generation。先在参考首帧和代理目标图之间匹配部位，再跟踪并重定向二维轨迹，用变形后的参考视频引导 AnimateDiff。含实验原表、消融与机器人到猫的失败案例。"
pubDate: "2026-12-07T17:01:00+08:00"
badge: "Paper"
tags: ["MotionShot", "ICCV 2025", "视频生成", "跨主体运动迁移", "时间注意力", "二维点跟踪", "薄板样条", "AnimateDiff", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**全文与演示**　[可翻译的 arXiv HTML][html] · [ICCV 原文 PDF][pdf] · [作者补充视频（CVF，ZIP 内含 MP4）][supp]

<details class="paper-meta"><summary>论文信息与阅读版本 · ICCV 2025</summary>

*MotionShot: Adaptive Motion Transfer across Arbitrary Objects for Text-to-Video Generation*。作者为 Yanchen Liu、Yanan Sun、Zhening Xing、Junyao Gao、Kai Chen 和 Wenjie Pei。发表于 ICCV 2025，第 11861–11871 页。本文核对了会议版表 1、图 2–9 和 arXiv v1 全文。论文所列项目主页在此次核查时返回 404，未核实到作者公开的实现；视频演示采用会议存档入口。[CVF 出版记录][cvf] · [arXiv 版本记录][arxiv]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

让一匹马照着老虎的视频迈步，如果直接复制虎腿所在位置的运动，马的腿和脖子也容易长得像老虎。MotionShot **先在首帧认出虎和马身上相应的部位，再把每一帧的老虎弯成马的体形**。视频模型从这段变形素材里读取跨帧运动关系，配合用户的文字生成新的马。作者用同一段参考做的原始、缩放、局部变形三个对照，最直观地说明了为什么多做这一步。[原图 8][f8]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　文本生成视频能够指定主体、环境与动作的大意。若想指定一只动物究竟怎样摆腿，一段参考视频通常比一句动作描述更具体。[引言][intro]

**现有痛点**　视频中的动态总发生在某个像素位置。把虎的运动线索原样交给马，参考画面中剧烈变化的位置可能落在马腿旁边。整体拉伸图像虽能让两种动物差不多大，各条腿的位置依旧可能错开。[图 8][f8]

**核心矛盾**　重定向需要知道目标部位在哪里，但文本到视频任务开始时，用户只给了参考视频和目标文字，目标动物还没有画出来。人为给每个物种定义同一套关节也难推广。[§3.1][overview]

**本文目标**　用已有的生成、分割、匹配和跟踪模型完成跨主体运动迁移，让目标主体既遵循参考动作，又保有符合文字的比例和外观。[原图 2][f2]

**切入角度**　先画一张代理目标图，给语义对应找一个落脚点。如果代理马和虎首帧朝向接近，就可以先匹配两者的头、躯干和四肢，再把这些对应关系带进后续帧。[§3.2][semantic]

**核心 idea**　稀疏部位对应负责回答“哪一处跟着哪一处动”，连续的图像形变负责把点与点之间填起来。最后从变形视频抽取时间注意力，用它引导现成的视频扩散模型。[§3.3][morph] · [§3.4][guidance]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

输入是一段参考视频和一条目标文字。先用首帧建立源、目标之间的部位对应，随后只在参考视频中跟踪那些点，把运动推算到目标点上。每帧的两组点决定一次薄板样条（TPS）形变，得到一段具有目标体形的参考素材。提取其中的时间注意力后，才进入最终的视频采样。[原文图 2][f2]

<figure class="paper-figure"><a href="/paper-notes/motionshot/architecture.svg"><img src="/paper-notes/motionshot/architecture.svg" width="780" height="988" loading="lazy" alt="参考视频和文字先产生首帧部位对应，跟踪参考点并计算目标点序列，逐帧 TPS 改变参考体形，最后通过时间注意力的梯度引导 AnimateDiff 生成。" /></a><figcaption>按原图 2 和正文式 1–7 绘制。先读绿色的两次对齐，再看底部虚线。交给采样器的是时间注意力约束，变形后的老虎画面仍是中间素材。<a href="/paper-notes/motionshot/architecture.svg">放大架构图</a></figcaption></figure>

### 关键设计

1. **先生成代理目标图，再找跨物种对应。** 用 Stable Diffusion 的分割条件 ControlNet，输入文字和参考对象首帧弱化后的分割图。粗分割只提示初始姿态，条件权重设为 0.6，选择文字优先模式，为目标保留改变身体比例的空间。用 SAM 分割源对象与代理目标，沿源轮廓均匀采样，在内部用泊松盘采样铺开，其目的是同时覆盖外形和内部区域。实验共取 30 点。[§3.2、图 3][semantic] · [§4.1][setup]

2. **把语义相似度和空间细节放进同一次匹配。** 对两张首帧做 DDIM 反演，提取 Stable Diffusion 的多层 U-Net 特征，将源与目标特征拼在空间维度上作联合 PCA，使它们位于共同子空间。再取 DINOv2 第 11 层的视觉特征，分别归一化后与 SD 特征拼接。对每个源采样点，按欧氏距离在目标对象中找最相似的位置。DINO 有助于区分头、腿等区域，SD 提供局部形状信息；没有预定义马或虎的关节编号。[§3.2、式 1][semantic] · [图 7][f7]

3. **首帧匹配一次，把运动分成整体和局部两层。** CoTracker3 跟踪源对象的点。对一帧中的点集拟合椭圆，用中心和平面朝向的变化推算目标的整体平移与转动，再用极坐标中的半径缩放、角度变化调整各个点。这保留了代理目标的起始比例，也避开了逐帧重新做跨物种匹配可能带来的闪动。[§3.3、式 2][morph]

4. **用稀疏点把整段源视频弯成目标体形。** 给定同一时刻的源点和目标点，TPS 寻找经过这些对应点、弯曲能量尽量小的平滑映射，随后扭曲该帧参考主体。只把 30 个点画给视频模型，点之间没有连续纹理；变形后的参考帧填补了这些空隙，使模型可以在目标部位所在的整片区域读取运动。[§3.3、式 3–5 与图 4][morph]

5. **在目标采样时约束时间注意力。** 向变形参考帧加噪，在时间步 τ = 400 做一次去噪，读取视频 U-Net 第一个上采样块的时间注意力。对某个空间位置和查询帧，保留跨帧关联中最强的一项（top-1），形成掩码。在目标视频的去噪过程中，计算这些位置上参考与目标注意力的平方差，对当前噪声潜变量求梯度，用梯度修正当前步的噪声预测。点轨迹经由这个采样约束间接影响画面，生成模型仍可改变局部细节。[§3.4、式 6–7][guidance] · [实验设置][setup]

### 一个完整例子

看图 7、8 的**虎 → 马**。首帧先生成一匹姿态相近的代理马。下面只追踪虎前腿边缘的一点，帮助理解整条路径：这个点在马前腿找到对应位置后，CoTracker3 观测虎迈步时该点相对躯干怎样前移。将位移施加到马前腿的起始位置，同时保留马更长的初始肢体，再用其余对应点一起拟合 TPS。于是中间素材仍带虎的纹理，但迈步所带来的跨帧变化发生在适合马腿的位置。最终用文字重新画出马。回看图 8 的热图，可对照原始虎、只缩放虎和 TPS 变形虎的运动位置，特别观察前腿和颈部。[图 7][f7] · [图 8][f8] · [作者补充视频][supp]

### 训练与推理

各模块使用已有权重。每个新案例仍需生成代理图、匹配和跟踪、逐帧拟合 TPS，以及带梯度的扩散采样。作者选用 **AnimateDiff、300 步 DDIM，前 180 步启用运动引导**。因而“无需额外训练”指无需更新模型参数，推理仍要对潜变量求导。文中没有提供可用于估算单条生成成本的硬件与耗时组合。[§4.1][setup] · [式 7][guidance]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

作者以 **40 段参考视频**评估（10 段人、20 段动物、10 段其他动态场景），来自 DAVIS 和网络。原表前两列为基于 CLIP 的文本对齐与时间一致性分数，后四列为 **20 名志愿者的 1–5 分平均评分**。“外观差异”指生成视频相对输入视频的差异。所有列均为越高越好。[表 1][t1] · [评测设置][eval]

| 方法 | 文本对齐 ↑ | 时间一致 ↑ | 人评·动作保留 ↑ | 人评·外观差异 ↑ | 人评·文本对齐 ↑ | 人评·时间一致 ↑ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| VideoComposer | 26.54 | 95.95 | 3.00 | 2.72 | 2.79 | 2.82 |
| Gen-1 | 22.79 | 97.67 | 2.87 | 2.71 | 2.75 | 2.87 |
| VMC | 26.77 | 97.72 | 2.80 | 2.78 | 2.78 | 2.87 |
| Tune-A-Video | 26.60 | 95.99 | 2.86 | 2.78 | 2.88 | 2.86 |
| Control-A-Video | 24.87 | 95.54 | 2.94 | 2.66 | 2.40 | 2.92 |
| MotionClone | 26.41 | 97.48 | 2.90 | 2.50 | 2.80 | 2.82 |
| **MotionShot** | **26.95** | **97.81** | **4.95** | **4.95** | **4.94** | **4.90** |

### 消融实验

论文用图 6–8 展示逐项替换后的实际画面。这三组给出视觉比较，未列独立的逐项定量分数。[§4.5][ablation]

| 改动 | 作者展示的结果 |
| --- | --- |
| 调整关键点总数（图 6） | 10 点时变形不足，60 点时局部过拟合；展示的老虎到马案例中，作者选用的 30 点兼顾形体与平滑。 |
| 替换部位匹配方式（图 7） | X-Pose 的 17 个动物标志点分布不均；仅用 SD 容易误配尾部，仅用 DINO 会漏掉马腿的细节。联合特征在图中同时改善二者。 |
| 替换送入时间注意力的参考（图 8） | 原始序列使马带上虎的体形，整图缩放仍有腿部错位；局部 TPS 形变使高运动区域更贴合马的肢体。 |

### 关键发现

- 两个 CLIP 指标与其余方法的最优值差距为 **+0.18**（文本）和 **+0.09**（时间一致性），人评动作保留则为 **4.95 对 3.00**。两组测量关心的东西不同，前者没有直接测量马的前腿是否按虎腿的轨迹运动。[表 1][t1]
- 直接以时间注意力控制的 MotionClone 是有意义的对照。二者人评外观差异为 **2.50 对 4.95**。结合图 8，可以把“先对齐目标体形，再读取时间注意力”视为一个有可视证据的解释；整体方法之间的这组分差不能单独归因为 TPS。[表 1][t1] · [图 8][f8]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **临时造出目标，解开了先后顺序的困难。** 首帧代理图让一个只有文字的任务能使用像素匹配。弱化参考轮廓也有具体用意：朝向可以借，老虎的短颈不必一并借给马。[§3.2][semantic]
- **可检查的中间结果有助于定位失败。** 首帧腿配错了，就先检查特征匹配；腿配对了但步子变形，可以顺着二维轨迹看 TPS 帧；TPS 素材已经合理却生成失真，才需要检查注意力引导。图 7、8 给出了这几类中间图的读法。[图 7][f7] · [图 8][f8]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **对应关系需要可借用的语义。** 图 9 将一个小型轮式机器人换成猫，车轮与猫肢体之间缺少明确的对应，变形素材和生成的猫都出现了不合理的形状。这给题名中的“任意对象”标出了实际边界。[图 9][f9]
- **二维运动相似与准确的三维动作是两项验证。** 论文展示二维匹配、视频输出、CLIP 与人评，没有真实三维关节、足部接触或重投影轨迹误差。马“看起来迈出了相似的步子”有评价依据，精确落蹄时刻与深度则需要另外测量。[评测设置][eval] · [表 1][t1]
- **中间链路有逐案例开销。** 首帧代理生成与反演、跟踪、逐帧形变和 180 步梯度引导都要为新参考执行。应用到交互式视频制作时，首先需要实测用户硬件上的生成延迟。[方法与实现设置][setup]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **MotionClone** 从参考视频提取稀疏时间注意力引导生成。MotionShot 保留这一控制途径，把参考更换为重定向到目标形态后的逐帧图像。这也是图 8 中直接用原参考的对照为何重要。[MotionClone 原文](https://arxiv.org/abs/2406.05338) · [MotionShot §3.4][guidance]
- **CoTracker3** 给出源视频内部的点轨迹，回答“虎腿上的点下一帧去了哪里”。它本身没有回答“马身上哪一点应该跟着走”，后一个问题由首帧语义匹配承担。[CoTracker3 原文](https://arxiv.org/abs/2410.11831) · [MotionShot §3.2–3.3][morph]
- **Motion4Motion** 同样显式建立跨主体点对应。读这两篇时可以追同一个变量：MotionShot 用对应点**扭曲参考素材**，随后传递时间注意力；Motion4Motion 用对应点与轨迹把**目标外观特征放到对应时空坐标**。同样先找点，进入生成器的量不同。[站内 Motion4Motion 解读](/blog/siggraph2026-motion4motion/) · [MotionShot 原图 2][f2]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[ICCV 出版记录][cvf] · [预印本 HTML 正文][html] · [会议版 PDF][pdf] · [会议存档的作者演示视频][supp]。本文的表格为作者报告数据，未运行模型或重新进行用户研究。

</div>

[html]: https://arxiv.org/html/2507.16310v1
[pdf]: https://openaccess.thecvf.com/content/ICCV2025/papers/Liu_MotionShot_Adaptive_Motion_Transfer_across_Arbitrary_Objects_for_Text-to-Video_Generation_ICCV_2025_paper.pdf
[cvf]: https://openaccess.thecvf.com/content/ICCV2025/html/Liu_MotionShot_Adaptive_Motion_Transfer_across_Arbitrary_Objects_for_Text-to-Video_Generation_ICCV_2025_paper.html
[supp]: https://openaccess.thecvf.com/content/ICCV2025/supplemental/Liu_MotionShot_Adaptive_Motion_ICCV_2025_supplemental.zip
[arxiv]: https://arxiv.org/abs/2507.16310
[intro]: https://arxiv.org/html/2507.16310v1#S1
[f2]: https://arxiv.org/html/2507.16310v1#S2.F2
[overview]: https://arxiv.org/html/2507.16310v1#S3.SS1
[semantic]: https://arxiv.org/html/2507.16310v1#S3.SS2
[morph]: https://arxiv.org/html/2507.16310v1#S3.SS3
[guidance]: https://arxiv.org/html/2507.16310v1#S3.SS4
[setup]: https://arxiv.org/html/2507.16310v1#S4.SS1
[eval]: https://arxiv.org/html/2507.16310v1#S4.SS2
[ablation]: https://arxiv.org/html/2507.16310v1#S4.SS5
[t1]: https://arxiv.org/html/2507.16310v1#S3.T1
[f7]: https://arxiv.org/html/2507.16310v1#S4.F7
[f8]: https://arxiv.org/html/2507.16310v1#S4.F8
[f9]: https://arxiv.org/html/2507.16310v1#S4.F9
