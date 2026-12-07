---
title: "[CVPR2026] FlexiMMT：怎样让一张图里的三个人各跟一段参考视频运动？"
description: "解读 Let Your Image Move with Your Motion! – Implicit Multi-Object Multi-Motion Transfer。从同一首帧上交换健身与瑜伽的例子，看 FlexiMMT 如何逐个学习参考动作、把连续动作词元分配给指定对象，以及这种分配为何仍会在人与动物之间失败。"
pubDate: "2026-12-07T17:04:00+08:00"
badge: "Paper"
tags: ["FlexiMMT", "Implicit Multi-Object Multi-Motion Transfer", "CVPR 2026", "CogVideoX", "图像到视频", "参考动作迁移", "多对象控制", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML 全文][html] · [CVPR 原文 PDF][pdf] · [作者演示视频][demo] · [代码与动作权重说明][repo]

<details class="paper-meta"><summary>论文信息 · CVPR 2026</summary>

<em>Let Your Image Move with Your Motion! – Implicit Multi-Object Multi-Motion Transfer</em>，方法名 <strong>FlexiMMT</strong>。作者为 Yuze Li、Dong Gong、Xiao Cao、Junchao Yuan、Dongsheng Li、Lei Zhou、Yun Sing Koh、Cheng Yan 和 Xinyu Zhang。任务是参考视频驱动的多对象图生视频，输出为 RGB 视频。下文表 1–3 对应会议正文；表 4、6 和失败案例见补充材料。[会议记录][cvf] · [会议补充材料][supp] · [HTML 全文及附录][html]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

给三段单人视频，分别演示健身、瑜伽、举手，再给一张三人合影。FlexiMMT 先为每段参考动作学一组可复用的向量，再用随视频变化的对象掩码，把每组向量和对应的动作词送给指定的人。它最有说服力的演示，是交换左边和中间两人的动作，同时让右边的人继续举手。[原文图 1 与两组完整指令][example]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　图生视频模型能从首帧继承人物外观和场景布局。给它一段参考运动，还可以借助姿态、光流、轨迹或模型内的动作向量控制后续帧。单对象任务只需要回答「怎么动」。[原文 §2][related]

**现有痛点**　如果把「健身」和「瑜伽」的两组向量直接放入同一个全局注意力层，左、右两个人的视觉特征都可能读取两种动作。即使生成画面自然、指令里两个动词都出现，也可能是同一个人在做，或两个人一起模仿一段参考。[原文 §3.1][prelim]

**核心矛盾**　动作描述可按对象分开写，视频中的人却会离开首帧的原位置。把控制限在固定方框会漏掉移动后的身体；让所有视觉位置持续看到全部条件，又会失去归属。[原文 §3.2–3.3][mask]

**本文目标**　在同一张目标图上重组来自不同视频的运动，允许改变「谁执行哪一段」，生成一段同时包含这些动作的 RGB 视频。[任务定义][prelim]

**切入角度**　联合注意力本来就能把文字、动作和视频词元彼此关联。作者从这里动手：先找出每个对象在当前帧对应哪些视觉位置，再决定哪些条件能与这些位置交换信息。[原文图 2][fig2]

**核心 idea**　将「学会一段参考动作」和「把它交给谁」分开。每段动作单独拟合，组合时加载多个动作检查点；对象指派由目标首帧的分割、后续帧的掩码传播及动作词绑定共同实现。[方法总览][fig2] · [作者运行说明][repo]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

训练一段新参考动作时，作者在冻结的 CogVideoX-5B-I2V 的联合注意力中插入可学习的连续动作词元，以参考视频的去噪误差优化它们。生成时，用户给出目标首帧、说明各对象动作的文本和对应的动作检查点。模型将首帧的对象分割传播到后续视频位置，在去噪过程中按这个归属控制注意力，最后解码出一段视频。[方法 §3][prelim] · [源代码中的可训练参数][train]

<figure class="paper-figure"><a href="/paper-notes/fleximmt/architecture.svg"><img loading="lazy" src="/paper-notes/fleximmt/architecture.svg" width="800" height="1080" alt="上半部以单对象参考视频拟合动作词元。下半部用目标首帧分割、文本归属和动态掩码，让同一个视频生成器把健身与瑜伽分配给不同人。" /></a><figcaption>本站根据作者图 2、式 3–13 及公开实现绘制。先读上半部的一段参考如何变成一个检查点，再沿虚线看它如何复用。下半部左边回答「这个人现在在哪里」，右边回答「这个人该做什么」，两路在 MDMA 汇合。<a href="/paper-notes/fleximmt/architecture.svg">查看大图</a></figcaption></figure>

