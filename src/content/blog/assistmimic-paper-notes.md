---
title: "[CVPR2026] AssistMimic：扶人起身时，怎样让两个人学会配合？"
description: "解读 Learning to Assist: Physics-Grounded Human-Human Control via Multi-Agent Reinforcement Learning。从床边扶起一人看两套物理策略怎样配合、手怎样随受助者移动，以及鼓励接触在什么条件下改善跟踪。"
pubDate: "2026-12-05T17:45:00+08:00"
badge: "Paper"
tags: ["AssistMimic", "Learning to Assist", "CVPR 2026", "双人交互", "多智能体强化学习", "物理动作跟踪", "照护动作", "PHC", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML 全文][html] · [CVPR 终稿 PDF][pdf] · [附录 HTML][appendix] · [作者演示][project] · [代码与权重入口][repo]

<details class="paper-meta"><summary>论文信息 · CVPR 2026</summary>

*Learning to Assist: Physics-Grounded Human-Human Control via Multi-Agent Reinforcement Learning*。作者为 Yuto Shibata、Kashu Yamazaki、Lalit Jayanti、Yoshimitsu Aoki、Mariko Isogawa 和 Katerina Fragkiadaki。论文发表于 CVPR 2026，页码 38345–38354。主题是双人参考动作的物理跟踪，重点是地面起身和床上照护中持续交换力量的两个人。本文核对了会议终稿、含附录的 arXiv v2 和公开实现。[CVF 出版页][cvf] · [arXiv 记录][abs]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**把受助者也交给一个会行动、可能失去平衡的物理策略，施助者才有机会学到“我的手扶上去以后，对方会怎样动”。** AssistMimic 同时训练这两套策略，让它们在跟踪双人示范时读取对方的姿态和接触反馈。床上照护测试中，将受助者的髋部力矩上限再减半后，完整方法的跟踪成功率为 **73.2%**，去掉接触奖励则为 **27.7%**。[方法图 3][arch] · [论文表 3][t3]

<figure class="reading-figure"><video controls playsinline preload="none" style="display:block;width:100%;height:auto" poster="https://yutoshibata07.github.io/AssistMimic/static/images/teaser.png" aria-label="作者的床边协助对照视频，观察施助者的手是否追随受助者的身体"><source src="https://yutoshibata07.github.io/AssistMimic/static/videos/demo.mp4#t=330,352" type="video/mp4" /><a href="https://yutoshibata07.github.io/AssistMimic/static/videos/demo.mp4#t=330,352">打开演示片段</a></video><figcaption>作者演示约 5:30–5:52。左侧去掉动态手部重定向，右侧为完整方法。先看受助者上身的位置，再看施助者手落在哪里；右上角的侧视图有助于辨认两者之间的间隙。<a href="https://yutoshibata07.github.io/AssistMimic/">完整演示</a> · <a href="https://arxiv.org/html/2603.11346v2#S4.F5">论文图 5</a></figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　单人通用动作跟踪器已经能在仿真里站立、行走，并模仿大量动捕片段。双人系统还可以让一个角色回放参考动作，训练另一个角色做反应。握手或擦肩时，这样的安排可以提供清楚的动作目标。[相关工作][related] · [PHC 作者项目][phc]

**现有痛点**　把同一安排用于床边照护，会出现一个很直观的漏洞：照护者的手还没碰到人，受助者已沿回放轨迹自行坐起。即便画面里的两具身体都走完示范，也看不出帮助有没有起作用。若固定回放的身体与另一人体重叠，仿真的碰撞反作用还可能把两人弹开。[作者的回放反例，图 4][replay]

**核心矛盾**　跟踪器奖励“手到了示范中的位置”，而有效的支撑取决于“手到了对方此刻所在的位置”。一旦受助者起身慢了半拍，这两个目标就分开了。遮挡又使近身动捕的手指轨迹容易出错，越精确地照搬参考，有时越难接住人。[手部重定向][retarget] · [接触奖励][contact]

**本文目标**　给定一对同步的参考动作，在物理仿真中让两人协调执行。受助者保留自主关节控制，却在指定部位受限；施助者需要根据实际偏移调整。即使受助者比训练时更重、关节更难发力，也要尽量跟完整段动作。[任务定义][task] · [动力学测试][robust]

**切入角度**　让双方都使用可学习的控制器。这样，施助者发力会改变受助者的下一步状态，受助者调整身体也会改变施助者接下来需要做什么。用单人跟踪器初始化，两人从训练一开始就已有基本的站立与运动能力。[策略与初始化][policy]

