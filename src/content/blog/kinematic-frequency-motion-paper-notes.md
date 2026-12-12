---
title: "[SIGGRAPHAsia2026] Kinematic Frequency Motion：用运动频段分开粗风格与细节"
description: "解读 Learning Kinematic Frequency-Aware Disentanglement for Motion Style Transfer and Editing。用四向行走和舞蹈解释 MEMD、双风格 DiT 与两个引导强度，核对 FineMotion 数据、三张实验表和消融，分析细节、滑脚与路径保持的取舍。"
pubDate: "2026-11-16T10:03:00+08:00"
updatedDate: "2026-12-12"
badge: "Paper"
tags: ["Kinematic Frequency Motion", "FineMotion", "MEMD", "Hilbert-Huang Transform", "Dual-Style DiT", "动作风格迁移", "SIGGRAPH Asia 2026", "Motion-Style-Transfer", "Motion-Editing", "Frequency", "Diffusion", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">
<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**2026-12-12 全文更新。** 已按 SIGGRAPH Asia 2026 正式论文重写。建议先看[图 10 的四向行走][fig10]，再看[图 6 的双参数实验][fig6]。前者展示能迁移什么，后者解释哪些细节可以单独调节。

[HTML 阅读版][html] · [原文 PDF][pdf] · [ACM 出版页][doi] · [作者项目与视频][project] · [代码][code] · [预训练权重][weights] · [FineMotion 数据][data]

<details class="paper-meta"><summary>论文信息与阅读范围 · SIGGRAPH Asia 2026</summary>

*Learning Kinematic Frequency-Aware Disentanglement for Motion Style Transfer and Editing*，**Ran Dong、Haoran Xie、Xi Yang**，分别来自中京大学、北陆先端科学技术大学院大学和吉林大学。收录于 *Proceedings of the SIGGRAPH Asia 2026 Conference Papers*，共 11 页，DOI [10.1145/3829340.3842231][doi]。本文沿用作者项目短名 Kinematic Frequency Motion。[会议记录][venue]

这次按正式论文核对了图 1–10、式 (1)–(9) 和表 1–3，并对照了[公开代码 827f3dba][version]、输入样例与[固定数据划分][protocol]。下文实验数值来自论文，代码分析只说明该版本的实现。未重新训练或运行模型。ACM 单列的[补充材料][supp]尚未取得可核对的正文，扩展实验只引用主文明确给出的结果。

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

让一个按指定路线行走的人，走出舞者的重拍和摆臂。作者在 MCM-LDM 上加了一条**可以单独调强弱的中高频风格分支**，让生成器在学习整体体态之外，也学习参考动作里短促的发力、起伏和回弹。[图 1][p1] · [图 2][fig2]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

- **领域现状**　已有方法可以把动作内容、风格和运动轨迹分别编码。给定一段走路和一段舞蹈，可以要求角色沿原路线走，同时借用舞者的姿态。
- **现有痛点**　两个人都做出拳动作，一个平稳伸手，另一个在出拳前收肩蓄力，手臂突然加速，身体随即回收。全局风格向量容易抓住架势，却可能把那一瞬间的差异抹平。[原文图 4][fig4]
- **核心矛盾**　想让出拳更有力，需要手、躯干和支撑脚一起变。若只调高手臂幅度，身体配合容易丢失。若放大整段风格，原有步法和路线也可能跟着改变。
- **本文目标**　保留源动作的基本任务与路线，让使用者能够在选好整体风格之后，继续调节局部节奏、瞬时变化和伴随动作。
- **切入角度**　同一个关节上也有不同时间尺度的运动。例如手腕随身体缓慢前移，又随手臂摆动，还会在落点附近快速回弹。按时间尺度拆分，可以保留这些变化在全身各关节上的对应关系。
- **核心 idea**　先从真实动作中自适应地分出快慢变化，教网络直接预测这些分量。再让低频帮助确定整体风格，中高频补进细节，根部的中高频起伏单独参与轨迹控制。[引言与相关工作][p2] · [运动表示][p3]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

从原文图 10 的例子出发。**内容动作**给出一条向四个方向行走的路线，**参考动作**给出一段舞蹈。目标是让人继续按原来的方向走，同时把舞者的重拍、手脚配合和身体起伏带过来。模型接收骨架动作，输出一段重新生成的全身动作。论文里的文本实验先用 StableMoFusion 把文字变成内容动作，再走同一套迁移流程。[§3.2][p4] · [§5.1][p6] · [§6.3][p10]

<figure class="reading-figure"><a href="/paper-notes/kinematic-frequency-motion/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/kinematic-frequency-motion/architecture.svg" width="1080" height="1490" alt="顶部用多变量经验模态分解训练频段提取器，中部把两段动作分成五个条件送入双风格扩散模型，底部从解码结果监督动作频率" /></a><figcaption>依据 Dong、Xie、Yang 的<a href="/paper-notes/kinematic-frequency-motion/fulltext/#figure-2">原文图 2</a>与式 (1)–(9) 重绘。实线为数据流，虚线为训练监督。波形仅示意不同的变化速度。点击可放大。</figcaption></figure>

读图时先看中间的五条线。内容侧负责“做什么、往哪走”，风格侧负责“整体姿态、细节、根部起伏”。再看上下两端，**同一个频段提取器用两次**。第一次读参考动作，给生成器提供条件。第二次在训练时读生成结果，检查这些细节有没有真的出现在动作里。

### 关键设计

1. **怎样从一段动作里分出快慢变化？**

   作者使用 Hilbert–Huang 变换（HHT）。先用多变量经验模态分解（MEMD）共同处理各关节的运动，使同一层振荡分量在不同通道之间对齐。得到的每一层叫作本征模态函数（IMF）。式 (1) 把原信号写成**所有 IMF 之和加上剩余趋势**。再对每一层做 Hilbert 变换，解析信号的模长给出瞬时振幅，相位随时间的变化率除以 2π 得到瞬时频率。[式 (1)][eq1] · [式 (2)][eq2]

   例如，摆臂过程中突然加速再放慢，整段的平均频率很难说明加速发生在哪。瞬时频率可以随时间变化，振幅还告诉模型这段振荡有多强。这里的优势在于分量随动作本身变化，代价是每段动作分出的层数、各层的典型频率也会变化。

2. **不同动作分出的第一个 IMF 未必可比，怎样把它们对齐？**

   发布实现将 20 Hz 的 SMPL 动作写成 69 维信号，包括根旋转 3 维、21 个身体关节的轴角 63 维和根平移 3 维。丢弃剩余趋势后，保留幅值加权频率至少 0.5 Hz 的候选。每段取振幅最大的三个候选，按频率高低排序，再在数据集上分别求三个位置的平均频率。最后回到每段动作，为三个目标频率各选一个最接近、互不重复的模态。有效候选不足三个的片段不参与这套监督。[信号转换][pose69] · [对齐代码][bands]

   因此 **0.5 Hz 只用于初筛**。高、中、低由数据集估计，选出的三个分量也只代表原信号的一部分。每一层都包含根旋转、身体和根平移。低频里常见骨盆和姿态缓慢变化，中频里常见肘膝的节奏，高频里常见腕踝的快速变化，同一个手腕可以同时出现在三层中。[§3.1][p3]

3. **为什么再训练一个提取器？**

   迭代分解耗时，扩散训练还需要反复检查生成动作。作者预先用 MEMD 制作目标，再训练一个共享时序编码器，接三个频段适配器，每个适配器都分组解码根旋转、身体和根平移。按时间在前的写法，输入为 HumanML3D 的 `[T, 263]`，输出为三组 `[T, 69]`。输入和目标来自同一段动作的两种表示。[图 2b][fig2] · [式 (8)][eq8] · [实现][extractor]

   仅让曲线数值接近可能漏掉峰值。式 (9) 同时检查波形、时间均值与极值密度、上下包络的中心是否接近零，以及瞬时振幅和频率。训练完成后冻结提取器，后续直接预测频段。具体的风格编码器仍会学习怎样使用它们。[式 (9)][eq9] · [提取器配置][extractor-config]

4. **两段动作变成哪五个条件？**

   论文保留了 MCM-LDM 的内容与根运动路径，将原有单一风格条件展开为三路。下表把[式 (3)][eq3]和[条件构造代码][dual]对在一起。

   | 条件 | 从哪里来 | 如何影响生成 |
   | --- | --- | --- |
   | 内容 c<sub>cont</sub> | 内容动作标准化后，将根转速与水平速度三个通道置零，再经冻结的动作 VAE 编码 | 作为内容 token 与带噪动作拼接，提供行走、转身等动作过程 |
   | 根运动 r<sub>traj</sub> | 单独编码内容动作的前三个通道 | 各层都收到行进方向与速度提示 |
   | 粗风格 s<sub>coarse</sub> | 参考动作去掉三个根运动通道后送进 MotionCLIP，另将低频摘要投影后加上去 | 在全部层调节整体姿态、运动强弱与缓慢起伏 |
   | 细风格 s<sub>fine</sub> | 编码参考动作的高、中频分量 | 只在后几层调节短促发力、摆动和回弹 |
   | 轨迹风格 s<sub>traj</sub> | 单独取高、中频中表示根平移的最后三维 | 经投影后汇入根运动条件，让走路过程带有舞者的重心起伏 |

   有两处容易看反。第一，**MotionCLIP 看到的是保留各频段的参考动作**，低频沿旁路相加。第二，内容前三维描述根运动速度，参考 IMF 的最后三维来自根平移，两侧的表示不同。冻结的接触预测器还会从内容动作估计接触时序，给轨迹分支一个软提示。它没有把支撑脚固定在世界坐标里。[内容与 MotionCLIP 输入][base] · [轨迹与接触实现][dual]

5. **细节在哪一步进入 DiT？**

   公开配置用 7 个 256 维向量表示动作潜变量。内容潜变量经实例归一化、加入扩散步信息和 Transformer 编码，压成 6 个向量，再与 7 个带噪向量拼成 13 个 token。粗风格通过自适应层归一化调制注意力分支，轨迹和接触条件调制前馈分支。9 层网络里，细风格从索引 6 开始注入，也就是**每次去噪调用中的最后 3 层**。50 步采样时，这个层次安排会重复 50 次。[去噪器][denoiser] · [采样配置][scheduler]

   中高频信号最初有逐帧数值，经过时序卷积和有效帧平均池化后，细风格条件变成一个 512 维摘要。生成器可以借用参考动作的发力方式，但外部没有一条逐帧指令规定“第 32 帧必须出拳”。这一点决定了它适合改动作质感，难以直接满足指定帧落点。[频率编码器][frequency]

6. **全局强度 γ 和细节强度 γ<sub>f</sub> 为什么会互相影响？**

   <div class="equation">s′<sub>fine</sub> = γ<sub>f</sub> · s<sub>fine</sub>　　ε̂ = ε<sub>基准</sub> + γ · (ε<sub>带条件</sub>(s′<sub>fine</sub>) − ε<sub>基准</sub>)</div>

   按[式 (5)][eq5]，细节系数先乘在中高频嵌入上，全局系数再放大两次噪声预测的差。公开实现的基准分支保留内容，关闭相应的风格条件。假如固定当前带噪动作和时间步，只改变细节系数，两次输出的差还要乘一次 γ。图 6 中，当 γ 很小时，横向调细节的效果就很弱。[条件处理][dual] · [采样循环][sampling]

   反过来，设 γ<sub>f</sub> = 0 也不等于滤掉了全部快速运动。MotionCLIP 的全局表示、独立的根平移频率分支仍在，原内容也可能带有快速变化。把细节系数调到 3，更不能解释成手腕速度或步频会变为三倍。

### 一个完整例子

<figure class="reading-figure"><a href="/paper-notes/kinematic-frequency-motion/fulltext/#figure-10"><img loading="lazy" src="/paper-notes/kinematic-frequency-motion/fulltext/assets/figure-10.png" alt="参考舞蹈、四向行走、MCM-LDM 与本文结果的动作及路径对照" /></a><figcaption>原文图 10。先看内容行转向的位置，再比较下方两组动作在同一方向上如何抬脚、摆臂和转移重心。彩色轨迹便于对照方向与动作幅度。Dong、Xie、Yang，2026，CC BY 4.0。</figcaption></figure>

沿用四向行走的直觉，再看仓库里可以直接检查的近似例子 [turn_footwork][example]。两个文件均为 `[196, 263]`，20 Hz 下各为 9.8 秒。这里按发布代码追踪形状，不假设文件正是图 10 所用片段。

1. 转弯行走提供内容序列、根运动和接触提示。即使换成更长的风格参考，输出仍按内容片段的帧数生成。
2. 舞步参考给出整体向量和三组 `[196, 69]` 频段。低频补充粗风格，中高频编码细节，其中的根平移另走轨迹分支。演示脚本默认让同一段参考同时提供粗、细风格，也能分别传入两段参考。
3. 先用主实验设置 γ = 2.5、γ<sub>f</sub> = 1.5，从噪声开始运行 50 步 DDIM，再用 VAE 解码成动作特征，恢复 22 个关节的位置。想看细节控制效果，可固定内容、参考和随机种子，只改 γ<sub>f</sub>，对照落脚时的起伏和转弯处的路径。[演示脚本][demo-run] · [作者控制示例][control]
4. 评测时读 `joints_raw`。展示用的 `joints` 默认还经过 800 步 Adam 软优化，综合脚点稳定、骨长、根位置和平滑性。作者说明论文指标取自原始输出，因此展示动画的滑脚程度要与原始结果分开判断。[输出约定][readme] · [脚部清理][foot]

### 训练与推理

**先训练提取器，再训练迁移器。** 迁移阶段沿用预训练动作 VAE 和 MCM-LDM 提供的 MotionCLIP 权重，冻结频段提取器和接触预测器。发布的从头训练配置中，扩散网络的预训练路径为空。沿用 MCM-LDM 的条件结构与加载整个去噪器权重是两个不同问题。[训练说明][readme] · [训练配置][config]

**训练时只有一段动作。** 将同一段 X 编成干净潜变量，加噪，同时从 X 构造内容、轨迹与风格条件。网络预测噪声，反推干净潜变量并解码得到 X̂。这样就能检查“输出与原动作差多少”，无需收集“甲的路线配乙的舞步”这种逐帧配对的标准答案。推理时才把内容、风格换成不同片段。[§3.2.3][p4]

| 训练项 | 在哪里比较 | 想约束什么 |
| --- | --- | --- |
| 扩散损失 | 预测噪声与实际加入的噪声，均方误差 | 从带噪潜变量恢复动作 |
| IMF 损失 | 用同一个冻结提取器读 X̂ 与 X，比较各频段波形的 L1 距离 | 生成动作是否保留局部变化 |
| HHT 损失 | 瞬时振幅与瞬时频率的 L1 距离，各占一半 | 区分摆动幅度与摆动快慢 |
| 嵌入对齐 | 生成动作编码与参考中高频编码的均方误差，参考端停止梯度 | 让生成动作能被读出目标细节风格 |

这里有两层监督。提取器训练时对照离线 MEMD，扩散训练时由已冻结的提取器在线生成参照。因此扩散损失下降只能说明模型更符合这套频率表示，最终仍要看动作、轨迹和独立识别器。[式 (6)–(7)][eq6] · [式 (9)][eq9]

**复现设置。** 公开训练配置为 batch 128、AdamW、学习率 0.0001、上限 2,000 个 epoch，训练噪声时间表 1,000 步。训练文件内的引导默认值为 5 和 1，论文主表与演示脚本采用 **2.5 和 1.5**。复现主表应明确指定后者。配置中的设备编号和训练上限不能换算成实际 GPU 小时。[训练文件][config] · [调度器][scheduler] · [主实验设置][p6] · [演示脚本][demo-run]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### FineMotion 的训练集和评测集怎么分

内容分为走、跑、转身和绕圈。细风格分为全身短促冲击（Impact）、有方向的肢体击打（Strike）、维持平衡的姿态修正（Balance）和叠加在主动作上的小幅振荡（Shake）。Periodic 与 Secondary 分别观察有节律重复、伴随动作丰富的片段，两者可重叠，都沿用这四类风格标签。[§4 与图 3][p5]

这里有几组容易混用的数字。我按作者发布的 [FineMotion 固定划分][protocol]逐项统计了片段 ID，并对风格与动作可用清单做了交集。

| 统计对象 | 总数 | 训练 | 验证 | 测试 |
| --- | ---: | ---: | ---: | ---: |
| 有 263 维动作特征与描述的候选池 | 67,907 | 54,360 | 6,749 | 6,798 |
| 有可用 69 维运动信号的片段 | 59,038 | 47,236 | 5,866 | 5,936 |
| 严格命中一类风格的描述 | 13,357 | 10,627 | 1,361 | 1,369 |
| 上述风格清单与 69 维可用清单的交集 | 11,591 | 9,222 | 1,185 | 1,184 |

主文写六个来源共 **59,039** 段，作者记录存档清单少 1 段，原因尚未查明。通用模型训练使用可用清单里的 47,236 段，包含四类以外的动作。**13,357 是从更大的描述池筛出的风格清单**，其中 Impact 4,196 段、Strike 3,809 段、Balance 4,726 段、Shake 626 段。表中这些计数也不能直接当作迁移测试的内容与风格配对数。

筛选会合并主描述与细节描述，只有恰好命中一类关键词的片段进入严格清单。跳跃可能触发 Impact，描述中的 *with* 或 *then* 也可能触发伴随动作属性。识别器得分说明生成动作呈现了该类别的特征，无法据此判断某个手势是否恰好在指定时刻发生。[作者的筛选规则与版本说明][protocol]

### 主实验

**FineMotion，动作到动作与文本到动作的风格迁移，原表 1。** 各方法按相同协议在 FineMotion 上训练。本文主实验默认全局引导 γ = 2.5、细风格强度 γ<sub>f</sub> = 1.5。下表将同一组的 Top-1 和 Top-2 识别率并列，单位为 %，横线表示原表未报告。[实验设置，第 6 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-6) · [原表 1，第 7 页][tab1]

| 任务与方法 | CRA FID ↓ | 主风格 Top-1 / Top-2 ↑ | Style FID ↓ | 周期动作 Top-1 / Top-2 ↑ | 伴随动作 Top-1 / Top-2 ↑ | FSF ↓ | TSI ↓ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 真实动作 | — | 70.90 / 86.91 | — | 62.01 / 76.17 | 62.99 / 83.79 | 2.0858 | — |
| M2M · MCM-LDM | 0.7120 | 42.09 / 68.39 | 1.1214 | 38.79 / 69.00 | 36.42 / 62.92 | 4.0883 | **0.7194** |
| M2M · 本文 | **0.6278** | **46.53 / 71.64** | **1.1036** | **40.85 / 71.90** | **39.02 / 64.52** | **3.6736** | 0.7634 |
| T2M · SMooDi | 1.0044 | 33.79 / 59.28 | 1.4788 | 30.66 / 56.15 | 30.27 / 57.81 | 4.4928 | — |
| T2M · Semantically Consistent T2M | 0.7381 | 35.84 / 62.01 | 1.4399 | 36.13 / 61.13 | 32.62 / 62.21 | **3.6949** | — |
| T2M · StableMoFusion + MCM-LDM | 0.7704 | 44.82 / 76.07 | 1.2249 | 42.48 / 71.19 | 38.67 / 72.17 | 4.2519 | — |
| T2M · StableMoFusion + 本文 | **0.7293** | **47.66 / 77.83** | **1.1711** | **48.05 / 75.49** | **40.72 / 73.14** | 4.0127 | — |

**怎样读这些数。** CRA FID 和 Style FID 分别在冻结的内容、风格识别器特征空间中比较动作分布。SRA 是风格识别率，FSF 衡量滑脚，TSI 衡量偏离原内容轨迹的程度。论文在识别器验证中报告 Top-1 约 80%、Top-2 超过 96%，表 1 的真实动作行则是 70.90% 和 86.91%。这两组结果对应不同的报告位置，比较迁移方法时应使用表内同一口径。[§4–5.1，第 6 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-6) · [原表 1，第 7 页][tab1]

<figure class="reading-figure"><a href="/paper-notes/kinematic-frequency-motion/fulltext/#figure-4"><img loading="lazy" src="/paper-notes/kinematic-frequency-motion/fulltext/assets/figure-4.png" alt="拳击风格迁移的动作与文本两组对照，蓝线为上身快速运动的网格轨迹" /></a><figcaption>原文图 4。上方对比输入为动作时的出拳，下方对比输入为文字时的出拳。蓝线追踪上身快速移动的网格点。看手臂伸收时，留意肩部与支撑脚是否一起配合。Dong、Xie、Yang，2026，CC BY 4.0。</figcaption></figure>

**跨域测试，原表 2。** 最后两行都在 FineMotion 训练，测试时换成 MCM-LDM 官方发布的识别器与参考特征。首行是官方发布结果，单列作参考。CRA、SRA 在这里分别报告内容、风格的识别率（%）。[§5.4 与表 2，第 7 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-7)

| 模型 | CRA Top-1 ↑ | CRA Top-2 ↑ | FID ↓ | SRA Top-1 ↑ | SRA Top-2 ↑ |
| --- | ---: | ---: | ---: | ---: | ---: |
| MCM-LDM 官方发布版 | 34.06 | 51.62 | 27.22 | 58.44 | 81.56 |
| MCM-LDM（FineMotion） | **27.44** | **42.06** | 88.93 | 50.00 | 79.33 |
| 本文（FineMotion） | 25.12 | 40.94 | **70.86** | **51.89** | **83.11** |

**PerMo 人物风格迁移，原表 3。** 两个模型都为演员个体特征重新训练。PRA 衡量从生成动作中识别出目标人物的准确率，表中识别率单位为 %。[表 3 与 §6.1，第 8 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-8)

| 方法 | CRA FID ↓ | SRA Top-1 ↑ | SRA Top-2 ↑ | Style FID ↓ | PRA Top-1 ↑ |
| --- | ---: | ---: | ---: | ---: | ---: |
| MCM-LDM | 140.91 | 25.36 | 36.99 | 76.71 | 39.61 |
| 本文 | **132.34** | **31.63** | **43.77** | **71.46** | **47.28** |

### 消融实验

**把可学习的 IMF 表示换成 FFT 或 DWT。** 在强全局引导 γ = 5 下，内容分布距离 CRA FID 从 **18.86** 上升到 **80.81** 或 **84.53**。这个对照检验的是强引导时内容分布能否保持稳定。表 1 采用另一组引导强度，数值应在各自设置内比较。[§5.2，第 6 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-6)

**一起去掉三项频域损失。** 同时移除 IMF 波形、HHT 瞬时幅值与频率、频率嵌入对齐三项监督，在 γ<sub>f</sub> = 10 时，Main Style FID 从 **10.80 升至 13.05**。该结果检验的是三项监督的合并效果，单项贡献仍需逐项消融。[§5.2，第 6 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-6)

**检验提取器有没有学到频率次序。** 图 5 左侧对比预测和 MEMD 目标的平均归一化频谱，右侧统计“高频减中频”和“中频减低频”的差值。大部分片段的差值为正，零点左侧仍有样本。这个实验支持频带大体有序，无法由此给每个频带指定唯一的动作语义。[图 5，第 7 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-7)

**固定同一组内容和拳击参考，分别改变两项强度。** 图 6 纵向将 γ 从 1 增加到 5，横向比较 γ<sub>f</sub> 为 0、1.5 和 3 的五帧轨迹。γ 较小时，横向改变细风格的影响很弱。全局迁移增强后，改变 γ<sub>f</sub> 才更容易看出手臂瞬时发力和伴随动作的变化。每行颜色都以该行 γ<sub>f</sub> = 1 为参照，表示高频与低频变化量之比，黄色代表高频相对响应更强。[§5.3，第 6 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-6) · [图 6，第 8 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-8)

<figure class="reading-figure"><a href="/paper-notes/kinematic-frequency-motion/fulltext/#figure-6"><img loading="lazy" src="/paper-notes/kinematic-frequency-motion/fulltext/assets/figure-6.png" alt="固定出拳的内容和风格，纵向增加全局引导，横向增加细风格强度" /></a><figcaption>原文图 6。左侧 MCM-LDM 的明暗表示时间顺序。右侧各行都用细节强度为 1 的输出作基准，这个基准没有单列展示。颜色反映高低频变化量的比值，不能用黄色面积直接读取拳速。Dong、Xie、Yang，2026，CC BY 4.0。</figcaption></figure>

### 关键发现

1. **出拳特征更鲜明，原路线也会受影响。** 对照 MCM-LDM，动作迁移的主风格 Top-1 提升 **4.44 个百分点**。图 4 可以沿蓝色轨迹观察拳头的快速伸收、躯干配合和支撑步。表 1 同时显示滑脚减轻，轨迹偏差却从 0.7194 增至 0.7634。要求角色严格沿给定路径前进时，仍需单独检查根轨迹。[图 4 与表 1，第 7 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-7)
2. **要判断文字条件下的收益，最有用的是表 1 最后两行。** 两组都由 StableMoFusion 先把文字变成内容动作，再从相同的参考池迁移风格。更换迁移器后，主风格 Top-1 提高 **2.84 个百分点**，周期子集提高 **5.57 个百分点**。这一协议衡量生成内容上的风格迁移效果。滑脚最低的 T2M 方法仍是 Semantically Consistent T2M。[§5.1，第 6 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-6) · [表 1，第 7 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-7)
3. **换评测域和换演员是两种不同的考验。** 表 2 同训练来源下，风格 Top-1 提高 1.89 个百分点，内容 Top-1 下降 2.32 个百分点。表 3 重新训练后，人物识别率提高 **7.67 个百分点**。图 7 的跳跃例子给了观察线索，可以看演员起跳和落地时怎样迈步、放脚和调整重心。[表 2，第 7 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-7) · [表 3，第 8 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-8) · [图 7，第 9 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-9)
4. **强风格编辑的边界在动作兼容性。** 图 8 给握手加入踢腿式重音，图 9–10 将舞蹈节奏带到快走或四向行走。作者报告，新组合的细风格识别高于随机水平，但跨多种内容复用同一风格仍较难，过强的夸张可能损害平衡与接触一致性。正文通过轨迹和动作示例展示这些变化，未报告人工偏好率。完整的频带干预、重组实验以及 Motion Puzzle 和 MoMo 的诊断对照由作者另列在补充材料中。[重组结果，第 6–7 页](/paper-notes/kinematic-frequency-motion/fulltext/#section-97) · [图 8–9，第 9 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-9) · [图 10 与局限，第 10 页](/paper-notes/kinematic-frequency-motion/fulltext/#page-10)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **同一套表示同时负责输入和验收。** 如果只把中高频当作额外输入，生成器仍可能忽略它。作者把去噪结果解码回动作，再用冻结的提取器读一遍。这让模型需要在输出中保留可检测的频率特征。图 5 检查提取是否有序，§5.2 的损失消融再检查这套监督是否有用。[图 5][fig5] · [消融][p6]
- **根部既提供方向，也参与风格。** 舞者落在重拍时会压低重心，随后回弹。如果把根部完全复制，舞步容易只剩四肢在摆。作者让内容提供路线，再把参考的中高频根平移单独送进轨迹分支。表 1 中滑脚减少、路径偏差增加，恰好说明两种误差要分开评估。主表没有单独关闭该分支，不能把偏差全部归因于它。[式 (3)][eq3] · [表 1][tab1]
- **作者对“解耦”的定义很具体。** §3 开头将目标限定为编辑时可以分别控制粗、细特征。这个定义允许两路信息重叠，也允许两个调节量互相影响。图 6 展示的是在一对固定动作上改变参数的响应，不能证明高频天然只表示风格，低频天然只表示内容。[§3][p2] · [图 6][fig6]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

1. **参考和内容可能冲突。** 图 8 把踢腿式的动作重音加到握手里，适合观察夸张效果。真要让角色与对方握手，还需测量两手距离、接触持续时间和重心稳定性。作者在结尾明确指出，强编辑可能破坏平衡、接触与动力学可行性。[图 8][fig8] · [局限][p10]
2. **有节奏不代表能对准某一拍。** 原始 IMF 有逐时刻的振幅和频率，细风格分支随后做了时间池化。舞蹈示例的节奏来自参考动作，迁移器没有直接读取音乐，也没有指定第几秒落脚的接口。仅凭图 10 无法推出能跟一段新音乐逐拍同步。
3. **识别率有上限，跨域结论有限。** 四类风格的样本量差异很大，真实动作在表 1 上的主风格 Top-1 也只有 70.90%。表 2 换用另一组识别器后，内容与风格指标呈现相反方向。要判断特定角色的个人习惯能否迁移，还需区分表 3 的重新训练与未见演员的直接测试。

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **[MCM-LDM][mcm] 与 [MM-LDM](/blog/tpami2026-mm-ldm/)**　两条后续路线都把内容、风格与轨迹分开。MM-LDM 让人用部位描述指定“手抬到胸前”。本文更适合已有参考动作，想改变“抬手有多突然，收手有没有回弹”。前者提供了语言接口，后者提供了调节时间细节的入口。
- **[Motion Puzzle](/blog/siggraph2022-motion-puzzle/)**　它能让手臂和腿借用不同参考。本文的每个频段覆盖全身，适合观察一次发力如何从支撑脚传到躯干和手腕。若要求只有右手变快，还要检查左手和双腿是否被带动。
- **[DeepPhase](/blog/siggraph2022-deepphase/)**　它在潜空间拟合周期变化，适合讨论两个动作当前走到周期的哪里。本文借助 IMF 关注不同尺度的振幅和瞬时频率，能够描述持续周期之外的短促变化。两篇都用到相位相关的计算，本文发布配置中的可选相位时序分支处于关闭状态。[配置][config]
- **[SMooDi](/blog/eccv2024-smoodi/)**　它直接接收内容文本和动作风格参考。本文的文字实验经过 StableMoFusion，比较表 1 时应把前端生成内容的能力和后端迁移风格的能力分开看。

**值得补做的实验。** 取同一段转弯行走，做两段风格参考，让它们只有一次明显的跺脚，分别落在前半段和后半段。固定随机种子、内容和两项强度，只交换细风格参考，粗风格与轨迹频率条件保持不变。记录生成脚踝速度峰值出现的帧、支撑脚滑移和根路径偏差。如果峰值强度变了、时刻却没有跟着移动，就能把“借到发力方式”和“复制事件时间”分开。这个对照需要在实现里固定独立的轨迹分支，直接更换演示里的细参考还会一起更换根部频率信息。这是进一步验证的建议，论文没有报告这个实验。[分支构造][dual]

<span id="reading-8" class="reading-anchor"></span>

## 来源

- **正式论文**　[ACM 出版记录][doi] · [11 页 HTML 阅读版][html] · [PDF 原文][pdf] · [会议日程][venue]。本站按 [CC BY 4.0][cc] 将双栏正文转为单栏，重排公式与表格，保留原图和页码定位。文中图 4、6、10 来自 Dong、Xie、Yang 的原文，中文架构图据原文重绘。
- **实验依据**　[表 1，FineMotion][tab1] · [表 2，跨域测试][tab2] · [表 3，PerMo][tab3] · [§5.2，正文消融][p6] · [ACM 补充材料入口][supp]。本文只列出正文能核对的消融数字。
- **代码与演示**　[项目视频][project] · [固定版本][version] · [在线演示][demo] · [模型权重][weights] · [推理入口][demo-code] · [脚部优化][foot]。
- **数据**　[FineMotion-Style 仓库][data] · [原始划分与标签规则][protocol] · [可下载数据及来源说明][data-card]。公开的划分清单只含片段编号，复训还需要按各数据来源准备动作文件。

</div>

[project]: https://www.dr-lab.org/projects/kinematic-frequency-motion/
[venue]: https://sa2026.conference-schedule.org/presentation/?id=papers_1496&sess=sess129
[code]: https://github.com/dongran/kinematic-frequency-motion
[version]: https://github.com/dongran/kinematic-frequency-motion/tree/827f3dba9a58e4493e6621e9f83ddb4afddd82b2
[readme]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/README.md
[bands]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/prep/frequency_bands/alignment.py
[pose69]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/prep/frequency_bands/pose69.py
[extractor]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/imf_extractor/models/imf_extractor.py
[extractor-config]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/configs/imf_pose69_teacher.yaml
[base]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/mld/models/modeltype/mld_hht_base.py
[dual]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/mld/models/modeltype/mld_hht_dual_style.py
[denoiser]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/mld/models/architectures/mld_denoiser_dual_style.py
[frequency]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/mld/models/architectures/frequency_branch.py
[sampling]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/mld/models/modeltype/mld.py
[config]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/configs/dual_style_finemotion_scratch.yaml
[scheduler]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/configs/dual_style/scheduler.yaml
[demo-code]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/demo_dual_style.py
[foot]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/mld/postprocess/foot_fix.py
[demo]: https://huggingface.co/spaces/randong/kinematic-frequency-motion
[weights]: https://huggingface.co/randong/kinematic-frequency-motion-weights
[data]: https://github.com/dongran/finemotion-style
[data-card]: https://huggingface.co/datasets/randong/FineMotion-Style
[mcm]: https://xingliangjin.github.io/MCM-LDM-Web/
[html]: /paper-notes/kinematic-frequency-motion/fulltext/
[pdf]: /paper-notes/kinematic-frequency-motion/fulltext/source.pdf
[doi]: https://doi.org/10.1145/3829340.3842231
[cc]: https://creativecommons.org/licenses/by/4.0/
[supp]: https://dl.acm.org/doi/suppl/10.1145/3829340.3842231/suppl_file/KinematicFrequencyMotion_Supplementary.pdf
[control]: https://www.dr-lab.org/projects/kinematic-frequency-motion/#control
[protocol]: https://github.com/dongran/finemotion-style/blob/main/docs/BENCHMARK_PROTOCOL.md
[example]: https://github.com/dongran/kinematic-frequency-motion/tree/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/data/examples/turn_footwork
[demo-run]: https://github.com/dongran/kinematic-frequency-motion/blob/827f3dba9a58e4493e6621e9f83ddb4afddd82b2/scripts/run_demo.sh
[p1]: /paper-notes/kinematic-frequency-motion/fulltext/#page-1
[p2]: /paper-notes/kinematic-frequency-motion/fulltext/#page-2
[p3]: /paper-notes/kinematic-frequency-motion/fulltext/#page-3
[p4]: /paper-notes/kinematic-frequency-motion/fulltext/#page-4
[p5]: /paper-notes/kinematic-frequency-motion/fulltext/#page-5
[p6]: /paper-notes/kinematic-frequency-motion/fulltext/#page-6
[p10]: /paper-notes/kinematic-frequency-motion/fulltext/#page-10
[fig2]: /paper-notes/kinematic-frequency-motion/fulltext/#figure-2
[fig4]: /paper-notes/kinematic-frequency-motion/fulltext/#figure-4
[fig5]: /paper-notes/kinematic-frequency-motion/fulltext/#figure-5
[fig6]: /paper-notes/kinematic-frequency-motion/fulltext/#figure-6
[fig8]: /paper-notes/kinematic-frequency-motion/fulltext/#figure-8
[fig10]: /paper-notes/kinematic-frequency-motion/fulltext/#figure-10
[tab1]: /paper-notes/kinematic-frequency-motion/fulltext/#table-1
[tab2]: /paper-notes/kinematic-frequency-motion/fulltext/#table-2
[tab3]: /paper-notes/kinematic-frequency-motion/fulltext/#table-3
[eq1]: /paper-notes/kinematic-frequency-motion/fulltext/#eq-1
[eq2]: /paper-notes/kinematic-frequency-motion/fulltext/#eq-2
[eq3]: /paper-notes/kinematic-frequency-motion/fulltext/#eq-3
[eq5]: /paper-notes/kinematic-frequency-motion/fulltext/#eq-5
[eq6]: /paper-notes/kinematic-frequency-motion/fulltext/#eq-6
[eq8]: /paper-notes/kinematic-frequency-motion/fulltext/#eq-8
[eq9]: /paper-notes/kinematic-frequency-motion/fulltext/#eq-9
