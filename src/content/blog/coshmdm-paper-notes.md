---
title: "[TVCG2026] CoShMDM：换一组身形，双人拥抱时手臂还能贴对位置吗？"
description: "依据 14 页 IEEE 终稿，拆解双人体型、离线 PPO 去穿透、动作与接触双码本和扩散注意力，对照三张原表、40 人感知实验与实际代码。附可翻译的原文 HTML 阅读入口。"
pubDate: "2026-12-04T16:21:00+08:00"
badge: "Paper"
tags: ["CoShMDM", "IEEE TVCG 2026", "双人交互", "体型条件", "人体网格接触", "运动扩散", "向量量化", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的期刊全文 HTML（首次选择 IEEE PDF）][reader] · [IEEE 期刊 PDF][pdf] · [作者演示与原图][project] · [作者代码][repo]

<details class="paper-meta"><summary>论文信息与阅读范围 · IEEE TVCG 2026</summary>

*CoShMDM: Contact and Shape-Aware Latent Motion Diffusion Model for Human Interaction Generation*。作者为 Ali Asghar Manjotho、Tekie Tsegay Tewolde、Ramadhani Ally Duma 和 Zhendong Niu。2026 年 3 月 19 日在线发表，收录于 *IEEE Transactions on Visualization and Computer Graphics* 第 32 卷第 7 期，5911–5924 页。本篇依据 14 页期刊终稿，逐项核对了算法 1、图 1–6 和表 I–III。下文标出的 PDF 页码从论文首页算起，网格指标与代码接口分别按正文和对应仓库核查。[IEEE 记录][ieee] · [可翻译全文][reader] · [作者项目][project]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**一句“拥抱对方”，对身高相近的两个人和身高相差很大的两个人，意味着不同的肘部弯曲、前倾幅度和手掌落点。** CoShMDM 用两个码本分别表示“身体怎样动”和“两具身体哪些表面应该贴近”，再根据文字与两人的体型参数生成整段双人动作。[作者架构原图][fig] · [体型演示][project]

<figure class="reading-figure"><div style="display:flex;flex-wrap:wrap;gap:0.75rem"><video controls playsinline preload="metadata" style="flex:1 1 15rem;min-width:0;max-width:100%" aria-label="同一段拥抱提示，两位角色身高接近、体型不同"><source src="https://alimanjotho.github.io/coshmdm/videos-paper/1/1%20short-fat%20short-thin.mp4" type="video/mp4" /></video><video controls playsinline preload="metadata" style="flex:1 1 15rem;min-width:0;max-width:100%" aria-label="同一段拥抱提示，换成一高一矮的两个角色"><source src="https://alimanjotho.github.io/coshmdm/videos-paper/1/1%20tall-normal%20short-fat.mp4" type="video/mp4" /></video></div><figcaption>作者在同一条“靠近、拥抱、用右手轻拍，随后对方环抱腰部”的指令下更换两人的体型。分别播放，先对照第一人的肩与肘，再看第二人的手最后落在哪里。<a href="https://alimanjotho.github.io/coshmdm/">查看三组体型及拉手实验</a></figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　文本生成双人动作已经能让两个人按同一段描述同步行动。InterGen 以两个人的运动特征相互传递信息，InterMask 把两人的动作编码成离散 token，再协同补全。两类方法都能给出看得懂的动作，贴身交互对几何精度的要求却比并排走路高得多。[InterGen 作者项目][intergen] · [InterMask 作者项目][intermask]

**现有痛点**　抓住同伴前臂时，即便腕关节到了大致正确的位置，手掌也可能悬在皮肤外面，或穿进前臂。换一个肩更宽、手臂更粗的角色，原来尚可的骨架动作可能立刻暴露这个问题。[作者接触示意][contact] · [终稿图 5][p11]

**核心矛盾**　骨架描述关节从哪里移到哪里，拥抱与握手却发生在两具人体的表面。表面距离还受体型影响。只奖励两人分得开，可能连应有的接触也消失；只鼓励两人靠近，又可能让网格互相穿入。[接触示意][contact] · [几何对照表][ih]

