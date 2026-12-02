---
title: "[CVPR2024] LAVIMO：给一句描述或一段真人视频，怎样在动作库里找出相似片段？"
description: "解读 Tri-Modal Motion Retrieval。沿真人步行查询讲清视频怎样帮助语言与三维动作对齐，以及三模态重建如何用于训练。对照全库、32 选一、真人主观评测和特征融合消融。"
pubDate: "2026-12-02T23:17:00+08:00"
badge: "Paper"
tags: ["LAVIMO", "CVPR 2024", "动作检索", "视频到动作", "文本到动作", "多模态对齐", "HumanML3D", "KIT-ML", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**原文与演示**　[可翻译的 arXiv HTML 全文][html] · [CVPR 正文 PDF][pdf] · [补充材料与消融][supp] · [作者检索演示][project]

<details class="paper-meta"><summary>论文信息与阅读范围 · CVPR 2024</summary>

*Tri-Modal Motion Retrieval by Learning a Joint Embedding Space*。作者为 Kangning Yin、Shihao Zou、Yuxuan Ge、Zheng Tian，来自上海科技大学与中国科学院深圳先进技术研究院。论文发表于 CVPR 2024，第 1596–1605 页。后续 IEEE TMM 论文将本工作列作前作，增加语音和细粒度局部匹配。本篇读的是原始三模态 LAVIMO，数字按 CVPR 正文和五页补充材料核对。[会议记录][venue] · [期刊扩展说明][extension] · [站内期刊版解读](/blog/ieee-tmm2026-fine-grained-motion-retrieval/)

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**给 LAVIMO 一段真人在房间里来回走动的视频，它把已有动捕片段逐条排序，返回库中最像的走路动作；换成一句文字，也能查同一套动作库。** 它的关键想法是让模型在训练时接触同一个动作的三份材料：文字描述、由骨架渲染的 RGB 视频、原始三维动作。真正搜索时，只需提供一种查询。[任务定义][retrieve] · [作者演示][project]

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,220px),1fr));gap:12px;">
<figure class="reading-figure" style="margin:0"><video controls playsinline preload="metadata" style="display:block;width:100%;height:auto" aria-label="作者项目中的真人步行查询" src="https://lavimo2023.github.io/LAVIMO/static/videos/real1/query.mp4"></video><figcaption>查询：真人在房间内行走并转向。<a href="https://lavimo2023.github.io/LAVIMO/static/videos/real1/query.mp4">打开原片</a></figcaption></figure>
<figure class="reading-figure" style="margin:0"><video controls playsinline preload="metadata" style="display:block;width:100%;height:auto" aria-label="LAVIMO 为该查询检索出的第一名动作" src="https://lavimo2023.github.io/LAVIMO/static/videos/real1/rank1.mp4"></video><figcaption>第一名：库内动捕也有步行和转向。观察两边的转身时刻，能看出这是找相似片段。<a href="https://lavimo2023.github.io/LAVIMO/static/videos/real1/rank1.mp4">打开检索结果</a></figcaption></figure>
</div>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　动画师手头可以有成千上万条动捕，却很难直接从关节数值判断该拿哪条。TMR 等方法让一句自然语言和一个动作片段在同一空间里比较，相当于给动作库加了文字搜索入口。[TMR 站内解读](/blog/iccv2023-tmr/) · [原文相关工作][related]

**现有痛点**　“先前进，再后撤，双手保持格挡”与一串关节速度、旋转、足接触标记，描述的是同件事，数据形式却相距很远。只看有限的文本–动作配对，模型可能把空手道、拳击和普通挥手排在一起。[原文例子，图 3][fig3]

**核心矛盾**　视频中能看清肢体形状、动作节奏和方向，但要为旧的动捕库补拍同步视频并不现实。另一方面，已有三维骨架本身就能驱动虚拟人；换一种方式观察同一条数据，有可能提供额外训练信号。[引言][intro] · [渲染设置][render]

