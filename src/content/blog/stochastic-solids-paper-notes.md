---
title: "[SIGGRAPHAsia2026] Stochastic Solids：一条射线穿过高斯，表面究竟在哪里？"
description: "解读 Grounding Gaussian Splatting Geometry with Stochastic Solids（预印本题名 Geometry-Grounded Gaussian Splatting）。从卡车边缘的深度错误出发，推导高斯空置概率、连续透射率与中值深度，核对 DTU、Tanks & Temples 及法线消融。"
pubDate: "2026-12-07T16:25:00+08:00"
badge: "Paper"
tags: ["Stochastic Solids", "Grounding Gaussian Splatting Geometry with Stochastic Solids", "Geometry-Grounded Gaussian Splatting", "SIGGRAPH Asia 2026", "3D Gaussian Splatting", "三维重建", "多视图几何", "中值深度", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML 全文][html] · [同版 PDF][pdf] · [正式发表记录][doi] · [作者演示][project] · [代码][code]

<details class="paper-meta"><summary>论文信息与版本 · SIGGRAPH Asia 2026</summary>

正式题名为 <em>Grounding Gaussian Splatting Geometry with Stochastic Solids</em>，作者为香港科技大学的 Baowen Zhang、Chenxing Jiang、Heng Li、Shaojie Shen、Ping Tan，收录于 SIGGRAPH Asia 2026 Conference Papers。公开的 arXiv v2（2026 年 1 月 27 日）和作者项目页沿用早期题名 <em>Geometry-Grounded Gaussian Splatting</em>。以下公式、图号、表号与数值对应可逐页核对的 16 页预印本；正式出版记录列为 12 页。[会议日程][venue] · [出版记录][doi] · [预印本版本记录][abs]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

3D Gaussian Splatting 能画出一辆卡车，可一条擦过货厢栏杆的射线，究竟应该把表面放在哪里？作者把每颗高斯解释为一个**空间中各点有一定概率被占据的不透明实体**，再沿射线寻找「走到这里仍未被挡住的概率恰好降到一半」的位置。这给出了可求导的深度，也让从不同相机看到的栏杆更容易在三维空间对上。[原文图 2][fig2] · [深度与重建对比][fig4]

<figure class="paper-figure"><a href="/paper-notes/stochastic-solids/depth-comparison.png"><img src="/paper-notes/stochastic-solids/depth-comparison.png" width="2034" height="301" alt="同一辆卡车的输入照片和三种深度反投影。货厢栏杆边缘的放大图里，PGSR 的点向外散开，GOF 可见层状变化。" /></a><figcaption>作者原图 4。后三栏把各自的深度反投影成三维点，再从侧面观察。对照货厢栏杆和驾驶室门上的放大框，可以分别看出轮廓旁的散点与表面上的阶梯。点击可看大图。来源为 Baowen Zhang 等人的 <a href="https://arxiv.org/html/2601.17835v2#S4.F4">arXiv v2</a>，按 <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> 原样转载。</figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　给一组已知相机位置的照片，3DGS 为每个场景拟合大量带有位置、尺度、朝向、颜色和不透明度的高斯。投影到新视角后，从近到远合成各高斯对像素的贡献，就能得到一张新照片。[原文 §3.1][gs]

**现有痛点**　若一个像素同时收到近处栏杆与远处地面的贡献，按权重平均两者的深度，可能把三维点放在栏杆和地面之间。另一种做法是累加遮挡直到超过一半，直接选中那颗高斯的代表深度。邻近像素若恰好换了一颗高斯，表面上就会出现台阶。[原图 4][fig4] · [原图 5][fig5]

**核心矛盾**　一个像素的不透明度告诉我们，光穿过整颗高斯后总共被挡掉多少。仅凭这个总数，可以构造许多种遮挡分布，它们画出的单颗高斯颜色相同，给出的内部深度却不同。[原文 §4.1][solid]

**本文目标**　在保留高斯光栅化效率的前提下，从同一组高斯求出细致的深度，让多视角的深度能共同约束表面，最终提取静态场景网格。[原文 §4.3][opt] · [实验设置][experiments]