**本文目标**　输入一段交互文字和两人的 SMPL 体型参数 βₐ、βᵦ，共同生成两人的运动序列，使动作语义、接触部位和体型尽可能一致。作者展示的条件包括同一拥抱指令换不同体型，也包括两人保持前臂接触并共同移动。[总体架构][fig] · [作者演示][project]

**切入角度**　把原始骨架放回人体网格上，先区分“表面靠近且方向合适”与“已经穿进对方身体”，再把这种区别提供给生成器学习。比起在成片上才检查穿模，这种做法还能在训练表示中保留哪些接触本来就应该发生。[法线与面片距离][contact] · [方法总图左半部][fig]

**核心 idea**　先用强化学习把同一段互动调整到不同体型，得到仍能贴合的训练样本；再用独立码本记录动作与接触。生成时，扩散网络在潜表示中同时恢复两者，接触–动作一致性模块（CMC）为注意力提供几何线索，最后由同一个动作解码器还原两人的动作。[正文图 1，PDF 第 3 页][p3] · [CMC 细图][cmc]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

**沿一次拥抱读图 1。** 训练分三阶段。I 把动捕中的两个人换成新的 SMPL 体型，用策略网络调整关节，得到穿透更少的动作及逐帧接触矩阵。II 让动作与接触各自量化，再从联合表示重建动作。III 学习根据一句文字和两组体型参数生成这样的联合表示。**实际生成新拥抱时，输入只有文字、甲乙各 10 维的体型参数；运行第三阶段和已冻结的动作解码器。** 新动作不需要一段参考拥抱，也不重新运行第一阶段的策略。[终稿图 1、§III-A/B][p3]

<figure class="reading-figure"><a href="/paper-notes/coshmdm/architecture.svg"><img loading="lazy" src="/paper-notes/coshmdm/architecture.svg" alt="CoShMDM 三阶段中文架构。训练前根据人体网格和 SDF，用 PPO 修正不同体型的互动；动作与接触分别编码和量化；生成时文字与两组体型驱动潜空间扩散，由冻结的解码器输出双人运动。" /></a><figcaption>依据期刊图 1、图 4 和正文重绘，点击放大。先找训练时接触标注从哪里来，再看生成时读入哪几个外部条件。<a href="https://alimanjotho.github.io/coshmdm/images-paper/fig-model.png">作者架构原图</a></figcaption></figure>

### 关键设计

1. **换体型后，用 PPO 纠正整段动作。** 同样的关节旋转放到更宽的肩膀上，原先落在背表面的手可能穿进身体。作者将每人的动作拟合到标准 SMPL 网格（6,890 个顶点、13,776 个三角面），再对同段互动采样不同体型。算法 1 用 KD 树找最近表面点，以有符号距离场（SDF）识别负距离的穿入顶点；策略网络读取几何和动作状态，给两个人输出小幅、有界的关节修正。PPO 的奖励是四项代价的加权负和：双向穿透、预期接触点分得过远、相邻时刻关节位移过大、偏离参考静息姿势。只顾把手推出对方的背会付出丢失接触的代价；只把两个人拉近又会增加穿透。作者给出的四个权重依次为 0.85、0.70、0.65、0.65，接触距离阈值为 5 cm。[算法 1、式 1–3][p5] · [训练配置][p8]

2. **接触矩阵给每对面片一个分数。** 对甲、乙各取一个三角面，计算面心间距离 d。式 4 在距离阈值外取 0，在阈值内使用高斯距离权重乘以两条单位法线点积的绝对值。距离相同时，平行或反向平行的面片会比垂直的面片得分高。这里有个容易误读的细节：正文用“法线相向”解释皮肤贴合，但公式中的绝对值使同向与反向都能得高分，穿透还要结合 SDF 判断。图 5 的 **0.68** 是把连续接触分数画出来的阈值，与模型使用的厘米距离是两件事。[式 4][p5] · [图 5 的图注][p11]

