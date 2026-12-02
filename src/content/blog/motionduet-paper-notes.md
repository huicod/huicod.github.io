---
title: "[CVPR Findings 2026] MotionDuet：训练时看过视频，只给文字还能生成更好的动作吗？"
description: "解读 MotionDuet: Dual-Conditioned 3D Human Motion Generation with Video-Regularized Text Learning。沿一次投球拆解渲染配对、DUET 融合、DASH 特征对齐和自引导，对照仅文本推理与参考视频推理的实测收益。"
pubDate: "2026-12-02T15:05:00+08:00"
badge: "Paper"
tags: ["MotionDuet", "CVPR Findings 2026", "文本生成动作", "视频条件动作生成", "VideoMAEv2", "多模态融合", "潜空间扩散", "HumanML3D", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />

<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**全文阅读**　[可翻译的 HTML（含附录 A–E）][html] · [CVF 会议版 PDF][pdf] · [会议补充材料 PDF][supp]

<details class="paper-meta"><summary>论文信息与阅读范围 · CVPR 2026 Findings</summary>

*MotionDuet: Dual-Conditioned 3D Human Motion Generation with Video-Regularized Text Learning*，收录于 CVPR 2026 Findings，第 3709–3718 页。按 CVF 书目记录，作者为 Yi-Yang Zhang、Tengjiao Sun、Pengcheng Fang、Deng-Bao Wang、Xiaohao Cai、Min-Ling Zhang、Hansung Kim。2025 年 11 月首次发布预印本，本文对照 2026 年 5 月 19 日的 arXiv v3、会议正文和补充材料。所列成绩均为作者报告。截至本次核查，未找到与这篇论文对应的作者公开实现或模型权重。[正式出版记录][venue] · [arXiv 版本记录][abs]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**视频在 MotionDuet 里有两份工作：训练时教动作模型辨别运动过程，使用时还可以作为这一次生成的参考。** 用户只写“一个人投出棒球”，模型可以从噪声生成一段单人三维动作；再给投球视频，模型还能读取其中的转体、伸臂等时序线索。两种用法共用一套生成器，论文分别测了它们。[原文图 1][overview] · [主实验表 1][t1]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　文本到动作模型已经能区分“走路、投球、挥杆”。视频还记录了动作怎样发生，例如投球时躯干何时转动、投掷臂怎样跟上。两类输入对同一次运动的描述粒度不同。[原文引言][intro]

**现有痛点**　只靠一句“向前投球”，向前的方向明确，转体、伸臂和随挥却可以有多种做法。完全依赖参考视频又限制了使用场景：动画师手边可能只有文字，仍然希望角色动得协调。[原文图 3][fig3] · [真实投球案例][fig4]

**核心矛盾**　预训练视频编码器认识的是像素随时间的变化，动作生成器处理的是骨架序列的潜变量。一段投球在两套空间里的向量并不会天然对应。若只在推理时添加视频，也解释不了撤去视频后，动作模型能留下什么。[原文方法][method]

**本文目标**　以 MLD 潜空间扩散模型为基础，保留纯文本生成能力，同时支持附带参考视频。关键实验问题是：模型在训练时接触视频后，拿掉测试视频是否仍然比原基线好，以及测试时给回视频还能提高多少。[原文表 1 与表注][t1]

**切入角度**　把已有三维动作渲染成视频，便知道视频中的这一刻对应骨架中的哪一刻。这个配对让作者可以直接监督去噪器的中间表示，不必先从无标注实拍视频里猜测三维真值。[附录 E、图 8][render]

**核心 idea**　用 DUET 把视频特征送进去噪过程；用 DASH 在训练中比较视频特征与动作特征；采样时再比较同一模型在完整和轻微受扰条件下的两次预测。三者分别负责输入、学习目标和推理引导。[原文图 2][fig2]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

从同一段 HumanML3D 动作出发，可以得到两条线：一条用动作 VAE 编码骨架，给扩散模型提供训练目标；另一条把动作蒙皮、渲染成视频，用经过适配的 VideoMAEv2 提取时空特征。文本经 CLIP 编码。去噪 Transformer 在文本和可用的视频条件下预测动作潜变量，最终由动作 VAE 解码为连续动作。[原文图 2][fig2] · [去噪目标][denoise]

<figure class="reading-figure"><a href="/paper-notes/motionduet/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/motionduet/architecture.svg" alt="MotionDuet 训练和推理架构。HumanML3D 动作渲染为四视角配对视频。视觉特征既进入 DUET 融合，又通过 DASH 监督去噪器中间层。推理时可将视频特征置零，完整与受扰条件经共享去噪器预测，最后由动作 VAE 解码。" loading="lazy" /></a><figcaption>依据原文图 2、§III 和附录 E 重绘，可点击放大。沿实线看这次生成接收了什么条件；沿棕色虚线看视频怎样监督去噪器。最下方的采样路径同时适用于仅文本和文本加视频两种设置。</figcaption></figure>

### 关键设计

1. **先造出同一动作的两种观测。** HumanML3D 原始动作使用 22 关节骨架，每一帧以 263 维特征记录根运动、关节位置、旋转和速度等信息。作者将动作转换为可蒙皮角色，在 Blender 用东、南、西、北四台虚拟相机渲染，得到 116,800 条视频。清洗时抽帧检查身体朝向、头部姿态、膝足方向等条件，留下 71,220 条，约占 61%。这些数字统计的是不同视角的视频条目。其价值是视频和骨架天然同时间，而非新增了同等数量的独立动捕。[动作表示][repr] · [四视角渲染][render] · [清洗规则][filter]

2. **DUET 在去噪器内部融合条件。** 一侧读视觉编码器的时间特征，另一侧是包含带噪动作、扩散时刻和文本条件的动作表示。DUET 用时间 FFT 分支学习各频率的幅值权重，保留相位后再逆变换；卷积分支处理局部特征，残差分支保留原信息。动态掩码 DMM 比较两个分支与初步融合特征的距离，做二值选择，再将所选特征和融合特征拼接。没有参考视频时，令视觉特征 V = 0，保留文本条件与动作去噪路径。[原文 §III-B][duet]

   **复现时有一处值得留意。** 正文称 DMM 选择离融合特征较近的分支，但式 8–9 写作：若动作分支距离 dₒ 大于视频分支距离 dᵦ，掩码为 1，此时输出 Rₒ。按式子代入，留下的恰是较远的动作分支。会议版及 arXiv 版均可见此处差异。可以确定模型使用距离掩码并做拼接，实际实现选哪一侧仍待作者代码核实。[会议版第 4 页][pdf] · [HTML 式 7–10][duet]

3. **DASH 同时对齐一个时间段和多个时间段之间的关系。** 取去噪器第 d 层、某个扩散步的动作 token，再取与其时间段配对的视频 token。第一项检查两者的余弦相似度，低于式 15 的阈值才产生惩罚。第二项各自在动作域和视频域计算 token 两两之间的余弦相似度，若同一对时间段在两个域里的相似度相差超过容差，再惩罚这个差。换成投球的例子：模型既要让“伸臂”在两域中对应，也要保留“蓄力到伸臂”和“伸臂到随挥”的相对变化。DASH 加在训练损失上，采样时无需计算它。[原文式 15–18][dash]

4. **Auto Guidance 用同一个去噪器给出强、弱两次预测。** 强分支读取完整融合条件 H，弱分支读取经 dropout 或高斯噪声扰动的 H。每个去噪步按“强预测 + ω ×（强预测 − 弱预测）”外推；两次计算共享权重。这样只需在验证时选好外推系数和扰动强度。这里的“强、弱”指条件完整程度，不能据此推断视频永远比文本更有决定权。[原文 §III-C、式 13][guide]

### 一个完整例子

作者展示了训练集中未出现的真实棒球视频，先裁成模型需要的片段，再按画面撰写文字描述。以一次投球为例，从输入到输出可以这样读。[真实视频结果与输入说明][realvideo]

1. **只给描述。** 用户写“一个人转身，把球向前投出”。CLIP 提供语义，V 置零，生成器从随机动作噪声开始采样。最终骨架仍可能呈现连贯的转体和伸臂，因为训练时视频曾经监督过相应的动作表示。
2. **再给参考视频。** 图像编码器这次提取真实投球过程的时空特征，DUET 将它送入去噪器。输出仍是生成的三维骨架序列；视频可以使转体、伸臂的动态更接近参考。原文展示了可视化，未给出与投手真实三维轨迹逐帧比较的误差。
3. **换成矛盾指令。** 若画面中投手用右手，提示却明确要求左手，这一例便能检验同一部位上两种条件的控制权。作者真实视频实验里的描述与画面相符，这种冲突情形仍是一个待测问题。[附录 B-C][realvideo]

### 训练与推理

| 阶段 | 更新或使用的模块 | 作者报告的资源 |
|---|---|---|
| 准备动作视频 | 蒙皮、四视角渲染与处理 | 4 张 RTX 4090，整个数据准备流程约 45 天 |
| 适配视频编码器 | 在动作视频上微调预训练的 VideoMAEv2 ViT-G，28 个 epoch，之后冻结并提取特征 | 8 张 A800 80GB，约 1 周 |
| 训练动作 VAE | 单独学习三维动作的潜表示与解码，6,000 个 epoch | 1 张 A800 80GB，约 30 小时 |
| 训练扩散模型 | 使用预提取的视频特征，优化去噪与 DASH 目标，3,000 个 epoch | 2 张 H100 80GB，约 24 小时 |
| 推理 | 无视频时 V 置零；有参考视频时编码视频；去噪后经动作 VAE 解码 | 附录在单张 A100 80GB 上报告批处理平均约 0.092 秒/样本 |

扩散与 VAE 阶段的 batch size 均为 256。作者报告的 21.6M 可训练参数对应后期生成模型训练；953M 参数的视觉编码器在这一阶段已冻结，但此前做过专门微调。0.092 秒是作者配置下的样本均值，论文没有以此验证流式首帧延迟。[正文实验设置][exp] · [视频准备耗时][render] · [推理与参数统计][timing]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

HumanML3D，原文表 1 节选，列出中心值。R@3 是文本与动作匹配的前三检索精度；FID 衡量生成动作与真实动作在评测特征空间中的分布差异；MM Dist 是文本与对应动作的特征距离。清洗会改变评价样本与真实参照分布，比较时应留在同一组内。[原表 1（含不确定度）][t1]

| 数据口径 | 方法与推理输入 | R@3 ↑ | FID ↓ | MM Dist ↓ |
|---|---|---:|---:|---:|
| 原版 | MLD，仅文本 | 0.772 | 0.473 | 3.196 |
| 原版 | MoMask，仅文本 | 0.797 | 0.082 | 3.050 |
| 原版 | MotionDuet，仅文本 | 0.786 | 0.213 | 3.176 |
| 原版 | MotionDuet，文本＋视频 | 0.795 | 0.179 | 3.154 |
| 清洗版 | MLD，仅文本 | 0.734 | 0.396 | 3.156 |
| 清洗版 | MotionDuet，仅文本 | 0.754 | 0.102 | 3.135 |
| 清洗版 | MotionDuet，文本＋视频 | 0.764 | 0.084 | 3.089 |

### 消融实验

原文表 3 在清洗版上逐项加入模块。表中每一行继承上一行的设置。[原表 3][t3]

| 逐步加入的配置 | R@3 ↑ | FID ↓ | MM Dist ↓ |
|---|---:|---:|---:|
| MLD 清洗版基线 | 0.734 | 0.396 | 3.156 |
| 加入视频 | 0.742 | 0.192 | 3.296 |
| 再加入 DUET | 0.755 | 0.101 | 3.087 |
| 再加入 DASH | 0.764 | 0.084 | 3.089 |

**融合方式。** 直接逐元素相加时 FID 为 0.168；只在它上面增加 DMM 得到 0.204。再依次补上 FFT、恒等分支和卷积，FID 为 0.163、0.147、0.101。在这组累加实验里，完整组合表现更好，单独增加掩码的 FID 反而变差。[原表 2][t2]

**视频特征要不要适配。** 原版 HumanML3D 上，直接冻结的 ViT-G 得到 FID 0.238，先在动作视频上微调再使用的 ViT-G 为 0.179。微调的小型 ViT-B 为 0.182，FID 接近，但 R@3 从大模型的 0.795 降到 0.782。[原表 4][t4]

**强弱引导如何影响结果。** 在清洗版和论文列出的设置中，5% dropout、ω = 1.25 得到 FID 0.084、R@3 0.764；常规 CFG、ω = 6.5 得到 0.133 和 0.737。两者的 MM Dist 分别为 3.089 和 3.088，提升集中在部分指标。[原表 5][t5]

### 关键发现

1. **视频的作用可以分两步看。** 在原版数据上，以 MLD 为基线，MotionDuet 在推理时仅用文字，FID 从 0.473 降到 0.213；同一 MotionDuet 再接收视频，进一步降至 0.179。第一段差值反映整套训练与架构的收益，第二段才对应该模型在测试时加参考视频的增量。[原表 1][t1]
2. **视频特征本身和融合方式各有贡献。** 清洗版单加视频时 FID 有改善，但文本匹配距离从 3.156 升至 3.296；加 DUET 后才降到 3.087。这说明更接近动作总体分布与更贴近文字，可以朝不同方向变化。[原表 3][t3]
3. **实拍视频的证据主要来自案例。** 图 4、图 7 展示了投球、挥杆、芭蕾旋转。人可以直观看到生成骨架是否转体或挥臂；主表给出的 FID、R@3 却不能回答“手腕是否在参考视频的同一帧到达同一位置”。原版表中 MoMask 的 FID 0.082 也优于 MotionDuet 双条件的 0.179。[真实视频图 7][realvideo] · [原表 1][t1]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **把“视频教过模型”和“用户给模型看视频”变成两个可测问题。** 表 1 的 † 行保留多模态训练、只在测试时撤掉视频；附录图 6 另做了训练时也撤掉视频的对照，顺带移除依赖视频的 DASH 和 DMM。两组证据回答不同问题，不能把图 6 当成仅改变一个输入开关的实验。[表 1][t1] · [附录 B-B][novideo]
- **既约束特征，又给差异留余地。** DASH 对配对 token 的相似度和两两关系都设容差。动作表示仍须完成去噪与解码任务；训练目标没有要求骨架编码器逐维复制所有视频特征。[原文 DASH 目标][dash]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **渲染视频与实拍素材之间还有距离。** 四视角都由同一段骨架生成，给出了干净的时间配对，但渲染中仍发生了蒙皮错误。真实案例经过选择和裁剪。对于严重遮挡、多人物或大幅相机运动，论文没有提供可分组查阅的跟踪误差。[渲染异常分析][artifacts] · [实拍评估协议][realvideo]
- **模型没有显式的逐关节控制优先级。** DMM 按特征距离融合，Auto Guidance 放大两次预测的差值。如果研究目标是“文字管手势内容，视频只给速度与风格”，还需要在素材、文本互相冲突时分别检查手别、轨迹和时间，才能知道各条件实际管了什么。[DUET][duet] · [自引导][guide]
- **动作分布与物理成功率是不同测量。** 投球或击球图里的骨架协调，不代表球棒碰撞、球的释放时刻或支撑脚接触已受硬约束。论文的定量表使用动作与文本评测特征，未提供上述事件的成功率。[指标定义][metrics] · [定性案例][realvideo]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **MLD** 提供 MotionDuet 的动作 VAE 与潜空间扩散基线。这里改变的是去噪器能接收的视觉条件，以及中间动作特征怎样受视频监督。与原版 MLD 的仅文本结果对照，可以考察在用户无需准备视频时整套方法的收益。[原文方法与基线][denoise] · [主表][t1]
- **MAMM（SIGGRAPH 2025）** 也比较序列内部的相似关系。MAMM 在使用时为每一对输入优化匹配表，再重组给定的源动作；MotionDuet 的 DASH 在训练时利用已配对的视频和骨架，推理时由扩散模型从噪声生成。两篇都有“对齐结构”，但真正提供动作内容的环节不同。[站内 MAMM 解读](/blog/siggraph2025-mamm/) · [DASH][dash]
- **ViMoGen-light（ICLR 2026）** 也把部分视觉知识留在训练阶段。它用教师产生的动作样本训练轻量学生；MotionDuet 比较视频编码器和动作去噪器的中间特征，并额外保留测试时读取参考视频的路径。[站内 ViMoGen 解读](/blog/iclr2026-vimogen/) · [MotionDuet 原文][method]
- **对可控生成的启发。** 用同一个投球描述配三种输入：不提供视频、提供语义一致的视频、提供左右手相反的视频。分别看文本匹配、阶段时序与投掷手轨迹，才能把“训练得更好”“使用了参考”“解决了冲突”拆开。这是从本文延伸的实验设计，原表覆盖了前两种输入。[原表 1][t1] · [真实视频设置][realvideo]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[CVPR 2026 Findings 正式记录][venue] · [会议正文 PDF][pdf] · [会议补充材料][supp] · [arXiv HTML 全文与附录][html]

</div>

[venue]: https://openaccess.thecvf.com/content/CVPR2026F/html/Zhang_MotionDuet_Dual-Conditioned_3D_Human_Motion_Generation_with_Video-Regularized_Text_Learning_CVPRF_2026_paper.html
[pdf]: https://openaccess.thecvf.com/content/CVPR2026F/papers/Zhang_MotionDuet_Dual-Conditioned_3D_Human_Motion_Generation_with_Video-Regularized_Text_Learning_CVPRF_2026_paper.pdf
[supp]: https://openaccess.thecvf.com/content/CVPR2026F/supplemental/Zhang_MotionDuet_Dual-Conditioned_3D_CVPRF_2026_supplemental.pdf
[abs]: https://arxiv.org/abs/2511.18209
[html]: https://arxiv.org/html/2511.18209v3
[intro]: https://arxiv.org/html/2511.18209v3#S1
[overview]: https://arxiv.org/html/2511.18209v3#S0.F1
[fig2]: https://arxiv.org/html/2511.18209v3#S2.F2
[method]: https://arxiv.org/html/2511.18209v3#S3
[duet]: https://arxiv.org/html/2511.18209v3#S3.SS2
[guide]: https://arxiv.org/html/2511.18209v3#S3.SS3
[denoise]: https://arxiv.org/html/2511.18209v3#S3.SS4.SSS1
[dash]: https://arxiv.org/html/2511.18209v3#S3.SS4.SSS2
[fig3]: https://arxiv.org/html/2511.18209v3#S3.F3
[t1]: https://arxiv.org/html/2511.18209v3#S3.T1
[exp]: https://arxiv.org/html/2511.18209v3#S4
[fig4]: https://arxiv.org/html/2511.18209v3#S4.F4
[t2]: https://arxiv.org/html/2511.18209v3#S4.T2
[t3]: https://arxiv.org/html/2511.18209v3#S4.T3
[t4]: https://arxiv.org/html/2511.18209v3#S4.T4
[t5]: https://arxiv.org/html/2511.18209v3#S4.T5
[metrics]: https://arxiv.org/html/2511.18209v3#A1.SS1
[novideo]: https://arxiv.org/html/2511.18209v3#A2.SS2
[realvideo]: https://arxiv.org/html/2511.18209v3#A2.SS3
[filter]: https://arxiv.org/html/2511.18209v3#A3.SS4
[timing]: https://arxiv.org/html/2511.18209v3#A4.SS7
[repr]: https://arxiv.org/html/2511.18209v3#A5.SS1
[render]: https://arxiv.org/html/2511.18209v3#A5.SS2
[artifacts]: https://arxiv.org/html/2511.18209v3#A5.SS3
