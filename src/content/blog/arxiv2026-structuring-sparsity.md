---
title: "[arXiv2026] Structuring Sparsity：用块稀疏恢复视觉概念流形"
description: "解读 Structuring Sparsity。论文把稀疏表示的基本单位从单个方向换成小型方向块，用 Block-Sparse Featurizers 恢复视觉概念的低维几何，并用于 DINOv3、InceptionV1 和 SDXL。"
pubDate: "2026-12-27T18:30:00+08:00"
badge: "Paper"
tags: ["Structuring Sparsity", "Block-Sparse Featurizer", "视觉表示", "模型可解释性", "表示学习", "DINOv3", "SDXL", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">
<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

[HTML 阅读版][html] · [原文 PDF][pdf] · [官方代码][code] · [arXiv 记录][abs]

<details class="paper-meta"><summary>论文信息与阅读范围 · arXiv 2026</summary>

*Structuring Sparsity: Block-Sparse Featurizers Capture Visual Concept Manifolds*。**Thomas Fel、Matthew Kowal、Mozes Jacobs、Dron Hazra、Usha Bhalla、Lee Sharkey、Lucius Bushnaq、Satchel Grant、Tal Haklay、Thomas Icard、Can Rager、Michael Pearce、Daniel Wurgaft、Aiden Swann、Fenil Doshi、Siddharth Boppana、Curt Tigges、Nick Cammarata、Thomas Serre、Vasudev Shyam、Owen Lewis、Thomas McGrath、Jack Merullo、Ekdeep Singh Lubana、Atticus Geiger**。arXiv:2606.25234，2026 年 6 月 23 日，CC BY 4.0。

本文属于视觉表示分解与模型可解释性方向，不是人体动作生成论文。文章按 arXiv v1 全文解读，重点放在表示假设、块稀疏架构、MDL 评测、概念流形发现和 SDXL steering。论文没有披露完整 GPU 小时或费用。

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**Structuring Sparsity 认为视觉概念常常是低维的连续区域，而不是激活空间中的一根箭头。** 论文提出三种 Block-Sparse Featurizer（BSF），把若干方向组成一个可稀疏选择的块，既描述“概念有没有出现”，也描述“概念在块内处于什么状态”。在 toy manifold、DINOv3、InceptionV1 和 SDXL 上，块结构能以更短的描述恢复和操控这些概念。

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状：** 稀疏自编码器（SAE）通常把神经网络激活分解为少数 decoder direction。每个方向被当作一个可解释特征，再用激活大小表示它在当前样本中的强弱。

**现有痛点：** 视觉概念会随姿态、方向、光照、形状或局部细节连续变化。若强迫一个概念只能由一根方向表达，算法可能把一个连续概念切成很多局部方向，解释者只能把一串近似重复的特征重新拼在一起。

**核心矛盾：** 表示的真实几何可能是低维流形，但稀疏先验把基本单位设成单个坐标。单方向有利于简单的稀疏优化，却无法自然表达块内的连续变化。

**本文目标：** 找到与“激活是少数低维流形之和”这一生成假设相匹配的分解器，并验证它是否比方向式 SAE 更紧凑、更忠实，也更适合做可解释干预。

**切入角度：** 作者借用 structured sparsity / group sparsity，把方向按组组织起来。块外使用稀疏，块内保留多个有符号坐标，让同一概念的不同状态共享一个解释单元。

**核心 idea：** 先用线性编码器得到 G 个 b 维块，再只保留范数最大的 k 个块。解码时一个块贡献一个低维向量，块范数用于定位概念，块内坐标用于沿概念流形移动。

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

给定视觉模型激活 x，BSF 使用线性编码器得到分块代码 z。每个 z_g 属于 R^b，表示一个候选概念及其内部坐标。块选择只看 ||z_g||₂，因此对块内坐标旋转不敏感。保留下来的块经线性解码器重建 x̂，并可进一步用于概念可视化或扩散模型的 activation steering。

<figure class="reading-figure"><a href="/paper-notes/arxiv2026-structuring-sparsity/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/arxiv2026-structuring-sparsity/architecture.svg" width="1200" height="900" alt="Structuring Sparsity 的块稀疏特征器从视觉模型激活出发，经过线性编码、块稀疏选择和线性解码，再用于概念流形解释与 SDXL steering" /></a><figcaption>本站依据论文第 2–6 节、图 1–15 和附录 D 重绘。点击可放大，图为教学示意而非作者原图。</figcaption></figure>

读图时先沿上方主链走一遍。输入激活被编码成多个小块，top-k 或 soft-threshold 只选择少数块，解码后得到重建激活。中部三张橙色卡片是三种实现，底部三个绿色卡片是解释和应用。实线表示编码与解码，虚线表示训练约束或下游使用。

### 关键设计

1. **混合流形生成假设：用少数低维概念相加得到激活**

   论文把激活写成 `x = Σᵢ mᵢ + ε`，其中每个 mᵢ 来自一个低维流形 Mᵢ，样本只激活少数流形。若某个概念是“不同方向的曲线”或“不同强度的光照”，它的内部坐标需要连续变化，块表示就比一根方向更贴合这个假设。块稀疏的先验是块之间少、每个块内部可以有多个坐标。

2. **块投影：把稀疏施加在概念块上**

   对每个块计算 `||z_g||₂`，只保留最大的 k 个块。这个操作是 block Top-k 投影，块内的 b 个坐标一起保留。它把“是否有这个概念”与“概念在什么状态”分开，避免为了覆盖一个流形而用多个彼此接近的 scalar latent。

3. **Vanilla、Grassmannian 和 Group Lasso 三种实现**

   **Vanilla BSF：** 线性 encoder 和 decoder，加上逐样本的 block Top-k。它最接近普通 Top-k SAE，只是把一个 scalar atom 替换成 b 维块。

   **Grassmannian BSF：** 令每个 decoder block 满足 `D_g D_gᵀ = I`，encoder 使用 decoder 的转置。块成为一个正交子空间 chart，训练时周期性投影回 Stiefel manifold。这个版本直接把块解释成几何子空间。

   **Group Lasso BSF：** 对每个块使用 `sh_θ(z_g) = max(1 − θ / ||z_g||₂, 0) z_g`，并加入 `λ ||z||₂,₁`。它以连续方式学习活动块，不要求预先固定恰好有多少块被选中。

4. **两种分辨率读取一个块**

   块范数是低分辨率读法，它告诉我们某个概念在图像的哪个 patch 出现。块内贡献的 PCA 坐标是高分辨率读法，把前三个主成分映射成颜色后，可以观察“概念内部如何变化”。例如同一个脸部块可以在不同坐标区域显示鼻子和眼睛等细节，而不需要拆成两个毫无关系的方向。

5. **MDL 与 stable rank 共同估计概念维度**

   重建误差随着块变大而下降，单看 R² 不能公平比较不同 featurizer。论文因此用 minimum description length，把支持集合、块代码、残差和字典参数的编码长度加在一起。对于 DINOv3，块维度为 2–4 时描述通常更短，stable rank 也稳定在 2–4，说明给块分配到 16 维并不会让概念真的使用满 16 维。

6. **从发现流形到控制生成**

   在 SDXL 中，作者先训练 Grassmannian BSF，找到与 pretzel、帽子、人物或咖啡等概念对应的块，再固定扩散过程中的某个块贡献，沿块内部坐标移动。生成结果随坐标连续变化，提供了比“打开/关闭一个方向”更细的概念控制。

### 一个完整例子

以 InceptionV1 的曲线检测为例。输入一组不同方向的曲线图像，普通神经元或 Top-k SAE 往往把方向圆环切成许多局部扇区。BSF 先用一个块的范数覆盖整组方向，再把块内坐标投影到主成分空间。沿方向角变化，块内点形成一个连续环，并且还能看到一阶、二阶、三阶 Fourier mode。这样一个块同时回答两个问题，是否检测到曲线，以及曲线处于哪个方向。

### 训练/推理

- **Toy manifold：** 生成 3×10⁵ 个训练样本和 10⁵ 个 held-out 样本，激活由 1D segment、circle、disk、sphere、torus 等流形稀疏相加构成。三类 BSF 与 TopK SAE、SMixAE、MFA 一起用 Adam 训练数百 epoch。
- **DINOv3：** 在最终层 ViT-B patch activation 上训练，激活维度为 768。论文扫描 block dimension、字典宽度和活动块数，训练 3 个 epoch，batch size 8192，学习率从 1e-4 余弦降到 1e-5，warmup 2000 步。
- **SDXL：** 在指定中间层训练 Grassmannian BSF，再在扩散采样的前几步固定或移动目标块。这里的 steering 是解释性干预演示，不是重新训练 SDXL。
- **成本边界：** 论文披露了数据规模和优化设置，没有披露完整 GPU 数量、训练时长或 GPU-hours，因此不能从文中计算可靠费用。

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**Toy manifold 恢复，原文第 3.1 节和图 4–5。** 指标是每个真实因子由单个恢复块重建的 R²，oracle ceiling 约为 0.99。

| 方法 | Per-block R² | 对流形的表现 |
| --- | ---: | --- |
| Vanilla / Grassmannian / Group Lasso BSF | 0.93–0.97 | 能恢复单个低维因子 |
| TopK SAE（b=1） | 约 0.53 | 把一个流形打散成局部方向 |
| SMixAE | 约 0.71 | 低于块稀疏版本 |
| MFA | 约 0.38 | 混合模型不能表达多个因子的加和 |

**DINOv3 表示压缩，原文第 3.3–3.4 节和图 7–8。** 在相同失真目标下，b>1 的块描述长度低于 b=1 的方向式 SAE。所有三种 BSF 的有效 stable rank 大多落在 2–4，平均约 3 维，即使允许 b=16 也不会用满容量。

**视觉概念发现，原文第 4–5 节。** InceptionV1 的曲线块覆盖完整方向圆环，并携带额外 Fourier modes。DINOv3 中发现了跨物体稳定的光照和阴影块，以及空间上连贯、类别选择性的视觉概念。

**SDXL steering，原文第 6 节。** 在 pretzel、hat、person、coffee 等概念对应的块中移动内部坐标，生成图像沿概念子空间连续变化。论文用生成图和自然图 patch 对照展示语义一致性，没有把这一演示等同于完整的因果解释。

### 消融实验

**块维度：** 在 DINOv3 上把块容量从 1 增到 16，MDL 最优区间仍在 2–4，stable rank 也在相同范围饱和。更大的块只增加可用容量，没有让平均概念维度同步变大。

**SMixAE 修复：** 原始 SMixAE 在 toy 上约为 0.71。移除 LeakyReLU 使代码保留符号，并把 batch-level routing 换成逐样本的 block projection 后，R² 提升到约 0.85。作者把它作为对块稀疏先验的诊断性修复，没有把它列为新的主方法。

**MFA 解码：** MFA 原生的 convex combination 假设一次只选择一个组件，toy 上约为 0.38。把学习到的子空间改成 additive decode 的启发式版本后约为 0.88，但这已经改变了 MFA 的生成假设，论文将其作为分析结果。

**任务失真阈值：** 对 DINOv3 激活做渐进量化后，分类和分割在 R² 约 0.8 仍基本保持，深度估计要到 R² 约 0.9 才能保留 95% 的性能。论文因此用任务相关的失真地板来读取 MDL，而不是只用一个固定重建误差。

### 关键发现

1. **块结构确实解决了 toy 中的流形拆分。** BSF 接近 oracle，方向式 SAE 的单块恢复明显下降，说明“块”不是单纯增加参数量，而是改变了基本解释单位。
2. **视觉概念的有效维度很小。** DINOv3 平均约三维，支持用小块承载连续概念，也解释了为什么过大的 block dimension 只带来额外编码负担。
3. **重建准确不等于解释正确。** 字典更宽、活动块更多都会提高 R²，因此作者用 MDL、stable rank、可视化和下游 steering 组合判断，而没有把最高 R² 当作唯一结论。
4. **SDXL 结果是可解释控制的证据。** 沿一个块内坐标移动能产生连续图像变化，但它仍然只说明该块具有可用的语义控制性，不能证明所有因果因素都被完整分离。

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **解释单位升级：** 从一个方向改为一个小型子空间，使概念的存在和概念内部变化可以同时表达。
- **MDL 作为比较标准：** 当不同方法拥有不同的重建自由度时，用描述长度衡量表示是否紧凑更公平。
- **发现与控制相连：** 同一个块既能用于 patch 级可视化，也能用于 SDXL 的连续 steering，减少了“解释图”和“干预实验”之间的断层。
- **结构化先验可迁移：** 论文把 block sparsity 作为一种表示假设，三种具体 BSF 只是不同实现，便于后续替换编码器或正则项。

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

1. **生成假设仍是理想化的：** 实际网络激活未必严格是少数低维流形的加和，论文展示的是与数据相容的证据，不是对真实生成机制的证明。
2. **块基底不唯一：** 块内可以发生正交旋转，概念坐标的命名仍要依赖自然图像、探针和 feature visualization。
3. **复杂重叠流形尚未解决：** 固定块支持和线性 span 对重叠、非线性或强纠缠的概念可能不够，需要更灵活的 overlapping group 或非线性 chart。
4. **下游控制范围有限：** SDXL steering 只演示了若干概念，尚未证明在大规模生成任务中能稳定保持文本条件、构图和图像质量。
5. **训练成本披露不足：** 论文给出样本数、batch 和学习率，却没有给出 GPU-hours，复现实验的总成本仍需自行测量。

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **[Sparse Autoencoders](https://arxiv.org/abs/2309.08600)：** 以单个 decoder direction 作为原子。Structuring Sparsity 保留稀疏重建框架，把原子改成可携带内部几何的 block。
- **[Interpretability as Compression](https://arxiv.org/abs/2410.11179)：** 提供用描述长度比较解释器的思路。本文将支持、代码、残差和字典一起计入 MDL，并用任务失真地板校准比较。
- **[InceptionV1 curve visualization](https://distill.pub/2020/circuits/curve-circuits/)：** 过去常把曲线检测看成许多局部神经元。本文用一个块重新组织这些方向，并显式展示曲线方向的连续环和高阶 Fourier mode。
- **[SASA](https://arxiv.org/html/2606.06333)：** 与本文同样把稀疏单元扩展到子空间，但 SASA 面向 GPT-2 和 Mistral 的语言激活，使用 group gate 与核范数秩正则。两篇论文共同说明“特征可能是形状或子空间”，但视觉 BSF 的三种实现和 MDL 分析针对的是视觉表示。
- **启发：** 对视觉、语言和动作表示都可以先问“一个语义单元是否具有内部坐标”。若答案是肯定的，稀疏选择应发生在单元之间，单元内部再负责表达姿态、时间、强度或形状变化。

<span id="reading-8" class="reading-anchor"></span>

## 来源

- [arXiv 论文记录][abs] · [HTML 正文][html] · [原文 PDF][pdf]
- [官方代码仓库][code]
- 原文第 2–3 节和附录 D 负责生成假设与 BSF 定义，图 4–8 负责 toy / MDL / 维度分析，图 11–15 负责 InceptionV1、DINOv3 和 SDXL 应用。
- 本站[中文架构图](/paper-notes/arxiv2026-structuring-sparsity/architecture.svg)。阅读版本核对日期为 2026 年 12 月 27 日。

</div>

[html]: https://arxiv.org/html/2606.25234
[pdf]: https://arxiv.org/pdf/2606.25234
[abs]: https://arxiv.org/abs/2606.25234
[code]: https://github.com/goodfire-ai/block-sparse-featurizer
