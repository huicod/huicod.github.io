---
title: "[ICCV2025] VASOT：两段视频怎样互相对齐，并学出各自的动作阶段？"
description: "解读 Joint Self-Supervised Video Alignment and Action Segmentation。通过倒水与装配例子拆解 VAOT 的帧间对应、ASOT 的动作原型、三份软标签，以及联合训练为何更有利于分段。"
pubDate: "2026-12-02T14:30:00+08:00"
badge: "Paper"
tags: ["VASOT", "VAOT", "ASOT", "ICCV 2025", "视频对齐", "时序动作分割", "自监督学习", "最优传输", "动作理解", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />

<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**全文阅读**　[可翻译的英文 HTML（含附录）][html] · [会议版 PDF][pdf] · [作者项目与视频][project] · [VAOT 对齐代码][vaot] · [VASOT 联合训练代码][vasot]

<details class="paper-meta"><summary>论文信息与阅读范围 · ICCV 2025</summary>

*Joint Self-Supervised Video Alignment and Action Segmentation*。作者为 Ali Shah Ali、Syed Ahmed Mahmood（共同一作）、Mubin Saeed、Andrey Konin、M. Zeeshan Zia、Quoc-Huy Tran，来自 Retrocausal。本文按 ICCV 2025 会议版与 arXiv v3（2025-12-05）解读，实验数值来自作者报告，训练、预测与评分逻辑对照了公开源码。[会议版][pdf] · [版本记录][abs]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**如果两个人倒水的速度不同，要找出他们何时都开始倾斜容器，可以让两段视频互相提供参照。** VAOT 学每一帧在另一条视频中对应哪里；VASOT 再让每一帧选择一个共享的动作原型。前者保留同一动作内部的细微进度，后者把相邻且选择同一原型的帧连成动作段。[原文图 1][overview]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　把一段视频认作“倒水”只需要整段的标签。若要比较两次操作，还要知道两个人分别在哪一帧取杯、倾斜、放回。视频对齐研究两条时间轴之间的对应；时序动作分割研究一条时间轴内部的阶段划分。[原文 §1][intro]

**现有痛点**　同一个人拿起和放下杯子时，画面里的手与杯子可能很接近。仅比较外观容易混淆；按视频播放百分比硬对齐，又会在其中一人停顿或重复操作时出错。逐帧标注能区分这些情况，但要为每次执行都标出边界，代价很高。[原文 §1、§3.1][alignment]

**核心矛盾**　“都在倒水”足以让两帧共享阶段标签，却不足以判断它们是刚开始倾斜，还是已经倒完。两项任务需要共享动作线索，同时保留不同的时间粒度。[原文 §3.2.1][joint]

**本文目标**　在训练帧编码器时省去逐帧动作标签，让同一模型既能提供跨视频对应，也能输出每条视频的动作簇序列。论文分别检验这两种能力，以及它们是否相互促进。[原文 §3.2、§4][joint]

**切入角度**　把两项任务都写成“分配”。对齐时把一条视频的帧分给另一条视频的帧；分段时把帧分给少数共享的原型。两种分配的列含义不同，对列总量的约束也应不同。[方法图 2][fig2]

**核心 idea**　先依据外观和时间结构，算出比逐帧最近邻更一致的软分配，再把它作为训练目标，教帧编码器自己输出类似的匹配分数。换一种说法，结构化求解器产生监督，神经网络学习表示。[原文式 3–7][joint]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

取同类活动的两次执行 X、Y，分别采样 N、M 帧，共用一个编码器。一次联合训练产生三张表：一张 N × M 的跨视频对应表，两张 N × K、M × K 的帧到动作原型分配表。**三张表的交点是共享的帧特征。** 对齐表给同一阶段内部提供细粒度参照，两张分段表则让不同视频能复用同一组阶段编号。[原文图 2、式 7][fig2]

<figure class="reading-figure"><a href="/paper-notes/vasot/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/vasot/architecture.svg" alt="两条时间轴经过同一帧编码器，蓝色 VAOT 支路计算帧与帧的对应，绿色 ASOT 支路计算每条视频与动作原型的对应。三份固定软标签共同监督编码器。底部区分跨视频检索和单视频动作分段的评测。" loading="lazy" /></a><figcaption>据原文图 2(b) 和式 7 重绘，可点击放大。沿蓝线读一行，列是另一条视频的时刻；沿绿线读一行，列是共享的动作原型。两条支路在训练损失处汇合。</figcaption></figure>

### 关键设计

1. **VAOT 同时比较帧的外观与周围动作的进展。** 对 X 的第 i 帧和 Y 的第 j 帧，直接代价包含特征余弦距离，以及相对进度差 ρ·|i/N − j/M|。后者对相近播放进度有软偏好。另一项 Gromov–Wasserstein 结构代价看的是两对匹配：若 X 中的两帧紧邻，却被分别送到 Y 中相隔很远的时刻，就增加代价。前一项问“这两帧在哪儿”，后一项问“它们的邻居还能否对得上”。这套目标允许局部调整和顺序变化。[原文 §3.1.2、式 3–4][fgw]

2. **给难以对应的帧留一个去处。** VAOT 用平衡最优传输，让两侧各自的帧获得规定的分配总量，避免大量帧全挤到一个相似姿势。遇到另一条视频里没有的等待或背景画面，匹配表有一个虚拟行和一个虚拟列可以承接它们。作者对传输目标加熵正则，用投影镜像下降求解；利用时间邻域的结构后，每次迭代复杂度为 O(NM)，作者报告通常少于 25 次迭代。[原文 §3.1.2][fgw]

3. **ASOT 允许不同动作占用不同长度。** 两条视频共享 K 个可学习向量。每一帧都要在原型上分配权重，但“拿起容器”可以很短，“持续倒水”可以很长。动作原型一侧采用部分非平衡传输，使每种动作无需分到等量帧；时间结构鼓励相邻帧形成连贯片段。推断时，每帧取分配权重最大的原型，原型编号变化处就是预测边界。[原文 §3.2.1][joint] · [公开实现的分段与读出][train]

4. **把最优传输算出的表当软标签。** 帧特征直接做点积、温度缩放和归一化，产生网络当前的预测 P；求解器给出融合时间结构的目标 T。用交叉熵让 P 靠近 T，梯度更新编码器和相关原型，T 本身停止梯度。一条跨视频损失加上两条分段损失构成式 7，默认对齐项与两条分段项之和的系数均为 1。三个任务项通过共享表示交换信息。[原文式 5–7][joint] · [训练代码][train]

### 一个完整例子

设 X 是一次连续倒水，Y 的操作者拿起容器后停了一下。下面用 **4 帧、5 帧、3 个原型**示意矩阵形状，帧数、编号和动作名称仅用于讲解。[作者 Pouring 可视化][qual]

1. 编码后，X 有 4 个帧向量，Y 有 5 个。看 4 × 5 对齐表中 X 刚开始倾斜的那一行，候选既有 Y 中稍晚出现的倾斜，也可能有外观相近的放回姿势。前后帧怎样匹配，会共同影响这一行的分配。
2. 同一批向量再进入分段分支，得到 4 × 3、5 × 3 两张表。Y 中连续两帧倾斜可以都选原型 2。于是模型仍能用帧对应细分这两帧的进度，却可以把它们归在同一个动作段。
3. 最后用户若要找“另一条视频里哪一帧最像这一帧的操作进度”，就读跨视频对应。若只要切开 Y，就读 Y 自己的原型序列。模型交付的是簇编号；“倾斜容器”是人对这个簇的命名。[作者代码][train]

### 训练与推理

| 环节 | 输入与读出 | 对理解实验的意义 |
|---|---|---|
| 视频对齐实验 | ResNet-50 帧编码器；Pouring 采 40 帧，Penn Action 和 IKEA ASM 采 20 帧 | 在训练集学表示，在验证集检验。阶段分类另用带标签的训练视频拟合 SVM，进度评估使用线性回归 |
| 动作分割实验 | 预提取的逐帧特征经两层 MLP，每条训练视频采 256 帧；K 取数据集真实动作类数 | 在同一批无标注视频上拟合与评测。主表对全数据集的预测簇与人工类别做匈牙利匹配，逐视频匹配另列在附录 |
| 使用模型 | 对齐需要两条序列；给单条序列分段只需其帧特征和学到的原型 | 作者预测代码虽将 X、Y 成对送入，但对两条序列分别求解各自的帧到原型分配 |

原文分别为两类基准选择与各自领域基线可比的编码器。Penn Action、Breakfast、YouTube Instructions 的主实验按活动训练、再做平均。读“联合模型”时应对应到一次具体训练配置。[实验设置与附表 4–5][settings] · [分割仓库说明][vasot] · [阶段分类代码][svm]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**视频对齐。** 下表摘自原表 2。Acc@1.0 表示冻结编码器后，用全部训练视频的帧标签训练阶段分类器，在验证集上计算准确率；AP@5 衡量查询帧在前五个检索结果中的阶段匹配。两者均越高越好。[原表 2][t2] · [阶段分类评测][svm]

| 数据集 | 方法 | Acc@1.0 ↑ | AP@5 ↑ |
|---|---|---:|---:|
| Pouring | VAVA / VAOT / VASOT | 92.45 / **94.63** / 93.04 | 90.05 / **91.34** / 91.03 |
| Penn Action | VAVA / VAOT / VASOT | 84.48 / 86.92 / **87.66** | 81.52 / **81.62** / 78.85 |
| IKEA ASM | VAVA / VAOT / VASOT | 29.10 / **38.64** / 31.02 | 26.42 / **31.49** / 30.29 |

**动作分割。** 原表 3 的全数据集匹配口径。各格顺序为 MoF（逐帧正确率）/ F1 / mIoU（平均交并比），均越高越好。50 Salads 的 Mid 与 Eval 分别使用 19 类与 12 类动作。[原表 3][t3]

| 数据集 | ASOT，仅分割 | VASOT，联合训练 |
|---|---:|---:|
| Breakfast | 56.1 / 38.3 / 18.6 | 57.5 / 39.0 / 18.8 |
| YouTube Instructions | 52.9 / 35.1 / 24.7 | 53.2 / 35.7 / 25.2 |
| 50 Salads，Mid | 46.2 / 37.4 / 24.9 | 47.2 / 41.3 / 26.1 |
| 50 Salads，Eval | 59.3 / 53.6 / 30.1 | 60.6 / 57.4 / 34.5 |
| Desktop Assembly | 70.4 / 68.0 / 45.9 | 70.9 / **75.1** / 49.3 |

**F1 的具体含义。** 作者的公开评分函数默认在每个真值动作段里随机抽 15 帧，超过半数预测到匹配类别时记一次命中，重复 50 轮后计算 F1。因此 Desktop Assembly 上的 +7.1 分有明确的段内识别含义；这个数字不能直接换算为动作边界提前或推迟了多少帧。[指标代码][metrics]

### 消融实验

原表 1 在 IKEA ASM 上改变 VAOT 的一项设计，保留其余设置。[原表 1][t1]

| VAOT 设置 | Acc@1.0 ↑ | AP@5 ↑ |
|---|---:|---:|
| 完整模型 | **38.64** | **31.49** |
| 去掉邻域结构项 | 37.81 | 27.54 |
| 去掉相对时间位置先验 | 17.84 | 15.63 |
| 用完全非平衡分配替代平衡分配 | 25.24 | 15.49 |
| 去掉虚拟帧 | 36.10 | 29.57 |

**损失权重。** 作者固定分段权重，在 Desktop Assembly 上逐步加大对齐权重，分割成绩随之提高，在权重约为 1 后趋稳。相反，在 Pouring 上加大分段权重，对齐指标没有持续提升。[原图 3(e–f)][sensitivity]

### 关键发现

1. **细粒度监督对粗粒度分段更有帮助。** 与 ASOT 比，VASOT 在原表 3 的五个设置上 F1 均有提升；反过来，在 IKEA ASM，加入分段使对齐模型的阶段分类从 38.64 降至 31.02。作者认为，阶段内部的细微进度可以帮助区分动作，一枚阶段编号能回馈给精细对齐的信息却有限。这个解释与结果相符，实验没有单独识别其因果机制。[原表 2][t2] · [原表 3][t3]
2. **有步骤变化的活动仍受益于相对时间。** 在家具装配上，移除位置先验使 Acc@1.0 下降 20.80 个百分点。这说明“通常在相似进度做相似事情”在该数据集上是强线索；论文没有给出刻意打乱整段步骤后仍保持性能的证据。[原表 1][t1]
3. **共享编码器的资源收益可量化。** 作者在 RTX 3090 Ti 上比较联合模型与分别训练 VAOT、ASOT 的总和。Pouring 从 **216 MB、162 分钟**降为 **108 MB、116 分钟**；Desktop Assembly 从 **571 KB、21 分钟**降为 **287 KB、15 分钟**。容量一列指存储的模型大小。[附录 A.7][cost]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **可以把阶段分类和动作进度分开验证。** 作者用 Penn Action 的一帧“球棒后摆到极限”做查询。图中 VAOT 返回的五帧都处在后摆阶段，LAV 返回的五帧都在击球。这个具体查询揭示了只识别出“正在打棒球”仍会漏掉什么；总体表现要结合表 2 的检索指标阅读。[附录图 7][qual]
- **先决定“每一列是什么”，再决定该怎么约束它。** 另一段视频的帧应该获得覆盖，动作原型却可能覆盖完全不同的时长。同样是最优传输，列表示的实体一变，平衡约束的选择就会改变。[原文 §3.2.1][joint]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **阶段数和阶段名称来自不同环节。** 训练预先知道 K；模型能给每帧一个簇号，评测才把簇号与人工类别对应。若部署到步骤数未知的新活动，仍要决定原型数，还要解释簇所对应的行为。[原文 §4][experiments]
- **分割主表衡量已见无标注视频上的恢复能力。** 它和对齐任务的独立验证集属于两种协议。附录逐视频重新匹配又放宽了“同一簇号跨视频有一致含义”的要求。三种口径应分别阅读。[实验设置][experiments] · [附录 A.5][pervideo]
- **复现时需要核对原型起点。** 正文写明用 K-means 初始化动作原型，而公开分割训练类的构造函数用归一化随机向量创建原型，并支持加载检查点。本文未运行原作者训练；单看该构造函数无法确定论文各次实验实际使用的起点。[原文 §4][experiments] · [公开训练入口][train]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **VAVA** 也使用最优传输和虚拟帧来处理视频间的缺失对应。VAOT 进一步让目标函数考虑两条时间轴内部的邻接关系，可对照 IKEA ASM 的检索和阶段分类结果。[原文相关工作及引文][related] · [原表 2][t2]
- **ASOT（CVPR 2024）** 提出时间一致的非平衡最优传输，把一条视频的帧分配给动作原型。VASOT 直接复用这条分割支路，再用另一条视频为共享编码器增加训练信号。[ASOT 原论文][asotpaper] · [VASOT 方法][joint]
- **CASA（CVPR 2022）** 同样关心两次执行在时间上哪里对应。CASA 通过四维骨架增强构造训练信号；VASOT 从视频帧表示出发，并显式学习多条视频可复用的动作原型。若要分析跨演员的某次转身进度与整段活动的阶段划分，可以分别参考这两种设计。[站内 CASA 解读](/blog/cvpr2022-casa/) · [VASOT 方法图][fig2]
- **对动作研究的启发。** 若要把逐帧表示用于动作生成中的阶段控制，可以先检验两个独立问题：同一原型能否跨执行覆盖同一阶段，以及阶段内部的帧能否按进度找回。VASOT 提供了检验这两点的办法；它的输出是视频对应与分段，没有将阶段标签解码为人体动作。[实验协议][experiments]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[ICCV 会议版 PDF][pdf] · [arXiv v3 全文及附录][html] · [Retrocausal 项目页][project] · [VAOT 代码][vaot] · [VASOT 代码][vasot]

</div>

[html]: https://arxiv.org/html/2503.16832v3
[pdf]: https://openaccess.thecvf.com/content/ICCV2025/papers/Ali_Joint_Self-Supervised_Video_Alignment_and_Action_Segmentation_ICCV_2025_paper.pdf
[abs]: https://arxiv.org/abs/2503.16832
[project]: https://retrocausal.ai/joint-self-supervised-video-alignment-and-action-segmentation/
[vaot]: https://github.com/trquhuytin/VAOT-ICCV25
[vasot]: https://github.com/trquhuytin/VASOT-ICCV25
[train]: https://github.com/trquhuytin/VASOT-ICCV25/blob/3f738f3697f37009a4ced6015d905423fb9f55a9/src/train.py
[metrics]: https://github.com/trquhuytin/VASOT-ICCV25/blob/3f738f3697f37009a4ced6015d905423fb9f55a9/src/metrics.py
[svm]: https://github.com/trquhuytin/VAOT-ICCV25/blob/daec4a6d05fef827e19a69ce505423ee4a1ad0e8/evals/phase_classification.py
[intro]: https://arxiv.org/html/2503.16832v3#S1
[overview]: https://arxiv.org/html/2503.16832v3#S1.F1
[related]: https://arxiv.org/html/2503.16832v3#S2
[alignment]: https://arxiv.org/html/2503.16832v3#S3.SS1
[fgw]: https://arxiv.org/html/2503.16832v3#S3.SS1.SSS2
[fig2]: https://arxiv.org/html/2503.16832v3#S3.F2
[joint]: https://arxiv.org/html/2503.16832v3#S3.SS2
[experiments]: https://arxiv.org/html/2503.16832v3#S4
[t1]: https://arxiv.org/html/2503.16832v3#S4.T1.fig1
[t2]: https://arxiv.org/html/2503.16832v3#S4.T2.fig1
[t3]: https://arxiv.org/html/2503.16832v3#S4.T3
[sensitivity]: https://arxiv.org/html/2503.16832v3#S4.F3
[settings]: https://arxiv.org/html/2503.16832v3#A1.SS1
[pervideo]: https://arxiv.org/html/2503.16832v3#A1.SS5
[qual]: https://arxiv.org/html/2503.16832v3#A1.SS6
[cost]: https://arxiv.org/html/2503.16832v3#A1.SS7
[asotpaper]: https://openaccess.thecvf.com/content/CVPR2024/papers/Xu_Temporally_Consistent_Unbalanced_Optimal_Transport_for_Unsupervised_Action_Segmentation_CVPR_2024_paper.pdf
