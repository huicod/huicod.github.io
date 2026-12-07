---
title: "[CVPR2026] FlowMotion：视频还很模糊时，能不能先把运动迁过来？"
description: "解读 FlowMotion: Training-Free Flow Guidance for Video Motion Transfer。解释 Wan 早期潜变量预测、全局与帧间差分对齐、速度正则化，以及为何推理仍有优化却只需 19.3 GB 显存。"
pubDate: "2026-12-07T17:03:00+08:00"
badge: "Paper"
tags: ["FlowMotion", "Training-Free Flow Guidance for Video Motion Transfer", "CVPR 2026", "视频运动迁移", "Wan", "Flow Matching", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML][html] · [CVPR 原文 PDF][pdf] · [原文生成对照图][results] · [作者代码与输入示例][repo]

<details class="paper-meta"><summary>论文信息 · CVPR 2026</summary>

<em>FlowMotion: Training-Free Flow Guidance for Video Motion Transfer</em>，作者为 Zhen Wang、Youcan Xu、Jun Xiao、Long Chen，来自香港科技大学与浙江大学。研究任务为参考视频驱动的文本到视频生成。本文依据 CVPR 2026 论文、arXiv v2 附录和作者公开的 Wan2.1 推理脚本。[会议页面][venue] · [代码][repo]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

FlowMotion 在视频还没完全生成时，先问模型「照现在的方向走下去，最后这段视频大约是什么样？」它让源片和目标片的这种**早期预测**在整体布局和帧间变化上接近，再让文字继续决定画面细节。引导时只更新正在生成的视频潜变量，Wan 的权重始终冻结。[机制图 4][fig4] · [推理伪代码][algo]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　参考视频能示范一条主体轨迹或一次运镜。已有方法会训练专用适配器，或从冻结的文生视频模型内部抽取注意力、特征图，在推理时对齐运动。[引言][intro]

**现有痛点**　对中间注意力施加损失，通常要保存深层网络的中间结果以便反传。即使模型不更新权重，也可能需要几十 GB 额外显存；换一套网络时，还要重新确定去哪里取特征。[附录 B 的计算图][memory]

**核心矛盾**　希望让新主体沿源主体的路线移动，又要给文本留出换形状、换背景的自由。如果追得太紧，熊可能继承原演员的轮廓；追得太松，轨迹又会走样。[附录 C 的对照][variant] · [失败案例][fail]

**本文目标**　直接用流匹配视频模型已经输出的量做运动引导，使测试时优化的显存接近普通推理，并支持用新文本描述目标主体和场景。[§3.2–3.3][motivation]

**切入角度**　作者把 Wan 在不同采样时刻对「干净视频」的一步预测分别解码。在其 50 步案例里，前几步已经能看见总体位置与运镜方向，约到第 10 步，部分肢体运动也逐渐出现。后期才更充分地补纹理。由此可以在外观定型前施加参考约束。[原图 3][fig3]

**核心 idea**　分别得到源片与目标片的干净潜变量预测，对齐整体，也对齐各帧的变化；再约束目标采样方向，降低强拉两段视频造成的不稳定。[原图 4 与式 4–9][fig4]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

源分支把参考视频编码、加噪，在空提示下预测一个干净潜变量；目标分支从噪声和新提示出发，在同一噪声水平上也预测一个干净潜变量。在采样早期，两边比较预测并更新目标潜变量；后期继续常规采样，最终经视频解码器得到像素视频。[§3][method] · [附录 D][pipeline]

<figure class="paper-figure"><a href="/paper-notes/flowmotion/architecture.svg"><img src="/paper-notes/flowmotion/architecture.svg" width="780" height="730" alt="参考和目标各预测干净视频潜变量；用整体及帧差误差更新目标潜变量，速度预测在反向传播时视作常量。" /></a><figcaption>本站根据论文图 4 与附录算法 1 绘制。左列提供参考，右列由文字生成，中间两种损失只优化右列的目标潜变量。图中的「速度」指采样过程中潜变量的变化方向。<a href="/paper-notes/flowmotion/architecture.svg">打开大图</a></figcaption></figure>

