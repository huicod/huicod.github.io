---
title: "[ICCV2025] SceneMI：只给几个关键姿态，怎样让角色绕过桌子、顺畅地坐下？"
description: "读懂场景感知动作补间。用房间占据体素和贴着身体的 64 个采样点解释两种空间信息，再看扩散模型怎样在关键帧可信时跟随、在动捕有噪声时修正。"
pubDate: "2026-12-05T00:20:00+08:00"
badge: "Paper"
tags: ["SceneMI", "ICCV 2025", "动作补间", "关键帧控制", "人与场景交互", "扩散模型", "TRUMANS", "GIMO", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML 全文与附录][html] · [ICCV 终稿 PDF][pdf] · [会议补充材料][supp] · [作者演示][project] · [官方代码][repo]

<details class="paper-meta"><summary>论文信息 · ICCV 2025 Highlight</summary>

*SceneMI: Motion In-betweening for Modeling Human-Scene Interaction*，作者为 Inwoo Hwang、Bing Zhou、Young Min Kim、Jian Wang、Chuan Guo，来自首尔大学与 Snap。会议记录使用单数 *Interaction*，arXiv 使用复数 *Interactions*，对应同一项工作。本文按会议终稿和 2025 年 7 月 25 日的 arXiv v2 核对，补充实验表号沿用 HTML 的连续编号。[会议记录][conf] · [版本记录][abs] · [作者项目][project]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**给出房间的三维几何，以及角色在几个时刻的全身姿态，SceneMI 生成其间的连贯动作。** 它用房间体素判断绕行空间，用关键姿态上 64 个身体表面点感知近处家具；若关键帧来自会抖动的传感器，便在去噪末段允许连关键帧本身也一起调整。[方法图 2][overview] · [噪声处理][noise]

<figure class="reading-figure"><video controls playsinline preload="metadata" poster="https://inwoohwang.me/SceneMI/static/videos/scene_aware3_keyframes.png" style="display:block;width:100%;height:auto" aria-label="作者展示稀疏关键姿态与场景感知的补间动作"><source src="https://inwoohwang.me/SceneMI/static/videos/scene_aware3_ours.mp4" type="video/mp4" /><a href="https://inwoohwang.me/SceneMI/static/videos/scene_aware3_ours.mp4">播放作者示例</a></video><figcaption>作者在项目首页选用的稀疏关键帧示例。蓝色是给定姿态，紫色是补出的过渡。先看画面左侧的低位姿态，再看紫色人物如何起身，从前方桌沿与后侧家具之间经过。项目页还可与移除场景条件的结果并排观看。<a href="https://inwoohwang.me/SceneMI/">作者演示与对照</a></figcaption></figure>

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　动作补间让动画师用少量关键帧控制复杂动作的时间和姿态。场景动作生成则可以从室内三维几何学习人怎样走、站、坐。把两者放在同一任务中，才能同时检查“人按时到了吗”和“中途撞上什么了吗”。[相关工作][related]

**现有痛点**　门口站立和椅子上就座这两个姿态可以各自合理，连接它们的中间帧却可能径直穿过桌沿。真实动捕还有另一种误差：若测得的髋部位置一直抖动，逐帧照着这些输入补间，会把抖动也保留下来。[定性对比][comparison] · [真实数据实验][evaluation]

**核心矛盾**　路线要看几米范围内家具如何摆放，坐下时臀部与椅面的相对位置却要看厘米级几何。另一方面，动画师手工摆的关键姿态值得紧贴，传感器估出的关键姿态容许修正。空间尺度和观测可信度都会改变模型该怎样使用输入。[场景编码][scene] · [噪声处理][noise]

**本文目标**　已知静态场景、体型以及若干完整姿态所在的帧号，补出所有帧的全身运动。稀疏控制发生在时间轴上，每个已知时刻给出全身姿态。实验也考查用少量含噪观测重建平滑动作。[任务定义][method]

**切入角度**　粗尺度用首帧角色周围的占据网格表示布局；细尺度只在有已知姿态的帧上，从身体表面寻找最近的场景点。这样可以在没有中间帧人体位置时，预先提供有意义的局部几何条件。[方法 §3.1][scene]

**核心 idea**　在同一个时间扩散网络里联合读取关键帧、体型与两种场景特征。干净输入贯穿去噪过程；遇到有噪声的观测，前面用它们确定动作的大致走向，最后几步释放观测，让整个序列共同变平滑。[方法 §3.2][denoise]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