**本文目标**　建立一个共享空间，支持文字找动作、动作找文字、视频找动作、动作找视频四种方向。返回的是原库中可以取出使用的动作、描述或视频。[检索定义][retrieve]

**切入角度**　用骨架渲染视频后，动作和画面天然配对；预训练视觉编码器又已经学过大量图像中的人体外观。让语言、视频、骨架三者两两对齐，可以测试视频能否帮助原本的文本检索。[原文图 1][fig1]

**核心 idea**　训练时既要求三路向量能认出彼此，也要求融合后的表示能重建原动作。上线后保留独立编码器，把一条查询和库内候选放进同一个 512 维空间排序。[三模态训练][align] · [特征融合图][fig2]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

拿上方的真人查询举例。入库时，每条三维动作可预先得到一个 512 维向量；查询时，从真人视频均匀抽取 **8 帧**，编码为另一个 512 维向量。逐条计算余弦相似度，再取排名靠前的动作。查一句“这个人俯卧着，像游泳那样划动四肢”时，只需用文字编码器产生查询向量。多模态融合和动作解码器用于训练，执行搜索无需再为这句话拍一段视频。[编码器][enc] · [推理][retrieve] · [作者的游泳查询结果][swim]

<figure class="reading-figure"><a href="/paper-notes/lavimo/architecture.svg" target="_blank" rel="noopener"><img loading="lazy" src="/paper-notes/lavimo/architecture.svg" alt="LAVIMO 架构图。三个独立编码器把文字、视频和动作映射为 512 维向量。训练包括两两对齐和以动作为查询的融合重建；推理只编码查询，与目标库向量比较余弦相似度。" /></a><figcaption>依据会议论文图 1、2 和式 1–9 重绘。上半图中的完整三元组出现在训练期；下半图展示只有一段视频或一句文字时，哪些运算仍然需要执行。点击可放大。</figcaption></figure>

### 关键设计

1. **同一动作怎样变成三个训练样本视角？** HumanML3D 和 KIT-ML 原本提供动作与描述。作者从 13 个虚拟人中随机选取角色，用同一段动作驱动，在四种预设灯光配置中选一种，渲染 512 × 512 的视频。为避免角色走出画框，必要时调整全局平移。这样，视频与骨架共享动作来源，服饰外观有变化；这一构造并未额外观测到真人穿什么、身处哪里或摄影机怎么移动。[数据设置][render] · [补充材料第 1 页][supp]
2. **三路各自保留什么？** 动作编码器读关节速度、局部位置、6D 局部旋转和足接触标记，线性投影后经六层 Transformer，用首位标记表示整段动作。文字编码器对 DistilBERT 进行微调，取首位输出。视频端用 CLIP ViT-B/32 逐帧提特征，经六层时序 Transformer，再沿时间平均。三路输出都为 512 维。视频端的时序层有机会区分“先举手后蹲下”和相反顺序；最终用于检索的仍是整段向量。[模型架构][enc] · [实现细节][impl]
3. **配对之外，允许两个相近动作得到部分分数。** 每批分别计算文字–动作、视频–动作、文字–视频的相似度矩阵，两个方向都做对齐。难处在于，一句“一个人向前走”和另一句“一名男子往前行走”可能对应不同编号，却不该互相排斥。作者用预训练语言模型比较批内标注，文本相似度达到 **0.8** 时将相似度保留为目标矩阵中的软分数，再用双向 KL 损失训练。标签相似只是一种近似，两条都写“踢腿”的描述仍可能漏掉左右脚差别。[原文式 1–6][align]
4. **动作重建为什么要读文字和视频？** 训练时以动作向量作查询，分别读取动作自身、文字和视频提供的键和值，把三路注意力输出相加。解码器接收融合向量与原片段时长，重建动作序列，用均方误差监督；重建项权重为 **0.1**。直观上，对齐目标只要求“能认出是哪条”，重建还要求向量留有足够信息把动作还原。论文给出的输入没有逐词对应关节或逐帧标注，因而不能把这种注意力直接解作“右手”一词已定位到某一帧。[特征融合图][fig2] · [重建目标][align]