### 关键设计

1. **先为每种动作拟合独立的连续词元。** 参考视频中只有一个待学习对象。用表示主体的文字查询 <i>Q</i> 和视频键 <i>K</i> 求相似度，逐帧取高于均值的位置，得到主体区域。作者据此限制运动词元与图像区域的注意力。代码的默认训练处理器，每层插入一组形状为 <code>1 × 226 × 3072</code> 的可训练参数；一个动作的检查点保存这些层里的向量。它们编码了生成所需的运动信息，不提供可直接读取的关键点坐标。[原文 §3.1][prelim] · [训练注意力实现][processor]

2. **同时限制动作向量和动作词的作用范围。** 在运动相关的注意力块（M2X）里，左人的动作词元只和左人区域的视觉词元连接，右人同理。在文本相关的块（T2X）里，描述左人动作的短语也与相应视觉位置和运动词元绑定。仅隔开运动向量仍会留下另一条串扰路径，例如「举手」几个字还可以经文本注意力影响另一人。代码的推理表将动作来源、对象词、动作词按相同的顺序列出，这个分配由使用者指定。[原文式 3–11][mask] · [推理输入示例][repo]

3. **训练与生成采用不同的掩码提取方式。** 单对象参考视频可用文字查询定位；目标首帧有多个相似人物，作者展示了同样的查询难以把他们分开的情形。生成端以 Grounded SAM 等分割工具产生的对象首帧掩码为起点。RMPM 将当前帧的特征与首帧及邻近历史帧的前景特征比较，依据相关性传播对象区域，再用这一步所得的区域帮助估计下一帧。首帧提供身份参照，近帧帮助跟随位移。[原文图 3、式 12–13、算法 1][prop]

4. **在掩码稳定后停止重算。** 这里有两种时间轴：RMPM 沿<strong>视频帧</strong>追踪对象；Dynamic RMPM 跨<strong>扩散去噪步</strong>判断是否还须更新整段视频的掩码。如果相邻去噪步的掩码变化低于阈值，之后继续去噪并复用最近的掩码。作者默认取 5%，并报告了速度与运动精度的取舍。[图 4 与方法 §3.3][prop] · [附录表 6][time]

### 一个完整例子

回到作者图 1 下排的三人合影。把三套已学词元记为 A（器械健身）、B（瑜伽）、C（举手）。第一次将「左人→A，中间人→B，右人→C」写入输入；第二次调换前两组绑定和相应文本，保留「右人→C」。两次都能复用 A、B、C。看结果时可以先遮住右侧，只比较左、中两人的手臂与重心变化，再露出右侧检验未交换的人是否仍按原计划举手。这比仅问「画面里有无瑜伽」更能检查分配是否生效。[附录 A.1][example] · [作者演示视频][demo]

### 训练与推理设置

主干为 CogVideoX-5B-I2V。实验将视频统一到 720 × 480、49 帧，训练动作词元用 AdamW、学习率 0.003、batch size 1、2,000 步。论文披露整项实验使用 6 张 NVIDIA A800，未给每段动作的拟合耗时。作者另提供 **20 类动作词元检查点**，这些动作可以直接组合；自带一段全新的参考视频时，仓库流程包含视频裁剪、准备描述与掩码、拟合该动作。README 要求准备参考掩码文件，训练注意力处理器内部也确实从 Q、K 构造前景掩码。这两处用途应分开理解。[实验设置][setting] · [训练实现][processor] · [已发布动作权重][weights]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

原表 1。作者构造 200 个视频–图像配对，覆盖 20 种动作。AC、TC、TS 分别衡量外观一致性、时间一致性和文本相似度；TF 评估对象运动轨迹的保真度；FF 用 RAFT 估计对象掩码内的光流，比较幅值分布和方向直方图。最后一列是 20 位评审者从六个匿名候选视频中，把该方法选为「动作最接近参考」的比例。[指标与设置][setting] · [原表 1][main] · [人工评测协议][hum]

