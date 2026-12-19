---
title: "[arXiv2026] Video Models are Excellent Motion Models：去掉画面，只看骨架，视频模型还赢吗？"
description: "同一句走路、端咖啡、打电话，视频模型和三维动作模型各能做到几件？拆解 MiniMax-H3、GVHMR、Kimodo、MotionGPT3 与 CondMDI 的三组对照，核对 43 人盲评、五帧引导、滑脚和关键帧误差，区分动作完整性与精确控制。"
pubDate: "2026-12-19T16:14:00+08:00"
badge: "Paper"
tags: ["Video Models are Excellent Motion Models", "V2M", "MiniMax-H3", "GVHMR", "Kimodo", "MotionGPT3", "CondMDI", "视频动作先验", "关键帧控制", "动作评测", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">
<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

[HTML 阅读版][html] · [原文 PDF][pdf] · [作者演示][gallery] · [项目总览][intro] · [人评问卷设计][survey]

<details class="paper-meta"><summary>论文信息与阅读范围 · arXiv 2026</summary>

*Video Models are Excellent Motion Models*。**Kian Izadpanah、Ali Mahdavi Amiri、Daniel Cohen-Or、Yiorgos Chrysanthou、Andreas Aristidou**，来自塞浦路斯大学、CYENS 卓越中心、西蒙菲莎大学、特拉维夫大学。[arXiv 2611.32432v1][abs] 于 2026 年 11 月 24 日提交。[作者主页][author]列为预印本。研究方向为视频生成、三维人体动作生成、动作恢复与可控动画。

按 15 页论文和附录 S1 解读。HTML 可读正文、主表和附录，[PDF 首页][pdf]另有高尔夫挥杆的图 1。下文区分作者报告的结果、公开问卷实现和本站的教学演算。未自行运行生成模型或重算原始人评记录。

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**把视频里的人提取成三维骨架，换掉衣服、背景和道具，观众依然更常看出他在同时做哪几件事。** 但要让他在指定帧准确摆到某个姿势，视频路线还会偏离原有骨架。论文用三组对照把这两种能力分开测了。[人评结果][people] · [关键帧误差][physical]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

- **领域现状**　输入一句话，Kimodo、MotionGPT3 可以直接生成可播放的三维人体动作。视频模型也能让人动起来，输出保留了人物、物体和环境的视觉信息。
- **现有痛点**　要求“一边向前走，一边端咖啡、打电话”。角色可能走得很稳，却让端杯子的手像正常走路一样大幅摆动。只看步态平滑度，很难发现它漏掉了一项要求。[作者并排演示][coffee]
- **核心矛盾**　视频里只要出现咖啡杯和电话，观众就容易读懂场景。要判断模型到底学会了多少身体协调，需要把这些视觉线索拿走。可一旦把视频还原成骨架，又会引入姿态估计和深度误差。
- **本文目标**　先问视频路线能否把更多动作做全、做自然，再问把已有动作压缩成几帧交给另一类模型，谁更能补好中间过程。
- **切入角度**　分别保留两条路线的完整动作作为参照。先让它们独立生成，再交换稀疏关键帧。所有结果都落到同一套人体骨架，分别检查动作语义、自然度与几何偏差。
- **核心 idea**　同一段骨架既可以作为最终结果，也可以抽几帧变成另一个生成器的输入。比较交接前后的动作，就能看到第二个生成器补回了什么、又丢掉了什么。[研究假设与比较框架][method]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

这里的 **V2M** 指“生成视频 → 从视频恢复三维动作”整条路线。作者把多种已有模型接起来做对照。读图时先看最上面的 A，再分两次往下读。B 用视频路线的结果当参照，C 则从 Kimodo 的结果出发。[原文图 2][fig2] · [§3.3][abc]

<figure class="reading-figure"><a href="/paper-notes/video-models-motion/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/video-models-motion/architecture.svg" width="1080" height="1800" alt="实验 A 从同一文本分别生成视频并恢复骨架，或直接生成三维动作。B 抽五帧三维姿态交给动作模型补间，C 把五帧投影到二维交给视频模型，再统一评测。" /></a><figcaption>本站根据<a href="https://arxiv.org/html/2611.32432v1#S2.F2">论文图 2</a>、§3–4 和附录 S1 重绘。点击可放大。</figcaption></figure>

蓝色是视频路线，橙色是专用动作模型，粉色标出抽取的关键帧，绿色标出比较和测量。沿实线走能看到新动作怎么生成。沿外侧虚线走能找到拿来对照的原动作。**B 和 C 分别独立做一次交接**，两次实验的提示词集合也有差异。

### 关键设计

**1. 把两种输出换到同一副身体上**

给定文字 c，视频路线先由 MiniMax-H3 生成 RGB 视频，再由 [GVHMR][gv] 从单目画面估计姿态和全局运动。专用动作路线用 [Kimodo][kimodo] 或 [MotionGPT3][mgpt] 直接生成动作。下面用 V 和 M 表示转换后的两段三维动作，省略采样和格式转换细节。[式 1][setup]

<div class="equation">V = GVHMR(视频生成器(c))　　M = 动作生成器(c)</div>

统一表示为 **T 帧 × 22 个 SMPL 身体关节 × 3 个空间坐标**。各段转到重力对齐、Y 轴朝上的坐标系，用相同骨架比例，归一化初始根位置，以每秒 30 帧保留各自时长。两条路线同用一个提示词，仍可能花不同时间完成动作。实验 A 没有一条逐帧标准答案。

做感知比较时再把骨架渲染成相同外观的人体。附录给出的自动评审设置使用中性灰色 SMPL 人体、同一灯光和固定相机，同题各方法共同确定取景范围。电话、球拍、梯子都不画。评委只能看手臂、躯干和步态有没有表达出与物体互动的样子。[附录 S1.1][judge]

**2. A 组先测独立生成，排除拿到参考动作的优势**

两边只拿到同一句文字。对于走路、端杯子、打电话，先找腿有没有持续向前走，再看一只手是否保持在耳边、另一只手能否像托着杯子一样稳定。这几项必须在同一时间成立。[图 3][fig3]还展示了扫地和挥网球拍，可以观察躯干是否随手臂一起转动。

**3. B 组把视频动作压成五帧，问动作模型能否把它补得更好**

从 V 等间距抽取 5 帧全身三维姿态，含首尾。Kimodo 或 [CondMDI][cond] 同时读入原文字和五帧骨架，补回其余动作。最后比较原版 V 和补间版。拿到视频恢复的动作后，值不值得只保留几帧再重新生成？这就是 B 组检验的选择。[图 4][fig4]

看[先转身再挥手][wave]时，盯住第一下挥手发生的时刻。动作模型即使经过了五个指定姿势，也可能在两帧之间过早抬手，改变动作顺序。再看[弓步配合对侧出拳][lunge]，这里要检查脚步和拳头能否同时到位。

**4. C 组把五帧投影到二维，给视频模型留出发挥空间**

从 Kimodo 动作 M 抽取同样数量的三维姿态，投影成二维骨架图。原文字和骨架图通过 [ControlNet Union 2.0][union] 引导 MiniMax-H3 合成视频，再用 GVHMR 恢复三维动作。最终对照的是原始 M 和这段新动作。[图 5][fig5] · [§3.4][loose]

<div class="equation">M → 选 5 帧 → 二维骨架 + 原文字 → 视频 → 恢复三维动作 → 与 M 比较</div>

这种控制为什么宽松？画面中手腕和肩膀落到同一点，手腕可能在肩膀前方，也可能在后方。投影保留了画面位置，丢掉了深度。作者也指出，这个控制模块原先按密集骨架引导设计，没画姿势的中间帧仍可能受到输入格式影响。文中提到按需用 DWPose 提供骨架引导，未给出逐帧填充的完整实现。

**5. 分开检查“做了什么”“看起来如何”“经过哪里”**

- **语义**　比较哪个更贴合文字，再独立给每个子动作打分。复合动作额外检查顺序或同时性。
- **自然度**　观察动作是否像真人、是否出现明显瑕疵，再用加速度变化、旋转和脚部滑动辅助检查。
- **几何控制**　只在有参考关键帧的 B、C 中，检查对应关节位置和旋转。人评时看不到原参考动作，观众选择更自然的版本，也可能恰好选了离原姿势更远的版本。[§3.5][criteria] · [附录 S1.3][key] · [附录 S1.4][human]

### 一个完整例子

回到[走路时端咖啡、打电话][coffee]。作者用它展示 A 组的复合动作。为了说明数据形状，下面假设恢复后正好有 **121 帧**，再把同一句话延伸到 B 和 C。帧数和后两次交接均为教学示例。

1. **先还原动作。** 视频分支恢复成 121 × 22 × 3 的位置序列。比较完整的两段动画时，先看双手是否承担不同任务，再看人物往前走时有没有丢掉其中一个动作。
2. **保留五个时刻。** 从 0 开始编号，取第 0、30、60、90、120 帧。只看位置，B 组的参考信息可写成 5 × 22 × 3。其余 116 帧的姿态要重新决定。
3. **换一种交接方式。** C 从 Kimodo 的动作出发。仍假设长度为 121 帧，五个姿态先投影到平面，再画成骨架条件图。视频模型看得到手在脸旁，手离脸多远则有多种三维解。
4. **把结果拆开看。** 如果重生成后手更像在端杯子，手腕却离原来位置更远，语义分可能上升，关节位置误差也会变大。即使两项都好，22 个身体关节也不足以核实每根手指是否握紧杯柄。

### 训练/推理

论文的主要贡献是比较协议。按[方法部分][setup]，视频端用 MiniMax-H3，骨架引导调用现有控制模块，三维恢复用 GVHMR。动作端按任务选用现有的 Kimodo、MotionGPT3 或 CondMDI。作者没有在这里训练一套新的联合生成器，也没有从视频网络的中间层直接读出一套三维动作编码。

若按这条路线搭系统，代价要计入视频采样和三维恢复两段。论文没有报告可比较的单条耗时、显存或 GPU 小时。公开的[盲评代码][survey]和[演示素材索引][gallerycode]可以核对题目与案例，尚未找到覆盖三组生成、恢复与统计的完整复现包。

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**先看人怎么选**　[原表 3][tab3]，43 人盲评，每人 26 对动画，A、B、C 各 9、8、9 对。人评只比较 V2M 和 Kimodo。前三列依次为 V2M 胜 / 平 / 负，单位均为 %。最后一列为两种方法分别得到的分数。

| 实验 | 更自然 | 更符合文字 | 可见瑕疵更少 | 动作分项得分 V2M / Kimodo |
| --- | ---: | ---: | ---: | ---: |
| A 纯文本 | 72 / 15 / 13 | 88 / 7 / 5 | 63 / 25 / 12 | 86 / 38 |
| B 三维补间 | 75 / 14 / 11 | 74 / 10 / 16 | 72 / 17 / 11 | 84 / 63 |
| C 二维引导 | 61 / 20 / 19 | 66 / 16 / 18 | 54 / 31 / 15 | 86 / 63 |

[§4.3][people]还报告了复合动作的**顺序或同时性得分**。按 V2M / Kimodo 对照，A 为 86 / 45，B 为 86 / 69，C 为 84 / 66，单位为 %。它们单独计分。

**88% 和 86% 的分母不同。** 前者来自二选一式的偏好判断，回答“差不多”和“无法判断”都算平局。后者来自给每段动画单独打分，完成给 1 分，部分完成给 0.5 分，没完成给 0 分，无法判断的项剔除。86% 表示有效动作分项的平均分为 0.86。无法从这里推出有多少条视频把全部动作一次做对。[附录 S1.4][human]

可以先看作者的[爬梯子演示][ladder]，再试一下下面的计分。把三个动作都改成“完成”，同时把顺序改成“不符合”，观察哪一项分数会变化。题目取自[第一作者的公开清单][check]，初始分值是教学假设。

<iframe src="/paper-notes/video-models-motion/checklist.html" title="复合动作盲评练习，分别计算动作分项和时间关系得分" loading="lazy" style="width:100%;height:422px;display:block;border:0;margin:1rem 0 0"></iframe>

[单独打开评分练习](/paper-notes/video-models-motion/checklist.html)

**再看视觉语言模型怎么判**　[原表 1][tab1]，Qwen3-VL-32B-Instruct 评审，单位为 %。每格均按视频路线胜 / 平 / 负排列，B 中的视频路线指交给动作模型补间前的完整 V2M 原作。

| 实验 | 对照 | 动作 | 文字匹配 | 自然度 |
| --- | --- | --- | ---: | ---: |
| A | Kimodo | 普通 | 57.6 / 36.4 / 6.10 | 57.6 / 24.2 / 18.2 |
| A | Kimodo | 复杂 | 59.4 / 21.9 / 18.8 | 56.2 / 25.0 / 18.8 |
| A | MotionGPT3 | 普通 | 39.4 / 33.3 / 27.3 | 36.4 / 33.3 / 30.3 |
| A | MotionGPT3 | 复杂 | 53.1 / 25.0 / 21.9 | 53.1 / 21.9 / 25.0 |
| B | Kimodo | 普通 | 12.5 / 81.2 / 6.20 | 12.5 / 81.2 / 6.20 |
| B | Kimodo | 复杂 | 12.5 / 84.4 / 3.10 | 9.4 / 87.5 / 3.10 |
| B | CondMDI | 普通 | 18.8 / 68.8 / 12.5 | 15.6 / 62.5 / 21.9 |
| B | CondMDI | 复杂 | 12.5 / 78.1 / 9.40 | 12.5 / 78.1 / 9.40 |
| C | Kimodo | 普通 | 46.4 / 39.3 / 14.3 | 53.6 / 28.6 / 17.9 |
| C | Kimodo | 复杂 | 62.1 / 20.7 / 17.2 | 58.6 / 24.1 / 17.2 |

A、B、C 分别使用 65、64、57 条提示，其中多动作提示为 28、28、25 条。复杂组还包含被明确归为复杂的单动作。模型看同机位渲染的 576 × 576 抽帧，先独立描述，再进行判断。交换两段动画的展示次序重评，只有两次都选中同一方才记胜负，判断冲突也计平。[§4.1][vlm] · [评委提示词与规则][judge]

**三维运动质量**　[原表 2][tab2]。接触覆盖率仅描述脚被判定着地的比例。手、脚、骨盆列是位置加加速度，即加速度随时间的变化率，单位 m/s³。角加速度均方根单位为 °/s²，滑脚速度单位为 cm/s。

| 实验 | 方法 | 接触覆盖 % | 手 ↓ | 脚 ↓ | 骨盆 ↓ | 角加速度 RMS ↓ | 滑脚 ↓ |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | V2M | 44.15 | 185.20 | 90.55 | 57.23 | 466.80 | 12.30 |
| A | Kimodo | 72.77 | 95.93 | 80.90 | 40.87 | 1332.00 | 6.19 |
| A | MotionGPT3 | 64.07 | 108.90 | 96.50 | 36.78 | 2608.00 | 12.56 |
| B | V2M | 34.36 | 231.70 | 82.60 | 70.24 | 770.70 | 7.47 |
| B | Kimodo | 64.66 | 151.30 | 126.20 | 78.60 | 1724.00 | 7.82 |
| B | CondMDI | 55.78 | 249.50 | 205.30 | 185.80 | 1716.00 | 17.07 |
| C | V2M | 41.06 | 119.40 | 80.54 | 70.60 | 351.40 | 7.91 |
| C | Kimodo | 85.68 | 81.32 | 97.79 | 35.23 | 982.50 | 11.92 |

[附录式 S7–S10][contact]要求脚高不超过 5 厘米，且竖直速度绝对值不超过 20 厘米/秒，才计一次接触。T 帧有 2T 次左右脚观测。滑脚只对满足接触条件的观测计算水平速度，无有效接触的序列不参与滑脚均值。角加速度一列取双腕、双踝与骨盆五个关节。[附录 S1.2][motion]

**关键帧跟得多准**　下面把[§4.2 的正文数值][physical]整理成表。位置误差计算 22 个关节与参照姿态的平均距离。角度列用旋转之间的测地距离。破折号表示正文未列对应数值。

| 实验与被测输出 | 三维参照 | MPJPE ↓（cm） | PA-MPJPE ↓（cm） | 22 关节角差 ↓ | 根朝向差 ↓ |
| --- | --- | ---: | ---: | ---: | ---: |
| B · Kimodo | V2M | 3.04 | — | 15.39° | 2.25° |
| B · CondMDI | V2M | 12.17 | — | 10.75° | 4.03° |
| C · V2M | Kimodo | 15.03 | 7.10 | 20.57° | 12.60° |

PA-MPJPE 允许对每个关键帧分别旋转、平移并统一缩放，再计算平均位置差。C 的 7.10 厘米是对齐后残差。若要把手落到世界坐标里的一件道具上，这个数值无法直接代表手到道具的误差。评测还排除了没有时间对应帧的关键帧，先按序列计算，再让各序列等权。[附录 S1.3][key]

### 补充对照与消融边界

论文没有常见的逐模块消融表。最接近消融的问题是，**原动作保留五帧，再交给另一类模型重做，结果会怎样？**

- **把补间器换成另一款。** B 中 Kimodo 的关节位置误差更小，CondMDI 的关节旋转误差更小。要把参考手腕放回原位置、要还原关节朝向，这两种目标会给出不同排序。
- **把动作模型的结果交给视频模型。** C 中复杂动作的文字匹配胜率为 62.1%，但这里同时改变了输入表示、生成器和三维恢复步骤。要单独估计二维投影的影响，还需要一组保持其余环节不变的对照。
- **五帧够不够？** 作者画廊有同一个勾拳的[五帧版][hook5]和[八帧版][hook8]。主实验固定五帧，论文没有报告关键帧数量变化后的整组统计。展示案例适合观察差异，无法据此挑出最优帧数。

### 关键发现

1. **视频路线最有说服力的优势是能把多个要求放在一起。** A 中人评动作分项高出 Kimodo 48 个百分点，顺序或同时性高出 41 个百分点。对 MotionGPT3 的证据仅来自自动评审，普通动作自然度胜率为 36.4%，复杂动作升到 53.1%。[表 1][tab1] · [表 3 与正文][people]
2. **五个姿势能对上，动作语义依然可能漏掉。** B 中 Kimodo 在匹配关键帧上的平均位置误差只有 3.04 厘米。可在人评里，原始 V2M 的动作分项为 84%，补间版为 63%。这两项分别检查几个时刻的姿势与整段表现。[§4.2–4.3][physical]
3. **人和自动评委分歧最大的是 B。** 对 Kimodo，自动评审给出的文字匹配与自然度平局率为 82.8% 和 84.4%。人评则有 74% 和 75% 更喜欢原始 V2M。抽帧、样本选择、平局规则都有差异，现有数据无法把差距归到单一原因。[自动评审][vlm] · [人评][people]
4. **看起来更自然，脚仍可能滑得更多。** A 中 V2M 的人评自然度胜率为 72%，滑脚速度却达到 12.30 cm/s，Kimodo 为 6.19 cm/s。C 的滑脚排序反过来，同时两者的接触覆盖率差到 41.06% 和 85.68%。只看滑脚一项，无法区分脚抬得更多、接触识别偏差和真正的落脚改善。[表 2][tab2]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **把场景提供的线索和身体提供的线索分开。** 视频模型在生成阶段可以利用杯子、电话、梯子等场景信息。评委看骨架时，物体已经消失。观众若还能辨认动作，说明部分场景信息留在了人的姿态与协调方式里。若要证明手和杯柄真的接触，还要恢复杯子的位置与形状。
- **让每条生成路线都当一次参照。** B 把 V2M 的动作变成约束，C 把 Kimodo 的动作变成约束。这给动画师提供了两个具体选择。原本已有一段表现生动的视频时，可以先检查直接恢复的动作，已有关键姿势草稿时，则值得试试用视频补细节。
- **区分动作遗漏和时间关系错误。** 一个人先走路，停下来后才开始打电话，两个动作本身都能给满分，“同时进行”仍可记零。多条件人体生成也可以沿用这个拆法，检查模型在何处丢掉了指令。

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **视频正确，骨架可能仍然失败。** [项目页 D 组][gallery]专门列出[侧手翻][flip]与[头倒立][head]。作者把这两例归因于倒置姿势的三维恢复失败。要判断问题来自视频生成还是恢复器，可以固定同一条视频，更换恢复器后再比较。[论文讨论][conclusion]
- **样本与模型范围有限。** 人评对手只有 Kimodo。MotionGPT3 出现在 A 的自动比较，CondMDI 出现在 B 的自动比较。C 没有让每一种动作模型都提供草稿。研究没有做等数据量、等算力的受控训练比较，不能据此推断优势全部来自训练视频更多。
- **精确控制和代价仍需实测。** 五个时刻的平均误差看不到两帧之间手臂绕了多远，也看不到特定关节的最坏偏差。实时编辑还要测生成、恢复和局部修正的总延迟。若应用要求某一帧按到按钮，需要单列接触时刻与指尖到目标的距离。

<details>
<summary>复现核对 · 公开问卷里为什么有两种视频模型标签？</summary>

[正文 §3.2][setup] 指定 MiniMax-H3。[第一作者公开的问卷说明][survey]列出 38 对候选片段、26 道不同的动作题目，每人同一题只看一次，14 道题带分项清单。这与“每位参与者评价 26 对”可以同时成立。

本站按 [2026 年 11 月 14 日生成的问卷清单][manifest]逐项核对视频一侧的模型字段。A 组 5 条 H3、6 条 LTX_GVHMR，B 组 8 条 H3、5 条 LTX_GVHMR，C 组 10 条 H3、4 条 LTX_GVHMR。合计 23 条 H3、15 条 LTX_GVHMR。以上是公开仓库这个版本的素材统计。

公开清单早于论文 v1。仅凭它无法确定论文表 3 最后统计了哪批素材，也不能据此断定表 3 混用了两个模型。上面的架构按论文方法绘制，人评数字按原表写作 V2M。若要把优势归给某一个视频模型，还需取得最终片段与评审记录的对应关系。

</details>

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **[GVHMR][gv]（SIGGRAPH Asia 2024）**　负责从单目画面恢复三维人体与全局运动。若关心视频里学到的运动有多少能落到可编辑的三维角色上，这一步直接决定可用性。[站内解读](/blog/siggraphasia2024-gvhmr/)
- **[Kimodo][kimodo] 与 [MotionGPT3][mgpt]**　在 A 中承担从文字直接生成三维动作的角色。Kimodo 还支持运动约束，因此能在 B 中补间、在 C 中提供初稿。[MotionGPT3 解读](/blog/iclr2026-motiongpt3/)
- **[CondMDI][cond]（SIGGRAPH 2024）**　研究在灵活的姿势条件下补出中间动作。此文让它接收五帧全身姿态，考察补间后能否保留原视频表现出来的内容。[站内解读](/blog/siggraph2024-condmdi/)
- **[VideoMDM][mdm]**　把二维视频姿势用作训练三维动作先验的监督。本文的 V2M 则在生成每条动作时先合成视频、再恢复三维。选择哪条路线会直接改变推理时需要运行的模型。[站内解读](/blog/neurips2026-videomdm/)
- **启发**　如果目标是从参考视频得到可编辑动作，可以先做一个小对照。固定文本、五个关键时刻、目标手腕位置，比较直接恢复、五帧三维补间、二维引导视频再恢复三种结果。让盲评者分别判断子动作与先后关系，另算指定关节最大误差、脚接触与处理时间。再给视频路线加一次局部约束修正，检查把手腕拉回指定位置时，另一只手是否还能维持端杯动作。最后这一步是可检验的研究建议。

<span id="reading-8" class="reading-anchor"></span>

## 来源

- [论文记录][abs] · [HTML 正文与附录][html] · [15 页 PDF][pdf] · [作者项目页][proj]
- [原始架构图][fig2] · [图 3 独立生成][fig3] · [图 4 三维补间][fig4] · [图 5 二维引导][fig5] · [原文参考文献][bib]
- [三张原始实验表][results] · [附录 S1 的指标、评委提示词与人评协议][app] · [作者演示与失败案例][gallery]
- [公开问卷说明][survey] · [复合动作清单][check] · [问卷素材版本][manifest] · [演示画廊素材说明][gallerycode]

核对日期为 2026 年 12 月 19 日。中文[架构图](/paper-notes/video-models-motion/architecture.svg)与[评分练习](/paper-notes/video-models-motion/checklist.html)为本站制作。片段链接直达作者项目，论文实验数据沿用原文。

</div>

[html]: https://arxiv.org/html/2611.32432v1
[pdf]: https://arxiv.org/pdf/2611.32432v1
[abs]: https://arxiv.org/abs/2611.32432
[proj]: https://video-beats-motion.github.io/
[author]: https://www.andreasaristidou.com/
[gallery]: https://video-beats-motion.github.io/#results
[survey]: https://github.com/KianIzadpanah/video_motion_survey/blob/62edc0cbd96ca64c4a9b2e5f32dd33f7446fb5ca/README.md
[check]: https://github.com/KianIzadpanah/video_motion_survey/blob/62edc0cbd96ca64c4a9b2e5f32dd33f7446fb5ca/checklists.json
[manifest]: https://github.com/KianIzadpanah/video_motion_survey/blob/62edc0cbd96ca64c4a9b2e5f32dd33f7446fb5ca/manifest.json
[kimodo]: https://research.nvidia.com/labs/sil/projects/kimodo/
[mdm]: https://videomdm.github.io/
[cond]: https://setarehc.github.io/CondMDI/
[mgpt]: https://motiongpt3.github.io/
[gv]: https://arxiv.org/abs/2409.06662
[union]: https://huggingface.co/alibaba-pai/MiniMax-H3-Fun-Controlnet-Union-2.0
[gallerycode]: https://github.com/video-beats-motion/video-beats-motion.github.io/blob/main/tools/build_assets.py
[intro]: https://video-beats-motion.github.io/#overview
[coffee]: https://video-beats-motion.github.io/static/results/A/a631.mp4
[ladder]: https://video-beats-motion.github.io/static/results/A/a1416.mp4
[lunge]: https://video-beats-motion.github.io/static/results/B/a616.mp4
[wave]: https://video-beats-motion.github.io/static/results/B/a698.mp4
[flip]: https://video-beats-motion.github.io/static/results/D/a249.mp4
[head]: https://video-beats-motion.github.io/static/results/D/a252.mp4
[fig2]: https://arxiv.org/html/2611.32432v1#S2.F2
[fig3]: https://arxiv.org/html/2611.32432v1#S4.F3
[fig4]: https://arxiv.org/html/2611.32432v1#S4.F4
[fig5]: https://arxiv.org/html/2611.32432v1#S4.F5
[method]: https://arxiv.org/html/2611.32432v1#S3
[setup]: https://arxiv.org/html/2611.32432v1#S3.SS2
[abc]: https://arxiv.org/html/2611.32432v1#S3.SS3
[loose]: https://arxiv.org/html/2611.32432v1#S3.SS4
[judge]: https://arxiv.org/html/2611.32432v1#S1.SS1
[motion]: https://arxiv.org/html/2611.32432v1#S1.SS2
[key]: https://arxiv.org/html/2611.32432v1#S1.SS3
[human]: https://arxiv.org/html/2611.32432v1#S1.SS4
[tab1]: https://arxiv.org/html/2611.32432v1#S4.T1
[tab2]: https://arxiv.org/html/2611.32432v1#S4.T2
[tab3]: https://arxiv.org/html/2611.32432v1#S4.T3
[results]: https://arxiv.org/html/2611.32432v1#S4
[vlm]: https://arxiv.org/html/2611.32432v1#S4.SS1
[physical]: https://arxiv.org/html/2611.32432v1#S4.SS2
[people]: https://arxiv.org/html/2611.32432v1#S4.SS3
[conclusion]: https://arxiv.org/html/2611.32432v1#S5
[bib]: https://arxiv.org/html/2611.32432v1#bib
[app]: https://arxiv.org/html/2611.32432v1#S1a
[contact]: https://arxiv.org/html/2611.32432v1#S1.SS2.SSS0.Px4
[criteria]: https://arxiv.org/html/2611.32432v1#S3.SS5
[hook5]: https://video-beats-motion.github.io/static/results/B/a163.mp4
[hook8]: https://video-beats-motion.github.io/static/results/B/a163-k8.mp4
