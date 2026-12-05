---
title: "[Eurographics2026] Interaction Tracking：两个人击掌时，怎样跟住参考动作、保持平衡？"
description: "解读 Physics-Based Motion Tracking of Contact-Rich Interacting Characters。从两只手相碰的一刻，看双人动捕怎样在物理仿真中执行、后加入的专家怎样补偿跟踪偏差，以及 85.2% 的成功率究竟衡量什么。"
pubDate: "2026-12-05T17:05:00+08:00"
badge: "Paper"
tags: ["Interaction Tracking", "Eurographics 2026", "Computer Graphics Forum", "双人交互", "物理动作跟踪", "强化学习", "渐进神经网络", "InterHuman", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML][html] · [期刊终稿 PDF][pdf] · [奖励与训练参数附录][supp] · [作者演示][project] · [代码][repo]

<details class="paper-meta"><summary>论文信息 · Eurographics 2026 / Computer Graphics Forum</summary>

*Physics-Based Motion Tracking of Contact-Rich Interacting Characters*。作者为 Xiaotang Zhang、Ziyi Chang、Qianhui Men 和 Hubert P. H. Shum，来自杜伦大学与布里斯托大学。论文收入 Eurographics 2026，载于 *Computer Graphics Forum* 第 45 卷第 2 期，文章号 e70336。下文以正式版为准；架构图在期刊版编号为图 2，在 arXiv HTML 中为图 1，六张实验表的编号一致。[出版记录][doi] · [作者下载页][project] · [arXiv 版本][abs]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**给定两个人已经录好的动作，作者训练一个控制器，让两个物理角色在彼此碰撞、受力偏离参考后，仍能把动作跟下去。** 第一个专家先学整套动作；当它的跟踪奖励不再增长，就固定它，加入新专家，优先学习旧策略容易失手的状态。新专家输出的是对原关节控制目标的修正。InterHuman 测试中，四专家模型成功跟完 **85.2%** 的回合，手工给专家划分动作难度的基线为 **78.7%**。[原文架构][arch] · [表 1][t1]

<figure class="reading-figure"><video controls playsinline preload="none" style="display:block;width:100%;height:auto" poster="https://arxiv.org/html/2604.07984v1/figures/comparison_object_perturb_kg.png" aria-label="作者的扰动演示，四组仿真角色跟踪同一段参考，比较受外来物体干扰后能否继续"><source src="https://hubertshum.com/publications/eg2026physics/files/eg2026physics.mp4#t=151,164" type="video/mp4" /><a href="https://www.youtube.com/watch?v=0tp6X_VSgmc&amp;t=151s">观看作者演示对应时段</a></video><figcaption>点击播放作者视频约 2:31–2:44 的片段。约 2:35 可见黄色的 7 kg 物体进入画面；先看左上角作者方法能否在偏离后接续原动作，再与其他三格比较。封面来自论文的分质量对照图。<a href="https://www.youtube.com/watch?v=0tp6X_VSgmc&amp;t=151s">观看完整演示</a> · <a href="https://arxiv.org/html/2604.07984v1#S4.F3">扰动原图</a></figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　物理动作跟踪已有一条成熟路线：给虚拟角色一段动捕作为参考，策略在每一步读取自身状态和下一帧目标，再驱动关节去模仿。只要角色能在物理引擎中执行，重力、地面支撑以及外界碰撞就会影响实际姿态。[单角色跟踪与相关工作][related] · [任务定义][task]

**现有痛点**　作者在引言里举了击掌的例子。动捕告诉系统两只手应该何时、在哪里相遇。到了物理引擎里，若一人的手早到一点，接触就可能推偏另一人的手腕和躯干。此时双方下一帧都面对新的跟踪误差，两段单独看很准的动作放在一起也可能失稳。[引言][intro]

**核心矛盾**　站稳、迈步等常见状态在很多片段中反复出现，高密度接触导致的偏差只在部分时刻出现。若新专家从头重学，算力花在已经会的动作上；若一直改同一套参数，在补困难样本时又可能丢掉先前学好的能力。[渐进跟踪设计][progressive] · [训练奖励曲线][curves]

