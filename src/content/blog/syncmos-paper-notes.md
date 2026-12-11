---
title: "[CVPR2026] SyncMos：用单人动作模型生成多人递瓶，怎样让两只手赶上同一拍？"
description: "从递瓶的两个手腕关键帧，读懂 SyncMos 如何把叙事拆成有先后和并行关系的事件，复用 LINGO，通过时间变形和扩散后验采样调整动作。核对抓取时刻实验、规划消融、二十人交接的适用范围与作者代码。"
pubDate: "2026-12-03T10:40:00+08:00"
badge: "Paper"
tags: ["SyncMos", "CVPR 2026", "多人交互", "人景交互", "事件规划", "时间控制", "运动扩散", "LINGO", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**读原文，看递交对照**　[本站正文 HTML（9 页）][reader] · [补充材料 HTML（5 页）][reader-supp] · [作者版 PDF][pdf] · [补充材料 PDF][supp] · [作者演示][project] · [公开代码][repo]

<details class="paper-meta"><summary>论文信息与阅读范围 · CVPR 2026</summary>

*SyncMos: Scalable Motion Synchronisation for Multi-Agent Scene Interaction*，发表于 CVPR 2026，第 8174–8182 页。作者为 Lingxiao Li、Dongwon Kim（共同一作）、Lingyan Ruan、Bin Chen、Taesoo Kwon 和 Taehyun Rhee，来自墨尔本大学与汉阳大学。本文对照 9 页正文、5 页补充材料、作者演示及公开实现。下文的抓取成功率和多人结果均为作者报告，代码细节来自静态阅读，未运行模型。[会议记录][venue] · [作者项目][project] · [核对的代码版本][repo]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**会递瓶的人和会接瓶的人，分别生成出来，也可能错过彼此。** SyncMos 先把“递”与“接”写成应当同时发生的两个事件，再让单人模型各演一遍，找到两只手各自最靠近交接点的时刻，调整两段动作的快慢，最后用扩散模型重新生成调整过的动作。[原文总体框架][p2] · [双人同步代码][mid]

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,220px),1fr));gap:12px">
<figure class="reading-figure" style="margin:0"><a href="https://www.lingxiao.one/SyncMos_Project_page/static/gifs/handover_b.gif"><img loading="lazy" width="640" height="360" style="width:100%;height:auto" src="https://www.lingxiao.one/SyncMos_Project_page/static/gifs/handover_b.gif" alt="作者的黄色 LINGO 基线，两个人伸手的时刻错开。" /></a><figcaption>单人模型 LINGO。先看右边的人何时伸手，再看左边的人何时把手送到中间。</figcaption></figure>
<figure class="reading-figure" style="margin:0"><a href="https://www.lingxiao.one/SyncMos_Project_page/static/gifs/handover_a.gif"><img loading="lazy" width="640" height="360" style="width:100%;height:auto" src="https://www.lingxiao.one/SyncMos_Project_page/static/gifs/handover_a.gif" alt="作者的粉色 SyncMos 结果，两个人在同一时段把手伸向中间。" /></a><figcaption>SyncMos。两人伸手的时段更接近。画面适合观察时机，手指能否握牢物体还要单独验证。两图均来自作者项目。</figcaption></figure>
</div>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　单人场景动作模型已经能让角色根据文字走到桌边、伸手拿瓶。双人生成模型也能学到配合动作。但把两条各自自然的单人轨迹放进同一个房间，模型并不知道另一个人何时准备好。[原文 §1–2][p2]

**现有痛点**　“甲拿瓶，递给乙，乙接过再喝”至少有两种时间要求。乙不能先喝后接，可是递出与接住又必须有一段重叠。把所有动作排成一条队列会拆散交接；让每个人只按自己的队列演，仍可能出现一个人已经收手、另一个人才伸手。[补充 §A.2][s1]

**核心矛盾**　文字描述的是角色之间的关系，动作模型生成的是某个人每一帧的姿势。计划里写着“同时”，并没有告诉模型两段长度和节奏各异的动作里，究竟哪两帧应当对齐。[原文 §4–5][p4]

