---
title: "[IJCV2024] ViA：交换两个人的动作，能学到跨视角的骨架表示吗？"
description: "解读 ViA: View-invariant Skeleton Action Representation Learning via Motion Retargeting。以挥网球拍和仰卧起坐的骨架交换为例，拆解正交字典、循环重建和跨视角识别，并对照二维、三维实验和 Mixamo 的配对监督。"
pubDate: "2026-12-11T14:20:00+08:00"
badge: "Paper"
tags: ["ViA", "IJCV 2024", "骨架动作识别", "视角不变性", "动作重定向", "动作解耦", "自监督学习", "Posetics", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv 全文 HTML][html] · [预印本 PDF][pdf] · [IJCV 发表记录][journal] · [作者演示视频][video] · [作者项目页][project]

<details class="paper-meta"><summary>论文信息与阅读版本 · International Journal of Computer Vision 2024</summary>

作者为 Di Yang、Yaohui Wang、Antitza Dantcheva、Lorenzo Garattoni、Gianpiero Francesca、François Brémond。预印本于 2022 年发布，题名带有 <em>ViA</em> 前缀；正式题名是 <em>View-Invariant Skeleton Action Representation Learning via Motion Retargeting</em>，2024 年 1 月 16 日在线发表，载 IJCV 第 132 卷，2351–2366 页。下文方法链接指向 arXiv v1，实验表号使用期刊版。作者链接的 UNIK 仓库提供骨架识别骨干、数据处理和训练入口；本次核对的版本未找到完整 ViA 交换重建训练脚本。实验数字取自原表，未本地复训。[发表记录][journal] · [作者仓库快照][repo]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

一个人在球场上挥网球拍，另一个人在室内做仰卧起坐。ViA 让两段骨架**交换动作、保留各自的身材和拍摄视角，再交换回来**。如果生成器能够找回原来的动作，编码器就有机会学到一种可跨人、跨视角复用的表示，供后续识别动作类别。[交换实例][fig3] · [方法图][fig2]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　实验室可以用深度传感器获取质量较高的三维骨架；网上的运动视频通常只有单目画面，从中提取二维关节更容易。同一种动作因此会同时出现在不同坐标系、镜头和人体比例下。[数据与协议][data]

**现有痛点**　将网球运动员转到另一个机位，手腕在画面上扫过的弧线就会改变。只靠原始二维坐标的相似度，系统可能把同一个人的两种动作拉得很近，反而把两个人的同一种动作推远。[研究动机][intro]

**核心矛盾**　要准确重建一个人的骨架，模型应保留他在画面中的身体比例和朝向；要判断他在做什么，又希望动作判断能跨过这些差异。同一份特征要为两个目标保留不同的信息。[方法图][fig2]

**本文目标**　从二维或三维骨架序列提取动作表示，并检验它在换人物、换视角、换数据集时能否支持识别。训练时借骨架重定向构造学习任务，评测时还要用独立的类别识别和重定向指标分别检查。[预训练与迁移][method] · [重定向评测][retarget]

**切入角度**　在一段镜头较稳定的短片里，人物比例与观察角度相对稳定，表演动作则随时间展开。作者把前一组因素合称 **Character**，把后一组称作 **Motion**，从而能问一个可操作的问题：保留 B 的静态条件，能否让 B 做出 A 的动作？[静态字典与分解][lmd]

**核心 idea**　学习一个描述静态条件的低维子空间，把一段骨架分成落在这个空间里的成分和逐时刻的剩余特征。通过交叉组合、解码、再交换恢复原序列，检验这份分解是否真的能支持迁移。[方法图][fig2] · [训练目标][train]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

从训练集取两条骨架，分别通过**同一个 UNIK 编码器**。LMD（Latent Motion Disentanglement）给每条序列算出一份静态向量 C 和一串动作特征 M。把第一条的 M 和第二条的 C 相加后解码，得到一条交叉骨架；反向组合得到另一条。生成分支在预训练时提供监督。做动作分类时，输入只需一条骨架，编码器与 LMD 之后接时间平均池化和分类头。[原文图 2][fig2] · [分类阶段][classify]

