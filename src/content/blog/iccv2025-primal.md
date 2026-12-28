---
title: "[ICCV2025] PRIMAL：Physically Reactive and Interactive Motor Model for Avatar Learning"
description: "解读 PRIMAL 如何从 AMASS 无标注短片段学习单帧条件的动作先验，用 0.5 秒自回归 DDPM 递归生成长动作，并通过速度扰动、方向速度引导和 ControlNet-like 适配器实现交互控制。"
pubDate: "2026-12-29T02:20:00+08:00"
badge: "Paper"
tags: ["PRIMAL", "ICCV 2025", "Avatar Learning", "动作生成", "运动扩散", "交互控制", "物理反应", "ControlNet", "SMPL-X", "Paper-Notes"]
---

<link rel="stylesheet" href="/paper-notes/paper-reading.css?v=20261026-batch" />
<div class="paper-reading" lang="zh-CN">

<nav class="reading-toc" aria-label="本文目录"><strong>阅读目录</strong><ol><li><a href="#reading-1">一句话总结</a></li><li><a href="#reading-2">研究背景与动机</a></li><li><a href="#reading-3">方法详解</a></li><li><a href="#reading-4">实验关键数据</a></li><li><a href="#reading-5">亮点与洞察</a></li><li><a href="#reading-6">局限与展望</a></li><li><a href="#reading-7">相关工作与启发</a></li><li><a href="#reading-8">来源</a></li></ol></nav>

**阅读入口**　[可翻译的 arXiv HTML 全文][html] · [ICCV 2025 PDF][pdf] · [官方项目页][project] · [官方代码][code]

<details class="paper-meta"><summary>论文信息与阅读范围 · ICCV 2025</summary>

*PRIMAL: Physically Reactive and Interactive Motor Model for Avatar Learning*。作者为 Yan Zhang、Yao Feng、Alpár Cseke、Nitin Saini、Nathan Bajandas、Nicolas Heron、Michael J. Black，来自 Meshcapade、Stanford University 与 Max Planck Institute for Intelligent Systems。论文发表于 ICCV 2025，arXiv:2503.17544，当前按 arXiv v2 全文核对。

本文的 “physically reactive” 需要谨慎理解。PRIMAL 是纯数据驱动的动作扩散模型，没有物理引擎、接触标签或显式力学求解器。它用短时间窗口、关节位置与速度损失，以及首帧速度扰动，学习出看起来像物理反应的动作。论文也明确报告了偶发的非物理动作，因此不能把它当作具备动力学保证的控制器。

</details>

<span id="reading-1" class="reading-anchor"></span>

## 一句话总结

**PRIMAL 先从 AMASS 的无标注短片段中学习“下一小段身体会怎样动”，每次只从一个初始状态生成约 0.5 秒、15 帧动作，再把上一段最后一帧递归地交给模型，以获得任意长度的流式动作。**

它将动作先验和任务控制分开。冻结的基础模型负责短时运动连续性，首帧关节速度可以诱发 kick、run、backflip、roll 等反应，classifier-based guidance 可以控制移动速度与朝向，ControlNet-like adaptor 则用少量个性化动作或目标位置数据适配新任务。这个设计让动作更适合交互式 avatar，但“像物理”来自数据分布和损失设计，不等于真实力学模拟。

<span id="reading-2" class="reading-anchor"></span>

## 研究背景与动机

**领域现状：** 人体动作扩散模型已经能够根据文本、动作类别或轨迹生成整段动作，但多数方法以离线序列为主要目标。交互式 avatar 还需要在当前姿态受到推、撞或控制输入时迅速给出下一段连续动作。

**现有痛点：** 直接一次生成很长的动作会让采样成本、姿态漂移和脚滑问题叠加。另一方面，使用大量带语义标签的数据训练一个动作控制器，适配新的角色、动作类别或目标点也很昂贵。

**核心矛盾：** 半秒以内的身体运动受当前姿态和速度强烈约束，适合学习一个低层 motor prior；长时间动作又需要动作类别、空间目标和方向速度等高层条件。把两类因素全部压进一个长序列生成器，会同时增加响应延迟和适配成本。

**本文目标：** 学习一个从单个初始状态出发的自回归动作模型，使 avatar 能够连续生成动作、响应首帧速度扰动，并通过少量数据适配语义动作和空间目标。

**切入角度：** 用 0.5 秒短窗口捕捉局部运动规律。基础模型不依赖动作标签和文本，只学习身体状态的短时转移。长动作通过反复 rollout 获得，任务条件通过旁路 adaptor 或采样时 guidance 注入。

