---
title: "[AAAI2026] SSOMotion：从沙发走到凳子再坐下，角色怎样读懂身边的场景？"
description: "跟着一次换座位的演示，理解场景语义占用、双向三平面和逐帧场景查询。对照导航、坐卧和计算量实验，区分动作经过的时间、计算开销与接触质量。"
pubDate: "2026-12-05T00:18:00+08:00"
badge: "Paper"
tags: ["SSOMotion", "AAAI 2026", "人体与场景交互", "场景语义占用", "动作扩散", "动作控制", "HUMANISE", "PROX", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML 全文与附录][html] · [原文 PDF][pdf] · [AAAI 正式记录][aaai] · [作者动作演示][demo] · [代码与运行说明][code]

<details class="paper-meta"><summary>论文信息 · AAAI 2026</summary>

*Human Motion Synthesis in 3D Scenes via Unified Scene Semantic Occupancy*。作者为 Jingyu Gong、Kunkun Tong、Zhuoran Chen、Chuanhan Yuan、Mingang Chen、Zhizhong Zhang、Xin Tan 和 Yuan Xie。论文发表于 AAAI 2026，第 40 卷第 6 期，4248–4256 页。以下按会议论文和带附录的 arXiv v1 解读；实现说明来自对作者公开代码的静态核查。[正式记录][aaai] · [扩展版][html] · [核查的代码版本][code]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**让角色“从沙发起身，走到凳子旁，再坐下”，SSOMotion 把任务拆成有目标的动作片段：用目标方向告诉角色往哪走、以什么姿态接近家具，再让每个未来动作帧查询身边物体的位置、表面和类别。** 扩散模型据此生成连续人体动作，下一段再从上一段走到的位置观察场景。[任务设定][overview] · [作者演示][demo]

<figure class="reading-figure"><video controls playsinline preload="metadata" style="display:block;width:100%;height:auto" aria-label="作者的 Replica 换座位演示，从沙发起身走到凳子并坐下"><source src="https://jingyugong.github.io/SSOMotion_website/static/videos/r-1.mp4#t=0.01" type="video/mp4" /><a href="https://jingyugong.github.io/SSOMotion_website/static/videos/r-1.mp4">播放作者视频</a></video><figcaption>作者在 Replica 中的换座位示例。可以分两次看：第一次看离开沙发后行走的路线；第二次留意到达凳子附近后，身体如何改变朝向并降低骨盆。下文的导航、坐下两张表分别衡量这两种能力。<a href="https://jingyugong.github.io/SSOMotion_website/">更多 PROX 和 Replica 演示</a></figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　动作扩散模型可以从动捕数据学习走路、转身和坐下；场景导航与交互方法则常在人体附近放置虚拟网格，查询哪些地方被家具占据，从而让角色绕开障碍。[相关工作][related]

**现有痛点**　只有几何占用时，凳子的坐面与旁边同等高度的一块台面都可能是一片可接近的平面。几何能帮助人躲开物体，却很少提示该往哪一片表面坐。附录专门展示了保留或移除语义图时，角色选择落座区域的差别。[附录图 10][sem-abl]

**核心矛盾**　高分辨率三维网格能保留小家具的形状，但对空体素和大片同类表面重复计算很昂贵；换一个数据集，表示同类家具的类别编号又可能改变。角色需要同时保留附近物体的空间结构和可比较的类别含义。[场景编码][sso]

**本文目标**　输入带物体类别的三维场景、人物已有姿态或运动、按顺序排列的动作与目标，生成单人在场景中的后续全身运动。走到某处用空间目标表示，坐卧等交互还需要一个与目标物体相容的人体姿态。[问题定义与总体流程][overview] · [目标构造][intent]

**切入角度**　人在凳子前转身时最相关的是身边几米。作者因此以人物为中心截取局部场景，把体积沿多个方向投影，再用类别名称而非数据集内部编号建立语义特征。[作者图 2][fig2]

