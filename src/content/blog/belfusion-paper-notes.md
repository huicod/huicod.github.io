---
title: "[ICCV2023] BeLFusion：只看半秒骨架，怎样预测几种合理的未来？"
description: "解读 BeLFusion: Latent Diffusion for Behavior-Driven Human Motion Prediction。用坐姿、打电话与起步的对照，拆解行为潜空间、最近三帧的动作衔接和 best-of-k 训练。核对 Human3.6M 与 AMASS 主实验、消融、人评和采样耗时。"
pubDate: "2026-12-11T14:00:00+08:00"
badge: "Paper"
tags: ["BeLFusion", "ICCV 2023", "人体动作预测", "随机动作预测", "行为表示", "潜空间扩散", "Human3.6M", "AMASS", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv 全文 HTML][html] · [ICCV 正文 PDF][pdf] · [会议补充材料][supp] · [作者骨架动图与逐例对照][project] · [代码与预训练模型][repo]

<details class="paper-meta"><summary>论文信息与阅读版本 · ICCV 2023</summary>

<em>BeLFusion: Latent Diffusion for Behavior-Driven Human Motion Prediction</em>，German Barquero、Sergio Escalera、Cristina Palmero。预印本首发于 2022 年 11 月，正式发表于 ICCV 2023。本文核对了会议正文、补充材料、arXiv v3 和作者发布的实现。实验数字均为作者报告，未在本地重新训练或评测。[会议记录][cvf] · [arXiv 版本记录][abs] · [核对的代码版本][repo]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

一个人坐着，两秒后可以抬左手、抬右手，也可以保持原姿势。如果过去半秒里他的手一直贴着耳朵，仍该给出几种可能，但每一种都让双臂大幅挥动就很牵强。**BeLFusion 让整段历史决定接下来可能做什么，让最近三帧决定怎样从眼下的姿态和速度接过去。** 前者由条件扩散采样一个行为向量，后者由骨架解码器完成。作者用坐姿、吸烟和打电话的片段展示了这种差别。[坐姿动图][sitting] · [打电话动图][phoning] · [原文图 2][fig2]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　随机人体动作预测的输入是一段已观测的三维骨架。对同一段过去，模型可以提交多条未来。常见评测既看其中哪一条最接近实拍，也看这些候选彼此相隔多远。[§4.2][metrics]

**现有痛点**　预测器可以靠放大动作幅度拉开样本之间的距离。对于正在吃东西的人，这可能表现为手腕、肩和背同时突然散开。坐标更多样了，但动作和正在做的事接不上。把原图中 Eating 一列逐行对照就能看出这种差别。[图 4][fig4]

**核心矛盾**　真值只记录了一个未来。若所有候选都去拟合这条真值，结果容易趋同。若奖励它们相互远离，又可能让人为了制造差异而突然转身或加速。合理的变化范围取决于眼下是哪种动作。[§3.3][method] · [§4.2][metrics]

**本文目标**　用过去 **0.5 秒**预测随后 **2 秒**的多条关节轨迹，既保留真实未来被某条候选覆盖的机会，也让候选整体在速度、姿态和行为上符合已见历史。推理输入只有骨架历史和采样噪声。[评测设置][setup] · [图 2][fig2]

**切入角度**　同样是「开始走路」，正在站着、转身和打电话的人，迈步前的身体朝向与手臂状态不同。把常见行为学进一个向量，再从当前人的运动状态解码，生成器便能复用行走的动态，同时保留这一次起步的具体方式。[行为迁移实验][transfer]

**核心 idea**　在训练时让完整解码器同时拿到行为向量和最近三帧，另设一个只能看行为向量的辅助解码器。两者的信息差迫使近期姿态更多地走三帧上下文这条路。训练好的表示固定后，再学习从历史采样可能的行为。[图 2][fig2] · [图 3 与式 3–6][method]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

记完整历史为 **X**，最后三帧为 **xₘ**，真实未来为 **Y**。训练先用 **[xₘ, Y]** 学习怎样把一段动作编码成行为、再接到已有运动上。第二阶段把真实未来的行为码当作监督，教条件 U-Net 从噪声和历史中把它估回来。实际预测时，未来这一支撤去。换一个噪声种子就会采出另一个行为码，所有候选都从同一段真实历史接出去。[原文图 2][fig2] · [原文图 3][fig3] · [网络配置][impl]

