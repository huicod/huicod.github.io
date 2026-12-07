---
title: "[NeurIPS2025] RoPECraft：把参考视频的运动写进旋转位置编码"
description: "解读 RoPECraft: Training-Free Motion Transfer with Trajectory-Guided RoPE Optimization on Diffusion Transformers。用黑天鹅与小船串起二维光流、Wan 视频潜空间的速度和傅里叶相位，并核对 DAVIS 上运动方向、轨迹距离与文本一致性的差异。"
pubDate: "2026-12-07T17:02:00+08:00"
badge: "Paper"
tags: ["RoPECraft", "NeurIPS 2025", "视频运动迁移", "旋转位置编码", "RoPE", "光流", "流匹配", "Wan2.1", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML 全文][html] · [会议原文 PDF][pdf] · [作者的视频对照][demo] · [实现与复现命令][code]

<details class="paper-meta"><summary>论文信息 · NeurIPS 2025 主会</summary>

<em>RoPECraft: Training-Free Motion Transfer with Trajectory-Guided RoPE Optimization on Diffusion Transformers</em>。作者为 Ahmet Berke Gökmen、Yiğit Ekin、Bahri Batuhan Bilecen 和 Aysegul Dundar。下文依据 NeurIPS 正式论文、含技术附录的 arXiv v2 和公开生成脚本。研究任务是参考视频驱动的文本到视频生成，输出为视频帧。[会议记录][venue] · [arXiv 版本记录][abs]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

给一段黑天鹅在水上游动的视频，再写一句「穿鸭子服装的孩子划着小船」。RoPECraft 把天鹅移过画面的方式写进视频模型的**旋转位置编码**（RoPE），让原本在固定格点上计算的注意力能跟随运动。随后在生成的前几步，依据参考视频继续微调位置编码，帮助小船沿参考路径移动，同时让文本决定画面里出现什么。[作者的黑天鹅与小船视频][swan] · [原文图 3][fig3]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　文本到视频模型能按提示词画出正在移动的主体。若用户已经有一段参考视频，想重用其中的位移、朝向或镜头运动，文字很难逐帧交代路径。以往方法尝试从特征、注意力或光流中提取运动，再引导生成器。[引言与相关工作][intro]

**现有痛点**　一辆摩托车可能沿参考方向从画面左侧移到右侧，车头却朝左。即使选中了正确的大致轨迹，主体朝向、出现位置和是否多出一个主体，仍会影响视频的可信度。这些差异在作者用相同随机种子生成的对照中可以直接观察。[图 5–7][motrope]

**核心矛盾**　新主体的外观来自提示词，运动来自参考画面。如果对参考视频内容施加强约束，容易把旧主体带到新画面；约束太弱，又会丢失运动的方向和位置。作者由此考察能否先从空间关系传递运动，再有限地使用参考视频的内容信号。[引言与图 2][intro]

**本文目标**　给定一段参考视频和新的文本提示，调用现成的视频扩散 Transformer（DiT）生成新主体或场景，并尽可能保留参考中的运动。不需要为每个动作重新训练生成器权重，但允许对单次采样做优化。[原文 §4][method]

**切入角度**　RoPE 用旋转角度表达两个 token 的相对位置。若画面中的主体在横向移动，同一个物体会落到下一帧的另一个空间格点。调整这些格点所携带的位置编码，就能影响自注意力中查询与键的相对旋转，改变哪些位置倾向于关联。[RoPE 定义][rope] · [空间位置编码算法][motrope]

**核心 idea**　从相邻图像提取稠密光流，先给空间 RoPE 一个带运动的起点。再把参考视频编码为潜变量，在去噪早期同时匹配潜空间速度与速度场的时空傅里叶相位，梯度回传给本次采样的位置编码残差。[框架图][fig3] · [目标函数][phase]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

