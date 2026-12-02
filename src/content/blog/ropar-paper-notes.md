---
title: "[ACMMM2026] RoPAR：镜头只拍到鼓手的上半身，这段视频能教会动作模型什么？"
description: "解读 Learning Text-to-Motion from Partially Observed Web Motions via Part-Aware Masked Modeling。沿打鼓的例子拆开部位置信度、两种遮盖和文本生成路径，用 K700-M 的同数据对照检验哪些视频监督真正有效。"
pubDate: "2026-12-02T18:31:00+08:00"
badge: "Paper"
tags: ["RoPAR", "ACM MM 2026", "文本生成动作", "网络视频", "部分观测", "身体部位", "掩码建模", "潜空间扩散", "K700-M", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />

<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**全文阅读**　[可翻译的 arXiv v2 HTML][paper] · [v2 PDF][pdf] · [ACM 会议记录][doi] · [作者项目页][project]

<details class="paper-meta"><summary>论文信息与版本 · ACM Multimedia 2026</summary>

会议论文题名为 *Learning Text-to-Motion from Partially Observed Web Motions via Part-Aware Masked Modeling*，作者为 Boyuan Li、Sipeng Zheng、Bin Cao、Ruihua Song、Zongqing Lu。作者项目页和 arXiv v1 使用旧题名 *Robust Motion Generation using Part-level Reliable Data from Videos*。本篇按与正式题名一致的 arXiv v2 全文整理，数值来自该版 K700-M 表 1–3。项目页的 Code 链接在本次核查时未打开公开仓库，K700-M 按钮也未提供下载地址，本次没有复跑训练。[会议记录][doi] · [v2 正文][paper] · [早期稿][v1] · [作者项目页][project]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**镜头裁掉鼓手双腿时，RoPAR 仍用画面内的手臂学习打鼓，把看不见的腿从该片段的直接训练目标中剔除。** 它在大量视频上组合这些局部观察，学出文本条件的全身动作分布。生成时只需文字，模型自己填满整段动作的五个部位；生成的腿部姿态是与提示相容的一种解，原视频裁掉的区域也无法用来验证这双腿当时具体怎么动。[方法图][framework] · [推理过程][inference]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　互联网视频覆盖了动捕棚难以穷尽的动作。人体运动恢复模型可以为每段视频估计完整的三维骨架，视觉语言模型可以为片段生成文字，二者合成了可用于训练文本到动作模型的样本。[数据集与处理][setup]

**现有痛点**　估计器即使看不到脚也会给出脚的位置。作者对 Kinetics-700 的初步统计显示，只有约 24% 的帧能看清全身。一段上半身特写仍然提供了精细的手臂运动，把整段丢弃会损失这些监督。[原图 1][fig1]

**核心矛盾**　模型希望保住稀有动作和视角，又需要可信的三维目标。只用“视频是否完整”这个标签，无法表达同一帧里右臂清楚、左腿被挡住的情形。[两种数据策略][policy]

**本文目标**　继续用普通文本生成完整的单人三维运动，同时允许训练集里的任意一个部位在某些时刻缺少可信的三维答案。[推理设置][inference]

**切入角度**　把可用性从整段视频细分到“哪一帧、哪个身体部位”。原始画面负责给估计值标明可信度，后续训练根据这个标记决定哪些位置参与损失。[部位可见性][visibility]

**核心 idea**　先对各部位学习连续潜变量，再训练模型从文字和周围可信部位预测被遮住的位置。训练中同时存在“真的没看清”和“看清了但人为盖住”两种缺失，只有后者带有可供比对的答案。[遮盖规则与公式 3–5][generation]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

同一段 Kinetics-700 视频经 WHAM 得到三维伪标签，经 ViTPose 得到二维关节置信度，经 Gemini 得到片段级文字。RoPAR 把前两类信息配准到五个身体部位，用共享的部位 VAE 建立连续潜空间。文本条件 Transformer 先生成粗潜变量网格，扩散头再细化，最后解码成全身动作。[原图 3][framework] · [数据流水线][setup]

<figure class="reading-figure"><a href="/paper-notes/ropar/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/ropar/architecture.svg" loading="lazy" alt="RoPAR 训练和推理流程。WHAM 恢复三维运动、ViTPose 评估每个部位的可信度、Gemini 产生文本。训练区分真正不可见和人为遮住的可信位置；推理从全遮盖网格迭代生成，经扩散和 VAE 解码得到全身运动。" /></a><figcaption>根据 arXiv v2 图 3、公式 1–7 重绘，点击可放大。绿色、黄色、灰色对应三类训练位置。后两类都使用同一个掩码输入，但只有黄色位置有可信的直接预测目标。</figcaption></figure>

### 关键设计

1. **逐帧决定哪些部位能当老师。** 五个部位分别是躯干、左臂、右臂、左腿和右腿。计算该帧某部位所含关节的二维置信度平均值，高于验证集校准的阈值就标为可信。阈值开关代表画面对这一估计的支持程度；三维训练值仍来自 WHAM。比如正对相机伸手时，二维点即使容易定位，手究竟向前伸出多远仍有深度歧义。[可信度定义][visibility] · [阈值设置][setup]
2. **一个部位在一个时刻对应一个连续向量。** 输入含局部关节位置、旋转、速度，各部位还带有根节点的水平线速度和角速度。共享编码器和解码器在不同部位间复用。若序列有 N 个时间位置，它在建模上形成 N × 5 的部位网格。部位 VAE 的重建和 KL 项仅在可信位置计算，使不清楚的腿不会把这个片段的腿部估计写进潜空间监督。[部位表示与损失][pvae]
3. **遮盖输入与监督输出分开控制。** 不可信部位一律替成掩码。作者再随机遮住一部分可信部位，训练 Transformer 恢复这些潜变量。举个算例：若网格的 20% 原本不可信，希望总遮盖达到 60%，还要随机遮住其余可信位置的一半，即 20% + 80% × 50% = 60%。若原有的缺失已经足够多，就不再额外遮盖；找不到任何可信位置的片段不贡献该项预测损失。[公式 3–5][generation]
4. **推理时逐轮填满，再生成连续动作。** 只输入文本，从全部位置皆为掩码的网格开始；每轮先接受模型最有把握的一部分预测，把它们作为下一轮上下文。待粗网格填满，轻量潜空间扩散头在其条件下细化运动，最后由共享 P-VAE 解码。文中没有把五个部位分别绑定到五条独立用户指令。[推理过程][inference] · [扩散头][generation]

### 走一遍例子：只拍到上半身的鼓手

假设训练画面中能看清右臂，但无法看清右腿。WHAM 给两者都输出三维轨迹。若训练时随机遮去可信的右臂，模型可以从“坐着打鼓”、躯干和另一只手的动作推测右臂，并用该帧右臂估计值检验预测。被挡住的右腿也以掩码输入，但把它补成另一种姿势不会触发这一位置的直接预测损失。其他拍全腿的片段才会给腿部提供正面监督。推理时写入同样一句话，网络用整个训练集学到的规律生成手和腿。原文定性对照也使用了打鼓、喷罐和举重等动作。[可见性引导训练][generation] · [原图 4][examples]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验：保留不完整视频，还是整段剔除？

K700-M 有 **198,627** 段三维运动，超过 70% 的序列含至少一个未被画面充分观察的部位。作者比较两种训练池：Keep-All 保留约 20 万条，Discard 抛弃存在身体部位不可见的片段后只剩约 5 万条。同一列内，方法使用相同样本、文字、数据划分与重新训练的 K700-M 评估器；普通全身基线和 RoPAR 对不可信标签的使用方式不同。FID 衡量动作特征分布的距离，R@1 衡量文字和动作检索的首位命中率。[实验设置][setup] · [原表 1][t1]

| 方法 | Keep-All FID ↓ | Keep-All R@1 ↑ | Discard FID ↓ | Discard R@1 ↑ |
|---|---:|---:|---:|---:|
| MDM | 37.812 | 0.487 | 35.274 | 0.481 |
| MotionGPT | 30.954 | 0.525 | 31.406 | 0.519 |
| MoMask | 24.334 | 0.585 | 25.118 | 0.582 |
| MotionStreamer | 25.231 | 0.591 | 25.964 | 0.599 |
| **RoPAR** | **19.682** | **0.711** | **21.384** | **0.683** |

在 Keep-All 条件下，RoPAR 相对 FID 最好的基线 MoMask 下降 **19.1%**；相对检索最好的 MotionStreamer，R@1 从 0.591 升至 0.711，增加 **12.0 个百分点**。再看 RoPAR 自身：保留不完整片段比只用完整片段的 FID 低 1.702，这一对照直接说明那些被剔除的视频里确有能利用的信息。[原表 1][t1]

### 分部位就够了吗？

| 模型与监督（K700-M Keep-All） | FID ↓ | R@1 ↑ | R@3 ↑ |
|---|---:|---:|---:|
| ParCo + 可信部位监督 | 23.914 | 0.641 | 0.854 |
| FineMoGen + 可信部位监督 | 21.876 | 0.669 | 0.874 |
| RoPAR，不筛选可信监督 | 32.418 | 0.558 | 0.767 |
| **RoPAR，完整设置** | **19.682** | **0.711** | **0.891** |

作者给已有部位模型施加同样的监督筛选，又反过来对 RoPAR 撤掉筛选。后一个实验中，架构仍然按部位建模，FID 却从 19.682 升至 32.418。它比单独展示新模型优于整身模型更能区分“可以分别表示身体部位”和“训练时真正排除了错误参照”这两项作用。[原表 2][t2]

### 消融实验

| P-VAE 重建设置 | 重建 FID ↓ | MPJPE ↓ |
|---|---:|---:|
| 完整的共享部位 P-VAE | **0.21** | **6.95** |
| 去掉部位划分 | 1.86 | 19.83 |
| 去掉部位间参数共享 | 0.89 | 9.82 |

| 文本生成设置 | 生成 FID ↓ | R@1 ↑ |
|---|---:|---:|
| 完整 RoPAR | **19.68** | **0.71** |
| 去掉部位划分 | 21.36 | 0.58 |
| 去掉扩散头 | 71.92 | 0.41 |

上表问“已知动作，经编码和解码能还原多少”，下表问“从文字出发能生成什么”。在文中训练设置下，去掉扩散头造成最大的生成质量损失；这支持保留潜变量细化阶段。MPJPE 是关节位置误差，不能从这张消融表直接推算在新场景中敲中鼓面或脚不滑动的概率。[原表 3][t3]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **训练中的“没有答案”有两种来源。** 刻意遮住可信右手，是在制造一道有答案的练习题；相机原本没拍到右手，则意味着这一次没有可信答案。输入上可以复用同一种掩码，损失函数必须能区分二者。这一原则也适用于从带遮挡的手势视频学习动作。[公式 4–5][generation]
- **比较数据规模时，要把来源池和实际保留量写开。** 作者从 2.5 万到 20 万条源视频比较过滤和保留策略。对于 Discard，同一个“源池规模”对应更少的可用训练片段。原图 5 和表 1 配合阅读，才能分清模型受益于更多姿势，还是受益于避免错误标签。[规模对照图][scaling]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **可见性估计左右着监督质量。** 部位平均置信度可能掩盖末端个别关节的错误；误判为不可见会丢掉好数据，误判为可见则重新引入伪标签噪声。更换姿态估计器或拍摄领域可能需要重新校准阈值。论文明确将主要研究范围限定在单人运动。[作者讨论][limits]
- **成功补全的前提是训练集中有互补观察。** 如果某类手势永远只拍上身，训练数据无法告诉模型这类手势惯常配什么步法。即使全身动作生成得合理，也只能从物理约束、接触标注或多机位观测继续验证其准确性。[补全的前提][generation] · [定性案例][examples]
- **K700-M 数字应按本域评测读取。** 训练和测试所依赖的骨架来源是视频恢复，描述则由模型生成。K700-M 的共同评估器能支持同协议横向比较；不同数据集的 FID 不能直接互换。对多人互动或相机剧烈运动，本文没有同等级的验证。[实验设置][setup] · [局限][limits]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **MoVT 也使用网络视频。** MoVT 把视频二维动作接入 2D/3D 码本对齐，给文本生成器增加训练样本；RoPAR 仍以三维恢复值为监督，但控制其在每个部位、每个时刻有没有资格参与损失。两种方法回答的是视频能够提供哪一种训练信号。[站内 MoVT 解读](/blog/acmmm2026-movt/) · [RoPAR 原图 3][framework]
- **FineMoGen 是更接近的部位结构对照。** 作者实际为它加入可信部位筛选并在 K700-M 上重做了对比。它和 RoPAR 都能表达身体分区，却只有把筛选机制同潜空间学习、训练遮盖和细化联合考虑，才得到本表中的完整设置。[站内 FineMoGen 解读](/blog/neurips2023-finemogen/) · [原表 2][t2]
- **对可控手势的启发。** 倘若要学“右手指向屏幕左上角”，RoPAR 提供了处理被遮手臂监督的方法。要断言指向目标正确，还需要屏幕位置、目标坐标和解码动作的指向误差。这些是可在其数据策略上追加的测量，并非论文已有的空间控制实验。[输入输出定义][inference] · [评测设计][setup]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[ACM 正式出版记录][doi] · [可翻译的 arXiv v2 全文][paper] · [v2 PDF][pdf] · [作者项目、演示与旧题名][project]

</div>

[doi]: https://doi.org/10.1145/3767308.3835813
[paper]: https://arxiv.org/html/2512.12703v2
[pdf]: https://arxiv.org/pdf/2512.12703v2
[v1]: https://arxiv.org/html/2512.12703v1
[project]: https://boyuaner.github.io/ropar-main/
[fig1]: https://arxiv.org/html/2512.12703v2#S0.F1
[framework]: https://arxiv.org/html/2512.12703v2#S3.F3
[visibility]: https://arxiv.org/html/2512.12703v2#S3.SS1
[pvae]: https://arxiv.org/html/2512.12703v2#S3.SS2
[generation]: https://arxiv.org/html/2512.12703v2#S3.SS3
[inference]: https://arxiv.org/html/2512.12703v2#S3.SS4
[setup]: https://arxiv.org/html/2512.12703v2#S4.SS1
[policy]: https://arxiv.org/html/2512.12703v2#S4.SS2
[t1]: https://arxiv.org/html/2512.12703v2#S3.T1
[t2]: https://arxiv.org/html/2512.12703v2#S4.T2
[t3]: https://arxiv.org/html/2512.12703v2#S4.T3
[examples]: https://arxiv.org/html/2512.12703v2#S4.F4
[scaling]: https://arxiv.org/html/2512.12703v2#S4.F5
[limits]: https://arxiv.org/html/2512.12703v2#S5