### 关键设计

1. **把当前速度外推，获得能比较的干净视频预测。** 论文约定 <i>t = 1</i> 为噪声端，<i>t = 0</i> 为干净端。模型在当前 <i>zₜ</i> 给出速度 <i>vₜ</i>，沿这一方向作一次外推，得到 <i>ẑ₀(t) = zₜ − t vₜ</i>。参考路从源视频的干净潜变量出发，直接线性混入随机噪声，再用空提示求预测；这样便能和目标路在同一时刻比较，也省去逐步反演参考视频。[式 2–3][motivation]
2. **同时看整段特征和帧间变化。** 全局项 LA 比较两段预测潜变量的均方差，负责粗略空间布局。差分项 DA 比较帧与帧的特征变化，使持续不变的外观较少影响这部分误差。论文给出的帧对张量形状为 <i>F × (F−1) × H × W × C</i>，默认 LA 与 DA 权重比为 4∶1。公开脚本计算绝对差，除逐帧对其他帧外，还额外堆叠了相邻帧差分。这条路线不需要先识别「哪个像素是手腕」。[式 4–5][guidance] · [差分实现][diffcode]
3. **截断速度预测的梯度，把显存留给视频。** 求引导损失时，本次网络前向给出的速度被当作常量；从 <i>ẑ₀</i> 回到 <i>zₜ</i> 仍有一条直接路径。这意味着 Adam 仍能改目标视频，反向传播却不必穿过 Wan 内部各层。更新后会再次用冻结的网络评估速度，推进采样。这是显存下降的直接原因。[附录 B][memory] · [公开推理脚本][src]
4. **抑制突然转向，防止过度拟合源片。** 用初始噪声到当前潜变量的位移除以经过的采样时间，得到平均流方向。把当前速度分解为平行和正交两项，前者保留，后者默认乘 0.1，再据此预测干净潜变量。首次采样尚无历史方向，脚本从后续步才做该分解。这里限制的是生成过程中潜空间的转向，不是给画面中人的速度设上限。[式 6–9][velocity] · [速度分解与应用][src]

### 一个完整例子

作者仓库给出的示例把一段公交车行驶视频与目标提示「一条黑鲨游过清澈的海水」配对。先看公交车占据画面的哪片区域、该区域随帧怎样移动，再看目标视频早期预测中，鲨鱼所在区域是否沿相近方向变化。全局项约束大致布局，帧差项要求连续变化也接近。假设某个潜通道在两帧间从 2 变成 5，目标从 8 变成 9，两段绝对变化是 3 和 1，即使颜色完全不同，变化项仍会产生误差。这两个数是教学示意；真实计算使用整幅多通道潜特征。[作者示例][repo] · [特征差分实现][diffcode]

这也暴露了控制的边界：公交车和鲨鱼都可以向前行进，但公交车没有鱼尾，源片并未规定鱼尾怎样摆动。具体如何摆尾仍交给文字条件与 Wan 的视频先验。若直接改用干净的源潜变量，运动约束更强，原物体的轮廓也更容易泄漏。[附录 C][variant]

### 训练与推理

论文验证了预训练的 Wan2.1-1.3B 与 Wan2.2-5B；主对比使用前者。默认 50 步，前 10 步引导，每步 3 次 Adam 更新、学习率 0.003，目标文本引导系数为 6。附录说明部分困难动作的定性示例改用干净源潜变量。另有单卡 RTX 3090 运行入口；下表的计时和显存均来自论文的 **NVIDIA H20-95G** 测量。[§4.1 与实验协议][setup] · [附录 E][appendix] · [作者代码][repo]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

50 个参考片来自 MTBench 等来源，覆盖主体与相机运动，每段为 49 帧、480 × 720，配三条目标提示。TS 是帧与文本的 CLIP 相似度，MF 是源与目标运动轨迹的整体相似度，TC 是相邻帧 CLIP 特征的一致性。表 1 节选保留了各行的主干；各方法使用各自实现和主干，因此整表衡量的是端到端系统。[实验设置][setup] · [主表 1][t1]