参考视频有两种用途。RAFT 估计的**像素位移**用来初始化每帧各空间格点的位置编码；视频 VAE 编出的**参考潜变量**则在早期采样中给出优化目标。冻结的 Wan 同时读取文本、带噪潜变量和位置编码，预测一次去噪更新需要的速度。优化位置编码后，调度器继续推进视频潜变量，最后解码成新视频。[原文图 3][fig3] · [作者实现][sampler]

<figure class="paper-figure"><a href="/paper-notes/ropecraft/architecture.svg"><img src="/paper-notes/ropecraft/architecture.svg" width="820" height="916" loading="lazy" alt="参考视频产生光流和 VAE 潜变量两路输入，早期生成同时比较目标、预测速度及其傅里叶相位，仅对旋转位置编码残差反传。" /></a><figcaption>根据论文图 3、算法 2、式 2 和生成脚本绘制。由左向右读顶部三条支路。绿色框给出带运动的初始位置编码，虚线箭头标出单次生成里要优化的量。<a href="/paper-notes/ropecraft/architecture.svg">打开大图</a></figcaption></figure>

### 关键设计

1. **让每一行、每一列的位置索引随运动改变。** 对相邻帧估计稠密二维位移，下采样到视频 token 网格并沿时间累积。横、纵位移分别修正宽、高方向的位置索引 <i>p</i>，再按各个频率 <i>f</i> 生成复数旋转因子 <i>exp(jpf)</i>。同一列在不同帧、不同高度处便可有不同编码。初始构造中，时间轴仍采用原始 RoPE。自注意力用这套编码旋转查询与键，由此改变跨时空 token 的注意力关系。这里得到的是运动条件，模型仍可以偏离它。[算法 1、2][motrope] · [Q/K 的实现][qk]

2. **用参考潜变量校正去噪方向。** 设当前视频状态为 <i>xₜ</i>、参考视频经 VAE 编码为 <i>zᵣ</i>、当前调度器尺度为 <i>σₜ</i>。论文构造目标速度 <strong>uₜ = (xₜ − zᵣ) / σₜ</strong>，将其与 DiT 在新提示词下预测的速度比较。这个「速度」描述视频潜变量沿生成过程应怎样变化，单位和维度都不同于 RAFT 的水平、垂直位移。优化器调整本次生成使用的 RoPE 残差，使两者的均方误差降低。参考外观因而仍有途径影响结果。[原文 §4.2][opt] · [目标速度与反传源码][update]

3. **额外对齐速度场的时空相位。** 对预测速度和目标速度分别沿时间、高、宽做三维傅里叶变换，逐个频率比较相位。把相位角表示成单位圆上的 <i>(cos φ, sin φ)</i>，相邻的 +179° 和 −179° 就不会被误判为相差 358°。两组分量的 L1 差与速度均方误差一起回传。空间平移会改变傅里叶相位，因此这个损失对主体出现的位置敏感。图 7 显示，一些在校正朝向时凭空多出的主体随之消失。它约束的是视频潜空间的时空结构，不提供人体步态或接触事件的相位标签。[式 2 与图 7][phase] · [相位损失实现][fft]

4. **单独检验轨迹形状。** 论文另提出评测指标 FTD。它从首帧前景与背景选点，用 CoTracker3 追踪，暂时被遮挡的点借邻近可见轨迹补齐，持续丢失的轨迹被剔除。对图像宽高归一化后的对应轨迹，计算允许时间顺序保持、局部进度不同的离散 Fréchet 距离，再以均方根汇总。两段视频中的物体都往右走，但一段只走半程，基于位移方向余弦的 MF 仍可能很高；FTD 会对路径的空间差异给出惩罚。FTD 仅用于评估，不参与上面的生成优化。[图 8、9 与式 3][ftd]

### 一个完整例子