3. **编码时允许动作与接触相互查询，量化时各用自己的码本。** 对一段 L 帧互动，每帧的双人动作和由接触矩阵提取的特征进入两路 Transformer，并加入时间位置编码。动作分支以自己的表示做 query，从接触分支读取 key、value；接触分支也反向查询动作。量化后按“动作序列 → 分隔符 → 接触序列”拼接，解码出两人的动作。训练同时约束动作重建、接触矩阵重建以及量化前后表示的一致性，码本用指数移动平均和失活码字重置更新。两套码本各有 **1,024** 个码字；终稿跨 5918–5919 页将码字维度同时写为 256 和 512，不能据此确定唯一实现宽度。[§III-D，PDF 第 6 页][p6] · [实现细节第 8 页][p8] · [跨页续文][p9]

4. **从噪声生成联合表示，给低置信度片段重试机会。** 正文采用 BERT-Base Uncased 编码文字，两人的体型分别经 MLP，合成去噪条件。高斯噪声施加在量化后的潜表示上；接触密度还调节加噪系数与反向采样温度。作者同时训练模型恢复被随机遮蔽的序列位置，以及被专门遮蔽的接触 token，再按置信度遮住不确定位置重新预测。用拥抱举例，人物整体可能已经呈现环抱姿态，而手掌究竟要贴在哪个时段仍需细化。这是对机制的解释；论文未把触点作为用户逐帧指定的输入。[§III-E，PDF 第 7 页][p7]

5. **CMC 在注意力打分时加入几何关系。** 每帧的网格接触、两人的头/胸/骨盆朝向，以及含人体内、跨人体连边的关节图，分别提供特征。图 Transformer 编码关节关系，再与其他特征投影成动态偏置，结合接触密度，加到 self-attention 的 QK 分数后再做 softmax。对应的训练项约束接触分数跨帧变化、网格穿透以及关节相对关系；总损失还包括噪声预测与文字–动作对齐。这样可以让甲的手在一段时间内持续参考乙的肩背，但解码器并没有把手掌硬锁在一个顶点上。[图 4、式 5–6][p7] · [式 7–9 与训练目标][p8]

### 一个完整例子：甲拥抱乙，两人的身高差改变了什么？

页首两段视频使用同一句指令：甲靠近、拥抱并轻拍，随后乙环抱甲的腰。训练阶段可以让同一个动捕片段分别配上不同体型。甲变高时，甲手到乙肩背的距离会改变，策略要同时顾及原有的手–背接触与新的网格边界。生成时，甲乙两人的体型会和文字一起进入去噪器；双人动作可以随体型改变，源动捕与预先算好的接触矩阵都无需用户提供。回看视频时，可以分别观察“哪只手贴上了哪里”和“轻拍次数是否符合指令”。主表的 CSim 汇总几何接触，无法单独检验拍击次数。[不同体型的同指令演示][project] · [图 1 的训练与测试说明][p3] · [评测指标][p9]

### 论文配置与公开推理入口

终稿写明，生成时采用 **50 步 DDIM**，冻结的动作解码器将去噪后的联合潜表示还原为双人序列。正文把接触密度写入采样温度与注意力，却没有明确说明，在没有真实接触矩阵的纯文本推理中，首步的接触密度怎样初始化、后续每一步又怎样更新。从图 1 可确定的是：测试外部条件为文字和体型，第一阶段 PPO 仅用于训练数据扩充。[图 1][p3] · [扩散定义][p7] · [实现细节][p8]

公开演示和论文配置有一处可直接复查的差别。仓库文本分支加载 **CLIP ViT-L/14@336px** 的文本编码器，再接两层 Transformer；演示脚本读取文字和重复次数，将输出拆成两个人，取每人 22 个关节的三维位置来画动画。这个命令行入口没有两组体型参数，因而照着该脚本跑通，也不能据此确认重现了页首的换体型实验。作者提供了权重链接；这里核对了源码，未运行权重。[文本编码实现][code-text] · [双人去噪实现][code-denoise] · [演示脚本][code-demo] · [权重入口][weight]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 训练用了什么，比较如何对齐

