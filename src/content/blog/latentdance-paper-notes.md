---
title: "[SIGGRAPHAsia2026] LatentDance：让角色自己的外观特征沿骨架移动"
description: "从抬起的手腕和没有骨架标注的尾巴，理解 LatentDance 如何把首帧外观放到后续姿态上、补全遮挡，并在视频扩散过程中维持身份。对照两套基准、三项模块消融和跨身份实验。"
pubDate: "2026-11-30T16:55:00+08:00"
badge: "Paper"
tags: ["LatentDance", "SIGGRAPH Asia 2026", "角色动画", "姿态驱动视频", "外观一致性", "关键点", "视频扩散", "Flow Matching", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />

<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[英文全文 HTML（可翻译）][reader] · [作者 PDF（含附录）][pdf] · [项目与对照视频][project] · [推理代码][code] · [模型权重][models]

<details class="paper-meta" open><summary>论文信息与阅读范围 · SIGGRAPH Asia 2026</summary>

*LatentDance: Towards Realistic and Dynamic Character Animation via Identity-Aware Motion Representation*，作者为 Yixin Yang、Yeying Jin、Jiawei Zhang、Long Sun、Xu Cheng、Jinshan Pan，前两位共同一作。ACM 出版记录为 11 页。本文依据项目页 13 页作者稿，包括实现细节、用户研究与跨身份实验。本文核对论文、演示说明及公开推理代码，数值为作者报告。[ACM 出版记录][acm] · [会议日程][program] · [作者稿][pdf]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

给定一张角色首帧和后续每帧的二维姿态，LatentDance 把首帧中手腕、手肘等位置的**角色外观特征搬到它们即将出现的位置**，再让视频生成模型画出完整画面。于是“右腕往哪里走”和“这个右腕穿着怎样的袖子”能通过同一份条件传入模型，输出是一段 RGB 视频。[原文图 3、§3.2][method] · [作者的搬移过程动图][warp-demo]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　姿态驱动的图生视频模型通常从参考图片读取外貌，从骨架序列读取动作。已有方法可以让静态人物连续摆出目标姿势。作者进一步关心衣服、头发、手指等细节能否跟着身体自然地动。[§1、§3.1][pdf]

**现有痛点**　以抬手为例，姿态图标得出手腕的位置，却没有花纹、袖口宽度或前臂轮廓。若把点和照片分开交给模型，它必须反复判断哪个局部该跟随哪个关节。作者观察到，有的结果关节位置大致正确，周围外观仍像被僵硬地拖动。[§1、图 2][pdf]

**核心矛盾**　姿态的对应关系最可靠之处是少量可见关节，而读者判断“像不像本人”时关注的是连续的表面。首帧还可能只有半身，或者一只手藏在身后，部分目标位置根本没有可取的源纹理。[§3.2–3.3][method]

**本文目标**　让生成视频沿指定姿态变化，同时保持原角色可辨认，并在新部位显露时生成合理外观。主任务使用驱动视频自己的首帧，定量实验也统一了各方法的参考图。[§3.1、§4.2][pdf]

**切入角度**　对于首帧和目标帧都能看见的关节，二维检测已经给出了源位置与目标位置。与其让网络重新发现这层对应，可以先把源位置周围的视觉特征安放到目标网格，再让生成器处理未覆盖区域。[§3.2、式 7–10][method]

**核心 idea**　先看哪些信息在首帧可见。找到的局部直接搬移，后来才出现的关节写入“什么部位、出现在哪里”的提示。生成每一帧时，模型还可以向干净的首帧特征查询细节。[§3.2–3.4][method]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

先沿图中的两路输入阅读。参考图经冻结的视频 VAE 编成外观特征网格，驱动视频经 DWPose 提供随时间变化的二维位置。这两路在关节对应处汇合，得到一串已经按姿态摆放的外观特征。视频扩散 Transformer（DiT）用这些条件从噪声生成完整视频潜表示，VAE 解码器最后输出像素帧。[图 3][method]

<figure class="reading-figure"><a href="/paper-notes/latentdance/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/latentdance/architecture.svg" alt="LatentDance 中文架构示意，标出首帧外观、驱动姿态、关节特征搬移、缺失关节补全以及干净外观进入视频生成器的路径" loading="lazy" /></a><figcaption>依作者图 3、式 4–18 和附录 A 重绘，点击可放大。特别留意首帧的两次用途：一路提供可搬移的局部外观，另一路始终为当前块保留一份未加噪的参考。</figcaption></figure>

### 关键设计

1. **把姿态放进视频模型的坐标系。** DWPose 为身体、手和脸输出 128 个二维关键点及其置信度。首帧单独处理，此后每四帧聚合一次。每个关节只使用置信度高于 0.3 的观测，坐标平均后除以空间压缩率 8 并取整。以训练设置的 81 帧、480 × 832 输入为例，按式 5–6 换算，潜网格是 **21 × 60 × 104**（时间 × 高 × 宽）。手腕由此得到特征图上的位置，整组观测缺失时就没有可搬移的对应。[式 4–6][method] · [附录 A][appendix]

2. **IAMM 把同一部位的外观搬到新位置。** 首帧和目标帧都检测到右腕时，从首帧潜网格右腕周围取 **3 × 3** 的特征块，写到目标右腕周围。沿肘到腕等骨骼连接还会补采一些点，以覆盖更长的肢体。多个源块落到同一位置时，后写入者覆盖先写入者。作者动图第三栏显示解码出来的局部块，便于看到对应关系；实际搬移发生在 VAE 的特征空间，完整画面仍由模型生成。[式 7–10][method] · [作者动图][warp-demo] · [附录 A][appendix]

3. **PLC 区分“这个人长什么样”和“这里是什么关节”。** 若右腕在首帧被挡住、后来才被检测到，系统在新位置写入可学习的右腕向量。它还用另一张表给**所有有效目标关节**写入关节类型图，区分左右手等容易混淆的部位。这两类提示分别用于补缺和标位置，其中关节类型表由不同角色共享。缺失袖口的面料与花纹仍要根据可见衣服和视频先验推断。最终送入 DiT 的是噪声潜变量、补全后的搬移特征、首帧标记和关节类型图。[式 11–15][identity] · [附录 A、C.1][appendix]

4. **LIP 让后续帧随时查回干净首帧。** 时序自注意力会把不同帧的特征混合。作者的注意力分析显示，在所测第一个自注意力块，首帧查询分配给首帧自身的注意力权重约四成。LIP 增加一条交叉注意力路径，让后续帧的隐藏状态作查询 Q，未加噪的首帧特征作键 K 和值 V。去噪早期约束较弱，接近出图时按 **1 − t/1000** 增强，并由每个块的可学习系数调节，便于晚些时候取回头发、衣纹等细节。图 4 度量的是注意力权重，不能把它换算成人物身份“流失了百分之多少”。[图 4、式 16–18][identity]

### 一个完整例子

想象首帧里左手露在身前、右手藏在背后，驱动动作要求角色举起双手，这是便于跟踪中间表示的教学例子。左腕有源有目标，IAMM 能搬走那一小块袖口特征。右腕只有目标位置，PLC 先标出“这个位置是右腕”，DiT 再参照首帧其余衣服合成露出的袖子。模型知道右腕应该出现在哪里，却无法从这张照片确知右袖背面的图案。[§3.2–3.4][method]

再看作者的真实案例：图 5 最后一行和图 9 里，卡通角色的尾巴会随身体摆动。驱动骨架没有尾尖轨迹，生成先验根据身体动作和首帧外观补出了这种伴随运动。这解释了动画为什么能比骨架丰富，也说明能调节身体姿态并不意味着能指定尾尖在某一帧精确经过某点。[图 5][results] · [图 9][cartoon] · [作者演示][project]

### 训练与推理

**换一个角色时，第一步发生了变化。** 同角色评测直接取驱动视频首帧。跨身份应用则先由外部图像编辑器把新角色摆成驱动视频第一帧的姿态，再把这张编辑后的图片作为上述流程的起点。这样同一个关节在首帧和驱动序列里才有可用的空间对应。作者举了 GPT-Image-2 和 Nano-Banana-2 的例子，主实验无需这个步骤。[§3.1](/paper-notes/latentdance/fulltext/#page-3) · [附录 D][limits]

训练采用 TikTok、Champ、UBC Fashion、Cartoon，加上从 HQ-OpenHumanVid 挑选的 500 段高动态视频。Wan 视频 VAE 冻结，注意力、前馈层、新增 LIP 与 PLC 嵌入用标准流匹配速度目标训练。单段 81 帧，在 32 张 H20 96 GB 上训练 50,000 步，每卡批量为 1。附录给出约 148 亿可训练参数，其中 LIP 约占 5.49%。这些信息不足以换算训练小时数或费用。[§4.1][results] · [附录 A][appendix]

测试长视频时，论文以 161 帧为一块，相邻块重叠一帧。**上一块最后一张生成图成为下一块 LIP 的干净参考**：“干净”是指这一轮没有给它加噪，它仍可能带着上一段生成的偏差。作者公开了姿态预处理、推理脚本、Gradio 界面以及高噪声和低噪声两套权重，仓库给出的单 GPU 推理显存要求约为 80 GB，训练代码仍列在待发布项。[§4.2][ablation] · [附录 A][appendix] · [官方仓库][code] · [权重文件][models]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

测试分为 TikTok 基准和训练集以外的 12 对 Cartoon 图像与视频。所有方法用同一段真实视频的首帧作为角色参考。长视频通常按 161 帧分块、相邻块重叠 1 帧。One-to-All 和 UniAnimate-DiT 沿用了各自原有的长视频推理策略。[实验设置，§4.1–4.2](/paper-notes/latentdance/fulltext/#page-6)

**原表 1，TikTok 真人视频。** PSNR 和 SSIM 测量像素与结构还原，LPIPS 测量感知差异，FID 比较单帧特征分布。FID-VID 和 FVD 比较视频特征分布。表内粗体为该列最优。[原表 1](/paper-notes/latentdance/fulltext/#table-1)

| 方法 | PSNR ↑ | SSIM ↑ | LPIPS ↓ | FID ↓ | FID-VID ↓ | FVD ↓ |
|---|---:|---:|---:|---:|---:|---:|
| MimicMotion | 12.923 | 0.6954 | 0.4507 | 42.089 | 25.144 | 887.774 |
| Animate-X | 17.691 | 0.7891 | 0.2881 | 51.552 | 32.348 | 691.790 |
| RealisDance-DiT | 14.444 | 0.7047 | 0.4415 | 85.890 | 53.713 | 844.157 |
| UniAnimate-DiT | 19.044 | **0.8368** | 0.2560 | **23.630** | **11.059** | 374.353 |
| Wan-Animate | 17.543 | 0.7882 | 0.3108 | 26.611 | 12.351 | 299.760 |
| One-to-All | 18.064 | 0.8322 | 0.2466 | 24.277 | 11.216 | 289.987 |
| LatentDance | **19.194** | 0.8281 | **0.2414** | 25.019 | 12.265 | **228.159** |

**原表 1，Cartoon 留出样本。** 两个测试集分开看很重要。LatentDance 在这 12 对卡通样本上六项指标均为表内最佳，真人测试集则有三项由 UniAnimate-DiT 领先。[原表 1](/paper-notes/latentdance/fulltext/#table-1)

| 方法 | PSNR ↑ | SSIM ↑ | LPIPS ↓ | FID ↓ | FID-VID ↓ | FVD ↓ |
|---|---:|---:|---:|---:|---:|---:|
| MimicMotion | 13.852 | 0.6507 | 0.4510 | 79.265 | 61.427 | 1695.425 |
| Animate-X | 16.804 | 0.7279 | 0.3047 | 56.133 | 43.159 | 850.825 |
| RealisDance-DiT | 14.606 | 0.6353 | 0.4075 | 73.345 | 58.280 | 1398.555 |
| UniAnimate-DiT | 17.037 | 0.7319 | 0.2702 | 42.138 | 28.349 | 540.896 |
| Wan-Animate | 14.863 | 0.6640 | 0.4052 | 48.031 | 34.176 | 769.076 |
| One-to-All | 17.125 | 0.7279 | 0.2390 | 31.682 | 20.439 | 415.736 |
| LatentDance | **17.749** | **0.7471** | **0.2322** | **29.804** | **18.082** | **401.809** |

**人怎样评价动作和人物外观。** 附录 C 请 20 位参与者观看 10 对随机选取的输入。每组并排呈现三种方法的结果，顺序随机，各项按 1–5 分打分。动作质量看关节错位、抖动和滑步等现象，动作忠实度看能否跟上示范动作，角色一致性看脸、手、衣物纹理是否随时间变化。下表为图 10 的平均分。[附录 C、图 10](/paper-notes/latentdance/fulltext/#figure-10)

| 方法 | 动作质量 ↑ | 动作忠实度 ↑ | 角色一致性 ↑ |
|---|---:|---:|---:|
| One-to-All | 3.1 | 3.2 | 3.4 |
| Wan-Animate | 3.6 | 3.7 | 3.6 |
| LatentDance | **4.4** | **4.3** | **4.4** |

### 消融实验

原表 2 在 TikTok 测试集上逐一移除组件。各变体使用相同训练数据，各训练 50,000 步。[原表 2、§5.1–5.3](/paper-notes/latentdance/fulltext/#page-7)

| 设置 | PSNR ↑ | SSIM ↑ | LPIPS ↓ | FID-VID ↓ | FVD ↓ |
|---|---:|---:|---:|---:|---:|
| 去掉身份感知动作建模 IAMM，改用显式姿态注入 | 18.143 | 0.809 | 0.2617 | 14.149 | 251.966 |
| 去掉伪潜变量补全 PLC | 17.866 | 0.803 | 0.2691 | 15.290 | 298.715 |
| 去掉身份保持模块 LIP | 18.056 | 0.810 | 0.2659 | 14.792 | 330.981 |
| 完整模型 | **19.194** | **0.8281** | **0.2414** | **12.265** | **228.159** |

- **显式搬运外观特征是否有用？** 用普通姿态注入替换 IAMM 后，FVD 升到 251.966。图 6(b)–(c) 展示了相同驱动姿态下的手部轮廓差异。[原表 2](/paper-notes/latentdance/fulltext/#table-2) · [原图 6](/paper-notes/latentdance/fulltext/#figure-6)
- **首帧里没有可搬运的手臂时怎么办？** 删除 PLC 后，PSNR 从 19.194 降到 17.866。图 6(f)–(g) 的侧面角色出现不完整的身体结构。PLC 给生成器补充关节种类及目标位置，之前看不到的外观由视频模型推断。[原表 2](/paper-notes/latentdance/fulltext/#table-2) · [原图 6](/paper-notes/latentdance/fulltext/#figure-6)
- **额外读取干净的首帧有什么作用？** 移除 LIP 后 FVD 升至 330.981，是三个删减设置中上升最多的。作者在图 6(j)–(k) 对比了头发纹理漂移和手臂结构变化。[原表 2](/paper-notes/latentdance/fulltext/#table-2) · [原图 6](/paper-notes/latentdance/fulltext/#figure-6)

### 关键发现

1. **真人视频上的优势集中在部分指标。** 相对 FVD 次优的 One-to-All，LatentDance 在 TikTok 上将 FVD 从 289.987 降至 228.159，约降低 21.3%。在 Cartoon 上，相同两者从 415.736 降至 401.809，约降低 3.3%。这能说明生成视频与各自测试集在特征分布上的接近程度。逐关节跟随误差、尾巴摆动的物理量和长视频逐帧漂移还需要专门测量。[原表 1](/paper-notes/latentdance/fulltext/#table-1)
2. **给新角色换首帧还有单独的误差来源。** 前述主表评的是用同一视频的首帧驱动后续动作。附录 D 另在 X-Dance 的 10 对输入上单测首帧外部编辑，GPT-Image-2 的 ID-Sim 为 0.58，One-to-All 为 0.61。这一小实验将更换角色时的首帧身份保留与后续动画生成分开评估。[附录 D](/paper-notes/latentdance/fulltext/#page-13)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **身份和动作在哪里结合，可以看到中间结果。** 在作者的四栏演示中，先盯住参考人物的一只手，再看第三栏的外观块随着驱动姿态移动，最后才看第四栏完整视频。第三栏显示哪些局部已经有首帧依据，第四栏中多出来的连续衣袖、头发和背景显露了生成先验承担的工作。[局部特征搬移演示][warp-demo]
- **“身份”在这篇论文里有两种具体含义。** 用右腕的源特征做条件时，其中包含当前角色的局部外观。写入关节类型图的“右腕”则可以供任何角色共用。若研究目标是从视频抽取一个可跨角色复用的动作编码，本文能直接复用的是关键点对应与按部位搬移的方法；搬移后的特征已经携带来源角色外观。[§3.2–3.3][method] · [附录 A][appendix]
- **姿态对齐和身份保持可以单独检验。** 作者把跨身份流程中外部编辑器生成的首帧拿出来单独评测。这能把“第一张图已经画得不像”与“后续越动越不像”分开，对定位角色重演系统的误差尤其有帮助。[附录 D][limits]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

**遮挡改变了能知道的事情。** 共享关节向量可以给出部位和位置，不能提供从未拍到的纹理。两个关节投到同一片网格时，覆盖顺序也不等同于物理遮挡顺序。因此减少肢体错位和还原本人被遮部分的真实外观，需要不同的证据。[式 11–15][identity] · [附录 A、C.1][appendix]

**长序列和三维控制。** 一个重叠帧能让紧邻的片段接续，缺少全局参考仍可能积累漂移。可下载的生成物是视频。若想驱动游戏骨骼、编辑关节角、检查脚底接触或碰撞，还需要显式三维运动表示及相应验证。原文也把大模型推理开销列为实时与移动端应用的限制。[§3.1][pdf] · [附录 E][limits]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **One-to-All Animation** 是主表里的直接基线，也参与了同一组主观对比。可以把两个问题分开看：给同一张已对齐的首帧，谁的后续动画更自然？更换角色后，谁能先把第一张图处理得更像目标人物？原表 1 与附录 D 对应的是两项不同实验。[表 1][results] · [附录 D][limits]
- **Wan-Move 与 Go-with-the-Flow** 是论文 §5.4 的机制对照。前者用点轨迹引导视频，后者用光流搬移噪声。LatentDance 搬移的是首帧可见外观，并为后来才出现的关节另给提示。作者在遮挡场景提供了定性对比，二者均不在表 1 的六个定量基线中。[§5.4][ablation] · [图 7](/paper-notes/latentdance/fulltext/#figure-7)
- **Reenact Anything** 也从参考运动生成另一个角色的视频，它为每段驱动视频优化运动条件向量。LatentDance 显式使用二维对应，适合追问“参考特征去了哪里”。如果想比较的是最后能否得到可编辑的人体骨架，**AnyAct** 的目标输出更接近这个问题。[Reenact Anything 解读](/blog/siggraph2025-reenact-anything/) · [AnyAct 解读](/blog/siggraph-asia2026-anyact/)

<span id="reading-8" class="reading-anchor"></span>

## 来源

- [ACM 正式出版记录][acm] · [SIGGRAPH Asia 2026 日程][program] · [作者项目与视频][project]
- [可翻译的英文全文][reader] · [作者 PDF（含附录 A–F）][pdf]
- [官方推理实现][code] · [骨骼连线上的特征搬移实现][warp-code] · [高、低噪声权重][models]

</div>

[reader]: /paper-notes/latentdance/fulltext/
[pdf]: https://yyang181.github.io/LatentDance/assets/paper/LatentDance_paper.pdf
[method]: /paper-notes/latentdance/fulltext/#page-4
[identity]: /paper-notes/latentdance/fulltext/#page-5
[results]: /paper-notes/latentdance/fulltext/#page-6
[ablation]: /paper-notes/latentdance/fulltext/#page-7
[cartoon]: /paper-notes/latentdance/fulltext/#figure-9
[appendix]: /paper-notes/latentdance/fulltext/#page-12
[limits]: /paper-notes/latentdance/fulltext/#page-13
[acm]: https://doi.org/10.1145/3829340.3842191
[program]: https://sa2026.conference-schedule.org/presentation/?id=papers_1259&sess=sess129
[project]: https://yyang181.github.io/LatentDance/
[warp-demo]: https://github.com/yyang181/LatentDance/releases/download/media-v1/latent-warp-000.gif
[code]: https://github.com/yyang181/LatentDance
[warp-code]: https://github.com/yyang181/LatentDance/blob/f9bf7aabcac008c053a5419079dba162a50df4b0/diffsynth/pipelines/wan_video.py#L1030
[models]: https://huggingface.co/yyang181/LatentDance/tree/main