**本文目标**　输入两人时间对齐的参考动作，让两个模拟人体在同一个有碰撞的环境中复现它们。每个角色都有当下已执行的身体状态和下一帧参考目标，输出要能实际驱动关节。两人表演什么、何时接近，已经由参考片段给定。[任务定义][task] · [双人仿真实现][two]

**切入角度**　同样的手间距可以对应轻轻靠近，也可以对应已经发生、难以承受的接触。作者用“现有策略在这里跟得怎么样”来识别难例。奖励低就增加学习机会，这样不必人为给每段动作标上难度等级。[采样规则][sampling] · [门控机制][policy]

**核心 idea**　让后加入的专家在旧动作指令上做修正，并借用旧网络已学到的身体控制特征。另训一个小网络，从当前观测估计各专家的跟踪奖励。它帮助分配难例，也让系统在运行时针对不同状态选用合适的专家输出。[策略模型][policy] · [评估时的专家选择][gatecode]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

<figure class="reading-figure"><a href="/paper-notes/interaction-tracking/architecture.svg"><img loading="lazy" src="/paper-notes/interaction-tracking/architecture.svg" alt="双人接触跟踪架构。两个角色各读自身状态和下一帧参考，共用渐进专家策略；输出的关节目标经 PD 控制器在同一仿真中执行。训练时用跟踪奖励抽取动作、分配难例，评估时选择预测奖励最高的已启用专家。" /></a><figcaption>按期刊图 2、正文 §3 及公开实现重绘，可点击放大。图里的两种“选择”发生在不同时间：训练回合开始时选择练哪段动捕，执行某一帧时选择哪一级专家给出控制。<a href="https://hubertshum.com/publications/eg2026physics/files/eg2026physics.pdf#page=4">查看期刊图 2</a> · <a href="https://arxiv.org/html/2604.07984v1#S2.F1">查看 HTML 架构图</a></figcaption></figure>

沿着击掌动作走一遍。相碰前，两人根据各自的姿态和参考抬手。相碰后，物理引擎先算出实际位置和速度；若手或躯干偏离，下一步策略就会读到更新后的状态。公开实现对两人各调用一次**同一套策略**，再把两组关节目标交给同一仿真环境。两人既共享参考动作的时间轴，也会通过物理接触影响对方。读这张图时，关节目标、仿真求出的力矩、跟踪后的实际姿态是三个依次产生的量。[两次策略调用][twopolicy] · [动作执行][two]

### 关键设计

1. **先写清楚单个角色能看到什么、能控制什么。** 人体有 24 个刚体和 69 个自由度。观测包括自身身体状态，以及与下一帧目标在刚体位置、旋转、线速度、角速度等方面的差异。策略输出关节的目标值，比例–微分（PD）控制器根据实际关节状态施加力矩。对手的接触通过仿真改变本角色的状态，下一步才能据此纠偏。[观测][obs] · [动作定义][action] · [双人观测构造][obscode]

2. **用可计算的跟踪奖励定义“哪里难”。** 奖励比较模拟角色与动捕目标的刚体位置、朝向、线速度、角速度、关节位置和关节速度。附录给前两项权重 0.4、0.2，其余各 0.1，再另加能耗惩罚以抑制过大的驱动。一个片段的近期平均跟踪奖励越低，下次训练被抽到的概率就越大。这里的困难信号来自跟踪表现，系统无需测得动捕演员击掌时的真实受力。[奖励定义][reward] · [式 4 的抽样规则][sampling] · [附录表 2–3][supp]

3. **逐个增加专家，保留旧专家的控制能力。** 每位专家是三层 MLP。先用全数据训练第一位，预测奖励的增长停滞后冻结旧专家、启用下一位。按论文设计，新专家复制先前的部分网络参数，末层从零开始；横向适配器把旧专家的中间特征引入新专家。比如接触前的抬臂已经学好，新专家可以把容量花在手碰偏后的修正上。文中没有把某一位专家指定为“只管手”或“只管平衡”。[渐进专家与初始化][policy] · [动作残差实现][residual]

4. **门控预测的是奖励，动作通过残差组合。** 门控网络读当前状态和目标，为已启用的专家分别估计跟踪奖励，训练信号来自仿真。论文通过预估奖励较低的样本训练新专家；随着能力提高，再扩大它接触的样本范围。公开代码在评估时取预测奖励最高的已启用专家。选第三位，就使用包含前级动作和后续修正的第三级输出。以此可以同时解释“选一个专家”和“沿用旧专家动作”为何能在同一步发生。[门控训练][loss] · [动作累加][residual] · [评估选择][gatecode]