从一次教学示意出发：给模型同一房间里第 0、60、120 帧的姿态，分别对应桌旁站立、绕到椅子前、坐下。30 fps 下相邻关键帧间隔两秒。网络接收关键帧和帧号，预先编码房间与这三个姿态附近的表面，然后从噪声逐步恢复 121 帧动作。角色的三维关节与可驱动人体网格的旋转、平移参数一起输出。[作者架构图][overview] · [训练设置][protocol]

<figure class="reading-figure"><a href="/paper-notes/scenemi/architecture.svg"><img src="/paper-notes/scenemi/architecture.svg" loading="lazy" alt="SceneMI 总览。场景占据网格、关键帧人体到场景的局部偏移、体型和关键帧掩码汇入一维扩散 U-Net，输出稠密全身动作；有噪声时末段取消姿态回填。" /></a><figcaption>根据原文图 2 和 §3 重绘，点击可放大。先看两个场景分支各自能看见什么，再沿关键帧掩码看去噪器如何得到已知的姿态。训练监督来自干净动作；遇到带噪观测，采样末段允许修改原有姿态。<a href="https://arxiv.org/html/2503.16289v2#S3.F2">作者图 2</a></figcaption></figure>

### 关键设计

1. **全局布局用占据体素，局部间隙用有方向的偏移。** 以首帧根节点的位置和朝向对齐，按 10 厘米边长把附近空间编码为 48 × 24 × 48 的占据网格，用联合训练的视觉 Transformer 压成 512 维。再在 T 姿态人体网格上以最远点采样选定 64 个顶点，各帧沿用相同顶点编号。在每个关键姿态下，为每个顶点找到最近的场景点，记录从身体指向它的三维向量，得到 64 × 3 的局部 BPS 特征。向量保留了“椅面在臀部下方”这类方向信息，特征本身没有“椅子”语义标签。[场景表示][scene]

2. **一帧同时表达人体位置和可驱动角色的姿态。** 官方数据读取代码把根平移 3 维、根朝向 6 维、21 个关节的局部旋转 126 维、22 个关节的全局位置 66 维拼成 201 维。另用 7 个体型测量值表示身体尺度，其中包含身高相关关节距离、肩宽，以及胸部与髋部的厚度。相同的关键骨架放在椅子前，不同体型的身体表面距椅背可能不同。[论文动作表示][method] · [代码中的拼接][loader] · [体型细节][hp]

3. **只向已知时刻写入完整姿态。** 训练时保留首尾，随机决定其余哪些帧作为条件。二值掩码把这些帧的干净姿态写回加噪序列，其余帧保持噪声状态；对应的局部特征也只在已知帧可见。逐帧输入由姿态、局部特征和掩码拼接，另加入体型、全局场景条件及扩散步嵌入。一维卷积 U-Net 配合自适应组归一化预测整段干净动作。训练以 10% 概率移除全局场景条件，使推理时可调节全局几何对预测的引导强度。[方法 §3.2 与公式 1–4][denoise]

4. **对待有噪关键帧，最后 20 步停止回填。** 在总计 1,000 个反向扩散步中，第 1,000 到第 21 步把观测姿态写回指定帧，先保住动作安排；第 20 步到第 1 步直接让网络更新完整序列。训练时也照此安排，监督目标始终是干净动作。合成噪声施加在首尾之外的姿态，强度参数为 1 时，根旋转、身体旋转与根平移的标准差分别为 1°、1° 和 1 厘米。这使模型能修复输入误差，也意味着即便指定了关键时刻，最终姿态仍可能偏离观测。[噪声建模][noise] · [数据设置][protocol]

### 回到绕桌坐下的例子

首帧的体素布局给出桌子挡住了哪里；等到第三个姿态，臀部与椅面的局部偏移给出身体应该接近哪一片表面。中间没有输入逐帧路线或接触时刻，转身的帧数、步法与弯膝过程由去噪器补出。如果输入来自单目视频，论文还要先恢复相机、人体和场景几何，优化选出的关键姿态，才把它们交给 SceneMI。作者在一段 23 秒视频上以上段末 60 帧作为下一段开头的关键帧，串接 121 帧窗口。这个应用展示了如何修正已有估计，并不提供视频到真实三维动作的精度保证。[单目重建][video] · [分段策略][videodetail]

### 训练与公开实现

主模型只在 TRUMANS 训练。30 fps 数据被切成 121 帧片段，随机留出 10% 测试。除直接重建姿态外，模型还用前向运动学计算关节位置与速度损失，权重分别为 2 和 10。作者报告单张 RTX 3090、批量 256、AdamW、学习率 0.0001，采样使用 1,000 步及 2.5 的引导系数。截至 2026 年 12 月 5 日，官方仓库可读取预处理、模型和训练入口；README 要求另备 TRUMANS 与 SMPL-X，核查时 README 和 Releases 均未提供预训练权重。本文未独立运行训练与推理。[实验设置][protocol] · [附录表 5][settings] · [作者仓库][repo] · [发布记录][releases]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 干净关键帧能否兼顾姿态和避障？