<figure class="paper-figure"><a href="/paper-notes/belfusion/architecture.svg"><img src="/paper-notes/belfusion/architecture.svg" width="800" height="1154" alt="BeLFusion 的两阶段训练与预测。训练时从未来学习行为表示，再让扩散模型根据过去预测该表示。推理时半秒历史决定候选行为，最近三帧与各候选行为码共同接出未来两秒。" /></a><figcaption>按原文图 2、图 3 和附录 A 重绘。读图时跟住两条历史支路：整段 X 进入去噪器，最近三帧 xₘ 进入骨架解码器。训练图中的真实未来只负责提供学习目标。<a href="/paper-notes/belfusion/architecture.svg">放大架构图</a></figcaption></figure>

### 关键设计

1. **给行为码和姿态上下文不同的职责。** 行为编码器用 GRU 读取最近三帧和真实未来，估计 128 维高斯后验的均值与方差。另一个小网络只编码最近三帧。主解码器（behavior coupler）合并两者，以 GRU 解码各关节的位置偏移。保留三帧有一个具体好处：同一只手经过胸口时，单帧分不清它正在抬高还是放低，连续几帧则带有方向和速度线索。[图 3][fig3] · [附录 A.1][impl]
2. **用一次“少给信息”的重建来训练解耦。** 辅助解码器只拿行为码，任务是尽可能重建整段坐标。轮到训练行为编码器时，优化方向反过来：主解码器要重建好，辅助解码器单凭行为码越容易还原具体姿势，编码器受到的惩罚越大。另有 KL 项约束后验。训练结束后移去辅助解码器。这种安排能检验姿态信息走哪条路径，向量自身仍是连续学习的，没有「走路」「打电话」这样的具名字段。[式 3–4][method]
3. **扩散每一步直接估计干净的行为码。** 历史编码器通过重建整段 X 单独预训练；训练扩散时，它与行为表示、上下文编码器及骨架解码器一起固定。条件 U-Net 看到带噪行为码、当前扩散步和历史编码，目标是无噪后验均值。实现把 128 个数重排成 **16 × 8** 供 U-Net 处理，这两个轴没有指定关节或帧的含义。因为第一步就有可解码的估计，作者能直接比较一步早停和完整十步。[式 2][ldm] · [附录 A.1][impl] · [Human3.6M 配置][cfg]
4. **给每种误差各自挑选最好的候选。** 一次训练对同一段历史产生 **k = 50** 个候选。第一项从中选行为码 L1 误差最小者，第二项独立选骨架重建误差最小者，二者可以选中不同候选。第二项的参照也经过冻结的解码器：把真实未来编码成目标行为码，用同样的最近三帧解码，再与候选的解码结果比较。这样可避免要求扩散器修复骨架解码器本身的重建误差。H36M 和 AMASS 对重建项分别赋权 5 和 1。[式 5–6][method] · [评测与训练设置][setup]

### 一个完整例子：同样是走路，拿电话的手会怎样？

**正常预测。** 在 Human3.6M 中，输入是一段 **25 帧 × 16 关节 × 3 坐标**的历史。整段编码后给去噪器，最后三帧另行保留。以 50 个不同噪声为起点，逐个得到行为码，每个码都与相同的三帧上下文组合，最终保留各自的 100 帧未来。一次评测得到 **50 × 100 × 16 × 3** 的候选坐标。拿打电话的片段运行时，调用者只提交这 25 帧，无需告诉系统人物正在通话。[H36M 配置][cfg] · [项目示例][phoning]

**交换行为码的实验。** 作者另外固定来自一段行走动作的行为码，把它分别接到几段不同的起始运动。站着的人会朝各自面向的方向迈步；第 7 个正在打电话的人开始走时，仍把胳膊留在耳边；第 3、6 个坐着或弯腰的人腿部位移很小。这次研究者主动给了「走路」的来源。它说明解码器如何协调同一行为和不同身体状态；要衡量从历史预测未来的能力，应看前一种实验。[附录 C 的 H1 对照][transfer] · [作者的行为迁移演示][transferdemo]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 作者给模型看什么，怎样打分？

| 数据集 | 过去 → 未来 | 测试协议 |
| --- | --- | --- |
| Human3.6M | 50 Hz，16 个关节，25 → 100 帧 | 沿用既有受试者划分。原数据有动作类别，可用动作分类器的特征计算 FID。 |
| AMASS | 60 Hz，21 个关节，30 → 120 帧 | 按来源库分别取 11 个训练、4 个验证、7 个测试，共 12,728 个测试片段。模型在 AMASS 的训练来源上学习，再测未见来源。 |

