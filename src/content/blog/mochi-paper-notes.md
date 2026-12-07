---
title: "[SIGGRAPH2026] MOCHI：两个人抬同一张桌子，怎样让手抓稳，也让身体跟上？"
description: "解读 MOCHI: Motion Enhancement of Collaborative Human-object Interactions。以两人抬桌为例，拆解物体坐标系中的抓姿、单人扩散先验的逐人噪声优化，以及修正后的腕部怎样驱动手指。含 CORE4D 主实验、消融和计算开销。"
pubDate: "2026-12-07T18:00:00+08:00"
badge: "Paper"
tags: ["MOCHI", "SIGGRAPH 2026", "ACM TOG", "多人协作", "人手与物体接触", "动作精修", "CORE4D", "Diffusion Noise Optimization", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML][html] · [原文 PDF][pdf] · [作者项目与前后对照视频][project] · [ACM 出版记录][doi]

<details class="paper-meta"><summary>论文信息与实现状态 · SIGGRAPH 2026 期刊轨</summary>

<em>MOCHI: Motion Enhancement of Collaborative Human-object Interactions</em>，作者为首尔大学的 Jiye Lee、Yonghun Choi 和 Jungdam Won。发表于 <em>ACM Transactions on Graphics</em> 第 45 卷第 4 期，Article 160，18 页，属 SIGGRAPH 2026 Journal Track。本文按 arXiv v1 的图、表和公式编号阅读。截至 2026 年 12 月 7 日，作者 GitHub 仓库可访问，当前公开版本含 README 与展示图，尚无运行脚本或模型权重；数据和耗时均为原文报告。[出版记录][doi] · [作者项目][project] · [核对的仓库版本][repo]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

两个人抬一张桌子，动捕可能录对了「谁站在哪边、桌子怎样转」，却把一只手录在桌沿外，手指也没有弯起来。MOCHI **先为每只参与接触的手确定一个随桌子移动的抓姿，再让每个人的全身动作同时满足抓点、原姿态和同伴位置，最后沿修正后的腕部轨迹补出手指开合**。它增强的是一段已有的协作动作。[原文图 2][fig2] · [方法 §3][method]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　多人搬运、递交和旋转物体的动作很难采集。即使用惯性动捕服录身体、光学标记录物体、手套录手指，把三者重定向到同一个三维坐标系后，原本贴着物体的手仍可能悬空。[CORE4D 实验与图 9][data]

**现有痛点**　只把手拉回桌面，肩膀和躯干可能跟不上；只把身体去抖，手又可能在搬运过程中沿桌边滑动。两个人一起弯腰时，还可能各自做出了自然的动作，却把头碰在一起。[原图 6–9][data] · [消融图 19][fig19]

**核心矛盾**　原动捕里的误差和有用信息来自同一组坐标。逐帧相信它，会把抖动也保留下来；只追求某个几何上成立的抓姿，又可能把原本抓桌面中部的手移到桌腿上。后者在作者的消融中实际发生了。[原图 18][fig18]

**本文目标**　输入每个人已有的粗身体动作、刚性物体每帧的位姿和物体网格；输出修过的身体与物体轨迹，并补全各人手指的接近、握持与释放动作。[输入输出定义][repr]

**切入角度**　一只手抓稳以后，它相对世界的位置可以变化很大，相对物体的位置却通常近似不变。把抓握写到物体自己的坐标系里，多帧抖动的手腕就可以共同提供证据，估计同一个稳定抓点。[§3.2][grasp]

**核心 idea**　让丰富的单人动作数据提供「身体通常怎样动」的先验，让当前场景提供「这只手应到哪里、两个人怎样相对站立」的约束。两类信息在处理每条输入时通过优化结合。[§3.3][body]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

先清理物体轨迹，识别各只手何时接触物体。接触期用物体表面、手部几何和整段前臂姿态解出一个抓姿。接着按人优化全身运动，让手腕跟住随着物体移动的抓点，并保留人与人之间的空间关系。最后用**精修后的腕部轨迹**生成非接触期的手指过渡。论文把手部过程归入第一阶段，但在实际数据依赖上，最后这一步还要等第二阶段的手腕结果。[原文图 2][fig2] · [手指过渡 §3.2.3][fingers] · [全身优化 §3.3.2][dno]