**切入角度**　把实体边界看作带有不确定性。每种可能的实体都有清楚的内外，许多可能形状叠在一起，空间中的一点就有了「落在实体外面」的概率。已有的随机几何理论把这种概率和光沿某个方向的衰减联系了起来。[Objects as Volumes][miller] · [原文 §3.2][stoch]

**核心 idea**　先要求这套几何解释能够还原单颗高斯的原始渲染，再从中推导光穿行到任意深度时的透射率。总遮挡量仍与原来的像素响应吻合，同时有了一条可以查询、求交和求导的连续曲线。[原文 §4.1–4.2][solid]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

已标定的多视角照片共同监督一组场景高斯。颜色和法线走熟悉的光栅化路径；深度走另一条路径，在每条像素射线上组合高斯的连续衰减，求出透射率降到 0.5 的位置。训练时，深度进入法线与跨视角损失，梯度再更新这些高斯。场景拟合完成后，用深度图或多视角透射率提取网格。[原文图 2][fig2] · [方法 §4.3][opt]

<figure class="paper-figure"><a href="/paper-notes/stochastic-solids/architecture.svg"><img loading="lazy" src="/paper-notes/stochastic-solids/architecture.svg" width="760" height="1095" alt="从多视角照片得到场景高斯，颜色与法线分支沿用光栅化，深度分支计算连续透射率的中值，随后用于训练反馈与网格提取。" /></a><figcaption>本站根据原文图 2、式 6、式 10–13 和实验设置绘制。先读顶部的两条渲染路径，再对照中间橙色阶梯与绿色曲线在 0.5 水平线上的交点，最后看下方的训练反馈与网格输出。<a href="/paper-notes/stochastic-solids/architecture.svg">打开完整架构图</a></figcaption></figure>

### 关键设计

1. **从整颗高斯的不透明度，推出单点的空置概率。** 记 <i>G(x)</i> 为已乘上不透明度幅值的三维高斯响应，<i>t*</i> 为这条射线上的响应峰值。在论文采用的局部仿射投影下，像素不透明度 α 等于 <i>G(t*)</i>。设 <i>v(x)</i> 是位置 <i>x</i> 为空的概率。作者要求占据概率随高斯响应单调增大、远离中心时趋近零，并且空间上可微。随机实体的衰减模型给出，整条射线穿过单颗高斯后剩余的透射率为 <i>v(t*)²</i>。与光栅化的 <i>1 − G(t*)</i> 对齐，得到 <strong>v(x) = √(1 − G(x))</strong>。从峰值推广到任意点的理由是，每个点都能选到一个方向，使它成为该方向上高斯响应的峰值。这里的唯一性依赖上述条件。[式 5–9][solid] · [附录 F–G 的证明][proof]

2. **区分「这个位置是空的」与「射线一路畅通」。** 记 <i>Tᵢ(t)</i> 为走到深度 <i>t</i> 时，射线尚未被第 <i>i</i> 颗实体挡住的概率。在峰值之前它等于 <i>vᵢ(t)</i>；越过峰值，它等于 <i>vᵢ(t*)² / vᵢ(t)</i>。后一段很关键：走出高斯后，当前位置又几乎肯定是空的，但前面已经被挡住的光不会恢复。假定不同实体的相交事件相互独立，总透射率就是各颗 <i>Tᵢ(t)</i> 的乘积，随深度单调下降。[式 10–12 与图 6][depth]

3. **用首次遮挡分布的中位数读出表面。** 对一条能达到阈值的射线，取 <i>T(t) = 0.5</i> 的首次交点。多个高斯可以共同决定这个位置，它也可以位于峰值之间。当交点落在贡献高斯各自的近侧时，乘积恰好等于该点的联合空置概率，所以另一台相机也有机会读到同一个三维等值面。射线已越过重要高斯峰值时，这个等价条件就不再成立。[§4.2.1 与图 6][depth]