两套实验都对每个观测采样 **N = 50** 个未来。**ADE** 衡量与实拍最接近的候选在整段上的位移误差，**FDE** 只看终帧，二者可以各自选中不同候选。**APD** 量候选之间平均隔多远。**APDE** 进一步检查这个散布是否合适：寻找末帧姿态接近的其他历史，用那些历史的真实后续构成参照，计算两组 APD 的绝对差；无匹配的样本不参加。**CMD** 检查每帧平均关节位移偏离数据水平多少，对早期偏差赋更高权重。后两者分别补上了「散得是否合适」与「接出去时是否突然过快」的问题。[指标定义与式 7][metrics] · [AMASS 划分][amass]

### 主实验：一步和十步各赢在哪里？

下面摘录原表 1 的代表行和列，保留原始指标尺度。APD 描述散布，APDE、ADE、FDE、CMD 和 FID 越低越好。Human3.6M 的既有方法沿用原论文报告的已有指标，AMASS 中入选且有公开实现的基线由本文作者重训。[完整主表 1，含 MMADE 与 MMFDE][t1] · [基线设置][setup]

| Human3.6M | APD | APDE ↓ | ADE ↓ | FDE ↓ | CMD ↓ | FID ↓ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DLow | 11.741 | 3.781 | 0.425 | 0.518 | 4.927 | 1.255 |
| GSPS | 14.757 | 6.749 | 0.389 | 0.496 | 10.758 | 2.103 |
| DivSamp | 15.310 | 7.479 | 0.370 | 0.485 | 11.692 | 2.083 |
| BeLFusion，一步 | 5.777 | 2.571 | **0.367** | **0.472** | 8.508 | 0.255 |
| BeLFusion，十步 | 7.602 | **1.662** | 0.372 | 0.474 | 5.988 | **0.209** |

| AMASS 跨来源测试 | APD | APDE ↓ | ADE ↓ | FDE ↓ | CMD ↓ |
| --- | ---: | ---: | ---: | ---: | ---: |
| DLow | 13.170 | 4.243 | 0.590 | 0.612 | **15.185** |
| GSPS | 12.465 | 4.678 | 0.563 | 0.613 | 18.404 |
| DivSamp | 24.724 | 15.837 | 0.564 | 0.647 | 50.239 |
| BeLFusion，一步 | 7.458 | 2.663 | **0.508** | 0.567 | 19.497 |
| BeLFusion，十步 | 9.376 | **1.977** | 0.513 | **0.560** | 16.995 |

在 AMASS，DivSamp 的候选散得最开，但它的散布误差也很大。BeLFusion 从一步走到十步时，散布误差从 **2.663 降至 1.977**，最接近实拍的整段误差却由 **0.508 升至 0.513**。如果关心「有没有一条很接近真值」和「给出的整组未来是否合理」，这两个问题会让你选出不同的采样步数。DLow 在两套数据的 CMD 都低于完整 BeLFusion。[原表 1][t1]

<figure class="paper-figure"><a href="/paper-notes/belfusion/forecast-examples.png"><img src="/paper-notes/belfusion/forecast-examples.png" width="969" height="436" loading="lazy" alt="原文图 4，把同一历史的 10 条预测叠到粗线真值上，展示坐下、进食、指方向及三个 AMASS 片段。" /></a><figcaption>原文图 4。先读上排中间的 Eating：从 0.5 秒看到 2 秒，比较每种方法的细线在哪些部位散开。再读下排最左的 DanceDB，观察同一方法面对更活跃的动作时是否保留了更宽的变化。粗线为实拍，细线为 10 条预测。图由 German Barquero、Sergio Escalera、Cristina Palmero 提供，沿用 <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">CC BY-NC-SA 4.0</a>，原图未改动。<a href="https://arxiv.org/html/2211.14304v3#S4.F4">原图与图注</a></figcaption></figure>

### 消融：行为潜空间和两种损失分别贡献什么？

原表 2 里，关闭行为潜空间（BLS）时保留普通 VAE、重建与 KL，移去对抗解耦。下表保留六组配置，横向比较同一套数据。潜码项和坐标项指扩散训练的两种监督。[原表 2][t2] · [消融配置说明][impl]

| BLS | 潜码项 | 坐标项 | H36M ADE ↓ | H36M APDE ↓ | H36M FID ↓ | AMASS ADE ↓ | AMASS APDE ↓ |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| 关 | 关 | 开 | 0.510 | 1.276 | 2.530 | 0.697 | 3.032 |
| 开 | 关 | 开 | 0.386 | 2.240 | 0.475 | 0.593 | 2.216 |
| 关 | 开 | 关 | 0.388 | 1.773 | 0.177 | 0.528 | 2.079 |
| 开 | 开 | 关 | 0.377 | 1.974 | 0.233 | 0.516 | 2.009 |
| 关 | 开 | 开 | 0.380 | 2.012 | 0.195 | 0.519 | 2.034 |
| 开 | 开 | 开 | **0.372** | 1.662 | 0.209 | **0.513** | **1.977** |