TRUMANS 每 60 帧给一个无噪关键姿态。下表重排正文表 1，指标均越低越好。MJPE Key 和 All 分别是已知帧与全部帧的平均关节位置误差，单位按原表头为米。原文正文有一处把 0.023 与关键帧误差及毫米单位混写；对照表 1 两列，正确读法是**关键帧 0.006 米（0.6 厘米），全序列 0.023 米（2.3 厘米）**。碰撞帧比为发生碰撞的帧数占比，Pene Max 为逐序列最大穿入距离的平均值。MDM、StableMoFusion、OmniControl、CondMDI 均由作者加入全局场景条件后重训。[会议终稿第 6 页][tablepage] · [HTML 表 1][t1] · [基线适配][bases]

| 方法或消融 | FID | 脚滑 | Jerk（m/s³） | MJPE Key（m） | MJPE All（m） | 碰撞帧比 | Pene Max（m） |
|---|---:|---:|---:|---:|---:|---:|---:|
| MDM | 1.422 | 0.316 | 0.972 | 0.568 | 0.576 | 0.317 | 0.112 |
| StableMoFusion | 0.732 | 0.264 | 0.272 | 0.412 | 0.471 | 0.275 | 0.098 |
| SceneDiffuser | 1.397 | 0.432 | 0.583 | 0.349 | 0.391 | 0.292 | 0.128 |
| Wang 等 | 3.243 | 0.528 | 17.243 | 0.091 | 0.096 | 0.203 | 0.082 |
| OmniControl | 0.371 | 0.294 | 0.274 | 0.217 | 0.294 | 0.211 | 0.081 |
| CondMDI | 0.943 | 0.281 | 0.305 | 0.452 | 0.457 | 0.262 | 0.087 |
| 去除全部场景特征 | 0.136 | 0.251 | 0.103 | 0.012 | 0.059 | 0.131 | 0.049 |
| 去除全局特征 | 0.138 | 0.254 | 0.131 | 0.011 | 0.051 | 0.128 | 0.048 |
| 去除局部特征 | 0.125 | 0.245 | 0.196 | 0.008 | 0.036 | 0.119 | 0.045 |
| **SceneMI** | **0.123** | 0.248 | 0.194 | **0.006** | **0.023** | **0.113** | **0.043** |

单独去掉全局特征，全序列位置误差回升到 5.1 厘米；单独去掉局部特征，回升到 3.6 厘米。再只看**人与场景最近距离小于 8 厘米**的交互帧，两种场景特征对碰撞的改善比全序列平均更明显。动作的平滑度要单独看：去掉全部场景特征后 Jerk 反而更低，平滑本身就不足以判定角色避开了家具。[正文表 1][t1] · [正文表 2][t2]

| 近距离交互帧，表 2 | 碰撞帧比 ↓ | 碰撞顶点比 ↓ | Pene Max（m）↓ |
|---|---:|---:|---:|
| 去除全部场景特征 | 0.237 | 0.035 | 0.056 |
| SceneMI | **0.162** | **0.020** | **0.047** |

### 带噪观测应当在哪一步放开？

正文表 3 使用合成含噪 TRUMANS，关键帧间隔缩短到 3 帧，噪声强度固定为 1。下表保留区分各设置的列。T* 表示末尾允许所有帧共同去噪的步数。[完整原表 3][t3]

| 方法或 T* | FID ↓ | Jerk（m/s³）↓ | MJPE Key（m）↓ | MJPE All（m）↓ | 碰撞帧比 ↓ |
|---|---:|---:|---:|---:|---:|
| MDM | 5.149 | 22.169 | 0.285 | 0.279 | 0.151 |
| OmniControl | 2.981 | 2.198 | 0.302 | 0.308 | 0.169 |
| CondMDI | 3.136 | 0.296 | 0.354 | 0.349 | 0.187 |
| T* = 0，一直回填 | 0.157 | 0.230 | 0.015 | 0.014 | 0.119 |
| T* = 10 | 0.123 | 0.199 | 0.013 | 0.013 | 0.110 |
| **T* = 20** | **0.118** | 0.198 | **0.013** | **0.012** | **0.108** |
| T* = 40 | 0.121 | **0.187** | 0.014 | 0.014 | 0.112 |
| T* = 60 | 0.122 | 0.189 | 0.015 | 0.015 | 0.114 |

