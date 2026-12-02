---
title: "[CVPR2026] MotionV2V：只让一只狗慢下来，怎样改写原视频里的比赛？"
description: "解读 MotionV2V: Editing Motion in a Video。用双犬赛跑和啦啦队举手示例解释点轨迹、可见性、反事实视频训练与扩散控制分支，核对四选一用户研究和双篮球消融。"
pubDate: "2026-12-02T19:34:00+08:00"
badge: "Paper"
tags: ["MotionV2V", "CVPR 2026", "视频动作编辑", "点轨迹", "时序控制", "视频扩散", "运动反事实", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />

<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**读原文，看效果**　[可翻译的 arXiv HTML 全文][html] · [CVPR 论文 PDF][pdf] · [会议补充材料][supp] · [播放双犬赛跑对照][dogs]

<details class="paper-meta"><summary>论文信息与阅读范围 · CVPR 2026</summary>

*MotionV2V: Editing Motion in a Video*。Ryan Burgert、Charles Herrmann、Forrester Cole、Michael S Ryoo、Neal Wadhwa、Andrey Voynov、Nataniel Ruiz，来自 Google 与 Stony Brook University。发表于 CVPR 2026，第 35988–35997 页；arXiv v1 发布于 2025 年 11 月 25 日。本文对照会议正文、补充材料与作者发布的视频。GitHub 仓库提供项目页面和演示素材；截至 2026 年 12 月 2 日，未找到可运行的编辑模型实现或权重。本文没有运行模型。[会议记录][venue] · [作者仓库][repo]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**给模型整段原视频，再告诉它“同一个点原来这样走，我想让它改成那样走”，它就重新生成一段动作改变的视频。** 作者的赛跑演示最直观：原片末尾两只狗并肩来到前景，编辑后白色比熊落在后方，柯基继续往前。用户可以分别改一只狗的进度、保留另一只狗的轨迹；腿怎样迈、身体怎样跟着动，则由视频模型补出来。[直接播放双犬对照][dogs] · [交互界面][ui]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　视频生成模型已经能从一张图和运动轨迹生成动画。真正编辑一段拍好的素材，还多了一个要求：原视频后面出现的人、道具和场景也应尽量保住。[引言][intro]

**现有痛点**　看作者的啦啦队例子。编辑要求是“手举高一点”，红色绒球在原片首帧看不见。如果只给首帧和理想的抬手路径，模型知道手该去哪，却没有足够外观证据把那只绒球画回来。[图 7，第 2 组][comparisons] · [播放抬手对照][cheer]

**核心矛盾**　只改衣服颜色时，前后帧里的角色大致还在同一处；改变一个角色的速度后，原角色所在的位置可能要露出背景，新的位置又要画出它。原画面的信息值得借用，原来的时空排布却恰恰需要改变。[引言][intro]

**本文目标**　让用户能在任意时刻选中可见对象，独立改它的路径、速度或出场时间，也能通过编辑多组点改变镜头运动。[编辑任务定义][edits]

**切入角度**　用成对的二维轨迹说清“改谁、从哪儿改到哪儿”。相同颜色标识源视频与目标视频里的同一个点；在哪些帧画出该点，还能表达可见时段。用户不必为每一帧勾出对象边界。[轨迹表示][data] · [操作界面][ui]

**核心 idea**　训练时用一段真实视频造出“内容相近、运动不同”的另一种拍法，再要求模型依据两套对应点，从变体还原真实片段。推理时把变体的位置换成用户的原片，把目标轨迹换成用户的修改。[数据构造，图 4][pairs] · [网络，图 5][networkfig]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

推理有三路视觉条件：**完整源视频、源点轨迹视频、目标点轨迹视频**，另有文本提示描述场景。用户在时间轴上选点，TAPNext 双向跟踪其原始路径；用户保留一部分路径作为锚点，用 Bézier 曲线修改另一部分。模型据此输出新 RGB 视频。界面让人看见轨迹线，送进网络的则是两段逐帧画彩点的视频。[框架][method] · [界面示意][ui]

<figure class="reading-figure"><a href="/paper-notes/motionv2v/architecture.svg" target="_blank" rel="noopener"><img loading="lazy" src="/paper-notes/motionv2v/architecture.svg" alt="MotionV2V 的训练与推理流程：构造反事实源视频与真实目标视频，以同色彩点对应源与目标轨迹，将三路视觉条件编码后注入冻结的视频生成器。" /></a><figcaption>依据原文图 1、4、5 及补充材料重绘。蓝点保持原来的运动，金点推迟出现；网络在每帧看见彩点所在的位置，连续的轨迹线只用于说明编辑操作。</figcaption></figure>

### 关键设计

1. **先解决训练数据从哪来。** 从一段长视频中裁出连续的真实片段，留作监督目标。条件端分两种构造：一种以同一长视频中的两帧为端点，用视频扩散模型和提示词生成中间过程，例如让行走的人转个身；另一种在随机起止帧间均匀重采样，得到变速、时间平移或倒放。还可以给条件片段做滑动裁剪、旋转和缩放，并对它的轨迹做相同变换。**合成或变换的一侧是输入，真实的一侧是答案**，这样模型学习生成的仍是真实运动。[数据生成][data]
2. **两段画面里怎样知道是同一个点？** 时间重采样可以从两段共有的原始帧选点；生成式插帧只有起止帧可靠对应，便从这两个端点选点，再双向跟踪。一个训练样本随机取 1–64 个点，同一点在源、目标轨迹视频中共享一种随机颜色。可见时画标准差为 10 像素的高斯色斑，被遮挡时留黑。把比熊的点改慢，就是把它的目标色斑在后续帧放得更靠后；柯基仍可沿原来的轨迹前进。训练期间目标轨迹比源轨迹更常被随机丢弃，以适应不完整的控制。[轨迹构造与表示][data]
3. **三路视觉条件怎样进入扩散模型？** CogVideoX-5B 的因果视频 VAE 把每一路压成 16 通道的潜变量。以论文的 49 帧、480 × 720 输入为例，每路压成 **13 个时间位置 × 16 通道 × 60 × 90**。三路沿通道拼接成 48 通道输入控制分支。控制分支复制主干最前面的 18 个 Transformer 块，用零初始化的 MLP 把特征逐层加回主干。主干读取待去噪的视频和文本并保持冻结，训练更新控制分支。最后由视频解码器恢复像素；轨迹只是稀疏条件，衣料、毛发、四肢与背景仍由生成器绘制。[网络结构][architecture] · [训练配置][train]
4. **同一种点条件可以表达不同编辑。** 改物体的二维路径可以换方向；沿原路径改变各帧的位置可以变速；移动可见时段可以推迟入画。改镜头时，作者先估计动态三维点图，按用户指定的相机内外参重投影到各帧，再将得到的二维轨迹交给同一编辑器。这个三维步骤属于镜头控制路径；普通抬手、赛跑示例无需先建立人体或动物骨架。[四种编辑操作][edits]

**读例子时看哪儿？** 在啦啦队示例里，先只看手举到多高，这是目标轨迹是否起效；再看抬起后手里的红色绒球，这是模型是否利用了原视频后面的信息。做到第一件事，并不能自动做到第二件事。[直接播放抬手示例][cheer] · [原文图 7][comparisons]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 四选一：人更喜欢哪种编辑？

作者手工设计了 20 段编辑案例，覆盖物体、镜头和多对象场景。41 位参与者看到四种方法的结果，对每个问题选一个最佳。下表直接列原表 1 的得票比例，每行合计 100%。**69% 是四个候选中的总体首选率**；论文没有据此测量单次编辑有多大概率精确命中所有点。[原表 1][tab1] · [人评界面][studyui]

| 选择标准 | MotionV2V | ATI | ReVideo | Go-with-the-Flow |
|---|---:|---:|---:|---:|
| 原视频内容保留得最好 | **70%** | 24% | 1% | 5% |
| 最符合要求的运动 | **71%** | 24% | 2% | 3% |
| 整体编辑效果最好 | **69%** | 25% | 1% | 5% |

### 有真实目标片段时，输出有多接近？

作者另选 100 段训练时未见的网络视频，沿时间中点拆开并将其中一半倒放，构成共享起始画面的成对片段。筛选时从中点初始化 25 个跟踪点，特意挑出有较多内容在首尾不可见的片段。评估比较生成帧与真实目标帧。正文 §4.3 关于倒放半段的符号与后文输入、目标命名有出入；这里按补充图 11 给出共同起帧的构造，不指定哪一半必须叫输入。[数据构造][test] · [补充图 11][common]

| 方法 | 像素 L2 ↓ | SSIM ↑ | LPIPS ↓ |
|---|---:|---:|---:|
| MotionV2V | **0.024** | **0.098** | **0.031** |
| ATI | 0.038 | 0.094 | 0.072 |
| Go-with-the-Flow | 0.067 | 0.089 | 0.088 |
| ReVideo | 0.096 | 0.080 | 0.106 |

这些数值来自原表 2，衡量画面重建。解释它们时应把输入条件算进去：MotionV2V 看完整源视频；ATI 用首帧、目标轨迹和文字，ReVideo 在这次比较中把整幅画面设为可编辑，Go-with-the-Flow 则要先用 RAFT 将点轨迹图转换为光流。这个评测很好地检验了**能否利用后面才出现的内容**，单靠它无法区分收益有多少来自多看了几帧、有多少来自特定网络设计。[原表 2][tab2] · [各基线的实际输入][baselines]

### 消融：轨迹为什么有时需要抖动一两像素？

作者做了一次篮球入筐的推理对照，改动的是彩点坐标，生成器的参数不变。原图中间一行标为加扰动，最下面一行标为不加扰动。[arXiv 补充图 12][jitter] · [CVPR 补充图 5][supp]

| 推理时怎么处理 | 作者展示的结果 |
|---|---|
| 其余锚点逐像素贴合原片轨迹 | 篮球沿新轨迹入筐，但画面中又多出一个球，原来的运动也被保留了一部分。 |
| 对所有跟踪点逐帧在 x、y 上加入均匀分布于 −2 到 2 像素的随机扰动 | 同一案例里的第二个球消失，模型能跟随新路径。 |

<figure class="reading-figure"><a href="/paper-notes/motionv2v/trajectory-jitter.webp" target="_blank" rel="noopener"><img loading="lazy" src="/paper-notes/motionv2v/trajectory-jitter.webp" alt="篮球消融的三排画面。顶排是输入，中排加入少量轨迹扰动，底排未加扰动而在最后一帧出现两个篮球。" /></a><figcaption>原图来自 Burgert 等的 arXiv 附录图 12，CC BY 4.0，本站仅转换图片格式。对照最后一列，中排只有沿目标路径入筐的球，底排右上方还悬着另一个。<a href="https://arxiv.org/html/2511.20640v1#S10.F12">原图与说明</a> · <a href="https://creativecommons.org/licenses/by/4.0/">许可</a></figcaption></figure>

作者的解释是，训练数据中许多点都与原片精确重合，容易成为“照原样复制”的信号；轻微扰动能削弱这个暗示。这是单个案例的定性消融，论文没有报告测试集上的重复对象率，也没有量化抖动幅度与轨迹误差的关系。[消融说明][jitter]

### 训练规模

作者报告训练使用 8 张 H100、历时一周，49 帧、480 × 720，学习率 10⁻⁴，15,000 次迭代，有效批量为 32。按 8 卡连续运行 7 天折算，约为 **1,344 H100·小时**。论文还分别提到 10 万视频的训练规模和 50 万样本的内部视频库，没有逐阶段拆分造对与编辑模型的算力开销，也没有给出单条视频推理时间。[实现细节][train]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **源轨迹和目标轨迹共同定义了编辑。** 单独画一条“向左走”的目标线，不能说明该由画面中的谁执行。把线与某个原片点用同色配对，就能在多对象场景里指定“只让这只狗减速”。固定背景点还可以表达哪些运动希望保留。这些锚点会影响生成，并不逐像素锁定背景。[表示][data] · [赛跑对照][dogs]
- **完整源片能为过去的编辑提供未来的证据。** 船景示例把原视频最后才见到的山移到编辑结果的开头；在抬手例子里，同样的机制让后面才出现的绒球有外观可参考。这是拿到既有完整片段后进行的双向编辑，不能直接当作摄像机尚未拍到未来时的实时能力。[原文图 7][comparisons]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **二维轨迹没有规定骨骼怎样到达终点。** 手腕向上仍对应许多种肩肘配合；指定脚尖位置也未规定骨长、关节角、脚底接触或穿透。用于人体动作研究时，这是一种视频控制接口。论文没有输出可重定向的三维关节序列，也未报告关节角或接触误差。[模型输入输出][architecture]
- **点越多，控制未必越准。** 虽然训练时最多采样 64 个点，作者在推理时把对应点限制在约 20 个，因为模型难以同时跟随过多点。轨迹缺失、跟踪错位以及锚点之间的冲突都会影响编辑，不能据此承诺每条路径精确命中。[轨迹表示][data]
- **连续编辑会累积外观偏移。** 图 6 先改对象运动、再改镜头，第二次将第一次生成的结果重新作为输入。作者在示例中观察到主体外观漂移；原视频从未显示过的表面也仍需模型推测。补充材料将能提供精确轨迹、光照与交互真值的三维合成数据列为后续方向。[迭代编辑][iterative] · [后续工作][future]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **ATI、ReVideo、Go-with-the-Flow** 是论文的三组直接对照。ATI 与本文最适合放在一起看：两者都能给目标轨迹，但“首帧里根本看不见的东西”对 ATI 与能读整段视频的编辑器是两种难度。看同一片段时，可先判断目标动作是否到位，再判断角色或道具是否还是原来的那个。[比较协议][baselines] · [作者并排演示][gallery]
- **MotionStream（ICLR 2026）** 把轨迹当作在线操控信号，用户新画的一段会影响即将生成的视频；MotionV2V 用轨迹修订已经拍完的片段，可以调用未来帧的外观证据。若要研究“交互式视频控制”，要先决定用户是在导演接下来发生什么，还是回头修改已经发生的事。[站内 MotionStream 解读](/blog/iclr2026-motionstream/)
- **Motion4Motion（SIGGRAPH 2026）** 关注把源对象的运动迁到不同外形的目标对象。MotionV2V 的对应关系发生在原片与修改后的同一场景中。两者都使用点轨迹，但前者的难题是跨形态找到对应，后者的难题是动作已经改变时仍认得原片的人、物和场景。[站内 Motion4Motion 解读](/blog/siggraph2026-motion4motion/)

<span id="reading-8" class="reading-anchor"></span>

## 来源

[arXiv HTML 全文及附录][html] · [CVPR 出版记录][venue] · [会议 PDF][pdf] · [补充 PDF][supp] · [作者演示页][gallery] · [作者 GitHub][repo]

</div>

[html]: https://arxiv.org/html/2511.20640v1
[venue]: https://openaccess.thecvf.com/content/CVPR2026/html/Burgert_MotionV2V_Editing_Motion_in_a_Video_CVPR_2026_paper.html
[pdf]: https://openaccess.thecvf.com/content/CVPR2026/papers/Burgert_MotionV2V_Editing_Motion_in_a_Video_CVPR_2026_paper.pdf
[supp]: https://openaccess.thecvf.com/content/CVPR2026/supplemental/Burgert_MotionV2V_Editing_Motion_CVPR_2026_supplemental.pdf
[repo]: https://github.com/RyannDaGreat/MotionV2V
[gallery]: https://ryanndagreat.github.io/MotionV2V/#baseline-comparison-section
[dogs]: https://ryanndagreat.github.io/MotionV2V/assets/demo_videos_h264/dograce_corgiwin.mp4_selected.mp4
[cheer]: https://ryanndagreat.github.io/MotionV2V/assets/demo_videos_h264/cheerleader_2.mp4_selected.mp4
[intro]: https://arxiv.org/html/2511.20640v1#S1
[method]: https://arxiv.org/html/2511.20640v1#S3
[edits]: https://arxiv.org/html/2511.20640v1#S3.SS1
[data]: https://arxiv.org/html/2511.20640v1#S3.SS2
[architecture]: https://arxiv.org/html/2511.20640v1#S3.SS3
[pairs]: https://arxiv.org/html/2511.20640v1#S3.F4
[networkfig]: https://arxiv.org/html/2511.20640v1#S3.F5
[train]: https://arxiv.org/html/2511.20640v1#S4.SS1
[tab1]: https://arxiv.org/html/2511.20640v1#S4.T1
[tab2]: https://arxiv.org/html/2511.20640v1#S4.T2
[test]: https://arxiv.org/html/2511.20640v1#S4.SS3.SSS1
[comparisons]: https://arxiv.org/html/2511.20640v1#S4.F7
[iterative]: https://arxiv.org/html/2511.20640v1#S4.F6
[ui]: https://arxiv.org/html/2511.20640v1#S6
[studyui]: https://arxiv.org/html/2511.20640v1#S7.F10
[common]: https://arxiv.org/html/2511.20640v1#S8.F11
[baselines]: https://arxiv.org/html/2511.20640v1#S9
[jitter]: https://arxiv.org/html/2511.20640v1#S10
[future]: https://arxiv.org/html/2511.20640v1#S11