同样使用双损失，加入行为解耦后，两个数据集的 ADE、APDE 都下降；Human3.6M 的 FID 则由 0.195 升为 0.209。单独用坐标项、关掉 BLS 时，H36M APDE 低至 1.276，ADE 却升至 0.510：候选间距可以恰好接近参考，具体动作仍可能偏得很远。作者还改变训练候选数 k；图 6 显示当 k 较大时，继续去噪主要改善多样性和真实感，一步就可以有很低的 ADE。[原表 2][t2] · [图 6 与附录 D.2][kstudy]

### 人评与开销

| 评为最真实的一组预测 | Human3.6M（67 人） | AMASS（59 人） |
| --- | ---: | ---: |
| GSPS | 17.9% | 30.5% |
| DivSamp | 13.4% | 14.0% |
| BeLFusion | **68.7%** | **55.5%** |

每个数据集选 24 段观测，每种方法展示 6 条候选，每位参与者做 4 道排序题。表中百分数是该方法被排第一的比例。问题问的是可见动作的真实感；评审没有为候选标注「究竟预测对了哪一种意图」。[原表 3][t3] · [人评设计][human]

作者报告在单张 **RTX 3090** 上训练整套流水线，Human3.6M 约 **12 小时**、AMASS 约 **24 小时**。另在 **GTX 1080 Ti** 上测一段历史同时得到 50 条预测：Human3.6M 一步 **48 ms**、十步 **320 ms**，AMASS 一步 **52 ms**、十步 **323 ms**。AMASS 的 52 ms 取自会议补充材料第 6 页，arXiv HTML 此处仍留有占位符。这里计的是一组候选的生成时间。[训练设置，附录 A][train] · [会议补充材料 §D.3，第 6 页][timing]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **历史被读了两次，两次回答不同问题。** 整段历史帮助判断「接下去哪些行为说得通」，最近三帧帮助判断「这副身体该怎样进入其中一个行为」。只看扩散 U-Net，会漏掉解码器对衔接速度和方向的贡献。[图 2][fig2] · [附录 C][transfer]
- **挑出好候选和评判整组预测，是两件可以分别测量的事。** ADE 取 50 条中的最好一条，另外 49 条可以很差；APDE 对整组的散布负责，却看不出具体动作是否做对。把 ADE、APDE、CMD 与叠影动图并排看，比单挑一个「多样性」数字更有解释力。[表 1][t1] · [图 4][fig4]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **“同一过去有几个合理未来”缺少直接真值。** 两段历史末帧相似，其中一人可能正要坐下，另一人可能正要站起。用二者后续估计多样性会混入方向或意图差异，APDE 应与人工观察合读。附录的行为聚类同样缺少足够细的逐段标签。[指标定义][metrics] · [附录 B–C][amass]
- **接上历史的能力有范围。** 作者列出未见过的倒立动作，模型给出多条错误续接；快速腿部舞步的高频变化也常被削弱。论文验证的时域是两秒，自回归接成长片和使用更长历史被列为后续工作。[作者逐例失败分析][fail] · [结论][limits]
- **迁移演示展示了兼容性，用户可控性仍需另测。** 电话场景里手能留在耳边，但这里没有手与耳朵的距离约束、物体几何或接触误差统计。若研究目标是可控交互，值得另外测指定哪只手、保持多久、容许多大偏差，以及变化行为后这些条件是否仍成立。[行为迁移实验][transfer]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

| 一起读的工作 | 与 BeLFusion 的关系 | 可以对照的具体问题 |
| --- | --- | --- |
| [Behavior-Driven Synthesis of Human Dynamics，CVPR 2021][behavior] | BeLFusion 明确继承其对抗式行为表示思路。前作把源行为接到目标起始姿态；本文用最近三帧表达进行中的运动，又从完整历史预测可能的行为。 | 当目标手臂正往上抬，同一个行为码能否保留它原来的运动方向？ |
| [HumanMAC，ICCV 2023][humanmac] | 同样从骨架历史预测多个未来。HumanMAC 在动作频谱上做扩散并在时域补全已知历史；BeLFusion 在学习到的行为码上做扩散，再让解码器从历史末端接出动作。两者可作机制对照，本文表 1 未直接比较 HumanMAC。 | 一个方法怎样保留已知帧？另一个方法怎样利用已知帧决定下一步？ |
| DLow、GSPS、DivSamp | 这三类多样化预测方法出现在 BeLFusion 的主表。DivSamp 尤其适合说明大幅拉开候选、贴近实拍和让旁观者相信这一组动作之间的差别。 | 对照同一条 Sitting 或 Phoning 的所有候选，看差异来自手臂动作、身体方向，还是整体动作被夸大。[主表][t1] · [逐例演示][project] |