**核心 idea**　两人各自读取自身状态、下一帧目标、对方姿态及接触信息，分别输出关节动作，在同一个仿真里执行。两人靠近时，可根据受助者的实际位置重设施助者的手部目标；手来到对方身边后，训练奖励还会鼓励建立接触，并把受助者的表现计入施助者的回报。[方法图 3][arch] · [奖励分配，式 19][coupling]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

从一段床边扶起的双人示范开始。同一时刻有两类信息：动捕记录了两人下一帧**原本该到哪里**，仿真返回两人**现在实际在哪里、手上有没有受力**。两套策略各用这些信息算自己的动作，交给同一个环境执行。接触改变了下一帧的身体状态，双方因此有机会在动作进行中调整配合。[原文式 1–6][task] · [整体图 3][arch]

<figure class="reading-figure"><a href="/paper-notes/assistmimic/architecture.svg"><img loading="lazy" src="/paper-notes/assistmimic/architecture.svg" alt="AssistMimic 中文架构图，从单人跟踪先验和双人参考，到施助者、受助者两套策略，再到共享物理仿真、接触反馈和联合训练。" /></a><figcaption>按论文图 3、§3.1–3.4 与附录重绘，点击可放大。读图时先分别走一遍两人的观测和动作，再找哪条反馈会改变下一步决策、哪条奖励只在训练时更新策略。<a href="https://arxiv.org/html/2603.11346v2#S2.F3">作者原图</a></figcaption></figure>

### 关键设计

1. **受助者能主动配合，但自身力气有限。** 两个角色有各自的策略参数。作者降低受助者部分关节的比例–微分（PD）增益，并限制能输出的最大力矩。Inter-X 在髋、膝、踝、脚趾使用一半增益和 80 N·m 上限；床上照护还限制躯干，髋部的训练上限只有 20 N·m。训练动作也经过筛选：先用单人控制器跟踪受助者，滤掉它已经能独立完成的片段。这两步给“为何需要另一个人”提供了具体的实验条件。[原表 1][t1] · [动作筛选][training]

2. **复用单人 PHC，把学会看搭档留给双人训练。** 两套策略从同一个单人跟踪先验开始，各自更新。原输入包括自己的姿态、速度等本体状态，以及相对下一帧参考的误差。新加的输入包括搭档的姿态、速度、关节距自己双腕的相对位置、双方手部接触标志、自身肘腕和指尖的仿真接触力，以及自己上一步的动作。扩宽第一层时，把新输入对应的权重初始化为零；从而新增通道不会在第一步就破坏原先学会的跟踪。[观测与式 5–7][policy]

3. **先在示范里找“扶哪里”，再在仿真里找“那里现在在哪”。** 对施助者的每只手腕，在参考动作中找距离它最近的受助者关节作为锚点。记下手腕和各手指相对该参考锚点的位移，再把这些位移加到仿真中同一锚点的实际位置上。正文式 8–9 在两人根部距离足够近时启用该校正。这个锚点由几何距离选取，数据里无需逐帧标注“手掌应托肩”。[动态重定向与公式][retarget] · [手部目标实现][code-retarget] · [超参数表 6][t6]

4. **手部靠近以后，奖励从追位置转向建立接触。** 这里有两个不同的距离：重定向看两人根部间距，论文阈值为 1.3 m；接触奖励看施助者的手腕到受助者最近上身关节的距离，邻域为 0.4 m。进入邻域后，放宽该手的跟踪误差，按距离与指部接触力给奖励，并加上接触奖励项。公开的 Inter-X 代码里，固定加分由“手已靠近”触发，测得的指尖力另作乘子；因此不能单凭该项得分判断手已经承担了对方的重量。[距离门控和加分实现][code-contact]式 12 对每个手指的力奖励做饱和处理，继续加力不会无限增加得分。0.4 m 只是切换奖励的范围，真实接触仍由仿真计算。[原文式 10–12][contact] · [阈值表 6][t6]

5. **扶得好不好，还要看对方做得怎么样。** 受助者依据自身回报学习，施助者的最终回报则各取一半自身回报与受助者回报。任务里有跟踪、关节功率惩罚和受助者头部高度等项；床上任务还奖励降低受助者自身关节力矩，该项在 Inter-X 的权重为零。因此“受助者省力”是特定任务的训练目标，真实人体用力程度仍需单独测量。[附录 E，式 14–19][reward] · [参数表 6][t6]

### 一个完整例子

