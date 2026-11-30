---
title: "[SIGGRAPH2026] TopoCap：怎样把单目视频里的运动交给一副新骨架"
description: "从四足角色与飞龙的重定向出发，拆解 TopoCap 的图条件自编码器、静止骨架注入、视频流匹配与解析逆运动学。对照五张原表，分清动作重建、未见拓扑上的视频恢复和跨角色迁移。"
pubDate: "2026-11-30T18:40:00+08:00"
badge: "Paper"
tags: ["TopoCap", "SIGGRAPH 2026", "单目动作捕捉", "视频到动画", "跨拓扑重定向", "角色动画", "Graph CVAE", "Flow Matching", "Mobjaverse", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />

<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[arXiv 英文全文 HTML（可翻译）][paper] · [同版本 PDF][pdf] · [官方代码][code] · [模型权重][weights] · [Mobjaverse 数据集][data]

<details class="paper-meta" open><summary>论文信息与阅读范围 · SIGGRAPH 2026</summary>

*TopoCap: Learning Topology-Agnostic Motion Priors for Monocular Video-to-Animation*，作者为 Cheng-Feng Pu、Jia-Peng Zhang、Meng-Hao Guo、Yan-Pei Cao、Shi-Min Hu。发表于 SIGGRAPH 2026 Conference Papers，ACM 记录为 12 页。本文依据 arXiv v1 正文、图 1–9、表 1–5 及作者仓库的公开配置解读。实验数值为论文报告，代码只作静态核对。[ACM 出版记录][acm] · [作者主页][author] · [arXiv 版本记录][abs]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

TopoCap 接收**单目视频和一副已经定义好的目标骨架**，输出能在这副骨架上播放的逐关节动画。它先学会把不同关节数的动作压成统一尺寸的连续表示，再从视频预测该表示，最后用目标骨架的各个关节把动作读出来。[框架图 3][fig3] · [任务定义][problem]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　人体动作捕捉可以依赖固定的人体模型，关节编号和身体部位一一对应。角色资产的范围大得多，从人、四足动物、昆虫到带活动部件的家具，其关节数量、分支和静止朝向都可能改变。[§1–3][paper]

**现有痛点**　即使两个模型都有一条腿，股骨和小腿在数组中的下标也可能不同。给同一个预测头补齐几列坐标，无法说明新长出来的关节接在哪里。只靠单目投影对齐又会留下深度歧义，图 9 的顶视图暴露了正面看不明显的折翼与肢体塌陷。[§4.1][problem] · [图 9][fig9]

**核心矛盾**　身体的连接方式离散而多变，动作却可能共享时序规律。例如下坠时先收缩、后展开，可以发生在形态差异很大的角色上。若既想复用这段动态，又想把旋转写入正确的父子坐标系，就需要分别表示“怎么动”和“哪副骨架来做”。[§4.2][overview] · [图 8][fig8]

**本文目标**　在测试时直接用单目视频和给定的骨架推断动画，包括训练没见过的骨架结构，省去为每个新角色重新训练或逐视频优化姿态的步骤。[§1、§4.1][paper]

**切入角度**　先拿已经带三维动画的资产学习一种可跨骨架解码的动作表示。这样，视频阶段只需预测统一形状的运动变量，输出究竟有两条腿、四条腿还是翅膀，可以在解码时交给目标骨架决定。[§4.2–4.3][overview]

**核心 idea**　编码时用固定数量的查询读取可变数量的关节；解码时反过来，让目标骨架的每个关节查询同一组动作向量。再把视频和目标骨架的静止状态同时交给流匹配模型，学习一条符合视觉证据的动作轨迹。[图 3][fig3] · [§4.4][flow]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

先从有三维真值的训练路径读图。骨架树和逐帧动作进入图条件变分自编码器（Graph CVAE），训练它压缩并还原动作。然后看视频路径：视觉编码器提供“画面怎样变化”，第一阶段的骨架编码器提供“角色能怎样动”。流匹配网络从噪声生成连续运动变量，复用第一阶段的解码器得到骨架动画。[原文图 3][fig3]

<figure class="reading-figure"><a href="/paper-notes/topocap/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/topocap/architecture.svg" alt="TopoCap 架构示意，包括图 CVAE 的训练、单目视频与目标骨架双条件、流匹配采样、全局姿态解码与父子坐标变换" loading="lazy" /></a><figcaption>据图 3 与 §4 重绘，点击放大。目标骨架出现两次：它先以静止状态参与视频推断，随后提供逐关节查询，把共享的动作变量还原为这副骨架的动画。</figcaption></figure>

### 关键设计

1. **骨架自身提供坐标系。** 用户给出每个关节的父节点，以及相对父节点的静止偏移和朝向。动作包含每帧关节相对静止状态的局部旋转，以及可随时间变化的三维平移偏移。后者允许卡通角色压缩、拉伸。沿骨架做正向运动学（FK）后，可以得到每一帧关节的全局位置和朝向。[§4.1][problem]

2. **沿骨架传信息，只压缩关节维度。** 每个关节先读取自己的运动与静止位置信息，图注意力首先只与父、子节点交换特征，多层后才影响更远的肢体。随后以固定数量的可学习查询 Q 读取所有关节特征 K、V，得到每帧长度一致的连续潜变量。论文保留时间分辨率，公开配置用 16 个查询、每个潜向量 32 维。因此 8 帧动作可写成 **8 × 16 × 32**，其中 16 不随角色的关节数改变。单个查询没有预先规定“左腿”或“尾巴”的名称。[§4.3.1–4.3.2、式 2][encode] · [作者配置][cfg]

3. **先估整副骨架在空间中的姿态，再求局部参数。** 解码时，骨架上的每个关节都用自己的结构特征查询动作变量。网络先预测所有关节的全局位置与朝向，再结合父节点的预测变换和静止变换，解析地算出局部旋转与偏移。这样祖先关节的微小旋转误差不必在逐级预测时一路放大。这里的逆运动学是坐标关系换算，目标中没有落脚点、地面反力或碰撞项。[§4.3.3、式 3][ik] · [§7 局限][limit]

4. **让视频条件与骨架条件说同一种表示语言。** 冻结的 DINOv3 将每帧转为图像块特征，缺失的观测帧使用可学习的占位特征。上下文网络在时间注意力与全局注意力间交替，汇集连续视觉线索。另一支把目标骨架摆在静止姿态，将局部旋转设为单位旋转、额外偏移设为零，通过已训练的 CVAE 编码器得到结构特征。以 Hunyuan3D 2.1 为基础的流匹配 Transformer 同时读取视觉和结构条件，逐步把随机噪声变成动作潜变量。模型从给定的骨架输入获知目标结构，系统无须从像素猜出骨架树。[§4.4][flow] · [公开生成函数][gen]

### 一个完整例子

图 8 展示了把四足角色的下坠动作迁移给飞龙。先看源视频能提供的信息：躯干何时倾斜、身体何时收缩，以及动作持续多久。视觉条件支持推断一串随时间变化的动作向量。按照 §6.1 的重定向实验，保留源动作表示，换入飞龙的骨架条件，让飞龙的关节查询读出新的局部动画。整个过程不需要手工写出“四足角色的某一关节等于飞龙的某一关节”的映射。[§6.1][retarget] · [原案例图 8][fig8]

这张图也说明了该怎么看结果。源视频能约束下坠的时机，却未给出飞龙翅膀应该转多少度。那部分由目标骨架和学到的先验补出。读者可以从演示判断动作是否协调；若要判断是否忠实还原一段指定翼尖轨迹，还需要相应的三维目标与误差测量。[图 8][fig8]

### 训练与推理

**数据。** Mobjaverse 从 Objaverse-XL 筛选出 5,006 种骨架拓扑、超过 200 万帧动画。管线保留 2–128 个关节的有效树，去掉循环或不连通结构，清理导出器多加的根节点、无蒙皮权重的末端节点和近乎静止的重复帧。作者还使用视觉语言模型筛掉静止或损坏的动画，再人工检查蒙皮撕裂等伪影。超过 200 万帧描述的是本数据集的规模。[§3、图 2][dataset] · [数据入口][data]

**监督与公开实现。** 第一阶段用已有骨架动画监督全局关节位置和朝向重建，配合时间正则与 KL 正则。第二阶段学习在视觉与骨架条件下生成第一阶段潜变量，测试时通过数值积分采样并解码。作者发布了两个阶段的权重和验证入口，仓库给出的推理门槛是至少 20 GB 显存。README 中约 20 小时指一张 A800 上的整套动作验证。所核对版本的流模型训练函数仍为占位实现，公开权重可用于验证，从头训练还缺这一段实现。[§4.3.4–4.4][flow] · [训练函数及采样器][implementation] · [仓库说明][code] · [模型权重][weights]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**有真实动作可编码时，表示能保留多少？** 表 1 是第一阶段重建。模型已看到输入骨架动画，然后经过潜空间再还原。MPJPE 衡量平均关节位置误差，MPJVE 衡量平均关节速度误差，均越小越好。斜线表示该方法在原表中不支持相应拓扑。[原表 1][t1]

| 方法 | HumanML3D 位置 ↓ | HumanML3D 速度 ↓ | AniMo4D 位置 ↓ | AniMo4D 速度 ↓ |
|---|---:|---:|---:|---:|
| MotionMillion | 10.48 | 8.64 | / | / |
| MoMask | 14.34 | 11.28 | / | / |
| MoMADiff | 9.32 | 5.17 | / | / |
| AniMo | / | / | 12.11 | 9.82 |
| **TopoCap** | **5.44** | **1.32** | **5.78** | **1.07** |

TopoCap 在相同重建协议下，Truebones Zoo 的位置/速度误差为 **6.88 / 3.74**，Mobjaverse 为 **20.53 / 8.78**。这两组是后面判断视频观测损失多少信息的参照。[原表 1][t1]

**只给视频与骨架，又能恢复多少？** 表 2 评测完整管线，Seen / Unseen 指目标骨架拓扑在训练时见过或没见过。双向 Chamfer 距离（CD）比较骨架点云的几何差异，旋转测地距离（GD）比较旋转误差，四项都越小越好。Puppeteer 和 GenZoo 按原表各列一次，原表未为这两者分别列出 Seen / Unseen。横线表示未报告。[原表 2][t2] · [指标定义][metrics]

| 数据集 | 方法与划分 | MPJPE ↓ | MPJVE ↓ | CD ↓ | GD ↓ |
|---|---|---:|---:|---:|---:|
| Truebones Zoo | Puppeteer | 227.21 | 87.85 | 0.095 | 0.622 |
| Truebones Zoo | GenZoo | — | — | 0.114 | — |
| Truebones Zoo | TopoCap · Seen | 52.05 | 12.05 | 0.049 | 0.289 |
| Truebones Zoo | TopoCap · Unseen | 62.54 | 8.67 | 0.057 | 0.529 |
| Mobjaverse | Puppeteer | 342.52 | 108.628 | 0.117 | 0.694 |
| Mobjaverse | GenZoo | — | — | 0.145 | — |
| Mobjaverse | TopoCap · Seen | 179.61 | 47.99 | 0.092 | 0.487 |
| Mobjaverse | TopoCap · Unseen | 192.04 | 51.76 | 0.102 | 0.463 |

### 消融实验

**第一阶段怎样解码。** 表 3 替换全局优先解码、移除时间注意力或移除速度相关损失。两套数据中，改为直接预测局部姿态带来的位置和速度误差增加都最大。表中最后一个消融沿用作者表 3 的命名；§4.3.4 对时间正则的表述为全局位置加速度损失。[原表 3][t3] · [训练目标][loss]

| 设置 | Truebones Zoo 位置 ↓ | Truebones Zoo 速度 ↓ | Mobjaverse 位置 ↓ | Mobjaverse 速度 ↓ |
|---|---:|---:|---:|---:|
| 去掉全局优先解码 | 10.32 | 8.45 | 33.74 | 14.62 |
| 去掉时间注意力 | 8.97 | 5.32 | 23.74 | 10.73 |
| 去掉速度损失项 | 7.18 | 4.11 | 22.03 | 9.14 |
| 完整模型 | **6.88** | **3.74** | **20.53** | **8.78** |

**每隔几帧看一张图。** 表 4 人为稀疏化视频条件。Truebones Zoo 从逐帧可见改为每 4、8 帧看一次，MPJPE 依次为 **52.05 → 54.71 → 55.90**，MPJVE 为 **12.05 → 13.80 → 15.32**。Mobjaverse 对应的 MPJPE 为 **179.61 → 187.34 → 193.54**。先验可以填补部分缺帧，基于采样间隔的实验并未覆盖长时间遮挡或镜头切换。[原表 4][t4]

**流模型在哪个空间预测。** 表 5 对照 AnyTop 式关节空间基线。Mobjaverse 未见拓扑上，原表标记的两种基线与完整模型结果如下。正文还讨论了静止骨架条件的作用，表中没有将所有因素独立交叉，因此这些数值更适合评价三种完整设置。[原表 5][t5]

| Mobjaverse · Unseen | MPJPE ↓ | MPJVE ↓ | CD ↓ | GD ↓ |
|---|---:|---:|---:|---:|
| 基线（w/o latent） | 357.67 | 69.76 | 0.171 | 0.819 |
| 基线（w/ latent） | 198.77 | **49.92** | **0.096** | 0.514 |
| TopoCap | **192.04** | 51.76 | 0.102 | **0.463** |

### 关键发现

1. **“动作压得好”与“视频读得准”之间还有很大距离。** 在 Mobjaverse，第一阶段重建 MPJPE 为 20.53，而完整视频推断在 Seen / Unseen 上为 179.61 / 192.04。表 1 和表 2 输入协议不同，这些数值揭示两类任务难度的差别，不能把差值当作某一模块的独立误差。[原表 1][t1] · [原表 2][t2]
2. **未见结构会影响不同类型的误差。** Truebones Zoo 的 Seen 到 Unseen，位置误差由 52.05 升至 62.54，旋转误差从 0.289 升至 0.529，同时速度误差有所下降。仅凭“支持新拓扑”或单个位置数字，容易漏掉旋转的退化。[原表 2][t2]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **压缩哪个维度，是这里最关键的选择。** 每帧从可变数量的关节压到固定数量的动作槽，却沿用输入时间轴。由此换骨架不会改变流模型的输出宽度，也保留了快速动作变化的时间位置。共享槽可以承载运动相似性，但论文没有为每个槽标定独立、可编辑的动作语义。[§4.3.2][compress]
- **给静止骨架也编码一次。** 将“零动作的目标骨架”送入已经学会动作表示的编码器，模型拿到的结构条件与所要预测的动作处于同一套表示中。这个步骤解释了为什么从同一段视觉证据出发，换骨架可能改变推断与最终解码。[§4.4.1][flow]
- **比较跨拓扑的方法需要两套证据。** “新骨架上，能否还原这个角色自己做过的动作”可以用三维真值评分；“把一个角色的动作演给另一种身体看”通常没有唯一的关节级答案。TopoCap 对前者给出表 2，对后者展示图 8，读二者时要保留这个区别。[表 2][t2] · [图 8][fig8]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

**骨架必须事先存在。** 方法需要父节点索引与静止姿态，若要驱动表面网格，还要有绑定关系。Mobjaverse 的筛选范围是 2–128 个关节的连通树。极罕见结构、视频质量下降和真实画面域差会增加恢复误差，图 6 给出了失败样例。[数据筛选][dataset] · [作者局限与失败例][fail]

**相机空间动作与场景里的运动是两层任务。** TopoCap 主要恢复相机坐标中的角色姿态，未显式建模世界轨迹、地面接触及碰撞。解析 IK 能让输出转换成骨架的局部参数，但它无法据此保证脚不打滑、爪子正好接触某棵树，或不同视角下的世界位移准确。[§7 局限][limit]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **Puppeteer** 同样读视频并驱动绑定好的资产，它依靠光流和逐例优化。TopoCap 将多种骨架的先验放进离线训练的模型里。两者的输出可在新的顶视角查看，便于辨别前视投影中被遮住的三维误差。[原文对照与图 9][fig9]
- **AnyTop** 已研究任意拓扑的动作生成，TopoCap 将其关节空间思路用于表 5 的对照。若关心“表示选在哪里”，可以先看 AnyTop 的关节建模，再看 TopoCap 如何让视频模型改为预测固定长度运动变量。[AnyTop 站内解读](/blog/siggraph2025-anytop/) · [原表 5][t5]
- **CAST、JCA** 是站内另两条从视频恢复骨架动作的路线。CAST 进一步区分匹配骨架与跨骨架评测，JCA 研究动作、视频与相机的联合建模。把它们放在一起时，首先应核对是否给定首帧三维姿态、是否估计相机、以及跨骨架是否有参考动画。[CAST 解读](/blog/arxiv2026-cast/) · [JCA 解读](/blog/arxiv2026-jca/)

<span id="reading-8" class="reading-anchor"></span>

## 来源

- [ACM 正式出版记录][acm] · [作者研究主页][author] · [arXiv 全文 HTML][paper] · [PDF][pdf]
- [作者代码仓库][code] · [固定版本的 VAE 配置][cfg] · [公开流模型实现][implementation] · [预训练权重][weights] · [Mobjaverse 数据集][data]

</div>

[paper]: https://arxiv.org/html/2606.12153v1
[abs]: https://arxiv.org/abs/2606.12153
[pdf]: https://arxiv.org/pdf/2606.12153v1
[acm]: https://doi.org/10.1145/3799902.3811159
[author]: https://zjp-shadow.github.io/publications/topocap
[code]: https://github.com/czpcf/TopoCap
[weights]: https://huggingface.co/duckduckplz/TopoCap/tree/main/experiments
[data]: https://huggingface.co/datasets/duckduckplz/Mobjaverse
[cfg]: https://github.com/czpcf/TopoCap/blob/2e28f0b061f93a9c7c33ad9c6050d10bfaf2ae30/configs/model/frame_cvae_8_10_16_dim32_frame8_128.yaml
[implementation]: https://github.com/czpcf/TopoCap/blob/2e28f0b061f93a9c7c33ad9c6050d10bfaf2ae30/src/model/motion_diffusion.py#L209
[gen]: https://github.com/czpcf/TopoCap/blob/2e28f0b061f93a9c7c33ad9c6050d10bfaf2ae30/src/model/motion_diffusion.py#L229
[dataset]: https://arxiv.org/html/2606.12153v1#S3
[problem]: https://arxiv.org/html/2606.12153v1#S4.SS1
[overview]: https://arxiv.org/html/2606.12153v1#S4.SS2
[fig3]: https://arxiv.org/html/2606.12153v1#S4.F3
[encode]: https://arxiv.org/html/2606.12153v1#S4.SS3.SSS1
[compress]: https://arxiv.org/html/2606.12153v1#S4.SS3.SSS2
[ik]: https://arxiv.org/html/2606.12153v1#S4.SS3.SSS3
[loss]: https://arxiv.org/html/2606.12153v1#S4.SS3.SSS4
[flow]: https://arxiv.org/html/2606.12153v1#S4.SS4
[metrics]: https://arxiv.org/html/2606.12153v1#S5.SS1
[t1]: https://arxiv.org/html/2606.12153v1#S5.T1
[t2]: https://arxiv.org/html/2606.12153v1#S5.T2
[t3]: https://arxiv.org/html/2606.12153v1#S5.T3
[t4]: https://arxiv.org/html/2606.12153v1#S5.T4
[t5]: https://arxiv.org/html/2606.12153v1#S5.T5
[retarget]: https://arxiv.org/html/2606.12153v1#S6.SS1
[fig8]: https://arxiv.org/html/2606.12153v1#S7.F8
[fail]: https://arxiv.org/html/2606.12153v1#S6.F6
[fig9]: https://arxiv.org/html/2606.12153v1#S7.F9
[limit]: https://arxiv.org/html/2606.12153v1#S7