**核心 idea：** 让基础模型回答“下一小段怎么动”，让速度扰动、目标引导和 ControlNet-like adaptor 回答“往哪里动、做哪类动作”。这种分层减少了重新训练完整生成器的需要。

<span id="reading-3" class="reading-anchor"></span>

## 方法详解

### 整体框架

<figure class="reading-figure"><a href="/paper-notes/iccv2025-primal/architecture.svg" target="_blank" rel="noopener"><img loading="lazy" src="/paper-notes/iccv2025-primal/architecture.svg" width="1200" height="1130" alt="PRIMAL 架构图。AMASS 无标注短片段进入单帧条件 DDPM，输出半秒动作并递归续写。下方展示速度扰动、方向速度 guidance 与冻结主干上的 ControlNet-like adaptor。" /></a><figcaption>本站依据论文第 3–5 节、附录和官方实现重绘。上半部分是无监督预训练和递归推理，下半部分是推理控制与少样本适配。图中“物理”标注特意写成边界说明，因为论文没有使用物理仿真。点击图片可放大。</figcaption></figure>

PRIMAL 的主模型是一个自回归 DDPM。训练时从 AMASS 中抽取 30 fps 的 15 帧短片段，给模型一个初始状态和未来动作段的噪声版本。推理时先生成一个 0.5 秒片段，再把它的最后一帧作为下一段的初始状态。每段都在身体中心坐标中生成，随后变回世界坐标。

### 关键设计

1. **直接在 SMPL-X 动作空间中建模**

   每帧状态写成
   \[
   x=(r,\varphi,\theta,J,\dot J)\in\mathbb{R}^{267}.
   \]
   其中 root translation \(r\) 是 3 维，root rotation \(\varphi\) 是 6D 旋转，22 个身体关节的旋转 \(\theta\) 是 126 维，关节位置 \(J\) 和速度 \(\dot J\) 各是 66 维。身体形状 \(\beta\) 在生成过程中固定。

   论文没有训练 VAE、VQ tokenizer 或离散动作 token。模型直接对连续动作段做 DDPM 去噪，这使得输入状态、关节位置和速度可以在同一个控制接口里被修改。

2. **单帧条件的 InContext Transformer**

   去噪器写成 \(G(t,X^t,x_0)\)。时间步嵌入和初始状态嵌入先相加，然后与带噪未来动作段的 frame token 拼接后送入 Transformer。主配置是 10 个 Transformer block、256 维 latent、8 个 attention heads、2048 维 FFN、SiLU 激活和 50 个 DDPM 反向步。

   作者还比较了把条件注入 AdaLN 的版本。InContext 版本在运动真实性和速度上更好，因此主实验继续使用 InContext。

3. **FK 与 FKV 让关节位置和速度参与训练**

   训练目标为
   \[
   \mathcal{L}=\mathcal{L}_{simple}+\gamma_1\mathcal{L}_{FK}+\gamma_2\mathcal{L}_{FKV}.
   \]

   \(\mathcal{L}_{simple}\) 是标准 DDPM clean-sample loss。给定预测的 SMPL-X 旋转和平移，前向运动学可以得到关节位置，形成 \(\mathcal{L}_{FK}\)。再对关节位置求速度，与状态中的 \(\dot J\) 对齐，得到 \(\mathcal{L}_{FKV}\)。

   这两个损失让模型同时看到姿态、关节几何和运动变化。论文没有使用脚接触标签，接触和脚底稳定性是从动捕数据以及位置、速度约束中间接学到的。

4. **短窗口递归续写长动作**

   生成一段后，模型保留末帧状态作为下一段条件，重复执行身体中心化、DDPM 采样、重投影、落地和惯性融合。这样可以生成任意长度的动作，而且每次只需要对半秒窗口采样。

   这也是 PRIMAL 的重要取舍。它没有显式的长程记忆，长期行为主要依赖当前末帧和外部控制。若要求“连续走十步并在第十步停下”，还需要额外的任务规划或记忆模块。

5. **用首帧速度扰动产生可解释的反应**

   PRIMAL 把关节速度作为初始状态的一部分。推理前修改某些关节的初始速度，就能诱发不同的运动模式。论文示例包括：

   - 给膝盖和脚踝一个向上的速度，产生 kick。
   - 给骨盆、颈部和肩部向前的速度，产生 forward run。
   - 给头部一个向后的速度，产生 backflip。
   - 给头部、肩膀和肘部组合速度，产生 forward roll。

   这些动作展示了模型对训练分布外状态的反应能力。它们不是通过 \(F=ma\) 在模拟器中积分得到的，作者只是利用速度状态干预和数据驱动先验获得视觉上合理的后续动作。

