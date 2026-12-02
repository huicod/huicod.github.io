---
title: "[CVPR2025] TaoAvatar：数字人抬手说话时，衣袖和表情怎样在头显里实时跟上？"
description: "解读 TaoAvatar 的穿衣人体模板、网格形变蒸馏与高斯位置和颜色补偿。对照原表解释全身与脸部画质，并沿 Vision Pro 演示区分语音表情、动作库、20 FPS 动画和 90 FPS 双目显示。"
pubDate: "2026-12-02T20:03:00+08:00"
badge: "Paper"
tags: ["TaoAvatar", "CVPR 2025", "全身数字人", "3D Gaussian Splatting", "SMPL-X", "实时角色动画", "增强现实", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />

<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**原文与实机效果**　[可翻译的 arXiv HTML 全文及附录][html] · [会议 PDF][pdf] · [直接播放 Vision Pro 对话演示][demo]

<details class="paper-meta"><summary>论文信息与阅读范围 · CVPR 2025 Highlight</summary>

*TaoAvatar: Real-Time Lifelike Full-Body Talking Avatars for Augmented Reality via 3D Gaussian Splatting*。作者为 Jianchuan Chen、Jingchuan Hu、Gaige Wang、Zhonghua Jiang、Tiansong Zhou、Zhiwen Chen 和 Chengfei Lv，来自阿里巴巴。发表于 CVPR 2025，第 10723–10734 页。下文依据会议正文、补充材料、作者演示与公开 Android 示例源码。速度和画质均为论文报告值，未在本机复测。[会议记录][venue] · [作者项目][project] · [Android 示例][app]

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**给定一个人的身体姿势、手势和面部表情，TaoAvatar 让头显里的观众能从自己的视角，实时看见这个人怎样抬手、张嘴，以及衣服怎样跟着动。** 作者先用多机位视频为穿着这套衣服的演员建模，再把昂贵的形变计算拆给一层会动的网格和一层补细节的 3D 高斯。看对话演示时可以注意两件事：回复音频驱动嘴脸，身体动作另由动作库提供；论文要解决的是怎样把这些驱动信号画成可信的全身人物。[方法总图][fig2] · [演示系统图][fig13] · [对话视频][demo]

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状**　SMPL-X 这样的人体模型已经有骨架、可动手指和面部表情参数。把 3D 高斯附到可驱动的人体表面，还能从多视角照片学到肤色、发丝、布料纹理等真人外观。[方法 §3.1][surface]

**现有痛点**　裙摆和人体腿部之间有空隙。把裙子的纹理贴在一个裸身模板上，演员分开双腿时，模板本身就缺少承载裙摆的表面。反过来，直接从影像学习完整衣着，又要设法保住眨眼、露齿和手指姿势这些表达能力。[模板比较][templatecomparison] · [主文比较][compare]

**核心矛盾**　一次抬臂同时带来肩肘的大范围运动、袖口的小形变和腋下阴影的变化。有能力逐处预测这些细节的大网络，在桌面显卡上也只有 16 FPS，头显还要及时更新左右眼的视图。[原表 1][t1] · [部署细节][deploy]

**本文目标**　为具体演员制作一套可复用的全身数字人资产，既能接受新姿势和新表情，也能在移动设备上以交互速度从不同视角显示。[项目页][project] · [同一动作驱动不同角色，图 5][fig5]

**切入角度**　把两种变化分开看。裙摆整体往哪边移，适合由较稀疏的网格顶点带动；同一小块布上的褶皱位置和明暗，还可以在附着的高斯上微调。[方法 §3.2][baking]

**核心 idea**　训练时让教师学习逐高斯的细致变化，再把其中可由表面共同解释的位移教给网格。部署时只求网格位移，再用少量随姿态和表情变化的系数组合出高斯的位置与颜色补偿。[原文图 2][fig2] · [蒸馏中间结果][fig12]

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

从输入到输出有两个阶段。**制作资产时**，输入是同一演员的标定多视角视频和逐帧拟合的人体参数，输出是带衣着几何、外观高斯和轻量网络的个人模型。**播放时**，输入变为这一帧的身体、手部姿势、表情和观看视角，输出是渲染图像。在头显里，同一套三维角色状态可以从左右眼分别观看。[原文图 2][fig2] · [附录 A][deploy]

<figure class="reading-figure"><a href="/paper-notes/taoavatar/architecture.svg" target="_blank" rel="noopener"><img loading="lazy" src="/paper-notes/taoavatar/architecture.svg" alt="TaoAvatar 中文架构图。多视角采集得到穿衣模板和附着高斯。教师形变蒸馏给网格，位置与颜色补偿留给高斯。上线后分别接收身体动作和音频表情，再异步渲染双目画面。" /></a><figcaption>依据原文图 2、10、13 和部署说明重绘。沿中间一行看训练时教师教给学生什么，再沿底行看用户与角色对话时实际运行哪些模块。点击可放大。</figcaption></figure>

### 关键设计

1. **先给衣服建立可以被骨架带动的表面。** 选接近 T 姿态的一帧，用 NeuS2 从多视角重建完整几何，分割出衣物、头发和鞋，将人体蒙皮权重传给这些部件，再通过逆蒙皮还原到标准 T 姿态。与保有原生脸、手拓扑的 SMPL-X 合在一起，就是个人化的 **SMPLX++**。在约 4.5 万个三角面上初始化约 22 万个高斯。每个高斯记住父三角面、面内位置和离开表面的距离，以及方向、尺度、透明度、外观。手臂一抬，袖面改变位置和朝向，附在其上的一组高斯就一起移动。[穿衣模板与绑定][surface] · [附录图 7][fig7]
2. **让教师看见关节姿态之外的变化。** 作者把当前姿态下的三维坐标和部件标签写到标准模板，正反面各渲染一张位置图。StyleUnet 读取这两张图和视线方向，输出各处高斯的位移与其他属性残差。训练用多视角 RGB 图像监督最终画面，并用重建的法线约束表面方向。这一步得到既能跟随动作、又能表现衣料细节的教师。[教师网络][baking]
3. **学生学习顶点该移到哪里。** 轻量的五层 MLP 读取顶点标准坐标的位置编码、63 维身体姿态和 32 维逐帧向量，预测每个顶点的位移。身体分支给出基础位移，衣物分支只对衣物顶点追加修正。训练把顶点位移也投回正反两张图，与教师的高斯位移对齐；还比较渲染结果，以及标记身体、衣物和局部位置的图，以减少皮肤穿出衣服。这样，学生除了学习最后一张图应当长什么样，还得到“这片表面应当往哪走”的监督。[附录图 10][fig10] · [穿插对照，图 14][fig14]
4. **用两组基底补回网格带不动的细节。** 每个高斯分别学习一组位置基底和一组颜色基底。面部表情映射出 8 个权重，身体姿态映射出 20 个，拼成 28 维系数后做加权组合。位置补偿可以挪动衣褶或发丝，颜色补偿可以表现手臂挡住衣服后产生的局部阴影。最后这一阶段冻结网格形变网络，只优化映射网络和基底。这里的 28 个数是外观与形变的组合权重，没有“一维就是一个手势”的含义。[补偿公式与训练][baking] · [实现设置][settings]

### 演示里，说话和抬手各是谁在驱动？

看附图 13 的两个箭头。用户的语音经过 Paraformer 识别，Qwen2.5-3B 生成回复文本，Bert-VITS2 合成回复声音，UniTalker 再从这段声音预测面部形变系数。图的上方另有一条 **Body Motion Library → Response Motion**。两路在数字人处汇合。Android 公开示例也能分别看到说话／空闲身体片段的切换，以及面部与下颌参数的处理。论文没有给出从回复语义逐帧生成三维手势的训练或评测。例如角色说“看这里”并抬手时，TaoAvatar 能显示手、衣袖与脸；要指中哪件展品，仍取决于上游提供的动作。[Vision Pro 原图][fig13] · [Android 身体动作切换][bodycode] · [面部与下颌代码][facecode]

<figure class="reading-figure"><a href="/paper-notes/taoavatar/agent-pipeline.webp" target="_blank" rel="noopener"><img loading="lazy" src="/paper-notes/taoavatar/agent-pipeline.webp" alt="作者图 13。下方从语音识别、语言模型、语音合成到面部表情系数，上方另有身体动作库输出回应动作。" /></a><figcaption>Chen 等，arXiv v2 图 13。读图时看最右侧两种输入，Facial BS Coefficient 来自回复音频，Body Motion 来自动作库。本站仅转换图片格式。<a href="https://arxiv.org/html/2503.17032v2#A2.F13">原图</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption></figure>

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

**评测对象。** TalkBody4D 包含 4 位演员，每人两套服装。论文描述的拍摄配置为 48 个全身机位加 12 个脸部机位，每段约 6,000 帧。作者项目页列出 8 段序列，数据卡写 4 段，两处都写明 59 台标定相机、每段 800–1,000 帧，下载需申请。论文还用 ActorHQ 的 4 段序列以及另外的舞蹈与夸张表情样本测试复杂运动。图像指标在 1500 × 2000 的人物蒙版区域计算，脸部裁剪单独打分。[实验设置][settings] · [指标定义][metrics] · [项目页 Datasets][project] · [公开数据卡][data]

### 新手势和表情下，哪里保住了细节？

以下取原表 1 的“新手势与表情”列。括号外为全身，括号内为脸部；PSNR、SSIM 越高越好，感知距离 LPIPS 越低越好。速度列单独测于 RTX 4090。[原表 1，含新视角结果][t1]

| 方法 | PSNR ↑ 全身（脸） | SSIM ↑ 全身（脸） | LPIPS ↓ 全身（脸） | FPS ↑ |
|---|---:|---:|---:|---:|
| GaussianAvatar | 25.99（23.15） | .9232（.8092） | .12265（.26207） | 54 |
| 3DGS-Avatar | 26.46（23.32） | .9157（.8184） | .11804（.21632） | 55 |
| MeshAvatar | 27.08（23.58） | .9229（.7965） | .10783（.24947） | 22 |
| AnimatableGS | 28.05（23.68） | .9328（.8142） | .09191（.22673） | 16 |
| TaoAvatar 教师 | 28.28（24.28） | .9336（.8291） | **.07385**（.18176） | 16 |
| TaoAvatar 学生 | **28.38（24.99）** | **.9389（.8525）** | .08874（**.13364**） | **156** |

**学生的脸更接近参考图，教师保留衣料细节更好。** 新手势下，学生的脸部 LPIPS 从教师的 .18176 降至 .13364，全身 LPIPS 却从 .07385 升至 .08874。单看全身 PSNR 会错过这层取舍。在新视角任务中也有相同趋势。在复杂动作与表情测试中，教师／学生的全身 LPIPS 为 .05581／.07326，脸部为 .14996／.13914。附录给出一个解释：高斯总数相近，学生分给头部约 7 万个，教师约 1.9 万个。[原表 1][t1] · [复杂场景原表 2][t2] · [高斯分布原表 4][t4]

<figure class="reading-figure"><a href="/paper-notes/taoavatar/teacher-student.webp" target="_blank" rel="noopener"><img loading="lazy" src="/paper-notes/taoavatar/teacher-student.webp" alt="格纹裙人物的实拍、教师、学生和各自误差图，右上角放大脸部，可比较面部细节与裙子纹理。" /></a><figcaption>Chen 等，arXiv v2 图 15。从左依次是真实图像、教师、教师误差、学生、学生误差。先对照放大的脸，再看格纹裙。图中打分属于这个例子，上表是测试集统计。本站仅转换图片格式。<a href="https://arxiv.org/html/2503.17032v2#A3.F15">原图</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption></figure>

### 消融：网格形变和高斯补偿各贡献什么？

| 原表 3 的改动 | PSNR ↑ | SSIM ↑ | LPIPS ↓ | 点到表面距离 P2S ↓ | Chamfer 距离 ↓ |
|---|---:|---:|---:|---:|---:|
| 改用原始 SMPL-X 模板 | 28.47 | .9476 | .07899 | .7690 | .9995 |
| 去掉网格非刚性形变 | 32.10 | .9734 | .03814 | .4877 | .5007 |
| 去掉高斯非刚性补偿 | 31.16 | .9686 | .03932 | .2968 | .3068 |
| 去掉教师，直接训练学生 | 32.67 | .9751 | .03769 | .5236 | .5359 |
| 完整模型 | **33.29** | **.9772** | **.03464** | **.2953** | **.3052** |

换回贴体模板，几何误差最大。去掉网格形变，P2S 从 .2953 升至 .4877；保留网格、只去掉高斯补偿，P2S 只升至 .2968，但 PSNR 降了 2.13 dB。前者关系到整片表面能否贴合人和衣物，后者的影响更多体现在最终图像。直接训练小网络时，P2S 升至 .5236，也说明教师提供的形变监督有价值。两个几何指标都以 NeuS2 重建网格作为伪真值。[原表 3][t3] · [视觉消融，图 6][fig6]

### “实时”有三个口径

| 场景 | 作者报告值 | 实际测到什么 |
|---|---|---|
| RTX 4090，1500 × 2000 | 教师 16 FPS，学生 156 FPS | 相同分辨率下约 9.75 倍，桌面主表未使用移动端异步插值策略 |
| Apple Vision Pro 动画 | 20 FPS | 角色状态约每 50 毫秒更新一次，与训练视频采集帧率一致 |
| Apple Vision Pro 双目显示 | 2000 × 1800，90 FPS | 渲染端在动画更新之间做插值，显示间隔约 11.1 毫秒 |

这解释了为什么同一套头显演示同时出现 20 和 90 两个数字。移动端还对 MLP 使用 FP16，对高斯排序使用 16 位无符号整数。作者报告对话演示各模型在本机运行，未报告从用户说完一句话到首个可见回应的完整延迟。[原图 1][fig1] · [部署细节][deploy] · [实机视频][demo]

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **蒸馏改变了计算发生的位置。** 一个三角面带动多个高斯。若一小片衣服整体向外鼓，计算几个顶点的位移就能让整组高斯跟过去；只有这片区域内部不一致的变化才需要逐高斯补偿。这解释了为什么可以换掉大网络，又能保住大部分几何贴合。[图 2][fig2] · [图 12][fig12]
- **脸与全身要分开验。** 上面格纹裙的例子提醒我们，交互时观众最在意的嘴、眼所占像素很少。报告全身外观的同时单列头部，并展示两种模型怎样分配高斯，才能解释为什么更快的学生在脸上反而更好。[评测说明][metrics] · [原表 4][t4]

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

- **同一个姿势可以对应不同的裙摆。** 刚转身停住和从静止开始转身，骨架角度可以一样，裙摆因惯性却应不同。离线重动画可以借教师优化逐帧向量；在线演示固定使用第一帧的向量。作者展示的舞蹈失败例里，教师已经学不准的宽大裙摆，学生也难以恢复。SMPL-X 拟合偏离图像时还会带来额外伪影。[重动画实现][deploy] · [失败图 16][failure]
- **更换演员或造型有制作成本。** 每人的衣物几何和外观来自多机位采集。图 5 展示同一套骨架与表情驱动几位已经建好的角色。实验并未验证凭一张新人物照片即时创建同等质量的资产。论文列出参考高斯优化 1 万步、教师 60 万步、学生蒸馏 3 万步和补偿微调 10 万步，但没有给出一套资产的完整制作工时。[图 5][fig5] · [训练设置][settings]

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **Animatable Gaussians 是读懂教师的起点。** TaoAvatar 延用了根据正反两面位置图学习高斯形变的思路，换上有脸手先验与独立衣物表面的模板，再将教师的位移转给轻量网格。若关心这篇相对前作改了什么，可以并读附录的比较和表 1 的两行 16 FPS 结果。[作者对前作的讨论][discussion] · [原表 1][t1]
- **MIBURI 与 TaoAvatar 解决对话角色的相邻环节。** MIBURI 研究给定流式对话后，角色接下来怎样做手势和表情；TaoAvatar 研究取得姿态与表情后，如何及时画出具体演员的外观。评估前者要检查手势落点、节拍与响应，评估后者要看同一驱动下的脸、衣物、几何与帧率。把两者接起来还需要转换动作表示、坐标和帧率，本文没有做这一组合实验。[站内 MIBURI 解读](/blog/cvpr2026-miburi/) · [TaoAvatar 的驱动例子][fig5]
- **U-Mind 提供了一个系统层面的对照。** 站内 U-Mind 解读讨论了生成语音和动作之后，怎样把结果交给受 SMPL-X 驱动的高斯角色。设计一个会指着展板讲解的数字人时，应分别检查手指有没有指中内容，以及观众从侧面看时手和袖口是否仍然可信。TaoAvatar 提供的是后一个问题的实验依据。[站内 U-Mind 解读](/blog/cvpr2026-u-mind/) · [作者对话演示][demo]

<span id="reading-8" class="reading-anchor"></span>

## 来源

[arXiv HTML 全文及附录][html] · [CVPR 出版记录][venue] · [会议 PDF][pdf] · [会议补充材料][supp] · [项目与视频][project] · [TalkBody4D 数据集][data] · [MNN Android 示例与模型清单][app]。公开 Android 工程展示如何运行预制资产；论文里的多视角采集、教师训练和学生蒸馏属于资产制作阶段。

</div>

[html]: https://arxiv.org/html/2503.17032v2
[venue]: https://openaccess.thecvf.com/content/CVPR2025/html/Chen_TaoAvatar_Real-Time_Lifelike_Full-Body_Talking_Avatars_for_Augmented_Reality_via_CVPR_2025_paper.html
[pdf]: https://openaccess.thecvf.com/content/CVPR2025/papers/Chen_TaoAvatar_Real-Time_Lifelike_Full-Body_Talking_Avatars_for_Augmented_Reality_via_CVPR_2025_paper.pdf
[supp]: https://openaccess.thecvf.com/content/CVPR2025/supplemental/Chen_TaoAvatar_Real-Time_Lifelike_CVPR_2025_supplemental.pdf
[project]: https://pixelai-team.github.io/TaoAvatar/
[demo]: https://pixelai-team.github.io/TaoAvatar/static/videos/AIAgent_low_low.mp4
[data]: https://huggingface.co/datasets/PixelAI-Team/TalkBody4D
[app]: https://github.com/alibaba/MNN/blob/e40f111331da09c35e3d80b14ad2d683eaa1975e/apps/Android/MnnTaoAvatar/README.md
[bodycode]: https://github.com/alibaba/MNN/blob/e40f111331da09c35e3d80b14ad2d683eaa1975e/apps/Android/MnnTaoAvatar/app/src/main/jni/nnr_avatar_render.cpp#L314-L350
[facecode]: https://github.com/alibaba/MNN/blob/e40f111331da09c35e3d80b14ad2d683eaa1975e/apps/Android/MnnTaoAvatar/app/src/main/jni/nnr_avatar_render.cpp#L421-L448
[fig1]: https://arxiv.org/html/2503.17032v2#S0.F1
[fig2]: https://arxiv.org/html/2503.17032v2#S3.F2
[surface]: https://arxiv.org/html/2503.17032v2#S3.SS1
[baking]: https://arxiv.org/html/2503.17032v2#S3.SS2
[settings]: https://arxiv.org/html/2503.17032v2#S4.SS1
[compare]: https://arxiv.org/html/2503.17032v2#S4.SS2
[t1]: https://arxiv.org/html/2503.17032v2#S4.T1
[t2]: https://arxiv.org/html/2503.17032v2#S4.T2
[fig5]: https://arxiv.org/html/2503.17032v2#S4.F5
[fig6]: https://arxiv.org/html/2503.17032v2#S5.F6
[t3]: https://arxiv.org/html/2503.17032v2#S5.T3
[deploy]: https://arxiv.org/html/2503.17032v2#A1
[fig7]: https://arxiv.org/html/2503.17032v2#A0.F7
[templatecomparison]: https://arxiv.org/html/2503.17032v2#A1.F8
[fig10]: https://arxiv.org/html/2503.17032v2#A1.F10
[t4]: https://arxiv.org/html/2503.17032v2#A1.T4
[fig12]: https://arxiv.org/html/2503.17032v2#A1.F12
[metrics]: https://arxiv.org/html/2503.17032v2#A2
[fig13]: https://arxiv.org/html/2503.17032v2#A2.F13
[fig14]: https://arxiv.org/html/2503.17032v2#A2.F14
[discussion]: https://arxiv.org/html/2503.17032v2#A3
[failure]: https://arxiv.org/html/2503.17032v2#A4.F16