InterHuman 有 **7,779** 段双人互动。每人的 22 个关节各用位置、速度和 6D 旋转描述。InterX 有 **11,388** 段，采用包括手、脸在内的 SMPL-X 表示，每人每段输入的形状为 N × 56 × 6。作者将动作统一重采样至 15 Hz，取 20–225 帧。论文说明基线在相同的增广数据与训练划分上重新训练，使用一致的预处理、采样率和评测协议；TEMOS、T2M、MDM 经改造后用于双人生成。每项评测重复 15 次，原表给出均值与 95% 置信区间。下表保留均值，完整区间可在原表查到。[期刊正文 §IV-A/B，5918–5920 页][p8] · [表 I][ih] · [表 II][ix]

训练分为防穿透策略、动作与接触 VQ-VAE、潜空间扩散三阶段。文本编码器使用 1.1 亿参数的 BERT-Base Uncased；扩散网络为 6 层、8 头、隐藏维 1024 的 Transformer。训练用余弦噪声日程、1000 个扩散时间步，推理用 DDIM 采样 50 步。作者报告训练 2000 个 epoch，批量大小 64，优化器 AdamW，峰值学习率 0.001；两张 32 GB V100 合计训练约 **74 小时的墙钟时间**。若两卡全程占用，对应约 148 GPU 小时，正文未分列三个阶段的耗时。[期刊正文 §IV-A，5918–5919 页][p8]

### 表 I、II 怎样区分文本、动作和接触

**先看握手这个例子。** R-Precision 看评测器能否由生成动作找回对应文字，FID 看一批生成动作与真实动作的特征分布有多接近。两个人摆出握手姿势时，手掌可能仍然穿在一起。为此作者另算 **MMPE**，用有符号距离场（SDF）测量跨帧平均网格穿透，并归一化到 0–1；**CSim** 则聚合两个人体网格面片上的接触矩阵分数，比较生成结果与真值的接触相似性。下表的“→”表示最接近真实数据行。MMPE 的数值没有厘米单位。[指标定义，期刊 5919 页][p9]

**表 I · InterHuman 测试集。** 三个 Top 值是文本匹配的 R-Precision；Div. 为 Diversity，MMod. 为相同提示下的多模态性。真实动作行带有原始网格中的穿透。[完整原表 I，含置信区间][ih]

| 方法 | Top-1 ↑ | Top-2 ↑ | Top-3 ↑ | FID ↓ | MM Dist. ↓ | Div. → | MMod. ↑ | MMPE ↓ | CSim ↑ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 真实动作 | 0.452 | 0.610 | 0.701 | 0.273 | 3.755 | 7.948 | — | 0.346 | 0.585 |
| TEMOS | 0.224 | 0.316 | 0.450 | 17.375 | 6.342 | 6.939 | 0.535 | 0.582 | 0.331 |
| T2M | 0.238 | 0.325 | 0.464 | 13.769 | 5.731 | 7.046 | 1.387 | 0.561 | 0.363 |
| MDM | 0.153 | 0.260 | 0.339 | 9.167 | 7.125 | 7.602 | 2.350 | 0.627 | 0.319 |
| ComMDM | 0.223 | 0.334 | 0.466 | 7.069 | 6.212 | 7.244 | 1.822 | 0.459 | 0.387 |
| InterGen | 0.371 | 0.515 | 0.624 | 5.918 | 5.108 | 7.387 | 2.141 | 0.425 | 0.407 |
| ReGenNet | 0.393 | 0.527 | 0.407 | 7.265 | 6.860 | 5.214 | 2.391 | 0.477 | 0.382 |
| MoMat-MoGen | 0.449 | 0.591 | 0.666 | 5.674 | 3.790 | 8.021 | 1.295 | 0.463 | 0.459 |
| InterMask | 0.449 | **0.599** | 0.683 | 5.154 | 3.790 | 7.944 | 1.737 | 0.401 | 0.481 |
| in2IN | 0.425 | 0.576 | 0.662 | 5.535 | 3.803 | 7.953 | 1.215 | 0.507 | 0.365 |
| FreeMotion | 0.326 | 0.462 | 0.544 | 6.740 | 3.848 | 7.828 | 1.226 | 0.448 | 0.466 |
| **CoShMDM** | **0.451** | 0.598 | **0.691** | **4.801** | **3.763** | **7.946** | **3.051** | **0.211** | **0.756** |