假设动捕中施助者右手托住受助者肩侧，但仿真里受助者上身比示范低了 10 cm。以下距离是说明公式的教学示意。

1. **确定目标。** 若该帧动捕中右腕最近的是受助者肩部关节，且重定向已启用，就取实际肩部位置，加上示范里“肩到右手”的偏移。若肩的位置只发生竖直平移，右手目标也随之下移 10 cm。[原文式 8–9][retarget]
2. **两个人一起执行。** 施助者调整关节去追手部目标，受助者根据自己的参考尝试抬起上身。此时可能已经靠近，但手还没有承受明显的力。下一步双方既能读到彼此的位置，也能读到更新后的接触信息。[观测式 5–6][policy] · [接触奖励][contact]
3. **用反事实读结果。** 暂时冻结受助者的策略，或去掉施助者的手部校正，再看同一动作能否完成，是论文实际采用的对照。床边视频揭示手是否落在身体上，定量表则回答能否跟完整段、平均偏差多少。两种证据各回答一个问题。[作者图 4–5][specialist] · [床上实验表 3][t3]

### 训练与推理

**训练。** 单人阶段沿用在 AMASS 上训练的 PHC，并针对受助者靠近地面的动作做小规模微调。双人阶段用 PPO 联合训练两套角色策略，以最近仿真得到的状态初始化部分训练回合，减少从相互穿插的动捕姿态出发。专家按受试者分组训练。Inter-X 通用策略可再用 DAgger 蒸馏四位专家，在通用策略自己访问到的状态上学习专家的动作。作者在这组通用策略训练中关闭了动态重定向。附录 D 的优化设置段与通用策略训练段分别写了 4,000 和 1,000 个蒸馏 epoch，确切轮数有待澄清。[训练细节][training] · [Inter-X 通用策略][generalist]

**推理。** 给定双人参考后，两套策略逐步算关节动作，新的姿态和接触由物理环境返回。公开实现读取下一帧自身的参考目标和搭档当前的模拟状态。[目标观测构造][code-obs]论文还演示了另一种参考来源：单独训练的文本条件扩散模型先从 *Help-up* 类文本生成双人轨迹，AssistMimic 再跟踪。文本进入上游生成器；物理控制器始终拿到双人参考。该实验提供了定性示例。[图 6][generated] · [扩散规划器附录][planner]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**数据与成功判据。** Inter-X 选取 30 段双人扶起参考，包含从前方或后方靠近、单臂和双手支撑等动作。HHI-Assist 选取 10 段护理参考。专家策略按被试分组，每组约 8–10 段。SR 表示成功回合占比，评测要求施助者、受助者都跟完参考，双方的身体跟踪偏差均未超过 0.5 m。MPJPE 则是两人各关节相对参考的平均位置误差。公开评估示例把同一条参考重复运行 100 次，因此回合数与独立动作数要区分。[作者评估说明][readme]