6. **CBG 通过解析梯度控制速度和朝向**

   CBG 使用两个 guidance loss。移动损失把半秒窗口内 22 个关节的平均速度拉向目标速度 \(\mathbf v_{goal}\)，朝向损失把最后一帧的 facing vector 拉向目标方向 \(\mathbf r_{goal}\)。

   控制对象是状态中的 \(J\) 和 \(\dot J\)，不是直接修改 SMPL-X 的 \(r,\varphi,\theta\)。为了满足实时性，作者推导了这些损失的解析梯度，不使用额外的自动微分循环。实验设置了前、左、右、后四个方向和 1 m/s、4 m/s 两种速度。

7. **ControlNet-like adaptor 只训练控制支路**

   基础模型训练需要几天，因此作者冻结所有基础 Transformer 参数，在每个 Transformer block 放置一个可训练副本。控制 embedding 与前一层输出相加后进入该副本，适配器的结果再注入基础网络。

   这个结构被用于两种任务。第一种是用动作类别 embedding 生成少样本个性化动作。第二种是把 2D pelvis target 映射成控制 latent，让 avatar 朝目标点移动。动作类别还可以用 CFG 调节控制强度，目标点则可以随递归段落更新。

8. **测试时处理保证连续播放**

   每一段生成前，作者可以用 SMPL-X 参数重新投影关节，防止关节位置与身体模型漂移。生成后找出 0.5 秒窗口中的最低关节，将整个片段沿竖直方向 snap 到地面，再用 inertialization blending 平滑首帧和新片段的速度差。

   这些操作提升了视觉质量，但它们属于推理后处理，不是模型从训练中自动学出的物理约束。附录消融也显示，inertialization 对减少抖动和脚滑更稳定，joint reprojection 对姿态流形更有帮助，单独使用时可能略微增加足部滑动。

### 训练与推理流程

- **基础训练：** AMASS 各子集降到 30 fps，随机抽取 15 帧。AdamW 学习率为 \(10^{-4}\)，batch size 512，30,000 epochs，对应 480K iterations，EMA 从第 1,500 个 epoch 开始使用，单张 NVIDIA H100 训练一个高质量版本约 3–4 天。
- **生成一个片段：** 将初始状态变到 body-centric 坐标，加入条件 embedding，对未来动作噪声执行 DDPM reverse diffusion，再做关节重投影、落地和惯性融合，最后变回世界坐标。
- **递归生成：** 将本段末帧作为下一段初始状态，反复执行上面的过程。
- **动作适配：** Mocapade3.0 的五类动作总计约 3 分钟，每类 5–7 个约 5 秒序列。适配器使用 AdamW、学习率 \(10^{-4}\)、batch size 16、1000 epochs，共约 19K iterations。
- **单段推理速度：** 单张 RTX 6000 上，50 步加后处理、CBG 和 ControlNet 约 364.679 ms 生成 0.5 秒。减少到 10 步后约 86.329 ms。去掉 ControlNet 时，50 步加后处理约 165.099 ms，加入 CBG 约 205.881 ms。

<span id="reading-4" class="reading-anchor"></span>

## 实验关键数据

### 1. 运动真实性

作者在 HumanEva 和 SFU 的初始状态上生成 8 秒动作，并用四个指标评估。ASR 是脚部接触地面且水平速度超过阈值的滑动帧比例，越低越好。ANCR 是最低身体关节没有穿入地面的比例，越高越好。ARD 是生成姿态到 AMASS 自然姿态流形的 Riemannian distance，越低越好。BPR 是人评中偏好基线而不是 InContext 的比例，越低表示越多人偏好 PRIMAL。

| 方法 | ASR ↓ | ANCR ↑ | ARD × 10⁻³ ↓ | BPR ↓ |
| --- | ---: | ---: | ---: | ---: |
| DiP，off-the-shelf | 0.067 | 1.000 | 7.373 | 20.81% |
| CLoSD，off-the-shelf | 0.019 | 1.000 | 1.994 | 9.17% |
| MotionLCM，off-the-shelf | 0.149 | 1.000 | — | — |
| DART，统一实现 | 0.072 | 1.000 | 0.077 | 34.88% |
| DiP，统一实现 | 0.065 | 1.000 | 0.174 | 41.15% |
| PRIMAL InContext | **0.024** | 1.000 | **0.074** | — |
| PRIMAL AdaLN | 0.036 | 1.000 | 0.147 | — |