<figure class="paper-figure"><a href="/paper-notes/mochi/architecture.svg"><img src="/paper-notes/mochi/architecture.svg" width="780" height="1048" alt="粗身体、刚性物体轨迹和网格进入接触检测与抓姿优化。各人分别经单人扩散先验精修，修后的腕部再与固定抓姿共同驱动手指开合。" /></a><figcaption>本站按原文 §3.1–3.3 绘制。先看抓姿如何进入全身约束，再沿向下的两条支线看手指扩散同时需要哪两个输入。物体轨迹来自预处理；反传穿过 DDIM 后，更新的是当前人物的噪声。<a href="/paper-notes/mochi/architecture.svg">打开完整架构图</a></figcaption></figure>

### 关键设计

1. **先判断什么时候应该抓住。** 物体形状在一条序列中固定，先利用加速度突变识别异常位姿，再用插值补齐。对每只手，输入腕部到物体的最短距离低于 **8 cm** 时视为接触候选，以 **6 帧**滑窗筛选连续接触。然后结合场景修正时间段：共同抬起时，两人应在物体移动期间配合；递交时，两人的持有时段应短暂重叠，合起来覆盖物体运动。这里利用了交互类型及物体运动的先验。[§3.1][repr] · [§3.2.1][phase]
2. **把整段前臂当作抓握位置的证据。** 每只手在物体局部坐标中用 51 个数表示，含腕部位置、朝向和各指关节转动。作者从接触帧里剔除异常腕位，把保留的前臂对齐到平均腕位，沿腕肘方向构造圆柱搜索区域，再从多个初始腕姿并行优化。目标同时考虑力闭合的近似损失、手物间隙与穿透、手指自穿和姿态先验，以及手是否越出前臂给出的范围。最终选总损失最低的抓姿。前几项偏好「抓得住」，圆柱则限定「从原演员伸手的这一侧抓」。[式 1–6 与图 3–4][handopt]
3. **在单人扩散模型的噪声空间修身体。** 身体先验使用 HumanML3D 上训练的运动扩散模型，每帧 263 维。每轮先从当前噪声经 DDIM 得到一个人的整段动作，在干净动作上评估误差，再穿过整个去噪过程反传并更新该人的噪声。先把第一人做完，再处理下一人；同一个共享物体给每个人提供世界坐标中的手腕目标。第一人优化时关闭人与人碰撞项，处理后来者时才有已经定下来的同伴可以避让。[式 10–13][dno]
4. **让约束各管一件可以观察的事。** 姿态项尽量保留原动作并抑制脚滑、脚穿地和悬空；接触项把手腕拉到抓姿给出的目标。若人和物体原本错开太远，姿态项可切换到相对根节点的坐标，让身体整体平移去接住物体。交互图用肩、髋、膝等较稳的关节构造人体内和跨人体的边，比较边的方向及随时间的变化；头颈边帮助保留相对朝向。人与人碰撞用头肩等部位的包围球近似，另有按关节加权的加速度惩罚抑制过激动作。[式 11–15 与图 5][dno]
5. **接近和松手另用手指先验。** 把静息手形放到精修后的腕部位置和朝向上，取 **100 个手掌侧顶点**到物体表面的最近距离。这个随时间变化的距离序列连同目标抓姿，条件化一个在 GRAB 上训练的手部扩散模型。论文实验使用 30 fps 下 **30 帧**的序列。这样，移动靠腕轨迹确定，手指何时屈伸则可参考距物面的远近。[§3.2.3][fingers] · [训练设置][setup]

### 一个完整例子：两人抬桌转向

以论文的桌子场景为例。粉色人物的前臂大都朝向桌面中部，少数帧的手却离开桌沿。系统用整个接触段估计抓姿，把该人的目标腕位保存在**桌子坐标**中；蓝色人物有自己的抓点。转弯时，两侧的手不必沿世界中相同的方向移动，仍可以握住同一张桌子。[图 3–4][handopt] · [图 18][fig18]

用一组教学数值看这件事。设桌面保持水平，某只手在桌子局部的水平坐标为 **(0.40, 0) 米**。当桌子绕竖直轴旋转 90°，再把中心移到世界水平坐标 **(1.00, 2.00) 米**，该手腕的目标就变为 **(1.00, 2.40) 米**。这是原文式 13 中「物体位姿 × 局部抓点」的二维简化。全身先验要找到能达到这个位置的肩、肘、躯干和步伐，同时尽量保留原片中两人的相对朝向；接触结束后，新的腕轨迹再给手指逐渐张开提供条件。[式 13][dno] · [手指过渡][fingers]

