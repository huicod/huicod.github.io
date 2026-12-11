---
title: "[arXiv2025] DHBR：同一个人的体形，怎样换上另一个人的姿态？"
description: "解读 Disentangled Human Body Representation Based on Unsupervised Semantic-Aware Learning。追踪单帧人体网格怎样变成全身体形码与局部骨组姿态码，用姿态交换、几何自监督与 SPRING、DFAUST 原表解释解耦证据。"
pubDate: "2026-12-11T14:17:00+08:00"
badge: "Paper"
tags: ["DHBR", "arXiv 2025", "三维人体网格", "形姿解耦", "无监督表示学习", "姿态迁移", "网格重建", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**全文阅读入口**　[可翻译的 arXiv HTML][html] · [原文 PDF][pdf] · [姿态迁移原图][fig5]

<details class="paper-meta"><summary>论文信息与阅读版本 · arXiv 2025</summary>

论文全名为 <em>Disentangled Human Body Representation Based on Unsupervised Semantic-Aware Learning</em>。作者 Lu Wang、Xishuai Peng、S. Kevin Zhou 在结果表中将模型写作 DHBR。本文按 2025 年 5 月 25 日公开的 arXiv v1 解读，截至 2026 年 12 月 11 日核对到的是预印本记录。原文未列官方实现或权重，下列结果均为论文报告。研究对象为已配准的三维人体表面，关键词为体形、骨朝向、网格自编码与姿态交换。[论文记录][record] · [方法与实现细节][method]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

给 DHBR 两张人体网格，它可以让第一个人摆出第二个人的姿态：整张表面编码为一个 **10 维体形码**，每个预先划定的骨组另有一个 **8 维姿态码**，解码器再把两类信息拼回三维表面。论文所说的“无监督”指可以从未经形姿配对的网格学习这种交换；**24 个解剖部位及顶点归属由模板给定**。作者演示的是静态换姿，并测量了顶点重建误差。[方法 III-B、III-C][group] · [预处理 IV-A][data] · [姿态交换图 5][fig5]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　人体形状模型需要同时解释两种变化：不同人的身体比例各异，同一个人又能把身体摆成许多不同姿态。前者影响手臂长度、躯干粗细，后者影响骨骼朝向与弯曲后表面的几何形态。仅用顶点误差训练的网格自编码器可以把二者压进同一向量。[引言与相关工作][related]

**现有痛点**　如果弯肘和上臂外形总被混写在同一段编码里，把 B 的胳膊姿态换给 A 时，可能把 B 的体形也带过来。论文希望编码既能重建表面细节，也能在两个输入之间交换一个因素。[方法概览][method] · [图 5][fig5]

**核心矛盾**　把全身压成一个姿态码，难以指定哪一组骨骼提供姿态。把人体完全切成独立的小块，各块又看不到整体身材，还可能在相邻部位的接合处产生瑕疵。[方法 III-A][method]

**本文目标**　对同拓扑的单帧人体网格，学习能重建原始顶点的编码，同时使一张网格的体形码和另一张网格的姿态码可以组合使用。作者用两个数据集测重建，也给出交换与插值的定性实例。[实验 IV][experiment]

**切入角度**　骨组朝向可以从网格回归出的关节读取；体形还取决于骨架之外的表面几何，例如腰腹的轮廓。于是姿态支路按骨组看关节，体形支路读取整个表面。[编码器 III-C][encoder]

**核心 idea**　训练时人为交换体形与姿态，再要求模型从交换后的身体中取回原来那份信息，最终重建已知输入。这样，随机网格三元组也能提供学习信号，无需采集“甲恰好摆出乙同一姿势”的配对真值。[图 3、式 5–8][cycles]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

输入 **x** 是一张三维人体网格，模板 **T** 与它采用一致的顶点对应关系。两条不共享权重的支路分别编码体形和骨朝向；每条支路都把模板基码与当前人体的残差相加。解码时按顶点已经标好的部位汇合两路特征，用网格卷积还原完整表面。重建一人用同源的两种码，跨人换姿则取两份输入各自需要的那种码。[原图 1][fig1] · [原图 2][fig2]

<figure class="paper-figure"><a href="/paper-notes/part-aware-skeleton/architecture.svg"><img src="/paper-notes/part-aware-skeleton/architecture.svg" width="800" height="984" alt="输入人体网格和模板分别经全身体形编码与预定骨组姿态编码，基码加残差。顶点部位标签决定两路特征的拼合，随后还原网格。训练时另外使用两种换码回路和几何形变。" /></a><figcaption>本站根据原文图 1–3 与式 1–8 绘制。沿左、右支路可分别找到“保留谁的体形”和“采用谁的姿态”。底部两条回路用于训练；实际换姿只需编码两人，再解码一次。<a href="/paper-notes/part-aware-skeleton/architecture.svg">放大架构图</a></figcaption></figure>

### 关键设计

1. **分组来自模板，学习发生在组内。** 预处理为同拓扑数据与 SMPL 模板建立一次对应，继而知道各顶点属于哪个解剖部位。姿态支路先用线性关节回归器从输入网格得到关节，再把不同骨组送入各自的全连接层。论文给定 **K = 24**、每组 **8 维**，按此设定拼成 192 维姿态表示。骨组有固定的解剖含义；作者没有把这 8 个数逐一校准为可直接读取的旋转角。[图 1 与 III-B][group] · [实现 III-E][implementation] · [数据预处理][data]
2. **用全身表面提取身份相关体形。** 体形支路使用四级螺旋卷积与下采样，沿每个顶点的有序邻域聚合表面信息，最后以全连接层输出一个 10 维向量 β。模板也走这套支路得到基码，编码结果采用“基码 + 样本残差”。姿态的每个骨组作同样处理。两路合计 202 维，却只给骨组姿态分配了独立槽位；论文没有给每段肢体另设一组可独立拨动的体形参数。[原图 2][fig2] · [实现细节][implementation]
3. **解码器按顶点部位选择姿态特征。** 先将 β 和各骨组 θₖ 投影为几何特征，再按顶点标签把全身体形信息与相应骨组的姿态信息拼接。之后用螺旋卷积与上采样恢复完整网格。这样手臂的姿态信息有指定进入的位置，后续网格卷积仍能沿相邻顶点传播信息；这也解释了为什么部位标签本身不能保证边界之外完全不动。[III-C][encoder]
4. **两条交换回路，分别约束哪种信息能被取回来。** 随机抽取三张网格 x₁、x₂、x₃。交叉一致性先解码“体形 1 + 姿态 2”，用中间网格的锚点对 x₂ 做局部近似刚性形变（ARAP）；再取形变结果的体形，配上 x₁ 的姿态，要求得到 x₁。自身一致性换一个方向：先解码“体形 3 + 姿态 1”，对 x₃ 形变，从结果取姿态，配回体形 1，同样要重建 x₁。论文在 ARAP 中随机选 **8% 顶点**、迭代一次，并对送入姿态支路的部分输入加入噪声或尺度增强。两条回路的监督终点都是已知网格。[原图 3、式 5–8][cycles]

### 一个完整例子：把第二人的举手姿态给第一人

看原图 5 左上组。第一个人双手靠近肩，腹部轮廓较丰满；第二个人身形较瘦，双臂举起、肘部弯曲。编码时保留第一人的 β，取出第二人的整组 θ；解码时两臂读到第二人的姿态特征，身体表面同时读到第一人的体形特征。第三张图里，人物已举起双臂，躯干仍有第一人的外形。对照来自同一图中的实际输入和输出。图中没有从抬手开始到结束的过渡帧。[姿态迁移 IV-D1][transfer]

<figure class="paper-figure"><a href="/paper-notes/part-aware-skeleton/pose-transfer.png"><img src="/paper-notes/part-aware-skeleton/pose-transfer.png" width="1416" height="853" loading="lazy" alt="图 5 包含四组三张人体网格，每组依次展示体形来源、姿态来源、换姿后的解码结果；左上组将举起双臂的姿态施加到第一人。" /></a><figcaption>每组三个网格依次是体形来源、姿态来源、解码结果。可先比第一与第三人的躯干外形，再比第二与第三人的手肘位置。原图未改动，作者 Lu Wang、Xishuai Peng、S. Kevin Zhou，依 <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">CC BY-NC-SA 4.0</a> 展示。<a href="https://arxiv.org/html/2505.19049v1#S4.F5">原文图 5</a> · <a href="/paper-notes/part-aware-skeleton/pose-transfer.png">放大图片</a></figcaption></figure>

### 训练与使用

直接重建用预测顶点与输入顶点之间的 L1 误差，并对重建网格相邻顶点间的边长平方加以约束，抑制过长的边。总目标还包含上述两项换码一致性。作者报告 Adam、初始学习率 0.005、训练 300 轮，硬件为 RTX 3060，整套训练约 24 小时；未分别列出两个数据集的用时。使用时两张已配准网格即可进行姿态交换，不需再求训练用的 ARAP 形变。[式 1–4][loss] · [实现细节][implementation]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验：相同潜空间维数下，网格能重建多准？

原表 I。SPRING 的训练／测试划分为 **2,743／305** 张网格；DFAUST 从动态扫描中按 1/20 抽样，得到 **1,936／182** 张。评测计算输入和重建网格对应顶点的平均欧氏距离 E_avd，单位毫米。作者将对比实现的潜空间维数调到与 DHBR 相同，表中参数量单位为百万。[数据 IV-A][data] · [原表 I][table1]

| 方法 | SPRING 误差 ↓（mm） | SPRING 参数（M） | DFAUST 误差 ↓（mm） | DFAUST 参数（M） |
| --- | ---: | ---: | ---: | ---: |
| Neural3DMM | 6.11 | 27.56 | 5.49 | 30.35 |
| Spiralplus | 4.99 | 13.75 | 5.35 | 15.15 |
| Deep3DMM | 10.88 | 7.84 | 9.91 | 8.35 |
| Pai3DMM | 4.45 | 13.78 | 5.76 | 15.18 |
| SemanticHuman | 4.33 | 1.47 | 4.70 | 1.59 |
| **DHBR** | **3.62** | **1.04** | **3.89** | **1.23** |

### 消融：哪些约束有助于重建？

原表 II。作者每次去掉一项，用同样的平均顶点距离比较。最右列沿用论文报告的两数据集均值。[原表 II][table2]

| 配置 | SPRING ↓（mm） | DFAUST ↓（mm） | 均值 ↓（mm） |
| --- | ---: | ---: | ---: |
| 完整模型 | **3.62** | **3.89** | **3.76** |
| 去掉边长正则 Lₑ | 4.38 | 5.12 | 4.75 |
| 去掉交叉一致性 Lc | 6.43 | 7.01 | 6.72 |
| 去掉自身一致性 Ls | 6.88 | 7.69 | 7.29 |
| 去掉模板残差方案（原表 w/o OLS） | 11.45 | 12.37 | 11.91 |

**损失消融。** 移去边长约束，两组误差均升高。分别去掉体形回路 Lc 和姿态回路 Ls，DFAUST 误差从 3.89 mm 增至 7.01 和 7.69 mm。两种训练信号都有助于重建，表中没有单独测量姿态码里还保留多少身份信息。[原表 II][table2]

**模板残差消融。** 去掉模板基码加残差的方案，平均误差从 3.76 升到 11.91 mm，在这组删减实验中影响最大。作者没有在此表替换骨组划分策略，因此不能用这组数字评价“自动学分组”和固定分组谁更好。[消融 IV-C][ablation]

### 关键发现

1. **误差改善有一个直接参照。** 相比语义体形编辑基线 SemanticHuman，DHBR 的顶点误差在 SPRING 减少 **0.71 mm**，在 DFAUST 减少 **0.81 mm**，同时两套配置的参数量都更小。这些数值对应输入重建。[原表 I][table1]
2. **换姿能力的证据来自图像。** 图 5 展示跨人交换；图 6 将两张网格的体形、姿态码分别线性插值，按作者示例，同一列维持相近姿态，同一行维持相近体形。这拓展了重建表能说明的内容，但未给出换姿后的关节角误差、人体围度保持误差或按部位的干扰量。[图 5][fig5] · [图 6][fig6]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **解耦要能做一个可观察的操作。** 直接重建时，两路编码只要合作还原原样本即可。交换并重新编码后，系统还得从改变了另一因素的身体中取回所需信息。这个要求让“体形码和姿态码各自保留什么”有了可以检查的后果。[交换损失][cycles]
- **人体表面补充了关节看不到的量。** 相似的关节姿势可以对应很不同的体形。把全表面交给体形支路，同时让骨组约束姿态支路的输入范围，契合了换姿时希望保留的东西；最终视觉对照可以分开看轮廓与姿态。[图 2][fig2] · [图 5][fig5]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **拓扑是使用前提。** 螺旋卷积邻域、关节回归和顶点部位标签都依赖既定连接关系。作者明确指出，不同连接关系的数据需要分别训练，未经配准的点云和原始扫描也不能直接送入模型。[原文局限 V][limits]
- **动态数据集在这里提供单帧。** DFAUST 包含动作序列，但论文评估的是抽出的网格帧；损失没有速度、连续时间或接触项。因此它适合回答“某体形怎样摆出这个姿势”，将其用于动作序列还需验证相邻帧稳定性。[数据与协议][data] · [目标函数][loss]
- **局部独立性尚可进一步验证。** 图 5 交换整套姿态码。若要证明只换右肘就只影响右臂，一种后续测试是固定 β 与其余组，反复替换同一组 θ，分别报告目标关节角变化与非目标部位顶点漂移。原文的两张定量表没有这项检验。[姿态迁移][transfer] · [实验 IV][experiment]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **SemanticHuman（CVPR 2023）。** Sun 等的 *Learning Semantic-Aware Disentangled Representation for Flexible 3D Human Body Editing* 显式区分局部骨与形状语义，可编辑肢长、围度等属性。它是 DHBR 原表 I 的对照方法。DHBR 的作者、题名和模型均不同，其结构把体形汇总为一个 β，将骨组姿态分别编码。[SemanticHuman 会议原文][semantichuman] · [DHBR 原表 I][table1]
- **Unsupervised Shape and Pose Disentanglement for 3D Meshes（ECCV 2020）。** 该工作从未配对的网格学习形姿分离。DHBR 沿用其用近似刚性形变构造训练信号的思路，同时在姿态编码侧加入解剖分组。[前作项目页][unsup] · [DHBR 式 5–8][cycles]
- **SMPL（SIGGRAPH Asia 2015）。** SMPL 给出有统一拓扑、骨架与关节回归的人体模型，为 DHBR 的模板对齐和部位划分提供依据。这是理解本文“无监督”最重要的背景：模型从未配对样本学会换姿，解剖知识则来自预先给定的人体模型。[SMPL 项目][smpl] · [数据预处理][data]
- **与同批动作论文对读。** Gu 等的上下半身控制考察一段骨架历史能产生哪些不同未来；ViA 的跨角色重定向服务于动作识别，用跨视角、跨受试者表现检验表示。DHBR 的换姿则从两张静态网格出发，以对应顶点误差和姿态交换图作证。三者都称“解耦”，恰好提供了三个不同的检验对象。[上下半身可控预测](/blog/pr2024-disentangled-motion-prediction/) · [ViA 解读](/blog/ijcv2024-via/) · [DHBR 的交换实验][transfer]

<span id="reading-8" class="reading-anchor"></span>

## 来源

- Lu Wang、Xishuai Peng、S. Kevin Zhou，*Disentangled Human Body Representation Based on Unsupervised Semantic-Aware Learning*，arXiv:2505.19049v1。[论文记录][record] · [全文 HTML][html] · [原文 PDF][pdf]
- 编码与训练机制见图 1–3，数值见原表 I、II，跨人姿态交换与插值见图 5、6。[原文方法][method] · [原文实验][experiment]

</div>

[html]: https://arxiv.org/html/2505.19049v1
[pdf]: https://arxiv.org/pdf/2505.19049v1
[record]: https://arxiv.org/abs/2505.19049
[related]: https://arxiv.org/html/2505.19049v1#S2
[method]: https://arxiv.org/html/2505.19049v1#S3
[group]: https://arxiv.org/html/2505.19049v1#S3.SS2
[encoder]: https://arxiv.org/html/2505.19049v1#S3.SS3
[implementation]: https://arxiv.org/html/2505.19049v1#S3.SS5
[loss]: https://arxiv.org/html/2505.19049v1#S3.SS4
[cycles]: https://arxiv.org/html/2505.19049v1#S3.SS4.SSS2
[fig1]: https://arxiv.org/html/2505.19049v1#S3.F1
[fig2]: https://arxiv.org/html/2505.19049v1#S3.F2
[data]: https://arxiv.org/html/2505.19049v1#S4.SS1
[experiment]: https://arxiv.org/html/2505.19049v1#S4
[ablation]: https://arxiv.org/html/2505.19049v1#S4.SS3
[table1]: https://arxiv.org/html/2505.19049v1#S4.T1
[table2]: https://arxiv.org/html/2505.19049v1#S4.T2
[transfer]: https://arxiv.org/html/2505.19049v1#S4.SS4.SSS1
[fig5]: https://arxiv.org/html/2505.19049v1#S4.F5
[fig6]: https://arxiv.org/html/2505.19049v1#S4.F6
[limits]: https://arxiv.org/html/2505.19049v1#S5
[semantichuman]: https://openaccess.thecvf.com/content/CVPR2023/html/Sun_Learning_Semantic-Aware_Disentangled_Representation_for_Flexible_3D_Human_Body_Editing_CVPR_2023_paper.html
[unsup]: https://virtualhumans.mpi-inf.mpg.de/unsup_shape_pose/
[smpl]: https://smpl.is.tue.mpg.de/