5. **把“多抽哪段”和“这一帧交给谁”作为两个独立实验。** 前者比较整段动捕的近期平均表现，影响回合开始时的抽样分布。后者比较当前状态下各专家的估计能力，影响新专家学习哪些样本。作者用 PPO 更新活动专家，单独拟合门控，并在论文完整配置中用适配器损失鼓励复用旧特征。抽片段看表 6，训练新专家的样本分配看表 5，把两者分开才能解释训练时长的变化。[片段抽样][sampling] · [损失函数][loss] · [原表 5][t5] · [原表 6][t6]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验 · 能把整段双人参考动作跟完吗？

作者在 Isaac Lab 中模拟两具各含 24 个刚体、69 个自由度的 SMPL 人体。InterHuman 提供约 100 万帧、约 10 小时的双人动作，帧率为 30 FPS。一次评测回合只有在**每一帧的平均关节位置误差都低于 0.5 米**时才计为成功，成功率的分母是评测回合数。MPJPE 则回答关节离目标平均有多远，以下保留原表数值，表头未标注长度单位。论文也未单列接触点命中率或接触力误差。[正式版 §4.1–4.3.1，第 5 页](https://www.hubertshum.com/publications/eg2026physics/files/eg2026physics.pdf#page=5)

下表合并原表 1、2。MLP 是三层单网络，MoE 使用混合专家。PNN 是作者实现的手工分组渐进基线：在 InterHuman 上按两人的平均相对距离分四组，在 AMASS 上按平均关节速度分组。AMASS 的补充实验取约 200 个单人片段，共 300 分钟、30 FPS，单独评估单人跟踪。[正式版原表 1、2，第 6 页](https://www.hubertshum.com/publications/eg2026physics/files/eg2026physics.pdf#page=6)

| 数据集 | 方法 | 训练集成功率 ↑ | 训练集 MPJPE ↓ | 测试集成功率 ↑ | 测试集 MPJPE ↓ |
| --- | --- | ---: | ---: | ---: | ---: |
| InterHuman 双人 | MLP | 53.3% | 81.3 | 28.5% | 117.0 |
| InterHuman 双人 | MoE | 76.2% | 55.7 | 64.0% | 69.4 |
| InterHuman 双人 | PNN | 82.3% | 50.9 | 78.7% | 58.1 |
| InterHuman 双人 | **本文方法** | **91.8%** | **37.9** | **85.2%** | **43.4** |
| AMASS 单人 | MLP | 71.5% | 56.0 | 66.5% | 72.3 |
| AMASS 单人 | MoE | 86.3% | 47.2 | 82.9% | 53.1 |
| AMASS 单人 | PNN | 91.6% | 42.8 | 88.4% | 46.5 |
| AMASS 单人 | **本文方法** | **96.7%** | **36.1** | **93.0%** | **40.2** |

在最贴近本文任务的 InterHuman 测试集上，本文方法的整段成功率比手工分组 PNN 高 **6.5 个百分点**，关节误差从 **58.1 降至 43.4**。两项指标一起改善，说明控制器既更常坚持到片段结束，也更贴近参考姿态。若只看单人 AMASS 的 93.0%，会高估它处理身体相互干扰时的表现。[原表 1](https://arxiv.org/html/2604.07984v1#S4.T1) · [原表 2](https://arxiv.org/html/2604.07984v1#S4.T2)

### 抗扰动 · 身体被碰偏与输入观测有误

作者分别随机向角色投掷不同质量的物体、向输入观测加入噪声。**本文方法和三个基线都在带对应扰动的环境里重新训练。** 原表 3 给出两类条件的汇总结果。图中另列 3、7、15 kg 物体和 0.1、0.3、0.7 三档噪声的示例，原表没有按这些档位分别报告成功率。[正式版原表 3 与图 4、5，第 6 页](https://www.hubertshum.com/publications/eg2026physics/files/eg2026physics.pdf#page=6)

| 方法 | 物体扰动下跟踪成功率 ↑ | 物体扰动下 MPJPE ↓ | 观测噪声成功率 ↑ | 观测噪声 MPJPE ↓ |
| --- | ---: | ---: | ---: | ---: |
| MLP | 14.5% | 177.6 | 20.3% | 139.9 |
| MoE | 52.4% | 90.6 | 57.1% | 81.1 |
| PNN | 55.3% | 84.3 | 59.5% | 77.0 |
| **本文方法** | **75.3%** | **59.0** | **80.2%** | **52.9** |

与 PNN 比，本文方法在物体扰动和噪声扰动下的成功率分别高 **20.0** 和 **20.7 个百分点**。另一个定性例子在播放中突然切换参考动作，两名角色从旋转转入另一种交互后仍继续跟踪。论文对这种切换给出了画面，未统计多个切换点的成功率。[原表 3](https://arxiv.org/html/2604.07984v1#S4.T3) · [正式版切换图 6，第 7 页](https://www.hubertshum.com/publications/eg2026physics/files/eg2026physics.pdf#page=7)

### 消融 · 多加一个专家带来多少改善？

原表 4 随训练进程逐个启用专家。“本阶段耗时”只计新增专家所用的时间；前三阶段的 29、19、15 小时，加上第四阶段的 7 小时，合计正好是完整配置的 **70 小时**。作者报告的设备为一张 NVIDIA A100。[正式版原表 4、5，第 7 页](https://www.hubertshum.com/publications/eg2026physics/files/eg2026physics.pdf#page=7)

| 已启用专家数 | 成功率 ↑ | MPJPE ↓ | 本阶段耗时（小时） |
| ---: | ---: | ---: | ---: |
| 1 | 61.1% | 83.4 | 29 |
| 2 | 72.6% | 60.2 | 19 |
| 3 | 82.7% | 47.5 | 15 |
| 4 | 85.2% | 43.4 | 7 |
| 5 | 85.8% | 42.7 | 2 |

加入第二位和第三位专家后，成功率分别提高 **11.5** 和 **10.1 个百分点**，从第四位扩到第五位再增 **0.6 个百分点**。四位专家是这套数据上作者采用的配置。[原表 4](https://arxiv.org/html/2604.07984v1#S4.T4)

### 消融 · 给谁分难例，怎样复用旧专家？

原表 5 中，去掉渐进采样策略（PSS）意味着每次启用的新专家都重新接收全数据。去掉适配器意味着切断从旧专家向新专家传递特征的横向连接。只去掉适配器损失时，仍保留这些连接。[正式版原表 5，第 7 页](https://www.hubertshum.com/publications/eg2026physics/files/eg2026physics.pdf#page=7)

| 配置 | 成功率 ↑ | MPJPE ↓ | 总训练时长（小时） |
| --- | ---: | ---: | ---: |
| 完整四专家 | **85.2%** | **43.4** | **70** |
| 去掉 PSS | 68.0% | 64.1 | 167 |
| 去掉适配器 | 76.3% | 60.9 | 122 |
| 只去掉适配器损失 | 82.3% | 49.1 | **70** |

去掉 PSS，训练多花 **97 小时**，成功率反而低 **17.2 个百分点**。去掉适配器多花 52 小时、少 8.9 个百分点。只去掉适配器损失，总时长仍为 70 小时，成功率低 2.9 个百分点。表中 167 小时对应“去掉 PSS”的消融行，不能直接当作 PNN 基线的训练时间。[原表 5](https://arxiv.org/html/2604.07984v1#S4.T5)

### 采样对照 · 下一回合该抽哪段动作？

原表 6 改变训练时抽取参考动作片段的概率。它考察的是回合开始前怎样挑片段；原表 5 则考察新专家从哪些困难样本学习。下表的成功率和平均回合时长均取自**训练阶段**。时长统计仿真持续到提前终止或最长时限的秒数。[正式版原表 6，第 8 页](https://www.hubertshum.com/publications/eg2026physics/files/eg2026physics.pdf#page=8)

| 片段采样规则 | 训练阶段成功率 ↑ | 平均回合时长（秒） ↑ |
| --- | ---: | ---: |
| 均匀抽样 | 74.4% | 14.9 |
| 长片段优先 | 81.7% | 17.1 |
| 低成功率优先 | 88.4% | 20.5 |
| 低跟踪奖励优先 | **91.8%** | **21.2** |

从二元的成功判定改用连续的跟踪奖励，训练成功率多 **3.4 个百分点**、平均回合延长 **0.7 秒**。即便两段都跟到了结尾，误差较大的一段仍可能得到更低奖励，从而被更频繁地抽到。[原表 6](https://arxiv.org/html/2604.07984v1#S4.T6)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **跟踪误差本身可以用来安排练习。** 两人的平均距离只是接触难度的一种代理量；同样近，碰撞发生前后对控制器的要求可能完全不同。利用现有策略的奖励分配样本，可以把训练机会集中到它确实跟不住的状态。四专家配置去掉这项分配后，成功率从 85.2% 降至 68.0%，训练时间却从 70 小时增加到 167 小时。[原表 5][t5]
- **专家数有可量化的边际收益。** 前三位专家累积达到 82.7% 的成功率，第四位提高到 85.2%，第五位再增至 85.8%。结论取决于 InterHuman 的规模和交互分布；换成更精细的手部接触任务，仍需重新检查多一个专家改善了哪些失败案例。[原表 4][t4]
- **一个可检验的后续问题是“手究竟接对了吗”。** 论文的整段成功率以每帧平均关节误差为准。即使手腕在接触瞬间偏离，其他关节跟得足够准，回合仍可能达标。若要研究击掌本身，可以额外对照两掌首次相遇的帧、接触持续时间与表面位置；这些是由评测定义引出的后续指标。[成功判据与主结果][mainresult]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **任务依赖两段配对参考。** 部署时需要知道双方接下来应模仿的姿态。若只观测到一个真人，要另一个虚拟角色自主决定是否伸手、何时回应，还需要提供生成该角色参考动作的机制。[任务定义][task] · [双人输入][obscode]
- **门控里的“信心”指预测跟踪奖励。** 观测噪声或极快的姿态变化同样可能造成低奖励。论文用该信号有效地分配难例，尚未逐帧标注接触力并验证奖励与力的对应关系。表 3 测到的抗扰动能力还包含在相应扰动环境中重新训练的收益。[门控定义][policy] · [扰动协议][perturb]
- **公开代码与终稿有两处值得对照。** 其一，终稿式 7 将表示分配比例的量写作取 1 和奖励比值中的较大者，按字面它可以超过 1。仓库包含多种分配实现；默认训练配置使用当前活动专家，并关闭适配器损失，与论文完整配置有差异。其二，正文 §4.1 对提前终止阈值的方向与 §4.3.1 的成功定义相冲突；公开的判断函数在平均刚体位置误差**大于** 0.5 米时触发终止。上表沿用正式评测定义。[期刊式 7][formalnet] · [训练入口配置][config] · [路由分支][gatecode] · [终止函数][termination]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **与 PHC 的关系。** 两者都要让一个物理角色跟住许多不同的参考动作，渐进扩展策略容量可以避免持续改写一套参数。本文把问题推进到两个角色会相互传力的环境，并用奖励自动判断哪些状态值得交给新专家。表 1 的 PNN 是作者按两人相对距离手工分组实现的对照，不宜把该行直接当作 PHC 原作者报告的分数。[原文基线说明][baselines] · [PHC 作者项目][phc]
- **与 CLoSD 对读。** CLoSD 同时包含动作规划器和物理跟踪器，仿真结果还会回到规划器，改写下一段参考。本篇固定读入双人参考，把学习能力集中到执行端。如果研究问题是“正确的参考给了，角色一碰仍容易失稳”，本文的消融与问题直接对应。[本站 CLoSD 解读](/blog/iclr2025-closd/) · [本文跟踪定义][task]
- **与 CoShMDM 对读。** CoShMDM 研究不同身形下，如何生成几何关系合适的双人动作。本篇研究参考动作已有时，物理角色在接触之后还能否跟住。如果打算把前者当作后者的参考来源，需要额外评估生成参考的误差怎样传到控制器；本文实验测的是给定数据集参考时的表现。[本站 CoShMDM 解读](/blog/tvcg2026-coshmdm/) · [本文评测][mainresult]

<span id="reading-8" class="reading-anchor"></span>

## 来源

- **正式出版与全文**　[期刊 DOI][doi] · [终稿 PDF][pdf] · [可翻译的 arXiv HTML][html] · [奖励与训练超参数附录][supp]。
- **原图与实验**　[作者项目、视频与下载][project] · [双人评测表 1][t1] · [扰动原图及表 3][perturb] · [四专家消融表 5][t5]。
- **复现材料**　作者提供了策略、训练和仿真代码，README 给出数据下载入口。核查的公开版本中未确认可直接下载的训练后策略权重。本文依据论文和代码静态核对，未运行训练或复算仿真结果。[作者仓库][repo] · [所核对的版本][version]

</div>

[html]: https://arxiv.org/html/2604.07984v1
[abs]: https://arxiv.org/abs/2604.07984
[doi]: https://doi.org/10.1111/cgf.70336
[pdf]: https://hubertshum.com/publications/eg2026physics/files/eg2026physics.pdf
[formalnet]: https://hubertshum.com/publications/eg2026physics/files/eg2026physics.pdf#page=4
[supp]: https://hubertshum.com/publications/eg2026physics/files/supplementary.pdf
[project]: https://hubertshum.com/pbl_eg2026physics.htm
[repo]: https://github.com/xiaotangzh/interaction-tracking
[version]: https://github.com/xiaotangzh/interaction-tracking/tree/8bb792170700ad7594d10a844169e47d8ba19536
[two]: https://github.com/xiaotangzh/interaction-tracking/blob/8bb792170700ad7594d10a844169e47d8ba19536/envs/env_interaction_tracking.py#L92-L132
[twopolicy]: https://github.com/xiaotangzh/interaction-tracking/blob/8bb792170700ad7594d10a844169e47d8ba19536/agents/moex2.py#L260-L293
[obscode]: https://github.com/xiaotangzh/interaction-tracking/blob/8bb792170700ad7594d10a844169e47d8ba19536/envs/env_interaction_tracking.py#L255-L285
[config]: https://github.com/xiaotangzh/interaction-tracking/blob/8bb792170700ad7594d10a844169e47d8ba19536/experiments/moex2.py#L35-L61
[residual]: https://github.com/xiaotangzh/interaction-tracking/blob/8bb792170700ad7594d10a844169e47d8ba19536/models/moe_unfreeze.py#L170-L230
[gatecode]: https://github.com/xiaotangzh/interaction-tracking/blob/8bb792170700ad7594d10a844169e47d8ba19536/models/moe_unfreeze.py#L288-L435
[termination]: https://github.com/xiaotangzh/interaction-tracking/blob/8bb792170700ad7594d10a844169e47d8ba19536/envs/utils/tracking.py#L92-L96
[phc]: https://zhengyiluo.github.io/PHC/
[intro]: https://arxiv.org/html/2604.07984v1#S1
[related]: https://arxiv.org/html/2604.07984v1#S2.SS1
[arch]: https://arxiv.org/html/2604.07984v1#S2.F1
[task]: https://arxiv.org/html/2604.07984v1#S3.SS1
[obs]: https://arxiv.org/html/2604.07984v1#S3.SS1.SSS1
[reward]: https://arxiv.org/html/2604.07984v1#S3.SS1.SSS2
[action]: https://arxiv.org/html/2604.07984v1#S3.SS1.SSS3
[sampling]: https://arxiv.org/html/2604.07984v1#S3.SS1.SSS4
[progressive]: https://arxiv.org/html/2604.07984v1#S3.SS2
[policy]: https://arxiv.org/html/2604.07984v1#S3.SS2.SSS1
[loss]: https://arxiv.org/html/2604.07984v1#S3.SS2.SSS2
[baselines]: https://arxiv.org/html/2604.07984v1#S4.SS2
[mainresult]: https://arxiv.org/html/2604.07984v1#S4.SS3.SSS1
[perturb]: https://arxiv.org/html/2604.07984v1#S4.SS3.SSS2
[curves]: https://arxiv.org/html/2604.07984v1#S4.F6
[t1]: https://arxiv.org/html/2604.07984v1#S4.T1
[t4]: https://arxiv.org/html/2604.07984v1#S4.T4
[t5]: https://arxiv.org/html/2604.07984v1#S4.T5
[t6]: https://arxiv.org/html/2604.07984v1#S4.T6
