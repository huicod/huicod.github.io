---
title: "[IEEEVR2026] Dyn-HSI：桌子挡住去路，虚拟人怎样绕过去，再到沙发旁喝水？"
description: "解读 Dynamic Worlds, Dynamic Humans。沿着作者的家具移动演示，追踪 A* 分段目标、局部体素与航点置信度、带噪动作记忆和条件扩散，核对动态场景穿插、消融及推理开销。"
pubDate: "2026-12-02T23:06:00+08:00"
badge: "Paper"
tags: ["Dyn-HSI", "IEEE VR 2026", "TVCG 2026", "人景交互", "动态场景", "文本驱动动作", "运动扩散", "动作检索", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**读原文，看演示**　[可翻译的 arXiv HTML 全文][html] · [论文 PDF][pdf] · [作者 18 秒对照视频][video] · [IEEE VR 会议报告][talk]

<details class="paper-meta"><summary>论文信息与阅读范围 · IEEE VR 2026 最佳论文之一</summary>

*Dynamic Worlds, Dynamic Humans: Generating Virtual Human-Scene Interaction Motion in Dynamic Scenes*。作者为 Yin Wang、Zhiying Leng、Haitian Liu、Frederick W. B. Li、Mu Li 和 Xiaohui Liang。论文发表于 *IEEE Transactions on Visualization and Computer Graphics*，第 32 卷第 5 期，3062–3072 页，并获 IEEE VR 2026 Best Papers Award。方法与数值按作者 arXiv v1 的 PDF 和 HTML 核对，两版表号一致；HTML 将 PDF 首页示意图留在编号之外，后续图号相差一位。以下链接分别指向对应图表。[正式出版记录][doi] · [会议获奖名单][award] · [第一作者主页][author]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**“走到沙发旁喝水”这条指令没变，变的是桌子的位置。Dyn-HSI 用更新后的场景决定接下来往哪儿走，再用文字和检索到的动作经验决定身体怎样动。** 作者视频中，约第 7–10 秒矮桌横移到去路上；到第 13–16 秒，紫色角色绕到右侧，随后抬手到嘴边。绕开家具和保住“喝水”是两个可以分别观察的结果。[从第 7 秒看桌子移动][event] · [原文定性对照][qual]

<figure class="reading-figure"><video controls playsinline preload="metadata" style="display:block;width:100%;max-width:100%;height:auto" aria-label="Dyn-HSI、LINGO 与 Trumans 在家具移动时执行走到沙发旁喝水的对照" src="https://wangy1n.github.io/images/VR.mp4"><a href="https://wangy1n.github.io/images/VR.mp4">播放作者演示</a></video><figcaption>视频来自第一作者主页。紫色为 Dyn-HSI，黄色为 LINGO，红色为 Trumans。先盯住沙发前的桌沿，再看三个人的脚走哪一边、手最后抬到了哪里。<a href="https://wangy1n.github.io/images/VR.mp4">单独打开视频</a></figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　文本驱动的人景交互已经能在给定房间和目标点后生成走路、坐下或伸手等动作。例如 LINGO 能把移动和最终交互串起来。Dyn-HSI 追问，生成中途如果有人挪了家具，角色还能否把同一件事做完。[LINGO 原文][lingo] · [Dyn-HSI 相关工作][related]

**现有痛点**　起步时可走的路线，可能在走到一半时被挡住。只根据初始布局规划，会让人穿过新障碍；只顾最新障碍，人物又可能绕对了路，却忘了到沙发旁要喝水。论文的对照视频同时展示了这两类偏差。[原文案例][qual]

**核心矛盾**　人物离桌子尚远时，沿总体路线走就好；快要擦过桌边时，局部几何和身体朝向更重要；到了沙发旁，文字里的上肢动作又成为任务的一部分。全程使用同一组固定条件权重，很难兼顾这些要求。[条件适配器][control] · [消融][abl]

**本文目标**　给定文字、起点、用户指定的三维目标，以及会随时间更新的房间占用网格，生成连续的全身关节运动。家具怎么变由外部场景提供，模型负责合成人体对这些变化的响应。[任务定义][problem] · [推理过程][infer]

**切入角度**　训练数据里的房间没有按测试协议临时换布局，但不同房间里已有“面前有障碍时怎么走”的经验。在角色自己的坐标系里重新读取附近空间，可以把刚移来的桌子作为当前障碍处理。[局部场景表示][nav] · [动态评测的构造][dataset]

**核心 idea**　让三个模块各自回答一个问题：导航模块估“下一步往哪走、有多可信”，记忆库找“与当前文字和场景相近的带噪动作”，扩散模型综合两者生成具体的四肢动作。[作者架构图][arch]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

以演示里的喝水任务为例。系统先用初始房间和终点算一条粗路线，并沿途挑出分段目标。到每一段时，一路读取当前人体附近的几何，预测局部航点及其置信度；另一路用文字和当前场景查记忆，为这一段选择扩散起点。最后由同一个动作扩散模型生成 **48 帧三维关节位置**。下一段以上一段末两帧作为动作历史。输出关节还可拟合到 SMPL-X，得到根平移、身体和手部姿势及可渲染网格。[作者架构图][arch] · [分段推理][infer] · [实现设置][settings]

<figure class="reading-figure"><a href="/paper-notes/dyn-hsi/architecture.svg" target="_blank" rel="noopener"><img loading="lazy" src="/paper-notes/dyn-hsi/architecture.svg" alt="Dyn-HSI 中文架构图。初始场景经 A* 产生分段目标，更新后的骨盆周围体素产生航点及置信度，动作记忆为扩散选取带噪片段。加权条件驱动全身去噪，每段生成 48 帧并继承前段末两帧。" /></a><figcaption>按作者 PDF 图 2、3 和推理流程重绘。左侧要区分 A* 给出的段目标与网络逐步预测的航点；右侧要区分训练时写入记忆与推理时读取记忆。点击可放大。</figcaption></figure>

### 关键设计

1. **A* 给远处的方向，局部观测处理刚刚移过来的家具。** 在初始场景中，沿竖直方向汇总三维占用，得到地面二维网格；经过膨胀等处理，为人体宽度留出余量，再沿 A* 路径均匀选取段目标。局部导航则以骨盆为参照，按人的朝向读取边长 1.2 米、分辨率 **32 × 32 × 32** 的占用体素，区分空闲与已占据空间。视觉 Transformer 将其编码，再用当前特征减去上一帧特征表示局部变化。桌子移位后，作者明确更新的是这份局部输入；文中没有规定每次移动都重跑全局 A*。[导航输入][nav] · [推理过程][infer]
2. **导航同时预测“往哪里走”和“这个预测有多可信”。** 四层 Transformer 解码器读取当前位置、文本特征、段目标、局部几何及其变化，逐步预测下一航点。训练时航点越接近参考位置，置信度监督值越接近 1。生成动作时，置信度再给对应航点加权。它反映模型对路径位置预测的把握；没有单独验证“置信度 0.9 就有 90% 概率绕开桌子”。[航点与置信度，式 1–2][nav]
3. **记忆库保存带噪动作，检索结果直接用作扩散起点。** 写入只发生在训练期。作者从指令提取动词作键，对真实动作做前向扩散，连同局部场景和文字保存；用训练损失阈值和场景、关节、文字的相似度筛选。推理先按动词查粗动作，再按文字查细分变体，最后按起始局部场景选一条带噪记录；没有匹配动词就退回随机高斯噪声。最终记忆库约 **200 MB，约 400 条，覆盖约 30 类动作**。所以“喝水”的经验可以帮助模型保住抬手动作，手最终怎样抬仍取决于本次条件去噪。[分层记忆][mem] · [喝水动作的记忆消融][memfig]
4. **任务权重和航点置信度是两套信号。** 条件适配器把文本特征送入 MLP，再用 Softmax 得到四个权重，分别对应场景、轨迹、文本和目标。轨迹还会额外乘逐点置信度。加权条件拼接后作为 Transformer 的条件 token，引导 8 层、隐维 512 的扩散网络恢复干净的关节序列。文字为“走”还是“坐”会影响四类条件的相对权重；同一句话下，突然移来的桌子主要经局部场景特征、航点和置信度起作用。文中没有给出一个逐关节强制执行碰撞或接触约束的求解步骤。[条件适配与动作目标，式 4–6][control]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

**先看动态场景怎样构成。** Dyn-HSI 只在静态场景设置的 LINGO 上训练，原数据有 120 个室内场景、16 小时动作。作者另外手工移动家具，保存变化前后的占用网格，标注变化时刻、指令和起终点，得到 **Dyn-LINGO 与 Dyn-Trumans 合计约 70 个修改样本**。图中的例子在第 80 帧换入挪动椅子后的布局。Dyn-Trumans 的房间来自另一个数据集，用来测试跨数据集泛化。这个协议可以检验角色是否利用了更新后的几何。[评测协议][dataset] · [基准构造图][benchfig]

### 原表 1：在静态 LINGO 上，动作和路线怎样？

| 方法 | FID ↓ | MPJPE ↓ | 滑脚 ↓ | 轨迹相似率 ↑ | 轨迹误差 ↓ | 终点误差 ↓ |
|---|---:|---:|---:|---:|---:|---:|
| MotionDiffuse | 0.363 | 0.114 | 0.020 | 55.36% | 0.143 | 0.995 |
| ReMoDiffuse | 0.293 | 0.099 | 0.029 | 60.13% | 0.139 | 1.022 |
| Trumans | 0.282 | 0.093 | 0.031 | 58.83% | 0.129 | 0.863 |
| LINGO | 0.187 | 0.071 | 0.028 | 70.84% | 0.091 | 0.743 |
| **Dyn-HSI** | **0.092** | **0.040** | **0.016** | **90.01%** | **0.021** | **0.027** |

**90.01% 的分母是帧。** 计算方法是逐帧比较预测位置与参考位置，统计距离低于阈值的帧占比。作者稿给出公式，未注明阈值的具体数值。终点误差只看最后一帧，FID 则比较整体动作分布。三项指标都无法单独回答“喝水动作做完了吗”。[原表 1][t1] · [指标定义][metrics]

### 原表 2、3：移走家具后，身体还会穿进去吗？

下表选取原表的穿插率及分布外终点误差。**穿插率指进入场景占据区域的人体网格顶点，占全部帧和顶点的比例。** 因而不能拿它的补数当作避障成功率。所有列均越低越好。[原表 2][t2] · [原表 3][t3] · [指标定义][metrics]

| 方法 | 静态 LINGO 穿插率 | Dyn-LINGO 穿插率 | Dyn-Trumans 穿插率 | Dyn-Trumans 终点误差 |
|---|---:|---:|---:|---:|
| MotionDiffuse | 16.59% | 33.57% | 45.50% | 4.227 |
| ReMoDiffuse | 16.12% | 31.36% | 41.36% | 4.193 |
| Trumans | 13.30% | 20.59% | 29.46% | 3.532 |
| LINGO | 13.37% | 17.39% | 18.53% | 1.138 |
| **Dyn-HSI** | **12.49%** | **15.77%** | **16.05%** | **0.946** |

在 Dyn-LINGO 上，相对 LINGO 基线的改善是 **1.62 个百分点**；换到 Dyn-Trumans，改善是 **2.48 个百分点**。同时，Dyn-HSI 自身从静态到 Dyn-LINGO 的穿插率也增加了 **3.28 个百分点**。另一项可读的指标是单帧穿入顶点数的最大值：在 Dyn-Trumans 上，LINGO 为 6,324，Dyn-HSI 为 4,849。它描述严重穿插涉及的顶点数量，不直接给出穿入多少厘米。[静态与动态对照][t2] · [跨数据集对照][t3]

### 消融：少了导航、记忆、条件适配中的一个，会发生什么？

| 模型改动 | 静态 LINGO：FID ↓ | 静态 LINGO：轨迹相似率 ↑ | 静态 LINGO：终点误差 ↓ | Dyn-Trumans：穿插率 ↓ |
|---|---:|---:|---:|---:|
| 完整模型 | **0.092** | **90.01%** | **0.027** | **16.05%** |
| 去掉动态导航 | 0.147 | 77.60% | 0.153 | 18.52% |
| 去掉分层记忆 | 0.161 | 85.69% | 0.049 | 17.22% |
| 去掉条件适配器 | 0.270 | 73.83% | 0.064 | 16.98% |

- **去掉导航**，终点误差从 0.027 升至 0.153，跨数据集穿插率也随之升高。作者的柜子移位例中，可以从俯视轨迹看到删去导航后的角色仍向障碍物内走。[原表 1][t1] · [柜子移位消融][navfig]
- **去掉记忆**，FID 从 0.092 升至 0.161。喝水单例还展示了数值之外的差别：完整模型保留了手抬到嘴边的动作，删掉记忆的版本没表现出这一动作。论文没有给出全部喝水任务的完成率。[记忆消融图][memfig] · [原表 1][t1]
- **去掉条件适配器**，FID 升至 0.270，轨迹相似率降至 73.83%。这组结果支持让条件随任务重新加权，但未单独检验当文字与障碍发生冲突时，系统是否总会优先避障。[消融讨论][abl] · [跨数据集结果][t3]

**人怎么看，生成又有多快？** 30 位参与者按随机顺序观看三种结果，用 1–5 分分别打分。文本匹配项为 Dyn-HSI **4.87**、LINGO **3.42**、Trumans **1.47**。在效率表中，平均每帧推理时间一栏为 Dyn-HSI **0.413**、LINGO **0.234**、去掉动态导航 **0.178**。表头没有标明时间单位，适合比较同表开销，无法据此认定实时帧率。作者报告使用 3 张 RTX 3090 训练 100 个 epoch，耗时约两天。演示短片的播放速度也不能代替运行时延测量。[人评图][userfig] · [原表 4][t4] · [训练设置][settings]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **“动态”发生在条件输入，也发生在动作决策。** 对已经建模的虚拟房间，直接读取新占用网格就能让挪来的桌子成为导航输入。角色可以换路线，同时保留文字要求的上肢动作。作者视频中，观察桌沿能检验前一件事，观察角色绕行后的手势能检验后一件事。[作者演示][event] · [分段推理][infer]
- **记忆参与生成的时机很关键。** 检索到的片段决定扩散从哪一种带噪状态开始，不要求角色沿着旧房间里记录的轨迹走完。对“绕新桌子、做熟悉的喝水动作”这种组合，旧动作和新几何因而有机会同时生效。论文的删记忆对照支持这种用法，对每一类动作的泛化程度仍需分别检验。[检索过程][mem] · [记忆消融][memfig]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **房间更新是外部提供的。** 这里的“视觉”输入是结构化占用网格。模型没有从 RGB 视频中发现椅子、跟踪其速度、再预测它下一刻会停在哪里。若要处理真实房间里不断运动的人和物，还需要感知、跟踪和及时更新场景的能力。[问题定义][problem] · [作者局限讨论][lim]
- **路径可走与全身能通过仍有距离。** 二维 A* 先将竖直方向的几何汇总，一条平面路径不能保证肩膀、手和膝盖在所有帧都有净空。扩散模型能学会转身或侧步，但动态测试中仍有穿插。论文也没有用握持稳定性、手杯接触力或喝水事件成功率来验证交互的物理完成。[推理流程][infer] · [动态实验][t2]
- **目前的证据集中在人工设定变化时刻的室内任务。** 约 70 个修改样本覆盖一些家具移位；物体细微而连续的运动、拥挤场景以及长时误差积累都被作者列为待解决问题。长片段能接起来，不代表在这些更难的场景中可以长期稳定运行。[评测构造][dataset] · [局限与后续工作][lim]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **LINGO 是最直接的对照。** LINGO 已将行走、手部到达与物体交互串成文本驱动的长动作，原数据也记录了动态物体交互。Dyn-HSI 引入的具体问题是：生成中途，外部改变家具占用布局后，人物怎样调整。两篇结合起来读，可以区分“人通过动作与物体交互”和“场景先变，人要响应”。[LINGO 原文][lingo] · [Dyn-Scenes 的构造][benchfig]
- **CLoSD 的反馈来自角色自身执行后的状态。** 它让物理跟踪器执行动作，再将真实执行到的姿态反馈给规划器。Dyn-HSI 的突出变化是角色周围的几何被更新。若要做一个既能躲开移动的桌子、坐下时又确实被沙发托住的角色，前一项考验场景导航，后一项还要检查接触和动力学。[站内 CLoSD 解读](/blog/iclr2025-closd/) · [Dyn-HSI 推理流程][infer]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[arXiv HTML 全文][html] · [作者稿 PDF][pdf] · [IEEE TVCG 正式出版记录][doi] · [IEEE 补充视频记录][suppvideo] · [IEEE VR 获奖名单][award] · [作者主页与演示][author] · [会议报告][talk]。截至 2026 年 12 月 2 日，已核实论文与作者短片可读可看，未在作者列出的资源中找到 Dyn-HSI 源码、模型权重或 Dyn-Scenes 下载入口。实验数字均为论文报告值，本文未运行模型。

</div>

[html]: https://arxiv.org/html/2601.19484v1
[pdf]: https://arxiv.org/pdf/2601.19484
[doi]: https://doi.org/10.1109/TVCG.2026.3679139
[suppvideo]: https://doi.org/10.1109/TVCG.2026.3679139/mm1
[award]: https://ieeevr.org/2026/awards/conference-awards/#aa1
[author]: https://wangy1n.github.io/
[video]: https://wangy1n.github.io/images/VR.mp4
[event]: https://wangy1n.github.io/images/VR.mp4#t=7
[talk]: https://www.youtube.com/watch?v=wa6p5uNOt-8
[lingo]: https://doi.org/10.1145/3680528.3687595
[related]: https://arxiv.org/html/2601.19484v1#S1.SS2
[problem]: https://arxiv.org/html/2601.19484v1#S2.SS1
[arch]: https://arxiv.org/html/2601.19484v1#S0.F1
[nav]: https://arxiv.org/html/2601.19484v1#S2.SS3
[mem]: https://arxiv.org/html/2601.19484v1#S2.SS4
[control]: https://arxiv.org/html/2601.19484v1#S2.SS5
[infer]: https://arxiv.org/html/2601.19484v1#S2.SS6
[dataset]: https://arxiv.org/html/2601.19484v1#S3.SS1.SSS0.Px1
[metrics]: https://arxiv.org/html/2601.19484v1#S3.SS1.SSS0.Px2
[settings]: https://arxiv.org/html/2601.19484v1#S3.SS1.SSS0.Px3
[benchfig]: https://arxiv.org/html/2601.19484v1#S3.F3
[t1]: https://arxiv.org/html/2601.19484v1#S2.T1
[t2]: https://arxiv.org/html/2601.19484v1#S2.T2
[t3]: https://arxiv.org/html/2601.19484v1#S3.T3
[t4]: https://arxiv.org/html/2601.19484v1#S3.T4
[userfig]: https://arxiv.org/html/2601.19484v1#S3.F4
[qual]: https://arxiv.org/html/2601.19484v1#S3.F5
[abl]: https://arxiv.org/html/2601.19484v1#S3.SS5
[navfig]: https://arxiv.org/html/2601.19484v1#S3.F6
[memfig]: https://arxiv.org/html/2601.19484v1#S3.F7
[lim]: https://arxiv.org/html/2601.19484v1#S4