### 训练、计算与使用方式

| 部件 | 学习或优化的对象 | 作者报告的开销 |
| --- | --- | --- |
| 手指接触过渡、全身动作先验 | 过渡模型用 GRAB，单人全身扩散用 HumanML3D | 未披露两者完整训练 GPU 时 |
| 稳定抓姿 | 每只参与的手、每个接触段单独优化一次 | 6,000 步，约 3–4 分钟 |
| 全身精修 | 按人依次优化，每段按 6 秒窗口处理 | 每窗 500 步，约 2 分钟 |

论文将测试硬件记作单张「NVIDIA 5070 Ti Super」，使用 PyTorch 2.9、CUDA 12.8。两项逐例时间对应的单位不同：新增长接触段主要增加身体窗口；多一次放手再抓，会增加抓姿求解次数。适用情境是离线整理动作资产或后处理生成结果。[§4.1][setup]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

原表 1。CORE4D-Original 是采集数据，Noisy 额外给根平移和关节位置加入滤波噪声，标准差分别为 15 cm 和 2 cm；HMR 用 SLAHMR 从单目视频重估人体，并借原始数据的地面根位置对齐物体。OMOMO-2P 则是作者将单人 OMOMO 改为输出双人身体、在 CORE4D 训练后得到的生成输入。下表箭头表示**同一来源增强前 → 后**。[实验协议与原表 1][t1] · [OMOMO-2P 设置][omomo]

| 输入来源 | 接触精确率 ↑ | 接触召回率 ↑ | 接触 F1 ↑ | 脚滑 FS ↓ | 抖动 Jitter ↓ | 人际碰撞帧占比 % ↓ |
| --- | --- | --- | --- | --- | --- | --- |
| CORE4D-Original | — | — | — | 0.56 → 0.17 | 71.25 → 19.89 | 0.00 → 0.40 |
| CORE4D-Noisy | 0.77 → 0.87 | 0.53 → 0.98 | 0.79 → 0.91 | 0.93 → 0.21 | 73.05 → 19.79 | 0.71 → 0.75 |
| CORE4D-HMR | 0.76 → 0.74 | 0.36 → 0.67 | 0.44 → 0.66 | 1.27 → 0.38 | 83.04 → 22.87 | 0.32 → 0.66 |
| OMOMO-2P | 0.72 → 0.76 | 0.70 → 0.85 | 0.71 → 0.78 | 0.51 → 0.16 | 113.01 → 15.40 | 2.49 → 0.69 |

评测按**掌关节距物体 6 cm**产生逐帧接触标签，对照参考标签计算精确率、召回率和 F1；前述 **8 cm** 是方法内识别接触段的**腕部**阈值。CORE4D-Noisy 输入行的精确率、召回率无法按单一汇总后的调和平均复算出 0.79，原文未说明差异来源，表中保留原值。碰撞帧占比按简化碰撞体测量。[指标定义][metrics] · [原表 1][t1]

原表 2、3 进一步检查**手是否确实贴在表面**。接触覆盖率是贴近物面的手部顶点比例；穿透用手物网格的有符号距离评估，原表未标长度单位。单人实验固定 HOIDiNi 已生成的身体作为 MOCHI 的输入。[表 2][t2] · [表 3 与单人设置][single]

| 手部来源 | 接触覆盖率 % ↑ | 手物穿透 ↓ |
| --- | ---: | ---: |
| CORE4D 动捕手套 + 原身体 | 6.72 | 0.53 |
| MOCHI 仅输入 CORE4D 身体，重新补手 | **17.13** | **0.48** |
| HOIDiNi 原始单人身体与手 | 22.40 | 0.25 |
| MOCHI 输入 HOIDiNi 单人身体后补手 | **24.54** | **0.22** |

<figure class="paper-figure"><a href="/paper-notes/mochi/hand-contact.png"><img loading="lazy" src="/paper-notes/mochi/hand-contact.png" width="1649" height="1764" alt="原图 9：左列是带手套动捕的 CORE4D，右列是仅给身体后由 MOCHI 补手；各行小窗显示手指与椅子或桌面边缘是否贴合。" /></a><figcaption>作者原图 9。先对照同一行的手部放大窗，再观察全身。它展示了「动捕记录了手指」和「重定向后的手指仍贴在物体上」为什么需要分开检查。来源为 Jiye Lee、Yonghun Choi、Jungdam Won 的 <a href="https://arxiv.org/html/2606.18243v1#S4.F9">arXiv v1</a>，按 <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">CC BY-NC-SA 4.0</a> 原样转载。</figcaption></figure>