<span id="reading-8" class="reading-anchor"></span>

## 来源

- German Barquero、Sergio Escalera、Cristina Palmero，ICCV 2023。[会议记录][cvf] · [正文 PDF][pdf] · [可翻译的完整 HTML（含附录）][html]
- 训练设置、行为码迁移、推理时间和真人排序问卷。[会议补充材料 PDF][supp] · [作者的交互演示和动画][project]
- 实现包含行为表示训练、条件扩散、评测及可视化脚本，README 列有预训练权重入口。[核对的仓库快照][repo] · [权重入口][weights] · [Human3.6M 发布配置][cfg]

</div>

[html]: https://arxiv.org/html/2211.14304v3
[abs]: https://arxiv.org/abs/2211.14304
[cvf]: https://openaccess.thecvf.com/content/ICCV2023/html/Barquero_BeLFusion_Latent_Diffusion_for_Behavior-Driven_Human_Motion_Prediction_ICCV_2023_paper.html
[pdf]: https://openaccess.thecvf.com/content/ICCV2023/papers/Barquero_BeLFusion_Latent_Diffusion_for_Behavior-Driven_Human_Motion_Prediction_ICCV_2023_paper.pdf
[supp]: https://openaccess.thecvf.com/content/ICCV2023/supplemental/Barquero_BeLFusion_Latent_Diffusion_ICCV_2023_supplemental.pdf
[timing]: https://openaccess.thecvf.com/content/ICCV2023/supplemental/Barquero_BeLFusion_Latent_Diffusion_ICCV_2023_supplemental.pdf#page=6
[project]: https://barquerogerman.github.io/BeLFusion/
[sitting]: https://barquerogerman.github.io/assets/img/belfusion/hmp_videos/H_4_Sitting.gif
[phoning]: https://barquerogerman.github.io/assets/img/belfusion/hmp_videos/H_541_Phoning.gif
[transferdemo]: https://barquerogerman.github.io/assets/img/belfusion/bt_videos/H1.gif
[fig2]: https://arxiv.org/html/2211.14304v3#S2.F2
[fig3]: https://arxiv.org/html/2211.14304v3#S3.F3
[fig4]: https://arxiv.org/html/2211.14304v3#S4.F4
[method]: https://arxiv.org/html/2211.14304v3#S3.SS3
[ldm]: https://arxiv.org/html/2211.14304v3#S3.SS2
[setup]: https://arxiv.org/html/2211.14304v3#S4.SS1
[metrics]: https://arxiv.org/html/2211.14304v3#S4.SS2
[t1]: https://arxiv.org/html/2211.14304v3#S4.T1
[t2]: https://arxiv.org/html/2211.14304v3#S4.T2
[t3]: https://arxiv.org/html/2211.14304v3#S4.T3
[train]: https://arxiv.org/html/2211.14304v3#S1a
[impl]: https://arxiv.org/html/2211.14304v3#S1.SS1
[transfer]: https://arxiv.org/html/2211.14304v3#S3a
[amass]: https://arxiv.org/html/2211.14304v3#S2a
[kstudy]: https://arxiv.org/html/2211.14304v3#S4.SS2a
[human]: https://arxiv.org/html/2211.14304v3#S6
[fail]: https://arxiv.org/html/2211.14304v3#S5a
[limits]: https://arxiv.org/html/2211.14304v3#S5
[repo]: https://github.com/BarqueroGerman/BeLFusion/tree/f83cb086a574d42ff2a39b175fd669161002f83c
[cfg]: https://github.com/BarqueroGerman/BeLFusion/blob/f83cb086a574d42ff2a39b175fd669161002f83c/checkpoints/ours/h36m/BeLFusion/final_model/config.json
[weights]: https://github.com/BarqueroGerman/BeLFusion#3-checkpoints-link
[behavior]: /blog/cvpr2021-behavior-driven-synthesis/
[humanmac]: /blog/iccv2023-humanmac/