| 方法 | AC ↑ | TC ↑ | TS ↑ | TF ↑ | FF ↑ | 人工动作首选率 ↑ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AnyV2V | 0.749 | 0.890 | 0.275 | 0.422 | 0.562 | 0.000% |
| FlexiAct | 0.939 | 0.954 | 0.281 | 0.279 | 0.609 | 6.500% |
| I2VEdit | 0.915 | 0.932 | 0.267 | 0.395 | 0.521 | 0.000% |
| Go-with-the-Flow | 0.774 | 0.881 | 0.277 | 0.488 | 0.648 | 0.525% |
| CogVideoX-5B-I2V | **0.948** | **0.956** | **0.293** | 0.292 | 0.607 | 3.500% |
| FlexiMMT | 0.904 | 0.932 | 0.286 | **0.577** | **0.723** | **89.475%** |

基线如何运行会影响比较。FlexiAct 拼接各参考的动作向量，I2VEdit 平均不同动作的 LoRA，Go-with-the-Flow 先按对象掩码对齐源、目标位置再提供光流。原版 CogVideoX 仅接收首帧和文字。原表测量的是这些适配方式在作者多对象协议下的表现。[附录 A.2][baseline]

### 消融实验

原表 2、3 节选，统一看动作是否跟随参考。[原表 2][ab1] · [原表 3][ab2]

| 改动 | TF ↑ | FF ↑ |
| --- | ---: | ---: |
| 完整方法 | **0.577** | **0.723** |
| 推理去掉运动相关掩码 M2X | 0.381 | 0.618 |
| 推理去掉文本相关掩码 T2X | 0.461 | 0.665 |
| 训练时关闭掩码提取 | 0.440 | 0.656 |
| 推理时关闭掩码提取 | 0.373 | 0.602 |
| 推理时以单对象的简单提取替代 RMPM | 0.377 | 0.607 |

**哪条连接影响最大？** 附录继续单独移除注意力子块：放开运动与视频之间的 M2V 后，TF 从 0.577 降至 0.383；放开不同运动词元间的 M2M 后为 0.576。结果更支持「限制一个动作能读写哪些视觉位置」这一解释。[附录表 4][abdetail]

**动态停止省了多少时间？** 全程重算掩码时推理为 977 秒；采用 5% 阈值后为 564 秒，TF 从 0.579 变为 0.577，FF 从 0.725 变为 0.723。表中时间是一次生成的推理时间，单项动作词元的训练成本另计。[附录表 6][time]

### 关键发现

- 在这套比较中，FlexiMMT 比最高分的基线 Go-with-the-Flow 多 **0.089 TF、0.075 FF**，优势集中在动作跟随。原版 CogVideoX 的 AC、TC 和 TS 反而更高。对一段变化很小的视频，跨帧外观相似度本就容易很高。[原表 1 与分析][main]
- 关闭生成端的掩码，或把单对象训练时的提取办法直接搬到多人生成，TF 都在 0.37 左右。拟合出三个动作，与把三个动作分别交给指定对象，是两个需要分别评估的能力。[原表 3][ab2]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **交换实验把动作归属变成了可观察量。** 图 1 下排只改变动作分配，就能检查动作是否跟随指派移动到另一个人，同时检验未改动对象是否受到牵连。比展示多个不同场景更容易判断系统究竟控制了什么。[原图 1][fig1]
- **生成与评估可以使用不同的运动表示。** 生成器使用学习得到的向量和对象掩码，评估端再用轨迹和光流量化输出视频。看到结果表中的 RAFT 不应误以为生成器每一步都需要参考光流。[方法][prelim] · [实验设置][setting]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **给对对象仍可能做不出动作。** 作者在同一图中让大象低头、老虎跳跃时能够迁移；将老虎的参考换成人做瑜伽时出现失败。将条件分到老虎区域，并没有建立人类肢体与虎四肢之间的关节对应。[附录 C、图 10][fail]
- **自动指标并不检查精确姿态。** 两种动作可能具有接近的光流幅值和方向分布，仍在肢体先后、接触位置上不同。论文输出视频像素；对于需要可编辑骨架、精确手部接触或有物理约束的任务，还需独立验证。[指标定义][setting]
- **每段新动作有拟合门槛。** 已学好的动作能换首帧、换对象组合，但未见参考要先学习一套词元。论文展示了双人和三人案例；在长时间遮挡、密集人群或身份交换上，正文的平均数不足以确定可靠范围。[公开训练流程][repo] · [原文图 1][fig1]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **FlexiAct** 同样为单个动作学习可注入的表示，是本文最直接的对照。把它的参考词元简单拼起来，在多人任务中 TF 为 0.279；理解这一差距时，应该结合 FlexiMMT 对控制连接逐项关闭的实验一起读。[原文引用][flexiact] · [基线改造][baseline]
- **Go-with-the-Flow** 从显式光流出发。论文给它增加源、目标对象区域对齐，再用各参考的流场引导生成。这条路线便于直接检查运动场，FlexiMMT 则让动作检查点复用到不同目标布局。[原文引用][gwtf] · [附录 A.2][baseline]
- **CogVideoX-5B-I2V** 提供根据静态首帧生成视频的能力。新加的动作词元与对象注意力决定多参考的分配方式。若关心「一个参考动作能否精准控制指定主体」，值得保留同首帧、同动作集合、只交换分配的测试。[基础模型][base] · [对象交换效果][example]