训练期间使用更严格的 0.25 m 偏差阈值提前终止。床上护理定量评测会裁去每段 30 fps 动作的最后 15 帧，因为部分片段在该阶段施助者已经离开。[评测协议](https://arxiv.org/html/2603.11346v2#S4) · [训练阈值](https://arxiv.org/html/2603.11346v2#S3.SS4.SSS0.Px1) · [床上任务截取规则](https://arxiv.org/html/2603.11346v2#A4.SS0.SSS0.Px4)

**扶人起身 · Inter-X 专家策略，原表 2。** 后两列只在测试时改变受助者的身体参数。PD 增益减半，是在训练采用的受限增益上再乘 0.5。[原表 2](https://arxiv.org/html/2603.11346v2#S4.T2)

| 方法 | 已见动力学 SR ↑ (%) | 已见动力学 MPJPE ↓ (mm) | 受助者质量 ×1.2，SR ↑ (%) | 受助者 PD 增益 ×0.5，SR ↑ (%) |
| --- | ---: | ---: | ---: | ---: |
| 顺序训练，先训练并冻结受助者 | 62.4 | 92.3 | 49.9 | 50.5 |
| AssistMimic 完整模型 | 74.9 | 113 | 57.9 | 72.8 |
| 去掉动态参考重定向 | **83.4** | 107 | **73.1** | **83.3** |
| 去掉接触奖励 | 81.6 | **80.4** | 66.3 | 77.1 |
| 去掉单人策略权重初始化 | 0.0 | 248 | 0.0 | 0.0 |

**床上护理 · HHI-Assist 专家策略，原表 3。** 通用动作跟踪器单独就能完成的受助者片段已在前处理时排除。† 表示作者观察到策略通过不自然动作获取奖励；破折号表示原表未报告。[原表 3](https://arxiv.org/html/2603.11346v2#S4.T3) · [样本筛选](https://arxiv.org/html/2603.11346v2#A4.SS0.SSS0.Px2)

| 方法 | 已见动力学 SR ↑ (%) | 已见动力学 MPJPE ↓ (mm) | 受助者质量 ×1.5，SR ↑ (%) | 髋关节力矩上限 ×0.5，SR ↑ (%) |
| --- | ---: | ---: | ---: | ---: |
| AssistMimic 完整模型 | 85.8 | 127.0 | **67.8** | **73.2** |
| 去掉动态参考重定向 | 85.4 | 125 | 49.1 | 62.9 |
| 去掉接触奖励 | **97.7** | **89.5** | 56.4 | 27.7 |
| 去掉单人策略权重初始化 | 19.1† | 364† | — | — |

**一个策略覆盖 30 段扶起动作 · Inter-X 通用策略，原表 4。** 两种训练方式都关闭了在此数据集上没有显示优势的动态重定向。DAgger 在通用策略自己访问到的状态上，向四个专家索取动作作为监督。表 4 考察一个控制器能否覆盖这组参考；另有未见类别的定性示例。[原表 4](https://arxiv.org/html/2603.11346v2#S4.T4) · [通用策略训练设置](https://arxiv.org/html/2603.11346v2#A4.SS0.SSS0.Px3) · [未见类别图 7](https://arxiv.org/html/2603.11346v2#S4.SS5)

| 训练方式 | SR ↑ (%) | MPJPE ↓ (mm) |
| --- | ---: | ---: |
| 直接训练通用策略 | 77.3 | **132** |
| 加入 DAgger 专家蒸馏 | **94.7** | 168 |

### 消融实验

- **是否一起学习。** Inter-X 上，先训练受助者、冻结后再训练施助者，SR 为 62.4%；联合训练升至 74.9%，但 MPJPE 从 92.3 增至 113 mm。论文另展示两种失败对照：运动学回放让受助者在没有支撑时也会按预定轨迹起身；Phys-Reaction 式单人跟踪在第一阶段就无法为这些动作产生稳定受助者轨迹。两者没有可与表 2 直接横比的 SR。[专项评测及图 4](https://arxiv.org/html/2603.11346v2#S4.SS1)
- **单人先验与动态重定向。** 去掉权重初始化，Inter-X 三种条件下的 SR 均为零。去掉手部目标重定向，Inter-X 专家的三项 SR 反而全部提高；作者推测，大幅移动的受助者会让相对手部目标不稳定。床上护理的受助者加重 50% 后，保留重定向可把 SR 从 49.1% 提至 67.8%。[原表 2](https://arxiv.org/html/2603.11346v2#S4.T2) · [原表 3](https://arxiv.org/html/2603.11346v2#S4.T3)
- **近身时是否奖励手部接触。** 床上护理的已见动力学条件下，去掉接触奖励反而得到 97.7% 的 SR，高于完整模型的 85.8%。当受助者髋部力矩上限减半，完整模型达到 73.2%，去掉奖励后只有 27.7%，相差 45.5 个百分点。Inter-X 上，去掉该奖励后三项 SR 都提高，说明这个收益依赖任务和受助者动力学。[原表 2](https://arxiv.org/html/2603.11346v2#S4.T2) · [原表 3](https://arxiv.org/html/2603.11346v2#S4.T3)

**受助者重心的稳定性 · HHI-Assist，会议独立补充材料表 1、arXiv 合并全文表 5。** 只统计所有参评方法都成功的片段，计算受助者三维质心相对于本回合平均位置的时间波动。数值越小，表示这些成功回合内的质心移动越少。髋关节力矩减半时，去掉接触奖励的 0.0849 略低于完整模型的 0.0865，但这两种策略在全部回合上的成功率相差很大。两个表的统计对象不同。[原表 5](https://arxiv.org/html/2603.11346v2#A2.T5) · [附录 C 定义和筛选条件](https://arxiv.org/html/2603.11346v2#A3)

| 模型 | 已见动力学 ↓ | 质量 ×1.5 ↓ | 髋部力矩上限 ×0.5 ↓ |
| --- | ---: | ---: | ---: |
| AssistMimic 完整模型 | **0.0921** | **0.0738** | 0.0865 |
| 去掉动态参考重定向 | 0.1038 | 0.0902 | 0.0924 |
| 去掉接触奖励 | 0.0938 | 0.0838 | **0.0849** |

### 关键发现

1. **跟完整段的比例提高了，平均关节误差也增大了。** 在同一组 30 段 Inter-X 扶起参考上，DAgger 让成功率从 77.3% 提高到 94.7%，同时平均关节误差从 132 增到 168 mm。评价一个扶起动作时，既要看过程中是否跟丢，也要看完成时偏离演示多少。[通用策略结果](https://arxiv.org/html/2603.11346v2#S4.T4)
2. **实验对“协助”的支持来自多个对照。** 先剔除可独立跟踪的受助动作，再看改变受助者质量或出力上限后双方能否跟完，以及受助者能否稳定保持姿势。文中提供的是模拟角色的跟踪、稳定性和接触行为证据；测量真人承受的压力、舒适度或护理安全性，需要另外的实验。[训练片段筛选](https://arxiv.org/html/2603.11346v2#A4.SS0.SSS0.Px2) · [受助者动力学实验](https://arxiv.org/html/2603.11346v2#S4.SS3) · [附录 C](https://arxiv.org/html/2603.11346v2#A3)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **把受助者也作为决策者，让“扶”在仿真里有了可检验的后果。** 固定回放的受助者无论有没有被扶都会沿同一路径起身。一旦给受助者有限的力矩和独立策略，施助者接得稳不稳，会直接改变两人后面的状态。冻结受助者与联合训练的对照，检验了受助者学习配合的价值。[回放失败与冻结策略对照][specialist] · [表 2][t2]
- **手的锚点适不适合跟随，取决于受助者怎样运动。** 卧床时，对方躯干偏离一点就可能让手落空；扶人从地上起来时，两人的相对构型会大幅改变。作者以这种差别解释两组消融结果的分歧。它也说明为什么不能从床上护理的结果直接推出所有双人跟踪任务都该加重定向。[图 5 与消融分析][specialist] · [通用策略的配置][training]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **跟踪成功与照护质量有距离。** 成功率测双人是否跟住给定参考，MPJPE 测关节位置，质心波动测床上稳定性。三者都没有直接测皮肤受压、疼痛、舒适度或护理安全。力奖励达到饱和也不能给真实接触力设上界。结论适用于论文的模拟人体和受限动力学。[主文评测][eval] · [附录 C][stability] · [接触奖励][contact]
- **细致抓握仍会失败。** 图 7b 展示了需要抓牢并抬起受助者手臂的动作。手腕位置接近，并不能保证多个指关节的朝向和受力足以抓住手臂。作者将失败归因于手部灵巧度、示范噪声和负载。[失败案例图 7][failure]
- **需要搭档状态和参考轨迹。** 实验直接读取仿真中的身体状态与接触，现实中的遮挡、测力和状态估计都还要处理。未见动作类别“托臂”给了可视化示例。论文将视觉观测与真机迁移列为后续工作。[未见动作与失败分析][unseen] · [论文局限][failure]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **PHC（ICCV 2023）** 提供控制器架构和单人跟踪权重。AssistMimic 明确复用了运动先验，在此基础上扩充搭档观测，再让两名角色分别学会施助与受助。去掉权重初始化的结果直接检验了复用的价值。[PHC 项目][phc] · [AssistMimic 表 2–3][specialist]
- **MultiPhys（CVPR 2024）** 从单目视频估计两个人的动作，通过共享仿真修正穿透。两篇都会让身体相互影响，但问题不同：MultiPhys 关心修正后的动作是否更接近视频真值；AssistMimic 已有配对参考，关心受助者变弱之后两人还能否协调完成动作。[本站 MultiPhys 解读](/blog/cvpr2024-multiphys/) · [AssistMimic 任务定义][task]
- **Interaction Tracking（Eurographics 2026）** 研究两个角色在持续接触后如何跟住原始双人参考，用渐进专家学习难例。AssistMimic 还规定谁提供支撑、谁的关节受限，并允许施助者的手部目标跟随受助者变动。若关注“碰撞后还能不能跟住”，可以对读前者；若关注“对方乏力后该如何改动作”，后者的未见动力学测试更直接。[本站 Interaction Tracking 解读](/blog/eurographics2026-interaction-tracking/) · [AssistMimic 动力学实验][robust]
- **启发。** 要判断模型学到的是合作还是同时模仿，可以改变一方的能力，再观察另一方怎样应对。这里最有信息量的比较，是同一组床边参考下调低髋部力矩，再分别检查有无接触奖励时的成功率和质心波动。[表 3][t3] · [附录表 5][t5]

<span id="reading-8" class="reading-anchor"></span>

## 来源

- **论文与附录**　[CVPR 2026 出版页][cvf] · [终稿 PDF][pdf] · [可翻译的 HTML 全文][html] · [奖励分解与参数表][reward]。
- **原图与实验**　[整体架构图 3][arch] · [床边动作图 5][bed] · [专家结果表 2][t2] · [床上照护表 3][t3] · [通用策略表 4][t4] · [作者视频][project]。
- **公开实现**　[作者仓库][repo] · [训练、评测及权重下载说明][readme]。中文架构图依论文和公开实现重绘，数值引用作者实验；本次未运行模型或独立复算成功率。

</div>

[cvf]: https://openaccess.thecvf.com/content/CVPR2026/html/Shibata_Learning_to_Assist_Physics-Grounded_Human-Human_Control_via_Multi-Agent_Reinforcement_Learning_CVPR_2026_paper.html
[pdf]: https://openaccess.thecvf.com/content/CVPR2026/papers/Shibata_Learning_to_Assist_Physics-Grounded_Human-Human_Control_via_Multi-Agent_Reinforcement_Learning_CVPR_2026_paper.pdf
[abs]: https://arxiv.org/abs/2603.11346
[html]: https://arxiv.org/html/2603.11346v2
[project]: https://yutoshibata07.github.io/AssistMimic/
[repo]: https://github.com/YutoShibata07/AssistMimic
[readme]: https://github.com/YutoShibata07/AssistMimic/blob/e58f6b6efc8e61dc1e195a582a2e013035e69086/README.md#L20-L79
[phc]: https://zhengyiluo.github.io/PHC/
[related]: https://arxiv.org/html/2603.11346v2#S2
[arch]: https://arxiv.org/html/2603.11346v2#S2.F3
[task]: https://arxiv.org/html/2603.11346v2#S3.SS1
[policy]: https://arxiv.org/html/2603.11346v2#S3.SS2
[retarget]: https://arxiv.org/html/2603.11346v2#S3.SS3
[contact]: https://arxiv.org/html/2603.11346v2#S3.SS4
[t1]: https://arxiv.org/html/2603.11346v2#S3.T1
[t2]: https://arxiv.org/html/2603.11346v2#S4.T2
[t3]: https://arxiv.org/html/2603.11346v2#S4.T3
[t4]: https://arxiv.org/html/2603.11346v2#S4.T4
[t5]: https://arxiv.org/html/2603.11346v2#A2.T5
[t6]: https://arxiv.org/html/2603.11346v2#A5.T6
[replay]: https://arxiv.org/html/2603.11346v2#S4.F4
[bed]: https://arxiv.org/html/2603.11346v2#S4.F5
[eval]: https://arxiv.org/html/2603.11346v2#S4
[specialist]: https://arxiv.org/html/2603.11346v2#S4.SS1
[generalist]: https://arxiv.org/html/2603.11346v2#S4.SS2
[robust]: https://arxiv.org/html/2603.11346v2#S4.SS3
[generated]: https://arxiv.org/html/2603.11346v2#S4.SS4
[unseen]: https://arxiv.org/html/2603.11346v2#S4.SS5
[failure]: https://arxiv.org/html/2603.11346v2#S4.SS6
[appendix]: https://arxiv.org/html/2603.11346v2#A1
[stability]: https://arxiv.org/html/2603.11346v2#A3
[training]: https://arxiv.org/html/2603.11346v2#A4
[reward]: https://arxiv.org/html/2603.11346v2#A5
[coupling]: https://arxiv.org/html/2603.11346v2#A5.SS3
[planner]: https://arxiv.org/html/2603.11346v2#A6

[code-contact]: https://github.com/YutoShibata07/AssistMimic/blob/e58f6b6efc8e61dc1e195a582a2e013035e69086/assistmimic/env/tasks/humanoid_im_interx_helpup.py#L2049-L2081
[code-retarget]: https://github.com/YutoShibata07/AssistMimic/blob/e58f6b6efc8e61dc1e195a582a2e013035e69086/assistmimic/env/tasks/humanoid_im_interx_helpup.py#L1499-L1543
[code-obs]: https://github.com/YutoShibata07/AssistMimic/blob/e58f6b6efc8e61dc1e195a582a2e013035e69086/assistmimic/env/tasks/humanoid_im_interx_helpup.py#L1574-L1596