PRIMAL InContext 的脚滑比例低于统一实现的 DART 和 DiP，ARD 也更低。BPR 的比较只对 InContext 和基线进行，不能把表中缺失的 InContext BPR 当作一个未报告的数值。另一个重要公平性问题是，PRIMAL 直接输出 SMPL-X 参数，而 DiP、CLoSD 和 MotionLCM 需要先把关节轨迹拟合到 SMPL-X，这个拟合过程可能影响 ARD 和人评。

### 2. 外部速度扰动后的响应

作者从 SFU 随机取 45 个初始状态，只修改首帧或基线所需的历史速度，再生成每个动作 3 秒。每个方法得到 225 条序列。

| 方法 | ASR ↓ | ANCR ↑ | ARD × 10⁻³ ↓ | BPR ↓ |
| --- | ---: | ---: | ---: | ---: |
| DART diffusion | 0.159 | 0.961 | 2.259 | 21.29% |
| DiP | 0.126 | 0.995 | 0.645 | 10.50% |
| PRIMAL InContext-8f | 0.172 | 0.995 | 7.903 | 30.66% |
| PRIMAL InContext | **0.088** | **1.000** | **0.511** | — |

8 帧版本的窗口较短，平均速度信息不够稳定。完整 15 帧版本在速度干预下反而更自然，说明半秒窗口兼顾了反应速度和局部运动上下文。

### 3. 少样本语义动作适配

| 方法 | ASR ↓ | ARD × 10⁻³ ↓ | R-precision ↑ |
| --- | ---: | ---: | ---: |
| 直接 finetuning | 0.253 | **0.060** | 0.87 |
| OmniControlNet | 0.299 | 0.063 | 0.90 |
| PRIMAL adaptor | **0.215** | 0.064 | **0.96** |

PRIMAL adaptor 在脚滑和动作分类准确率上最好，ARD 与直接 finetuning 相近但略高。这个结果支持冻结通用 motor prior、只训练控制支路的做法。这里的控制是动作类别 embedding，不是自然语言或语音。

### 4. 目标到达与 CBG 消融

目标到达实验把 pelvis 的二维目标缩放后作为 adaptor 输入。补充表 A4 中，PRIMAL adaptor 的目标距离误差为 0.031，优于直接 finetuning 的 0.071 和 OmniControlNet 的 0.106。这个结果衡量的是到达目标的几何误差，不代表 avatar 具备障碍物避让能力。

CBG 的速度和方向控制结果如下。误差是在过渡 1 秒后计算的，值越低越好。

| 方法 | ASR ↓ | ARD × 10⁻³ ↓ | 速度误差 ↓ | 朝向误差 ↓ |
| --- | ---: | ---: | ---: | ---: |
| DART diffusion | 0.118 | 3.622 | 2.532 | 1.022 |
| DiP | 0.223 | 4.235 | 1.341 | 0.596 |
| PRIMAL InContext-8f | 0.139 | 0.773 | 2.519 | 0.262 |
| PRIMAL InContext | **0.109** | **0.252** | **1.040** | **0.140** |

作者还报告了若干结构消融。InContext 比 AdaLN 更稳定。更换 noise 方式、ReLU、512 维 latent、separate tokens 或 8 帧窗口没有带来一致收益。后处理方面，inertialization 主要减少接缝抖动和脚滑，joint reprojection 主要降低关节漂移和姿态流形距离。

### 5. 训练与推理成本

| 环节 | 原文披露 |
| --- | --- |
| 基础模型训练 | 单张 NVIDIA H100，约 3–4 天 |
| 基础训练配置 | batch 512，480K iterations，AdamW，学习率 \(10^{-4}\) |
| 估算 GPU-hours | 约 72–96 H100·h，仅由 3–4 天单卡换算，论文没有直接报告 GPU-hours |
| 单 RTX 6000 推理 | 50 步加 ControlNet、CBG 和后处理约 364.679 ms / 0.5 秒 |
| 10 步推理 | 约 86.329 ms / 0.5 秒，视觉质量仍可接受 |
| 少样本适配数据 | 五类动作，总计约 3 分钟手机视频动捕 |
| 适配训练 | batch 16，19K iterations，论文未给出适配时长和完整 GPU-hours |

GPU-hours 的 72–96 是把论文的单卡 3–4 天直接换算得到的区间，不是作者单独报告的账单或功耗测量。代码 README 中还有其他示例 batch 和序列长度，不能与论文的默认配置混用。官方仓库也要求用户自行准备 SMPL-X 模型、AMASS 和 checkpoints，Unreal demo 采用非商业许可。

<span id="reading-5" class="reading-anchor"></span>

## 亮点与洞察

