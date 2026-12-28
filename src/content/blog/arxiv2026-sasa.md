---
title: "[arXiv2026] SASA：让稀疏自编码器学习子空间特征"
description: "解读 Subspace-Aware Sparse Autoencoders for Effective Mechanistic Interpretability。SASA 用组级稀疏、可学习子空间和核范数秩正则，缓解标准 SAE 把多维概念拆成大量方向的问题。"
pubDate: "2026-12-27T18:35:00+08:00"
badge: "Paper"
tags: ["SASA", "Subspace-Aware Sparse Autoencoder", "模型可解释性", "语言模型", "表示学习", "Sparse Autoencoder", "GPT-2", "Mistral-7B", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">
<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

[HTML 阅读版][html] · [原文 PDF][pdf] · [官方代码][code] · [arXiv 记录][abs]

<details class="paper-meta"><summary>论文信息与阅读范围 · arXiv 2026</summary>

*Subspace-Aware Sparse Autoencoders for Effective Mechanistic Interpretability*。**Seyed Arshan Dalili、Mehrdad Mahdavi**，Pennsylvania State University。arXiv:2606.06333v2，2026 年 11 月 6 日，CC BY 4.0。

本文属于大语言模型机制可解释性，不是人体动作生成论文。文章按 v2 全文解读，重点包括 feature splitting 的理论原因、SASA 结构、样本复杂度、GPT-2 / Mistral-7B 实验和 activation intervention。论文报告了单张 A100 80GB 的运行配置，但没有给出完整训练时长或 GPU-hours。

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**SASA 把 SAE 的基本解释单位从一个 decoder 向量改成一个可学习的低维子空间组。** 组级 Top-s 门控决定哪些概念出现，组内多个坐标描述概念状态，核范数让每个组自动选择有效秩。这样可以减少标准 SAE 把月份、星期、地理位置等多维概念拆成很多近似 latent 的 feature splitting。

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状：** 机制可解释性常用 Sparse Autoencoder 从 LLM 的 residual-stream activation 中学习稀疏字典。输入激活经过 encoder 后，只保留少数 latent，再用 decoder 重建原激活。

**现有痛点：** 标准 SAE 的每个 latent 只有一个 decoder direction。如果“月份”在模型中表现成一个圆环，单根方向只能覆盖圆环的一小段，最终会出现很多近似方向分别响应不同月份。

**核心矛盾：** 真实概念可能有多个内部自由度，但稀疏惩罚按 scalar coordinate 计数。为了降低重建误差，优化器有动力增加方向并把一个概念分片，即使这些方向的总 span 没有变大。

**本文目标：** 在保持稀疏和重建能力的同时，让一个解释单元能够承载一个完整的多维 feature subspace，并减少 absorption、碎片化和解释时需要手动聚合 latent 的问题。

**切入角度：** 把 decoder 划分成 K 个宽度为 r 的组。组内使用多个坐标，组外用 Top-s gate 稀疏选择。核范数正则控制每个组的有效秩，让一维概念不必浪费整个宽度，多维概念也不会被压成一根方向。

**核心 idea：** 先计算每个组的 r 维预激活，再按组范数选出 s 个组。一个 active group 通过 `D_k a_k` 重建一个低维特征，训练同时优化重建误差、组的核范数和 dead-coordinate 辅助损失。

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

SASA 的输入是某一层、某个 token 位置的 LLM 激活 `h ∈ R^d`。分组 encoder `E` 产生 K 个 `r` 维预激活 `p_k = E_k h`。Top-s 门控只保留范数最大的 s 个组，其他组的整块坐标置零。组 decoder `D_k` 将 active group 映射回模型激活空间并求和得到 ĥ。训练时再通过核范数和辅助残差分支约束组的秩与坐标利用率。

<figure class="reading-figure"><a href="/paper-notes/arxiv2026-sasa/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/arxiv2026-sasa/architecture.svg" width="1200" height="930" alt="SASA 从 LLM 激活经过分组编码器、Top-s 门控和组解码器得到重建，并用重建损失、核范数和 dead-coordinate 辅助损失训练" /></a><figcaption>本站依据论文图 1、第 4 节和附录 B–D 重绘。点击可放大，图为教学示意而非作者原图。</figcaption></figure>

读图时先沿上方主链看推理。左侧激活被划成 K 个组，每组有 r 个坐标，Top-s 根据组范数选组，选中的组一起解码。下方三张橙色卡片是训练约束，右下方绿色卡片是解释和干预结果。实线是重建路径，虚线是训练支路。

### 关键设计

1. **多维 superposition 假设：一个 feature 是一个子空间**

   论文把 LLM 激活写成 `h = Σᵢ Vᵢ zᵢ + ξ`。Vᵢ 的列空间是第 i 个 feature 的子空间，zᵢ 是该概念在当前样本中的坐标。多个 feature 可以叠加，只有少数 zᵢ 非零。这个假设允许“月份”有一个环形内部结构，而不要求每个月份都对应一个独立方向。

2. **Feature splitting 的覆盖数解释**

   如果一个 dᵢ 维 feature 每次最多只允许 k<dᵢ 个方向同时激活，想用方向字典覆盖半径 t 的 feature sphere，所需 decoder atoms 数量至少按 `Ω((t/ε)^((dᵢ−k)/k))` 增长。k≥dᵢ 时，dᵢ 个正交基就可以覆盖整个子空间。这个结论解释了为什么 scalar SAE 在高维 feature 上会付出指数级方向数量。

3. **组级 Top-s 门控：把稀疏从坐标移到 feature 组**

   每个组有 `p_k = E_k h ∈ R^r`。Top-s 选择 `||p_k||₂` 最大的 s 个组，active code 设为 `a_k=p_k`，其余组为零。于是一个概念的 r 个坐标只消耗一个 active group，而不是 r 个彼此独立的稀疏名额。

4. **核范数秩正则：让有效维度自适应**

   训练目标包含 `λ_dim Σ_k ||D_k E_k||_*`。如果某组只对应一维概念，核范数倾向于让它的有效秩变低。如果一个概念需要八维变化，正则不会强行把它压成一维。作者的 synthetic ablation 显示，一维匹配组的有效秩可从 7.1 降到 4.2，而八维匹配组仍保留约 7.9。

5. **dead-coordinate 辅助损失：给长期不用的坐标一个学习机会**

   Top-s gate 可能让部分坐标长期不被激活。作者把当前重建残差 `r=h−Da(h)` 冻结为目标，再从 dead coordinates 中选出预激活最大的坐标去重建残差。这个支路不改变主 gate 的稀疏定义，主要用于减少死坐标并提高组内容量利用率。

6. **解释与干预都以 group 为单位**

   解释时用 `||a_k||₂` 作为 feature intensity，组内解码贡献的方向和 PCA 坐标用于分析 concept state。干预时可以沿一个 SASA group 的子空间移动，再把修改后的 activation 送回 LLM。论文用月份和星期的环形表示测试这种移动是否改变模型的下一个 token 预测。

### 一个完整例子

假设 GPT-2 在句子 “January comes before …” 的月份 token 处形成一个 activation。标准 SAE 可能让 January、February 和其他月份分别落在一串近似 decoder directions 上。SASA 先让一个 group 的六个坐标共同响应，再把每个月份投影到这个 group 的不同位置。沿环形坐标移动到 February 的位置，模型对月份类输出的概率会提高；移动到 weekday 的另一个组，则会提高星期类输出。这个例子展示了 group intensity 和 group-internal coordinate 的分工。

### 训练/推理

- **GPT-2：** 使用 layer 7 residual-stream activation、OpenWebText、context length 128 和 300M training tokens。主配置为 `K=4096, r=6, s=20`，等效 scalar sparsity `l0=120`。匹配的 vector SAE 使用 24,576 decoder columns。
- **Mistral-7B：** 使用 layer 8 activation、Pile、context length 512 和 500M training tokens。主配置为 `K=4096, r=8, s=10`。比较对象是公开的 65,536-column SAE。
- **优化：** Adam，无 weight decay。GPT-2 学习率 4e-4，Mistral 学习率 2e-4，token batch size 4096，warmup 1000 步，最后五分之一训练过程线性衰减。实验使用单张 A100 80GB。
- **评测：** 重建看 CE、KL 和 explained variance。解释质量看 first-letter / concept-family absorption 和 member prediction。还用 SAEBench AutoInterp 评估自动解释，并做月份、星期、地理概念等 activation intervention。
- **成本边界：** 原文披露了单张 A100 和 token 数，没有披露每项实验的训练时长或 GPU-hours。论文明确指出 activation acquisition 是主要成本来源，因此不能把 token 数直接换算成总费用。

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**重建配置，原文附录 D.1 表 3–4。** SASA 在 GPT-2 上使用更窄的 decoder width 和更少 training tokens，在 Mistral 上也用约一半 token。

| 模型 | 方法 | Decoder width | Training tokens | CE ↑ | KL ↑ | Explained variance ↑ |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| GPT-2 | ReLU SAE | 24,576 | 300M | 98.0 | 98.0 | 99.1 |
| GPT-2 | SASA | 12,288 | 150M | 97.1 | 97.0 | 98.8 |
| Mistral-7B | Published SAE | 65,536 | 1B | 94.1 | 93.2 | 96.7 |
| Mistral-7B | SASA | 32,768 | 500M | 95.1 | 95.3 | 98.6 |

**GPT-2 first-letter benchmark，原文表 5。** 数值为 absorption，越低越好。

| 方法 | Mean absorption，l0=120 | Full absorption，l0=120 |
| --- | ---: | ---: |
| TopK | 21.7% | 22.8% |
| BatchTopK | 25.3% | 21.4% |
| Matryoshka | 37.5% | 35.0% |
| SASA | **11.3%** | **8.7%** |

**GPT-2 十类 concept family，原文表 6。** family 例子包括 weekdays、months、countries、cities、numbers、colors、directions、seasons、languages 和 animals。

| 方法 | Mean absorption ↓ | Full absorption ↓ | Member prediction ↑ |
| --- | ---: | ---: | ---: |
| TopK | 52.7% | 25.0% | 66.1% |
| BatchTopK | 55.2% | 29.6% | 63.0% |
| Matryoshka | 46.4% | 25.2% | 57.7% |
| SASA | **23.9%** | **10.9%** | **86.2%** |

**Mistral-7B 概念吸收，原文表 5。** 公开 ReLU SAE 的 mean/full absorption 为 66.1% / 17.0%，SASA 降到 **25.9% / 4.4%**。

### 消融实验

**feature dimension：** 在 synthetic feature dimension 为 16、l0 从 64 降到 32 时，标准方向字典需要的 TopK atoms 从 31.8 增到 646.8，说明 scalar sparsity 越紧，feature splitting 越严重。

**核范数秩正则：** 对一维匹配组，有正则时 effective rank 约从 7.1 降到 4.2；对八维匹配组仍保持约 7.9。该项让 rank 随 feature 复杂度变化，而不是给所有 group 固定同一维度。

**组宽 r：** 在 GPT-2、l0=120 下，r=6 的 family absorption 为 25.5%，r=2 时升到 51.4%，r=8 时降到 36.6%。小组可以激活更多 group，未必能完整承载多维 feature，因此 group width 需要和 feature dimension 一起选。

**匹配字典宽度：** 在 24,576 和 49,152 columns 的测试中，SASA 在各个测试 sparsity 下都取得最低或接近最低的 family absorption。随着 width 变大，SASA 的优势仍然存在，但重建和解释指标并不总是同步变化。

**AutoInterp：** SASA 的自动解释准确率约 83.2%，低于 vector baselines 的 86.3–88.4%。作者认为一个 group 同时包含相关概念的多个内部状态，单条自动文字描述更难覆盖整个 group。这是“更完整的子空间”带来的解释粒度取舍。

### 关键发现

1. **SASA 显著减少了概念吸收。** GPT-2 的 first-letter 和十类 concept-family absorption 均低于 vector baselines，说明相关概念更少被无关 latent 偷走。
2. **重建有小幅代价。** GPT-2 CE 从 vector baselines 的约 99.6–99.7 降到 98.7。SASA 的主要收益在解释单元的一致性和 member prediction，而不是每个重建指标都最高。
3. **组内坐标保留语义变化。** 月份和星期在 Mistral-7B activation 中形成环状结构，沿环形方向干预能够改变相应 token 预测。这个结果把“几何可视化”推进到了一次受控 intervention。
4. **token budget 可以减少，但 activation acquisition 仍昂贵。** GPT-2 使用 150M tokens 的 SASA 配置，Mistral 使用 500M tokens，但每个 token 仍需要跑一次基础 LLM 以获得 activation。

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **把稀疏单位和 feature 几何对齐：** 一个 group 可以保留一个概念的多个状态，避免把“概念本体”和“概念变化”混在一堆 scalar latents 中。
- **核范数提供自适应复杂度：** group width 是容量上限，effective rank 才是实际使用的维度。
- **理论和工程相互对应：** covering number 解释为什么方向式 SAE 会碎片化，Top-s group gate 则直接从结构上移除了这种激励。
- **评测覆盖解释流程：** 论文同时测重建、吸收、成员预测、自动解释和因果干预，避免只用一个 proxy 指标判断 SAE 好坏。

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

1. **理论依赖理想化单特征模型：** 单组恢复和样本复杂度结论建立在低维子空间、均匀采样和特定门控条件上。多 feature 叠加时，amortized encoder 能否正确选组并没有完整理论保证。
2. **Top-s 不是完全无偏的选择器：** 组宽、s 和 l0 之间存在耦合，换一个 sparsity budget 可能改变 absorption 和 member prediction 的排序。
3. **自动解释分数下降：** group 里可能包含一个概念的连续值或相关成员，单个文本标签不容易概括它。后续需要支持“组 + 内部坐标”的解释器。
4. **重建性能存在取舍：** SASA 的解释一致性更好，但 CE/KL 并非所有设置都超过 vector SAE。若任务只要求精确重建，SASA 的优势需要和额外 group 结构一起评估。
5. **成本披露不完整：** 论文给出 A100 80GB 和 token budget，但没有给每个实验的运行时或 GPU-hours。实际成本还取决于生成 activation 的基础模型推理吞吐。

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **[Sparse Autoencoders](https://arxiv.org/abs/2309.08600)：** 以 scalar decoder directions 为解释单位。SASA 在其重建框架上加入 group decoder、Top-s gate 和 rank regularizer。
- **[Scaling and Evaluating Sparse Autoencoders](https://arxiv.org/abs/2406.04093)：** 代表 TopK、BatchTopK 等向量式稀疏基线。SASA 的 absorption 和 member prediction 表明相同 scalar budget 下，结构化组可能更稳定。
- **[Multi-dimensional Linear Representation Hypothesis](https://arxiv.org/abs/2502.01437)：** 提供“概念可能是子空间或环形结构”的表示假设。SASA 把这个假设落实到 encoder / decoder 和训练目标中。
- **[Structuring Sparsity](https://arxiv.org/html/2606.25234)：** 面向 DINOv3、InceptionV1 和 SDXL 的视觉版本，使用 Block-Sparse Featurizers、MDL 和 manifold steering。SASA 面向语言模型激活，重点是 feature splitting、吸收和 token 预测。
- **启发：** 对时间、动作或语言表示做稀疏分解时，不能默认一个语义单元只有一个方向。组内坐标可以承载时间位置、强度、姿态或语义成员，组级稀疏则负责决定哪个单元被激活。

<span id="reading-8" class="reading-anchor"></span>

## 来源

- [arXiv 论文记录][abs] · [HTML 正文][html] · [原文 PDF][pdf]
- [官方代码仓库][code]
- 原文第 3 节给出 feature splitting 理论，第 4 节定义 SASA，第 5 节给出样本复杂度，第 6 节和附录 D 给出 GPT-2 / Mistral-7B 实验。
- 本站[中文架构图](/paper-notes/arxiv2026-sasa/architecture.svg)。阅读版本核对日期为 2026 年 12 月 27 日。

</div>

[html]: https://arxiv.org/html/2606.06333
[pdf]: https://arxiv.org/pdf/2606.06333
[abs]: https://arxiv.org/abs/2606.06333
[code]: https://github.com/arshandalili/sasa