放开最后 20 步，相比始终回填，FID 从 0.157 降到 0.118，全序列关节误差从 1.4 厘米降到 1.2 厘米。放开 40 步时动作更平滑，但位置误差又回到 1.4 厘米。附录表 9 重复 20 个随机种子，T* = 20 对应 FID 的均值和 95% 置信区间为 0.118 ± 0.001。[表 3][t3] · [多次采样表 9][t9]

### 换成手机扫描的真实房间，还能改善什么？

正文表 4 的 GIMO 使用自然含噪动捕和手机扫描场景，每 15 帧取关键帧，模型沿用 TRUMANS 训练结果。这里没有干净动作真值，因此作者省去了 FID 和 MJPE。原始动捕作为参照一并列出，各列数值越低越好。[原表 4][t4]

| GIMO | 脚滑 | 加速度（m/s²） | Jerk（m/s³） | 碰撞帧比 | Pene Max（m） |
|---|---:|---:|---:|---:|---:|
| 原始动捕 | 0.261 | 0.347 | 0.573 | 0.057 | 0.048 |
| MDM | 0.329 | 0.491 | 0.828 | 0.132 | 0.114 |
| OmniControl | 0.301 | 0.413 | 0.624 | 0.102 | 0.092 |
| CondMDI | 0.312 | 0.359 | 0.498 | 0.091 | 0.083 |
| 去除场景感知 | 0.192 | 0.163 | 0.245 | 0.082 | 0.051 |
| 去除噪声处理 | 0.391 | 0.215 | 0.301 | 0.072 | 0.049 |
| **SceneMI** | **0.163** | 0.165 | 0.249 | 0.060 | **0.047** |

与原始动捕相比，脚滑从 0.261 降到 0.163，Jerk 从 0.573 降到 0.249；碰撞帧比却从 0.057 微升到 0.060。与自身去掉场景特征的版本相比，碰撞帧比从 0.082 降到 0.060。两种对照回答不同的问题：前者支持平滑真实动捕，后者支持保留场景输入。[表 4][t4]