### 视频检索和视频动作捕捉相差哪一步？

同一段真人视频交给动作恢复模型，目标是估出**视频里这个人此刻**的姿态、朝向和轨迹。交给 LAVIMO，目标是找**库里哪一个人曾做过相似的动作**。这样能直接得到已有动捕的自然运动，但第一名可以有不同的时长、步数和转身时刻。放到动画制作里，如果要找一段可利用的步行动作，这很合适；如果要让角色在指定帧踩到指定台阶，检索之后仍须对时和空间编辑。[原文检索任务][retrieve] · [站内 TRAM 视频动作恢复解读](/blog/eccv2024-tram/)

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 文本找动作：加视频究竟涨了多少？

HumanML3D 含 14,616 条动作和 44,970 条描述，KIT-ML 含 3,911 条序列和 6,278 条标注；论文均按 80%／5%／15% 划分训练、验证和测试。下表摘自原表 1、2 的 **All** 协议，即在整个测试库中严格找回原配对。R@1 是正确结果被排在第一名的查询比例，越高越好。[数据与划分][data] · [原表 1][t1] · [原表 2][t2]

| 方法 | HumanML3D 文→动 R@1 | HumanML3D 动→文 R@1 | KIT-ML 文→动 R@1 | KIT-ML 动→文 R@1 |
|---|---:|---:|---:|---:|
| TMR | 5.68% | **9.95%** | 7.23% | 11.20% |
| LAVIMO 双模态（文字、动作） | 5.93% | 8.08% | 8.59% | 11.72% |
| LAVIMO 三模态（加视频） | **6.37%** | 9.72% | **10.16%** | **15.43%** |

与作者自己的双模态版本比，加入视频后 HumanML3D 的文→动提高 **0.44 个百分点**，KIT-ML 提高 **1.57 个百分点**。换成与 TMR 比，HumanML3D 的动→文仍是 TMR 略高。表格支持视频对一些检索设置有帮助，提升幅度取决于数据集和检索方向。[原表 1][t1] · [原表 2][t2]

### 为什么同一模型能同时报出 6.37% 和 68.58%？

| HumanML3D，三模态文→动 | 候选与命中规则 | R@1 |
|---|---|---:|
| All | 在全测试库找回原配对 | 6.37% |
| All with threshold | 同一全库，阈值 0.8 放宽语义相近结果的命中判定 | 12.94% |
| Dissimilar subset | 在 100 组刻意选得彼此有区别的样本中找 | 50.00% |
| Small batches | 每轮从随机 32 对中找，再平均 | 68.58% |

用它做动作库搜索，**全库严格结果**最贴近“能不能把原片排第一”；如果多条相似走路片段都可用，严格配对又会低估实用性。32 选一降低了候选规模，放宽阈值则改变了正确答案的范围，两种变化衡量的是不同问题。[评测协议][protocol] · [原表 1][t1]

### 视频找动作：渲染测试与真人测试分开读

下表取原表 3、4 的严格全库设置。两套测试集中的视频由对应动捕渲染得到。作者在这两套数据上重新训练 MotionCLIP 和 MotionSet；为比较多帧输入，MotionCLIP 也读取八帧并对输出取均值。[原表 3][t3] · [原表 4][t4] · [基线处理][baselines]

| 方法 | HumanML3D 视频→动 R@1 | HumanML3D 动→视频 R@1 | KIT-ML 视频→动 R@1 | KIT-ML 动→视频 R@1 |
|---|---:|---:|---:|---:|
| MotionCLIP | 4.96% | 3.52% | 3.71% | 4.49% |
| MotionSet | 8.26% | 10.17% | 9.15% | 11.08% |
| **LAVIMO** | **21.25%** | **25.76%** | **18.75%** | **23.05%** |

