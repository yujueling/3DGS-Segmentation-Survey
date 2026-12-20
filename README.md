# 基于三维高斯溅射的场景分割研究综述

*A survey of scene segmentation based on 3D Gaussian Splatting*

闵海（Min Hai） · 余珏玲（Yu Jueling） · 赵洋（Zhao Yang） · 贾伟（Jia Wei）  
合肥工业大学（Hefei University of Technology）

本仓库汇总综述涉及的代表性方法、数据集、评价指标及实验结果，提供相关论文、项目主页和代码仓库链接。

## 目录 Contents

- [Methods / 算法](#methods)
- [Datasets / 数据集](#datasets)
- [Metrics / 评价指标](#metrics)
- [Results / 实验结果](#results)
- [Citation / 引用](#citation)
- [使用与许可](#使用与许可)

## Methods

下表汇总综述讨论的代表性方法，按照二维线索传递、高斯属性表示和分割结果生成三个维度列出主要技术机制，并纳入分割与重建耦合及动态场景分割相关研究。

| 方法 | 年份 / 出处 | 二维线索传递 / 相关机制 | 高斯属性表示 | 分割结果生成 | 资源 |
| --- | --- | --- | --- | --- | --- |
| Feature 3DGS | 2024 CVPR | 可微渲染优化 | 视觉特征 | 分类/提示解码 | [Paper](https://doi.org/10.1109/CVPR52733.2024.02048) · [Project](https://feature-3dgs.github.io/) · [Code](https://github.com/ShijieZhou-UCLA/feature-3dgs) |
| Gaussian Grouping | 2024 ECCV | 可微渲染优化 | 身份编码 | 身份分类 | [Paper](https://doi.org/10.1007/978-3-031-73397-0_10) · [Project](https://ymq2017.github.io/gaussian-grouping/) · [Code](https://github.com/lkeab/gaussian-grouping) |
| LangSplat | 2024 CVPR | 可微渲染优化 | 压缩语言特征 | 渲染后文本匹配 | [Paper](https://doi.org/10.1109/CVPR52733.2024.01895) · [Project](https://langsplat.github.io/) · [Code](https://github.com/minghanqin/LangSplat) |
| OpenGaussian | 2024 NeurIPS | 可微渲染优化与显式关联 | 实例特征/两级码本 | 分组/文本匹配 | [Paper](https://doi.org/10.52202/079017-0604) · [Project](https://3d-aigc.github.io/OpenGaussian/) · [Code](https://github.com/yanmin-wu/OpenGaussian) |
| SAGA | 2025 AAAI | 可微渲染优化 | 尺度条件亲和特征 | 点提示匹配/聚类 | [Paper](https://doi.org/10.1609/aaai.v39i2.32193) · [Project](https://jumpat.github.io/SAGA/) · [Code](https://github.com/Jumpat/SegAnyGAussians) |
| FlashSplat | 2024 ECCV | 显式贡献统计 | 离散标签 | 闭式标签分配 | [Paper](https://doi.org/10.1007/978-3-031-72670-5_26) · [Code](https://github.com/florinshen/FlashSplat) |
| Dr. Splat | 2025 CVPR | 显式注册 | 量化语言嵌入 | 三维文本匹配 | [Paper](https://doi.org/10.1109/CVPR52734.2025.01319) · [Project](https://drsplat.github.io/) · [Code](https://github.com/kaist-ami/Dr-Splat) |
| LUDVIG | 2025 ICCV | 显式聚合 | 视觉/语言特征 | 特征匹配/图扩散 | [Paper](https://doi.org/10.1109/ICCV51701.2025.00698) · [Project](https://juliettemarrie.github.io/ludvig/) · [Code](https://github.com/naver/ludvig) |
| VoteSplat | 2025 ICCV | 可微渲染优化与显式投影 | 三维投票偏移 | 密度聚类 | [Paper](https://doi.org/10.1109/ICCV51701.2025.00609) · [Project](https://sy-ja.github.io/votesplat/) |
| Semantic Gaussians | 2026 IEEE TCSVT | 显式投影与前馈预测 | 语义特征 | 文本匹配/语义预测 | [Paper](https://doi.org/10.1109/TCSVT.2026.3675320) · [Project](https://semantic-gaussians.github.io/) · [Code](https://github.com/sharinka0715/semantic-gaussians) |
| GSemSplat | 2024 arXiv 预印本 | 前馈预测 | 语义特征 | 语义预测 | [Paper](https://arxiv.org/abs/2412.16932) · [Code](https://github.com/wxrui182/GSemSplat) |
| SemanticSplat | 2025 arXiv 预印本 | 前馈预测 | 语义/语言/分割特征 | 分类/文本/提示 | [Paper](https://arxiv.org/abs/2506.09565) · [Project](https://semanticsplat.github.io/) |
| LEGaussians | 2024 CVPR | 可微渲染优化 | 量化语言/视觉特征 | 渲染后文本匹配 | [Paper](https://doi.org/10.1109/CVPR52733.2024.00510) · [Project](https://buaavrcg.github.io/LEGaussians/) · [Code](https://github.com/buaavrcg/LEGaussians) |
| CCL-LGS | 2025 ICCV | 可微渲染优化 | 对比码本 | 文本匹配 | [Paper](https://doi.org/10.1109/ICCV51701.2025.00919) · [Project](https://epsilontl.github.io/CCL-LGS/) · [Code](https://github.com/epsilontl/CCL-LGS) |
| CLIP-GS | 2025 ACM TOMM | 可微渲染优化 | 紧凑语义特征 | 语义预测 | [Paper](https://doi.org/10.1145/3746284) · [Repository](https://github.com/gbliao/CLIP-GS) |
| DF-3DGS | 2025 CVPR | 可微渲染优化 | 解耦语义场/层级压缩 | 语义解码 | [Paper](https://doi.org/10.1109/CVPR52734.2025.01042) · [Code](https://github.com/dai647/DF_3DGS) |
| FastLGS | 2025 AAAI | 可微渲染优化 | 特征网格映射 | 语言查询 | [Paper](https://doi.org/10.1609/aaai.v39i4.32410) · [Project](https://george-attano.github.io/FastLGS/) · [Extension](https://github.com/George-Attano/FastLGS-Ex) |
| FMGS | 2025 IJCV | 可微渲染优化 | CLIP 与 DINO 特征、哈希编码 | 文本匹配 | [Paper](https://doi.org/10.1007/s11263-024-02183-8) · [Project](https://xingxingzuo.github.io/fmgs/) · [Code](https://github.com/google-research/foundation-model-embedded-3dgs) |
| InstanceGaussian | 2025 CVPR | 可微渲染优化 | 锚点实例特征 | 过分割/连通分量聚合 | [Paper](https://doi.org/10.1109/CVPR52734.2025.01314) · [Project](https://lhj-git.github.io/InstanceGaussian/) · [Code](https://github.com/lhj-git/InstanceGasuusian_code) |
| GOI | 2024 ACM MM | 可微渲染优化 | 压缩语义特征 | 查询超平面优化 | [Paper](https://doi.org/10.1145/3664647.3680852) · [Project](https://quyans.github.io/GOI-Hyperplane/) · [Code](https://github.com/Quyans/GOI-Hyperplane) |
| GaussianCut | 2024 NeurIPS | 显式掩码关联 | 前景概率/图关系 | 图割 | [Paper](https://doi.org/10.52202/079017-2830) · [Project](https://umangi-jain.github.io/gaussiancut/) · [Code](https://github.com/umangi-jain/gaussiancut) |
| COB-GS | 2025 CVPR | 联合优化/局部分裂 | 掩码标签/几何 | 边界细化 | [Paper](https://doi.org/10.1109/CVPR52734.2025.01801) · [Project](https://cob-gs.github.io/) · [Code](https://github.com/ZestfulJX/COB-GS) |
| SeG-Gaussian | 2025 IEEE TVCG | 分割引导优化 | 几何/外观 | 局部增密与新视角合成（重建相关方法） | [Paper](https://doi.org/10.1109/TVCG.2025.3615421) |
| Segment then Splat | 2025 NeurIPS | 分割驱动重建 | 对象专属高斯/CLIP | 对象集合/查询 | [Paper](https://doi.org/10.52202/085713-5531) · [Project](https://vulab-ai.github.io/Segment-then-Splat/) · [Code](https://github.com/luyr/Segment-then-Splat) |
| Split&Splat | 2026 arXiv 预印本 | 分割驱动重建 | 对象专属高斯/语义描述 | 对象集合/查询 | [Paper](https://arxiv.org/abs/2602.03809) · [Code](https://github.com/LTTM/Split_and_Splat) |
| SA4D | 2024 arXiv 预印本 | 时序优化 | 时变身份特征 | 时序身份分类/细化 | [Paper](https://arxiv.org/abs/2407.04504) · [Project](https://jsxzs.github.io/sa4d/) · [Repository](https://github.com/jsxzs/SA4D) |
| 4D LangSplat | 2025 CVPR | 时序优化 | 时间不变与时变语言特征 | 时空查询 | [Paper](https://doi.org/10.1109/CVPR52734.2025.02049) · [Project](https://4d-langsplat.github.io/) · [Code](https://github.com/zrporz/4DLangSplat) |
| SceneSplat | 2025 ICCV | 前馈预测（已有高斯） | 语言特征 | 开放词汇匹配 | [Paper](https://doi.org/10.1109/ICCV51701.2025.00472) · [Code](https://github.com/unique1i/scenesplat) |
| THGS | 2025 ACM MM | 显式注册 | 超点图/多层语义特征 | 层次查询/分组 | [Paper](https://doi.org/10.1145/3746027.3755146) · [Code](https://github.com/Atrovast/THGS) |
| SGG | 2026 EURASIP JIVP | 时空联合优化 | 时间不变身份编码 | 动态实例分组 | [Paper](https://doi.org/10.1186/s13640-025-00684-1) |
| ST4R-Splat | 2026 CVPR | 时序优化 | 实例指代/时序状态特征 | 时空指代分割 | [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Meng_ST4R-Splat_Spatio-Temporal_Referring_Segmentation_in_4D_Gaussian_Splatting_CVPR_2026_paper.html) |

链接说明：Paper 为论文链接，Project 为项目主页，Code 为公开代码仓库，Repository 为项目仓库，Extension 为扩展实现。FastLGS-Ex 是基于 SAM 2 的扩展实现，不等同于 FastLGS 原论文的实现。代码的发布状态及运行条件以相应仓库说明为准。

常用基础模型：[SAM](https://github.com/facebookresearch/segment-anything) · [SAM 2](https://github.com/facebookresearch/sam2) · [CLIP](https://github.com/openai/CLIP) · [DINO](https://github.com/facebookresearch/dino) · [DINOv2](https://github.com/facebookresearch/dinov2) · [LSeg](https://github.com/isl-org/lang-seg)

下载：[方法汇总（CSV）](data/methods.csv) · [方法文献 BibTeX](references.bib)

## Datasets

| 数据集 / 基准 | 类型 | 主要标注 / 数据 | 常用任务 | 资源 |
| --- | --- | --- | --- | --- |
| ScanNet / ScanNetv2 | 原始数据 | 三维语义/实例、网格、相机 | 三维语义/实例分割 | [Access](https://github.com/ScanNet/ScanNet) · [Paper](https://doi.org/10.1109/CVPR.2017.261) |
| ScanNet++ | 原始数据 | 几何与语义/实例相关标注 | 高保真三维理解 | [Access](https://github.com/scannetpp/scannetpp) · [Paper](https://doi.org/10.1109/ICCV51070.2023.00008) |
| Replica | 原始数据 | 几何、语义、实例 | 语义与实例分割 | [Access](https://github.com/facebookresearch/Replica-Dataset) · [Paper](https://arxiv.org/abs/1906.05797) |
| LERF | 原始数据 | 多视图图像、相机参数、语言定位标注 | 开放词汇定位 | [Access](https://github.com/kerrj/lerf) · [Paper](https://doi.org/10.1109/ICCV51070.2023.01807) |
| LERF 衍生分割（LangSplat） | 衍生评估 | 测试视图二维查询掩码 | 开放词汇二维查询 | [Access](https://github.com/minghanqin/LangSplat) · [Paper](https://doi.org/10.1109/CVPR52733.2024.01895) |
| LERF-Mask（Gaussian Grouping） | 衍生评估 | 测试视图文本对应掩码 | 目标提取/分割 | [Access](https://github.com/lkeab/gaussian-grouping/blob/main/docs/dataset.md) · [Paper](https://doi.org/10.1007/978-3-031-73397-0_10) |
| 3D-OVS | 原始基准 | 测试视图二维语义标注、类别词表 | 开放词汇分割 | [Access](https://github.com/Kunhao-Liu/3D-OVS) · [Paper](https://doi.org/10.52202/075280-2325) |
| NVOS | 原始基准 | 前景与背景涂鸦、目标掩码 | 交互/提示式分割 | [Access](https://jason718.github.io/nvos/) · [Paper](https://arxiv.org/abs/2205.14929) |
| SPIn-NeRF | 原始基准 | 目标掩码及相关交互线索 | 目标提取/分割 | [Access](https://github.com/spinnerf3d/SPIn-NeRF) · [Paper](https://arxiv.org/abs/2211.12254) |
| NeRF Synthetic | 重建资源 | 图像、相机；无系统分割真值 | 渲染/定性展示 | [Access](https://github.com/bmild/nerf) · [Paper](https://doi.org/10.1007/978-3-030-58452-8_24) |
| Mip-NeRF 360 | 重建资源 | 图像、相机；原始数据非分割基准 | 渲染/定性展示 | [Access](https://jonbarron.info/mipnerf360/) · [Paper](https://doi.org/10.1109/CVPR52688.2022.00539) |
| D-NeRF | 重建资源 | 图像、相机、时间 | 动态重建/定性展示 | [Access](https://github.com/albertpumarola/D-NeRF) · [Paper](https://arxiv.org/abs/2011.13961) |
| HyperNeRF | 重建资源 | 图像、相机、时间 | 动态重建/定性展示 | [Access](https://github.com/google/hypernerf) · [Paper](https://doi.org/10.1145/3478513.3480487) |
| N3DV / Plenoptic Video | 重建资源 | 视频、相机参数 | 动态重建/时变查询 | [Access](https://github.com/facebookresearch/Neural_3D_Video) · [Paper](https://arxiv.org/abs/2103.02597) |

LERF 原始数据主要用于语言定位；LangSplat 和 Gaussian Grouping 提供的衍生标注设置并不相同，不应混用。动态重建数据通常不包含完整的逐帧语义与实例标注；开展动态分割评价时，应说明补充标注的来源、帧采样方式及时间覆盖范围。数据获取方式和使用条件以各数据集或项目主页公布的信息为准。

N3DV 原始数据采用 CC BY-NC 4.0 许可。

下载：[数据集汇总（CSV）](data/datasets.csv)

## Metrics

TP、FP 和 FN 分别表示真阳性、假阳性和假阴性的数量。以下列出常用指标及其基本定义。对于加权 IoU 或其他基准特定的指标，应按相应评价协议确定评价元素、权重及统计方式。

| 指标 | 定义 / 计算方式 | 适用范围与注意事项 |
| --- | --- | --- |
| IoU | 交集大小 / 并集大小，即 TP / (TP + FP + FN) | 像素、三维点或其他共同评价元素；说明空并集处理 |
| mIoU | 先计算各类别、实例或查询的 IoU，再按相应评估协议取算术平均 | 区分类别、实例、查询或场景平均 |
| mAcc（语义） | 各类别召回率 TP / (TP + FN) 的算术平均 | 注明类别缺失处理和忽略标签 |
| OA | 正确分类元素数 / 有效元素数 | 总体准确率，与类别平均准确率不同 |
| AP | 按置信度排序并一对一匹配实例，由精确率–召回率曲线计算 | IoU 阈值、匹配及插值规则依基准而定 |
| mAcc@0.25 | 按 IoU 大于 0.25 的条件判定查询是否成功，并按评价协议汇总成功比例 | 开放词汇查询；与语义分割中的类别平均准确率不同 |
| Acc（帧级） | 正确判断是否属于目标时间范围的帧数 / 有效帧数 | 时变查询，需固定帧采样和标注 |
| vIoU | 以预测与真值时间范围的交集帧上的逐帧掩码 IoU 之和，除以时间范围的并集帧数 | 时空查询；参见 [4D LangSplat](https://arxiv.org/html/2503.10437v1) 第 4.1 节，其他定义以相应基准为准 |

**相关评估资源：** [OpenGaussian](https://github.com/yanmin-wu/OpenGaussian)、[Dr. Splat](https://github.com/kaist-ami/Dr-Splat)、[3D-OVS](https://github.com/Kunhao-Liu/3D-OVS)、[LangSplat](https://github.com/minghanqin/LangSplat)、[InstanceGaussian](https://github.com/lhj-git/InstanceGasuusian_code)、[SAGA](https://github.com/Jumpat/SegAnyGAussians)、[THGS](https://github.com/Atrovast/THGS) 和 [4D LangSplat](https://github.com/zrporz/4DLangSplat)。各方法的输入、映射规则和指标定义可能不同，具体计算及运行方式以原论文和作者仓库说明为准。

## Results

下表汇总综述论文表2及相关分析中引用的结果。数值取自相应论文或论文中的对照实验，并注明评价对象、评价层级和实验设置。本资源库未进行独立复现实验。不同数据划分、输出层级和评价协议下的结果不宜直接比较。

### ScanNet（19 类）

| 方法 | 评价设置 | mIoU | mAcc | 来源 |
| --- | --- | --- | --- | --- |
| OpenGaussian（原报告） | 公共点集，10 场景 | 24.73% | 41.54% | [Paper](https://doi.org/10.52202/079017-0604) |
| OpenGaussian（Dr. Splat 论文对照） | 高斯级，8 场景 | 30.1% | 46.5% | [Paper](https://doi.org/10.1109/CVPR52734.2025.01319) |
| Dr. Splat (Top-20) | 高斯级，8 场景 | 28.0% | 44.6% | [Paper](https://doi.org/10.1109/CVPR52734.2025.01319) |

OpenGaussian 原报告使用 10 个场景，并在固定三维点集上逐点评价。Dr. Splat 论文使用 8 个场景，对 OpenGaussian 与 Dr. Splat 采用相同的初始 RGB 高斯场，以伪真值高斯标签为参照进行高斯级评价，并按高斯尺度乘积与不透明度加权计算 IoU。两组结果的场景数量和评价层级不同，不宜直接比较。

### LERF 及衍生设置

| 方法 | 评价设置 | 平均 IoU / mIoU | mAcc@0.25 | 来源 |
| --- | --- | --- | --- | --- |
| LangSplat（原报告） | 三维语言场渲染的二维掩码 | 51.4% | — | [Paper](https://doi.org/10.1109/CVPR52733.2024.01895) |
| OpenGaussian（原报告） | 三维选择后渲染 | 38.36% | 51.43% | [Paper](https://doi.org/10.52202/079017-0604) |
| OpenGaussian（Dr. Splat 论文对照） | 三维选择后渲染（统一设置） | 43.06% | 59.61% | [Paper](https://doi.org/10.1109/CVPR52734.2025.01319) |
| Dr. Splat (Top-20) | 三维选择后渲染（统一设置） | 43.26% | 64.32% | [Paper](https://doi.org/10.1109/CVPR52734.2025.01319) |

LangSplat 原报告在渲染视图上评价查询掩码；OpenGaussian 和 Dr. Splat 根据文本查询选择三维高斯，再渲染所选高斯并与二维标注比较。由于输出生成方式和评价协议不同，相关数值不宜视为完全同协议结果。

### 3D-OVS

| 方法 | mIoU（二维测试视图） | 来源 |
| --- | --- | --- |
| LangSplat（原报告） | 93.4% | [Paper](https://doi.org/10.1109/CVPR52733.2024.01895) |
| LangSplat（FastLGS 论文报告的对照结果） | 92.7% | [Paper](https://doi.org/10.1609/aaai.v39i4.32410) |
| FastLGS（原报告） | 94.4% | [Paper](https://doi.org/10.1609/aaai.v39i4.32410) |

LangSplat 原论文报告的 mIoU 为 93.4%。[FastLGS 论文表3](https://arxiv.org/html/2406.01916v4)列出的 LangSplat 和 FastLGS 结果分别为 92.7% 和 94.4%。

### 计算与存储开销

| 方法 | 原论文报告的开销 | 条件 / 范围 |
| --- | --- | --- |
| LangSplat | 训练约 25 min/场景；内存占用约 4 GB | RTX 3090；1440×1080 |
| OpenGaussian | 训练约 50 min/场景（LERF）、15 min/场景（ScanNet）；二维—三维特征关联约 1 min；GPU 显存占用约 16–20 GB | V100 32 GB |
| Dr. Splat (Top-20) | 语言编码索引 128 B/高斯 | 128 个 8 位索引；不含共享码本及几何、外观参数 |
| FastLGS | 平均查询耗时 0.52 s/次；模型大小 200 MB | `sofa` 场景；TITAN RTX；1440×1080 |

注：LangSplat 原论文将 4 GB 指标记为 memory，未明确区分主机内存与 GPU 显存。OpenGaussian 的显存占用来自原论文在 V100 GPU 上的报告。FastLGS 的查询时间包含完整查询过程。

表中训练时间沿用各论文的计时范围，不代表新场景的端到端处理时间。

下载：[精度结果与来源（CSV）](data/benchmark_results.csv) · [计算与存储开销及来源（CSV）](data/efficiency.csv)

## Citation

本资源库的引用元数据见 [CITATION.cff](CITATION.cff)。引用综述论文时，请以《中国图象图形学报》正式出版页面所列书目信息为准。所收录论文的 BibTeX 条目见 [references.bib](references.bib)。

## 使用与许可

本仓库整理了综述涉及的方法、数据集和评价指标，并收录原论文报告的代表性实验结果。论文全文、代码、模型权重和原始数据请通过相应的原始发布渠道获取，使用时遵循相应许可条款。