<figure class="paper-figure"><a href="/paper-notes/via/architecture.svg"><img src="/paper-notes/via/architecture.svg" width="860" height="1032" alt="两段骨架共享 UNIK 和 LMD，把静态体型与视角字典投影和动态残差交叉组合，解码后再交换重建。下游单条骨架经编码器与分类头输出动作类别。" /></a><figcaption>本站按预印本图 2、式 1–7 绘制。先读上半部如何得到蓝色动作 M 和沙色静态条件 C，再看中部交换，最后看识别阶段保留哪些模块。<a href="/paper-notes/via/architecture.svg">打开完整架构图</a></figcaption></figure>

### 关键设计

1. **把有时间结构的表示留到交换之后。** 输入为 T 帧 × V 关节 × 2 或 3 个坐标。UNIK 用 10 个时空卷积块学习关节关系和时间变化，得到 T′ × 256 的特征。跨关节建模使用可学习的依赖矩阵，时间方向用卷积保留动作顺序。若在这一步就把全段平均成一个向量，生成器很难知道仰卧起坐何时抬头、何时收腹。[编码器][encoder] · [期刊表 1][t1]
2. **用正交字典表达静态条件。** 模型学习 K 个彼此正交的静态方向及其组合系数，把组合得到的 256 维向量 C 用于同一片段的所有时刻。每个时刻从编码特征里减去 C，得到对应的动作特征 M。字典整体给视角和人体比例留出了空间，单个方向没有角度、骨长或身体部位的标注。[预印本式 1–2][lmd]
3. **交叉相加，再用骨架坐标检查后果。** 将 Mₐ + Cᵦ 或 Mᵦ + Cₐ 输入同一轻量时序卷积解码器，上采样回关节序列。在无配对真实数据上，作者先用 K-means 对训练骨架聚类，从不同簇选第二条以增加动作不同的机会。此处需要两条片段，无需事先录好另一个人从另一视角执行同一动作的真值；不同簇只是选择负例的近似。[配对与网络][encoder] · [生成][decode]
4. **防止两条分支“合谋”完成重建。** 自重建约束同一条骨架的 M 与 C；循环重建约束交叉生成后再编码、换回的骨架；两组三元组则分别约束 M 和 C，例如原始 Mₐ 应接近从新骨架 A→B 中取出的 M，也应远离另一条骨架的动作。额外的关节帧间速度损失约束手、脚等容易漂移的末端。它约束的是坐标变化，没有引入足地碰撞方程。[预印本式 3–7][train]

### 一个具体例子：网球挥拍与仰卧起坐

原图 (a) 是网球运动员，(b) 是做仰卧起坐的人。(c) 采用 (a) 的挥拍动作、(b) 的体型与视角，所以蓝色骨架呈站姿并侧向挥臂。(d) 将两份输入反过来，粉色骨架则从仰卧开始卷腹。两条输出都是关节轨迹。腕部画出的轨迹可以帮助识别挥拍，球拍本身没有进入骨架表示。[预印本图 3][fig3]

<figure class="paper-figure"><a href="/paper-notes/via/retargeting.jpg"><img src="/paper-notes/via/retargeting.jpg" width="1463" height="294" loading="lazy" alt="左侧是挥网球拍的粉色骨架和做仰卧起坐的蓝色骨架，右侧是互换动作后的蓝色挥拍与粉色仰卧起坐。" /></a><figcaption>Di Yang、Yaohui Wang、Antitza Dantcheva、Lorenzo Garattoni、Gianpiero Francesca、François Brémond，arXiv v1 图 3，原图未改动，<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>。顺着 (a) → (c) 看挥拍的手臂，顺着 (b) → (d) 看躯干从平躺到坐起。<a href="https://arxiv.org/html/2209.00065v1#Sx4.F3">原图与图注</a> · <a href="https://walker-a11y.github.io/ViA-project/demos/video-via.mp4">作者动态演示</a></figcaption></figure>

