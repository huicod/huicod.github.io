---
title: "[ECCV2024] TRAM：镜头跟着滑板手走，怎样还原他在街上滑过的路线？"
description: "解读 TRAM 如何用背景估计米制相机轨迹，用 VIMO 恢复镜头中的人体，再将两者合成为世界坐标动作。对照 EMDB 实验、双掩膜与时序消融，说明 1.4% 根轨迹误差的含义。"
pubDate: "2026-12-02T21:11:00+08:00"
badge: "Paper"
tags: ["TRAM", "ECCV 2024", "VIMO", "从视频恢复人体运动", "世界坐标", "单目 SLAM", "人体轨迹", "SMPL", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**读原文，看轨迹**　[可翻译的 arXiv HTML 全文][html] · [ECCV 正式 PDF][pdf] · [作者补充材料][supp] · [直接播放演示][demo]

<details class="paper-meta"><summary>论文信息与阅读范围 · ECCV 2024</summary>

*TRAM: Global Trajectory and Motion of 3D Humans from in-the-wild Videos*。作者为 Yufu Wang、Ziyun Wang、Lingjie Liu、Kostas Daniilidis，来自宾夕法尼亚大学和 Archimedes, Athena RC。发表于 ECCV 2024，第 467–487 页。正文与表格按会议版和 arXiv v2 核对，另查补充实验和作者公开代码。文中数值为作者报告，未在本机运行模型。[会议记录][venue] · [出版信息][doi] · [作者实现][code]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**镜头和滑板手并排前进，滑板手可以一直留在画面中央，却已经沿街滑出了几米。TRAM 先看背景，估计镜头走了多远、转向哪里，再看人，估计每一帧人体相对镜头的位置和姿态，把两者合起来还原人在街上的路线。** 在原文图 6 左下角，先看单帧里屈膝的姿势，再看换个视角展开的一串人体。前者回答“身体怎么摆”，后者才能回答“人去了哪里”。[原文图 6][fig6] · [作者视频][demo]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　从一帧图像恢复三维人体，已经能给出关节旋转、体形以及人相对镜头的位置。但若镜头一路跟拍，每一帧的坐标原点也在移动。直接连起这些结果，得不到人相对街道的轨迹。[引言][intro]

**现有痛点**　单目 SLAM 可以利用静态背景的跨帧对应估计相机运动。当前景大半被移动的人占据时，人体像素会误导相机估计。即使轨迹形状正确，单目几何本身也无法区分“移动一米”和“整个场景放大两倍，相机移动两米”。[双掩膜][mask] · [尺度估计][scale]

**核心矛盾**　关节姿态相近时，人的实际位移可能相差很大。同一个屈膝姿势可以站在原地，也可以踩着滑板前进。仅靠人体姿态推路程需要很强的运动先验；画面里能帮助区分这两种情况的路面、建筑，却通常被人体裁剪框丢掉了。[引言][intro] · [滑板与楼梯对照][fig6]

**本文目标**　输入一段单目视频，恢复相机和人体在同一米制坐标系里的运动，并保留逐帧的全身姿态与体形。这样既能从镜头视角检查人体是否贴合画面，也能从侧面或俯视角检查其路线。[原文图 1][fig1] · [相机与人体轨迹演示][emdbvideo]

**切入角度**　对同一个人做两种相反而互补的处理。估相机时屏蔽他，让背景解释镜头运动；估人体时沿着他的人物框，看连续多帧中的姿势。背景和人物各自提供它们最擅长约束的量。[方法总图][fig2]

**核心 idea**　把背景重建的相对深度和预训练深度模型给出的米制深度对齐，为整段相机轨迹估出一个比例尺。再用 VIMO 将单帧人体回归器扩展成视频模型。两条支路最终通过逐帧的坐标变换连接，无需根据步态猜测人滑了多远。[尺度求解][scale] · [VIMO][vimo]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

左路读整幅视频，输出每帧相机在世界坐标中的旋转 **R** 与米制位置 **t**。右路读连续的人物裁剪，输出 SMPL 人体，包括根相对相机的朝向与平移、23 个身体关节的相对旋转和 10 维体形。给定相机系中的一点 **p**，同一点在世界系中就是 **R × p + t**。对根的位置和朝向做相应变换，四肢保留相对父关节的姿态，就能还原沿轨迹运动的整个人。[原文 §3][method] · [公开实现中的坐标变换][worldcode]

<figure class="reading-figure"><a href="/paper-notes/tram/architecture.svg" target="_blank" rel="noopener"><img loading="lazy" src="/paper-notes/tram/architecture.svg" alt="TRAM 中文架构图。同一段跟拍视频分流，左边屏蔽动态人体、估计相机并用关键帧深度定标，右边在图像特征和人体旋转上分别加入时间信息，两路合成为世界坐标中的人体轨迹。" /></a><figcaption>依据原文图 2、3 及补充图 9 重绘。先读左侧“米从哪里来”，再读右侧“姿势从哪里来”。底部的坐标合成发生在每一帧。点击可放大。</figcaption></figure>

**一个可以手算的跟拍例子。** 假设相机没有转动，向右平移 4 米，滑板手在开头和结尾都位于镜头正前方 5 米。他的相机系位置两次都是（0, 0, 5）；世界系位置则从（0, 0, 5）变成（4, 0, 5）。如果相机同时转弯，还要先用当帧旋转把“镜头正前方”换成世界方向。这里的数字用于说明坐标关系，论文的误差统计见下文。[方法总览][fig2]

### 关键设计

1. **人体要遮两次。** 论文用 YOLOv7 的检测框提示 SAM 得到人体掩膜。第一次把输入图像中的人体区域置零，避免大幅运动的前景干扰光流特征。第二次把对应区域的光流置信度置零，使这些点在稠密束调整（DBA）中没有投票权。DBA 联合调整相机位姿和场景深度，使背景点的重投影与观测到的跨帧位移尽量吻合。只在图像上盖一块黑色，并不会自动让后续优化忽略那块区域。[原文 §3.2、式 1][mask]
2. **用深度估计一把尺，不让每帧各用一把尺。** 对每个关键帧，DROID-SLAM 给出相对深度，ZoeDepth 独立给出以米为单位的深度预测。作者在有效背景区域排除过远、不可靠的像素，用鲁棒损失求一个乘数，让两组深度尽量吻合；再取各关键帧乘数的中位数，统一换算整条相机轨迹的平移。天空深度估错一块、个别关键帧算错，都不至于直接决定整段尺度。但如果大多数关键帧都有同方向偏差，中位数也修不回来。[原文 §3.3、式 2][scale] · [关键帧尺度分布，图 4][fig4]
3. **VIMO 在两个位置读时间。** 底座是逐帧的 HMR2.0，冻结 ViT-H 图像编码器。第一套时序 Transformer 在裁剪图相同空间位置的 patch 特征之间沿时间做注意力，然后由解码器回归人体。第二套时序 Transformer 直接读预测出来的 SMPL 旋转序列，包括关节旋转和根朝向，以相邻帧修正单帧姿势抖动。前者还能查看邻帧里的视觉证据，后者看到的是有明确关节含义的动作表示。两套模块各有 6 层，每层 4 个注意力头，内部维度分别为 512 和 384。[主文图 3][fig3] · [补充图 9][supp3]
4. **训练姿势时，明确哪些信号来自视频。** 作者用二维关节、三维关节、SMPL 参数和网格顶点监督 VIMO，更新两个时序模块及原有解码器。训练抽取 16 帧片段，批量 24，运行 10 万次迭代；约 16.5% 采自 3DPW、16.5% 采自 Human3.6M、67% 采自合成数据 BEDLAM。这部分确实学习了人体运动规律；独立于步态先验求解的是**相机尺度与全局位移的参照**。[训练目标与协议][exp] · [补充训练细节][supp4]

**公开代码怎样使用这两条路径？** 演示先保存相机结果和各人物轨迹的相机系人体参数，最后才将关节与网格变换到世界系。普通视频入口可试选焦距，固定机位可跳过移动相机求解；EMDB 评测脚本直接读取数据集内参。当前仓库还在首帧估计相机俯仰与滚转，使显示方向与重力对齐。作者将重力与地面显示更新记在 2025 年 2 月，读 ECCV 2024 的原始成绩时应采用论文的设置。[相机估计代码][camcode] · [EMDB 内参][intrinsics] · [重力对齐][gravity] · [更新记录][code]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 人在世界里走对了吗？

EMDB 的第 2 子集有 25 段同时具备相机和人体轨迹真值的视频。表中 PA-MPJPE 对齐人体后计算关节误差。WA-100 和 W-100 都在 100 帧内评估世界关节，前者对齐整段，后者只对齐开头两帧，因此后续漂移更容易暴露。RTE 把整条根轨迹作刚体对齐、固定尺度，逐帧根位置误差以真实累计路程归一。ERVE 衡量人体自身坐标中的根速度误差。均为越低越好。[指标定义][exp] · [原表 3][t3] · [RTE 代码][rte]

| 原表 3 · EMDB 2 | PA-MPJPE（mm） | WA-100（mm） | W-100（mm） | RTE（%） | ERVE（mm/帧） |
|---|---:|---:|---:|---:|---:|
| TRACE | 58.0 | 529.0 | 1702.3 | 17.7 | 370.7 |
| GLAMR | 56.0 | 280.8 | 726.6 | 11.4 | 18.0 |
| SLAHMR | 61.5 | 326.9 | 776.1 | 10.2 | 19.7 |
| WHAM（使用 DROID） | 38.2 | 133.3 | 343.9 | 4.6 | 14.7 |
| TRAM | **38.1** | **76.4** | **222.4** | **1.4** | **10.3** |

WHAM 与 TRAM 的对齐姿态误差只差 **0.1 mm**，只对齐开头两帧时，世界关节误差却差 **121.5 mm**。论文和项目页将根轨迹误差的相对降幅概括为 **60%**；直接按表中公布的 **4.6% → 1.4%** 计算，下降 **3.2 个百分点**，相对下降约 **69.6%**。1.4% 评价沿途各帧的位置，不宜解释成“走到终点时只偏了路程的 1.4%”。另外，图 6 的 WHAM 可视化使用真值陀螺仪，和上表的 DROID 版本有别。[原表 3][t3] · [图 6 图注][fig6] · [项目摘要][project]

### 消融一：相机误差来自跟错了人，还是把路程换算错了？

下表合列原表 1、2 的 DROID 系列。短、中、长按轨迹路程分组，分界约 20 米和 60 米。上四行 **ATE** 允许用轨迹真值对齐尺度，主要看路线形状；下两行 **ATE-S** 使用模型自己估出的尺度。数值均为相机位置误差，单位米。[原表 1][t1] · [原表 2][t2]

| 设置 | 评测 | 短，5 段 | 中，10 段 | 长，10 段 | 平均 |
|---|---|---:|---:|---:|---:|
| 原始 DROID-SLAM | ATE | 0.40 | 2.55 | 3.31 | 2.42 |
| 只遮输入图像 | ATE | 0.36 | 0.63 | 2.74 | 1.42 |
| 只遮 DBA 置信度 | ATE | 0.45 | 0.42 | 1.63 | 0.91 |
| 两处都遮 | ATE | 0.32 | 0.20 | 0.44 | **0.32** |
| 双掩膜，ZoeDepth 直接作 RGB-D 的深度输入 | ATE-S | **0.33** | 2.29 | 5.27 | 3.09 |
| 双掩膜，先做 SLAM 再估统一尺度 | ATE-S | 0.48 | **0.62** | **0.78** | **0.66** |

两处都遮时，长轨迹 ATE 从 **3.31 米降至 0.44 米**。在需要自己估尺度的条件下，直接送入单帧深度对短路线有利，但到了长路线，误差达到 **5.27 米**；统一定标后是 **0.78 米**。作者还尝试用 SMPL 人体的渲染深度校正 ZoeDepth，平均 ATE-S 从 **0.66 米**变为 **0.78 米**（仅校正偏移）或 **0.79 米**（同时校正尺度与偏移）。人体身高若估偏，用它作尺会把误差传给整条路线。[尺度消融][t2] · [补充表 6][supp2]

### 消融二：VIMO 的两套时序模块学到同一种东西吗？

原表 5 使用相同数据微调过的 HMR2.0 作基线。下表选取关节位置误差 MPJPE（mm）与相对真值的加速度误差（m/s²）。3DPW 评 14 个关节，EMDB 第 1 子集评 24 个，各列越低越好。[原表 5][t5]

| 设置 | 3DPW 关节误差 | 3DPW 加速度误差 | EMDB 1 关节误差 | EMDB 1 加速度误差 |
|---|---:|---:|---:|---:|
| HMR2.0，同数据微调 | 63.2 | 14.8 | 82.7 | 20.5 |
| 只加图像特征时序注意力 | 59.5 | 8.9 | **74.1** | 11.6 |
| 只加姿态序列注意力 | 60.5 | **4.9** | 78.1 | 5.2 |
| VIMO，两者都加 | **59.3** | **4.9** | 74.4 | **4.9** |

只加图像特征模块，在 EMDB 1 上已经取得这里最低的关节误差；再加入姿态序列模块，加速度误差由 **11.6 降到 4.9**。两者配合的收益是维持逐帧精度的同时显著减轻抖动。横向比较也有取舍：在原表 4 的 3DPW 上，WHAM 的 MPJPE 更低（57.8 对 59.3 mm），VIMO 的加速度误差更低（4.9 对 6.6 m/s²）；会议版脚注标明 WHAM 使用了翻转评测。[原表 4][t4] · [正式版脚注，第 12 页][p12]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **把街道当成运动证据。** 在作者的滑板例子里，屈膝姿势能告诉模型身体如何保持平衡，却很难单独给出沿街速度。TRAM 保留相机看见的背景，用背景的跨帧变化约束镜头，再把人放回去。这也解释了为何它相对 WHAM 的收益主要出现在世界轨迹上。[图 5：俯视轨迹][fig5] · [图 6：滑板与楼梯][fig6]
- **先决定几何关系，再让深度提供尺度。** 从原表 2 看，同一个 ZoeDepth 模型，直接把逐帧预测作为深度观测，与只让它估整段尺度，会得到截然不同的长轨迹误差。一个单帧估计器可以提供有用的绝对量级，即使它的逐像素、逐帧深度还不足以充当真实深度相机。[原表 2][t2] · [补充中的成功与失败案例][supp]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **米制坐标仍然依赖观测条件。** 镜头焦距关系到相机估计和人体深度；极端焦距还会影响单目深度网络。普通视频试选焦距只是一个实用近似。若场景中可跟踪的静态背景太少，或关键帧都给出有偏的深度，失去尺度依据的问题仍然存在。[作者局限讨论][limitations] · [相机实现][camcode]
- **走对路线，不保证脚底踩实。** 相机和人体独立求解，最终通过坐标变换合成。本文没有利用真实场景表面和足底接触做最终联合优化，作者明确列出脚滑与穿透。展示用的地面可视化也不等于恢复了楼梯每一级的真实表面。用于角色动画时，根轨迹、足接触和地形贴合需要分别验证。[原文 §4.4][limitations] · [展示实现][worldcode]
- **论文验证的是已有视频的重建。** 尺度取整段关键帧的统计量，常规演示还在 16 帧窗口内选取中间位置的人体预测。用于直播时，未来帧可用性和延迟都会改变；论文没有给出仅依赖已到达帧时的同等精度。[尺度估计][scale] · [滑窗推理代码][window]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **和 WHAM 一起读，先比较轨迹再比较姿势。** 看原文图 5 的弯线路线以及图 6 的楼梯和滑板。WHAM 用学习到的人体运动规律辅助推断世界位移；TRAM 将背景恢复的米制相机轨迹作为参照。两者在 EMDB 2 上的局部关节分数相近，差异主要在长距离、转向和非步行位移。[原表 3][t3] · [作者对照视频][emdbvideo]
- **GVHMR 从重力入手。** 它围绕重力视图坐标表达朝向并恢复人体位移；TRAM 的入口是用背景解决相机平移尺度。想知道“人物有没有站正”，先看竖直与朝向的定义；想知道“镜头跟着人走时，一米从哪里来”，TRAM 的尺度实验更直接。[站内 GVHMR 解读](/blog/siggraphasia2024-gvhmr/) · [TRAM 尺度实验][t2]
- **GEM 说明后续论文引用的“TRAM”可能只是其中一部分。** GEM 读取冻结的 TRAM 编码器作为视频条件，再与文字、音乐及运动条件共同生成动作。提取视频特征，与实际运行双掩膜 SLAM、恢复相机尺度、输出世界人体，是不同的运算。读到“使用 TRAM 特征”时，可以沿着下游的输入接口判断它究竟复用了哪一层。[站内 GEM 解读](/blog/iccv2025-gem/) · [TRAM 架构][fig2]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[arXiv HTML 全文][html] · [ECCV 会议记录][venue] · [正式 PDF][pdf] · [作者补充材料][supp] · [项目与演示][project] · [官方代码、模型和训练入口][code]。演示使用 SMPL 人体资产，按作者说明需另行注册取得；普通视频演示和 EMDB 基准评测各有独立入口。

</div>

[html]: https://arxiv.org/html/2403.17346v2
[venue]: https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/1796_ECCV_2024_paper.php
[doi]: https://doi.org/10.1007/978-3-031-73247-8_27
[pdf]: https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/01796.pdf
[p12]: https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/01796.pdf#page=12
[project]: https://yufu-wang.github.io/tram4d/
[demo]: https://yufu-wang.github.io/tram4d/files/demo_final.mp4
[emdbvideo]: https://yufu-wang.github.io/tram4d/files/demo_emdb.mp4
[supp]: https://yufu-wang.github.io/tram4d/files/tram_supp.pdf
[supp2]: https://yufu-wang.github.io/tram4d/files/tram_supp.pdf#page=2
[supp3]: https://yufu-wang.github.io/tram4d/files/tram_supp.pdf#page=3
[supp4]: https://yufu-wang.github.io/tram4d/files/tram_supp.pdf#page=4
[fig1]: https://arxiv.org/html/2403.17346v2#S0.F1
[intro]: https://arxiv.org/html/2403.17346v2#S1
[method]: https://arxiv.org/html/2403.17346v2#S3
[fig2]: https://arxiv.org/html/2403.17346v2#S3.F2
[fig3]: https://arxiv.org/html/2403.17346v2#S3.F3
[mask]: https://arxiv.org/html/2403.17346v2#S3.SS2
[scale]: https://arxiv.org/html/2403.17346v2#S3.SS3
[vimo]: https://arxiv.org/html/2403.17346v2#S3.SS4
[exp]: https://arxiv.org/html/2403.17346v2#S4
[fig4]: https://arxiv.org/html/2403.17346v2#S4.F4
[fig5]: https://arxiv.org/html/2403.17346v2#S4.F5
[fig6]: https://arxiv.org/html/2403.17346v2#S4.F6
[t1]: https://arxiv.org/html/2403.17346v2#S4.T1
[t2]: https://arxiv.org/html/2403.17346v2#S4.T2
[t3]: https://arxiv.org/html/2403.17346v2#S4.T3
[t4]: https://arxiv.org/html/2403.17346v2#S4.T4
[t5]: https://arxiv.org/html/2403.17346v2#S4.T5
[limitations]: https://arxiv.org/html/2403.17346v2#S4.SS4
[code]: https://github.com/yufu-wang/tram/tree/4861c112f3c148201326680a50c9199650da6088
[worldcode]: https://github.com/yufu-wang/tram/blob/4861c112f3c148201326680a50c9199650da6088/lib/pipeline/visualization.py#L34-L82
[camcode]: https://github.com/yufu-wang/tram/blob/4861c112f3c148201326680a50c9199650da6088/lib/camera/masked_droid_slam.py#L149-L184
[intrinsics]: https://github.com/yufu-wang/tram/blob/4861c112f3c148201326680a50c9199650da6088/scripts/emdb/run_cam.py#L112-L123
[gravity]: https://github.com/yufu-wang/tram/blob/4861c112f3c148201326680a50c9199650da6088/lib/camera/est_gravity.py#L8-L49
[rte]: https://github.com/yufu-wang/tram/blob/4861c112f3c148201326680a50c9199650da6088/lib/utils/eval_utils.py#L425-L443
[window]: https://github.com/yufu-wang/tram/blob/4861c112f3c148201326680a50c9199650da6088/lib/models/hmr_vimo.py#L190-L215