| 方法与主干 | TS ↑ | MF ↑ | TC ↑ | 每片另行训练 / 推理（秒）↓ | 显存 GB ↓ |
| --- | ---: | ---: | ---: | ---: | ---: |
| MotionInversion · ZeroScope 0.7B | 0.328 | 0.839 | 0.970 | 1170 / 115 | 24.0 |
| DeT · CogVideoX 2B | 0.340 | 0.812 | 0.980 | 2760 / 133 | 20.0 |
| MotionClone · AnimateDiff 1.3B | 0.332 | 0.786 | 0.940 | — / 804 | 51.5 |
| DiTFlow · CogVideoX 2B | **0.350** | 0.691 | 0.983 | — / 349 | 63.5 |
| **FlowMotion · Wan2.1 1.3B** | 0.347 | **0.850** | **0.986** | — / 213 | **19.3** |

### 消融实验

表 3 移除组成项；表 4 另在**同一个 Wan2.1-1.3B** 上改变引导取值位置。前者回答什么影响画质和运动，后者更适合判断省显存的来源。[原表 3][t3] · [原表 4][t4]

| 配置 | TS ↑ | MF ↑ | TC ↑ |
| --- | ---: | ---: | ---: |
| 去掉帧差对齐 DA | 0.341 | 0.842 | 0.981 |
| 去掉速度正则 VR | 0.313 | 0.809 | 0.968 |
| 完整方法 | **0.347** | **0.850** | **0.986** |

| 同主干的显存测试 | 原生推理 | 干净潜变量预测引导 | 速度输出引导 | 注意力图或内部特征引导 |
| --- | ---: | ---: | ---: | --- |
| 显存（GB）↓ | 17.7 | 19.3 | 93.1 | 超出测试显存 |

### 关键发现