- **用半秒窗口把交互响应变成局部状态转移问题。** 相比一次性生成很长动作，模型只需保证当前姿态和速度之后的短期连续性，递归续写则把长时输出拆成多个可检查的局部决策。
- **关节速度成为统一控制入口。** 速度既是状态的一部分，也是外部扰动和 CBG 的作用位置。kick、run 等反应不需要额外的动作标签或物理引擎。
- **控制与动作先验解耦。** 基础模型用大量无标签动捕学习“怎样动得像人”，少样本 adaptor 学“这次要做什么”。这比从头训练一个带动作标签的长序列模型更节省适配数据。
- **FKV 让接触表现有了可学习的信号。** 论文没有脚接触标注，却通过关节速度和后处理获得较低足部滑动比例。这个结果说明数据驱动的局部先验可以产生物理外观，但不能推出接触力或支撑力被准确估计。
- **真实系统的速度边界被量化了。** 10 步扩散在 RTX 6000 上约 86 ms 生成半秒，适合流式实验，但加入 ControlNet、CBG 和后处理后 50 步约 365 ms，距离低延迟游戏控制仍有工程压力。

<span id="reading-6" class="reading-anchor"></span>

## 局限与展望

1. **不是物理模拟器。** PRIMAL 没有质量、力、接触约束或碰撞求解器，也没有验证外部力的数值。作者明确指出，起身后 avatar 偶尔会飞起等非物理动作仍会出现。
2. **控制信号有限。** 论文主实验是首帧速度、目标速度、朝向、动作类别和二维 pelvis 目标，未验证自然语言、语音、物体交互或任意关节目标。
3. **缺少场景和障碍物感知。** 目标到达只控制 pelvis 的空间位置，没有路径规划、障碍物避让或与环境接触的显式条件。
4. **长时行为依赖递归状态。** 每段主要只看上一段末帧，没有任务级 memory。长时间动作可能出现意图漂移、循环或累积姿态误差。
5. **身体覆盖不完整。** ICCV 2025 模型聚焦 22 个身体关节，不包含面部和手部细节。用于说话 avatar 时，还需要额外的手势、唇形和视线模型。
6. **算力和授权仍是部署门槛。** 基础模型训练需要单张 H100 3–4 天，实时推理还受采样步数和控制支路影响。官方 Unreal demo 与代码有非商业许可，商业部署需要另行确认授权。

<span id="reading-7" class="reading-anchor"></span>

## 相关工作与启发

- **DiP、DART 和 CLoSD：** 这些方法提供了动作扩散、短历史预测或长时动作生成的比较基线。PRIMAL 的差异在于单帧起始状态、15 帧短窗口和递归续写，并把关节位置和速度直接放入状态与损失。
- **MotionLCM：** 代表实时或少步扩散方向。PRIMAL 不只追求少步采样，还把首帧速度扰动和 CBG 作为交互接口，因此评测包含响应性，而不只是生成速度。
- **ControlNet：** PRIMAL 借用冻结主干加控制支路的思路，但把 adaptor 放到每一个 Transformer block，并允许控制信号是动作类别或目标点。控制 embedding 不是一次性附加到输入，而是逐层参与动作生成。
- **物理仿真和物理角色控制：** 物理角色控制通过模拟器、接触和奖励获得动力学一致性。PRIMAL 选择更便宜的数据驱动路线，换来的边界是无法保证接触、平衡和受力正确。两类模型可以互补，PRIMAL 可作为动作先验，物理控制器再负责可执行性校验。
- **对后续研究的启发：** 如果要接入语音或文本，最自然的路径是把高层语义作为 adaptor 条件，同时保留 PRIMAL 的短时 motor prior。真正上线前需要额外做同一身体部位的控制冲突测试、接触与障碍物测试、长程漂移测试和真实物理可执行性测试。

<span id="reading-8" class="reading-anchor"></span>

## 来源

- [可翻译的 arXiv HTML 正文][html] · [ICCV 2025 PDF][pdf]
- [PRIMAL 官方项目页][project] · [官方代码仓库][code]
- 本站[中文架构图](/paper-notes/iccv2025-primal/architecture.svg)
- 本文表格按原文表 1–3、补充表 A2/A4/A5/A6 整理。结论中区分了论文报告、官方代码配置和由单卡时长换算的 GPU-hours，没有复跑训练。

</div>

[html]: https://arxiv.org/html/2503.17544
[pdf]: https://openaccess.thecvf.com/content/ICCV2025/papers/Zhang_PRIMAL_Physically_Reactive_and_Interactive_Motor_Model_for_Avatar_Learning_ICCV_2025_paper.pdf
[project]: https://yz-cnsdqz.github.io/eigenmotion/PRIMAL/
[code]: https://github.com/yz-cnsdqz/primal-release