**本文目标**　在已有三维场景中，从自然语言生成多角色连续动作，让跨人的先后关系落实到动作时间线上，也能在指定位置安排递交。增加角色时，继续使用同一个预训练单人模型。[原文概览][p2]

**切入角度**　先让每个人试演。在粗动作中找到与交互最相关的一刻，两人的差异就变成可以测量的帧数。时间控制从抽象的“一起做”变成了“将这个姿势提前或推迟几帧”。[原文图 4][p4] · [腕部选帧实现][wrist]

**核心 idea**　上层用事件图决定哪些动作要等、哪些要一起做；下层先用时间变形造出一条期望轨迹，再让冻结的扩散模型沿这条轨迹修正动作。事件图决定对齐谁，单人运动先验负责调速后身体该怎么动。[原文式 3–4][p5]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

输入是一段多人叙事和一个带物体位置的三维场景。规划器输出每个人的事件、依赖关系和空间目标。LINGO 为每个人生成粗动作并缓存中间状态；同步模块从这些动作计算需要挪动的关键时刻，以变形后的轨迹引导剩余去噪。最终拿到的是**每个角色随时间变化的三维姿态**。[原文图 1][p2] · [原文图 2][p3] · [算法 1][p4] · [算法 2][p5]

<figure class="reading-figure"><a href="/paper-notes/syncmos/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/syncmos/architecture.svg" loading="lazy" alt="SyncMos 架构，从文本和三维场景得到单角色事件、并行与先后关系和空间目标，分别生成粗动作，再根据接触时机变形时间轴，从缓存的扩散状态细化每个角色的连续动作。" /></a><figcaption>据原文图 1、2、4 及算法 1–2 重绘。先沿事件图找到需要同步的两个人，再沿动作分支追踪两样东西：重定时的目标轨迹，以及第二遍去噪复用的中间状态。点击可放大。</figcaption></figure>

### 关键设计

1. **把一句多人叙事拆成单人事件，保留跨人的边。** 规划器读取叙事、场景描述和可用动作标签，通过少量示例，在一次回答中给出机器可读的事件图。节点包含“谁、做什么”，动作描述还可指定哪只手、哪件物体。对递瓶来说，“甲拿起瓶子”先于“甲递出”，“甲递出”与“乙接过”用并行关系连接，“乙喝水”依赖“乙接过”。无关角色可以继续做自己的事。[正文 §4.2][p3] · [补充 §A.2][s1]

2. **在同一个空间坐标系里决定站位和交接点。** 系统把家具的三维有向包围盒投到地面，生成占用网格，典型格宽为 0.3 米。空间推理器结合空地、物体和事件，为每人给出骨盆所在的格子、动作，以及需要时的目标物和手部位置。论文图 3 指定在格子 (10, 18) 递瓶。两个人应分站交接点两侧，手伸向同一处；否则即使同时伸手，也可能隔着一张桌子。[原文图 3][p3] · [补充 §A.1、A.3][s2]

3. **第一遍生成粗动作，保留第二遍可继续使用的状态。** LINGO 每个动作块接收前一块的末两帧、相对目标位置、场景体素和带时间信息的文本条件。作者用 100 步扩散配置，从噪声反推到中间步 **t = 30** 就先估计干净姿态，拼出粗轨迹，同时保存含噪状态、步数和条件。这里的 30 是扩散过程的时间步，与动作片段的第 30 帧是两个量。到这一步便可估出谁早到、谁晚到。[原文算法 1][p4] · [式 1–2][p5]

4. **用时间变形提出目标，用扩散后验采样细化。** 给定关键帧及其偏移，样条时间变形在保持片段总长的条件下拉伸一侧、压缩另一侧，生成目标轨迹 **y**。只播放这条轨迹容易让伸手或收手看起来忽快忽慢。SyncMos 从缓存状态适量加噪再去噪，在每步加入让预测干净动作靠近 **y** 的梯度。损失比较的是整段姿态与目标轨迹的平方距离；它通过追踪变形轨迹**间接**控制动作时刻，论文没有在这里求解握力或物体动力学。[式 3–4][p5] · [算法 2][p5]