### 训练与使用

**无标注的范围。** 在含约 14.2 万条视频、320 个动作类别的 Posetics 上，自监督阶段可以只用骨架训练，无需动作类别标签。分类评测仍需用目标数据的标签训练分类头；线性评估冻结骨干，全量微调更新整网。作者另设使用 Posetics 类别标签的有监督预训练作为对照。Mixamo 上还有使用跨人物对应真值的预训练和重定向实验，需单独看待。[数据协议][data] · [迁移协议][classify] · [消融基线][ablation]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**二维真实视频。** 期刊表 5 节选，单位为 %，越高越好。Smarthome 采用平均每类准确率，CV1、CV2 是两套跨视角划分。UAV-Human 的 CS1 是跨人划分，Penn Action 为标准测试集 Top-1。每组横向比较时，分类头都可见目标数据标签。[期刊表 5][t5] · [各数据集协议][data]

| 下游训练 | 预训练来源 | Smarthome CV1 ↑ | Smarthome CV2 ↑ | UAV-Human CS1 ↑ | Penn Action ↑ |
| --- | --- | ---: | ---: | ---: | ---: |
| 冻结骨干，只训分类头 | 随机初始化 | 17.2 | 20.7 | 3.8 | 29.8 |
| 冻结骨干，只训分类头 | Posetics 无类别标签 | 33.6 | 52.6 | 29.5 | 90.2 |
| 整网微调 | 随机初始化 | 22.9 | 61.2 | 39.2 | 94.0 |
| 整网微调 | Posetics 无类别标签 | 35.6 | 65.4 | 41.3 | 97.7 |
| 整网微调 | Posetics 有类别标签 | 36.1 | 65.2 | 42.6 | 98.0 |

**三维骨架动作识别。** NTU-60/120 提供质量较高的深度传感器骨架。期刊表 3 上半部分比较固定表示的线性评估，下半部分比较从头训练和由 Posetics 三维骨架预训练再微调。NTU-60 的 CV 是跨视角，NTU-120 的 CSet 是跨采集设置；两者测试条件不同。[期刊表 3][t3] · [三维实验设置][three]

| 方法与训练设定 | NTU-60 跨人 ↑ | NTU-60 跨视角 ↑ | NTU-120 跨人 ↑ | NTU-120 跨设置 ↑ |
| --- | ---: | ---: | ---: | ---: |
| AimCLR，线性评估 | 79.2 | 84.0 | — | — |
| ViA，线性评估 | 78.1 | 85.8 | 69.2 | 66.9 |
| 无预训练，整网训练 | 86.5 | 94.6 | 80.1 | 84.5 |
| ViA，Posetics 自监督后整网微调 | 89.6 | 96.4 | 85.0 | 86.5 |

### 消融实验

**字典容量与配对监督。** Mixamo 提供约 2,400 种动作、71 个共享人体骨架拓扑的角色，可合成同一动作不同角色和视角的二维投影，用来测交叉重建均方误差（MSE）。下表保留期刊表 8 的原始尺度，越低越好。“配对”表示有交换后的目标真值，“无配对”使用循环一致性。[期刊表 8][t8] · [训练协议][retarget]

| 方法 | 有配对 MSE ↓ | 无配对 MSE ↓ |
| --- | ---: | ---: |
| MotionRetargeting2D | 0.96 | 2.56 |
| ViA，固定子空间 | 2.42 | — |
| ViA，2 个可学方向 | 1.16 | — |
| ViA，64 个可学方向 | 0.89 | — |
| ViA，32 个可学方向 | **0.86** | **2.47** |