与 InterMask 比，Top-1 仅多 0.002，Top-2 还少 0.001；几何差异大得多，MMPE 从 **0.401 降至 0.211**，CSim 从 **0.481 升至 0.756**。图 5 的右手握手序列提供了具体读法：把两位角色是否伸出右手、两只手掌是否真的接触、接触时是否互穿分开看。作者用 0.68 给图中可视化接触分数设阈值。[原表 I][ih] · [期刊图 5，5921 页][p11]

**表 II · InterX 测试集。** 列的含义与上表一致。两套数据使用各自的评测分布，FID 应在各自表中与同一基线比较。[完整原表 II，含置信区间][ix]

| 方法 | Top-1 ↑ | Top-2 ↑ | Top-3 ↑ | FID ↓ | MM Dist. ↓ | Div. → | MMod. ↑ | MMPE ↓ | CSim ↑ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 真实动作 | 0.429 | 0.626 | 0.736 | 0.002 | 3.536 | 9.734 | — | 0.283 | 0.624 |
| TEMOS | 0.092 | 0.171 | 0.238 | 29.258 | 6.867 | 4.738 | 0.672 | 0.581 | 0.282 |
| T2M | 0.184 | 0.298 | 0.396 | 5.481 | 9.576 | 2.771 | 2.761 | 0.511 | 0.355 |
| MDM | 0.203 | 0.329 | 0.426 | 23.701 | 9.548 | 5.856 | 3.490 | 0.453 | 0.421 |
| ComMDM | 0.090 | 0.165 | 0.236 | 29.266 | 6.870 | 4.734 | 0.771 | 0.562 | 0.295 |
| InterGen | 0.207 | 0.335 | 0.429 | 5.207 | 9.580 | 7.788 | 3.686 | 0.401 | 0.438 |
| InterMask | 0.403 | 0.595 | 0.705 | 0.399 | 3.705 | 9.046 | 2.261 | 0.357 | 0.511 |
| **CoShMDM** | **0.411** | **0.610** | **0.718** | **0.013** | **3.628** | **9.488** | **3.917** | **0.184** | **0.783** |

**怎样核算文中的百分比？** 论文写穿透改善 19% 和 17.3%。按表中表现最好的基线 InterMask 重算，两个归一化 MMPE 的**绝对差**恰是 0.190 和 0.173；若以对应基线为分母，则**相对降幅**约为 47.4% 和 48.5%。接触相似度相对同一基线的绝对增量是 0.275 和 0.272；正文所写的 17.8% 和 33.2% 无法从这两对 CSim 均值直接得到。引用结果时写清基线与表值更准确。[期刊 §IV-B，5920 页][p10] · [原表 I][ih] · [原表 II][ix]

### 表 III · 哪个设计对接触最敏感

这组消融都在 InterHuman 上，表中的参照是使用两套独立码本的完整配置。以下保留各设置的全部三项指标。[消融原表 III，期刊 5922 页][ablate]

| 配置 | FID ↓ | MMPE ↓ | CSim ↑ |
|---|---:|---:|---:|
| 完整模型，独立码本 | **4.801** | **0.211** | **0.756** |
| 去掉防穿透策略 | 6.101 | 0.382 | 0.594 |
| 去掉朝向向量 | 5.030 | 0.337 | 0.615 |
| 去掉接触与动作一致性模块（CMC） | 5.275 | 0.354 | 0.607 |
| 去掉动作 token 遮蔽 | 6.513 | 0.399 | 0.626 |
| 去掉接触 token 遮蔽 | 5.084 | 0.521 | 0.447 |
| 两种 token 均不遮蔽 | 5.957 | 0.570 | 0.409 |
| 动作与接触共用码本 | 6.114 | 0.605 | 0.393 |