### 一个完整例子：第 10 帧来早了，第 20 帧来晚了

假设甲的手在第 10 帧最靠近交接点，乙在第 20 帧才到。**作者的双人交互代码**会分别找出两条粗动作的最佳手腕帧，取两者帧号的整数平均，并限制到两段动作都有的范围。这里得到目标第 15 帧，于是甲推迟 5 帧，乙提前 5 帧。两条轨迹各自重定时、各自细化。数字借用补充材料解释指标的例子，用来演算这段代码；上方动图没有标出实际帧号。[双人目标帧与偏移，第 637–667 行][mid] · [补充 §C.1][s4]

这解释了“同时开始播放”为什么不够：两人即使同时起步，中途到达交接点的帧仍可能不同。也解释了为什么要再量一次结果：第 15 帧是给去噪器的**目标**，重新生成的腕部最接近交接点的时刻仍可能偏离它。单人抓取实验则有自己的时刻定义，按手腕首次进入物体距离阈值计时。[腕部选帧代码][wrist] · [抓取实验协议][p6]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 先查事件图：能否安排好“先接再喝”？

作者构建了住宅、办公室和餐厅三类场景，共 30 条叙事，每条涉及 2–5 人。一半侧重并行同步，一半侧重因果依赖；合计 331 个事件、315 条依赖。EC 衡量标注事件中有多少匹配了角色和动作，DA 衡量标注依赖中有多少被正确恢复。通过场景要求事件和关系全部正确。下表节选正文表 1，同一模型下更换规划方法。[正文表 1][p7] · [标注与指标][s3]

| 子集及语言模型 | 规划方法 | EC ↑ | DA ↑ | 完全通过的场景 ↑ |
|---|---|---:|---:|---:|
| 并行同步 · GPT-4o | Event-Driven Storytelling | 88.2% | 67.1% | 5/15 |
| 并行同步 · GPT-4o | SyncMos | 100.0% | 86.3% | 8/15 |
| 因果依赖 · GPT-4o | Event-Driven Storytelling | 89.3% | 20.5% | 0/15 |
| 因果依赖 · GPT-4o | SyncMos | 99.3% | 96.9% | 12/15 |
| 并行同步 · GPT-4o-mini | Event-Driven Storytelling | 89.8% | 71.4% | 5/15 |
| 并行同步 · GPT-4o-mini | SyncMos | 100.0% | 67.2% | 5/15 |

长因果链的改善最清楚。小模型的并行结果揭示了另一面：能列齐事件，仍会连错关系。即使计划完全通过，还要检查生成动作中的手有没有赶上。[原表 1][p7]

### 再查动作：指定早到或晚到，手真的赶得上吗？

15 个抓取测试位置，每种偏移各重复 10 次。论文要求实现的偏移与目标相差不超过 0.1 秒，并用动态时间规整（DTW）识别明显发散的序列。负数表示提前，正数表示推迟。下表按时间顺序重排原表 2，并列原表 3 的实际平均偏移；平均值排除了超过 DTW 阈值的序列。[实验设置][p6] · [原表 2–3][p7]

| 目标偏移 | 原始 LINGO 成功率 | SyncMos 成功率 ↑ | SyncMos 实际平均偏移 |
|---:|---:|---:|---:|
| −1.5 秒 | 0.0% | **37.3%** | −1.260 秒 |
| −1.0 秒 | 0.0% | 75.3% | −0.837 秒 |
| −0.5 秒 | 0.0% | 88.0% | −0.434 秒 |
| +0.5 秒 | 0.0% | 84.7% | +0.454 秒 |
| +1.0 秒 | 0.0% | 78.0% | +0.944 秒 |
| +1.5 秒 | 0.0% | **76.0%** | +1.430 秒 |