**其他消融与效率。** 保持相同任务，将全局网格扩大到 96 × 48 × 96 或把局部锚点增加至 256 个，全序列误差分别为 0.027 米、0.025 米，均高于默认 0.023 米；移除体型输入后升到 0.038 米。附录还测试了不等距抽关键帧，并单独报告从采样到取得可用 SMPL 参数的耗时。SceneMI 为 39.6 ± 0.8 秒，CondMDI 为 162.4 ± 3.5 秒，后者包含由关节位置拟合人体参数的开销。这个比较不能当作实时帧率。[关键帧抽样表 6](https://arxiv.org/html/2503.16289v2#S7.T6) · [计时表 7](https://arxiv.org/html/2503.16289v2#S7.T7) · [参数消融表 8](https://arxiv.org/html/2503.16289v2#S7.T8)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **把昂贵的局部几何查询放在真正知道身体位置的时刻。** 动作尚未生成时，中间帧的手脚位置同样未知。SceneMI 仍能从关键姿态获得带方向的身体–场景偏移，给网络提供“坐下时哪一侧有支撑面”的线索。全局体素则覆盖两个姿态之间的可通行空间。[场景编码][scene] · [近距离交互对照][t2]
- **把“多信任关键帧”变成可检验的采样选择。** 在有真值的合成数据上，稍微允许关键帧移动，恢复后的关节位置反而更接近干净动作；释放过多步数，误差又开始增大。这解释了为什么应分别报告动作平滑度和对原任务的姿态偏差。[表 3][t3]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **需要全身关键姿态。** 当前接口无法只给一只手要达到的点，也没有直接解释自由文字的模块。附录把 COINS 生成的静态姿态交给 SceneMI，语义意图由上游提供。[正文局限][limits] · [附录 §9.2](https://arxiv.org/html/2503.16289v2#S9.SS2)
- **穿过窄缝仍可能失败。** 作者展示了需要侧身挤过狭窄空间、以及真实场景重建过于嘈杂时的失败案例。几何以特征形式参与去噪，输出没有逐帧无碰撞保证，也没有检验坐得稳不稳的接触力学。[失败案例](https://arxiv.org/html/2503.16289v2#S9.SS4) · [实验指标][protocol]
- **单目重建仍取决于上游估计。** 人体、相机和物体几何先独立恢复，再进行尺度对齐与关键帧位置优化。若椅子的几何一开始就恢复错了，补间器看到的也会是那把错位的椅子。长片段重建与四秒稀疏间隔在附录中主要以演示给出。[附录视频流程][video] · [四秒间隔示例](https://arxiv.org/html/2503.16289v2#S9.SS3)

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **CondMDI** 同样讨论扩散补间和关键帧回填。SceneMI 将房间环境、身体表面到家具的局部向量和输入姿态的可信度纳入问题。主表里的 CondMDI 已经用新增的全局场景信息重训。[基线实现说明][bases] · [CondMDI 作者项目](https://setarehc.github.io/CondMDI/)
- **COINS** 由交互语义生成人在场景中的单个姿态，适合承担“人最后以什么姿势接触家具”。作者把多个这样的姿态送进 SceneMI，再补出它们之间的动作，示范了语义关键姿态生成与时间补间可以分别评估。[作者组合示例](https://arxiv.org/html/2503.16289v2#S9.SS2)
- **SSOMotion** 适合与本文成对阅读。手里若已有精确的几个全身姿态，SceneMI 能直接利用这些姿态和时间；手里若是历史动作、下一步要做的事以及目标物体，SSOMotion 研究如何结合场景语义占据生成后续交互。两者都在房间里生成动作，给用户保留的控制接口不同。[SSOMotion 站内解读](/blog/aaai2026-ssomotion/)

<span id="reading-8" class="reading-anchor"></span>

## 来源

- 正式题名、作者与会议终稿。[ICCV 2025 记录][conf] · [会议 PDF][pdf] · [会议补充 PDF][supp]
- 方法、消融与追加实验，均可直接在浏览器翻译。[arXiv v2 HTML][html] · [评测设置][protocol] · [多种子评估][t9]
- 作者整理的干净、含噪、真实房间与单目重建示例，以及训练程序。[作者项目][project] · [代码与使用说明][repo] · [固定版本的数据接口][loader]

</div>

[html]: https://arxiv.org/html/2503.16289v2
[abs]: https://arxiv.org/abs/2503.16289
[conf]: https://openaccess.thecvf.com/content/ICCV2025/html/Hwang_SceneMI_Motion_In-betweening_for_Modeling_Human-Scene_Interaction_ICCV_2025_paper.html
[pdf]: https://openaccess.thecvf.com/content/ICCV2025/papers/Hwang_SceneMI_Motion_In-betweening_for_Modeling_Human-Scene_Interaction_ICCV_2025_paper.pdf
[tablepage]: https://openaccess.thecvf.com/content/ICCV2025/papers/Hwang_SceneMI_Motion_In-betweening_for_Modeling_Human-Scene_Interaction_ICCV_2025_paper.pdf#page=6
[supp]: https://openaccess.thecvf.com/content/ICCV2025/supplemental/Hwang_SceneMI_Motion_In-betweening_ICCV_2025_supplemental.pdf
[project]: https://inwoohwang.me/SceneMI/
[repo]: https://github.com/woo0818/SceneMI
[loader]: https://github.com/woo0818/SceneMI/blob/db8cd7bb115c00097f535fd50142f91c78448901/data_loaders/trumans/data/dataset.py#L354-L358
[releases]: https://github.com/woo0818/SceneMI/releases
[related]: https://arxiv.org/html/2503.16289v2#S2
[method]: https://arxiv.org/html/2503.16289v2#S3
[overview]: https://arxiv.org/html/2503.16289v2#S3.F2
[scene]: https://arxiv.org/html/2503.16289v2#S3.SS1
[denoise]: https://arxiv.org/html/2503.16289v2#S3.SS2
[noise]: https://arxiv.org/html/2503.16289v2#S3.SS2.SSS1
[protocol]: https://arxiv.org/html/2503.16289v2#S4
[evaluation]: https://arxiv.org/html/2503.16289v2#S4.SS2
[comparison]: https://arxiv.org/html/2503.16289v2#S3.F3
[t1]: https://arxiv.org/html/2503.16289v2#S3.T1
[t2]: https://arxiv.org/html/2503.16289v2#S4.T2
[t3]: https://arxiv.org/html/2503.16289v2#S4.T3
[t4]: https://arxiv.org/html/2503.16289v2#S4.T4
[t9]: https://arxiv.org/html/2503.16289v2#S9.T9
[limits]: https://arxiv.org/html/2503.16289v2#S5
[settings]: https://arxiv.org/html/2503.16289v2#S6.T5
[bases]: https://arxiv.org/html/2503.16289v2#S6.SS2
[hp]: https://arxiv.org/html/2503.16289v2#S7.SS3
[video]: https://arxiv.org/html/2503.16289v2#S8
[videodetail]: https://arxiv.org/html/2503.16289v2#S8.SS2