**逐项加入训练目标。** 期刊表 9 的起点 L0 已在 Mixamo 用跨角色重建真值预训练。作者随后逐项增加 Posetics 上的自监督目标，再对下游动作类别微调。Mixamo CV 用同一动作的不同二维投影测试跨视角识别，两列均为分类准确率（%）。[期刊表 9][t9] · [消融说明][ablation]

| 累积训练目标 | Smarthome CV2 ↑ | Mixamo CV ↑ |
| --- | ---: | ---: |
| L0，Mixamo 配对预训练基线 | 61.7 | 71.7 |
| L1，再加自重建 | 62.9 | 76.5 |
| L2，再加循环重建 | 63.8 | 82.5 |
| L3，再加三元组约束 | 65.0 | 85.8 |
| L4，再加入关节帧间速度损失 | **65.4** | **87.2** |

### 关键发现

1. **识别最直接的证据来自冻结骨干。** Smarthome CV2 从随机特征的 20.7% 提升到自监督表示的 52.6%，提升 31.9 个百分点。整网都能学习时，提升缩小为 61.2% → 65.4%。这两组数分别衡量已经学到的特征是否可读，以及它作为微调起点还有多少收益。[期刊表 5][t5]
2. **三维结果要看具体协议。** ViA 在线性评估时，NTU-60 跨视角比 AimCLR 高 1.8 个百分点，跨人却低 1.1 个百分点。真实视频 Posetics 上，作者给出的 ViA 二维与估计三维线性 Top-1 分别为 20.7% 和 19.3%，换成三维输入不必然提高识别率。[期刊表 2][t2] · [期刊表 3][t3] · [三维对照][three]
3. **最准确的重定向结果用到了更强监督。** Mixamo 上同为 32 个方向，有配对的 0.86 与无配对的 2.47 分属不同列。损失消融中，加入循环重建使 Mixamo CV 的准确率提高 6.0 个百分点，最后加入关节帧间速度损失又提高了 1.4 个百分点。这些增益对应原文逐项添加的顺序。[期刊表 8][t8] · [期刊表 9][t9]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **让表示承担可检查的任务。** 把两个动作投影得很近，还说不清模型保留了什么。ViA 将交叉组合解回坐标，读者可以直接检查手臂是否还在挥拍、躯干是否还在卷腹，再看这样的表示能否帮助完成跨视角分类。[交换示例][fig3] · [期刊表 5][t5]
- **把隐空间容量当作待验证的选择。** 静态字典太窄时，角色与视角的差异可能残留在动作中；更大的字典也不必然更好。有配对的 Mixamo 实验里，从 2 个方向增到 32 个，误差从 1.16 降到 0.86，再增到 64 个回到 0.89。[期刊表 8][t8]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **“视角不变”是经验性质。** Character 把体型和视角合在一块学习。正交约束施加在静态字典的基向量之间。分类和重定向实验表明部分信息可以交换；要把某一维解释为特定相机角度或身体比例，还需要对该几何量单独标定。[LMD 定义][lmd] · [潜空间操纵][fig4]
- **静态条件适用于相对稳定的片段。** 每段只分配一个静态向量。若摄影机在人物动作过程中大幅绕行，观察方向本身也成为时变量，其变化可能进入动作残差。判断这种情况需要逐帧相机真值或受控绕拍实验。[方法假设][lmd]
- **输入骨架质量会限制收益。** 期刊表 11 的 Smarthome 对照报告高质量骨架为 65.4%，低质量骨架 57.2%，含噪骨架 53.6%。即使识别能利用跨视角预训练，也无法从丢失的关节点自动找回手中物体的外观。论文没有评测任意骨架拓扑或人物与器械的精确接触。[期刊表 11][t11] · [数据说明][data]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **MotionRetargeting2D。** Aberman 等人的工作将二维动作、骨架与相机视角拆开并重组。ViA 继承了用合成配对数据检验重定向的做法，把视角和体型合并为静态条件，并用无配对循环训练服务于动作识别。[前作原文](https://arxiv.org/abs/1905.01680) · [直接对比][t8]
- **LAC（ICCV 2023）。** ViA 将 A 的整段动作换给 B，然后判断一段片段属于哪一类。LAC 进一步组合不同动作的运动成分，生成时间对齐的训练信号，面向逐帧动作分割。两篇论文的交换单位和下游评测由此不同。[LAC 原文](https://arxiv.org/html/2308.14500v4) · [站内 LAC 解读](/blog/iccv2023-lac/)
- **对三维自监督解耦研究的启发。** 可以借用 ViA 的两种验证：先固定动作、交换人物或视角，测交叉骨架重建；再冻结动作表示，看跨条件识别是否仍然有效。如果研究目标是“分别控制手和脚”，还要另外做局部干预，测未指定部位的漂移。ViA 的字典解决的是另一种因素划分。[重定向对照][t8] · [分类协议][classify]

<span id="reading-8" class="reading-anchor"></span>

## 来源

- Di Yang 等，IJCV 2024。方法图与公式见预印本，实验采用期刊最终表格。[出版记录][journal] · [arXiv HTML][html] · [原文 PDF][pdf]
- 动作交换与隐空间操作的展示，以及项目链接的公开识别代码。[作者项目页][project] · [演示视频][video] · [仓库快照][repo]
- 本文重点对照的原始数字。[二维迁移表][t5] · [三维识别表][t3] · [重定向误差表][t8] · [损失消融表][t9]

</div>

[journal]: https://link.springer.com/article/10.1007/s11263-023-01967-8
[html]: https://arxiv.org/html/2209.00065v1
[pdf]: https://arxiv.org/pdf/2209.00065v1
[project]: https://walker-a11y.github.io/ViA-project/
[video]: https://walker-a11y.github.io/ViA-project/demos/video-via.mp4
[repo]: https://github.com/YangDi666/UNIK/tree/bf39968b46bdeb3f6027dda69838f94fef018c55
[intro]: https://arxiv.org/html/2209.00065v1#Sx1
[method]: https://arxiv.org/html/2209.00065v1#Sx3
[fig2]: https://arxiv.org/html/2209.00065v1#Sx2.F2
[fig3]: https://arxiv.org/html/2209.00065v1#Sx4.F3
[fig4]: https://arxiv.org/html/2209.00065v1#Sx4.F4
[encoder]: https://arxiv.org/html/2209.00065v1#Sx3.SSx1.SSS0.Px2
[lmd]: https://arxiv.org/html/2209.00065v1#Sx3.SSx1.SSS0.Px3
[decode]: https://arxiv.org/html/2209.00065v1#Sx3.SSx1.SSS0.Px4
[train]: https://arxiv.org/html/2209.00065v1#Sx3.SSx2
[classify]: https://arxiv.org/html/2209.00065v1#Sx3.SSx3
[data]: https://arxiv.org/html/2209.00065v1#Sx4.SSx1
[three]: https://arxiv.org/html/2209.00065v1#Sx4.SSx3.SSS0.Px4
[retarget]: https://arxiv.org/html/2209.00065v1#Sx4.SSx4
[ablation]: https://arxiv.org/html/2209.00065v1#Sx4.SSx5
[t1]: https://link.springer.com/article/10.1007/s11263-023-01967-8/tables/1
[t2]: https://link.springer.com/article/10.1007/s11263-023-01967-8/tables/2
[t3]: https://link.springer.com/article/10.1007/s11263-023-01967-8/tables/3
[t5]: https://link.springer.com/article/10.1007/s11263-023-01967-8/tables/5
[t8]: https://link.springer.com/article/10.1007/s11263-023-01967-8/tables/8
[t9]: https://link.springer.com/article/10.1007/s11263-023-01967-8/tables/9
[t11]: https://link.springer.com/article/10.1007/s11263-023-01967-8/tables/11