4. **前向搜索一个交点，反向更新多个高斯。** 先用离散中值估计缩小搜索范围，再利用透射率单调的性质，逐轮保留夹住 0.5 的子区间。附录与公开 CUDA 实现采用每轮八等分、五轮细化。反向传播利用恒等式 <i>T(t<sub>med</sub>, θ) = 0.5</i> 隐式求导，得到 <i>∂t<sub>med</sub>/∂θ = −(∂T/∂θ)/(∂T/∂t)</i>。因此误差能传给改变该处透射率的多个高斯；初始区间两端没有夹住阈值的像素，会被排除在相应几何监督之外。[附录 A][search] · [CUDA 前向实现][cuda]

### 一个完整例子

沿用架构图中的单高斯。以下数值是教学设定。假设一条射线上的响应峰在 **2.00 m**，沿射线的标准差为 **0.10 m**，峰值响应为 **0.84**。用这颗高斯表示卡车栏杆的一小段，可以比较三种几何读法。

- **离散中值。** 把全部遮挡记在代表深度上，透射率会在 2.00 m 从 1 跳到 0.16，故输出 2.00 m。
- **连续中值。** 在峰值处，透射率已经降到 √(1 − 0.84) = 0.4，所以 0.5 交点必定更靠近相机。前侧满足 √(1 − G) = 0.5，即 <i>G = 0.75</i>。代入这条一维高斯曲线，得到约 **1.952 m**。两种读法穿过整颗高斯后都剩 16% 的光，对栏杆深度的判断却差约 4.8 cm。[式 6、10–12][depth]
- **加权平均。** 仍看这条视线，再在 5.00 m 放一面不透明的墙。若用代表深度作加权平均，栏杆权重为 0.84，墙承接余下的 0.16，结果是 **2.48 m**，落在两者之间。若墙的影响集中在远处，前面的连续中值仍落在栏杆上。这也解释了为什么论文要把卡车的深度点转到侧面观察。[原图 4][fig4] · [原图 5][fig5]

### 训练、渲染与提取网格

这是逐场景拟合。照片提供颜色监督（L1 与 D-SSIM）。深度图的有限差分给出表面法线，再与参与渲染的高斯法线对齐。相邻相机还会检查两件事：按深度和法线映射过去后，小块图像是否相似；同一像素投到邻视角再投回来后，是否回到原位。工程上沿用 RaDe-GS 的峰值估计、GOF 的增密策略、Mip-Splatting 的三维过滤和 PGSR 的曝光补偿。这些部件与本文提出的深度公式各自承担不同职责。[实现说明][experiments] · [附录 C][losses] · [训练源码][training]

训练后，DTU 的路线用 Open3D 的 **TSDF 融合**合并多视角深度图。大场景 Tanks & Temples 则查询三维点在训练视角中的透射率，按论文规则，只要有一个视角将该点判为被遮挡（透射率低于 0.5），就将它归入内部，最后由 **Marching Tetrahedra** 提取网格。作者实现提供这两条路线的独立脚本。[网格提取设置][mesh] · [代码与复现命令][code]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

表 1、2 节选。DTU 采用 15 个扫描场景，报告平均 Chamfer 距离，越低表示重建与参考表面越接近；高斯方法采用半分辨率图像。Tanks & Temples（TnT）采用 6 个场景，F1 综合重建的精确率与召回率。时间为论文报告的**平均每场景优化分钟数**。两个数据集的网格提取方式不同。[DTU 原表 1][t1] · [TnT 原表 2][t2]

| 方法 | DTU 平均 Chamfer ↓ | DTU 分钟 ↓ | TnT 平均 F1 ↑ | TnT 分钟 ↓ |
| --- | ---: | ---: | ---: | ---: |
| 2DGS | 0.80 | 11.3 | 0.30 | 15.5 |
| GOF | 0.74 | 52.0 | 0.46 | 71.6 |
| RaDe-GS | 0.68 | 8.2 | 0.45 | 12.1 |
| PGSR | 0.52 | 30.5 | 0.52 | 42.9 |
| GeoSVR | 0.47 | 53.3 | 0.56 | 66.4 |
| 本文 | 0.47（20k 步） | 15.0 | **0.60** | 32.1 |
| 本文，DTU 延长到 30k 步 | 0.48 | 25.3 | — | — |

### 消融实验

