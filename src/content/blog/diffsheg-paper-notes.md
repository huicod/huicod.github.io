---
title: "[CVPR2024] DiffSHEG：让说话时的手势跟上表情与重音"
description: "沿着一句带重音的台词，看懂 DiffSHEG 为什么让手势读取每一步的表情估计，以及 34 帧的扩散模型怎样接出一分钟连续动作。核对 BEAT、SHOW、方向消融与 31.5 FPS 的计时范围。"
pubDate: "2026-12-01T15:52:00+08:00"
badge: "Paper"
tags: ["DiffSHEG", "CVPR 2024", "共语手势", "语音驱动面部动画", "扩散模型", "UniEG", "FOPPAS", "BEAT", "SHOW", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />

<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[英文全文 HTML，含附录 A–H][paper] · [CVPR 正式版 PDF][pdf] · [作者项目与演示视频][project] · [代码与预训练权重入口][repo]

<details class="paper-meta" open><summary>论文信息与阅读范围 · CVPR 2024</summary>

*DiffSHEG: A Diffusion-Based Approach for Real-Time Speech-driven Holistic 3D Expression and Gesture Generation*。作者为 Junming Chen、Yunfei Liu、Jianan Wang、Ailing Zeng、Yu Li、Qifeng Chen，发表于 CVPR 2024，页码 7352–7361。任务是根据说话人的声音和人物 ID，生成其面部表情与身体手势。本文核对了会议论文、arXiv v2 附录，以及官方仓库里的联合去噪网络和自定义录音推理入口。数值为作者报告，本次未运行模型。[正式出版记录][cvf] · [CVPR 补充材料][supp] · [实现版本][repo]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

同一句话的口型受到发音约束，手却可以用好几种方式打重音。DiffSHEG 利用这种不对称性：**每次去噪都先估计这一刻整段表情会是什么样，再让手势分支同时参考声音和这份表情估计**。面对长录音，模型以相邻窗口重叠几帧的方式续写动作，让上一个手势能带到下一段。[原文图 2][fig2] · [原文图 3][windows]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　已有方法能从语音生成口型，也能生成随节奏摆动的手臂。有些系统将两类输出装到同一角色上，但如果训练时两路只看同一段声音，它们仍可能各自学到一个合理、合起来却不协调的表演。[原文 §1–2][paper]

**现有痛点**　以原文讨论的“惊讶”为例，睁眼、张嘴可能伴随双手收拢，也可能伴随上身后倾。声音能提示重音落点，却不唯一决定这一次选择哪种姿态。反过来，让可能性很多的手势参与决定口型，又可能扰动发音与嘴形之间更稳定的关系。[原文 §3][method]

**核心矛盾**　表情和手势有相关性，二者对声音的依赖程度却不同。把它们拼成一条向量，让同一个网络自由交换所有信息，看不出该由谁给谁提供线索。作者将“手势读表情”作为可以反转、删除和比较的模型假设。[§4.5 与表 1][ablation]

**本文目标**　输入任意长度的语音，输出同一说话者连续的三维手势与表情。实验既要检查它们各自像不像真人，也要检查组合后的动作分布、与语音的同步性，以及短片段能否接成长表演。定量比较沿用基线的上半身设置。[任务定义][task] · [实验协议][setup]

**切入角度**　扩散模型在每一步都能从带噪输入和预测噪声，换算出最终干净表情的当前估计。手势分支因此可以逐步参考表情，早期取得粗线索、后期取得更细的线索，两路共用同一个采样过程。[§3.3，式 5][unieg]

**核心 idea**　短片段内，用一条从表情到手势的单向连接协调两路输出。长片段之间，用上一段结尾的动作给下一段提供开头。前者回答同一时刻脸和手势怎样配合，后者解决跨窗口时动作会不会突然跳变。[联合去噪][unieg] · [跨窗采样][sampling]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

模型的可操作输入是**录音与人物 ID**。语音特征按动作帧对齐，人物 ID 描述训练中见过的说话风格。UniEG 在同一次扩散采样内更新表情与手势，FOPPAS 在采样器外层安排相邻片段如何衔接。读架构图时，可以分别沿着声学条件、表情到手势的连接、上一窗到下一窗的连接走一遍。[原图 2][fig2] · [原图 3][windows]

<figure class="reading-figure"><a href="/paper-notes/diffsheg/architecture.svg" target="_blank" rel="noopener"><img src="/paper-notes/diffsheg/architecture.svg" alt="DiffSHEG 中文架构图。上半部展示逐帧音频条件、单向表情到手势去噪和训练监督，下半部展示两个 34 帧窗口如何重叠四帧并续写动作。" loading="lazy" /></a><figcaption>依据原文图 2、图 3、算法 1 和公开实现重绘，可点击放大。表情到手势的箭头传递当前去噪步的干净表情估计。下方的重叠部分表示前一个窗口提供的动作，与上方的模态间连接有不同含义。</figcaption></figure>

### 关键设计

1. **在同一个动作时刻读取三种语音特征。** 波形一路变为 Mel 频谱，保留短时声学变化；共享的音频 Transformer 再从 Mel 学出中层表示；冻结的 HuBERT 提供更长上下文中的语音信息。音频与动作在时间维度对齐，每帧沿通道拼接，经过 LayerNorm 和残差 MLP 融合。这给出了“第几帧读取哪段声音”的对应关系，单词与手势之间的语义关系仍由数据学习。[§3.3][unieg] · [音频消融][audio-abl]

2. **一次去噪，先更新表情，再更新手势。** 表情分支接收带噪表情、音频、人物 ID 与扩散步，预测表情里加入的噪声。由当前带噪值扣除这份噪声并按噪声日程缩放，就得到干净表情估计。手势分支读取这份估计、带噪身体姿态与声音，预测手势噪声。两份噪声合并，由同一个采样器更新到下一步。实现中只截断手势损失沿**表情估计这条连接**回传的梯度；共享音频模块仍服务于两个任务。[式 5 与图 2][unieg] · [官方前向计算][forward]

3. **区分片段内的时间和扩散步。** 34 帧窗口中的“第几帧”和一次生成中“去噪到了第几步”是两条不同的轴。帧级语音决定各个时刻能读到什么声音；人物 ID 和当前扩散步则映射为全局条件，通过 AdaIN 调制注意力层与前馈层的特征。自注意力负责片段内前后帧的协调。这里的风格输入是离散人物身份，没有“生气三分”或“用右手指屏幕”这样的独立控制口。[风格条件与时序建模][unieg]

4. **把长语音写成若干有重叠的短段。** FOPPAS 首窗从噪声生成，后续窗将上一窗末尾的一段动作当作已知前缀。每个去噪步先把已知动作加噪到当前对应的噪声水平，再把这部分放回重叠区域，其余位置继续生成。作者把 RePaint 的补全方式用于 25 步 DDIM，在最后两步对交界处做渐进式线性混合。这样不用为不同重叠长度分别训练；交界处留有混合调整的空间。[§3.5][sampling] · [附录 B，算法 1][algorithm]

### 一个完整例子

BEAT 图 4 给出一段含有 *never* 的录音。作者观察到，角色的右手和手指随两个音节做了两次上下运动。可以用这段表演串起输入、生成和跨窗三个层次。[图 4 的动作序列][never] · [作者视频][project]

1. **进入模型。** 在 BEAT 设置中，一个训练窗有 34 帧。姿态分支每帧 141 维轴角特征，表情分支每帧 51 维表情系数，因此本窗更新的是 34 × 192 的动作数组。模型读到的是录音特征与人物 ID，图注中的 *never* 是对可视化的解释。[任务定义][task] · [官方数据设置][config]
2. **产生动作。** 在每个去噪步，34 帧的表情估计随声学条件改变，手势端可结合这组估计决定右手动作的幅度和时刻。图中出现了两个随音节起落的手势。这个例子能说明节奏怎样落在动作上；要验证模型理解“否定”，还得检验它能否把这一词义与其他重音相似的词区分开来。[原文图 4][never]
3. **走到下个窗口。** 用论文测速的四帧重叠做帧号示意，首窗覆盖第 1–34 帧，次窗覆盖第 31–64 帧，其中第 31–34 帧用上段结尾衔接，后面新增 30 帧。按 BEAT 的 15 fps，每次完整续窗推进约 2 秒内容。原文没有给出 *never* 在上述示意帧号中的位置。[图 3 与 §3.5][sampling] · [运行设置][runtime]

### 训练与推理

- **训练什么。** 用对齐的录音与动作窗，把干净动作加噪后预测噪声；再由预测噪声还原动作，分别约束逐帧重建和相邻帧差分。噪声损失、速度损失、Huber 重建损失的权重依次为 10、1、1。训练阶段并不要求拿上一窗的真人结尾作输入，因此首窗可以从随机噪声起步。[§3.4][training] · [§3.5][sampling]
- **两套数据的配置。** BEAT 为每窗 34 帧、15 fps；SHOW 为每窗 88 帧、训练数据 30 fps。公开 SHOW 配置每帧输出 129 维身体与手部姿态，以及 103 维面部相关特征，后者由 3 维下颌姿态与 100 维表情系数组成。论文报告在五张 RTX 3090 上训练，BEAT 为 1,000 轮、批量 2,500，SHOW 为 1,600 轮、批量 950。仓库 README 的 SHOW 训练示例写了 4,000 轮；原文未给出实际训练小时数。[实验设置][setup] · [官方训练入口][repo] · [SHOW 特征组装][show-data]
- **公开演示怎样调用。** 官方仓库提供训练、测试、自定义 WAV 脚本和检查点下载入口。BEAT 示例读入整份录音，提取 Mel 和 HuBERT 后分窗生成，最后拼接并写出文件。SHOW 实现也走文件入口，其自定义 Mel 使用 18,000 Hz、步长 1,200，即每秒约 15 个位置，而论文所述 SHOW 动作源为 30 fps。复用这条路径时，应单独核对导出动作与音频的播放时长。[BEAT 推理][beat-code] · [SHOW 推理][show-code] · [作者权重][weights]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 主实验

**生成的脸与手势，整体分布有多接近真人？** 原表 1 分别为整体动作、面部表情、上半身手势训练特征提取器，计算生成片段与真人片段的分布距离 FMD、FED 和 FGD，三者越低越好。FMD 将表情和手势合在一起衡量，不能换算成某个词与某个手势的逐帧同步误差。下面按数据集分表，保留原表的全部基线。两套数据使用各自训练的评估器，距离数值应在同表内比较。[原表 1](https://arxiv.org/html/2401.04747v2#S4.T1) · [指标计算](https://arxiv.org/html/2401.04747v2#A5) · [特征提取器训练](https://arxiv.org/html/2401.04747v2#A6)

**BEAT，4 位说话人。** 动作按 15 fps 采样，训练和验证窗口为 34 帧，测试集有 64 段约一分钟的录音。四个对照方法原本只生成手势，作者按统一的轴角表示重训，再将目标替换为表情数据独立训练面部分支。各方法都接收音频和人物 ID。LDA 部分手势采样数值发散，作者用最近的动作片段替换异常结果后计算表内分数。[协议](https://arxiv.org/html/2401.04747v2#S4.SS2) · [附录 F](https://arxiv.org/html/2401.04747v2#A6)

| 方法 | 整体 FMD ↓ | 表情 FED ↓ | 手势 FGD ↓ | 节拍 BA ↑ | 语义加权 SRGR ↑ |
|---|---:|---:|---:|---:|---:|
| CaMN | 1055.52 | 1324.00 | 1635.44 | 0.793 | 0.197 |
| DiffGesture | 12142.70 | 586.45 | 23700.91 | 0.929 | 0.096 |
| DiffuseStyleGesture | 1261.59 | 998.25 | 1907.58 | 0.919 | 0.204 |
| LDA | 688.25 | 510.345 | 997.62 | 0.923 | 0.215 |
| **DiffSHEG** | **324.67** | **331.72** | **438.93** | 0.914 | **0.251** |

**SHOW，4 位说话人。** 数据来自视频拟合的 SMPL-X，每秒 30 帧，训练和验证窗口为 88 帧，测试序列长短不一。表中“公开权重”指使用 TalkSHOW 作者提供的检查点计算；原文另列 TalkSHOW 重训版，并采用重训版做定性对照。这里用 PCM 统计动作参数误差小于阈值的比例，BEAT 则使用带时间语义权重的 SRGR。[数据与原表 1](https://arxiv.org/html/2401.04747v2#S4.T1) · [定性对照说明](https://arxiv.org/html/2401.04747v2#S4.SS3)

| 方法 | 整体 FMD ↓ | 表情 FED ↓ | 手势 FGD ↓ | 节拍 BA ↑ | 参数命中率 PCM ↑ |
|---|---:|---:|---:|---:|---:|
| LS3DCG（公开权重） | 0.00230 | 0.00229 | 0.00478 | 0.947 | 0.981 |
| TalkSHOW（公开权重） | 0.00219 | 0.00233 | 0.00323 | 0.869 | 0.902 |
| TalkSHOW（重训） | 0.00278 | 0.00408 | 0.00328 | 0.872 | 0.894 |
| **DiffSHEG** | **0.00184** | **0.00161** | **0.00271** | 0.902 | 0.912 |

**观众更喜欢哪种表现？** 22 位受试者观看来自测试集的 8 段 BEAT 视频（每段 1 分钟）和 12 段 SHOW 视频（每段 10 秒），以真人动作为参照，对打乱顺序的方法排序。DiffSHEG 在整体真实感、表情与语音同步、手势与语音同步、动作多样性四项上均最受偏好。多样性要求在动作自然、平滑的前提下判断。问卷没有单独要求评判脸与手彼此是否同步。[原图 7](https://arxiv.org/html/2401.04747v2#S4.F7) · [问卷协议](https://arxiv.org/html/2401.04747v2#A1)

### 消融实验

**手势该在什么时候读表情？** 原表 1 对同一骨干改变分支间的信息传递。下表摘录整体 FMD，其他设置见原表。简单拼接版本加宽 Transformer 以接近完整模型的计算量。[架构消融](https://arxiv.org/html/2401.04747v2#S4.SS5) · [原表 1](https://arxiv.org/html/2401.04747v2#S4.T1)

| 分支间的连接方式 | BEAT FMD ↓ | SHOW FMD ↓ |
|---|---:|---:|
| 两路拼接，送入单一去噪块 | 354.60 | 0.00255 |
| 表情传到手势，允许手势梯度回传 | 375.98 | 0.00259 |
| 移除当前步的表情条件 | 369.97 | 0.00248 |
| 反向连接，手势传到表情 | 357.56 | 0.00269 |
| **当前步预测表情传到手势，截断该路径的梯度** | **324.67** | **0.00184** |

- **等待最终表情再传给手势。** 在 BEAT 上，FMD 从完整模型的 324.67 变为 329.82，FGD 从 438.93 升至 464.86，BA 从 0.9139 降到 0.8760。在本实验的设置下，去噪途中反复更新的表情估计也能给手势提供信息。[附表 3](https://arxiv.org/html/2401.04747v2#A5.T3)
- **分别移除三类音频特征。** 去掉 HuBERT、Mel 或从 Mel 学出的中层特征，FMD 依次从 324.67 升到 347.07、393.47、437.23。其中移除中层特征使 FGD 升到 613.86。另一个细节是，移除 HuBERT 后整体和手势分布变差，但 FED 从 331.72 降至 325.91，三个分数没有同向变化。[附表 3](https://arxiv.org/html/2401.04747v2#A5.T3)
- **口型和平滑性。** BEAT 的唇部 MSE 为 0.1185、L1 为 0.9400，均优于附表列出的四个基线。关节平均速度方面，真人为 0.863，DiffSHEG 为 0.821，CaMN 仅 0.407；CaMN 的加速度误差反而略低（0.617 对 0.628）。低加速度误差可以伴随幅度过小的动作。[附表 4](https://arxiv.org/html/2401.04747v2#A5.T4) · [附表 2](https://arxiv.org/html/2401.04747v2#A4.T2)

### 关键发现

1. **生成分布、节拍分数和观看偏好回答不同的问题。** DiffSHEG 在两套数据上的三项 Fréchet 距离均优于对照方法，但 BEAT 上 BA 最高的是 DiffGesture，SHOW 上 BA、PCM 最高的是 LS3DCG。作者在对照视频中观察到抖动可能制造额外的动作节拍。即便手势靠近某个重音，BA 也没有检查手势是否传达了那个词的意思。[原表 1 与指标解释](https://arxiv.org/html/2401.04747v2#S4.SS4)
2. **“实时”有精确的计时条件。** 在单张 RTX 3090 上，为一分钟 BEAT 语音生成 900 帧动作，FOPPAS 使用 4 帧重叠，平均用时 **28.6 秒**，含 Mel 与 HuBERT 编码，约 **31.5 个生成帧/秒**。DDPM 加默认 RePaint 用时 2068.1 秒，约 0.44 帧/秒。这说明在这段 15 fps 动作上，采样速度能跟上播放；论文没有单独计量从麦克风输入到第一帧显示的端到端延迟。[§4.4 运行时间](https://arxiv.org/html/2401.04747v2#S4.SS4)

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **把“谁应该听谁”变成了可以检验的假设。** 只对比两个独立网络与一个联合网络，很难分清收益究竟来自参数共享、信息方向，还是多了容量。这里同时比较了直接拼接、删掉连接、反向连接、允许梯度回传，并给拼接版加宽网络以接近计算量。这些对照支持这条单向连接在两套数据上的价值。[结构消融][ablation]
- **表情估计既是输出，也能成为生成中的条件。** 如果等脸完全生成后再做身体，手势端只能使用一份固定结果。DiffSHEG 让身体在采样途中持续接收更新后的脸部估计；与只用最终表情的实验相比，BEAT 的整体分布和节拍成绩都有改善。[附表 3][audio-abl]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **“说得自然”与“做对指定动作”需要不同证据。** 人物 ID 影响整体说话风格，模型没有独立的动作指令、目标物体或时间表输入。图 6 中角色在强调 *five* 前抬头、随后挑眉，能说明重音前后的表现力；它没有验证角色会举起五根手指，更没有逐词动作执行率。[图 6][five] · [评测指标][metrics]
- **分布距离也会奖励对数据缺陷的模仿。** 作者指出 BEAT 部分角色原始动作有抖动，SHOW 从视频拟合出的表情则存在失真和跳变。这些现象也出现在生成结果里。看 FMD 之外，还值得对照关节速度、加速度和真实视频，避免将静止或抖动误解为平滑或多样。[附录 D][smooth] · [作者局限][limits]
- **分窗续写能跟上播放，实时对话还涉及等待。** 单张 3090 的测试包含声学特征提取和动作生成；公开例程读整段 WAV 并在末尾保存。论文未测边说边采集时第一帧何时可用、临时插话后多快改变手势，以及显示端的总延迟。人物要在重音之前抬头时，尤其需要弄清系统提前看到了多少声音。[论文计时][runtime] · [官方示例][beat-code]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **TalkSHOW（CVPR 2023）** 同样生成说话者的面部与身体，为 SHOW 数据与本文基线提供参照。DiffSHEG 的改变是让表情和手势都参与随机扩散生成，并让手势在每个去噪步读表情。实测 SHOW 的整体 FMD 从 TalkSHOW 公开权重的 0.00219 降到 0.00184。[TalkSHOW 作者仓库](https://github.com/yhw-yhw/TalkSHOW) · [DiffSHEG 原表 1][main]
- **EMODY Flow（JAV-CG 2026）** 也让表情和身体读取同一段语音，还允许操作者改变情绪类别，但其两个生成器各自采样。DiffSHEG 更适合用来研究“让身体看脸有没有帮助”；EMODY Flow 的固定语音换标签实验则更适合回答“声音不变时能否主动更换表演情绪”。[EMODY Flow 站内解读](/blog/jav-cg2026-emody-flow/) · [DiffSHEG 的分支设计][unieg]
- **RDLA（AAAI 2026）** 同样关心扩散生成能否跟上讲话。DiffSHEG 在相邻窗口重叠处做补全与混合；RDLA 在一个滚动窗口中让不同时间位置处于不同噪声级别，更早完成的帧可以先提交。两种路线的比较应同时记录每次提交多少帧、需要多少音频上下文，以及完整的首帧等待时间。[RDLA 站内解读](/blog/aaai2026-rdla/) · [DiffSHEG 算法 1][algorithm]
- **对语音驱动虚拟人的启发。** 一个值得额外做的对照是固定录音、人物 ID、初始噪声，只编辑传给手势分支的某些表情帧，观察强调动作是否随之改变、音节和口型是否保持。这能直接检验表情条件的作用；原论文验证的是结构消融和观看偏好，尚未报告这种逐帧干预。[原文消融][ablation]

<span id="reading-8" class="reading-anchor"></span>

## 来源

- [CVPR 出版记录][cvf] · [正式版 PDF][pdf] · [可翻译的 arXiv v2 正文及附录][paper] · [CVPR 补充材料][supp]
- [作者项目与演示][project] · [官方实现，固定版本][repo] · [预训练权重入口][weights]
- [联合去噪结构图][fig2] · [主实验与消融原表][main] · [FOPPAS 伪代码][algorithm] · [实际的 BEAT 推理入口][beat-code]

</div>

[cvf]: https://openaccess.thecvf.com/content/CVPR2024/html/Chen_DiffSHEG_A_Diffusion-Based_Approach_for_Real-Time_Speech-driven_Holistic_3D_Expression_CVPR_2024_paper.html
[pdf]: https://openaccess.thecvf.com/content/CVPR2024/papers/Chen_DiffSHEG_A_Diffusion-Based_Approach_for_Real-Time_Speech-driven_Holistic_3D_Expression_CVPR_2024_paper.pdf
[supp]: https://openaccess.thecvf.com/content/CVPR2024/supplemental/Chen_DiffSHEG_A_Diffusion-Based_CVPR_2024_supplemental.pdf
[paper]: https://arxiv.org/html/2401.04747v2
[project]: https://jeremycjm.github.io/proj/DiffSHEG/
[repo]: https://github.com/JeremyCJM/DiffSHEG/tree/3ebf3058f48cba3da9146afb7623e9ec1ab9e9a5
[weights]: https://drive.google.com/file/d/1JPoMOcGDrvkFt7QbN6sEyYAPOOWkVN0h/view
[forward]: https://github.com/JeremyCJM/DiffSHEG/blob/3ebf3058f48cba3da9146afb7623e9ec1ab9e9a5/models/transformer.py#L734-L766
[config]: https://github.com/JeremyCJM/DiffSHEG/blob/3ebf3058f48cba3da9146afb7623e9ec1ab9e9a5/runner.py#L126-L135
[show-data]: https://github.com/JeremyCJM/DiffSHEG/blob/3ebf3058f48cba3da9146afb7623e9ec1ab9e9a5/datasets/show.py#L77-L89
[beat-code]: https://github.com/JeremyCJM/DiffSHEG/blob/3ebf3058f48cba3da9146afb7623e9ec1ab9e9a5/trainers/ddpm_beat_trainer.py#L1234-L1316
[show-code]: https://github.com/JeremyCJM/DiffSHEG/blob/3ebf3058f48cba3da9146afb7623e9ec1ab9e9a5/trainers/ddpm_show_trainer.py#L1051-L1136
[task]: https://arxiv.org/html/2401.04747v2#S3.SS1
[method]: https://arxiv.org/html/2401.04747v2#S3
[fig2]: https://arxiv.org/html/2401.04747v2#S1.F2
[unieg]: https://arxiv.org/html/2401.04747v2#S3.SS3
[windows]: https://arxiv.org/html/2401.04747v2#S3.F3
[sampling]: https://arxiv.org/html/2401.04747v2#S3.SS5
[algorithm]: https://arxiv.org/html/2401.04747v2#alg1
[training]: https://arxiv.org/html/2401.04747v2#S3.SS4
[setup]: https://arxiv.org/html/2401.04747v2#S4.SS2
[runtime]: https://arxiv.org/html/2401.04747v2#S4.SS4
[ablation]: https://arxiv.org/html/2401.04747v2#S4.SS5
[main]: https://arxiv.org/html/2401.04747v2#S4.T1
[audio-abl]: https://arxiv.org/html/2401.04747v2#A5.T3
[never]: https://arxiv.org/html/2401.04747v2#S3.F4
[five]: https://arxiv.org/html/2401.04747v2#S3.F6
[metrics]: https://arxiv.org/html/2401.04747v2#A5
[smooth]: https://arxiv.org/html/2401.04747v2#A4
[limits]: https://arxiv.org/html/2401.04747v2#A8
