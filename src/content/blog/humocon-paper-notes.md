---
title: "[CVPR2025] HuMoCon：模型怎样分清铺砖和俯卧撑，还能看出砖是从哪里拿的？"
description: "解读 HuMoCon: Concept Discovery for Human Motion Understanding。用铺砖与跳跃两组原文案例拆开视频、骨架、动作概念与语言回答，核对速度重建、配对对齐和 BABEL-QA 的真实计分方式。"
pubDate: "2026-11-29T15:10:00+08:00"
badge: "Paper"
tags: ["HuMoCon", "CVPR 2025", "动作理解", "动作概念发现", "视频问答", "骨架问答", "VQ-VAE", "BABEL-QA", "ActivityNet-QA", "MotionLLM", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">
<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**全文阅读**　[arXiv HTML（含完整附录，可翻译）][html] · [CVPR 终稿 PDF][pdf] · [会议补充材料（PDF 和演示视频，ZIP）][sup] · [作者项目页][project]

<details class="paper-meta"><summary>论文信息与阅读版本 · CVPR 2025</summary>

*HuMoCon: Concept Discovery for Human Motion Understanding*。作者为 Qihang Fang、Chengcheng Tang、Bugra Tekin、Shugao Ma、Yanchao Yang，来自香港大学与 Meta。发表于 CVPR 2025，页码 7179–7190。下文以 12 页会议终稿、6 页补充 PDF 与含附录的 arXiv v1 为依据。站内 FiGMo 解读曾引用它的成绩。[会议记录][venue] · [arXiv 版本记录][abs] · [FiGMo 解读](/blog/wacv2027-figmo/)

截至 2026 年 11 月 29 日，同名 GitHub 仓库将自身标为非官方参考实现，核对到的文件树只有 README，本地推理代码和权重仍列在待办中。文中案例和数字来自论文，未在本地运行模型。[仓库快照][repo] · [会议演示材料][sup]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

HuMoCon 教模型从两种角度看同一个动作：视频保留物体和场景，骨架突出身体各部位怎样移动。它在预训练时让两种表示按帧对应，还要求编码器保留相邻时刻的变化；问答时，给它视频或骨架中的一种和一个问题，语言模型就能用文字作答。[原文图 2][fig2]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　动作分类能给整段运动贴上“跳跃”“俯卧撑”等标签。问答需要更细的证据：同一段跳跃既可以问“双脚是否都离地”，也可以问“右手和左手分别在做什么”。只认出运动类别，答不出第二层问题。[原文图 4][fig4]

**现有痛点**　看铺砖视频时，低身、屈膝和伸手都是动作线索，桶、箱子和砖提供场景线索。视频模型可能受姿势外观误导，骨架则没有物体像素。就算认出“铺砖”，模型也可能答错“从哪里取砖”。[补充图 6 的实际问答][tile]

**核心矛盾**　不同模态看见的信息并不对称；不同时间尺度的信息也不均衡。单靠掩码重建，模型可以学好持续较久的姿势，却容易把一次短促伸手或方向变化重建得过于平滑。[原文 §3.2][pretrain]

**本文目标**　让一个问答系统既能解释 RGB 视频，也能解释三维人体动作序列，尤其关注方向、身体部位和先后关系。模型的最终输出是针对问题的自然语言回答。[原文 §3.1][overview] · [评测设置][settings]

**切入角度**　同步的视频帧和骨架姿态天然提供了对齐信号。对同一个片段，再从相邻时刻得到光流或动作差分，可以在没有逐帧人工动作名称的情况下，为“哪里在变、怎样变”提供监督。[原文图 2–3][fig3]

**核心 idea**　先让视频和骨架各自学一套离散表示，既要重建原始状态，也要保留动态。用同步片段对齐两种表示，再训练接口把编码器特征送入语言模型，最后用问答数据训练它按问题组织答案。[原文 §3][method]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

整套方法分三步。第一步训练两个编码器，分别读视频和动作，配对样本还要建立帧级对应。第二步冻结编码器和语言模型，只训练把特征映射到语言模型输入空间的“翻译层”。第三步冻结前面的感知与映射模块，用 LoRA 微调 Llama 3.1 8B 做问答。实际提问时可只给一种输入；两个编码器并行读取配对数据主要发生在训练中。[原文图 2][fig2] · [模态翻译][translate] · [指令微调][tune]

<figure class="reading-figure"><a href="/paper-notes/humocon/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/humocon/architecture.svg" alt="HuMoCon 用视频和骨架各自的码本做掩码重建与速度学习，仅在配对样本上对齐帧级表示，随后分别训练翻译层和语言模型的 LoRA，推理时使用视频或骨架回答文字问题。" loading="lazy" /></a><figcaption>依据主文图 2、图 3 和附表 6 教学重绘。先看两条感知分支，再看仅对同步样本计算的对齐目标，最后看训练语言接口时哪些参数更新。点击查看大图。</figcaption></figure>

### 关键设计

1. **“概念”在模型里具体是什么？** 视频用 SigLIP 编码关键帧，骨架用 Transformer 编码姿态序列。每个分支有自己的 VQ 码本，均有 512 个条目。连续特征被量化为码本中的向量，作者将这些学习到的原型称为概念。例如在动作端，按附表 6，一段长度为 T 的输入每帧有 263 维，编码器输出每个位置 128 维的特征，动作码本大小为 512 × 128。模型随后随机遮住量化表示的 75%，让解码器恢复输入。码本条目可供许多样本复用；一个编号具体意味着“伸手”还是“右脚离地”，论文没有给出人工命名表或逐码验证。[式 1–6][pretrain] · [附表 6][nettable] · [掩码设置][impl]

2. **为什么既做姿态重建，还要预测变化？** 想象一只手刚经过胸前。向上抬与向下落在这一帧可能姿势相近，紧邻两帧的位移方向却相反。作者从视频提取光流，在骨架侧使用相邻动作表示的差分。训练时先用码向量生成一个小判别器，判断当前状态与该码是否匹配，分类目标由 VQ 自己分配。再对这个匹配分数相对于输入状态求梯度，把状态和梯度一起送入速度预测网络，要求它还原光流或动作差分。梯度说明“哪些状态变化会影响匹配分数”，真正的运动方向仍由动态目标监督。文中的 *actionable* 指这个动态预测目标。[原文图 3、式 7–10][fig3] · [超网络示意][hyper]

3. **跨模态对齐用到了什么对应关系？** 在 Motion-X 的同步片段中，给定视频关键帧 i，作者知道它对应骨架序列中的哪个姿态。两路量化特征各自投影到共享的 256 维空间，让正确时刻的配对相似度相对于候选姿态更突出。没有同步搭档的片段仍可做本模态重建，跳过对齐损失。因此，训练利用了时间对应关系，实验并未要求模型自己从两条未知偏移的序列里寻找同步点。[原文 §3.2、式 11–12][pretrain] · [附表 6][nettable]

4. **怎样从内部特征得到一句回答？** 预训练对齐层负责比较两种模态；后续的模态翻译层负责让 LLM 读懂各自编码器的特征，两者用途不同。先用描述数据训练翻译层，再固定它们，用秩为 8 的 LoRA 训练语言模型。于是同一段骨架可以回答有关动作类别、方向和局部姿势的不同问题。读者能直接查验的是生成的回答，不能从一句正确回答反推出某个内部码已经对应一个固定的动作词。[原文 §3.3–3.4][translate] · [问答示例][fig4]

### 一个完整例子

补充图 6 给出一段工人跪在地面施工的视频。问题一要求在“铺砖”和“做俯卧撑”之间选择；问题二问“从桶里还是从箱子上拿砖”。HuMoCon 对同一段**视频**分别答“铺砖”和“箱子”。作为对照，MotionLLM 也认出了铺砖，第二问却选了桶；Video-LLaVA 的第一条回答把铺砖和俯卧撑都说了出来。[补充图 6][tile]

沿数据流看，推理时输入的是抽取的视频关键帧和用户问题，视频编码特征经过翻译层进入 LLM。区别两个动作时，身体如何移动有辨识力；区别桶和箱子时，关键证据在画面里的物体及人与它们的位置关系。图中第二问之所以值得保留，是因为它揭示了一个具体错误：**认对动作名称，并不意味着看对了与动作有关的物体。** 作者把表现归因于预训练对齐，但这一个例子不能定位究竟是哪一码或哪一帧决定了答案。[补充 §7.3][comparevideo]

### 训练与推理

- **编码器预训练。** 使用 Motion-X 的约 8.1 万段动作和 3.6 万对视频–动作。先用重建目标单独训练动作编码器 6 万次迭代，再用完整目标联合训练两路编码器 8 千次。附录报告单张 A100、微批大小 16、累积 8 次梯度，码本用指数移动平均更新。视频每段只取 8 个关键帧，骨架输入沿用 HumanML3D 的表示。[主文 §4.1][settings] · [补充 §6][impl]
- **语言接口与问答监督。** 模态翻译使用 Motion-X 描述，动作侧还用 HumanML3D，视频侧还用 VATEX。指令训练包含按 MotionLLM 方法构造的问答，以及 Video-ChatGPT 与 BABEL-QA 的训练样本。作者还说明为适配答题格式在 BABEL-QA 训练集上微调，读表时应把它看作有相应训练监督的测试结果。[主文 §4.1][settings] · [数据明细][data4]
- **使用时。** 把视频或骨架交给对应编码器，并用文字指定要问什么。训练中的速度解码器、掩码重建器与成对对齐损失无需用户提供光流、另一条同步序列或概念名称。[原文图 2][fig2]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**骨架动作问答。** 在 BABEL-QA 训练集上微调后，模型根据测试集里的动作序列回答问题。原表 1 对分类模型计算预测准确率，对生成模型则用语言模型将回答与标准答案对照，打 0 到 1 分。补充图 7 给了一个很具体的判例：标准答案为“右手”，答“右手”得 1，答“右臂”可得 0.5，答“左臂”得 0。因此应优先比较同为生成式的 MotionLLM 与 HuMoCon；表中的 0.711 是允许部分得分的结果。[原表 1](https://arxiv.org/html/2505.20920v1#S3.T1) · [评分示例](https://arxiv.org/html/2505.20920v1#S8.F7)

| 方法 | 预测方式 | 总体 ↑ | 动作 | 方向 | 身体部位 | 之前 | 之后 | 其他关系 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 2s-AGCN-M | 分类 | 0.355 | 0.384 | 0.352 | 0.228 | 0.331 | 0.264 | 0.295 |
| 2s-AGCN-R | 分类 | 0.357 | 0.396 | 0.352 | 0.194 | 0.337 | 0.301 | 0.285 |
| MotionCLIP-M | 分类 | 0.430 | 0.485 | 0.361 | 0.272 | 0.372 | 0.321 | 0.404 |
| MotionCLIP-R | 分类 | 0.420 | 0.489 | 0.310 | 0.250 | 0.398 | 0.314 | 0.387 |
| MotionLLM | 生成 | 0.436 | 0.517 | 0.354 | 0.154 | 0.427 | 0.368 | 0.529 |
| **HuMoCon** | 生成 | **0.711** | **0.809** | **0.697** | **0.623** | **0.707** | **0.635** | **0.797** |

M、R 分别指使用 MLP 或 RNN 做预测。前三个子项按所问内容划分，后三个子项按问题中的时间关系划分。[原表 1](https://arxiv.org/html/2505.20920v1#S3.T1)

**视频问答。** ActivityNet-QA 改为直接输入视频。评审模型根据问题、标准答案及模型回答给出两项判断，一项是回答是否正确，另一项是 0 到 5 的语义匹配分。下表摘录原表 2 中具有代表性的对照。[原表 2](https://arxiv.org/html/2505.20920v1#S4.T2) · [评审提示](https://arxiv.org/html/2505.20920v1#S8.F8)

| 方法 | 正确率（%）↑ | 语义匹配分（满分 5）↑ |
|---|---:|---:|
| Video-ChatGPT | 35.2 | 2.7 |
| Video-LLaVA | 45.3 | 3.3 |
| VideoChat2 | 49.1 | 3.3 |
| MotionLLM | 53.3 | 3.5 |
| **HuMoCon** | **54.2** | **3.6** |

### 消融实验

原表 3 在 BABEL-QA 上逐项移除训练损失。下表保留总体分与三个问题类别，速度重建相关的判别项与速度预测项按原表合列。[原表 3](https://arxiv.org/html/2505.20920v1#S4.T3)

| 改动 | 总体 ↑ | 动作 | 方向 | 身体部位 |
|---|---:|---:|---:|---:|
| 去掉掩码重建项 | 0.696 | 0.741 | 0.645 | 0.577 |
| 去掉两项速度相关损失 | 0.637 | 0.693 | 0.478 | 0.606 |
| 去掉视频与动作的显式对齐项 | 0.675 | 0.743 | 0.579 | 0.523 |
| 完整模型 | **0.711** | **0.809** | **0.697** | **0.623** |

- **重建什么时候移除很重要。** 作者先用掩码重建单独预训练动作编码器 6 万步，再进行联合训练。作者用这个预热过程解释为何表 3 去掉重建项仅下降 0.015。这一行不能说明从头训练可以省去掩码重建。[预训练设置](https://arxiv.org/html/2505.20920v1#S4.SS1) · [消融讨论](https://arxiv.org/html/2505.20920v1#S4.SS2.SSS0.Px3)
- **把两项速度损失拆开。** 在补充表 7 的单项移除实验中，去掉速度预测损失 Lᵃᶜᵗ 时总体为 0.563，去掉判别损失 Lᵈⁱˢ 时为 0.629。去掉 Lᵃᶜᵗ 时，作者同时调整了另一项的输入计算方式。两种变体都低于完整模型，单项与联合移除的差值不能直接相加。[补充表 7 与设置](https://arxiv.org/html/2505.20920v1#S9.SS4)

### 关键发现

1. **速度和跨模态对齐帮助回答的问题不同。** 在表 3 的三个联合训练对照中，去掉速度相关项对方向题影响最大，从 0.697 降至 0.478；去掉显式对齐对身体部位题影响最大，从 0.623 降至 0.523。完整模型对细节问题的收益很难仅归给某一个模块。[原表 3](https://arxiv.org/html/2505.20920v1#S4.T3)
2. **相比 MotionLLM，骨架问答的增益比视频问答更醒目。** BABEL-QA 的总体评审分增加 0.275，其中身体部位题从 0.154 升到 0.623。ActivityNet-QA 的正确率增加 0.9 个百分点。两套基准对应不同输入、问题和评分协议，原文也没有给出置信区间。[骨架问答](https://arxiv.org/html/2505.20920v1#S3.T1) · [视频问答](https://arxiv.org/html/2505.20920v1#S4.T2)
3. **这里的定量证据落实在答案层。** 问答总表检验的是整套编码器、投影层和语言模型能否答出动作、方向、部位与先后关系。论文未逐个公布 512 个码的语义标签，也未用逐帧真值评估各码能否定位某个可命名的动作事件。图 4 的问答样例可以帮助理解使用方式，独立的概念纯度与时间定位仍需专门验证。[主实验](https://arxiv.org/html/2505.20920v1#S4.SS2) · [问答样例](https://arxiv.org/html/2505.20920v1#S4.F4)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **把动作知识放进感知训练，而不全交给语言模型。** 一段动作中“先伸手还是先起身”可能只差几个姿态。让编码器承担速度预测和帧级对齐，给它保留短时变化的直接动力。方向题在去掉速度目标后的变化，是检验这一思路的具体证据。[原表 3][ablation]
- **把概念分为“能区分状态”和“对动态有用”两层检验。** 一个原型能认出哪些姿态相似，还可能忽略这些姿态正向哪里变化。HuMoCon 额外追问与该原型相关的信号能否帮助恢复速度。若目的是构建可读动作词表，还可以给每个码检索代表片段，再由人标注其共性及反例；这是由本文延伸的实验。[原文图 3][fig3]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **八帧视频可能跳过关键瞬间。** “人物拿起一块砖”与“第几帧手接触到砖”需要不同的时间分辨率。作者在验证子集上报告骨架输入的交叉熵为 0.88、视频为 0.91，并指出较长动作可优先使用高质量骨架。论文没有把问答得分换算成事件起止帧的精度。[补充 §9.3][modality]
- **骨架能支持运动学推断，可观察证据仍有边界。** 图 1 问哪条腿主要承重，图 4 还问做俯卧撑时会用到哪些肌肉。姿态和常识可以支持合理回答，但输入里没有测力台或肌电数据。对这类问题，文章展示的是语言推断；接触状态、接触力或肌肉激活需要独立测量验证。作者也把人与环境接触及少见动作列为局限。[图 1（PDF 第 1 页）][fig1] · [图 4][fig4] · [作者讨论][limits]
- **可用动作表示与可解释动作字典仍有距离。** 下游问答和消融能检验编码器是否有用；要把码本当作可执行的动作原语，还需要知道码覆盖哪些部位和时刻、同一码能否跨人物复现，以及改变它对解码动作有什么可预测的影响。本文的评测没有覆盖这些性质。[方法定义][pretrain] · [评测任务][results]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **InfoCon。** HuMoCon 借用其判别分数梯度携带动态信息的想法。InfoCon 研究机器人操作轨迹及子目标，HuMoCon 则选用视频光流和人体动作差分监督动态，最后评测语言问答。迁移的是训练思路，各自所谓“概念”的验证方式不同。[InfoCon 原文][infocon] · [HuMoCon §3.2][pretrain]
- **MotionLLM。** 两者都让语言模型读视频或人体动作，也是论文主表实际比较的一组方法。HuMoCon 把同步对齐提前到编码器预训练，并加入速度重建。模型间总分还受到语言骨干和训练设置影响，组件作用更适合看 HuMoCon 自身的消融。[MotionLLM 原文][mllm] · [本文表 1][t1] · [本文表 3][ablation]
- **Kinematic Phrases（ECCV 2024）。** 如果关心“能否把中间表示读出来”，KP 直接把人体运动量转写为有定义的运动学短语；HuMoCon 让模型从重建与对齐中学离散原型。前者可以逐条检查规则及物理含义，后者最直接的证据在于学到的特征能帮助回答什么问题。[KP 原文][kp] · [站内 KP 解读](/blog/eccv2024-kp/)
- **FiGMo。** 后续工作把帧率、时间与局部事件问答列为独立问题，并在 BABEL-QA 的对比中列出 HuMoCon。需要细查“模型认出动作”和“模型知道动作发生在第几秒”时，可以对照阅读。[FiGMo 原文][figmo] · [站内 FiGMo 解读](/blog/wacv2027-figmo/)

<span id="reading-8" class="reading-anchor"></span>

## 来源

- 正式论文与原始可视化。[CVPR 2025 会议记录][venue] · [终稿 PDF][pdf] · [HTML 全文与附录][html] · [会议补充视频与 PDF][sup]
- 发布状态。[作者项目页][project] · [同名仓库快照][repo]
- 训练流程与实验数值依据原文与补充材料整理。架构图为中文教学重绘，未重新训练或复现实验。

</div>

[abs]: https://arxiv.org/abs/2505.20920
[venue]: https://openaccess.thecvf.com/content/CVPR2025/html/Fang_HuMoCon_Concept_Discovery_for_Human_Motion_Understanding_CVPR_2025_paper.html
[pdf]: https://openaccess.thecvf.com/content/CVPR2025/papers/Fang_HuMoCon_Concept_Discovery_for_Human_Motion_Understanding_CVPR_2025_paper.pdf
[html]: https://arxiv.org/html/2505.20920v1
[sup]: https://openaccess.thecvf.com/content/CVPR2025/supplemental/Fang_HuMoCon_Concept_Discovery_CVPR_2025_supplemental.zip
[project]: https://qhfang.github.io/papers/humocon.html
[repo]: https://github.com/qhFang/HuMoCon/tree/5da0b48707407d8a6688cea46b74305e3e9a04f1
[fig1]: https://arxiv.org/pdf/2505.20920v1#page=1
[fig2]: https://arxiv.org/html/2505.20920v1#S3.F2
[fig3]: https://arxiv.org/html/2505.20920v1#S3.F3
[fig4]: https://arxiv.org/html/2505.20920v1#S4.F4
[tile]: https://arxiv.org/html/2505.20920v1#S7.F6
[comparevideo]: https://arxiv.org/html/2505.20920v1#S7.SS3
[method]: https://arxiv.org/html/2505.20920v1#S3
[overview]: https://arxiv.org/html/2505.20920v1#S3.SS1
[pretrain]: https://arxiv.org/html/2505.20920v1#S3.SS2
[translate]: https://arxiv.org/html/2505.20920v1#S3.SS3
[tune]: https://arxiv.org/html/2505.20920v1#S3.SS4
[settings]: https://arxiv.org/html/2505.20920v1#S4.SS1
[impl]: https://arxiv.org/html/2505.20920v1#S6
[nettable]: https://arxiv.org/html/2505.20920v1#S7.T6
[hyper]: https://arxiv.org/html/2505.20920v1#S7.F5
[t1]: https://arxiv.org/html/2505.20920v1#S3.T1
[ablation]: https://arxiv.org/html/2505.20920v1#S4.T3
[data4]: https://arxiv.org/html/2505.20920v1#S5.T4
[modality]: https://arxiv.org/html/2505.20920v1#S9.SS3
[limits]: https://arxiv.org/html/2505.20920v1#S5
[results]: https://arxiv.org/html/2505.20920v1#S4.SS2
[infocon]: https://arxiv.org/abs/2404.10606
[mllm]: https://arxiv.org/abs/2405.20340
[kp]: https://arxiv.org/html/2310.04189v3
[figmo]: https://arxiv.org/html/2606.20888v2