用作者仓库随附的 <i>blackswan.mp4</i> 作为参考，输入描述孩子划小船的新提示词。第一步，模型从天鹅运动及水面纹理求光流，把累积位移换算到较粗的视频 token 网格。第二步，参考影像还经 VAE 压缩，留下早期优化所需的目标。第三步，生成器从新噪声出发按文本生成孩子、小船和水面；在受引导的步骤，偏离参考潜空间速度的预测会产生梯度，修改相应 RoPE。最后看结果时，可以先沿画面追踪船的整体位置，再检查船是否被重复生成。天鹅与船之间没有显式关节或部件配对，因此这个演示验证的是画面运动能否迁移，无法据此要求孩子的每次划桨准确复制天鹅的肢体。[作者的参考／结果对照视频][swan] · [官方示例命令][code]

<figure class="paper-figure"><video controls playsinline preload="none" aria-label="RoPECraft 作者演示：参考黑天鹅的运动，生成孩子划船的视频" style="width:100%;height:auto"><source src="https://berkegokmen1.github.io/RoPECraft/media/ours-1/paired_blackswan_2.mp4" type="video/mp4" /></video><figcaption>作者的参考与生成视频对照。播放时先比较天鹅和船在画面中的整体位移，再看生成的孩子怎样划桨。<a href="https://berkegokmen1.github.io/RoPECraft/#results-ours">观看作者的其他提示词与结果</a></figcaption></figure>

### 训练与推理成本

主实验采用预训练 **Wan2.1-T2V-1.3B**。总共 50 个去噪步，在前 10 步各做 5 次位置编码优化，随后完成常规去噪；发布脚本在余下步骤使用原始 RoPE。以 49 帧、832 × 480 的发布示例为例，起始带噪潜变量形状为 <i>1 × 16 × 13 × 60 × 104</i>，次序为批、通道、潜时间、高、宽。论文 §5.4 报告每次生成耗时 **109.231 ± 3.112 秒**，附录列的是共享计算节点配置。公开 README 另称演示在单张 H200 上测试，建议显存超过 40 GB。复现时还有一处版本差异：论文附录列 Adam、学习率 10⁻⁴，公开脚本的残差优化器是 AdamW、学习率 10⁻³。[附录 A.3][cost] · [脚本中的优化与后续采样][sampler] · [公开运行环境][code]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

在 DAVIS 上，每段参考视频配四种提示。原表 1 节选均值。MF 衡量位移方向，CD-FVD 衡量生成视频集的质量，CLIP 衡量逐帧文本匹配，FTD 衡量追踪轨迹的空间距离。FG 只采前景点，FG+BG 同时采前、背景点。作者把 DiTFlow 等基线移植到 Wan2.1-1.3B；GWTF 使用原作者的 CogVideoX-2B 权重。表中绝对数值应在这个评测设置内解释。[§5.1 与原表 1][main]

| 方法 | MF ↑ | CD-FVD ↓ | CLIP ↑ | FTD（FG）↓ | FTD（FG+BG）↓ |
| --- | ---: | ---: | ---: | ---: | ---: |
| Go-with-the-Flow（GWTF） | 0.5713 | 1485.23 | **0.2378** | **0.2457** | **0.2308** |
| SMM | 0.4889 | 1600.33 | 0.2331 | 0.2882 | 0.3176 |
| DiTFlow，优化 latent | 0.4832 | 1735.49 | 0.2339 | 0.2921 | 0.3135 |
| DiTFlow，优化 RoPE | 0.4500 | 1852.90 | 0.2345 | 0.2785 | 0.3019 |
| RoPECraft | **0.5816** | **1284.58** | 0.2350 | 0.2644 | 0.2584 |

### 消融实验

**改变初始 RoPE，再加入相位约束。** 原表 2 的三行均包含测试时优化。第二行检验光流初始化，第三行进一步检验傅里叶相位约束。两次改动均改善所列三项，最终 MF 从 0.7082 升到 0.7210，FTD 从 0.2174 降到 0.2060。比较使用该消融表自己的评测数值。[原表 2][ablation]

