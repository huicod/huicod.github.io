---
title: "[CVPR2026] MoVie：用骨架动作基元帮助视频辨认每一帧在做什么"
description: "沿着一个人从椅子上起身的例子，读懂 MoVie 如何把身体运动投影到动作字典，再用正交映射修正视觉特征。对照四个数据集，解释为什么识别起身获益很大，识别喝什么却可能退步。"
pubDate: "2026-11-30T18:39:00+08:00"
badge: "Paper"
tags: ["MoVie", "CVPR 2026", "动作理解", "时序动作检测", "骨架动作表示", "动作基元", "RGB 与骨架", "多模态学习", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />

<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的英文全文 HTML][reader] · [CVPR 正文 PDF][pdf] · [补充材料 HTML][appendix] · [附录与演示视频（ZIP）][supp] · [作者项目页][project]

<details class="paper-meta" open><summary>论文信息与阅读范围 · CVPR 2026</summary>

*MoVie: Broaden Your Views with Human Motion for Action Detection*。作者为 Di Yang、Mahmoud Ali、Xuanlong Yu、Xi Shen、Quan Kong、Gianpiero Francesca、François Brémond，发表于 CVPR 2026，页码 27313–27323。研究任务是从未剪辑视频中逐帧检测可重叠的人体动作。本文依据 CVF 正文 11 页和补充材料 4 页，核对了论文的检测协议、主表、消融以及逐类别结果。作者项目页的代码按钮尚无有效地址，实验数字取自原文。[CVF 出版记录][record] · [作者项目][project]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

MoVie 让视频检测器在看人物、物体和环境的同时，读取人体骨架每一帧在 **128 个学习到的运动方向**上的激活强度，用这些强度修正视觉特征，再判断这一帧有哪些动作正在发生。在论文的“起身”案例里，躯干前倾和腿部伸展提供了强线索。到了分辨拿杯子还是拿瓶子喝水，身体运动能提供的信息就少得多。[架构图与动作字典][smp] · [原表 4、图 4][analysis]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　日常活动录像往往持续很久，同一时刻还可能发生多件事。常见做法是先从短视频片段提取 RGB 特征，再用时序网络给每一帧打一个或多个动作标签。视觉特征保留了场景和物品，有利于判断人正在和什么交互。[§2–3.1][backbone]

**现有痛点**　房间里同时出现人、椅子和电视，视觉线索可以提示“坐着看电视”，却可能漏掉从坐姿转为站姿的那几帧。骨架能显示身体的变化，但只用整段动作类别训练出来的骨架特征，容易把一串不同的局部运动压成一个粗略类别。[§1、图 1][reader]

**核心矛盾**　RGB 特征编码的是外观和场景语义，骨架编码的是关节位置随时间的变化。把两者直接拼接后，模型仍要自己发现哪些运动变化应该怎样影响视觉判断，而且骨架本身不告诉它手里拿的是什么。[§1、§3.3][mgfr]

**本文目标**　让几何运动帮助视觉模型分辨复杂、并发及短时动作，输出一条逐帧、多标签的时间线。Toyota Smarthome Untrimmed（TSU）同一帧最多可标五项活动，因而强行选一个类别会丢掉真实标签。[§4.1][main]

**切入角度**　人体运动可以同时包含多个成分。把每个人、每一帧的运动写成一组连续系数，便能比较起身过程中哪些方向变化最强，也能把这组变化送入已有的视觉模型。[§3.2、图 4][smp] · [起身示例][analysis]

**核心 idea**　先用预训练骨架字典测出运动成分的强弱，再学一组位于视觉特征空间的正交方向。一次起身激活了哪些成分，就让视觉表示沿相应方向移动多少。调整后的视觉特征仍然保留椅子等上下文，最后的分类由时序网络完成。[式 3–10][mgfr]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

可以把图读成两次投影。第一次在**骨架空间**测量动作，第二次决定这些测量应当怎样改变**视觉空间**里的表示。模型在分类前就让两路信息相遇，最后为每个时刻、每个活动类别输出独立分数。[图 2、§3.2–3.4][smp]

<figure class="reading-figure"><a href="/paper-notes/movie/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/movie/architecture.svg" alt="MoVie 中文架构图，依次展示冻结视频编码器、骨架编码和动作字典、按人池化、正交映射修正视觉特征以及逐帧多标签检测" loading="lazy" /></a><figcaption>沿 RGB 和骨架两路向下读。预训练动作字典与检测时学习的视觉方向矩阵承担不同职责，二者通过同一组动作系数联系起来。依据原文图 2、式 1–10 重绘，可点击放大。</figcaption></figure>