### 消融实验

| 去掉或改变什么 | 作者观察到什么 |
| --- | --- |
| 去掉前臂圆柱约束，同时改为随机初始化（图 18） | 手仍能抓住桌腿，但偏离原演员抓桌面中部的意图。此项是定性对照。 |
| 同时去掉手部阶段与身体的腕部接触项（表 4） | 精确率 0.94 → 0.93，召回率 **0.94 → 0.73**，F1 **0.94 → 0.81**。这是两项的联合消融。 |
| 去掉姿态保持项（表 5） | 平均关节位置误差 **9.16 → 20.13 cm**，根位置误差 **7.40 → 12.57 cm**；抖动却从 18.52 降至 14.12。动作可以更平滑，同时更偏离原表演。 |
| 去掉交互图（表 5） | 人际碰撞帧占比 **0.24% → 0.72%**，平均关节误差 **9.16 → 9.44 cm**；图 19 还显示一人的躯干朝向扭曲。 |
| 去掉碰撞项（表 5） | 碰撞帧占比 **0.24% → 0.27%**，平均关节误差却从 9.16 略降至 9.03 cm。 |

表 5 采用论文的损失消融设置，其中完整模型的数值与主表 1 不同，比较均在各自表内进行。[原表 4][t4] · [原表 5][t5] · [图 18–19 与实验设置][abl]

### 关键发现

1. **补回漏接触的收益很清楚，但碰撞要另看。** HMR 的接触召回率从 0.36 升至 0.67，精确率略降，人际碰撞帧比例反而升高；OMOMO-2P 的碰撞比例则从 2.49% 降到 0.69%。「人抓住了物」和「两人没有相撞」衡量不同的几何关系。[表 1][t1]
2. **更可信的抓握不等于复原了演员真实的手指轨迹。** 仅输入身体就能让贴近物面的手顶点占比从 6.72% 升至 17.13%。这支持的是接触几何改善；原文没有提供独立的逐指真实轨迹，来判定合成手势是否与拍摄瞬间逐指一致。[表 2 与图 9][data]
3. **多人扩展有直观案例。** 作者展示了三人和四人搬物，并在抓姿搜索的圆柱之间引入排斥，减少手重叠。坐椅后再搬椅的案例则显式将坐下期间的腕部接触约束换成髋部约束。这些是特定场景的演示，主表仍集中于双人。[原图 15–16][multi]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **把最可靠的信息放进对应的坐标系。** 根据物体表面规定稳定抓点，根据前臂方向保留动作意图，再让全身响应约束。这样，即使某一帧的手腕偏了，也不必把该帧的误差写进整段结果。[式 1、6、13][handopt] · [全身接触项][dno]
- **一段粗关键帧动画可以成为可编辑的起点。** 在下方大箱子案例中，文字用于外部工具生成三维物件；人类标注者在 30 fps 下每隔 40 帧粗设人和物体的姿态，先插值得到动作，再由 MOCHI 修正抓握和脚滑。看演示时可分别追踪搬运者的手与箱体边缘、脚与地面的相对位置。[图 13–14 与制作流程][keyframe]