<span id="reading-8" class="reading-anchor"></span>

## 来源

- [CVPR 2026 论文页][cvf] · [会议论文 PDF][pdf] · [补充材料][supp] · [arXiv HTML 正文及附录][html]
- [作者演示视频][demo] · [官方代码][repo] · [已发布权重][weights] · [评测数据][data]。本文核对了论文表格、作者演示入口与公开训练、推理代码，未重跑视频生成。

</div>

[html]: https://arxiv.org/html/2603.01000v1
[pdf]: https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Let_Your_Image_Move_with_Your_Motion_--_Implicit_Multi-Object_CVPR_2026_paper.pdf
[cvf]: https://openaccess.thecvf.com/content/CVPR2026/html/Li_Let_Your_Image_Move_with_Your_Motion_--_Implicit_Multi-Object_CVPR_2026_paper.html
[supp]: https://openaccess.thecvf.com/content/CVPR2026/supplemental/Li_Let_Your_Image_CVPR_2026_supplemental.pdf
[repo]: https://github.com/Ethan-Li123/FlexiMMT
[demo]: https://github.com/user-attachments/assets/72b84ee5-93d9-423c-b640-2ef045dcda82
[weights]: https://huggingface.co/llyyzzz/FlexiMMT
[data]: https://huggingface.co/datasets/llyyzzz/FlexiMMT
[base]: https://huggingface.co/THUDM/CogVideoX-5b-I2V
[train]: https://github.com/Ethan-Li123/FlexiMMT/blob/37574cdc4852ef754ad234a1b37622ead16b2873/scripts/train_mask.py#L251-L257
[processor]: https://github.com/Ethan-Li123/FlexiMMT/blob/37574cdc4852ef754ad234a1b37622ead16b2873/models/FlexiMMT_processor_mask_train.py
[fig1]: https://arxiv.org/html/2603.01000v1#S0.F1
[fig2]: https://arxiv.org/html/2603.01000v1#S2.F2
[related]: https://arxiv.org/html/2603.01000v1#S2
[prelim]: https://arxiv.org/html/2603.01000v1#S3.SS1
[mask]: https://arxiv.org/html/2603.01000v1#S3.SS2
[prop]: https://arxiv.org/html/2603.01000v1#S3.SS3
[setting]: https://arxiv.org/html/2603.01000v1#S4.SS1
[main]: https://arxiv.org/html/2603.01000v1#S4.T1
[ab1]: https://arxiv.org/html/2603.01000v1#S4.T2
[ab2]: https://arxiv.org/html/2603.01000v1#S4.T3
[example]: https://arxiv.org/html/2603.01000v1#S1.SS1
[baseline]: https://arxiv.org/html/2603.01000v1#S1.SS2
[hum]: https://arxiv.org/html/2603.01000v1#S1.SS3
[abdetail]: https://arxiv.org/html/2603.01000v1#S2.T4
[time]: https://arxiv.org/html/2603.01000v1#S2.T6
[fail]: https://arxiv.org/html/2603.01000v1#S2.F10
[flexiact]: https://arxiv.org/html/2603.01000v1#bib.bib32
[gwtf]: https://arxiv.org/html/2603.01000v1#bib.bib6
