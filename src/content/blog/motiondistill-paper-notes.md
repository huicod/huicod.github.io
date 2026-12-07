---
title: "[ECCV2024 Workshop] MotionDistill：视频扩散模型能教会三维人体怎样动吗？"
description: "解读 Towards Motion from Video Diffusion Models。用跑步、出拳与侧手翻拆解 PoseField、SMPL-X 和视频分数蒸馏，解释为什么绕开人体模型后，出拳仍会退化为近乎静止的姿势。"
pubDate: "2026-12-07T15:48:00+08:00"
badge: "Paper"
tags: ["MotionDistill", "Towards Motion from Video Diffusion Models", "ECCV 2024 Workshop", "文本生成动作", "视频扩散", "Score Distillation Sampling", "PoseField", "SMPL-X", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML 全文][html] · [原文 PDF][pdf] · [播放作者的 38 秒演示](#motiondistill-video) · [会议论文集][venue]

<details class="paper-meta"><summary>论文信息 · ECCV 2024 Workshop on Foundation Models for 3D Humans</summary>

*Towards Motion from Video Diffusion Models*，方法名 **MotionDistill**。作者为 Paul Janson、Tiberiu Popa 和 Eugene Belilovsky，来自 Concordia University 与 Mila。论文被 ECCV 2024 的 Foundation Models for 3D Humans 工作坊收录，Springer 于 2025 年 5 月 12 日上线论文集章节，第 415–426 页。本文依据 arXiv v1 正文、作者 PDF 与演示，按原文的图 1–4 编号。[作者页面][author] · [arXiv 记录][abs] · [正式出版记录][venue]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

MotionDistill 让一个可动的三维人体反复「演给」冻结的视频扩散模型看，再用模型给出的去噪梯度调整关节。这样能从「跑步」得到可辨认的跑姿。但把提示换成「出拳」，角色会摆出架势，双手却很少动。这个差别说明，教会角色摆出一个像样的姿势，和教会它完成一段动作，需要不同的证据。[图 1][fig1] · [图 3 与正文观察][main]

<figure class="paper-figure"><a href="/paper-notes/motiondistill/figure-3-results.png"><img loading="lazy" src="/paper-notes/motiondistill/figure-3-results.png" width="1338" height="708" alt="原图 3 的三排连续姿势。第一排迈步，第二排双手大部分时间停留在身前，第三排身体扭曲，未形成侧手翻。" /></a><figcaption>作者原图 3。沿每一排从左往右看，尤其留意第二排手相对躯干的位移。下排展示侧手翻的失败结果。图片来自 Paul Janson、Tiberiu Popa 和 Eugene Belilovsky 的 <a href="https://arxiv.org/html/2411.12831v1#S5.F3">arXiv v1 原图</a>，按 <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> 原样转载。</figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　文本到三维动作模型通常从带描述的动作捕捉序列学习。文本到视频模型则从更丰富的视频中学习人和物怎样变化。后者已经能画出跑步的人，作者想知道其中的运动知识能否用来驱动有骨架的角色。[引言][intro]

**现有痛点**　一帧屈肘握拳的画面很容易让人联想到拳击。可动画需要手真正离开身体、发生明显位移，再进入下一个姿态。模型对单帧外观的偏好，可能让序列停在一个符合文字印象的姿势上。[图 3][fig3] · [图 4][fig4]

**核心矛盾**　视频扩散模型在图像或视频的潜在空间里预测噪声，动画师要的是三维关节随时间的旋转。文本条件下的去噪信号，怎样才能告诉三维人体该改变哪个关节、哪一帧？[背景与式 3][background]

**本文目标**　给定一条动作描述，为同一个 SMPL-X 人体寻找一段逐帧身体姿态。通过走、跑、出拳和侧手翻，观察当时公开的视频模型能提供多强的三维动作监督。[任务定义][method] · [实验][main]

**切入角度**　先让可微分的人体模型生成候选动作，再把它渲染成视频。渲染把三维旋转变成二维可见结果，同时保留了从画面反向更新关节的路径。[原图 2][fig2]

**核心 idea**　用视频的分数蒸馏采样（SDS）给整段动作提供更新方向，用图像 SDS 补充逐帧外观信号，再用相邻姿态的平滑约束稳定序列。对每条提示分别优化一个表示该段动作的小网络 PoseField。[方法 §4.1–4.2][pose]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

给定「一个人在跑步」，PoseField 先按帧号给出候选的身体关节旋转。SMPL-X 把关节旋转变成网格，可微渲染器从采样的视角将这段动作拍成视频。扩散模型读取加噪后的渲染和文字，给出调整方向；梯度沿着渲染器和人体模型传回 PoseField。每轮优化都重复这两步。优化结束后，只需依次查询 PoseField 就能得到这段三维身体动画。[论文图 2][fig2] · [§4][method]

<figure class="paper-figure"><a href="/paper-notes/motiondistill/architecture.svg"><img loading="lazy" src="/paper-notes/motiondistill/architecture.svg" alt="MotionDistill 中文架构图。从帧号经 PoseField、SMPL-X 和可微渲染器得到候选视频；视频与逐帧图像 SDS 以及姿态平滑约束更新 PoseField；最后按帧读取身体关节旋转与动画。" /></a><figcaption>依据论文图 2 与 §4–5 重绘，可点击放大。先从帧号读到渲染视频，再沿梯度回到 PoseField。视频扩散模型在每一轮提供监督，正文里负责保存这段动作的是 PoseField。<a href="https://arxiv.org/html/2411.12831v1#S3.F2">对照原图</a></figcaption></figure>

### 关键设计

1. **用帧号查询关节旋转。** PoseField 是有两个隐藏层的 MLP。输入是带位置编码的动作帧号，输出是该帧 21 个主要身体关节的旋转参数。各帧共享同一组网络权重。SMPL-X 的体形、面部表情、下颌和手指等参数保持固定，最终网格有 10,475 个顶点。因此，看见手在画面里移动，首先应理解成手臂带来的位移。[背景 §3][background] · [PoseField 定义][method]
2. **从不同角度检查同一段三维动作。** 作者在人体周围的圆形轨迹上采样相机位置，用预设纹理渲染同一视角下的多帧，再组成一个短视频。不同视角共享同一组关节参数，这使另一个视角看到的不合理姿势也能影响优化。实验使用 nvdiffrast，使渲染结果对人体姿态可求导。[§4.1][pose] · [实现设置][main]
3. **让去噪误差穿过画面，回到骨架。** 把渲染视频编码为潜变量，选一个扩散噪声水平，加入一份已知噪声。视频模型在动作文字的条件下预测噪声。SDS 利用「预测噪声与实际加入噪声之差」构造梯度，再经视频编码、渲染和蒙皮回传。这里有两个不同的时间量：帧号决定角色演到第几帧，噪声水平决定扩散模型在多大扰动下评价这段渲染。[式 3–4][sds]
4. **整段视频、单帧图像、相邻姿态各管一件事。** 视频 SDS 可以利用跨帧变化；另一路 Stable Diffusion 把这些帧视为一批图片，给出逐帧外观的梯度。姿态平滑项直接抑制相邻帧的突变。原文式 5 省略了差值具体取何种范数，作者也未分别量化三者的贡献，因此无法把某个成功或失败案例单独归因于平滑项。[§4.2、式 5][sds] · [实验设计][main]

### 一个完整例子

以作者的**跑步**为例。先按目标动作的平均姿势初始化 PoseField，向它查询 10 个帧号，得到 10 组身体姿态。用这些姿态驱动同一人体，从一个视角渲染成片段，再将片段与「跑步」文本交给 SDS。经过多轮更新，读出同一段三维序列，就能换相机查看摆臂、屈膝和跨步是否配合。补充视频约第 10 秒给出四视角慢放。换成「出拳」后，可以用完全相同的读法检查手有没有离开防守姿势。约第 30 秒的失败片段展示了两者的差别。[图 1][fig1] · [作者补充视频][video]

### 训练与推理

这里开销最大的一步是**为当前提示拟合一段动画**。PoseField 的输入只有帧号，文字进入冻结的扩散模型；换一条提示，需要重新优化对应动作。论文披露如下设置。[§4][method] · [§5 实现细节][main]

| 项目 | 作者报告的设置 | 阅读时要区分的量 |
| --- | --- | --- |
| 动作长度 | 10 帧 | 对应一次优化的一段动作 |
| 优化器 | Adam，学习率 0.0005，10,000 次迭代 | 这些迭代用于拟合该段动作 |
| 文字引导 | CFG 系数 100 | 论文未提供强度扫描 |
| 损失权重 | 视频 SDS 与平滑项均为 0.001 | 未单列图像 SDS 权重的实验对照 |
| 硬件 | NVIDIA A6000 | 未披露每段耗时或总 GPU 小时 |
| 姿态初始化和范围 | 目标动作的平均姿势，按目标姿态参数的三倍标准差限制输出范围 | 论文未交代如何仅凭一条新文字取得这些统计量 |

最后一行直接影响对方法的判断。复现新动作时，需要知道平均姿态及各参数可变化的范围。它们是优化开始前已经给定的信息，不能把结果全部归功于视频教师从文字里提供的知识。[原文实现细节][main]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

原文以连续帧和视频作定性比较，没有报告样本成功率、关节误差或文本检索分数。下表根据原图 1、3 和 §5 整理；完整系统使用图注中引为文献 [8] 的 VideoCrafter2。[图 1][fig1] · [图 3][fig3] · [论文结论的版本说明][conclusion]

| 输入动作 | 三维动画中观察到什么 | 作者如何判断 |
| --- | --- | --- |
| 跑步 | 多个时刻呈现出可辨认的跑步姿态；补充视频可换视角看同一次执行 | 较成功 |
| 步行 | 双腿的前后关系随时间变化，能辨认出迈步 | 较成功 |
| 出拳 | 身体摆出近似防守的姿势，手部位移很小 | 部分失败 |
| 侧手翻 | 人体弯曲，连续帧没有形成可辨认的侧手翻姿态和过程 | 明显失败 |

<figure id="motiondistill-video" class="paper-figure"><video controls playsinline preload="none" width="960" height="540" style="display:block;width:100%;height:auto;aspect-ratio:16/9;background:#171717" aria-label="MotionDistill 作者补充视频，展示多视角跑步、步行、出拳失败和视频模型对照"><source src="https://raw.githubusercontent.com/Pauljanson002/human-eccv/e019e3336ab31900d61711b1dd8718039dbadd77/video.mp4" type="video/mp4" /><a href="https://raw.githubusercontent.com/Pauljanson002/human-eccv/e019e3336ab31900d61711b1dd8718039dbadd77/video.mp4">打开作者 MP4</a></video><figcaption>作者公开的补充视频。约 10 秒看多视角跑步，15 秒看步行，30 秒看出拳失败，35 秒看三种视频模型的跑步对照。<a href="https://github.com/Pauljanson002/human-eccv/blob/e019e3336ab31900d61711b1dd8718039dbadd77/video.mp4">作者仓库</a> · <a href="https://raw.githubusercontent.com/Pauljanson002/human-eccv/e019e3336ab31900d61711b1dd8718039dbadd77/video.mp4">原始 MP4</a></figcaption></figure>

### 消融实验

**解除人体表示的约束。** 作者先渲染初始动作，再将其编码为视频潜变量 *Z*。这一次截断通往 PoseField 的梯度，直接调整 *Z*。这样做让视频拥有更大的变化自由度，也把输出换成了视频。原图 4 的六组结果来自三种视频模型与两条提示；它们不能当作六段三维关节动画的对比。[图 4 与消融说明][fig4]

| 图 4 的比较 | 作者观察到的变化 |
| --- | --- |
| 同一模型，跑步与出拳 | 三个模型生成的出拳片段均缺少明显的跨帧变化。总体上跑步更自然。 |
| 同是跑步，换视频模型 | ModelScope 的跑步帧之间仍很相似。作者在这组展示中认为 VideoCrafter2 比 ModelScope、ZeroScope 更自然。 |
| 完整系统与自由视频潜变量 | 完整系统的手移动不足；绕开人体模型后，视频里的出拳仍不充分。去掉人体参数化这一处限制，并未消除失败。 |

该对照缩小了可能原因的范围。人体表示很难独自解释这个现象，因为自由视频潜变量也出现了它。两条路径都依赖视频模型和 SDS，因此这项消融还无法区分究竟是教师没提供足够强的动态信号，还是 SDS 没能把信号转成合适的变化。[§5 消融][main]

### 关键发现

1. **静态外观与动态完成度可以分开读。** 出拳示例中，即使一帧画面足以让人猜中动作类别，整段仍可能缺少手臂运动。仅看单张图与文字是否相符，会高估生成质量。[图 3][fig3]
2. **视频先验能提供一部分可用于三维骨架的信号。** 跑、走的例子证明，通过渲染传回梯度这条路径能工作。四个提示和短片段尚不足以推断对新动作的总体成功率。[实验][main] · [补充视频][video]
3. **动作在训练视频中是否少见，仍是解释性假设。** 作者推测数据分布可能偏向常见活动；文中没有给出三位教师训练集里的动作计数，也未固定动作难度后单独改变出现频率。[实验与讨论][main] · [结论][conclusion]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **渲染承担了跨表示的连接。** 视频模型从渲染中提供梯度，动画最终保存在可逐帧查询的关节旋转里。因此看正面和侧面时，读者观察的是同一个三维动作。这一点比仅生成一段看似合理的单目视频更容易检验。[原图 2][fig2] · [四视角演示][video]
- **失败片段本身有诊断价值。** 固定提示与 SDS，再放开被优化的变量，可以直接追问「人体是被表示限制住了，还是教师本身也给不出足够明显的运动」。这个实验比只换一个更大的视频模型更能定位问题。[原图 4][fig4]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **全新提示还缺一个启动条件。** 实验用了目标动作的姿态统计。若要检验纯文本条件下的泛化，值得固定同一个中性初姿和同一套通用范围，再重新比较这四类动作；这是由论文设置引出的后续实验。[§5][main]
- **十帧的证据覆盖不了长程协调。** 侧手翻涉及身体朝向变化、手掌支撑和接触切换。本文没有报告接触时刻、根轨迹或物理稳定性指标。多个视角有助于发现形态问题，但无法代替三维运动和接触的测量。[图 3][fig3] · [§5][main]
- **复现材料只覆盖演示。** 核对至 2026 年 12 月 7 日，作者给出的仓库固定版本只有补充视频。可检查约 38 秒的公开结果，尚无法据作者的训练脚本复算图 3 或比较不同随机种子。[作者仓库文件清单][repo]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **DreamFusion（ICLR 2023）** 用预训练图像扩散模型的 SDS 优化三维表示。MotionDistill 沿用了「先渲染，再以去噪梯度反向更新」的路线，把优化量换成随时间变化的人体关节旋转。[DreamFusion 项目][dreamfusion] · [MotionDistill 式 3–4][sds]
- **Text-to-4D Dynamic Scene Generation（NeurIPS 2023）** 研究怎样从视频教师获取时序监督。MotionDistill 在 §4.2 明确沿用其时序 SDS 思想，并用 SMPL-X 将输出限制在人形网格上，使关节运动可以直接读出。[原论文][text4d] · [MotionDistill §4.2][sds]
- **ViMoGen（ICLR 2026）** 同样借助视频先验扩展文本到动作的能力，但它训练的是可重复调用的动作生成器。对读时可以比较两种成本：MotionDistill 为一个提示反复更新当前动画，ViMoGen 把视频与动捕提供的监督用于训练跨提示复用的模型。[ViMoGen 站内解读](/blog/iclr2026-vimogen/) · [ViMoGen 作者项目][vimogen]
- **启发。** 如果想验证「视频模型是否学会某种人体运动」，除了看动作能否被认出来，还可以要求它在可检查的部位产生正确的时序变化。步行可以看交替迈步，出拳可以看手相对躯干的位移，侧手翻可以看朝向与支撑的先后。后面这些是从失败例子推导出的评价方式。[图 3][fig3]

<span id="reading-8" class="reading-anchor"></span>

## 来源

正文、公式及实验依据 2024 年 11 月 19 日的 arXiv v1 与作者公开 PDF；出版年份依据 Springer 论文集。方法图为本站重绘，定性结果图保留原作者署名。文中结果取自论文与演示，本次未重新运行优化。[HTML 全文][html] · [作者 PDF][authorpdf] · [出版记录][venue] · [作者主页][author] · [补充视频][video]

</div>

[html]: https://arxiv.org/html/2411.12831v1
[pdf]: https://arxiv.org/pdf/2411.12831v1
[abs]: https://arxiv.org/abs/2411.12831
[author]: https://pauljanson002.github.io/publication/toward-motion/
[authorpdf]: https://pauljanson002.github.io/uploads/towards_motion.pdf
[venue]: https://link.springer.com/chapter/10.1007/978-3-031-92591-7_27
[repo]: https://github.com/Pauljanson002/human-eccv/tree/e019e3336ab31900d61711b1dd8718039dbadd77
[video]: https://github.com/Pauljanson002/human-eccv/blob/e019e3336ab31900d61711b1dd8718039dbadd77/video.mp4
[intro]: https://arxiv.org/html/2411.12831v1#S1
[fig1]: https://arxiv.org/html/2411.12831v1#S1.F1
[background]: https://arxiv.org/html/2411.12831v1#S3
[fig2]: https://arxiv.org/html/2411.12831v1#S3.F2
[method]: https://arxiv.org/html/2411.12831v1#S4
[pose]: https://arxiv.org/html/2411.12831v1#S4.SS1
[sds]: https://arxiv.org/html/2411.12831v1#S4.SS2
[main]: https://arxiv.org/html/2411.12831v1#S5
[fig3]: https://arxiv.org/html/2411.12831v1#S5.F3
[fig4]: https://arxiv.org/html/2411.12831v1#S5.F4
[conclusion]: https://arxiv.org/html/2411.12831v1#S6
[dreamfusion]: https://dreamfusion3d.github.io/
[text4d]: https://arxiv.org/abs/2301.11280
[vimogen]: https://motrixlab.github.io/2026_iclr_vimogen/