表 3 在 TnT 上比较深度方案、跨视角几何一致性项 <i>L<sub>gc</sub></i>、法线一致性项 <i>L<sub>n</sub></i> 与曝光补偿。这里去掉 <i>L<sub>gc</sub></i> 只关闭显式往返误差项，邻视图图像块的光度匹配仍然保留。[原表 3][t3] · [损失定义][losses]

| 配置 | TnT 平均 F1 ↑ | 读数 |
| --- | ---: | --- |
| PGSR / RaDe-GS，统一开启表中三项 | 0.52 / 0.52 | 可比较相近设置下的深度方案 |
| 本文，完整设置 | **0.60** | 参照值 |
| 去掉显式跨视角几何一致性项 | 0.60 | 保留两位小数时与完整设置相同 |
| 去掉法线一致性项 | 0.57 | 下降 0.03 |
| 去掉曝光补偿 | 0.59 | 下降 0.01 |

### 关键发现

1. **改善程度取决于场景。** 在 DTU，本文 20k 步与 GeoSVR 的平均 Chamfer 都是 0.47，继续优化到 30k 步反而得到 0.48。在 TnT，本文比 GeoSVR 高 0.04 F1；其中 Caterpillar 从 0.49 升至 0.56，而 Ignatius 从 0.83 降至 0.81。平均优势没有覆盖每个场景。[表 1][t1] · [表 2][t2]
2. **换算到像素上，也能看到几何差异。** 作者让三种方法都在 7k 步启动几何正则，并为 RaDe-GS 补上多视角正则。观察同一像素跨相机往返的误差，本文在 30k 步的前景区域误差更低。表 3 的 RaDe-GS 为 0.52，表 2 原配置是 0.45，二者对应不同设置。[图 8 与实验协议][consistency] · [作者的卡车重投影视频][truck]
3. **网格几何与画质要分开验证。** 在 Mip-NeRF 360 室内场景，默认模型的 PSNR 为 31.02 dB，加入球面高斯外观项后为 32.18 dB，RayGaussX 为 32.43 dB；同一外观改动在室外却使本文从 25.09 降到 24.97 dB。这个额外分支只用于附录的画质实验。[附录 D、表 4][t4]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **从渲染公式反推一个可检验的几何量。** 单颗高斯总共挡掉多少光是已知的。作者再加入可解释的几何假设，推回内部的连续衰减，并用新视角下的重投影误差和参考扫描检验。每一步都对应一个可以单独质疑或验证的命题。[式 5–9][solid] · [多视角测试][consistency]
- **同样选择中值，优化行为也可以不同。** 若中值是选中某一颗高斯，相邻像素会在候选项之间切换；若中值是平滑曲线穿过阈值的位置，多颗高斯都能通过改变曲线来移动交点。这同时解释了图 4 中的表面和训练时的梯度来源。[图 2][fig2] · [附录 I][grad]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **单颗高斯的等价推导有明确范围。** 证明针对给定视向下单颗、颜色恒定的高斯。多个不同颜色的高斯重叠时，实际系统继续用排序后的 splatting 近似颜色和法线。跨视角深度与固定三维等值面相合，也要求阈值交点位于贡献高斯的近侧。前景漂浮点仍可能移动交点。[§4.1–4.3][depth] · [附录 E][limits]
- **低遮挡射线可能没有可用的中值。** 例如一条射线上只有峰值为 0.4 的高斯，穿透后仍有 0.6 的透射率，整条曲线都不会到达 0.5。即使存在交点，大场景中固定搜索区间也可能错过它；把区间一律放宽又会增加求解开销。[附录 A][search] · [附录 E][limits]
- **深度变细致，网格仍有自己的分辨率瓶颈。** 薄片和接近共面的结构在通用 Delaunay 四面体化中仍需密集顶点。论文验证的是静态场景多视图重建；若用于有形变的人体，还要另外解决跨帧对应和运动中的可见性。[附录 E][limits]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **3D Gaussian Splatting** 提供显式高斯与快速像素合成。本文保留这一外观表示，把可微的连续求交加入深度路径。[3DGS 官方项目](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/)
- **Objects as Volumes** 从随机不透明实体推导可用于体渲染的衰减。本文把这套一般理论用于一个具体问题：已知高斯光栅化的响应，空间空置概率应该是什么函数？[原作者项目][miller] · [本文 §4.1][solid]
- **RaDe-GS、PGSR 与 GOF** 分别提供了沿射线找高斯峰值、利用平面近似施加跨视角约束、按遮挡提取网格等思路。本文直接复用了其中的工程部件，对比实验则检验更换深度定义带来的差异。[相关工作与原始引用][related] · [实现与比较协议][consistency]
- **对数字人重建的启发。** 若要检查衣袖外沿或手指间隙，值得把深度反投影到侧面，再看不同视角的轮廓能否对齐。一张正面渲染看起来清楚，仍可能掩盖轮廓后方悬空的点。这项检查可以借鉴；人体运动和关节跟踪需要单独评估。[作者的卡车实例][fig4]