**提前和推迟并不对称。** 同样挪 1.5 秒，提前只有 37.3% 成功，推迟仍有 76.0%。作者对提前一侧的分析是，许多轨迹朝正确方向移动了，却没挪够。LINGO 的六个零分只涉及这个“按指定偏移改时间”的测试，它本身可以生成抓取动作。[正文表 2–3 与分析][p7]

### 消融：拿掉规划示例和推理提示各会怎样？

| GPT-4o 规划器，因果依赖子集 | 依赖正确率 DA ↑ | 场景通过率 ↑ |
|---|---:|---:|
| 完整提示 | **96.9%** | **80.0%** |
| 去掉少量示例 | 83.5% | 60.0% |
| 去掉分步推理提示 | 90.0% | 60.0% |

**规划器。** 在这 15 个场景中，两种删法都使整图通过率少了 20 个百分点，去掉示例对逐条依赖的影响更大。**动作生成器。** 另一项实验改变第一遍的停止步，将粗估姿态和完整去噪输出比较；在所选 t = 30 处，相关系数大于 0.8，平均每关节位置误差小于 0.1 米。后一个数字衡量粗估接近同一模型最终输出的程度，不能当成手与瓶子的接触误差。[补充表 1][s4] · [补充图 4][s5]

### 最多测了多少人？“同步”与“碰到”各怎样量？

主文在住宅和餐厅测试 **2、3、5、10 人**依次递物；办公室补充实验增加到 **15、20 人**。一条线性交接链可以很长，但每次主要同步一对相邻角色。三人围桌取酒、落座和举杯是另一个定性案例。作者分别记录了三件事。[正文 §6.3 及图 6][p8] · [办公室与举杯案例，补充图 2–3][s4]

| 指标 | 测量什么 | 读结果时要区分什么 |
|---|---|---|
| TSM，同步调整量（帧） | 各人原本的最佳接触帧相对平均时刻的平均绝对偏差 | 表示原动作需要挪多少 |
| TSE，同步误差（帧） | 调整后的交互帧与目标帧还差多少，取平均绝对值 | 表示时间上还差多少 |
| CD，接触距离（米） | 在交互窗口里，取双方手腕各到共享交接点的距离之和最小的那一帧 | 表示空间上曾有多近；一个时间误差很小的结果也可能留下手腕间隙 |