- **防穿透、方向与一致性。** 移除防穿透策略，穿透误差增加 0.171；去掉方向向量，接触相似度降到 0.615；去掉 CMC，降到 0.607。三者分别作用在训练动作的几何质量、两具身体的朝向信息、生成时动作与接触的协调上。[原表 III][ablate]
- **遮蔽对象。** 去掉动作遮蔽时 FID 恶化最多，达到 6.513。单独去掉接触遮蔽时 FID 为 5.084，但 CSim 降到 0.447。FID 好坏不能替代对接触的单独检查。[原表 III][ablate]
- **分开量化。** 两种表示共用一个码本后，MMPE 由 0.211 升到 0.605，CSim 由 0.756 降到 0.393。这一配置在表 III 中的两项几何指标最差。[原表 III][ablate]

### 人看得出这些差别吗

作者招募 **40 人**（25–38 岁），分两组在网页中观看随机排序的双人动作，样本含真实动捕及 InterGen、InterMask、FreeMotion、CoShMDM。第一组边看提示词边看动作，第二组观看相同片段时隐藏提示词。采用五级量表，考察语义一致性、自然度、交互质量和接触可信度。**图 6 在接触可信度一项上，CoShMDM 的“同意”和“非常同意”合计占比最高**；该图展示评分比例，未附逐项数值或显著性检验。这个结果反映观看者觉得接触可信，无法从评分读出某帧的穿透深度或接触力。[用户实验设计，第 10 页][p10] · [图 6，第 12 页][p12]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **同一条文字，换体型就构成有价值的对照。** 给定不变的“手臂绕到背后”意图，换身形会改变到达目标表面所需的距离与角度。作者用不同体型的动作视频把这种影响直观地展示出来。若进一步研究体型控制，可以锁定文字、动作时长与随机种子，再按身高差分别比较手–背接触时长和穿透，这会比只给一个全体平均值更容易解释。[作者体型演示][project]
- **消融显示，整体动作质量和局部贴合会分开变化。** 去掉接触 token 遮蔽时，InterHuman 的 FID 从 4.801 到 5.084，CSim 却从 0.756 跌至 0.447。这给双人动画一个具体提醒：即便“看得出是在拥抱”，仍要单独检查手臂与对方身体有没有贴对。[作者消融原表][ablate]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **接触几何与受力要分别评估。** 在作者的扶人起身演示中，可以观察手是否落在前臂上、是否随对方一起移动。MMPE 和 CSim 也能检验这类几何关系。要判断握力够不够、对方的体重能不能被托起，还需测量力、摩擦与支撑。上一篇 InterPhys 对外部刚体与人体建立了成对受力方程，可以接着对读。[CoShMDM 的几何指标][p9] · [扶人起身演示][project] · [站内 InterPhys 解读](/blog/cvpr2026-interphys/)
- **体型泛化仍限于 SMPL 双人互动。** 同一提示下换不同身形有视频可对照，两张主表按整个测试集汇总，没有按身高差、未见体型或特定接触部位分别报告误差。作者也指出在贴身接触时仍会有少量穿模；更多人物、不同骨架拓扑和四足角色都尚未验证。[局限 §VI][p12] · [换体型演示][project]
- **动作长度要区分训练取样与作者的能力判断。** 预处理采用 15 Hz、20–225 帧，最长样本约 15 秒；作者在局限一节将较适合的生成范围写为约 10 秒以内。长段落里能否维持角色分工与稳定接触，正文没有长期交互评测。[实现细节][p9] · [局限 §VI][p12]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **InterGen（IJCV 2024）** 同样从文字生成连续的双人动作，并提供 InterHuman 数据。CoShMDM 的仓库注明以 InterGen 的实现为基础；论文设计进一步把双人体型、表面接触和穿透处理引入表示学习。读完两者，可以分别定位双人信息在哪里交换，以及在哪里真正用到人体表面。[InterGen 作者项目][intergen] · [CoShMDM 代码说明][repo]
- **InterMask** 也用离散表示，协同生成两人的动作 token，是本文两张主表中都出现的强基线。CoShMDM 对表示所做的关键改变，是给接触另设一个码本，并向去噪网络提供几何偏置。两者的几何指标和检索指标变化幅度不同，值得对照阅读。[InterMask 作者项目][intermask] · [InterHuman 原表][ih]
- **HHOI（NeurIPS 2025）** 适合回答“多人围绕同一个物体时，某一刻应该如何站位和摆姿”；CoShMDM 则回答“两具不同身形的身体怎样随时间靠近、相贴、分开”。若研究一次拥抱，前者的思路可用于分析关键姿态是否相容，后者更直接对应接触的连续变化。[站内 HHOI 解读](/blog/neurips2025-hhoi/) · [CoShMDM 动态演示][project]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[期刊全文 HTML（首次选择个人 PDF）][reader] · [IEEE 出版记录][ieee] · [期刊 PDF][pdf] · [PubMed 书目][pubmed] · [作者演示、原图与三张原表][project] · [公开实现的核对版本][repo]。本文按期刊终稿正文撰写。正文提到的在线附录单独发布，不在这份 14 页 PDF 中。