### 关键设计

1. **先保留“哪一帧、哪一个人”。** 对同一段长度为 T 的视频，冻结的 I3D 或 ViCLIP 提取视觉特征，形状为 Cᵥ × T。骨架输入保存坐标、时间、人物、关节四个维度，可以使用 2D 或 3D 坐标。骨架编码器在空间上用多头注意力处理关节关系，在时间上用卷积处理运动，得到 Cₘ × T × M 的特征，M 为保留的人数。多人按姿态置信度筛选，不足时填零。[§3.1–3.2、图 2][smp]

2. **SMP 把骨架变成连续的运动强度。** 动作字典 Dₘ 来自 ViA 的跨视角运动重建预训练，与静态外观成分分开。MoVie 在检测训练中冻结动作字典，把每帧每人的骨架特征投影到 K 个基方向。正文式 3 将结果表述为投影幅度，附录 A.2 用矩阵乘法简写投影。可以确定输出保留 **K × T × M** 个系数，多个基元能同时激活。随后用小型 MLP 整理系数并沿人物维度池化，得到 **K × T**。这一步之后，分类器面向整帧，不再为每一个人单独输出一组标签。[§3.2、式 3–5][smp] · [附录 A.2][sup1]

3. **MGFR 规定动作怎样改写视觉表示。** 设某一帧的骨架系数是 α̂，Q 的每一行是一个与视觉通道数相同的向量。**Qᵀα̂** 就是按当帧各系数加权求和得到的视觉修正量。模型把它乘上强度 λ，加回经过 MLP 的视觉特征。检测训练中的 Q 可以学习，每次迭代用 Gram–Schmidt 重新正交化，限制各行重复指向同一视觉方向。额外的一致性损失要求这项修正接近视觉特征相对时间均值的变化。[§3.3、式 6–8][mgfr]