办公室 20 人曲线上，TSE 约 **6 帧**，CD 约 **0.37 米**（按补充图 3 坐标估读）。后者是两段“腕到目标”距离的和。这个规模实验支持的是长链中的时间误差没有随人数一路增长，仍不足以证明二十人密集协作或物体在指间完成了物理交接。[补充图 3][s4] · [CD 公式][s5]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **“一起做”可以落到动作中间的一帧。** 一个人可以慢慢靠近，另一个可以迅速抬手。只要找对两段动作里有交互意义的时刻，前后的动作仍有各自的节奏。这比强制两个角色的动作同时开始、同时结束更适合递物。[作者时机控制演示][project] · [双人实现][mid]
- **同一例子可以查出三种不同的失败。** 若乙先喝再接，先查事件边；若甲乙都到了却错过彼此，查 TSE；若同一帧伸手仍离得远，查交接目标和 CD。对需要调试多人动画的人，这三个检查点比“整段看起来顺不顺”更能定位该改哪一层。[原表 1–3][p7] · [时序指标][s4] · [接触距离][s5]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **总时长固定。** 当前模块在给定片段内部调整时机。若动作本来已贴近片头，再把抓取提早 1.5 秒会大幅压缩准备动作。让角色多走两秒、重新安排一个过短片段的总长度，是另一类问题。[原文局限][p8]
- **语义、空间和物理各有误差来源。** 含糊叙事可能让规划器连错边，二维地面网格对手指和物体表面的三维几何约束较粗，单人骨干也有自己的动作瑕疵。论文给出了腕部接近度，并未报告物体受力、抓稳后保持时长或多人全身无碰撞率。[作者局限][p8] · [CD 定义][s5]
- **规模和算力需按实际实验理解。** 长链中同时处理的局部交接与二十人彼此耦合的任务难度不同。图 5 给出规划 token 用量，作者描述同步子集每个叙事约一万 token；文章没有给端到端生成秒数或实时帧率。免额外训练指沿用预训练 LINGO 并在采样时加入约束。是否能以相同效果替换成别的动作骨干，仍待实测。[原文 §6.1][p6] · [作者讨论][p8]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **Event-Driven Storytelling 与 LINGO。** 前者是本文规划对照，后者是真正生成身体动作的单人骨干。SyncMos 在它们之间补上两层接口：事件之间要怎样配合，以及粗动作里哪一帧需要调整。作者项目的三人递物动画可并排查看两套方案。[三人住宅递物对照][three] · [原文相关工作][p2]
- **MAGNet。** 若关心双方整段动作如何互相影响，比如双人舞里领舞改变了姿态、跟舞要怎样反应，可以对照 MAGNet 的多角色序列建模。若手头已有能让单人走路、拿物的模型，需求是“让几个人在具体地点和时刻接上”，SyncMos 给出了更直接可检查的中间表示。[MAGNet 站内解读](/blog/arxiv2025-magnet/) · [SyncMos 事件与动作接口][p3]
- **Dyn-HSI。** 两篇都使用场景信息。Dyn-HSI 关注桌子移动后，角色下一段路线和姿态怎样随场景改变；SyncMos 关注物体交接时，另一个人的手有没有在同一时刻赶到。做动态多人场景时，前一种测试查角色是否适应环境变化，后一种测试查跨角色时机。[Dyn-HSI 站内解读](/blog/ieeevr2026-dyn-hsi/) · [作者交接演示][project]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[本站正文 HTML][reader] · [补充材料 HTML][reader-supp] · [CVPR 2026 出版记录][venue] · [作者正文 PDF][pdf] · [补充材料 PDF][supp] · [动图与报告视频][project] · [作者 GitHub][repo]。截至 2026 年 12 月 3 日，仓库已公开场景处理、事件规划、基准和运动同步实现。完整运行还依赖外部 LINGO 权重、场景与人体模型等资源；本文只核查源码和作者报告的结果。[作者运行说明][readme] · [递交实现][mid]

</div>

[reader]: /paper-notes/syncmos/fulltext/
[reader-supp]: /paper-notes/syncmos/fulltext/supplement/
[venue]: https://openaccess.thecvf.com/content/CVPR2026/html/Li_SyncMos_Scalable_Motion_Synchronisation_for_Multi-Agent_Scene_Interaction_CVPR_2026_paper.html
[pdf]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos.pdf
[supp]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos_supp.pdf
[p2]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos.pdf#page=2
[p3]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos.pdf#page=3
[p4]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos.pdf#page=4
[p5]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos.pdf#page=5
[p6]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos.pdf#page=6
[p7]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos.pdf#page=7
[p8]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos.pdf#page=8
[s1]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos_supp.pdf#page=1
[s2]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos_supp.pdf#page=2
[s3]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos_supp.pdf#page=3
[s4]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos_supp.pdf#page=4
[s5]: https://www.lingxiao.one/SyncMos_Project_page/static/pdfs/syncmos_supp.pdf#page=5
[project]: https://www.lingxiao.one/SyncMos_Project_page/
[three]: https://www.lingxiao.one/SyncMos_Project_page/static/gifs/house_3agent.gif
[repo]: https://github.com/CGVXR-UniMelb/SyncMos/tree/02a3cfac15505de12922b05a25b17a93492af8f3
[readme]: https://github.com/CGVXR-UniMelb/SyncMos/blob/02a3cfac15505de12922b05a25b17a93492af8f3/README.md
[mid]: https://github.com/CGVXR-UniMelb/SyncMos/blob/02a3cfac15505de12922b05a25b17a93492af8f3/src/motion_synthesis/motion_generator/motion_generator.py#L637-L674
[wrist]: https://github.com/CGVXR-UniMelb/SyncMos/blob/02a3cfac15505de12922b05a25b17a93492af8f3/src/motion_synthesis/motion_generator/motion_generator.py#L873-L921
