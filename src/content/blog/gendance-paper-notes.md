---
title: "[AAAI2023] GenDance：给同一首歌换一段参考舞，舞步会怎样变？"
description: "读懂 Mining and Applying Composition Knowledge of Dance Moves。从 150 帧示范、10 个风格原型到逐帧二维编舞，对照论文与公开生成脚本，解释换参考能改变什么，以及为什么更接近教练舞也可能意味着动作更单调。"
pubDate: "2026-12-03T10:26:00+08:00"
badge: "Paper"
tags: ["GenDance", "AAAI 2023", "音乐驱动舞蹈", "风格控制", "参考动作", "原型学习", "AIST++", "I-Dance", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**原文与演示**　[本站 HTML 阅读版（可翻译）](/paper-notes/gendance/fulltext/) · [AAAI 正式版 PDF][pdf] · [可直接阅读的会议 PDF 存档][archive] · [作者海报][poster] · [参考舞与生成舞对照][case]

<details class="paper-meta"><summary>论文信息与阅读范围 · AAAI 2023</summary>

*Mining and Applying Composition Knowledge of Dance Moves for Style-Concentrated Dance Generation*。作者为 Xinjian Zhang、Su Yang、Yi Xu、Weishan Zhang、Longwen Gao，单位为复旦大学、中国石油大学（华东）与哔哩哔哩。AAAI 2023，第 5411–5419 页，DOI 为 10.1609/aaai.v37i4.25673。GenDance 是作者公开仓库使用的名称。下文的公式、图号与数值均来自这篇九页会议论文，同时核对了作者的 AIST++ 演示代码。较早的 *Dance Generation with Style Embedding* 另有独立解读。[出版记录][venue] · [作者实现][repo] · [2021 年预印本解读][early]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**把同一首歌分别交给跳 Popping 和跳 Locking 的两位“教练”，GenDance 用每段示范的关节运动读出一组风格权重，再让这些权重影响新编舞中的每一帧。** 它输出一串能重新渲染的二维骨架。打开作者的上下对照视频，上方是教练片段，下方是生成片段；可以盯着肘和膝盖看，比较两边的发力、停顿，再看它们是否做了相同的动作。[作者的教练／生成对照][case] · [原文图 2][p3]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　音乐驱动编舞已经能从节拍和声学特征推断一段连贯动作。同一个重拍却可以用不同身体语言来表达，例如突然收紧手臂，或让半蹲的身体短暂停住。只提供音乐，用户很难选定其中一种跳法。[原文 §1 及图 1][p1]

**现有痛点**　给每个舞种分别训练一个生成器，虽然能选类别，却很难在同一生成器中使用某位舞者的短示范。反过来，直接跟随这位舞者的每一帧，又会连原编排的动作顺序和时刻一并带到新歌上。[原文 §4][p3] · [基线设置 §5.2][p6]

**核心矛盾**　目标音乐提供逐帧变化的节奏，参考舞提供相对稳定的身体用法。怎样从示范保留“倾向怎样动”，同时让生成器有余地决定“下一拍具体做什么”？[原文 §4.1][p4]

**本文目标**　用同一模型，根据目标音乐和风格示范生成新舞蹈。用户可以换参考，也可以在已学舞种的典型权重范围内调整组合，尝试这个舞种的其他编排。[原文 §5.4 及图 4][p7]

**切入角度**　把舞种看作对一组运动模式的不同偏好。各种舞共享同一组可学习原型，每段示范都有自己的混合比例。这样，两个同属 Locking 的片段也可以给出不同的条件。[原文式 1][p4]

**核心 idea**　示范关键点的运动决定原型权重，原型的加权组合构成一段时间内共享的风格向量。将它加到每一帧音乐特征上，从一个起始姿势逐帧生成骨架。训练时用真实关节位置和舞种配对共同约束这个过程。[原文图 2][p3] · [训练目标式 2–5][p5]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

沿一个公开演示窗口往下走。模型分别拿到 **150 帧参考舞关键点**和等长的目标音乐特征，前者被压成一个向量，后者保留 150 个时间位置。这个向量沿时间复制 150 次，加到各帧音乐特征上。生成器从起姿开始，逐帧输出二维关节；公开脚本把本帧输出作为下一帧的输入。[公开配置][config] · [生成循环][generate]

<figure class="reading-figure"><a href="/paper-notes/gendance/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/gendance/architecture.svg" alt="参考舞窗口对关节差分编码并查询原型，风格向量广播给目标音乐每帧，LSTM 从起姿自回归输出二维舞蹈，底部区分训练监督。" loading="lazy" /></a><figcaption>按论文图 2 与作者公开推理脚本重绘。沿绿色一行读参考舞，沿蓝色一行读目标音乐。它们在“逐帧相加”处汇合；黄色一行的回箭头表示上帧生成姿势会影响下帧。图底单列训练监督。点击可放大。</figcaption></figure>

### 关键设计

1. **从教练的关节运动中提取全段特征。** I-Dance 的原始材料是舞蹈视频，作者用 OpenPose 提取二维关键点，人工排除检测明显错误的片段，保留 21 个关节。模型先对相邻帧的关节坐标作差，得到每个关节向哪个方向移动、移动了多少，再用卷积和时序网络归纳整段。换服装、布景、摄像机并不是模型给用户安排的控制项；镜头移动、视角和遮挡仍能通过二维坐标影响结果。[原文 §3、§4.1][p3] · [公开关节差分实现][stylecode]

2. **用十个原型的配比表示风格。** 作者让整段运动表示充当查询，学习的原型矩阵提供键和值。四个注意力头各自计算该示范对各原型的权重，再汇成一个风格向量。论文设置为十个 128 维原型。可把它理解成每段舞的“配比”：改某个权重会改变连续条件，但权重本身没有“抬左手”或“旋转两拍”的人工定义，也没有一个原型对应一个可按时执行的舞步。[原文式 1][p4] · [实现细节 §5.1][p5]

3. **让风格持续起作用，让音乐随时间变化。** 论文从音乐取 MFCC、色度、音高、能量、节拍和起音强度，Transformer 编码出逐帧音乐表示。若某帧音乐为 mₜ，当前参考窗口的风格为 e，这一帧送入动作读出层的条件就是 **mₜ + e**。公开脚本在生成每帧时，先用上一帧姿势更新 LSTM，再把当前动作状态和这个条件拼接，线性映射到新的关节坐标。因此同一参考不必与目标曲逐拍对齐，参考中的停顿也未被指定要出现在新歌的某一帧。[原文 §4.3][p5] · [逐帧推理实现][generate]

4. **用舞种配对监督向量，再用真实姿势监督生成。** 同舞种的一对示范，其风格向量距离越大罚得越重；不同舞种的向量若比间隔 2 更近，也会受罚。生成骨架另用逐帧 L1 重建。总目标中对比损失权重为 1。论文还单独预训练单帧姿势 VAE，用重建损失与 KL 项学习可供采样的起姿。演示脚本则直接从参考关键点文件抽一帧作为起姿，后续窗口接着上一窗口的末帧。[原文式 2–5][p5] · [起姿与窗口衔接代码][generate]

### 一个完整例子

作者给出的示例命令同时指定一首目标音乐和一个 House 参考关键点文件。AIST++ 配置中每帧骨架是 **34 个数，即 17 个二维点**。对一个窗口，参考输入是 **150 × 34**；相邻帧相减得到 **149 × 34** 的位移。运动编码器据此读取十个原型，得到一个 **200 维**向量。目标音乐编码为 **150 × 200**，每行各加一次这个向量。解码器逐帧预测 34 个坐标，组成约五秒的舞蹈。[示例命令][repo] · [配置][config] · [风格读取][stylecode]

脚本连续生成四窗，合计 600 帧，按 30 fps 播放约 20 秒。它在同一个参考文件中为每个窗口随机截取一段 150 帧，首窗起姿也随机抽取。自己比较两段教练舞时，若希望把输出变化归因于风格，最好同时固定起姿、音乐和随机状态。另有一个容易踩到的细节：README 说参考只需 150 帧，脚本的截窗上界写成了“文件总帧数 − 150”，直接输入恰好 150 帧会得到空的随机选择范围。150 是编码器每次**实际读取的窗口长度**。[生成脚本][generate] · [作者说明][repo]

论文和仓库还要区分两组配置。正文 §5.1 报告的是 21 个二维关节、128 维表示、四层音乐 Transformer、GRU 运动编码器。公开 AIST++ 配置为 17 个关节、200 维融合表示、两层音乐 Transformer；风格分支末端实现为 LSTM。参考舞对照视频展示的是作者发布的演示，论文表格则按其报告的实验读取。[论文实现细节][p5] · [公开配置][config] · [运动编码器][stylecode]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验：同一套风格条件能否兼顾合拍与变化？

作者自建的 I-Dance 包含 **70 段 Popping、150 段动漫舞和 65 段 Locking**，共 285 段，筛出约 148 万帧，帧率 30 fps。实验同时使用 AIST++。作者报告各舞种均生成 16 支舞进行统计；对照方法按舞种分别训练，GenDance 用一个模型学习多个舞种。下面按数据集拆开原表 1，保留真实舞蹈作为参照。[数据 §3][p3] · [实验协议 §5][p5] · [原表 1][p6]

三个指标看的是不同问题。**Beat Align** 先找音乐拍点，再看最近一次动作明显减速离它有多远。**Stylec** 在经过 PCA 投影的风格表示空间里，比较同舞种生成舞和教练舞的平均成对距离，越低越近。**Styled** 用同样的距离计算同舞种生成样本彼此有多不同，越高越多样。后两项都依赖作者学习的特征空间。[原文式 6–7][p6]

| AIST++ · 原表 1 | 节拍对齐 ↑ | 风格距离 Stylec ↓ | 类内多样性 Styled ↑ |
|---|---:|---:|---:|
| 真实舞蹈 | 0.265 | 13.93 | 13.93 |
| LSTM | 0.234 | 16.79 | 8.15 |
| Dancing2Music | 0.221 | **13.47** | 9.70 |
| DanceRevo | 0.238 | 14.01 | 11.50 |
| GenDance | **0.245** | 14.06 | **11.80** |

| I-Dance · 原表 1 | 节拍对齐 ↑ | 风格距离 Stylec ↓ | 类内多样性 Styled ↑ |
|---|---:|---:|---:|
| 真实舞蹈 | 0.244 | 16.75 | 16.75 |
| LSTM | 0.225 | 17.98 | 13.64 |
| Dancing2Music | **0.239** | 17.91 | 14.13 |
| DanceRevo | 0.202 | 17.61 | **15.68** |
| GenDance | 0.230 | **16.80** | 14.73 |

AIST++ 上，GenDance 在所列生成方法中节拍对齐和类内多样性最高，风格距离以 Dancing2Music 最小。到了 I-Dance，GenDance 的风格距离最接近真实舞的参照值，节拍对齐和多样性则分别落后于不同基线。换参考有意义，不代表所有衡量标准都会同步改善。[原表 1][p6]

### 消融：去掉风格对比损失会怎样？

| AIST++ · 原表 2 | 风格距离 Stylec ↓ | 类内多样性 Styled ↑ |
|---|---:|---:|
| 真实舞蹈 | 13.93 | 13.93 |
| 去掉对比损失 | **13.63** | 9.59 |
| 完整模型 | 14.06 | **11.80** |

只去掉对比损失，生成与教练的平均距离从 **14.06 降至 13.63**，看起来更接近教练；但生成样本之间的距离也从 **11.80 降至 9.59**。作者将这解释为模型学到的动作模式变少，输出更集中。一种直观的情形是每次都跳舞种里最常见的一套动作：整体很“像”，可挑选的编排却少了。后一句是对指标的解释。[原表 2 与 §5.3][p6]

### 人选择了哪一支舞？

18 名学生做两两比较，选择看起来更真实、自己更喜欢的一支。与 LSTM、Dancing2Music、DanceRevo 配对时，选择 GenDance 的占比分别是 **94%、61%、55%**；与真人舞蹈配对时降到 **33%**。这项投票问的是整体偏好，没有要求评审辨认某段参考舞的来源，不能直接当作风格迁移正确率。[原表 1][p6] · [人评协议 §5.5][p7]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **控制的对象可以是“动作分布”。** 图 4 按舞种统计不同原型的注意力权重，并在相应分布内手动构造风格嵌入，用同一首音乐生成不同版本。这比给生成器添加固定舞种编号多了一层可调整空间。图里展示的是统计分布和生成例子，仍需结合动作观察来判断某次调整改变了哪种身体用法。[原文图 4][p7]
- **论文里的“换参考”和演示里的随机变化应当分开看。** 作者接口允许不重新训练就更换参考关键点。与此同时，公开演示还会更换参考窗口和起姿。看同一首歌的两次输出时，先确认变动的是参考舞种、同一文件里的时间窗，还是第一帧姿势。[作者案例][case] · [采样和推理代码][generate]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **风格读自二维骨架。** RGB 示范需要先提取、清理并按模型预期处理骨架。模型输出也是二维坐标，作者另外渲染得到可观看的视频。相机视角、遮挡、前后深度以及脚与地面的真实接触，不能从这个输出直接得到保证。[原文 §3、§5][p3] · [公开输入格式][repo]
- **原型偏好没有给出舞步转移规则。** 一个窗口的风格向量回答“哪些模式更受偏爱”，无法直接指定“先转体、下一拍用左脚落地”。作者在结论中把学习原型之间的状态转移列为下一步。文中也没有报告对未见舞种的留一测试。[原文图 4 及 §6][p7]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **Dance Generation with Style Embedding（arXiv 2021）** 与本篇共享从参考关节差分读取风格原型的思路，两个版本报告的三类视频数量也一致。2023 会议论文报告了 AIST++、对比损失消融及自回归生成。2021 预印本的二维骨架生成使用双向 LSTM，并采用另一套评测；不能用其节拍百分比补入这篇会议论文的小数分数。[2021 年论文解读][early] · [2023 年论文 §4–5][p5]
- **Controllable Music-to-Dance Generation with Hierarchical Motion Representation Learning（IEEE TVCG 2026）** 同样让另一段音乐借用现有舞蹈的表现方式。想知道局部细节能保存到哪一步，可对照阅读它按时间提取参考动作信息的路径，再回看 GenDance 将整窗压成一个风格向量的选择。[站内层级动作生成解读][hier]
- **OpenDance（CVPR 2026）** 适合用来对照“像某种舞”与“身体必须往哪里走”。如果任务要求某一拍把手伸到指定位置，需要能够承载位置及时刻的条件。GenDance 的参考窗口给出全局倾向，OpenDance 则提供关键点和轨迹等空间条件。[站内 OpenDance 解读][opendance]

<span id="reading-8" class="reading-anchor"></span>

## 来源

依据 AAAI 2023 九页终稿、作者会议海报与公开代码整理。代码核对到参考窗口、起姿、风格融合和自回归生成循环；文章中的数值均为作者报告，未重新训练或运行模型。[出版记录][venue] · [原文 PDF][pdf] · [会议 PDF 存档][archive] · [海报][poster] · [作者代码及权重入口][repo] · [作者演示][case]

</div>

[venue]: https://doi.org/10.1609/aaai.v37i4.25673
[pdf]: https://ojs.aaai.org/index.php/AAAI/article/download/25673/25445
[archive]: https://web.archive.org/web/20240419170913id_/https://ojs.aaai.org/index.php/AAAI/article/download/25673/25445
[p1]: https://web.archive.org/web/20240419170913id_/https://ojs.aaai.org/index.php/AAAI/article/download/25673/25445#page=1
[p3]: https://web.archive.org/web/20240419170913id_/https://ojs.aaai.org/index.php/AAAI/article/download/25673/25445#page=3
[p4]: https://web.archive.org/web/20240419170913id_/https://ojs.aaai.org/index.php/AAAI/article/download/25673/25445#page=4
[p5]: https://web.archive.org/web/20240419170913id_/https://ojs.aaai.org/index.php/AAAI/article/download/25673/25445#page=5
[p6]: https://web.archive.org/web/20240419170913id_/https://ojs.aaai.org/index.php/AAAI/article/download/25673/25445#page=6
[p7]: https://web.archive.org/web/20240419170913id_/https://ojs.aaai.org/index.php/AAAI/article/download/25673/25445#page=7
[poster]: https://assets.underline.io/lecture/68226/poster_document/5ae3b1e222212755c97e5d7216d55492.pdf
[repo]: https://github.com/WilliammmZ/GenDance
[config]: https://github.com/WilliammmZ/GenDance/blob/4d32a80dabdbd646e8c12810129d1bf1bedfcc39/config/test.yaml#L3-L29
[stylecode]: https://github.com/WilliammmZ/GenDance/blob/4d32a80dabdbd646e8c12810129d1bf1bedfcc39/model/gst_model.py#L191-L245
[generate]: https://github.com/WilliammmZ/GenDance/blob/4d32a80dabdbd646e8c12810129d1bf1bedfcc39/gen_dance_with_coach.py#L126-L201
[case]: https://github.com/WilliammmZ/GenDance/blob/main/case6.mp4
[early]: /blog/arxiv2021-dance-generation-with-style-embedding/
[hier]: /blog/tvcg2026-controllable-music-to-dance/
[opendance]: /blog/cvpr2026-opendance/
