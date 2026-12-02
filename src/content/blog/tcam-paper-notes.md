---
title: "[WACV2027] TCAM：视频里谁在动？让每句动作描述指回对应的轨迹"
description: "解读 Track and Caption Any Motion: Open-Vocabulary Spatiotemporal Captioning via Trajectory-Conditioned Generation。用运球案例解释无提示事件发现、时间词和轨迹指针，核对时空定位、局部归因、消融及公开实现。"
pubDate: "2026-12-02T17:55:00+08:00"
badge: "Paper"
tags: ["TCAM", "WACV 2027", "视频动作理解", "密集视频描述", "时空定位", "点轨迹", "开放词汇", "CoTracker3", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />

<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**全文阅读**　[可翻译的 arXiv HTML（v3，含补充材料）][html] · [原文 PDF][pdf] · [作者视频演示][project]

<details class="paper-meta"><summary>论文信息与阅读范围 · WACV 2027 已录用</summary>

*Track and Caption Any Motion: Open-Vocabulary Spatiotemporal Captioning via Trajectory-Conditioned Generation*，作者 Bishoy Galoaa、Sarah Ostadabbas，来自美国东北大学。WACV 2027 官方名单已列出本文。arXiv 首版发布于 2025 年 12 月，旧副标题为 *Query-Free Motion Discovery and Description in Videos*。本文解读 2026 年 10 月 18 日的 v3，实验数值均来自这一版。作者已公开代码和权重，以下实现说明来自源码核对，本次未运行模型。[会议录用名单][venue] · [版本历史][abs] · [公开权重][weights]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**给 TCAM 一段视频，它自己挑出值得描述的运动，为每个事件写一句话、标出起止时间，并选出支撑这句话的画面轨迹。** 标题里的“轨迹条件”由点跟踪器从视频自动提取，用户无须画轨迹、框人物或提问。论文的运球例子说明了三种输出各自的作用：球员一直在运球，球弹起时又有一段独立运动，两条描述可以在时间上重叠，同时指向不同的点。[任务定义][task] · [运球示例][ball]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　点跟踪器能沿时间追踪画面上的许多位置，视频描述模型能用语言概括一段活动。前者保存了“哪个点从哪儿移到哪儿”，后者擅长说“这个人在运球”。要把一句话当作可查验的动作记录，还需要把它放回相应的时段和主体。[引言][intro]

**现有痛点**　“两个孩子互相传球”作为全片摘要没有错，却省略了谁在抛、谁在接，也没有区分手和球。若事先要求用户指出“蓝衣孩子”，系统虽然可以集中跟踪他，却失去了自行发现另一个主体的机会。[图 1][fig1] · [多人传球案例][fig4]

**核心矛盾**　语言解码器需要足够短的输入，才能整合事件并写句子；空间定位又需要保留细到单条轨迹的区别。把所有运动平均成一个视频特征，会让模型很难解释“这句到底指向哪一只手、哪一个人”。[模型架构][arch] · [重采样器详图][car]

**本文目标**　仅凭视频，输出数量可变的一组事件。每个事件有自由文本、一个时间区间，以及一组带权重的二维点轨迹。这种表示既能放下“一个人先做 A 再做 B”，也能放下“甲做 A 的同时乙做 B”。[事件定义][task]

**切入角度**　从固定网格布点，沿视频跟踪每个点，再让这些轨迹读取画面的外观特征。这样既能利用球衣颜色等线索区分主体，也能在同一个区域里比较不同部位的运动。[原文图 3][fig3]

**核心 idea**　语言侧用少量向量概括“发生了什么”，定位侧保留完整的候选轨迹。解码器每写完一个事件，就用该事件的表示在候选中重新选择“这一句说的是哪些点”。多句话共享同一段视频，每句话拥有自己的轨迹权重。[结构化生成][arch]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

下面按论文 v3 的图 3 重绘。从左到右看有两条信息路径：压缩后的运动信息和逐帧视觉信息支撑语言生成；细粒度轨迹则保留下来，等到每句描述生成时供指针选择。注意图里的两种“查询”：重采样器的查询是模型学出来的参数，事件指针的查询来自刚生成的事件，两者都由模型内部提供。[论文图 3][fig3] · [附图 S1][car]

<figure class="reading-figure"><a href="/paper-notes/tcam/architecture.svg" target="_blank" rel="noopener"><img loading="lazy" src="/paper-notes/tcam/architecture.svg" alt="TCAM 从视频自动提取点轨迹与视觉特征，沿一条分支重采样后生成描述、起止时间，另一条分支保留轨迹供每个事件独立指向。图中另示训练监督。" /></a><figcaption>TCAM 的视频输入、事件生成和轨迹定位，依据论文 v3 绘制，点击可放大。64 个运动上下文向量服务于语言生成；最终叠加在视频上的轨迹来自独立的事件指针。下文另列公开代码与论文图的实现差异。</figcaption></figure>

### 关键设计

1. **每个窗口先取得 1,296 条二维轨迹。** 默认从一段视频采样 16 帧，在 36 × 36 的网格上初始化 CoTracker3。论文把位置、速度、可见性编码成轨迹特征，再让轨迹通过交叉注意力读取冻结的 ViT-B/16 外观特征。点落在人、动物、物体或背景上都可以，无需事先拟合人体骨架。[轨迹编码][arch] · [实现参数][setup]
2. **压缩运动信息，另保留一条时间轴。** 按论文表述，16 × 1,296 个逐帧轨迹表示先进入 Caption-Aware Resampler（CAR）。64 个可学习查询经过四层交叉注意力，得到 64 个运动上下文向量。每个查询可以综合不同时间和位置的信息，不能直接把第一个查询解释成“第一个人”。作者另取每帧的空间池化视觉特征，加帧位置编码，得到 16 个时间向量。语言编码器读入这两组向量，才能既谈动作，又给它标起止帧。[架构与时间词][arch] · [附图 S1][car]
3. **把事件写成可解析的序列。** FLAN-T5-base 通过 LoRA 适配。每个事件依次写出 `<CAP_BEGIN> <起始时间词> <结束时间词> 描述 <TRK> <CAP_END>`。时间词对应当前窗口内的 16 个采样位置。相邻两句可以使用相同的起止时间，例如一名球员传球，另一人伸手接球。模型还可以在后续子句描述同一人的下一步活动。[生成格式，公式 4][arch]
4. **每句话在原轨迹集合中选点。** 论文用该句 `<TRK>` 的解码隐状态作为查询，对融合外观的轨迹做交叉注意力和双线性打分，输出长度为 1,296 的权重向量。于是“谁在动”可以回到点的坐标上检查。不同事件允许指向重叠区域，训练时用带容忍余量的余弦相似度惩罚过度雷同的指针。[指针与训练目标][loss]

### 这些对应关系从哪里学？

语言侧学习已有字幕及事件格式，训练时提高结构标记的权重。定位侧用已有分割掩码标出事件区间内哪些轨迹属于目标，用类别平衡的二元交叉熵监督。物体掩码只能直接告诉模型“这些点属于人”，作者另试了**物体内部按运动加权**：扣除物体整体的典型位移后，动作更明显的局部轨迹在正样本中分到更多权重。第三项损失约束不同事件的指针多样性。沿用已有标注，仍然需要字幕、掩码等监督。[损失定义][loss] · [局部运动对照][counts]

作者先在 MeViS 与 STGR 上训练，再扩至 PLM-Video-Human 的 rdcap 数据。MeViS 提供 1,662 段训练视频和 27,502 条带掩码的动作表达；STGR 是 PLM-Video-Human 的子集，含 2,048 段密集事件视频；完整 rdcap 划分有 55,002 段视频。论文报告在单张 H100 上以 bf16 训练 18,000 步。[训练设置][setup] · [数据规模消融][scale]

### 跟一次运球：哪一步能把球和人分开？

球被抱着移动时，它与人的点轨迹方向接近，模型可能把球并入持球者这一主体。球落下、触地反弹后，人和球出现不同的运动方向，论文图 5 中球获得了独立的描述、时间段和轨迹集合。两种情况揭示了方法的偏好：即使画面上一直有球，有没有形成独立的运动证据，也会影响模型是否单独描述它。论文报告，在其测试中，单纯加密网格没有解决跟随主体一起运动的小物体遗漏。[原文图 5][ball] · [轨迹密度与失败分析][robust]

### 读源码时要留意的两处差别

公开实现把每条轨迹的时间序列折进一个向量，形成 **K 个整轨迹表示**；论文图解将 CAR 的输入描述为 **T × K 个逐帧轨迹表示**。公开推理入口还会先生成完整文本，再把生成序列送回解码器，取每个事件的**时间词和描述词的隐状态均值**查询轨迹；正文简写为由单个 `<TRK>` 的隐状态查询。两种写法都为每句话返回一个轨迹分布，但要复用作者权重，应按公开入口读取张量和输出。[论文 §3.2][arch] · [轨迹编码源码][src-enc] · [公开推理入口][src-infer] · [事件查询实现][src-query]

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 生成的描述及时间段准不准？

下表是 ActivityNet Captions 上的结果。SODA_c 联合衡量事件时序和描述质量，CIDEr、METEOR 比较生成语言与参考字幕。TCAM 的任务训练没有使用这个数据集，表中三种对照模型均在该数据集上训练过。[原表 3][caption]

| 方法 | SODA_c ↑ | CIDEr ↑ | METEOR ↑ |
|---|---:|---:|---:|
| PDVC | 6.0 | 29.3 | 7.6 |
| Vid2Seq | 5.9 | 30.2 | 8.5 |
| Streaming Vid2Seq | 6.2 | 37.8 | 10.0 |
| **TCAM（零样本迁移）** | **6.5** | **39.4** | **10.6** |

### 空间上指对了谁？评估时怎样挑事件？

Ref-YouTube-VOS 的标注指定了目标物体。TCAM 一次生成多条事件，作者按**结构词的平均对数似然**选取置信度最高的一条，将该句轨迹权重投影为掩码。J 衡量区域重叠，F 衡量轮廓吻合，J&F 是二者平均。下表保留“是否给了目标表达式”这一列，因为这项条件直接影响分数。TCAM 的任务训练也没有使用 Ref-YouTube-VOS。[原表 1][selection] · [原表 2][ground]

| 方法 | 测试时提供目标文字 | J ↑ | F ↑ | J&F ↑ |
|---|---|---:|---:|---:|
| ReferFormer | 是 | 61.3 | 64.6 | 62.9 |
| OnlineRefer | 是 | 61.6 | 65.5 | 63.5 |
| UNINEXT | 是 | 67.6 | 72.7 | 70.1 |
| TCAM | 否 | 59.8 | 61.2 | 60.5 |

对同一组生成结果，若事后借助真值挑出最好的候选，TCAM 在 MeViS / Ref-YouTube-VOS 的 J&F 从 **52.0 / 60.5** 升至 **53.4 / 61.8**；若直接给入真值表达式，则达到 **56.2 / 64.5**。这组对照把两类困难分开了：从自己生成的几句中挑一句，和事先就知道应当找谁。[事件选择协议，表 1][selection]

### 指针找到了运动部位吗？复杂场景漏了多少？

| 检验 | 对照 | TCAM 的结果 | 怎么读 |
|---|---|---|---|
| 同一组轨迹中选出对应目标的点 | 等量随机选，命中约 4.0% | 取前 32 条，命中 **30.6%** | 在 TAP-Vid DAVIS 的 30 段视频上，同一跟踪器、同一候选网格比较选择能力 |
| STGR 的事件数 | 一律报 1 个，F1 **0.405** | F1 **0.690**，精确率 0.947、召回率 0.543 | 能报多个事件，主要错误仍是少报。这里评估数量 |
| MeViS 的主体数 | 一律报 1 个，F1 **0.483** | F1 **0.723**，精确率 0.882、召回率 0.612 | 用事件指针相似度聚类，再和标注主体数比较 |
| 移动部位分到的指针权重 | 在物体掩码内均匀分配，对照值为 **1.00** | 掩码 BCE **1.51**，运动加权 **1.69** | 中位数按部位所占面积归一化，检验指针是否偏向在动的局部 |

轨迹选择实验中，放宽到前 128 条，命中率降至 21.1%，仍高于同一候选集的随机值。另一个容易误读的数是跟踪 AJ：附表 S12 给 TCAM **64.8**、CoTracker3 **64.5**，前者只测指针选中的目标子集，后者测全部查询点，而 TCAM 的坐标本身也来自 CoTracker3。检验指针贡献应看上表的同网格比较。[计数与局部归因，表 4][counts] · [选点诊断，表 S10][points] · [AJ 协议，表 S12][tracking]

### 消融：能说对一句话，能不能说明它指对了地方？

| 配置 | MeViS 空间定位 J&F ↑ | ActivityNet 描述 METEOR ↑ |
|---|---:|---:|
| 仅视觉特征，移除轨迹编码器 | 35.4 | 7.1 |
| 移除视觉与轨迹的融合模块 | 46.8 | 8.9 |
| 移除 CAR，直接送入原始特征 | 41.7 | 6.4 |
| 移除定位损失 | **27.8** | **10.4** |
| 移除指针多样性损失 | 42.5 | 10.5 |
| 完整 TCAM | **52.0** | **10.6** |

最有解释力的是移除定位监督：METEOR 只损失 **0.2**，J&F 却损失 **24.2**。一段听起来合理的描述，并不足以证明模型把它和正确的画面位置联系起来。另一组从头训练的实验把结构词权重从 1.0 调至 1.5，多事件输出率从 12.4% 升至 86.5%；这个比例表示模型写出了至少两件事，事件数量是否正确仍应看上面的计数结果。[组件消融，表 S5][abl] · [结构词消融，表 S6][struct]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **一句话多了可以反查的证据。** 看传球视频时，可以分别检查“写的是谁”“从什么时候到什么时候”“高权重点落在谁身上”。其中任何一项出错，都还能回到对应的输出查看。论文把这三种能力分开测量，这一点对评估细粒度动作描述尤其有价值。[多人及分阶段案例][fig4] · [空间监督消融][abl]
- **对象与动作可以有不同的粒度。** 将人选对，只说明点落在人身上。要判断模型是否偏向真正运动的部位，还得和“在同一人身上按面积均匀分配”的指针对比。论文在不增加部位标签的情况下，用这个对照测出了运动加权的收益。若想进一步知道文字是否区分左手、右手，还需要独立的语义标注。[局部归因定义][counts] · [配对微调对照][parts]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **16 个时间位置限制了短事件的分辨率。** 同一个窗口覆盖越久，相邻采样位置在真实时间中相隔越远。公开入口允许把长视频切成多个窗口；跨窗口的同一人物身份和连续事件如何可靠衔接，作者仍列为后续问题。[论文结论][limits] · [推理入口的分窗选项][cli]
- **相机运动和主体运动有时难以分开。** 论文用全局仿射拟合后的残差定义运动，并按相机位移分层检查表现。把显式补偿作为额外输入，在对照中只增加 0.2 J&F。这个定义有助于分析实验，不能直接推广为换镜头、主体占满画面或严重遮挡时都能维持身份。[相机实验，附表 S1–S2][camera]
- **二维点缺少三维骨架和接触信息。** 肢体重叠时，正确描述和局部轨迹可以支持“画面里有人接球”，但模型没有输出手指关节角度、手与球的三维距离或接触力。若把它用作生成动作的评估器，需要为这些目标另外设计测量。[输出定义][task] · [运球示例][ball]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **MoPort 与 TCAM 是两种不同的视频动作入口。** MoPort 从已检测的人体关节和相机内参出发，关心换机位后能否保住原动作语义。TCAM 从整个画面的点网格出发，关心当前有几个主体、哪条描述属于哪个主体，也可以描述人手之外的球。要比较它们，应先问你需要的是“从不同机位认出同一动作”，还是“在一次多人互动中找到每句话的主体”。[站内 MoPort 解读](/blog/arxiv2026-moport/) · [TCAM 任务定义][task]
- **FiGMo 与 TCAM 都关心动作在何时发生。** FiGMo 把时间附在人体姿态上，让语言模型结合骨架回答问题。TCAM 将时间写进自动生成的事件，同时保留二维轨迹作为位置证据。想构造细粒度动作数据时，可以借鉴 TCAM 的事件格式保存候选片段，再验证人体侧别、动作词义和边界是否可靠。[站内 FiGMo 解读](/blog/wacv2027-figmo/) · [TCAM 结构化输出][arch]
- **对共语手势研究的启发。** 可以拿两个人同屏、只有一人用手指向屏幕的片段做测试：分别核查模型是否发现了该事件、是否选对人和手、是否标对时刻。TCAM 接收视频，若还要识别“这次指向是在解释哪一句话”，需要再引入语音或转录及其对齐。这是本文之外可实际检验的问题。[多人示例][fig4] · [输入定义][task]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[WACV 2027 官方录用名单][venue] · [arXiv v3 正文及附录][html] · [PDF][pdf] · [作者项目与视频演示][project] · [官方 GitHub][code] · [Hugging Face 权重][weights]

</div>

[venue]: https://wacv.thecvf.com/Conferences/2027/AcceptedPapers
[abs]: https://arxiv.org/abs/2512.10607
[html]: https://arxiv.org/html/2512.10607v3
[pdf]: https://arxiv.org/pdf/2512.10607v3
[project]: https://ostadabbas.github.io/TCAM.io/
[code]: https://github.com/ostadabbas/TCAM-Track-and-Caption-Any-Motion
[weights]: https://huggingface.co/bishoygaloaa/tcam/tree/main
[intro]: https://arxiv.org/html/2512.10607v3#S1
[fig1]: https://arxiv.org/html/2512.10607v3#S0.F1
[fig3]: https://arxiv.org/html/2512.10607v3#S2.F3
[fig4]: https://arxiv.org/html/2512.10607v3#S4.F4
[ball]: https://arxiv.org/html/2512.10607v3#S4.F5
[task]: https://arxiv.org/html/2512.10607v3#S3.SS1
[arch]: https://arxiv.org/html/2512.10607v3#S3.SS2
[loss]: https://arxiv.org/html/2512.10607v3#S3.SS3
[setup]: https://arxiv.org/html/2512.10607v3#S4.SS1
[selection]: https://arxiv.org/html/2512.10607v3#S4.T1
[ground]: https://arxiv.org/html/2512.10607v3#S4.T2
[caption]: https://arxiv.org/html/2512.10607v3#S4.T3
[counts]: https://arxiv.org/html/2512.10607v3#S4.T4
[robust]: https://arxiv.org/html/2512.10607v3#S4.SS6
[limits]: https://arxiv.org/html/2512.10607v3#S5
[camera]: https://arxiv.org/html/2512.10607v3#S1a
[abl]: https://arxiv.org/html/2512.10607v3#S5.T5
[struct]: https://arxiv.org/html/2512.10607v3#S5.T6
[scale]: https://arxiv.org/html/2512.10607v3#S5.T7
[parts]: https://arxiv.org/html/2512.10607v3#S6.T9
[points]: https://arxiv.org/html/2512.10607v3#S7.T10
[tracking]: https://arxiv.org/html/2512.10607v3#S8.T12
[car]: https://arxiv.org/html/2512.10607v3#S9.F1
[cli]: https://github.com/ostadabbas/TCAM-Track-and-Caption-Any-Motion/blob/ef75a37e25726e547dff25eab1c0d1f97724b546/infer.py#L49-L65
[src-enc]: https://github.com/ostadabbas/TCAM-Track-and-Caption-Any-Motion/blob/ef75a37e25726e547dff25eab1c0d1f97724b546/tcam/models/trajectory_tokenizer.py#L133-L162
[src-infer]: https://github.com/ostadabbas/TCAM-Track-and-Caption-Any-Motion/blob/ef75a37e25726e547dff25eab1c0d1f97724b546/tcam/pipeline.py#L239-L251
[src-query]: https://github.com/ostadabbas/TCAM-Track-and-Caption-Any-Motion/blob/ef75a37e25726e547dff25eab1c0d1f97724b546/tcam/models/pointer_head.py#L223-L257