**核心 idea**　每一帧先用动作特征查询“目标在身体哪个方向”，再带着这条方向线索查询“周围有哪些表面和物体”，把得到的场景条件逐层送入动作去噪器。[作者图 3][fig3]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

上层输入可写成一串“动作、目标物体或位置”。每一段取最近的若干帧作为历史，用这段历史的首帧骨盆位置与身体朝向建立局部坐标。场景分支准备附近的语义、深度、纹理，目标分支准备位置或关节方向；控制支路将二者与逐帧动作关联。扩散主干预测干净的人体动作，新片段与历史的重叠帧混合，随后更新历史继续生成。[总体流程][overview] · [推理与拼接][synth]

<figure class="reading-figure"><a href="/paper-notes/ssomotion/architecture.svg"><img loading="lazy" src="/paper-notes/ssomotion/architecture.svg" alt="SSOMotion 中文框架图，从人体周围的语义占用生成多视图场景特征，并由带目标方向的动作帧查询，控制扩散模型生成连续人体动作。" /></a><figcaption>根据原文图 2、图 3 与附录 A 重绘，可点击放大。先看场景如何降到五张二维图，再看方向查询和场景查询的先后，最后沿历史更新回到下一段。<a href="https://arxiv.org/html/2511.07819v1#Sx3.F2">作者场景编码图</a> · <a href="https://arxiv.org/html/2511.07819v1#Sx3.F3">作者动作控制图</a></figcaption></figure>

### 关键设计

1. **跟着身体观察场景。** 在 4 厘米体素网格中，每个非空单元记录位置、颜色及物体类别。以片段起始姿态为中心，取 (4 × 4 × 3.2) 米的局部范围，沿三轴布置 101 × 101 × 81 个采样点。沿三个轴的正反方向投影可以形成六个视图；实现舍去主要对应天花板的一面，最终保留五面，每一面都有颜色、深度和语义标签。角色到了凳子旁，下一轮的五张图也换到了凳子附近。[局部投影][sso] · [附录 A 的采样配置][grid]

2. **先压缩每个类别，再把它填回空间。** 例如，椅子如果占了一千个像素，先对类别名“chair”计算一次 CLIP 特征并降维，就能让这些像素共用同一向量。作者实现使用 CLIP ViT-B/32，将 512 维类别表示投影到 16 维，再按标签索引填回各视图。深度经过高斯函数，使近处表面权重更高；颜色归一化到 0–1。三类信息编码后合并为场景特征。这个 CLIP 分支服务于**场景类别词**；动作标签另外使用可学习的编码表。[语义编码与深度激活][sso] · [语义分支实现][cmdm]

3. **“走到凳子旁”和“坐到凳子上”给不同的方向条件。** 行走阶段用目标点减当前骨盆位置，再将同一个方向复制给各关节。坐卧阶段先采样一个目标人体姿态，为每个关节计算“目标位置减当前位置”。长序列实验用 COINS 得到人物在目标物体处的姿态。方向向量保留近距离的大小，超过单位长度时截断。这样，坐下时膝盖与骨盆可以接收不同的方向提示。公开样例将房间、动作和家具组成演示标识，论文没有单独评测任意自然语言的任务拆解或同类物体指代。[目标方向与公式 7][intent] · [长序列设置][long] · [实际示例入口][script]

4. **先查方向，再查场景。** 在附录的设置下，一段有 30 个动作帧，每帧是 512 维查询；22 个关节的三维方向组成 66 个数，编码成 8 × 64 的特征。第一层交叉注意力以动作帧为查询 Q、方向为 K/V，得到带目标信息的动作表示；第二层以此为 Q，用场景特征作为 K/V。控制网络把结果通过零初始化的线性层送入扩散主干。不同帧可以从同一局部场景读取不同信息。输出仍然是人体运动，这里没有为脚、手或臀部直接指定一组必须贴合的接触点。[公式 8–9][attn] · [附录 A 的张量规格][attn-dim]