4. **时间上下文怎样变成动作标签。** 模型保存上一个窗口的历史特征，把它和当前运动修正后的视觉特征沿通道维拼接，再送入交替使用 Transformer 和 TCN 的时序编码器。输出头使用全连接层和 sigmoid，产生“类别数 × 帧数”的分数。一个人起身时仍在打电话，两项都可以在同一帧得高分。这个双标签例子用于说明输出形式。[§3.4、式 9–10][mgfr] · [附录 A.4][sup1] · [补充表 1](/paper-notes/movie/fulltext/supplement/#table-1)

### 一个完整例子

论文图 4 取的是 **Get up（起身）**。对人物从椅子上起来的片段，作者查看各动作系数在这段时间里的变化幅度。第 8 和第 15 个基元变化大，示例中分别对应躯干弯曲和腿部伸展。第 83 和第 64 个基元变化较小，对应较轻微的手臂活动。模型把整组连续强度映入视觉特征，与画面及前一窗口的信息一起用于打分。图中可视化的是一段已知动作上的系数变化，并没有把第 8 个基元预先标注成一个名叫“弯腰”的词，也没有输出弯腰的三维关节轨迹。[图 4、§4.4][analysis]

### 训练与推理

训练时保留已学好的动作字典，视觉主干默认冻结，检测用的投影、时序网络等由逐帧多标签二元交叉熵与对齐损失共同优化。推理时，Charades 和 Multi-THUMOS 需要先从 RGB 估计 2D 骨架，TSU 可使用数据集提供的骨架。作者为 TSU、Charades、Multi-THUMOS、PKU-MMD 分别设置 300、60、60、100 帧窗口。模型可以使用已缓存的历史窗口，但论文没有给出包含姿态估计的在线首帧延迟。[§3.4、§4.1][main] · [附录 A.4][sup1] · [补充表 4](/paper-notes/movie/fulltext/supplement/#table-4)

补充表 8 单列了成本。在 TSU-CS 的 300 帧窗口设置下，作者报告使用 4 张 V100 训练 33 小时，约合 **132 GPU 小时**，每窗口 9.5 GFLOPs。相同表中，MS-TCT 为 19.5 小时和 6.6 GFLOPs，MMFF 为 48 小时和 10.7 GFLOPs。这里的 132 是由卡数与时长相乘所得，表内没有计入重新预训练 I3D、ViCLIP 或运动字典的成本明细。[补充表 8](/paper-notes/movie/fulltext/supplement/#table-8)

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

下表节选原表 1，均为**逐帧 mAP（%，越高越好）**。TSU 的 CS 表示跨受试者，CV 表示跨视角。LAC 只用骨架，MS-TCT 只用视频，MMFF 和 MoVie 同时用视频与骨架。横线表示原表未给该数值。[原表 1][main]

| 方法 | 主要特征 | TSU-CS | TSU-CV | Charades | Multi-THUMOS |
|---|---|---:|---:|---:|---:|
| LAC | UNIK 骨架 | 36.8 | 23.1 | 25.6 | 23.4 |
| MS-TCT | I3D | 33.7 | — | 25.4 | 43.1 |
| DualDETR | I3D | 34.8 | — | 23.2 | 45.5 |
| MoVie | I3D + 骨架 | 49.6 | 28.6 | 29.2 | 46.8 |
| MS-TCT | ViCLIP | 35.8 | — | 16.4 | 39.2 |
| MMFF | ViCLIP + 骨架 | 41.6 | 25.7 | 29.2 | 46.3 |
| **MoVie** | **ViCLIP + 骨架** | **50.1** | **30.1** | **33.5** | **48.3** |

原表 5 另测**事件级 mAP（%）**。这里评价整段活动，PKU-MMD Part I 使用跨受试者划分和 IoU 0.1。TSU 同样采用 CS，正文没有在此明确另报 TSU 的 IoU 阈值。这张表应与逐帧结果分别阅读。[§4.1][main] · [原表 5][analysis]

| 方法 | PKU-MMD Part I-CS | TSU-CS |
|---|---:|---:|
| Pose-RGB | 84.7 | — |
| Augmented-RGB | 86.3 | 15.1 |
| MMFF | 79.6 | 18.3 |
| **MoVie** | **92.8** | **25.6** |

### 消融实验

原表 2 对比融合方式、字典大小与正交约束，原表 3 检验多人和历史信息。表中数值均为逐帧 mAP（%）。[原表 2–3][abl]

| 设置 | TSU-CS | Charades |
|---|---:|---:|
| 仅视觉 | 35.8 | 16.4 |
| 后期融合 | 37.1 | 20.8 |
| 拼接视觉与原始运动特征 | 41.2 | 29.3 |
| MGFR 使用原始运动特征 | 44.1 | 29.6 |
| SMP + MGFR，K = 64 | 41.4 | 30.4 |
| **SMP + MGFR，K = 128，带正交约束** | **50.1** | **33.5** |
| SMP + MGFR，K = 256 | 49.6 | 33.1 |
| SMP + MGFR，去掉正交约束 | 47.3 | 31.1 |

- **字典从哪里来。** 在相同任务上，将跨视角预训练字典换成随机初始化，TSU-CS 从 50.1 降至 46.2，Charades 从 33.5 降至 30.0。换成 PCA 字典为 46.4 和 31.1。单独使用 SMP 的结果为 32.6 和 19.1。[补充表 6](/paper-notes/movie/fulltext/supplement/#table-6)
- **如何看多人和前一段历史。** 从只保留单人改成 MLP 池化，TSU-CS 从 48.3 升至 50.1，Charades 从 32.3 升至 33.5。正文表 3 中，移除历史分别为 49.0 和 32.6。补充表 3 的无历史 TSU-CS 另报 48.1，两处未说明差异来源，此处按正文同表比较。[正文表 3][abl] · [补充表 3](/paper-notes/movie/fulltext/supplement/#table-3)
- **骨架质量比维数更值得检查。** TSU-CS 上，2D 与 3D 骨架的结果分别为 50.1 和 46.3，TSU-CV 为 30.1 和 29.5。在关节坐标上额外加标准差为 4 的高斯噪声，TSU-CS 从 50.1 降到 48.6，Charades 从 33.5 降到 31.7。作者没有把这种扰动等同于关节长期丢失或人物身份追踪错误。[补充表 5](/paper-notes/movie/fulltext/supplement/#table-5) · [补充表 7](/paper-notes/movie/fulltext/supplement/#table-7)

### 关键发现

1. **加入骨架，收益取决于类别。** 原表 4 中，相比仅视觉模型，TSU-CS 的起身提升 46.9 个百分点，搅锅提升 32.8，坐下提升 31.1。相反，用杯子喝水下降 3.4，用瓶子喝水下降 4.1，搅咖啡下降 5.3。关节轨迹能显示身体、手臂是否大幅移动，但杯子与瓶子的区别有时主要在物体外观。[原表 4][analysis]
2. **字典容量和正交约束各有对照。** 在完整模型中取消正交约束，两个数据集分别下降 2.8 和 2.4 个百分点。把字典从 64 扩到 128 收益较大，再扩到 256 则略降。这说明默认设置在所测协议下更合适，仍不能据此认定 128 是人体动作基元的自然数量。[原表 2][abl]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **一份表示，两套可检验的问题。** 可以先问某一帧有哪些动作基元变强，再问这些基元通过 Q 的哪些方向改变了视觉表示。去掉 SMP、取消 Q 的正交约束和用原始特征拼接分别切断了不同环节，比只报告一次“加骨架前后”的对照更容易解释。[式 3–8][mgfr] · [原表 2][abl]
- **场景与身体可以互相纠错。** 光线、背景或房间里的干扰物影响 RGB 时，起立等大幅运动仍可能从骨架中读出。反过来，遮挡造成姿态估计不准时，视频保留的物品和环境依然有价值。图 3 将不同条件下的例子并排，表 4 则把难以从骨架区分的行为单独列出。[原图 3][abl] · [原表 4][analysis]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **基元与语义的关系只核实到个案。** 起身例子的躯干及腿部变化支持局部解释；论文没有给出完整 128 维的人类命名词表，也没有逐维干预后验证每个语义在视角、人物和数据集之间恒定。若想把它用于动作脚本，仍需另外验证可命名性、边界和因果控制。[原图 4][analysis]
- **骨架来源仍决定上限。** 高斯噪声测试表明小到中等坐标扰动下指标缓降。真实场景还可能整只手被挡、两个人的轨迹互换、人物出框。特别是区分“搅锅”和“搅咖啡”时，对手持物及其接触关系进行建模，是原文负结果提示的直接方向。[§4.4][analysis] · [补充材料 B.4–B.5](/paper-notes/movie/fulltext/supplement/#page-3)
- **输出粒度是帧级活动，不是角色轨迹。** 多人池化会合并同一帧内不同人的线索。即使检测出同时有人起身和打电话，输出也未必回答谁在做哪件事。用于逐人定位、动画控制或三维动作生成时，还需要额外的监督和输出接口。[式 5、9–10][mgfr]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **ViA。** 通过不同表演者之间的运动重定向学习骨架中与动作有关的表示，为 MoVie 提供预训练分解思路与字典。MoVie 接着解决如何把这些基方向的逐帧激活交给 RGB 检测器。[ViA 原文](https://arxiv.org/abs/2209.00065) · [MoVie §3.2][smp]
- **LAC（ICCV 2023）。** 同一研究脉络中的骨架动作分割工作，以合成的重叠动作训练逐帧辨别动作的能力，也是 MoVie 表 1 的骨架单模态对照。若问题是“骨架内部如何拆分动作”，先看 LAC；若问题是“骨架何时能帮助看懂视频”，看 MoVie 的融合消融与逐类别结果。[LAC 站内解读](/blog/iccv2023-lac/) · [MoVie 表 1][main]
- **MS-TCT（CVPR 2022）。** 提供结合卷积与 Transformer 的时序动作检测器。MoVie 在时间建模之前加入骨架条件，因此可将相同视觉主干下的 MS-TCT 结果，与原表 2 中更严格的融合对照一起读。[MS-TCT 原文](https://openaccess.thecvf.com/content/CVPR2022/html/Dai_MS-TCT_Multi-Scale_Temporal_ConvTransformer_for_Action_Detection_CVPR_2022_paper.html) · [MoVie 表 2][abl]

<span id="reading-8" class="reading-anchor"></span>

## 来源

- [MoVie 正式会议记录][record] · [正文 PDF][pdf] · [英文全文 HTML][reader]
- [可翻译的补充材料][appendix] · [CVF 补充材料包，含 4 页附录及定性视频][supp] · [作者项目页][project]

</div>

[reader]: /paper-notes/movie/fulltext/
[appendix]: /paper-notes/movie/fulltext/supplement/
[sup1]: /paper-notes/movie/fulltext/supplement/#page-1
[backbone]: /paper-notes/movie/fulltext/#page-3
[smp]: /paper-notes/movie/fulltext/#page-4
[mgfr]: /paper-notes/movie/fulltext/#page-5
[main]: /paper-notes/movie/fulltext/#page-6
[abl]: /paper-notes/movie/fulltext/#page-7
[analysis]: /paper-notes/movie/fulltext/#page-8
[record]: https://openaccess.thecvf.com/content/CVPR2026/html/Yang_MoVie_Broaden_Your_Views_with_Human_Motion_for_Action_Detection_CVPR_2026_paper.html
[pdf]: https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_MoVie_Broaden_Your_Views_with_Human_Motion_for_Action_Detection_CVPR_2026_paper.pdf
[supp]: https://openaccess.thecvf.com/content/CVPR2026/supplemental/Yang_MoVie_Broaden_Your_CVPR_2026_supplemental.zip
[project]: https://walker1126.github.io/MoVie-project/