| 设置 | MF ↑ | CLIP ↑ | FTD ↓ |
| --- | ---: | ---: | ---: |
| 默认网格 RoPE + 速度优化 | 0.7082 | 0.1560 | 0.2174 |
| 光流初始化 RoPE + 速度优化 | 0.7092 | 0.1650 | 0.2105 |
| 上一行 + 傅里叶相位约束 | **0.7210** | **0.1656** | **0.2060** |

**增加早期内循环次数。** 原表 3 固定前 10 个去噪步，将每步优化次数由 5 改成 10，MF 从 0.5675 升至 0.6160，FTD 从 0.2633 降至 0.2573；但 CD-FVD 从 1364.25 恶化至 1492.86，CLIP 从 0.1664 降至 0.1572。作者采用每步 5 次，保留更多画质和文本匹配度。[原表 3 与正文解释][ablation]

### 关键发现

1. **方向相近与路径重合是两种标准。** DAVIS 上 RoPECraft 的 MF 和 CD-FVD 排第一；按照作者自己提出的两种 FTD，GWTF 都更好，CLIP 也略高。若用途是按参考轨迹走到准确位置，单看 MF 会得到不同的方法排序。[原表 1][main]
2. **运动和镜头更复杂时，顺序会变。** 作者在含相机运动和多个物体的 RealCamVid 随机子样本上测得 RoPECraft 的 MF／FTD 为 **0.7019／0.1697**，GWTF 为 **0.5796／0.2072**。这里两项都倾向 RoPECraft；这个结果来自子样本，所测行为也与 DAVIS 有差异。[附录表 6][real]
3. **偏好票与运动误差提供互补证据。** 作者随机选取 20 组 DAVIS 提示词与参考视频。总体视觉偏好第一名票数中，RoPECraft 占 30%，GWTF 占 10%。这个问题要求评价整体画面，票数无法解释为有 30% 的样本精确复现了轨迹。[原表 4、5][user]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **同一个参考有粗、细两层作用。** 光流能给出「往哪边移」的初始几何偏好，参考潜变量还能帮助区分「向右开」与「车头朝左倒着向右滑」。图 6 把这两个作用拆开，直观解释了为什么单靠扭曲位置网格仍会出错。[原图 6][fig6]
- **一个生成方法也能提出对自己苛刻的指标。** 当参考与生成中的轨迹方向一致却横向错位时，固定网格上的方向余弦很难指出问题。把轨迹位置纳入评测后，主表里另一个方法取得最佳结果。这个指标选择对判断可控性有直接影响。[轨迹示例][ftd] · [主表][main]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **遮挡会切断运动条件。** 作者展示的滑板车案例中，参考末帧的人体已消失，生成末帧的人体发生形变；滑水案例中牵引船在生成画面里时隐时现。前者提示光流无法为不可见部位提供完整运动证据，后者也受视频骨干的持续生成能力制约。[附录图 13][limits]
- **对象对应和物理接触没有显式约束。** 一条图像位移可能来自动物运动，也可能来自镜头平移。方法没有为用户提供「这个源关节驱动哪个目标关节」的接口，评测中的二维路径相似也不能验证三维关节角或接触。[算法 2][motrope] · [评测定义][ftd]
- **轨迹度量继承了追踪器的误差。** 作者指出，缩放镜头中有些点会被 CoTracker3 误判为近乎静止。遮挡填补和允许时间重对齐也影响读数，若关心两个动作是否在同一帧落脚，需要另设对齐或姿态评测。[附录 A.4–A.5][limits]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **DiTFlow** 从跨帧注意力中提取 patch 位移，并用运动损失引导目标生成；原作也研究了优化位置编码的变体。对照两篇，最有区分度的是运动信号的来源和损失：RoPECraft 用参考像素光流初始化 RoPE，又用参考潜变量构造速度目标。[DiTFlow 作者项目](https://ditflow.github.io/) · [RoPECraft 对比设置][cost]
- **Go-with-the-Flow** 把参考光流写入相关的噪声，使预先适配过这种噪声的视频模型生成相应运动。RoPECraft 改写冻结模型读到的位置关系，并为每次生成承担额外反传。这两种控制位置也对应不同的成本结构。[GWTF 官方项目](https://eyeline-research.github.io/Go-with-the-Flow/) · [RoPECraft 主表][main]
- **Motion4Motion** 显式匹配源主体与目标主体的语义锚点，再把轨迹关联到目标外观，适合继续追问「这个部位对应哪里」。RoPECraft 提供另一个观察角度：仅把画面运动注入位置编码时，哪些整体路径已经可以迁移，哪些部位差异仍需单独处理。[站内 Motion4Motion 解读](/blog/siggraph2026-motion4motion/)

<span id="reading-8" class="reading-anchor"></span>

## 来源

- [NeurIPS 2025 正式论文记录][venue] · [会议 PDF][pdf] · [可翻译 arXiv v2 全文与附录][html]
- [作者项目、视频与方法展示][project] · [官方仓库][code] · [本文核对的生成脚本][sampler]。上述数据为作者报告值，本次核对论文和公开实现，未重新生成视频或重跑评测。

</div>

[html]: https://arxiv.org/html/2505.13344v2
[abs]: https://arxiv.org/abs/2505.13344
[venue]: https://proceedings.nips.cc/paper_files/paper/2025/hash/1f04bedf43be0ee5be9d0d42123069dc-Abstract-Conference.html
[pdf]: https://papers.nips.cc/paper_files/paper/2025/file/1f04bedf43be0ee5be9d0d42123069dc-Paper-Conference.pdf
[project]: https://berkegokmen1.github.io/RoPECraft/
[demo]: https://berkegokmen1.github.io/RoPECraft/#results-ours
[swan]: https://berkegokmen1.github.io/RoPECraft/media/ours-1/paired_blackswan_2.mp4
[code]: https://github.com/berkegokmen1/RoPECraft
[sampler]: https://github.com/berkegokmen1/RoPECraft/blob/da5788b46f6cb9a3c87fd6deda46993319161380/generate.py#L831-L999
[qk]: https://github.com/berkegokmen1/RoPECraft/blob/da5788b46f6cb9a3c87fd6deda46993319161380/generate.py#L460-L469
[update]: https://github.com/berkegokmen1/RoPECraft/blob/da5788b46f6cb9a3c87fd6deda46993319161380/generate.py#L891-L937
[fft]: https://github.com/berkegokmen1/RoPECraft/blob/da5788b46f6cb9a3c87fd6deda46993319161380/generate.py#L741-L756
[intro]: https://arxiv.org/html/2505.13344v2#S1
[rope]: https://arxiv.org/html/2505.13344v2#S3.SS2
[method]: https://arxiv.org/html/2505.13344v2#S4
[fig3]: https://arxiv.org/html/2505.13344v2#S4.F3
[motrope]: https://arxiv.org/html/2505.13344v2#S4.SS1
[fig6]: https://arxiv.org/html/2505.13344v2#S4.F6
[opt]: https://arxiv.org/html/2505.13344v2#S4.SS2
[phase]: https://arxiv.org/html/2505.13344v2#S4.SS3
[ftd]: https://arxiv.org/html/2505.13344v2#S5.SS2
[main]: https://arxiv.org/html/2505.13344v2#S5.T1
[ablation]: https://arxiv.org/html/2505.13344v2#S5.T3
[user]: https://arxiv.org/html/2505.13344v2#S5.SS5
[cost]: https://arxiv.org/html/2505.13344v2#A1.SS3
[limits]: https://arxiv.org/html/2505.13344v2#A1.SS5
[real]: https://arxiv.org/html/2505.13344v2#A1.T6