5. **把“人怎样动”和“在这个房间怎样动”分阶段训练。** 主干沿用 MDM 的干净动作预测方式，用 AMASS 动作、BABEL/HumanML3D 标注、动作标签和部分可见关节预训练。动作统一到 30 Hz，用步长 5 截取 30 帧窗口。第二阶段加入 HUMANISE 中与 ScanNet 对齐的人体运动，**控制支路和主干共同更新**。推理时还沿用 DIP 的场景约束。连续输出为根平移、朝向及身体关节旋转，可由 SMPL-X 恢复网格；体型与手部姿态在序列中保持固定。[训练和推理][synth] · [数据集][datasets] · [人体表示][body]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 绕过家具走到目标位置

作者沿用 DIMOS 构建的拥挤场景，随机摆放 ShapeNet 家具。下表是原表 1。脚接触分奖励低滑动、贴近地面的脚，可行走区域得分衡量人体顶点落在可行走区域内的比例，两者都是越高越好。**完成用时是动作帧数除以帧率**，描述人物走了多久；不能拿它推断模型生成一段动作的计算延迟。[原表 1][t1] · [导航评测实现][loc-code]

| 方法 | 终点距离（米）↓ | 脚接触分 ↑ | 可行走区域得分 ↑ | 完成用时（秒）↓ |
|---|---:|---:|---:|---:|
| SAMP | 0.14 | 0.84 | 0.94 | 5.97 |
| GAMMA | 0.03 | 0.94 | 0.94 | 3.87 |
| DIMOS | 0.04 | **0.99** | **0.95** | 6.43 |
| OmniControl | 0.04 | 0.76 | 0.93 | **2.43** |
| **SSOMotion** | **0.02** | 0.90 | **0.95** | 3.60 |

SSOMotion 的终点距离平均约 2 厘米。公开脚本在最后一帧取**距目标最近的人体关节与目标点的水平距离**；因此这 2 厘米不能直接解释为骨盆定位误差。SSOMotion 和 DIMOS 的可行走区域得分并列，DIMOS 的脚接触分更高，OmniControl 的动作耗时更短。公开评测每组生成 10 个候选，用脚接触分与可行走区域平均分之和选出一条，再对各组汇总。[原表 1][t1] · [作者评测脚本][loc-code]

### 坐下和躺下时，人体有没有穿进家具？

测试使用 10 件指定的 ShapeNet 家具。原表 2 的两列穿透量保留原始数值。作者的公开脚本对每帧进入物体内部的身体顶点累加负 SDF 绝对值，再对时间取平均或最大。它们是整张人体网格的聚合量，不能当成“某个顶点扎进去几厘米”来读。[原表 2][t2] · [交互评测代码][int-code]

| 动作 | 方法 | 完成用时（秒）↓ | 平均穿透量 ↓ | 最大穿透量 ↓ |
|---|---|---:|---:|---:|
| 坐下 | SAMP | 8.63 | 11.91 | 45.22 |
| 坐下 | DIMOS | 4.09 | 1.91 | 10.61 |
| 坐下 | **SSOMotion** | **3.45** | **1.83** | **6.78** |
| 躺下 | SAMP | 12.55 | 44.77 | 238.81 |
| 躺下 | DIMOS | 4.20 | 9.90 | 44.61 |
| 躺下 | **SSOMotion** | **3.69** | **5.74** | **40.48** |

相比 DIMOS，坐下时平均穿透量差距较小（1.91 → 1.83），最大穿透量降得更明显（10.61 → 6.78）。躺下时人体要与更大面积的家具表面接近，平均穿透量从 9.90 降到 5.74，但最大值仍有 40.48。两类动作都留有非零穿透。[原表 2 与坐卧可视化][t2]

### 消融与补充实验

**场景表示的计算量。** 原表 3 固定批量为 1，统计场景理解和动作–场景关联两个部分的计算量。双向投影减少空间位置，共享降维缩小每个位置上要处理的语义向量。0.49 GFLOPs 只对应这两个部分，完整去噪链还包含动作扩散主干及多轮采样。[原表 3][t3]