- **省显存的证据来自同主干实验。** 在相同的 Wan 上，从 17.7 GB 到 19.3 GB 仅增加 1.6 GB；若直接拿速度输出算损失，再穿过网络反传，则需要 93.1 GB。主表中和 DiTFlow 的差距还包含主干与实现差异。[表 4][t4]
- **运动分数高也可能意味着外观被参考片带偏。** 在附录的 15 段子集上，改用干净源潜变量，MF 从 0.854 升至 0.907，TS 却从 0.341 降至 0.331。作者展示了目标形状更像源片的情况，解释了为何主设置采用早期预测。[表 10][t10] · [对照图 11][variant]
- **人工评分支持整体偏好，不能验证每个部位的轨迹。** 20 位参与者给出 1–5 分评价，FlowMotion 的整体均分为 4.446，DeT 为 3.465。这个问题衡量观看者对生成片的评价，精确的三维关节误差没有纳入协议。[原表 2][t2]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **运动控制信号可以从采样器输出取得。** 对照 DiTFlow，前者要读内部 Q/K 并找到图块的对应坐标，FlowMotion 只要当前潜变量和模型给出的速度就能构造损失。后者节省中间激活，也放弃了可逐点检查的匹配图。[附录 B][memory] · [DiTFlow 解读](/blog/cvpr2025-ditflow/)
- **引导时机本身就是外观和运动之间的调节手段。** 在相同 15 段子集，将早期引导从 5 步增到 15 步，MF 从 0.708 升至 0.888，TS 从 0.353 降至 0.325。改变一个采样设置，就能看到两项目标如何相互牵制。[附录表 8][t8]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- 作者展示了霹雳舞翻转时手脚形状出错、主体运动与镜头运动叠加时跳跃位置出错的例子。粗略时间变化相似，仍可能对应错误的身体姿势。[附录 I、图 13][fail]
- 多个主体共存时，全局损失缺少「这段运动归谁」的信息。三只老虎的例子里，大主体保留较好，小主体更难跟随；更拥挤时连人数也可能变化。文中提出用分区或掩码作为未来方向。[附录 I][fail]
- 将海鸟换成猴子时，既可解释为沿原轨迹移动，也可解释为模仿翅膀动作。原方法没有逐部位或逐时段的优先规则。对需要指定「只迁移路线」的应用，这个选择仍需额外约束。[失败分析][fail]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **DiTFlow** 同样冻结生成器并在推理时做优化，匹配的是跨帧图块位移；FlowMotion 关注全视频潜变量及其变化。阅读两篇时可分别检查目标片的某块去了哪里，以及整体运动是否与参考一致。[DiTFlow 原文](https://arxiv.org/html/2412.07776v2)
- **FlexiMMT** 面向一张多主体目标图像与多段参考，显式提供分配运动的方式。FlowMotion 的拥挤场景失败例给出了一个具体理由：即使全场的运动都提取到了，仍需决定每个主体应当接收哪部分。[FlexiMMT 论文](https://arxiv.org/abs/2603.01000) · [本文失败例][fail]
- **Motion4Motion** 提供主体锚点及像素轨迹，适合观察跨形态时哪一部分跟随源主体。把同一段源片交给潜变量引导和显式轨迹系统，并分别检查路线、肢体以及外观泄漏，是值得做的对照；本论文没有报告此实验。[本站 Motion4Motion 解读](/blog/siggraph2026-motion4motion/)

<span id="reading-8" class="reading-anchor"></span>

## 来源

[CVPR 正式论文][venue] · [含附录的 arXiv HTML][html] · [作者仓库、样例和生成入口][repo] · [本文核对的脚本版本][src]。表中均为作者报告值，本次核对了公式与脚本，未运行模型复测。

</div>

[html]: https://arxiv.org/html/2603.06289v2
[pdf]: https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_FlowMotion_Training-Free_Flow_Guidance_for_Video_Motion_Transfer_CVPR_2026_paper.pdf
[venue]: https://openaccess.thecvf.com/content/CVPR2026/html/Wang_FlowMotion_Training-Free_Flow_Guidance_for_Video_Motion_Transfer_CVPR_2026_paper.html
[repo]: https://github.com/HKUST-LongGroup/FlowMotion
[src]: https://github.com/HKUST-LongGroup/FlowMotion/blob/f5b4dcfc2ac00d21c05e2290111dde468ddb1d9d/run.py
[diffcode]: https://github.com/HKUST-LongGroup/FlowMotion/blob/f5b4dcfc2ac00d21c05e2290111dde468ddb1d9d/run.py#L118-L139
[intro]: https://arxiv.org/html/2603.06289v2#S1
[method]: https://arxiv.org/html/2603.06289v2#S3
[motivation]: https://arxiv.org/html/2603.06289v2#S3.SS2
[guidance]: https://arxiv.org/html/2603.06289v2#S3.SS3
[velocity]: https://arxiv.org/html/2603.06289v2#S3.SS4
[fig3]: https://arxiv.org/html/2603.06289v2#S3.F3
[fig4]: https://arxiv.org/html/2603.06289v2#S3.F4
[results]: https://arxiv.org/html/2603.06289v2#S4.F5
[setup]: https://arxiv.org/html/2603.06289v2#S4.SS1
[t1]: https://arxiv.org/html/2603.06289v2#S4.T1
[t2]: https://arxiv.org/html/2603.06289v2#S4.T2
[t3]: https://arxiv.org/html/2603.06289v2#S4.T3
[t4]: https://arxiv.org/html/2603.06289v2#S4.T4
[memory]: https://arxiv.org/html/2603.06289v2#A2
[variant]: https://arxiv.org/html/2603.06289v2#A2.F11
[pipeline]: https://arxiv.org/html/2603.06289v2#A4
[algo]: https://arxiv.org/html/2603.06289v2#alg1
[appendix]: https://arxiv.org/html/2603.06289v2#A5
[t8]: https://arxiv.org/html/2603.06289v2#A7.T8
[t10]: https://arxiv.org/html/2603.06289v2#A7.T10
[fail]: https://arxiv.org/html/2603.06289v2#A9