<figure class="paper-figure"><video controls playsinline preload="none" aria-label="作者演示：将人工设置的稀疏关键帧增强为两人搬运哥特式大箱子的协作动作" style="width:100%;height:auto;aspect-ratio:16/9"><source src="https://jiyewise.github.io/projects/MOCHI/files/keyframe_result2.mp4" type="video/mp4" /></video><figcaption>作者项目中的哥特式大箱子关键帧示例。<a href="https://jiyewise.github.io/projects/MOCHI/files/keyframe_result2.mp4">单独播放视频</a> · <a href="https://jiyewise.github.io/projects/MOCHI/">观看多人搬运、递交及更换物体的其他示例</a></figcaption></figure>

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **需要可辨认的输入意图。** 物体轨迹只有局部异常时可以插值；若轨迹整体错误，或粗身体已无法判断人想抓哪里，系统没有可靠的抓点来源。单目实验还借助了 CORE4D 的根位置对齐，直接拿任意一段 RGB 视频并不能复现同一设置。[HMR 输入协议][data] · [讨论][discussion]
- **稳定抓点假设有适用时段。** 共同搬运、短暂交接可以分段处理；把东西抛起，再换一只手从另一处接住，接触对象、手和抓点同时切换，现有方法难以处理。极速变化的动作也可能超出单人先验的分布。[讨论与失败范围][discussion]
- **几何接触与实际承重是两类证据。** 力闭合近似、手物距离和防穿透能筛掉许多不合理抓姿，论文没有求出两人分别承担多少重量，也没有让角色在动力学仿真中把桌子托住。作者把增强结果作为物理控制参考列入后续工作。[抓姿目标][handopt] · [未来工作][discussion]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **DNO（Diffusion Noise Optimization）** 提供通过整条去噪轨迹更新输入噪声的办法。MOCHI 给这种优化增加了场景信息：手要跟随物体上的哪个位置、两个人的动作关系要保持到什么程度。[MOCHI 对先前方法的讨论][related] · [具体优化式][dno]
- **OMOMO** 根据物体运动生成身体。本文将其改为双人版本并重新训练，然后把这段生成动作交给 MOCHI。两者可以前后串联，适合区分「怎样产生互动草稿」与「怎样修好草稿中的接触」。[原文实验 §4.3][omomo]
- **HHOI** 同样研究两人围绕同一物体的关系，重点是生成协调的交互姿态。MOCHI 的输入已含连续表演，评估时还要追问修完后原先的站位、抓法和步伐保留了多少。[本站 HHOI 解读](/blog/neurips2025-hhoi/)
- **Physics-Based Motion Tracking of Contact-Rich Interacting Characters** 在模拟器中让角色实际追踪参考。若要把 MOCHI 的结果用于虚拟角色搬运，除了看脚滑和手指覆盖率，还要另测控制器能否在负载下持续执行。这是可以衔接的下游问题。[本站物理跟踪解读](/blog/eurographics2026-interaction-tracking/)

<span id="reading-8" class="reading-anchor"></span>

## 来源

[ACM 正式记录][doi] · [arXiv 全文 HTML][html] · [18 页 PDF][pdf] · [作者项目与演示][project] · [作者公开仓库快照][repo]。本文核对了原文、数据表和项目材料；没有运行未公开的处理流程。

</div>

[html]: https://arxiv.org/html/2606.18243v1
[pdf]: https://arxiv.org/pdf/2606.18243v1
[doi]: https://doi.org/10.1145/3811308
[project]: https://jiyewise.github.io/projects/MOCHI/
[repo]: https://github.com/jiyewise/MOCHI/tree/b993ccb4c5514269feaabb27c1705783575dcfb4
[method]: https://arxiv.org/html/2606.18243v1#S3
[repr]: https://arxiv.org/html/2606.18243v1#S3.SS1
[grasp]: https://arxiv.org/html/2606.18243v1#S3.SS2
[phase]: https://arxiv.org/html/2606.18243v1#S3.SS2.SSS1
[handopt]: https://arxiv.org/html/2606.18243v1#S3.SS2.SSS2
[fingers]: https://arxiv.org/html/2606.18243v1#S3.SS2.SSS3
[body]: https://arxiv.org/html/2606.18243v1#S3.SS3
[dno]: https://arxiv.org/html/2606.18243v1#S3.SS3.SSS2
[fig2]: https://arxiv.org/html/2606.18243v1#S2.F2
[fig18]: https://arxiv.org/html/2606.18243v1#S4.F18
[fig19]: https://arxiv.org/html/2606.18243v1#S4.F19
[setup]: https://arxiv.org/html/2606.18243v1#S4.SS1
[metrics]: https://arxiv.org/html/2606.18243v1#S4.SS1.SSS0.Px3
[data]: https://arxiv.org/html/2606.18243v1#S4.SS2
[omomo]: https://arxiv.org/html/2606.18243v1#S4.SS3
[keyframe]: https://arxiv.org/html/2606.18243v1#S4.SS5
[multi]: https://arxiv.org/html/2606.18243v1#S4.SS6
[single]: https://arxiv.org/html/2606.18243v1#S4.SS7
[abl]: https://arxiv.org/html/2606.18243v1#S4.SS8
[t1]: https://arxiv.org/html/2606.18243v1#S4.T1
[t2]: https://arxiv.org/html/2606.18243v1#S4.T2
[t4]: https://arxiv.org/html/2606.18243v1#S4.T4
[t5]: https://arxiv.org/html/2606.18243v1#S4.T5
[discussion]: https://arxiv.org/html/2606.18243v1#S5
[related]: https://arxiv.org/html/2606.18243v1#S2.SS2