| 双向三平面 | 类别特征预先降维 | 单样本计算量（GFLOPs）↓ |
|---|---|---:|
| 关 | 关 | 20,783.78 |
| 开 | 关 | 421.73 |
| 关 | 开 | 21.21 |
| 开 | 开 | **0.49** |

**单独移除空间语义。** 作者分别用带语义图和去掉语义图的配置训练控制器。附录图 10 中，两种配置都做出了坐下动作；保留语义时，人物落座区域更贴合家具。此项给出的是可视化对照，未单独报告加入语义后的穿透量或落座成功率，因此主表的提升无法全部归给类别语义。[附录图 10][sem-abl]

**预测一秒后的运动与连续执行多项任务。** HUMANISE 测试集上，给初始人体姿态与三维场景预测未来 30 帧（1 秒），原表 4 报告平均关节位置误差 **0.095 米**、平均网格顶点误差 **0.118 米**、目标距离 **0.045 米**。长序列另外在 PROX 和 Replica 上请 17 位参与者盲评，共收集 4,080 份评分。图 7 中 SSOMotion 在自然度、多样性、交互合理性和目标达成度四项平均分上都高于两项对照；图示误差范围有重叠，目标达成度是评分，4,080 也是评分条数。[附录表 4][t4] · [图 7 两套场景的人评][userstudy]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **场景的“是什么”和“在哪里”保存在同一个像素位置。** 拿凳子来说，类别告诉模型这里可能适合坐，深度和人体朝向提供相对位置。将类别向量先降维再按标签分配，能保留像素级对应，又让重复的平面区域承担很少的语义计算。[作者图 2][fig2] · [计算对照][t3]
- **逐帧查询的价值在于区分接近和落座。** 同一个目标和同一组场景图供一整个片段使用，但走近、转身、弯膝这几帧的动作查询不同，能取得不同的条件特征。目标姿态提供“坐完是什么样”，扩散模型仍然要学习“如何从现在过渡过去”。[作者图 3][fig3] · [长序列目标姿态来源][long]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **输入已有三维场景、类别和目标。** 场景预处理依赖有语义的网格或点云，长序列的交互目标姿态借助外部方法。PROX、Replica 的跨数据集结果支持这种结构化输入下的迁移，无法单凭这些结果推断它能从一张 RGB 图像准确找到口头指代的那把椅子。[数据与预处理][datasets] · [目标构造][long]
- **网格分辨率限制接触精度。** 作者指出，4 厘米网格相对原网格有偏差，偶尔可见轻微穿透或悬空。模型生成单人连续动作，实验没有检验角色坐下后家具能否承托人体重量、物体是否因受力移动，也没有覆盖多人互相避让。[附录 D][limits]
- **长期运动由短片段连接。** 更新局部场景并融合重叠帧有助于连续性，论文没有报告任务数增长时的累计失败率或实时推理帧率。复现方面，截至 2026 年 12 月 5 日，作者已公开训练、生成与评测脚本，README 及 Releases 中未找到可直接下载的模型权重。公开多段示例还引用作者本地的检查点路径，本文未运行推理。[生成脚本][script] · [作者仓库][code] · [发布记录][releases]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **SceneMI（ICCV 2025）**　如果动画师已经指定“这几帧人在何处、姿态怎样”，SceneMI 用关键姿态和环境几何填充中间过程。SSOMotion 面对的是动作和目的地，它需要先从目标物体获得方向或末端姿态，才开始生成一段。比较两者前，先确定使用者手里有关键姿态还是只有任务目标。[SceneMI 站内解读](/blog/iccv2025-scenemi/) · [SceneMI 会议论文](https://openaccess.thecvf.com/content/ICCV2025/html/Hwang_SceneMI_Motion_In-betweening_for_Modeling_Human-Scene_Interaction_ICCV_2025_paper.html)
- **DIMOS 与 OmniControl**　DIMOS 的行走与交互任务构成这里的实测对照，尤其适合对照脚接触和家具穿透。OmniControl 在同一导航表上说明，关节空间引导能快速到达目标，但用时、走到哪里和脚是否贴地仍是三个不同指标。[原文相关工作][related] · [原表 1–2][t1]
- **COINS 与 InfCoiL**　COINS 在 SSOMotion 中承担生成目标交互姿态的角色；动作扩散负责接近该姿态。若研究目标是角色碰到物体、物体随后偏移、角色再修改动作计划，InfCoiL 提供了另一种评测条件，它在物理仿真里用实际执行状态重规划。SSOMotion 的坐卧实验在给定家具场景中衡量运动与表面的相容性。[COINS 的使用位置][long] · [InfCoiL 站内解读](/blog/neurips2026-infcoil/)

<span id="reading-8" class="reading-anchor"></span>

## 来源

- 正式出版信息与原文。[AAAI 2026 论文记录][aaai] · [arXiv HTML 全文与附录][html] · [PDF][pdf]
- 作者演示与实现。[多场景动作演示][demo] · [训练、推理与评测代码][code] · [五视图语义编码][cmdm]
- 主要实验与证据边界。[导航][t1] · [坐卧交互][t2] · [计算消融][t3] · [主观评价][userstudy] · [作者讨论][limits]

</div>

[html]: https://arxiv.org/html/2511.07819v1
[pdf]: https://arxiv.org/pdf/2511.07819
[aaai]: https://doi.org/10.1609/aaai.v40i6.42421
[demo]: https://jingyugong.github.io/SSOMotion_website/
[code]: https://github.com/jingyugong/SSOMotion/tree/d3add18a4b33b3db86f419bb1b162c1bfc390ad2
[cmdm]: https://github.com/jingyugong/SSOMotion/blob/d3add18a4b33b3db86f419bb1b162c1bfc390ad2/model/cmdm_qkv.py
[script]: https://github.com/jingyugong/SSOMotion/blob/d3add18a4b33b3db86f419bb1b162c1bfc390ad2/shell_scripts/generate_scripts/generate_scene2motion.sh
[loc-code]: https://github.com/jingyugong/SSOMotion/blob/d3add18a4b33b3db86f419bb1b162c1bfc390ad2/python_scripts/evaluation/cal_metric_locomotion.py#L153-L197
[int-code]: https://github.com/jingyugong/SSOMotion/blob/d3add18a4b33b3db86f419bb1b162c1bfc390ad2/python_scripts/evaluation/cal_metric_interaction.py#L221-L242
[releases]: https://github.com/jingyugong/SSOMotion/releases
[related]: https://arxiv.org/html/2511.07819v1#Sx2
[body]: https://arxiv.org/html/2511.07819v1#Sx3.SSx1.SSSx1
[overview]: https://arxiv.org/html/2511.07819v1#Sx3.SSx2
[fig2]: https://arxiv.org/html/2511.07819v1#Sx3.F2
[fig3]: https://arxiv.org/html/2511.07819v1#Sx3.F3
[sso]: https://arxiv.org/html/2511.07819v1#Sx3.SSx3
[intent]: https://arxiv.org/html/2511.07819v1#Sx3.SSx4.SSSx1
[attn]: https://arxiv.org/html/2511.07819v1#Sx3.SSx4.SSSx2
[synth]: https://arxiv.org/html/2511.07819v1#Sx3.SSx5
[datasets]: https://arxiv.org/html/2511.07819v1#Sx4.SSx1
[t1]: https://arxiv.org/html/2511.07819v1#Sx4.T1
[t2]: https://arxiv.org/html/2511.07819v1#Sx4.T2
[t3]: https://arxiv.org/html/2511.07819v1#Sx4.T3
[long]: https://arxiv.org/html/2511.07819v1#Sx4.SSx4
[userstudy]: https://arxiv.org/html/2511.07819v1#Sx4.F7
[grid]: https://arxiv.org/html/2511.07819v1#A1.SSx2
[attn-dim]: https://arxiv.org/html/2511.07819v1#A1.SSx3
[sem-abl]: https://arxiv.org/html/2511.07819v1#A3.F10
[t4]: https://arxiv.org/html/2511.07819v1#A3.T4
[limits]: https://arxiv.org/html/2511.07819v1#A4
