---
title: "[TVCG2026] CoShMDM：换一组身形，双人拥抱时手臂还能贴对位置吗？"
description: "以同一句拥抱指令、不同两人体型为例，拆解表面接触、双码本、去穿透策略与扩散注意力，并对照 InterHuman、InterX 的实验和公开代码。"
pubDate: "2026-12-04T16:21:00+08:00"
badge: "Paper"
tags: ["CoShMDM", "IEEE TVCG 2026", "双人交互", "体型条件", "人体网格接触", "运动扩散", "向量量化", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[IEEE 期刊记录][ieee] · [期刊 PDF 入口（依访问权限）][pdf] · [作者项目网页、原图、原表和视频][project] · [作者代码][repo]

<details class="paper-meta"><summary>论文信息与阅读范围 · IEEE TVCG 2026</summary>

*CoShMDM: Contact and Shape-Aware Latent Motion Diffusion Model for Human Interaction Generation*。作者为 Ali Asghar Manjotho、Tekie Tsegay Tewolde、Ramadhani Ally Duma 和 Zhendong Niu。2026 年 3 月 19 日在线发表，收录于 *IEEE Transactions on Visualization and Computer Graphics* 第 32 卷第 7 期（2026 年 7 月），5911–5924 页。卷期页码以出版社记录为准。截至 2026 年 12 月 4 日，本篇据 IEEE 摘要、作者项目发布的原始方法图、三张实验表、体型演示与可见源码解读。未取得可转换的全文 PDF，也未查到 arXiv 全文 HTML。[IEEE 记录][ieee] · [书目信息][pubmed] · [作者项目][project]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**一句“拥抱对方”，对身高相近的两个人和身高相差很大的两个人，意味着不同的肘部弯曲、前倾幅度和手掌落点。** CoShMDM 用两个码本分别表示“身体怎样动”和“两具身体哪些表面应该贴近”，再根据文字与两人的体型参数生成整段双人动作。[作者架构原图][fig] · [体型演示][project]

<figure class="reading-figure"><div style="display:flex;flex-wrap:wrap;gap:0.75rem"><video controls playsinline preload="metadata" style="flex:1 1 15rem;min-width:0;max-width:100%" aria-label="同一段拥抱提示，两位角色身高接近、体型不同"><source src="https://alimanjotho.github.io/coshmdm/videos-paper/1/1%20short-fat%20short-thin.mp4" type="video/mp4" /></video><video controls playsinline preload="metadata" style="flex:1 1 15rem;min-width:0;max-width:100%" aria-label="同一段拥抱提示，换成一高一矮的两个角色"><source src="https://alimanjotho.github.io/coshmdm/videos-paper/1/1%20tall-normal%20short-fat.mp4" type="video/mp4" /></video></div><figcaption>作者在同一条“靠近、拥抱、用右手轻拍，随后对方环抱腰部”的指令下更换两人的体型。分别播放，先对照第一人的肩与肘，再看第二人的手最后落在哪里。<a href="https://alimanjotho.github.io/coshmdm/">查看三组体型及拉手实验</a></figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　文本生成双人动作已经能让两个人按同一段描述同步行动。InterGen 以两个人的运动特征相互传递信息，InterMask 把两人的动作编码成离散 token，再协同补全。两类方法都能给出看得懂的动作，贴身交互对几何精度的要求却比并排走路高得多。[InterGen 作者项目][intergen] · [InterMask 作者项目][intermask]

**现有痛点**　抓住同伴前臂时，即便腕关节到了大致正确的位置，手掌也可能悬在皮肤外面，或穿进前臂。换一个肩更宽、手臂更粗的角色，原来尚可的骨架动作可能立刻暴露这个问题。[作者接触示意][contact] · [期刊摘要][ieee]

**核心矛盾**　骨架描述关节从哪里移到哪里，拥抱与握手却发生在两具人体的表面。表面距离还受体型影响。只奖励两人分得开，可能连应有的接触也消失；只鼓励两人靠近，又可能让网格互相穿入。[接触示意][contact] · [几何对照表][ih]

**本文目标**　输入一段交互文字和两人的 SMPL 体型参数 βₐ、βᵦ，共同生成两人的运动序列，使动作语义、接触部位和体型尽可能一致。作者展示的条件包括同一拥抱指令换不同体型，也包括两人保持前臂接触并共同移动。[总体架构][fig] · [作者演示][project]

**切入角度**　把原始骨架放回人体网格上，先区分“表面靠近且方向合适”与“已经穿进对方身体”，再把这种区别提供给生成器学习。比起在成片上才检查穿模，这种做法还能在训练表示中保留哪些接触本来就应该发生。[法线与面片距离][contact] · [方法总图左半部][fig]

**核心 idea**　先构造与体型相容的动作和接触信号，分别量化；再用一个能读取两路信息的扩散模型生成动作。两路通过交叉注意力和接触–动作一致性模块交换信息，所以“分开量化”和“联动生成”可以同时成立。[双路架构][fig] · [一致性模块][cmc]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

按作者方法图从左往右读。左侧先用 SMPL、网格接触矩阵和防穿透策略处理训练动作，再训练动作与接触各有一套编码器和码本的 VQ-VAE（向量量化变分自编码器）。右侧是生成：文字、两人的体型和扩散时间形成条件，扩散 Transformer 恢复动作与接触的联合表示，最后复用训练好的动作解码器，输出两个人的完整动作序列。[作者总图][fig] · [期刊摘要][ieee]

<figure class="reading-figure"><a href="/paper-notes/coshmdm/architecture.svg"><img loading="lazy" src="/paper-notes/coshmdm/architecture.svg" alt="CoShMDM 中文架构。左侧用网格、体型与防穿透策略构造动作和接触表示，再以独立码本量化。生成时输入文字和两种体型，以接触偏置引导扩散注意力，经冻结解码器输出双人动作。" /></a><figcaption>依据作者公开的总图和 CMC 细图重绘，点击可放大。先看训练动作如何产生接触信号，再看生成时文字与体型从哪里进入；其中防穿透策略位于表示构造一侧。<a href="https://alimanjotho.github.io/coshmdm/images-paper/fig-model.png">作者原图</a></figcaption></figure>

### 关键设计

1. **用两块皮肤表面的相对几何来描述接触。** 在一帧里，取甲身体的一块三角面和乙身体的一块三角面。作者用两个面心之间的距离及面法线的相对朝向计算接触得分，再把许多这样的面片对组成接触矩阵。这比“两个腕关节是否够近”具体得多：同样的手腕间距，掌心相向和手背错开是两种关系。作者在定性图中用 0.68 阈值显示网格接触；该数字属于那组可视化。[作者接触图][contact] · [定性图说明][project]

2. **先修正训练动作里的穿透。** 把两人的动作和各自的形状参数送入 SMPL 后，能得到实际的人体表面。作者用有符号距离场（SDF）描述某处在表面内还是外，并在表示构造时通过带奖励的策略网络修正关节位置。目标是在减轻穿透时保留本来该发生的接触。例如，手掌进入背部时应把它调整到背的表面，不能直接把两人整体推远。公开总图画出了关节调整和返回 SMPL 的环路；现有材料未给出完整奖励公式。[方法总图左侧][fig] · [IEEE 摘要][ieee]

3. **动作码本与接触码本分开，编码时仍互相参照。** 动作分支关心两人前倾、抬肘、转身的时序；接触分支关心何时靠近、身体哪两处相贴。两套编码器通过交叉注意力交换特征，各自进行向量量化，形成动作 token 与接触 token，再以分隔符拼接供解码。这样，相似的抬臂姿势可以对应不同接触关系。后面的共用码本消融直接检验了分开量化的作用。[作者架构原图][fig] · [码本消融][ablate]

4. **把“这两处身体有关联”写进注意力权重。** 接触–动作一致性模块（CMC）同时考虑网格接触、头/胸/骨盆等朝向，以及连接两个人的骨架图。原图中，人体内部的边描述自身骨架，跨人体的边让甲的相关部位能联系到乙。模块从这些信息学习一个偏置，在 Q 和 K 算出的注意力分数上加入偏置，再做 softmax。学到的高权重能让甲抬手时更多参考乙的肩背，却不会硬性锁定某个手掌顶点在每一帧的位置。[CMC 原图][cmc] · [朝向向量示意][orient]

### 一个完整例子：甲拥抱乙，两人的身高差改变了什么？

以页首同一句指令为例：甲张开手臂、俯身抱住乙并轻拍两次；随后乙抱住甲的腰。**文字决定角色与动作顺序，βₐ、βᵦ 描述两具身体的形状。** 以甲较高为例，如果只沿用相近身高时的肩肘轨迹，甲的手可能越过乙的背；简单压低整条手臂又可能使肘部穿入乙的肩。这个失败情形是对机制的说明，作者提供了多种体型的生成视频供对照。[作者体型对照演示][project] · [模型输入与输出][fig]

在作者的架构中，训练数据先告诉模型哪些手–背面片应该贴合，动作分支负责人物整体怎样靠近，接触分支保留贴合的局部关系。生成时再把文字、两组 β 送入扩散模型，解码出两具与条件对应的人体动作。阅读视频时值得分开看两个问题：手能否落到背上，以及指令所说的“两次”是否逐次发生。论文主表评价整体动作分布及几何接触，单条指令的拍击计数需要逐帧检查。[作者架构与演示][project] · [InterX 原表][ix]

### 训练、推理与公开代码的差异

作者总图显示，训练表示时两类 token 分别经过量化；生成阶段将两类 token 的遮蔽纳入训练设计，用扩散 Transformer 去噪，并冻结动作解码器。图中把文本编码器标作 BERT，两人的 β 分别经过 MLP。项目页用同一指令改变两人的体型，展示了论文所述条件的作用。[方法总图][fig] · [遮蔽消融][ablate] · [体型演示][project]

**若准备复现，应先看实际入口。** 核对到的公开版本在文本分支实际调用 CLIP 的 ViT-L/14@336px 文本编码，再接两层 Transformer。去噪入口把双人运动特征拆成甲、乙两路，结合对方特征更新。演示脚本接收文本与重复次数，返回带时间和人物维的数组；按此入口未核实能显式传入两组 β，也未核实论文图中的独立接触码本和完整 CMC 如何接到这条推理路径。作者提供了名为 `coshmdm.ckpt` 的权重下载入口。本篇据源码核对接口，未运行模型。[文本编码实现][code-text] · [双人去噪实现][code-denoise] · [演示脚本][code-demo] · [权重入口][weight]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 双人动作生成：动作像不像，和两具身体能否贴合，是两种测量

下表从作者发布的两张主表中取相同指标。R-Precision Top-1 衡量在评测特征空间中首选匹配是否正确，FID 衡量生成动作与真实动作的特征分布距离。MMPE 是作者报告的网格穿透指标，越低越好；CSim 是接触相似度，越高越好。两项几何指标均沿用原始表值。作者公开评测入口列出了文本匹配、FID、多样性等指标，未列出 MMPE、CSim 的完整计算过程，因此这里不为这两列补写单位、阈值或公式。[InterHuman 原表](https://alimanjotho.github.io/coshmdm/images-paper/fig-quant-eval-interhuman.png) · [InterX 原表](https://alimanjotho.github.io/coshmdm/images-paper/fig-quant-eval-interx.png) · [公开评测入口](https://github.com/AliManjotho/coshmdm-code/blob/c443976818b66d3b6bd6dcaddd581ea79f4b95e9/tools/eval.py#L138-L220)

| InterHuman 测试集 | Top-1 ↑ | FID ↓ | MMPE ↓ | CSim ↑ |
|---|---:|---:|---:|---:|
| 原始数据（未经穿透矫正） | 0.452 | 0.273 | 0.346 | 0.585 |
| InterGen | 0.371 | 5.918 | 0.425 | 0.407 |
| FreeMotion | 0.326 | 6.740 | 0.448 | 0.466 |
| InterMask | 0.449 | 5.154 | 0.401 | 0.481 |
| **CoShMDM** | **0.451** | **4.801** | **0.211** | **0.756** |

| InterX 测试集 | Top-1 ↑ | FID ↓ | MMPE ↓ | CSim ↑ |
|---|---:|---:|---:|---:|
| 原始数据（未经穿透矫正） | 0.429 | 0.002 | 0.283 | 0.624 |
| InterGen | 0.207 | 5.207 | 0.401 | 0.438 |
| InterMask | 0.403 | 0.399 | 0.357 | 0.511 |
| **CoShMDM** | **0.411** | **0.013** | **0.184** | **0.783** |

表中保留均值；原表另列不确定区间。以 InterHuman 为例，CoShMDM 的 FID 为 **4.801 ± 0.031**，InterMask 为 **5.154 ± 0.061**。两者的检索 Top-1 仅相差 0.002，Top-2 甚至是 InterMask 略高（0.599 与 0.598）。这篇文章更突出的差别出现在几何指标上。两个数据集的 FID 应分别同各自基线比较。[InterHuman 原表及指标方向](https://alimanjotho.github.io/coshmdm/images-paper/fig-quant-eval-interhuman.png) · [InterX 原表](https://alimanjotho.github.io/coshmdm/images-paper/fig-quant-eval-interx.png)

### 消融：防穿透策略、接触特征和独立码本分别起多大作用？

以下均在 InterHuman 测试集上比较，每一行都对应作者消融表中的一个配置。基准行是完整配置，分别使用动作、接触码本。[作者消融原表](https://alimanjotho.github.io/coshmdm/images-paper/fig-ablation-1.png)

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

- **防穿透策略与 CMC。** 移除策略后，MMPE 从 0.211 升至 0.382。保留其余设计、只移除 CMC，MMPE 也升至 0.354，CSim 从 0.756 降至 0.607。两种设计对接触表现都有贡献。[作者消融原表](https://alimanjotho.github.io/coshmdm/images-paper/fig-ablation-1.png)
- **遮蔽哪种 token。** 去掉动作遮蔽时 FID 升到 6.513；去掉接触遮蔽时 FID 为 5.084，CSim 却降到 0.447。只看动作分布的 FID，会低估接触表示受损的程度。[作者消融原表](https://alimanjotho.github.io/coshmdm/images-paper/fig-ablation-1.png)
- **码本是否分开。** 改用联合码本，MMPE 由 0.211 升至 0.605，CSim 由 0.756 降至 0.393。这个对照支持在该架构里分别量化动作与接触；它没有单独证明两路表征在语义上完全解耦。[作者消融原表](https://alimanjotho.github.io/coshmdm/images-paper/fig-ablation-1.png)

### 关键发现

1. **先认清百分比的分母。** IEEE 摘要报告两个数据集的穿透减少 19%／17.3%、接触相似度提高 17.8%／33.2%。摘要没有给这四个数的计算分母。若明确以 InterMask 为参照，InterHuman 的 MMPE 从 0.401 到 0.211，是**绝对差 0.190、相对下降约 47.4%**；InterX 从 0.357 到 0.184，是**绝对差 0.173、相对下降约 48.5%**。比较方法时直接引用表值和参照行最清楚。[IEEE 摘要](https://doi.org/10.1109/TVCG.2026.3675725) · [InterHuman 原表](https://alimanjotho.github.io/coshmdm/images-paper/fig-quant-eval-interhuman.png) · [InterX 原表](https://alimanjotho.github.io/coshmdm/images-paper/fig-quant-eval-interx.png)
2. **“比原始数据穿透更少”的参照是什么？** 两张表都注明真实数据行沿用未经穿透矫正的网格。CoShMDM 在两套数据上均同时得到更低 MMPE 与更高 CSim，说明几何修正能改善这些指标。如果关心一段“牵手转圈”的动作从第几帧牵住、维持多久、掌心是否能传力，表中的汇总量还无法逐项回答。[作者主表与动作演示](https://alimanjotho.github.io/coshmdm/)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **同一条文字，换体型就构成有价值的对照。** 给定不变的“手臂绕到背后”意图，换身形会改变到达目标表面所需的距离与角度。作者用不同体型的动作视频把这种影响直观地展示出来。若进一步研究体型控制，可以锁定文字、动作时长与随机种子，再按身高差分别比较手–背接触时长和穿透，这会比只给一个全体平均值更容易解释。[作者体型演示][project]
- **消融显示，整体动作质量和局部贴合会分开变化。** 去掉接触 token 遮蔽时，InterHuman 的 FID 从 4.801 到 5.084，CSim 却从 0.756 跌至 0.447。这给双人动画一个具体提醒：即便“看得出是在拥抱”，仍要单独检查手臂与对方身体有没有贴对。[作者消融原表][ablate]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **接触是运动学几何，受力还要另测。** MMPE 和 CSim 分别衡量穿透和接触相似度。扶人起身、抓住前臂一同转身时，握力、摩擦、重心转移、另一人能否被真正拉起都需要其他物理量。两人网格看上去贴合只回答其中一部分。[作者实验原表][ih] · [InterX 演示][project]
- **体型控制的强度还没有从三张公开表中单独量化。** 项目页有多种身材配对，但主表按整个测试集汇总。若关心极大身高差、未见体型或特定身体部位，应另看这些条件的误差分布。用户指定每一帧的接触部位、时长、力度也不是方法图声明的输入。[作者项目][project] · [CMC 图][cmc]
- **复现实验有明确的资料边界。** 作者项目披露方法图和三张结果表，公开代码可以核查文本推理与输出格式。网格指标的精确定义、完整训练配置及体型控制的可执行入口，目前未能通过这些材料全部重建。[公开评测实现][code-eval] · [作者代码说明][repo]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **InterGen（IJCV 2024）** 同样从文字生成连续的双人动作，并提供 InterHuman 数据。CoShMDM 的仓库注明以 InterGen 的实现为基础；论文设计进一步把双人体型、表面接触和穿透处理引入表示学习。读完两者，可以分别定位双人信息在哪里交换，以及在哪里真正用到人体表面。[InterGen 作者项目][intergen] · [CoShMDM 代码说明][repo]
- **InterMask** 也用离散表示，协同生成两人的动作 token，是本文两张主表中都出现的强基线。CoShMDM 对表示所做的关键改变，是给接触另设一个码本，并向去噪网络提供几何偏置。两者的几何指标和检索指标变化幅度不同，值得对照阅读。[InterMask 作者项目][intermask] · [InterHuman 原表][ih]
- **HHOI（NeurIPS 2025）** 适合回答“多人围绕同一个物体时，某一刻应该如何站位和摆姿”；CoShMDM 则回答“两具不同身形的身体怎样随时间靠近、相贴、分开”。若研究一次拥抱，前者的思路可用于分析关键姿态是否相容，后者更直接对应接触的连续变化。[站内 HHOI 解读](/blog/neurips2025-hhoi/) · [CoShMDM 动态演示][project]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[IEEE 正式记录][ieee] · [IEEE Computer Society 阅读入口](https://www.computer.org/csdl/journal/tg/2026/07/11448109/2eZeDw0A7hC) · [期刊 PDF 入口][pdf] · [PubMed 书目与摘要][pubmed] · [作者项目、原图、表格与视频][project] · [对应版本的代码][repo]。作者页面顶部的 Paper 和 arXiv 按钮当前指回本页；作者项目可以直接用浏览器翻译，内容包括方法和实验展示。

</div>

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
