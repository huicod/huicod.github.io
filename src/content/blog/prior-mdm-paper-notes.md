---
title: "[ICLR2024] PriorMDM：把一个短动作先验组合成长序列、双人互动和多部位控制"
description: "解读 Human Motion Diffusion as a Generative Prior。用同一个预训练 MDM 先验，通过 DoubleTake 生成长动作，用 ComMDM 协调双人互动，再用 DiffusionBlending 组合轨迹与关节控制。"
pubDate: "2026-12-19T16:25:00+08:00"
badge: "Paper"
tags: ["PriorMDM", "Human Motion Diffusion as a Generative Prior", "MDM", "DoubleTake", "ComMDM", "DiffusionBlending", "长动作生成", "双人互动", "动作控制", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">
<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

[HTML 阅读版][html] · [原文 PDF][pdf] · [作者项目页][project] · [官方代码][code] · [ICLR 论文记录][venue]

<details class="paper-meta"><summary>论文信息与阅读范围 · ICLR 2024</summary>

*Human Motion Diffusion as a Generative Prior*。**Yonatan Shafir、Guy Tevet、Roy Kapon、Amit H. Bermano**，来自特拉维夫大学。发表于 ICLR 2024。研究方向是预训练动作扩散模型的复用、长动作生成、双人动作协调和可组合动作控制。

本文按 arXiv v3 和 ICLR 版本解读。原论文共 10 页，实验使用 MDM 作为基础先验。后续官方代码还发布了 50 步模型，约 0.4 秒生成一条样本。这是代码仓库的后续更新，不属于 ICLR 论文中的训练成本结论。原论文没有披露完整 GPU 小时或训练费用。

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**PriorMDM 的核心想法是先把“会生成自然人体动作”的 MDM 当作固定先验，再用组合方法扩展它的能力。** DoubleTake 把短动作接成长动作，ComMDM 让两个先验互相通信，DiffusionBlending 把不同控制模型混合起来。

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

- **领域现状：** MDM 等扩散模型已经能根据文本生成单人的短动作，动作分布自然，训练流程也比从零搭建复杂控制器简单。
- **现有痛点：** 常用动作数据大多只有几秒到十秒，标注动作数量有限。模型因此难以直接生成很长的动作，也很难学习双人互动和多个身体部位同时受控。
- **核心矛盾：** 每增加一种任务都重新训练一个大模型，成本高，训练数据也不够。直接把两个控制信号拼在输入里，又可能让模型忽略轨迹或产生不自然的关节动作。
- **本文目标：** 用一个已有的短动作扩散先验，尽量少的数据和少量新增模块，扩展到长序列、双人互动以及关节和轨迹组合控制。
- **切入角度：** 作者把扩展分成顺序组合、并行组合和模型组合。三条路线分别处理时间上的连接、人物之间的通信，以及多个控制模型之间的协同。
- **核心 idea：** 让基础 MDM 继续负责生成落在自然人体动作分布里的姿态，把新的方法限制在连接邻近动作、交换双人特征或混合去噪预测这些位置。[摘要][abs] · [方法总览][fig1]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

三条路线共用一个预训练 MDM。它接收带噪动作、扩散时间步和条件，预测干净动作。不同之处在于新增模块出现的位置不同。DoubleTake 修改每次采样的时间片连接方式，ComMDM 插入两个 MDM 的 Transformer 中间层，DiffusionBlending 在采样时混合不同微调模型的预测。

<figure class="reading-figure"><a href="/paper-notes/prior-mdm/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/prior-mdm/architecture.svg" width="1080" height="1800" alt="PriorMDM 以预训练 MDM 为共同动作先验，分成 DoubleTake 长序列组合、ComMDM 双人通信组合和 DiffusionBlending 控制模型组合三条路线" /></a><figcaption>本站根据论文图 1–4、式 2–3 和第 3 节重绘。点击可放大。</figcaption></figure>

读图时先看上方的冻结 MDM。左侧是顺序组合，输出前后相接的长动作。中间是两个冻结 MDM 加一个通信块。右侧先为不同控制信号分别微调模型，再在采样时混合它们的去噪预测。橙色虚线表示训练或微调监督，实线表示推理路径。

### 关键设计

**1. DoubleTake 把短动作接成长动作**

设相邻动作片段为 Sᵢ₋₁ 和 Sᵢ，每段由不同文本控制。作者选取约一秒的 handshake，让前一段末尾和后一段开头逐渐对齐。第一轮采样时，所有区间在同一个 batch 中同时生成。每次去噪后，相邻片段的末尾和开头被替换成逐帧平均值。

<div class="equation">τᵢ = (1 − α) ⊙ Sᵢ₋₁[−h:] + α ⊙ Sᵢ[:h]</div>

这一步让每个区间同时看到前后邻居。第二轮把前一段、handshake 和后一段组成 transition sandwich，部分加噪后再去噪。soft mask 让连接区域修改更多，动作主体保留更多。[DoubleTake 方法][doubletake] · [soft blending][soft]

**2. ComMDM 在两个冻结先验之间传递通信信息**

双人动作由两份固定 MDM 分别生成。ComMDM 插在第 n 个 Transformer 层，接收两个人的中间激活，输出修正量并加回各自激活。

<div class="equation">Õᵢ = Oᵢ + ComMDM(Oᵢ, O₃₋ᵢ)</div>

利用人物对称性，作者只学习一个通信修正函数。HumanML3D 的根位置和朝向通常归一化到相同起点，所以 ComMDM 还学习每个人的初始姿态，避免两个人从同一位置开始。两个 MDM 主干保持冻结，只训练通信块。[ComMDM 结构][commdm] · [双人设置][twoperson]

**3. 单控制微调让动作服从轨迹或关节**

原始 MDM 的 inpainting 可能让模型忽略轨迹，或者为了满足根轨迹产生脚滑。作者为每一种基础控制信号单独微调一个 MDM。训练时把指定控制特征的噪声置零，让真实控制特征干净地进入模型。采样时先预测干净动作，再注入给定控制并重新加噪，同时继续把控制特征的噪声置零。[微调算法][finetune]

**4. DiffusionBlending 在采样时组合多个控制模型**

为每种关节组合训练一个模型并不现实。作者把两个已经对齐的扩散模型的预测进行插值。

<div class="equation">G<sup>a,b</sup><sub>s</sub> = G<sup>a</sup> + s × (G<sup>b</sup> − G<sup>a</sup>)</div>

例如，一个模型学习左手轨迹，另一个模型学习根轨迹。采样时按 s = 0.5 混合，就可以尝试同时控制左手和根轨迹。多个控制若互相冲突，线性混合不会自动解决冲突。[DiffusionBlending 公式][blend]

### 一个完整例子

假设用户想生成“跑步 → 深蹲 → 向前大跳”。

1. 三个区间同时进入同一个 MDM。每个区间有独立文本条件，并保留前后约一秒的 handshake。
2. 跑步段末尾和深蹲段开头逐帧平均，深蹲段还与大跳段共享另一段 handshake。
3. 对两个连接处的 transition sandwich 加噪再去噪，soft mask 让连接处修改更多。
4. 如果改成两个人练习格斗，两份冻结 MDM 分别生成角色，ComMDM 交换中间激活，学习出一人出拳时另一人躲避的协调。
5. 如果还要让第一人沿圆形轨迹走、左手挥动，加载 trajectory 和 left-wrist 先验，再用 DiffusionBlending 组合预测。

这个例子显示三种组合解决的是不同维度的问题。DoubleTake 管时间连接，ComMDM 管人物通信，DiffusionBlending 管控制信号合成。

### 训练/推理

- **DoubleTake：** 主要是推理时组合。基础 MDM 在 HumanML3D 上最多训练十秒动作。BABEL 对照实验重新训练 MDM 125 万步，使用单张 NVIDIA RTX 2080 Ti。常用设置是约一秒 handshake，T′ = 700，M<sub>hard</sub> = 0.85，M<sub>soft</sub> = 0.1，b = 10。
- **ComMDM：** 冻结两份 MDM，只训练通信块和可选的初始姿态预测。3DPW 双人数据只有 10 个训练片段和 4 个验证片段，另外补充 5 条文本标注。文本双人生成训练 100,000 步，前缀补全训练 240,000 步，batch size 为 64，使用单张 RTX 2080 Ti。
- **控制模型：** 单控制微调使用 batch size 64、最多 80,000 步，作者报告少于 20,000 步就能得到视觉上可用的结果。每种基础控制仍需单独微调一个模型。
- **官方后续更新：** 代码仓库后来发布了 50 步模型和缓存 CLIP 的加速版本，报告约 0.4 秒生成一条样本。这属于后续实现更新，不能当作原论文的训练配置。

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**DoubleTake 在 BABEL 上的结果**。动作指标来自 70 帧过渡设置，后两列是 30 帧过渡的 FID 和多样性。FID 和多模态距离越低越好，多样性越接近真实分布越好。[原表 1][tab1]

| 方法 | R-precision ↑ | Motion FID ↓ | Motion Div. → | M.-Dist ↓ | Transition FID 70 ↓ | Div. 70 → | Transition FID 30 ↓ | Div. 30 → |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ground Truth | 0.62 | 0.0004 | 8.51 | 3.57 | 0.0008 | 8.23 | 0.0009 | 8.33 |
| TEACH | 0.46 | 1.12 | 8.28 | 7.14 | 3.86 | 7.62 | 7.93 | 6.53 |
| DoubleTake | 0.43 | 1.04 | 8.14 | 7.39 | **1.88** | 7.00 | **3.45** | **7.19** |
| + Transition Emb. + geo. losses | 0.45 | **0.91** | 8.16 | **7.09** | 2.39 | 7.18 | 6.05 | 6.57 |

**HumanML3D 长动作结果**。[原表 2][tab2] 完整 DoubleTake 在 FID 和 transition 指标上优于只做第一轮或只做第二轮的版本。

| 配置 | R-precision ↑ | Motion FID ↓ | Diversity → | M.-Dist ↓ | Transition FID ↓ | Transition Div. → |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Ground Truth | 0.80 | 0.0016 | 9.62 | 2.96 | 0.05 | 9.57 |
| DoubleTake | 0.59 | **0.60** | 9.50 | 5.61 | **1.48** | **8.90** |
| First take only | 0.59 | 1.00 | 9.46 | 5.63 | 2.15 | 8.73 |
| Second take only | 0.59 | 1.09 | 9.34 | 5.57 | 3.22 | 8.35 |
| DoubleTake, b = 20 | 0.59 | 0.84 | 9.74 | 5.60 | 1.56 | 8.73 |
| DoubleTake, M<sub>soft</sub> = 0.2 | 0.59 | 0.90 | 9.69 | 5.66 | 1.50 | 8.77 |

**ComMDM 前缀补全**。[原表 3][tab3] 误差单位是米。给定一秒前缀，预测后三秒。

| 方法 | 根误差 1 / 2 / 3 秒 | 关节误差 1 / 2 / 3 秒 |
| --- | --- | --- |
| MRT | 0.13 / 0.21 / 0.25 | 0.092 / 0.128 / 0.146 |
| ComMDM | 0.19 / 0.26 / 0.30 | 0.147 / 0.167 / 0.176 |
| MDM，无通信 | 0.21 / 0.38 / 0.54 | 0.162 / 0.203 / 0.227 |
| ComMDM，仅通信块 | 0.25 / 0.37 / 0.47 | 0.154 / 0.172 / 0.181 |

MRT 的 L2 误差更低，但论文展示的人评更偏向 ComMDM 的自然动作。单看位置误差可能奖励保持僵硬或贴住前缀的动作。[前缀补全图][prefix]

**控制模型和 DiffusionBlending**。[原表 4][tab4] 指标来自 HumanML3D。

| 控制任务 | 方法 | R-precision ↑ | FID ↓ | Diversity → |
| --- | --- | ---: | ---: | ---: |
| 轨迹 | MDM | 0.63 | 0.98 | 9.04 |
| 轨迹 | Fine-tuned | 0.64 | 0.54 | 9.16 |
| 左手腕 | MDM | 0.63 | 0.82 | 9.31 |
| 左手腕 | Fine-tuned | 0.64 | 0.34 | 9.41 |
| 左手腕 + 轨迹 | MDM | 0.65 | 1.18 | 8.81 |
| 左手腕 + 轨迹 | DiffusionBlending | **0.67** | **0.22** | **9.33** |
| 左手腕 + 右脚 | MDM | 0.63 | 0.81 | 8.84 |
| 左手腕 + 右脚 | DiffusionBlending | **0.67** | **0.18** | **9.35** |

### 消融实验

**DoubleTake 的两轮结构：** 只保留第一轮时 transition FID 为 2.15，只保留第二轮时为 3.22，完整方法降到 1.48。第一轮负责建立整段连接，第二轮负责局部修复。

**handshake 长度：** HumanML3D 中 h = 30 时 R-precision 为 0.60，h = 40 时为 0.58。过长并不稳定，可能让过多原动作被连接约束牵动。

**soft mask 参数：** M<sub>soft</sub> = 0.0 时 transition FID 为 1.72，M<sub>soft</sub> = 0.2 时为 1.50。完全固定片段或修改范围过小，都会让连接修复受限。

**ComMDM 的通信层位置：** 以 3 秒关节误差为例，通信块放在 layer 6 时为 0.176 米，layer 4 为 0.178 米，layer 2 为 0.181 米，layer 0 为 0.180 米。较深的层更有利于双人协调，但差异需要结合语义人评理解。

### 关键发现

1. **DoubleTake 的收益主要出现在连接处。** HumanML3D transition FID 从 first take only 的 2.15 降到 1.48，整段 motion FID 也从 1.00 降到 0.60。
2. **ComMDM 的位置误差并非最优。** MRT 的 L2 误差更低，但作者的 30 人人评中，ComMDM 相对 MRT 的自然度、动作完成和互动得分分别为 79.2%、64.2% 和 76.7%。
3. **DiffusionBlending 让多控制组合更实用。** 左手腕加轨迹时，FID 从直接 MDM 的 1.18 降到 0.22，R-precision 从 0.65 升到 0.67。左手腕加右脚时，FID 从 0.81 降到 0.18。
4. **三种组合的监督成本不同。** DoubleTake 几乎是推理时方法，ComMDM 需要少量双人样本，DiffusionBlending 仍需为每个基础控制任务微调模型。组合减少的是重复训练大模型，不是所有训练成本都消失。

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **先验复用：** 论文把动作自然度留给已经训练好的 MDM，把新任务限制在连接、通信或预测组合层。
- **采样过程可组合：** DiffusionBlending 展示了扩散模型输出可以像 classifier-free guidance 一样在采样阶段做线性组合。
- **评测不只看 L2：** ComMDM 的例子说明，前缀补全的数值误差和人的自然度判断可能不一致。
- **结构化扩展：** 长动作、双人动作和局部控制看起来是三个任务，论文用顺序、并行和模型组合统一描述。

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **长动作的远距离一致性有限。** DoubleTake 只在相邻 handshake 处传递信息，相隔很远的片段可能出现朝向、速度或动作意图漂移。
- **双人互动缺少接触约束。** ComMDM 可以让两个人同步或互相响应，论文没有显式保证手与手、脚与身体等接触的物理有效性。训练数据中未出现的互动类型也难以泛化。
- **控制任务仍需分别微调。** DiffusionBlending 可以组合已有控制模型，新的控制信号仍需要增加微调任务。
- **先验决定上限。** 如果基础 MDM 没学会某个动作或身体关系，组合模块无法凭空补出可靠结果。
- **线性混合不保证控制无冲突。** 多个控制若要求同一关节走相反方向，预测可能互相抵消。

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **[MDM][mdm]：** PriorMDM 直接复用 MDM 的文本动作先验。MDM 负责动作分布，PriorMDM 负责把这个分布接到新的组合任务上。
- **[TEACH][teach]：** 也处理长动作和动作过渡，但需要面向长序列的专门训练。DoubleTake 以短动作先验为基础，在推理时建立双向 handshake 和二次过渡修复。
- **[MRT][mrt]：** 用于前缀动作补全。PriorMDM 的 ComMDM 在误差上未必胜过 MRT，但在人评的自然度和互动上表现更好。
- **[DiffusionBlending][blend]：** 论文提出把不同控制模型的预测作为可混合对象。对动作编辑研究来说，可以先训练可读的单一控制器，再研究组合冲突。
- **启发：** 先做单控制，再做组合控制，最后用同一套解码输出同时检查自然度、控制误差、接触和冲突。

<span id="reading-8" class="reading-anchor"></span>

## 来源

- [arXiv 论文记录][abs] · [HTML 正文][html] · [原文 PDF][pdf] · [ICLR 2024 论文页][venue]
- [作者项目页][project] · [官方代码][code]
- [DoubleTake 章节][doubletake] · [ComMDM 章节][twoperson] · [控制章节][finetune] · [DiffusionBlending 公式][blend]
- [原文表 1][tab1] · [原文表 2][tab2] · [原文表 3][tab3] · [原文表 4][tab4]
- 本站[中文架构图](/paper-notes/prior-mdm/architecture.svg)。核对日期为 2026 年 12 月 19 日。

</div>

[html]: https://arxiv.org/html/2303.01418v3
[pdf]: https://arxiv.org/pdf/2303.01418v3
[abs]: https://arxiv.org/abs/2303.01418
[project]: https://priormdm.github.io/priorMDM-page/
[code]: https://github.com/priorMDM/priorMDM
[venue]: https://proceedings.iclr.cc/paper_files/paper/2024/hash/24161b531db5b1483e1b3842a204860f-Abstract-Conference.html
[fig1]: https://arxiv.org/html/2303.01418v3#S0.F1
[doubletake]: https://arxiv.org/html/2303.01418v3#S3.SS1
[soft]: https://arxiv.org/html/2303.01418v3#S3.F2
[commdm]: https://arxiv.org/html/2303.01418v3#S3.F4
[twoperson]: https://arxiv.org/html/2303.01418v3#S3.SS2
[finetune]: https://arxiv.org/html/2303.01418v3#S3.SS3
[blend]: https://arxiv.org/html/2303.01418v3#S3.E3
[tab1]: https://arxiv.org/html/2303.01418v3#S4.T1
[tab2]: https://arxiv.org/html/2303.01418v3#S4.T2
[tab3]: https://arxiv.org/html/2303.01418v3#S4.T3
[tab4]: https://arxiv.org/html/2303.01418v3#S4.T4
[prefix]: https://arxiv.org/html/2303.01418v3#S4.F6
[mdm]: https://guytevet.github.io/mdm-page/
[teach]: https://arxiv.org/abs/2208.12211
[mrt]: https://arxiv.org/abs/2109.07599