</div>

[reader]: /paper-notes/coshmdm/fulltext/
[p3]: /paper-notes/coshmdm/fulltext/#page-3
[p5]: /paper-notes/coshmdm/fulltext/#page-5
[p6]: /paper-notes/coshmdm/fulltext/#page-6
[p7]: /paper-notes/coshmdm/fulltext/#page-7
[p8]: /paper-notes/coshmdm/fulltext/#page-8
[p9]: /paper-notes/coshmdm/fulltext/#page-9
[p10]: /paper-notes/coshmdm/fulltext/#page-10
[p11]: /paper-notes/coshmdm/fulltext/#page-11
[p12]: /paper-notes/coshmdm/fulltext/#page-12
[ieee]: https://doi.org/10.1109/TVCG.2026.3675725
[pdf]: https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11448109
[pubmed]: https://pubmed.ncbi.nlm.nih.gov/41855059/
[project]: https://alimanjotho.github.io/coshmdm/
[fig]: https://alimanjotho.github.io/coshmdm/images-paper/fig-model.png
[cmc]: https://alimanjotho.github.io/coshmdm/images-paper/fig-cmc.png
[orient]: https://alimanjotho.github.io/coshmdm/images-paper/fig-orientation-vectors.png
[contact]: https://alimanjotho.github.io/coshmdm/images-paper/fig-contacts.png
[ih]: https://alimanjotho.github.io/coshmdm/images-paper/fig-quant-eval-interhuman.png
[ix]: https://alimanjotho.github.io/coshmdm/images-paper/fig-quant-eval-interx.png
[ablate]: https://alimanjotho.github.io/coshmdm/images-paper/fig-ablation-1.png
[repo]: https://github.com/AliManjotho/coshmdm-code/tree/c443976818b66d3b6bd6dcaddd581ea79f4b95e9
[code-text]: https://github.com/AliManjotho/coshmdm-code/blob/c443976818b66d3b6bd6dcaddd581ea79f4b95e9/models/coshmdm.py#L15-L75
[code-denoise]: https://github.com/AliManjotho/coshmdm-code/blob/c443976818b66d3b6bd6dcaddd581ea79f4b95e9/models/nets.py#L114-L150
[code-demo]: https://github.com/AliManjotho/coshmdm-code/blob/c443976818b66d3b6bd6dcaddd581ea79f4b95e9/tools/infer.py#L53-L111
[code-eval]: https://github.com/AliManjotho/coshmdm-code/blob/c443976818b66d3b6bd6dcaddd581ea79f4b95e9/tools/eval.py
[weight]: https://drive.google.com/file/d/1V2g84rT4P-Z9p_brWvof-a3oawRswoIF/view
[intergen]: https://tr3e.github.io/intergen-page/
[intermask]: https://gohar-malik.github.io/intermask/