**真人实验另有一套问法。** 5 位表演者模仿测试库中选出的 100 条动作，80 条来自 HumanML3D、20 条来自 KIT-ML。评审观看真人查询后，从“模型第一名、三个随机干扰项”中选最像的一段，也可以选“都不像”。作者报告模型第一名在 **68.5%** 的情况下被认为与查询相似。这个数字说明在这种候选设计下，人能认可一部分结果。它没有测出任意网络视频在整个动捕库中的精确 Top-1 命中率。[真人评测协议][userstudy] · [作者问卷示例][survey]

### 消融：收益来自三模态融合，还是只要多一个重建任务就行？

补充表 2 在 **KIT-ML、全库且放宽命中阈值**的同一设置下比较。下表按作者对 Row 5、Row 6 的说明提取重建分支对照。[补充材料第 2 页，表 2][sup2]

| 配置 | 文→动 R@1 | 动→文 R@1 |
|---|---:|---:|
| 去掉动作重建分支（Row 5） | 13.49% | 11.48% |
| 保留重建，去掉作者的特征融合（Row 6） | 28.56% | 24.21% |
| 完整 LAVIMO | **30.86%** | **25.98%** |

补回重建分支后，文→动从 **13.49% 升至 28.56%**；在此基础上再加三模态特征融合，增至 **30.86%**。这组消融里，更大的增量来自动作重建。固定其他设置、改用 TMR 的负样本过滤时，文→动 R@1 为 **27.93%**；保留语义近邻的软分数后是 **30.86%**。作者报告训练使用一张 NVIDIA A40、批量 64、400 个 epoch，未给出训练总时长。[补充实验，第 1–2 页][supp]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **第三种模态可以只在训练时提供帮助。** 同一段动捕渲染成视频后，可以用视觉模型读出人体外形及姿态随时间的变化。文字查询上线时完全可以跳过视频编码器。这是利用另一种观察方式训练表示的一例，也解释了为什么论文需要保留一个只学文字和动作的对照。[原图 1][fig1] · [双模态对照][t1]
- **“错配”有时很有用。** 看主文图 3 的空手道例子：第一名找回原配对，后面的候选也有拳击、防守或步法相近的成分。对评测来说只有一条原配对，对挑动画素材的人来说相近的替代片段也有价值。并排查看 Top-3 比只看一个命中数字更能判断能否复用。[原文图 3][fig3] · [项目演示][project]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **渲染配对容易取得，真人分布仍有差距。** 合成视频让姿态与动捕天然对应，但角色、光照、镜头和遮挡的组合有限。真人评测又采用模仿库内动作的协议。对于被遮住半身、镜头不断切换或有多人交叠的视频，本文没有给出同口径的分组结果。[作者局限讨论][limits] · [真人实验][userstudy]
- **全局向量会压缩局部区别。** 快慢、身体部位和前后顺序都要挤进一个向量。检索结果可以属于同一动作大类，却在某一小段时间或某一侧肢体上不符合要求。论文没有提供逐词到关节的定位输出。后续 TMM 工作才保留身体部位和时间片的局部表示，直接计算局部匹配分数。[2024 编码器][enc] · [2026 扩展说明][extension]
- **库中要先有合适动作。** 库外新句子仍可命中一条近义动作，例如补充材料里的“游泳”；若库里没有相应的运动，系统只能返回已有候选。论文没有验证精确轨迹复现、足部接触或把两个检索结果无缝接起来。[补充定性结果][sup4] · [检索任务][retrieve]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **TMR（ICCV 2023）** 提供文字与三维动作的检索基线。两篇结合看，最值得追的是“另一条语义很近的描述怎么办”：TMR 避免把近邻强当负例，LAVIMO 还将过阈值的相似度保留为训练目标，并把成对训练扩展到三种模态。[站内 TMR 解读](/blog/iccv2023-tmr/) · [LAVIMO 的目标矩阵][align]
- **Fine-Grained Motion Retrieval（IEEE TMM 2026）** 是作者明确标注的扩展。CVPR 版研究的是增加视频后，相似动作能否在全局空间中靠得更近；TMM 版增加语音口令，并进一步问“查询的哪个局部对应身体哪一部分、哪一段时间”。想理解视频为什么有用，先读这篇；想区分左腿与右腿、先抬手与后抬手，再读期刊版。[作者对版本关系的说明][extension] · [站内期刊版解读](/blog/ieee-tmm2026-fine-grained-motion-retrieval/)

