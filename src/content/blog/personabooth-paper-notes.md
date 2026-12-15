---
title: "[CVPR2025] PersonaBooth：只看几段示范，换个动作还能像同一个人吗？"
description: "解读 PersonaBooth: Personalized Text-to-Motion Generation。用抱臂走路与挥手的案例，拆解 PerMo 的演员与风格标注、个性词元、动作适配器和多参考融合，核对官方代码与跨动作个性化的证据。"
pubDate: "2026-12-15T12:51:00+08:00"
badge: "Paper"
tags: ["PersonaBooth", "PerMo", "Motion Personalization", "Text-to-Motion", "个性化动作生成", "动作风格迁移", "MDM", "TMR", "CAF", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">
<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

[HTML 阅读版（含附录）][html] · [CVPR 原文 PDF][pdf] · [项目与视频][project] · [官方代码][repo] · [预训练权重][weights] · [PerMo 数据集][data]

<details class="paper-meta"><summary>论文信息与阅读范围 · CVPR 2025</summary>

*PersonaBooth: Personalized Text-to-Motion Generation*，**Boeun Kim、Hea In Jeong、JungHoon Sung、Yihua Cheng、Jeongmin Lee、Ju Yong Chang、Sang-Il Choi、Younggeun Choi、Saim Shin、Jungho Kim、Hyung Jin Chang**。作者来自伯明翰大学、韩国电子技术研究院（KETI）、檀国大学和光云大学。收录于 [CVPR 2025][cvf]，第 22756–22765 页。研究方向为文本驱动动作生成、多参考动作风格控制与个性化建模。

本文对照 CVPR 终稿、[补充材料（ZIP，含视频）][supp]、[arXiv v3][abs] 及[官方实现 26089e4][commit]。HTML 版含正文及附录 A–D。实验结果引自论文，代码说明来自静态核查，未下载权重或运行模型。文中可操作的权重示例按原公式计算，输入相似度为教学设定。

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**PersonaBooth 让同一位演员的几段示范同时影响两件事，一是模型怎样理解指令里的“这个人”，二是生成动作时怎样摆臂、迈步和倾身。** 例如只要求角色绕圈走，模型需要保留演员那股高傲的姿态，同时舍弃参考片段里恰好做过的挥手动作。[图 5][fig5]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

- **领域现状**　文本生成动作模型可以把“跑过去，弯腰捡东西”变成一段骨架运动。动作风格迁移还能加上参考示范，让生成结果带有某种步态和姿势。
- **现有痛点**　给五位演员同一个“孩子气”的要求，跑起来时有人把双臂收在身前，有人把手臂往外甩。只给一个风格标签，很难指定要保留哪位演员的演法。[图 4][fig4] · [图 6][fig6]
- **核心矛盾**　示范里的每个动作都可能有两种解释。一个人抬手，可能因为正在挥手，也可能因为他扮演这个角色时习惯抬高肩肘。生成新动作时，哪些细节值得留下？
- **本文目标**　输入一条新指令，以及同一演员以同一风格表演的一段或多段基础动作，合成符合指令、又能辨认出这种表演方式的三维全身动作。
- **切入角度**　把演员和风格的组合作为一个 persona。让同一 persona 的走、跳、挥手在特征空间里接近，再让目标文本决定这次最值得参考哪几段。
- **核心 idea**　每段示范提取出一个可以嵌入句子的向量和一串保留时间信息的动作特征。多参考推理先按指令筛选并加权，再把两种表示分别送到文本编码器和动作扩散模型。[原文图 2][fig2]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

先把参考动作放在一边，想象一个已经会按指令跳舞的模型。PersonaBooth 保留它原有的生成能力，在文本端补充“谁来跳”，在去噪过程中反复提供“这个人平时怎么动”的参考。两路信息都从同一批**三维骨架动作**提取。论文所说的 visual feature 指这批动作的时序特征，演示程序不接收 RGB 视频。

<figure class="reading-figure"><a href="/paper-notes/personabooth/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/personabooth/architecture.svg" width="1080" height="1778" alt="多段三维动作提取全局词元与时序特征，先按文本筛选，再通过个性化文本和动作适配器引导冻结的 MDM，底部单列重建与对比学习的训练路径" /></a><figcaption>依据<a href="https://arxiv.org/html/2503.07390v3#S2.F2">原文图 2</a>、<a href="https://arxiv.org/html/2503.07390v3#S3.F3">图 3</a>、式 (1)–(11) 与公开实现重绘。跳舞指令沿用图 2，七段参考的权重为示意。点击放大。</figcaption></figure>

从上往下读图。上半部把多段示范合成同一个人物条件，紫色分支修改文本，蓝色分支把动作特征送进扩散网络，绿色回路负责 50 步去噪。底部橙色虚线是训练监督。**训练时学习从单段提取特征，多段如何组合留到推理时处理。**

### 关键设计

**1. 先定义“像谁”，再决定哪些动作是一组。** [§4][dataset] · [附录 A][appendix]

PerMo 请 5 位专业动捕演员分别演绎 34 种风格。演员可以自己决定怎么表现“孩子气”“高傲”或“疲惫”，但要按统一要求完成走、跑、挥手、跳跃等 10 类基础动作。同一风格下的动作连续录制，尽可能让演员保持角色状态。最终保留 **6,610 条片段，170 个 persona**。

| 对照 | 身份相同吗 | persona 标签相同吗 | 训练时提供什么信息 |
| --- | --- | --- | --- |
| 演员 1 高傲地挥手、演员 1 高傲地走 | 是 | 是 | 换了动作内容，仍有可共享的表演特征 |
| 演员 1 高傲地走、演员 2 高傲地走 | 否 | 否 | 同一个形容词可以有不同的演法 |
| 演员 1 高傲地走、演员 1 害羞地走 | 是 | 否 | 同一个人也可以切换角色 |

采集使用 33 台 OptiTrack 相机和每人 41 个标记点。作者提供标记点、骨架、SMPL-H 网格及渲染视频。文本按**动作类别**组织，先详细描述动作，再借助 ChatGPT 扩写为每类 20–30 个不同详略的句子。训练时按动作类别抽一句。因此，文本主要描述做什么，个性线索主要来自动捕和组别标注。[采集要求][capture] · [描述示例][textdata] · [配对代码][pairs]

**2. 如何从一段示范得到两种表示？** [式 (1)–(3)][extract] · [提取器实现][extractcode]

先用动作与文本对齐的编码器读取示范，再用一个较小的 Transformer 提取个性。前者给多参考检索提供通用的动作语义，后者学习在内容变化后仍值得保留的特征。

论文把前一个模型叫 Motion CLIP。它沿用 **TMR 架构**，把文本端换成 CLIP 文本编码器。[第一作者在仓库里确认][issue]，这套改版 TMR 在 HumanML3D 上重新训练。进入 PersonaBooth 阶段后，对齐模型冻结。负责生成的主干则来自另一套权重，即 HumanML3D 上预训练的 **50 步 MDM**。

以一段 3 秒、20 fps 的参考动作为例，忽略批次和补齐维度。以下长度与维度依据公开实现推算。

| 位置 | 形状 | 去向 |
| --- | --- | --- |
| 一段参考动作 M | 60 × 263 | 包含根运动、关节位置、旋转、速度及足接触等 HumanML3D 特征 |
| 个性 Transformer 输出 V∗ | 61 × 512 | 每帧一个特征，序列开头另有一个汇总位置。整串送动作分支 |
| 首位汇总向量 Y | 512 | 对整段示范做概括 |
| 由 Y 投影出的 P∗ | 512 | 作为一个连续词向量放进句子 |
| Y 经另一投影头得到的特征 | 128 | 训练时用于跨动作对比，推理时不用 |

这里的个性 Transformer 只有一层、四个注意力头。P∗ 每次都由输入动作算出来，换一位演员只需更换参考。它没有固定的离散词表编号，也不需要给新演员单独优化一份模型。[训练前向][traincode] · [演示推理][democode]

**3. 让“高傲地挥手”和“高傲地走路”在训练中相遇。** [式 (3)][eq3]

如果模型只做重建，最省事的做法是把挥手的内容也编码进去。作者给每条示范找一条同 persona 的正样本。公开加载器还明确排除了同一动作类别。假设一个批次有 B 条示范，就有 2B 个特征参与对比。模型把每对正样本的汇总特征拉近，区分批内其他样本。[数据加载器][pairs] · [对比损失][loss]

这一步只直接约束投影后的汇总特征，时序分支 V∗ 仍保留整段动作。图 5 里即使加了对比损失，挥手也可能跟到走路任务里。这个现象说明，学到跨动作的共同点和完全消除原动作内容之间还有距离。

**4. 同一份个性信息，分别怎样进入文本和动作？** [图 3][fig3]

- **文本分支。** 官方演示的提示是 `sks person walks in a circle.`。其中 `sks` 给 P∗ 留一个位置。编码前，用 P∗ 替换这个位置的词嵌入。冻结的 CLIP 分别编码普通句和个性化句，随后按[式 (4)][eq4]得到 **T∗ = 普通句特征 + sₜ · tanh(γₜ) · 个性化句特征**。原句始终保留，γₜ 从零开始学，sₜ 控制推理时加入多少个性信息。
- **动作分支。** 在 MDM 每层原有自注意力与前馈网络之间插入适配层。设原自注意力输出为 z，把 z 与 V∗ 沿序列维拼到一起做新增的**自注意力**。按[式 (5)][eq5]，把对应于生成端的更新量经门控加回 z，再交给原前馈层。这里当前动作和参考特征共同参与注意力计算。单独用生成动作作查询、参考作键值的交叉注意力是表 4 的对照项。

两路相互补充。P∗ 在读句子时就能影响整条指令的表示，V∗ 让去噪模型继续访问多个时刻的局部变化。论文没有指定“参考第 20 帧对应输出第 20 帧”这样的对应关系。

**5. 多条参考怎么选？先用平均条件提问，再用选中的条件生成。** [式 (9)–(11)][caf] · [融合代码][cafcode]

上下文感知融合（CAF）解决的是同一个人给了很多示范、但它们对当前动作并不等价的问题。

1. 先对所有参考的 Pᵢ∗ 取均值，放入目标句得到临时的个性化文本查询。
2. 用它和每段参考在 Motion CLIP 中的全局动作特征算余弦相似度。评分依据是参考动作与这条查询的相关性。
3. 取分数最高的 **min(5, N)** 段。只对选中项计算 exp(相似度) 再归一化，未选中项权重为零。[权重实现][topk]
4. 用**同一组权重**分别加权 Pᵢ∗ 和 Vᵢ∗。将新的 P∗ 放回句子重新编码得到最终 T∗，与新的 V∗ 一起用于生成。

<iframe src="/paper-notes/personabooth/fusion.html" title="切换指令和参考选择规则，比较七段示范在 CAF 中的融合权重" loading="lazy" style="width:100%;height:452px;display:block;border:0;margin:1rem 0 0"></iframe>

[单独打开融合演示](/paper-notes/personabooth/fusion.html)　切换“绕圈走”和“挥手”，看哪些参考进入前五。再切到“只选一段”，就能看清图 5 的示例和默认实现之间的区别。七个分数是教学假设，权重按作者的公式实时计算。

值得留意的是，公开代码对余弦相似度直接做 softmax，没有额外放大分数。若选中五段，即使第一段相似度取 1、其余四段都取 −1，第一段的权重上界也只有 **e² / (e² + 4) ≈ 64.9%**。这是由公式推出的理论上界。实际相似度若彼此接近，分配更接近每段 20%。因此要区分**进入候选的筛选效果**和**入选后权重的差别**。

### 一个完整例子

[原文图 5][fig5]用演员 1 的高傲表演做实验。M₁ 是挥手，M₂ 是抱臂走路，指令只要求绕圈走。读图时同时看脚下的轨迹和手臂。

1. **只给 M₁，去掉个性聚合损失。** 人物没有按指令走出期望的路线。示范中的具体动作干扰了目标内容。
2. **只给 M₁，加上对比监督。** 绕圈的路线更符合文字，手却还在挥。文字与动作的对齐改善了，参考内容依然有残留。
3. **给 M₁ 和 M₂，直接取均值。** 两个手臂姿势互相影响，人物出现一臂弯着、一臂垂下的不自然组合。
4. **同样给两段，改用 CAF。** 这个例子专门设 **k = 1**，选中更符合走路的 M₂，角色抱臂绕圈。按默认代码只给两段时，两段都会保留，只是权重不同。

这里仍有个值得追问的细节。抱臂恰好也出现在走路参考里。这个例子能说明选对参考有帮助，但无法区分模型究竟学到了跨动作的高傲姿态，还是沿用了最相似示范的手臂动作。可以再看[图 6][fig6]，五位演员都在演“孩子气”，目标统一换成跑过去弯腰捡东西。观察弯腰前的摆臂差异，更接近论文想讨论的个体表达。

### 训练/推理

**训练样本怎么组成？** 以演员 1 高傲地走路为例。从同一条录制序列分别裁出参考与重建目标，文字从走路描述里抽。再取演员 1 高傲地挥手作为对比学习的正样本。训练时两段都经过提取器，只有走路这段的个性特征被送去条件生成。挥手提供了“换动作也要相似”的监督，并没有直接参与重建走路。[加载与裁剪][pairs] · [训练实现][traincode]

[式 (6)–(7)][eq6]的目标为 **干净动作重建误差 + MDM 几何损失 + 0.01 × 个性聚合损失**。去噪器读取加噪后的目标动作，在随机扩散步预测干净动作。训练时文本和动作条件各以 10% 的概率丢弃，为后续分开调节引导强度做准备。

| 模块 | 个性化训练阶段 |
| --- | --- |
| 改版 TMR、CLIP 文本编码器、MDM 原有参数 | 冻结，复用预训练权重 |
| 个性 Transformer、P∗ 投影、文本门控 | 更新，学习从示范中提取并注入表演特征 |
| MDM 新增适配层的归一化、自注意力与门控 | 更新，把时序参考融入当前动作 |
| CAF | 推理时按相似度排序、加权，无需训练额外的选择网络 |

[论文 §5][experiments]报告 AdamW、学习率 10⁻⁴、批量 64、500 个 epoch。这个数字是共享模型的训练轮数。官方演示换一组参考时只加载权重并推理。原文和补充材料没有给出足以计算训练 GPU 小时的卡数、卡型与时长。

**推理为什么有好几组强度参数？** 先把“参考选哪段”和“去噪时听哪路条件”分开。CAF 给每段示范分配权重。进入 MDM 后，[式 (8)][eq8]还要决定文本和动作各自怎样影响去噪。

设 A 是同时给文本和动作的预测，B 是只给动作的预测，C 是只给文本的预测。原式可以写成三步。

1. **文本引导**　从 B 出发，沿着加入文本后的变化量放大，得到 B + gₜ(A − B)。
2. **动作引导**　从 C 出发，沿着加入动作参考后的变化量放大，得到 C + gᵥ(A − C)。
3. **合并预测**　前一项乘 b，后一项乘 1 − b，再相加。即使 b = 0.5，也不能把输出解释成一半来自文字、一半来自示范，因为文本本身已经含有 P∗。

| 调节位置 | 参数 | 论文设置 |
| --- | --- | --- |
| 文本与动作适配层内部 | sₜ、sᵥ | 训练均为 1，推理均为 0.3 |
| 每轮去噪的引导强度 | gₜ、gᵥ | gₜ = 10。PerMo 的 gᵥ = 15，100Style 的 gᵥ = 10 |
| 两个引导结果的平衡 | b | 单参考 0.7，多参考 0.5 |
| 多参考候选筛选 | k | 默认最多 5 段，图 5 单独设为 1 |

<details>
<summary>复现时要准备哪些权重，能否直接输入自己的动捕？</summary>

- **模型文件。** [下载脚本][weightcode]分别获取个性化参数和改版 TMR。还需[改版依赖、50 步 MDM、统计量及人体模型][dependencies]。单独下载 PersonaBooth 检查点无法构成完整推理流程。
- **输入。** [预处理][preprocess]按 20 fps 处理三维动捕。[演示程序][democode]读取 `demo/input` 下每个形状为 T × 263 的 Guo 特征 `.npy`，并把它们当成同一组参考。原始 BVH、FBX 或视频需先转换。提供视频时，三维动作恢复带来的误差也会进入参考。
- **参数。** [演示脚本][demo]默认 b = 0.5。若要按论文复现单参考设置，需要同时改为 0.7。只减少文件数不会自动切换这个参数。
- **输出。** 脚本以 20 fps 生成 196 帧，约 9.8 秒，重复采样三次，恢复为 22 关节的三维位置并输出骨架视频和 `results.npy`。重跑前要留存需要的结果，程序会清空并重建 `demo/result`。[输出逻辑][save]
- **实现细节。** 公开[优化器与保存列表][opt]没有列入 128 维对比投影头 `cl_head`。训练前向仍经该头计算对比损失，梯度可传回提取器。仅凭论文的结构图，容易把参与前向的所有新增层都当作被优化的参数。

</details>

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**评测怎样配对？** 文字取自 HumanML3D **测试集**，参考动作从 PerMo 或 100Style 选取。单参考（SI）从整个数据集中抽一条。多参考（MI）先选一个 persona，再从该组取多条。训练时，参考与目标由同一条动作分别裁剪得到。论文没有报告按演员留出的测试，因而这组结果主要回答“换了指令还能否保留表演特征”。[§5 评测设置](https://arxiv.org/html/2503.07390v3#S5)

- **FID ↓** 衡量生成与真实动作在特征分布上的距离。**R@1/2/3 ↑** 是正确文本进入检索前 1、2、3 名的比例。**Diversity ↑** 衡量生成动作的多样性。
- **PRA ↑** 衡量生成动作能否被识别为目标“演员 × 风格”。PerMo 的 170 种组合分给 9 个分类器，例如年龄组只在 5 位演员 × 4 种风格的 20 个组合中识别。**SRA ↑** 则由一个分类器识别 100Style 里筛出的 40 个风格。两列均以百分数表示，难度和标签含义不同。[附录 D](https://arxiv.org/html/2503.07390v3#S4a)

**PerMo，表 5。** 与既有方法比较时看 SI 行，MI 行额外使用同一 persona 的多条参考。扩散步数与实际运行时间要分开看。[原表](https://arxiv.org/html/2503.07390v3#S5.T5)

| 方法 | 步数 | FID ↓ | R@1 ↑ | R@2 ↑ | R@3 ↑ | PRA ↑ | Diversity ↑ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MoMo | 100 | 13.91 | 0.05 | 0.09 | 0.13 | 13.47 | 6.74 |
| MCM-LDM | 1000 | 9.16 | 0.13 | 0.23 | 0.30 | 17.00 | 6.70 |
| MCM-LDM（微调） | 1000 | 9.70 | 0.13 | 0.23 | 0.30 | 16.76 | 6.76 |
| **PersonaBooth（SI）** | 50 | **3.18** | **0.15** | **0.26** | **0.33** | **18.05** | **7.74** |
| PersonaBooth（MI） | 50 | 2.95 | 0.19 | 0.30 | 0.39 | 18.13 | 8.12 |

<details>
<summary>展开表 5 的九组 PRA，查看哪些表演加入参考后反而更难识别</summary>

| 组别 | MoMo | MCM-LDM | MCM-LDM（微调） | SI | MI |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 年龄 | 28.23 | 47.38 | 46.49 | 48.00 | 51.95 |
| 角色 1 | 10.23 | 11.44 | 12.12 | 13.67 | 14.89 |
| 角色 2 | 11.30 | 10.34 | 9.22 | 11.97 | 12.00 |
| 身体状态 1 | 8.73 | 7.63 | 7.95 | 6.69 | 5.16 |
| 身体状态 2 | 15.97 | 18.90 | 19.77 | 18.67 | 22.95 |
| 情绪 1 | 9.97 | 11.69 | 11.75 | 14.34 | 9.44 |
| 情绪 2 | 14.57 | 17.20 | 18.05 | 19.75 | 18.14 |
| 性格 | 12.60 | 15.71 | 15.18 | 17.06 | 15.45 |
| 环境 | 7.93 | 9.22 | 7.33 | 8.80 | 10.09 |

例如，“情绪 1”涵盖生气、恐惧、开心，“身体状态 1”包括手臂疼、醉酒、疲惫、头疼。各组类别数不同。主表沿用作者的 Avg. 列，SI 九个组分数直接算术平均约为 17.66%，作者报告 18.05%，正文没有给出精确汇总权重。[分组表 D](https://arxiv.org/html/2503.07390v3#S4.T4)

</details>

**100Style，表 6。** 全部为单参考。MCM-LDM 接收内容动作，作者先让 MDM 按文本生成内容，再送去迁移风格。两张表中的“微调”分别指在 PerMo 或 100Style 上继续训练 MCM-LDM，原版使用 HumanML3D 权重。[比较设置](https://arxiv.org/html/2503.07390v3#S5.SS2) · [原表](https://arxiv.org/html/2503.07390v3#S5.T6)

| 方法 | FID ↓ | R@1 ↑ | R@2 ↑ | R@3 ↑ | SRA ↑ | Diversity ↑ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| MoMo | 5.97 | 0.07 | 0.10 | 0.14 | 60.57 | 7.82 |
| MCM-LDM | 7.20 | 0.18 | 0.29 | 0.37 | 54.44 | 6.76 |
| MCM-LDM（微调） | 6.53 | 0.17 | 0.28 | 0.37 | 54.61 | 7.12 |
| **PersonaBooth（SI）** | **3.27** | **0.20** | **0.31** | **0.40** | **64.53** | **7.90** |

### 消融实验

**PerMo，表 3。** 上三行依次添加模块，下三行比较多参考模式里如何选取和融合候选。SI 和 MI 的平衡系数 b 分别为 0.7、0.5，因此 MI 只给一条候选也有独立结果。[原表](https://arxiv.org/html/2503.07390v3#S5.T3)

| 设置 | FID ↓ | R@1 ↑ | R@2 ↑ | R@3 ↑ | PRA ↑ | Diversity ↑ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| SI 仅动作侧适配 | 7.45 | 0.06 | 0.11 | 0.16 | 17.99 | 7.48 |
| SI 再加 persona 词元 P∗ | 5.06 | 0.05 | 0.10 | 0.15 | 18.26 | 8.01 |
| SI 再加对比损失 Lpc | 3.18 | 0.15 | 0.26 | 0.33 | 18.05 | 7.74 |
| MI 只给一条 | 4.27 | 0.08 | 0.15 | 0.20 | 16.20 | 7.71 |
| MI 全组特征取均值 | 3.52 | 0.19 | 0.30 | 0.38 | 19.24 | 7.88 |
| MI 全组候选 + CAF | 2.95 | 0.19 | 0.30 | 0.39 | 18.13 | 8.12 |

- **对比学习。** 加入 Lpc 后，R@3 从 0.15 升至 0.33，PRA 从 18.26% 略降至 18.05%。在[图 5](https://arxiv.org/html/2503.07390v3#S4.F5)的“绕圈走”中，角色走对了路线，却仍带着参考里的挥手动作。
- **上下文融合。** 同样提供全组候选，CAF 比直接平均把 FID 从 3.52 降至 2.95，但 PRA 低了 1.11 个百分点。图 5 加入抱臂走路的参考后，均值法让一臂弯着、一臂垂着，CAF 则选出更相关的抱臂动作。该图用 k = 1，正式实验用 k = 5。

**PerMo，表 4。** 单参考下改变适配方式。这里的“去掉文本适配”和表 3 的起始基线分属两项消融，原表分别报告。[原表](https://arxiv.org/html/2503.07390v3#S5.T4)

| 适配方式 | FID ↓ | R@1 ↑ | R@2 ↑ | R@3 ↑ | PRA ↑ | Diversity ↑ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| AdaIN | 8.77 | 0.04 | 0.07 | 0.10 | 15.10 | 7.33 |
| 交叉注意力 | 8.96 | 0.04 | 0.07 | 0.10 | 16.37 | 7.62 |
| 去掉文本适配 | 3.61 | 0.14 | 0.23 | 0.31 | 17.77 | 7.88 |
| 完整 SI | 3.18 | 0.15 | 0.26 | 0.33 | 18.05 | 7.74 |

- **注入方式。** 动作侧使用自注意力的完整模型，R@3 达到 0.33，换成 AdaIN 或交叉注意力均为 0.10。去掉文本适配，FID 和 PRA 变差，Diversity 则略升。
- **参考数量与引导强度。** [图 I](https://arxiv.org/html/2503.07390v3#S3.F9)比较 1、3、5、7、10 条候选，FID 和 R@3 持续改善，PRA 从 5 条到 7 条反而小幅回落。[图 H](https://arxiv.org/html/2503.07390v3#S1.F8)显示，调高文本引导倾向于提高 R@3、降低 PRA，调高动作引导则倾向相反。

### 关键发现

1. **单参考最明显的进步在动作分布。** 对照原版 MCM-LDM，PerMo 的 FID 从 9.16 降到 3.18，PRA 只提高 1.05 个百分点。比较包含 MDM 生成内容动作的误差，不能把全部差距都归功于 persona 提取器。
2. **多参考尤其有助于找到适合新指令的动作。** SI 到 MI，R@3 从 0.33 升至 0.39，平均 PRA 只从 18.05% 升至 18.13%。分组看，年龄组提高 3.95 个百分点，“情绪 1”反而下降 4.90 个百分点。
3. **判断“像不像这个人”，还要控制表演风格。** [图 6](https://arxiv.org/html/2503.07390v3#S5.F6)固定“孩子气”和“跑过去弯腰捡东西”，五位演员对应的生成动作有不同的摆臂方式。若要量化这种细微差别，可以固定同一风格，只让分类器在五位演员间辨认。论文的 PRA 同时考查演员与风格，尚未单列这一项。

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **这项工作里最有价值的对照来自采集方式。** 让同一个演员连着演不同动作，可以找跨内容的共性。让不同演员演同一种风格，才有机会区分“这个角色的特点”和“这位演员的演法”。只用一位演员录一百种风格，很难回答第二个问题。
- **对比监督最大的受益者是指令跟随。** 加入个性聚合损失后，R@3 提升了 0.18，PRA 却略降。结合挥手影响走路的例子，一种合理解释是，减弱参考内容的干扰，让文字更容易决定新动作。要论证个性与内容已经分离，还需要进一步实验。[表 3][table3]
- **参考库变大，首先增加的是选择余地。** 可以把候选都换成同一动作的重复录制，再和同样数量、但内容互补的示范做比较。这样才能分清，多录几遍是否有用，还是恰好多录了和目标很接近的动作。

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

1. **换人能运行，换人后有多像仍待验证。** [附录 D][pra]明确写到训练合并全部 170 个 persona。测试指令来自另一套数据的测试集，不能据此推断测试演员也没参加训练。可以把 5 位演员轮流留出，固定风格和新动作，请人从同风格的候选里匹配演员。
2. **不同长度的示范怎样对齐？** 公开实现先补齐序列，再按位置对 V∗ 加权，保留最长序列对应的有效帧掩码。没有显式对齐左右脚相位、重拍或挥手峰值。同一个时刻，一条示范可能刚迈步，另一条已经落脚。[多段融合实现][cafcode]
3. **一条长指令只用一套权重。** 对“先跑再跳”，跑和跳可能需要不同参考。当前 CAF 对整句算一次权重，无法给出逐段切换的明确时刻。作者还观察到短动作的末尾偶尔会停住，把自动决定时长和按子动作分别选参考列为后续方向。[结论][conclusion]
4. **骨架风格与人物外观应分开验证。** 数据集虽然有不同体型的 SMPL-H 网格，模型最终评的是动作特征与分类结果。若要驱动自己的数字人，还要检查重定向后的步幅、手臂活动范围和脚部接触。

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **[TMR](https://arxiv.org/html/2305.00976v2)**（[站内解读](/blog/iccv2023-tmr/)）学习文本和动作的共同空间。PersonaBooth 借用这种匹配能力，在用户提供的几段示范里选参考，最终骨架由扩散模型生成。
- **[SMooDi](https://arxiv.org/html/2407.12783v1)**（[站内解读](/blog/eccv2024-smoodi/)）同样研究如何让预训练生成器兼顾文字与风格。PersonaBooth 增加了同一表演组合下的多段参考和显式跨动作配对。本文主表直接比较的是 MoMo 与 MCM-LDM，没有与 SMooDi 做同协议对照。
- **[MoCoDiff](https://openaccess.thecvf.com/content/CVPR2026/html/Song_MoCoDiff_A_Controllable_Autoregressive_Diffusion_Model_for_Expressive_Motion_Generation_CVPR_2026_paper.html)**（[站内解读](/blog/cvpr2026-mocodiff/)）继续追问动作和风格在时间上切换时，怎样让前后片段接得自然。PersonaBooth 每次根据整条指令选参考，适合作为单段的比较对象。
- **[PersonaGest](https://arxiv.org/abs/2605.07252)**（[站内解读](/blog/arxiv2026-personagest/)）把类似问题放到了说话手势里。若要让讲解型数字人模仿某个人的手势幅度，还必须单独评估手势峰值是否对准当前语音。PersonaBooth 的输入没有音频。

**一个能检验内容泄漏的实验。** 固定演员、风格、生成噪声与“绕圈走”的指令，先给一组不含走路的参考，再把其中一段替换成抱臂走路。用相同数量的候选，分别记录圆形路径偏差、额外挥手比例和同风格下的演员辨认率。如果只有加入走路示范后才明显改善，说明相近动作的可用性对结果很重要。这个实验还可以固定参考，把指令换成“放下双臂绕圈走”，直接检验文字能否覆盖示范里冲突的姿态。这是延伸实验建议。

<span id="reading-8" class="reading-anchor"></span>

## 来源

- [CVPR 2025 收录页][cvf] · [会议终稿][pdf] · [会议补充材料和视频][supp] · [arXiv v3 HTML 全文][html]。方法对应图 2–3 与式 (1)–(11)，主实验与消融对应表 3–6，数据与评价细节见附录 A–D。
- [作者项目与演示][project] · [PerMo 数据页][data] · [作者对 TMR 预训练的说明][issue]。数据文件格式按发布页核对，标记点为 C3D，骨架为 BVH。
- [官方代码版本 26089e4][commit] · [双路提取与生成][extractcode] · [参考融合][cafcode] · [训练参数及保存范围][opt] · [分组评估][evalcode]。架构图和交互算例为本站重绘与推导。

</div>

[html]: https://arxiv.org/html/2503.07390v3
[abs]: https://arxiv.org/abs/2503.07390v3
[cvf]: https://openaccess.thecvf.com/content/CVPR2025/html/Kim_PersonaBooth_Personalized_Text-to-Motion_Generation_CVPR_2025_paper.html
[pdf]: https://openaccess.thecvf.com/content/CVPR2025/papers/Kim_PersonaBooth_Personalized_Text-to-Motion_Generation_CVPR_2025_paper.pdf
[supp]: https://openaccess.thecvf.com/content/CVPR2025/supplemental/Kim_PersonaBooth_Personalized_Text-to-Motion_CVPR_2025_supplemental.zip
[project]: https://boeun-kim.github.io/page-PersonaBooth/
[repo]: https://github.com/Boeun-Kim/PersonaBooth
[commit]: https://github.com/Boeun-Kim/PersonaBooth/tree/26089e4c026e26ffe506da6dbe76cb7c453f9ca4
[issue]: https://github.com/Boeun-Kim/PersonaBooth/issues/2#issuecomment-2888073173
[data]: https://github.com/AIRC-KETI-VISION/PerMo-dataset
[fig2]: https://arxiv.org/html/2503.07390v3#S2.F2
[fig3]: https://arxiv.org/html/2503.07390v3#S3.F3
[fig4]: https://arxiv.org/html/2503.07390v3#S3.F4
[fig5]: https://arxiv.org/html/2503.07390v3#S4.F5
[fig6]: https://arxiv.org/html/2503.07390v3#S5.F6
[dataset]: https://arxiv.org/html/2503.07390v3#S4
[appendix]: https://arxiv.org/html/2503.07390v3#S1a
[capture]: https://arxiv.org/html/2503.07390v3#S1.SS3
[textdata]: https://arxiv.org/html/2503.07390v3#S1.SS6
[extract]: https://arxiv.org/html/2503.07390v3#S3.SS1
[eq3]: https://arxiv.org/html/2503.07390v3#S3.E3
[eq4]: https://arxiv.org/html/2503.07390v3#S3.E4
[eq5]: https://arxiv.org/html/2503.07390v3#S3.E5
[eq6]: https://arxiv.org/html/2503.07390v3#S3.E6
[eq8]: https://arxiv.org/html/2503.07390v3#S3.E8
[caf]: https://arxiv.org/html/2503.07390v3#S3.SS4
[experiments]: https://arxiv.org/html/2503.07390v3#S5
[table3]: https://arxiv.org/html/2503.07390v3#S5.T3
[pra]: https://arxiv.org/html/2503.07390v3#S4a
[conclusion]: https://arxiv.org/html/2503.07390v3#S6
[weights]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/README.md#L136-L153
[pairs]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/feeder/loader_PerMo.py#L31-L100
[extractcode]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/model/PersonaBooth.py#L45-L130
[traincode]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/model/PersonaBooth.py#L183-L220
[democode]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/demo.py#L114-L157
[loss]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/model/loss.py#L5-L38
[cafcode]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/model/PersonaBooth.py#L223-L287
[topk]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/model/PersonaBooth.py#L319-L335
[weightcode]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/prepare/download_pretrained.sh#L1-L20
[dependencies]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/README.md#L42-L90
[preprocess]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/data/dataset/smpl2pose.py#L38-L60
[demo]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/demo.sh#L1-L6
[save]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/demo.py#L51-L108
[opt]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/train_loop.py#L21-L79
[evalcode]: https://github.com/Boeun-Kim/PersonaBooth/blob/26089e4c026e26ffe506da6dbe76cb7c453f9ca4/eval_PRA.py#L152-L158