<span id="reading-8" class="reading-anchor"></span>

## 来源

- [SIGGRAPH Asia 2026 正式题名与作者][venue] · [ACM 出版记录][doi]
- [作者公开的 arXiv HTML，含附录 A–I][html] · [对应 PDF][pdf] · [作者项目、结果与视频][project]
- [作者公开代码][code] · [本文核对的 CUDA 版本][cuda]。本文核对了原文实验与公开实现，表中为作者报告值，未重新训练场景。

</div>

[html]: https://arxiv.org/html/2601.17835v2
[pdf]: https://arxiv.org/pdf/2601.17835v2
[abs]: https://arxiv.org/abs/2601.17835
[venue]: https://sa2026.conference-schedule.org/presentation/?id=papers_1106&sess=sess118
[doi]: https://doi.org/10.1145/3829340.3842166
[project]: https://baowenz.github.io/geometry_grounded_gaussian_splatting/
[code]: https://github.com/HKUST-SAIL/Gaussian-Splatting-with-Stochastic-Solids
[training]: https://github.com/HKUST-SAIL/Gaussian-Splatting-with-Stochastic-Solids/blob/23b418c2f0f19b30b251acad6fe13445dae968c7/train.py#L157-L180
[cuda]: https://github.com/HKUST-SAIL/Gaussian-Splatting-with-Stochastic-Solids/blob/23b418c2f0f19b30b251acad6fe13445dae968c7/submodules/diff-gaussian-rasterization/cuda_rasterizer/render_forward.cu#L558-L644
[truck]: https://baowenz.github.io/geometry_grounded_gaussian_splatting/resources/reprojection_truck.mp4
[miller]: https://imaging.cs.cmu.edu/volumetric_opaque_solids/
[related]: https://arxiv.org/html/2601.17835v2#S2
[gs]: https://arxiv.org/html/2601.17835v2#S3.SS1
[stoch]: https://arxiv.org/html/2601.17835v2#S3.SS2
[solid]: https://arxiv.org/html/2601.17835v2#S4.SS1
[depth]: https://arxiv.org/html/2601.17835v2#S4.SS2
[opt]: https://arxiv.org/html/2601.17835v2#S4.SS3
[fig2]: https://arxiv.org/html/2601.17835v2#S1.F2
[fig4]: https://arxiv.org/html/2601.17835v2#S4.F4
[fig5]: https://arxiv.org/html/2601.17835v2#S4.F5
[experiments]: https://arxiv.org/html/2601.17835v2#S5
[mesh]: https://arxiv.org/html/2601.17835v2#S5.SS0.SSS0.Px3
[consistency]: https://arxiv.org/html/2601.17835v2#S5.SS2
[t1]: https://arxiv.org/html/2601.17835v2#S5.T1
[t2]: https://arxiv.org/html/2601.17835v2#S5.T2
[t3]: https://arxiv.org/html/2601.17835v2#S5.T3
[t4]: https://arxiv.org/html/2601.17835v2#A4.T4
[search]: https://arxiv.org/html/2601.17835v2#A1
[losses]: https://arxiv.org/html/2601.17835v2#A3
[limits]: https://arxiv.org/html/2601.17835v2#A5
[proof]: https://arxiv.org/html/2601.17835v2#A7
[grad]: https://arxiv.org/html/2601.17835v2#A9