<span id="reading-8" class="reading-anchor"></span>

## 来源

[arXiv HTML 全文][html] · [CVPR 出版记录][venue] · [正式版 PDF][pdf] · [补充消融与渲染细节][supp] · [项目页与视频][project] · [真人评测示例][survey]。截至 2026 年 12 月 2 日，作者项目的 Code 和 Data 按钮目标为空，公开页面可观看检索结果，尚未核实到可运行的训练代码、权重或完整的三模态数据下载。本文对照论文和演示，未运行模型。[项目页源文件][buttons]

</div>

[html]: https://arxiv.org/html/2403.00691v1
[venue]: https://openaccess.thecvf.com/content/CVPR2024/html/Yin_Tri-Modal_Motion_Retrieval_by_Learning_a_Joint_Embedding_Space_CVPR_2024_paper.html
[pdf]: https://openaccess.thecvf.com/content/CVPR2024/papers/Yin_Tri-Modal_Motion_Retrieval_by_Learning_a_Joint_Embedding_Space_CVPR_2024_paper.pdf
[supp]: https://openaccess.thecvf.com/content/CVPR2024/supplemental/Yin_Tri-Modal_Motion_Retrieval_CVPR_2024_supplemental.pdf
[sup2]: https://openaccess.thecvf.com/content/CVPR2024/supplemental/Yin_Tri-Modal_Motion_Retrieval_CVPR_2024_supplemental.pdf#page=2
[sup4]: https://openaccess.thecvf.com/content/CVPR2024/supplemental/Yin_Tri-Modal_Motion_Retrieval_CVPR_2024_supplemental.pdf#page=4
[project]: https://lavimo2023.github.io/LAVIMO/
[swim]: https://lavimo2023.github.io/LAVIMO/static/videos/text2/rank1.mp4
[survey]: https://lavimo2023.github.io/User-Study-LAVIMO/
[buttons]: https://github.com/LAVIMO2023/LAVIMO/blob/255fa3825287965a3b67477c2ce5d4584bc4984c/index.html#L101-L118
[extension]: https://arxiv.org/html/2507.23188v1#S1.p9
[intro]: https://arxiv.org/html/2403.00691v1#S1
[related]: https://arxiv.org/html/2403.00691v1#S2
[fig1]: https://arxiv.org/html/2403.00691v1#S1.F1
[fig2]: https://arxiv.org/html/2403.00691v1#S3.F2
[enc]: https://arxiv.org/html/2403.00691v1#S3.SS1
[align]: https://arxiv.org/html/2403.00691v1#S3.SS2
[retrieve]: https://arxiv.org/html/2403.00691v1#S3.SS3
[data]: https://arxiv.org/html/2403.00691v1#S4.p2
[render]: https://arxiv.org/html/2403.00691v1#S4.p3
[impl]: https://arxiv.org/html/2403.00691v1#S4.p4
[protocol]: https://arxiv.org/html/2403.00691v1#S4.p5
[t1]: https://arxiv.org/html/2403.00691v1#S3.T1
[t2]: https://arxiv.org/html/2403.00691v1#S4.T2
[t3]: https://arxiv.org/html/2403.00691v1#S4.T3
[t4]: https://arxiv.org/html/2403.00691v1#S4.T4
[fig3]: https://arxiv.org/html/2403.00691v1#S4.F3
[baselines]: https://arxiv.org/html/2403.00691v1#S4.SS1
[userstudy]: https://arxiv.org/html/2403.00691v1#S4.SS3
[limits]: https://arxiv.org/html/2403.00691v1#S4.SS4
