---
title: "[ICME2026] T-MOR：视频和文字怎样教骨架认动作？"
description: "从打网球的骨架片段出发，解释 T-MOR 的两阶段对比学习、DBSCAN 采样和三种识别方式。对照 ICME 作者稿与 arXiv 原表，区分纯骨架零样本、RGB 融合、少标注迁移和三维事件检测。"
pubDate: "2026-11-30T15:22:00+08:00"
badge: "Paper"
tags: ["T-MOR", "ICME 2026", "骨架动作识别", "动作表示", "零样本识别", "逐帧动作检测", "多模态对比学习", "PoseCap-1M", "UNIK", "ViCLIP", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">
<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**全文阅读**　[arXiv HTML（可翻译）][html] · [ICME 会议作者稿 PDF][confpdf] · [arXiv v1 PDF][pdf]

<details class="paper-meta"><summary>论文信息与两个阅读版本 · ICME 2026</summary>

*T-MOR: Learning Motion-Aware Skeleton Representations for Human Action Recognition*。作者是 Di Yang、Mahmoud Ali、Quan Kong、Gianpiero Francesca、François Brémond。arXiv v1 上传于 2026 年 6 月 19 日。IEEE ICME 2026 正式日程可按题名查到这篇论文（编号 2724），机构的录用清单和作者的出版目录也相符。[ICME 日程](https://api.conflux.events/public/83/program) · [机构录用记录][venue] · [作者出版目录][authorpub] · [arXiv 记录][abs]

两版都是 6 页。**看少标注迁移，用会议作者稿表 III；看三维事件检测，用 arXiv 表 IV。** 零样本识别在两版中分别是表 IV 和表 III。下文方法的图号和公式号默认指 arXiv v1，实验处单独注明版本。[会议稿第 5 页][conf5] · [arXiv §III-C][transfer]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

T-MOR 用三份互相对应的证据训练一个只读关节轨迹的骨架编码器：人怎样动、视频里发生了什么、这个动作怎样用语言描述。训练结束后，单给一段人体关节轨迹，就可以用同一个编码器识别整段动作、逐帧判断正在做什么，或从一组新类别名称里挑出最匹配的一项。[原文图 2、3][fig2] · [骨架编码器与任务接口][features]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　视频和语言模型能把“打网球”与球场、球拍和人物画面联系起来。骨架模型能直接观察肩、肘、腕和躯干的运动，在背景或衣着变化时仍有可用线索。两类模型各自看见了同一活动的一部分。[引言][intro]

**现有痛点**　原文图 1 展示了拔插头、给家具掸灰、锉指甲。画面中的插座、家具和指甲锉对人很有帮助，骨架里却只有关节轨迹；反过来，只看一张人物站在家具旁边的画面，也很难判断他是否正在掸灰。[原文图 1][fig1]

**核心矛盾**　希望部署时只传骨架，又希望编码器学会能迁移到新活动的语义。只用固定类别标签训练，很容易让编码器只擅长区分原数据集的动作；只做骨架增强，还可能把另一人做同一动作的片段当作负例推远。[引言][intro] · [对比样本怎样选][contrast]

**本文目标**　学习一个骨架编码器，换数据集后仍可复用。作者用冻结编码器只训练线性层、允许全量微调，以及不给目标任务训练样本的零样本分类，分别检验迁移能力。[原文 §III-A][classify] · [原文 §III-C][transfer]

**切入角度**　训练阶段可以取得同一片段的视频、骨架与动作描述。冻结已经学过视频与语言对应关系的 ViCLIP，让它给出两组参照向量；训练骨架网络去预测哪些片段或描述应与当前动作更相近。[原文 §II-A][features]

**核心 idea**　先让骨架表示认得同类运动、对得上配套视频，再把它和动作描述对齐。为避免不同片段被一概当成负样本，作者每轮训练后按骨架特征重新聚类，让下一轮的正负样本选择参考当前学到的运动相似性。[原文 §II-B][contrast]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

先沿图中的三路输入往下读。骨架分支从头训练，视频与文字分支输出固定的参照特征，各路特征经过可训练的投影再计算相似度。第一阶段用骨架和视频，第二阶段保留这两个目标并加入文本。图下方换到下游任务：同一套骨架特征可以汇总成整段表示，也可以保留时间轴逐帧读出。[原文图 3][fig3] · [式 5][eq5] · [式 9][eq9]

<figure class="reading-figure"><a href="/paper-notes/tmor/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/tmor/architecture.svg" alt="T-MOR 的骨架、视频与文字三路编码，基于骨架聚类的两阶段对比预训练，以及片段分类、逐帧检测与零样本类别匹配三个下游出口。" loading="lazy" /></a><figcaption>据 arXiv 图 2–3、式 1–9 和迁移实验重绘。实线顺着特征或训练阶段走，虚线表示聚类结果参与选择训练样本。下方画的是只给测试骨架的路径；加入 RGB 的零样本结果另见实验表。点击可放大。</figcaption></figure>

### 关键设计

1. **把“人怎样动”保留成单独的输入。** 输入骨架写成 T × J × C，即帧数、关节数和每个关节的坐标数；二维骨架的 C 为 2，三维为 3。原序列与经过随机时间裁剪、旋转得到的增强序列共享同一个 UNIK 编码器。它用 Transformer 和时序卷积提取跨关节、跨时间的特征。若再对时间和关节一起池化，一段长度可变的运动就得到一个可与视频、文字作比较的向量。[原文 §II-A][features] · [UNIK 作者实现][unik]

2. **先决定哪些片段值得被推远。** 假设两人分别在不同球场挥拍。按实例做对比学习时，另一段挥拍很可能被当作负例。T-MOR 在每个训练轮次结束时对全数据集的**片段级骨架向量**运行 DBSCAN 密度聚类。骨架与骨架对比时，同簇样本进入正例集合，从其他簇抽负例。簇的作用是改变训练配对；论文没有给簇命名，也没有把一段动作切成“准备、挥拍、收拍”三个原语。[原文式 1–3 及其说明][contrast]

3. **三种对齐各有具体的正例。** 骨架–骨架（MM）让增强视图与相近的运动靠近；骨架–视频（MV）以同一片段的画面为正例；骨架–文字（MT）以该片段配套的动作描述为正例。后两项的负例来自异簇骨架所对应的视频或描述。在投影空间里比较的是带温度缩放的余弦相似度。第一阶段优化 MM + MV，省去当前样本的动作文字标注，但仍使用预训练视频网络与配对视频；第二阶段优化 MM + MV + MT，把动作名称的可区分性也写入骨架特征。[原文式 4–9][contrast]

4. **池化方式决定还能回答什么。** 片段分类同时汇总关节和时间，再接一个分类器。逐帧检测只在关节维度做池化，从留下的每个时刻读取类别分数。零样本分类则把整段骨架向量与各候选动作的文本向量比较，选相似度最高者。这条路径需要一份候选名称或描述；任务给出的是一个类别，不能据此推断模型可以自由写动作解说。[原文 §II-A][features] · [零样本协议][transfer]

### 一个完整例子

原文图 2 用“打网球”展示零样本迁移。训练时，一个样本含挥拍的骨架序列、对应的视频以及动作描述。UNIK 读到的是关节轨迹；冻结的 ViCLIP 两个分支分别读画面和描述。投影和对比损失使这段轨迹同时靠近对应的视频、文字表示。球拍与球场的信息在视频分支可见，球拍的坐标没有被塞进人体骨架。[原文图 2][fig2] · [图 3][fig3]

到了测试时，给一段新骨架，同时备好若干候选文字。模型将整段运动汇总成一个向量，与候选逐一比较，图中最高分对应“打网球”。设想进一步问“**哪一帧击中了球？**”此时整段类别没有提供答案。逐帧分类头能标出哪些帧像某项活动；确认击球瞬间还需要球和球拍的对应证据或专门的事件标注。这个追问说明了类别识别与物理事件定位的差别，论文没有报告击球时刻误差。[零样本示意][fig2] · [逐帧检测设置][detect]

### 训练与推理

- **训练数据与监督颗粒度。** 作者构建 PoseCap-1M，收集超过一百万组同步视频、骨架和文本。图 1 展示的是对应整个片段的描述。训练使用这种片段对应关系；正文没有报告每句话对到哪个关节、哪一帧的标注。数据采集与筛选细节被指向附录，公开的 arXiv v1 源包不含该附录。[数据说明][dataset] · [数据示例][fig1] · [arXiv 源包][src]
- **更新哪些参数。** 两阶段都更新骨架编码器和投影层，视频、文本编码器始终冻结。下游线性探测冻结骨架主干；全量微调允许手头的数据更新它。原文的骨架推理从关节序列开始，若实际部署从摄像头开始，还要另计提取骨架的成本。[主干与投影][features] · [迁移设置][classify]
- **测试是否还要 RGB。** 表 I、II 的骨架迁移实验只给关节数据。零样本实验提供两个选项：只编码待识别的骨架，或额外读入同段 RGB，将视觉和骨架特征平均，再匹配候选类别。两项结果回答的是不同部署条件下能达到的识别率。[原文 §III-C][transfer]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**把预训练好的骨架编码器搬到新数据集后，能认出多少动作？** 表 I 的线性探测固定骨架编码器，只用目标数据集的标注训练一个分类层。全量微调则连同骨架编码器一起更新。两种设置测试时都只输入骨架。下表摘录相同 UNIK 骨干的结果，M、V、T 分别指预训练时使用动作、视频和文本，CS 和 CV 分别指跨人物、跨视角划分。数值为百分数，越高越好，破折号表示原表未报告。[原表 I](https://arxiv.org/html/2606.21607v1#S2.T1)

| 迁移方式 | 方法与预训练数据 | Smarthome CS | Smarthome CV2 | UAV-Human CS1 | UAV-Human CS2 | Penn Action |
|---|---|---:|---:|---:|---:|---:|
| 线性探测 | 随机初始化的 UNIK | 24.6 | 20.7 | 3.8 | 4.1 | 29.8 |
| 线性探测 | T-MOR，PoseCap-1M，M+V | 49.3 | 46.4 | 27.6 | 43.4 | 86.3 |
| 线性探测 | T-MOR，PoseCap-1M，M+V+T | **52.6** | **53.4** | **33.5** | **60.1** | **97.8** |
| 全量微调 | ViA，Posetics | 64.5 | 65.2 | 42.6 | 69.5 | 98.0 |
| 全量微调 | ViA，PoseCap-1M，作者复现 | 64.9 | 65.8 | 43.3 | — | — |
| 全量微调 | T-MOR，PoseCap-1M，M+V | 63.2 | 61.8 | 40.4 | 67.8 | 96.2 |
| 全量微调 | T-MOR，PoseCap-1M，M+V+T | **66.2** | **66.7** | **44.4** | **70.8** | **98.2** |

冻结骨干时，Penn Action 的 29.8 到 97.8 说明预训练特征已经携带足够多的类别信息。若要判断 T-MOR 比已有预训练方法多带来了多少收益，应读表的下半部分。作者在同一数据、同一 UNIK 骨干上复现了 ViA，全量微调后 T-MOR 在 Smarthome CS、CV2 和 UAV-Human CS1 上分别领先 **1.3、0.9、1.1 个百分点**。[迁移协议与复现说明](https://arxiv.org/html/2606.21607v1#S3.SS1)

**保留时间轴后，能否在长序列中识别正在发生的动作？** TSU 和 Charades 评测逐帧检测。下表按百分数列出逐帧平均精度均值（mAP），越高越好。线性探测与全量微调的数字分开比较；原表线性探测行所列 TSU 的 13.1K、Charades 的 40.2K 对应这一设置中参与训练的参数。[原表 II](https://arxiv.org/html/2606.21607v1#S2.T2) · [TSU 的逐帧评测说明](https://github.com/dairui01/Toyota_Smarthome/blob/main/pipline/README.md)

| 迁移方式 | 方法与预训练条件 | TSU CS | TSU CV | Charades mAP |
|---|---|---:|---:|---:|
| 线性探测 | 随机初始化的 UNIK | 8.1 | 6.9 | 6.1 |
| 线性探测 | T-MOR，M+V | 19.8 | 12.6 | 11.3 |
| 线性探测 | T-MOR，M+V+T | **23.2** | **19.4** | **16.6** |
| 全量微调 | 无预训练的 UNIK | 28.2 | 11.0 | 18.6 |
| 全量微调 | SD-TCN，同一 PoseCap-1M、UNIK，作者复现 | 31.2 | 22.8 | 16.5 |
| 全量微调 | T-MOR，M+V | 33.4 | 21.9 | 18.3 |
| 全量微调 | T-MOR，M+V+T | **38.3** | **23.6** | **26.0** |

在 Charades 上，只加视频的版本全量微调后为 18.3，与无预训练的 18.6 接近；加入文本后升至 26.0。这个对照限定了“三模态有用”的含义，增益取决于任务和训练目标。[原表 II](https://arxiv.org/html/2606.21607v1#S2.T2)

**零样本时还需要哪些输入？** 作者把候选动作描述编码成类别向量，再按相似度选类别。以下为三个划分的 Top-1 准确率。表中“仅骨架”指待识别样本的输入；两行 T-MOR 均使用候选类别文本。最后一行还从测试视频提取 RGB 特征，与骨架特征取平均。[arXiv 表 III 与融合方式](https://arxiv.org/html/2606.21607v1#S3.SS3) · [ICME 作者稿表 IV，第 5 页](https://www-sop.inria.fr/members/Francois.Bremond/Postscript/ICME26_TMOR.pdf#page=5)

| 方法 | 测试样本输入 | Smarthome CS | Smarthome CV2 | Penn Action |
|---|---|---:|---:|---:|
| MotionCLIP | 动作 | 2.6 | 2.2 | 6.1 |
| XCLIP | 视频 | 16.5 | 14.8 | 72.7 |
| ViCLIP | 视频 | 15.4 | 14.6 | 74.3 |
| T-MOR | 骨架 | 14.5 | 7.0 | 69.5 |
| T-MOR | 骨架 + RGB | **21.9** | **17.4** | **80.9** |

**少标注迁移和三维事件检测。** 两个公开版本在这里互补。ICME 作者稿的表 III 随机抽取目标训练集 **5% 或 10% 的标注样本**，每个类别的样本数随抽样结果变化。下表列 T-MOR 两行，作为参照，5% 标注时 ViA 在 Smarthome CS 得 38.6，MS-TCT 在 Charades 得 10.1。[ICME 作者稿表 III，第 5 页](https://www-sop.inria.fr/members/Francois.Bremond/Postscript/ICME26_TMOR.pdf#page=5)

| 可用目标标注 | Smarthome CS | Smarthome CV2 | TSU CS | TSU CV | Charades mAP |
|---|---:|---:|---:|---:|---:|
| 5% | 43.7 | 44.6 | 28.0 | 18.8 | 15.8 |
| 10% | 50.1 | 51.5 | 30.7 | 20.3 | 19.1 |

arXiv v1 的表 IV 另报 PKU-MMD 跨人物划分的三维骨架事件检测。这里用预测时间段与真实时间段的重叠比例（IoU）判定匹配，阈值 0.1、0.3、0.5 下 T-MOR 的事件级 mAP 分别为 **94.3、93.2、90.7**。在最严格的 0.5 阈值上，表中最接近的骨架方法 Window proposal 为 90.4，两者相差 0.3 个百分点。这个结果应与 TSU 的逐帧检测分开阅读。[arXiv 表 IV](https://arxiv.org/html/2606.21607v1#S3.T4)

### 消融实验

作者固定下游骨干做线性探测，切换预训练数据和损失。MM 比较骨架与骨架，MV 比较骨架与视频，MT 比较骨架与动作类别描述。下表完整列出原表 V，各行的两个数依次回答“能否认出整段动作”和“能否在长序列中逐帧检出动作”。[原表 V](https://arxiv.org/html/2606.21607v1#S3.T5)

| 预训练数据 | 对比目标 | Smarthome CS 分类 | TSU CS 检测 |
|---|---|---:|---:|
| 无 | 无 | 24.6 | 8.1 |
| PoseCap-1M | MM | 42.5 | 12.8 |
| PoseCap-1M | MV | 46.3 | 16.3 |
| PoseCap-1M | MT | 49.0 | 18.6 |
| Posetics | MM + MV | 42.6 | 12.5 |
| Posetics | MM + MV + MT | 49.6 | 18.8 |
| PoseCap-1M | MM + MV | 49.3 | 19.8 |
| PoseCap-1M | MM + MT | 51.5 | 21.7 |
| PoseCap-1M | MM + MV + MT | **52.6** | **23.2** |

- **只改变新增的监督信号。** 在 PoseCap-1M 上，向 MM + MV 加入文本对齐，两项分数分别增加 **3.3 和 3.4 个百分点**。向 MM + MT 加入视频对齐，分别增加 **1.1 和 1.5 个百分点**。文本监督在这两组任务上提供了更大的额外收益。[原表 V](https://arxiv.org/html/2606.21607v1#S3.T5)
- **保持损失相同，更换预训练数据。** 三项损失全部保留，Posetics 换成 PoseCap-1M 后，分类从 49.6 升到 52.6，检测从 18.8 升到 23.2。两个数据集还在规模、动作分布和标注上有差别，表中只能量化整组更换的效果。[原表 V](https://arxiv.org/html/2606.21607v1#S3.T5)

### 关键发现

1. **语言监督可以留在骨架表示里。** 预训练引入文本后，即使下游分类器只能读冻结的骨架特征，UAV-Human CS2 也从 43.4 升到 60.1。这是检验测试时能否从骨架单独受益的直接对照。[原表 I](https://arxiv.org/html/2606.21607v1#S2.T1)
2. **开放类别识别仍受输入限制。** Penn Action 的纯骨架零样本成绩为 69.5，低于 ViCLIP 视频输入的 74.3。补回 RGB 后达到 80.9。三项数值一起看，才能区分骨架自身的迁移能力与测试时多模态融合的收益。[零样本对照](https://arxiv.org/html/2606.21607v1#S3.T3)
3. **损失组合的贡献有定量依据，聚类本身的净收益仍不明确。** 表 V 比较了哪些模态彼此对齐，没有列出其余设置相同、仅关闭 DBSCAN 的一行。正文另提到扩大负样本队列有益、UNIK 在所测骨干中取得最高准确率，但公开六页正文未给出对应的队列长度、训练时间和逐项数值。[消融讨论](https://arxiv.org/html/2606.21607v1#S3.SS4)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **用冻结后的读出来判断语言是否真的帮到了骨架。** 只展示三路融合取得高分，很难知道模型是否仍在靠画面猜类别。表 V 改为只给冻结的骨架表示训练一个线性层，在相同数据上比较有没有动作–文字对齐。新增语言监督后，Smarthome CS 仍从 49.3 升到 52.6，这才是“取走视频和样本文字后，训练收益还在”的证据。[原表 V][tab5]
- **表示能迁移到不同时间尺度。** 整段池化服务于“他在做什么”，保留时间轴服务于“这一帧在做什么”。这比仅报告一项片段分类准确率更能检验动作编码器的用途。反过来，逐帧任务仍训练了对应的分类层，不能把时间定位能力全归于片段级文本对齐。[任务接口][features] · [原表 II][tab2]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **动作名称有时取决于手里拿着什么。** 同一段挥臂可能是在挥拍，也可能是空手模仿。骨架能利用常见运动模式，却无法补回没有观测到的球拍。Smarthome CV2 的零样本对照尤其直观：只用骨架得 7.0%，加入 RGB 后为 17.4%。这说明画面对该设置有帮助；原表没有进一步分解收益来自物体、背景还是其他线索。[原表 III][ztable]
- **DBSCAN 聚出了什么，仍需要单独检验。** 同簇可能因为动作类似，也可能因为视角或姿态相似。区分这些原因的一种后续实验，是固定数据、编码器与三项损失，只替换负样本选择，再按“同动作异视角”“相近动作异物体”分别检查错误。表 V 现有消融足以比较训练模态组合，无法独立量出聚类的贡献。[聚类定义][contrast] · [消融讨论][abl]
- **跨数据集的“可迁移”有具体范围。** 这里检验的是人体关节序列在不同数据集上的分类与时序检测，也包含一个三维骨架评测。论文没有测任意骨骼拓扑、向另一种角色重定向或从文本生成动作；没有动作解码器可直接输出连续的新运动。[输入定义][features] · [3D 事件检测][pku]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **UNIK 与 ViA。** UNIK 提供本文使用的骨架网络。ViA 用不同人体之间的动作重定向构造预训练任务，希望表征保留动作、削弱视角或表演者差异。T-MOR 改为从配对视频和动作描述取得监督。作者还在同一 UNIK 和同一 PoseCap-1M 上重做 ViA，用来区分改变训练方法与换用更多数据的收益。[UNIK 项目][unik] · [ViA 原文][via] · [本文原表 I][tab1]
- **ViCLIP。** 它既是 T-MOR 的老师，也是零样本实验里的视频基线。前一个角色在训练时提供视频和文本两组固定参照特征，后一个角色在测试时直接看 RGB 识别动作。读表时，只有先明确可见输入，才能判断骨架独自学到了多少。[ViCLIP 作者资料][viclip] · [本文原表 III][ztable]
- **HuMoCon（CVPR 2025）。** 两篇都利用配对视频与人体动作。HuMoCon 用帧级对齐和速度重建训练编码器，再接语言模型回答“哪只手在动”等问题。T-MOR 的语言是对比训练的参照以及零样本分类的候选项，主要输出类别分数。若关心视频和骨架是在何种时间尺度上对齐，两篇适合对读。[HuMoCon 原文][humocon] · [站内 HuMoCon 解读](/blog/cvpr2025-humocon/)
- **LAC（ICCV 2023）。** 同一研究团队的 LAC 把多个动作合成到一条序列，用可重叠的合成训练信号学习逐帧识别。T-MOR 用真实同步片段的跨模态对比学习，再保留骨架时间轴接检测头。如果目标是区分同时发生的局部动作，LAC 的训练设计与 T-MOR 的片段级语义监督提供了两种具体对照。[LAC 原文][lac] · [站内 LAC 解读](/blog/iccv2023-lac/)

<span id="reading-8" class="reading-anchor"></span>

## 来源

- **论文与版本。** [作者所在机构的录用清单][venue] · [合著者出版目录][authorpub] · [会议作者稿][confpdf] · [arXiv 版本记录][abs] · [可翻译 HTML][html]
- **早期长稿。** 同组作者在 2025 年以 *Revisiting Human Action Recognition: A Motion-Aware Perspective with Transferable Skeleton Representations* 为题登记了一份 37 页的 T-MOR 稿件。上文表号和数值取自 2026 年两份六页稿。[SSRN 记录](https://doi.org/10.2139/ssrn.5644021) · [Crossref 书目记录](https://api.crossref.org/works/10.2139/ssrn.5644021)
- **实现与数据状态。** 截至 2026 年 11 月 30 日，在两份论文及核查到的作者公开入口中，尚未找到 T-MOR 专用训练代码、模型权重或 PoseCap-1M 下载地址。可公开取得 UNIK 和 ViCLIP 的基础实现。本文依据原文和作者表格整理，未重新训练或测量推理速度。[第一作者主页][author] · [UNIK][unik] · [ViCLIP][viclip]

</div>

[abs]: https://arxiv.org/abs/2606.21607
[html]: https://arxiv.org/html/2606.21607v1
[pdf]: https://arxiv.org/pdf/2606.21607v1
[src]: https://arxiv.org/src/2606.21607v1
[venue]: https://3ia.univ-cotedazur.eu/research/scientific-excellence/accepted-papers-at-top-tier-conferences
[authorpub]: https://www-sop.inria.fr/members/Francois.Bremond/topicsText/myPublications.html
[author]: https://walker1126.github.io/
[confpdf]: https://www-sop.inria.fr/members/Francois.Bremond/Postscript/ICME26_TMOR.pdf
[conf5]: https://www-sop.inria.fr/members/Francois.Bremond/Postscript/ICME26_TMOR.pdf#page=5
[intro]: https://arxiv.org/html/2606.21607v1#S1
[fig1]: https://arxiv.org/html/2606.21607v1#S1.F1
[fig2]: https://arxiv.org/html/2606.21607v1#S1.F2
[fig3]: https://arxiv.org/html/2606.21607v1#S2.F3
[features]: https://arxiv.org/html/2606.21607v1#S2.SS1
[contrast]: https://arxiv.org/html/2606.21607v1#S2.SS2
[dataset]: https://arxiv.org/html/2606.21607v1#S2.SS3
[eq5]: https://arxiv.org/html/2606.21607v1#S2.E5
[eq9]: https://arxiv.org/html/2606.21607v1#S2.E9
[classify]: https://arxiv.org/html/2606.21607v1#S3.SS1
[detect]: https://arxiv.org/html/2606.21607v1#S3.SS2
[transfer]: https://arxiv.org/html/2606.21607v1#S3.SS3
[abl]: https://arxiv.org/html/2606.21607v1#S3.SS4
[tab1]: https://arxiv.org/html/2606.21607v1#S2.T1
[tab2]: https://arxiv.org/html/2606.21607v1#S2.T2
[ztable]: https://arxiv.org/html/2606.21607v1#S3.T3
[pku]: https://arxiv.org/html/2606.21607v1#S3.T4
[tab5]: https://arxiv.org/html/2606.21607v1#S3.T5
[unik]: https://github.com/YangDi666/UNIK
[via]: https://arxiv.org/abs/2209.00065
[viclip]: https://github.com/OpenGVLab/InternVideo/blob/main/Data/InternVid/README.md
[humocon]: https://arxiv.org/html/2505.20920v1
[lac]: https://arxiv.org/abs/2308.14500
