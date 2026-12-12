# EEG Papers · 脑电文献库

以实际讨论过的公开论文为起点，兼收少量具有启发性的跨领域研究。以问题组织证据，而不是以论文数量衡量进展。保留事实、原文与证据边界，帮助读者独立判断；不预设研究路线或结论。

**更新：2026-12-12。** 初始索引收录于 2026-11-30。 历史对话仍在分批回溯，未完成全量覆盖；条目按原始论文或正式发表入口去重。年份带 `/` 表示预印本与发表时间可能不同，未确认发表状态的以链接版本为准。

- [给研究 Agent 的入口与阅读规则](AGENTS.md)
- [主题研究笔记](notes/research-questions.md)
- [核心问题：EEG 专用预训练的独特价值](notes/domain-pretraining.md)
- [维护规范与回溯队列](MAINTENANCE.md)

## 从研究问题出发

先定位问题，再读主题综合，最后按需打开原文或逐篇档案；不必一次读完全部索引。

| 想回答的问题 | 主题入口 | 优先论文 |
|---|---|---|
| EEG 专用预训练是否真的有价值？ | [证据地图](notes/domain-pretraining.md) | Promises & Perils、NeuroAtlas、EEG-Arena |
| 怎样改进目标函数与信息组织？ | [表征目标](notes/research-questions.md#4-表征目标与动态建模) | LaBraM、SpecBraM、预训练目标实证比较、EEG-JEPA、EEG-World、Promises & Perils |
| 怎样处理各异的电极、数据和布局？ | [空间与读出](notes/research-questions.md#2-eeg-的空间频率和读出)、[数据准入](notes/research-questions.md#8-数据准入通道和预处理) | REVE、HEAR、ZUNA、LUNA、CSBrain、EEGDash |
| 更大数据是否真的带来收益？ | [缩放与效率](notes/research-questions.md#3-数据规模数据效率与模型规模) | LaBraM at Scale、EEG-DLite |
| 通用视觉或时序模型能否替代 EEG 专用模型？ | [证据地图](notes/domain-pretraining.md) | SeeEEG、Temporal folding、Mantis、NeuroAtlas |
| 怎样把 EEG 与语义或其他传感器连接？ | [EEG 与语言](notes/research-questions.md#5-eeg-与语言)、[异构传感器](notes/research-questions.md#7-异构传感器之间能否共享表征) | NeuroLM、EEG-Video-R1、EEG-CLIP、UBM、BrainOmni、FoME、M2S、CMCRD、GRACD |

**档案覆盖：80 篇索引，1 篇深读档案、35 篇简档。** 下方有“深读笔记”链接的条目已核对主要论证，尚无档案链接的条目为索引（非全文审查）。“简档”已核对关键正文及数值或官方技术说明，尚未完整核查附录和复现细节；具体核查范围见各档案。

## 基础模型：如何处理异构信号？

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [BENDR](https://arxiv.org/abs/2101.12037) | 2021 | 对比式自监督与 Transformer；观察跨数据集迁移。 |
| [BIOT](https://proceedings.neurips.cc/paper_files/paper/2023/hash/f6b30f3e2dd9cb53bbf2024402d02295-Abstract.html) | 2023 | 异构生理信号统一建模；跨数据集训练。 |
| [LaBraM](https://arxiv.org/abs/2405.18765) | 2024 | 离散神经频谱 tokenizer 提供掩码预测目标；下游直接接收波形片段。 [简档](papers/2405.18765-labram.md) |
| [NeuroRVQ](https://arxiv.org/abs/2510.13068) | 2025/26 | 多尺度 RVQ、相位损失及同数据重训对照；独立模态模型。[简档](papers/2510.13068-neurorvq.md) |
| [CodeBrain](https://arxiv.org/abs/2506.09110) | 2025/26 | 时频双词表与多尺度状态空间骨干；Tokenizer 20 epoch，不是同条件短训对照。[简档](papers/2506.09110-codebrain.md) |
| [EEGPT](https://proceedings.neurips.cc/paper_files/paper/2024/hash/4540d267eeec4e5dbd9dae9448f0b739-Abstract-Conference.html) | 2024 | 掩码潜表征对齐与波形重建；冻结读出含任务适配。[简档](papers/10.52202-079017-1239-eegpt.md) |
| [BrainGPT（旧名 EEGPT）](https://arxiv.org/abs/2410.19779) | 2024/25 | 单电极自回归、监督共享图；与 NeurIPS EEGPT 不同，重叠预测窗。[简档](papers/2410.19779-braingpt.md) |
| [EEG2Rep](https://arxiv.org/abs/2402.17772) | 2024 | 信息性掩码与潜空间预测；不只是波形重建。 |
| [CBraMod](https://arxiv.org/abs/2412.07236) | 2025 | 交叉时空注意力；清洗、从头、冻结和全量微调对照。[简档](papers/2412.07236-cbramod.md) |
| [DIVER-0](https://arxiv.org/abs/2507.14141) | 2025 | 通道置换等变编码器；全时空注意力并非所有任务领先。[简档](papers/2507.14141-diver-0.md) |
| [REVE](https://arxiv.org/abs/2510.21585) | 2025 | 连续空间和时间位置编码，异构布局。 [简档](papers/2510.21585-reve.md) |
| [HEAR](https://arxiv.org/html/2510.12515v1) | 2025 | 电极字典与坐标引导注意力；跨布局零样本（任务微调后）。[简档](papers/2510.12515-hear.md) |
| [ZUNA](https://arxiv.org/abs/2602.18478) | 2026 | 坐标条件扩散自编码器；跨布局通道插补不是实测信号。[简档](papers/2602.18478-zuna.md) |
| [LUNA](https://arxiv.org/abs/2510.22257) | 2025 | 拓扑无关的高效模型；可变通道。 |
| [DeeperBrain](https://arxiv.org/abs/2601.06134) | 2026 | 神经生理先验与通用解码。 |
| [EEG-X](https://arxiv.org/abs/2511.08861) | 2025/26 | 设备无关及噪声鲁棒性；区分真实扰动与模拟扰动。 |
| [CSBrain](https://arxiv.org/abs/2506.23075) | 2025 | 跨尺度时空 token 化和稀疏注意力。 |
| [FoME](https://arxiv.org/abs/2409.12454) | 2024/26 | 混合头皮与颅内信号预训练，验证跨模态迁移。 |
| [BrainWave](https://arxiv.org/abs/2402.10251) | 2024 | 联合侵入与非侵入电信号；总时长不等于头皮 EEG 时长。 |
| [Universal Brain Model (UBM)](https://github.com/facebookresearch/universal-brain/blob/main/paper/universal_brain_model.pdf) | 2026 | 五种神经信号共享骨干、直接 RVQ 目标；MEG/iEEG 联合增益显著，EEG 不显著。[简档](papers/2026-universal-brain-model.md) |
| [BrainOmni](https://proceedings.neurips.cc/paper_files/paper/2025/hash/3aef4a18c2646b9d11d9ab4d9bec72c8-Abstract-Conference.html) | 2025 | EEG/MEG 传感器感知的统一 token 化。 |

## 潜在预测

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [EEG-JEPA](https://arxiv.org/abs/2608.00114) | 2026 | 结构化潜目标、掩码与监督深度；同骨干同训练时长消融。[简档](papers/2608.00114-eeg-jepa.md) |
| [Laya](https://arxiv.org/abs/2603.16281) | 2026 | LeJEPA 风格潜变量预测。 |
| [PATCHCODE](https://proceedings.mlr.press/v306/yu26aa.html) | 2026 | 离散潜变量预测。 |
| [SPERA](https://arxiv.org/abs/2610.10571) | 2026 | 球面几何及频谱感知潜变量预测。 |
| [INCEPT](https://arxiv.org/abs/2608.24597) | 2026 | 新研究候选：同一记录跨视图对齐与掩码目标的联合消融；全量微调。[简档](papers/2608.24597-incept.md) |
| [EEG-World](https://arxiv.org/html/2611.32825v1) | 2026 | 新研究候选：历史条件的频带动力学预测与个体校准，强历史线性对照。[简档](papers/2611.32825-eeg-world.md) |
| [ODEBrain](https://proceedings.iclr.cc/paper_files/paper/2026/hash/aebec8058f23a445353c83ede0e1ec48-Abstract-Conference.html) | 2026 | 连续时间动态 EEG 图；从状态表示到状态演化。 |

## 多模态与语义

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [NeuroLM](https://arxiv.org/abs/2409.00101) | 2025 | EEG 量化与语言/多任务训练；区分编码器与语言解码器价值。[简档](papers/2409.00101-neurolm.md) |
| [EEG-Video-R1](https://arxiv.org/html/2611.38342v1) | 2026 | 新研究候选：多帧脑电可视化、视频语言模型任务监督与整记录定位。[简档](papers/2611.38342-eeg-video-r1.md) |
| [CerebraGloss](https://openreview.net/pdf?id=Xi1jkajWi9) | 2026 | 临床 EEG 波形图进入 VLM；复用视觉先验，不等同于原始信号基模。 |
| [EEG-CLIP](https://pmc.ncbi.nlm.nih.gov/articles/PMC12417489/) | 2025 | EEG 与临床文本对比学习；零样本语义对齐。 |
| [USEA](https://pubmed.ncbi.nlm.nih.gov/42673935/) | 2026 | 异构 EEG 的半监督语言对齐。 |
| [LEGEND](https://papers.miccai.org/miccai-2026/0579-Paper3568.html) | 2026 | 语言指令对齐及潜变量流匹配去噪。 |
| [CLEF](https://arxiv.org/abs/2605.10817) | 2026 | 全程 EEG 频谱与临床报告/电子病历对齐。 |
| [M2S](https://doi.org/10.1609/AAAI.V39I2.32134) | 2025 | 配对无标签预训练与跨模态分类器迁移；被试内影片情绪实验。[简档](papers/10.1609-aaai.v39i2.32134-m2s.md) |
| [CMCRD](https://arxiv.org/abs/2504.09221) | 2025/26 | 补充研究：有标签跨模态蒸馏、单模态推理与决策融合对照。[简档](papers/2504.09221-cmcrd.md) |
| [GRACD](https://doi.org/10.1007/s44443-026-01477-w) | 2026 | EEG 教师蒸馏、分组眼动单独推理；消融拆分分组、蒸馏和门控。[简档](papers/10.1007-s44443-026-01477-w-gracd.md) |
| [MORGOTH](https://doi.org/10.1016/j.landig.2026.101039) | 2026 | 多中心临床 EEG 解读，不能外推为消费场景性能。 |

## 基准评测与规模扩展

回答模型在怎样的协议下有效，以及扩大模型和数据能带来多少收益。

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [EEG-Arena](https://arxiv.org/abs/2609.32743) | 2026 | 广泛评测；同架构预训练/随机初始化与标注预算对照。 [简档](papers/2609.32743-eeg-arena.md) |
| [OmniEEG-Bench](https://arxiv.org/abs/2606.00815) | 2026 | 54 数据集、六任务族、10 个基模；模型规模和语料多样性与排名相关，非受控因果实验。 |
| [EEG-FM-Compass](https://doi.org/10.1093/nsr/nwag466) | 2026 | 综述、LOSO、少样本适配、计算开销及专用模型比较。 |
| [EEG-FM-Bench](https://proceedings.mlr.press/v306/xiong26f.html) | 2026 | 系统评测与诊断；读出与训练协议。 |
| [NeuralBench](https://arxiv.org/abs/2605.08495) | 2026 | 跨神经数据任务统一评测；模型比较依赖协议。 |
| [LaBraM at Scale](https://arxiv.org/abs/2611.03165) | 2026 | 扩展模型和数据；数据组成、下游收益饱和及冻结/微调差异。 [简档](papers/2611.03165-labram-at-scale.md) |
| [EEG foundation models: a critical review of current progress and future directions](https://arxiv.org/abs/2507.11783) | 2025/26 | 评测异质性与通用性证据边界。 |
| [NeuroAtlas](https://arxiv.org/html/2605.14698) | 2026 | 冻结 EEG、通用时序编码器与专用模型的临床/BCI 比较及混杂控制。[简档](papers/2605.14698-neuroatlas.md) |

## 机制诊断：预训练究竟学到了什么？

这里收录能够改变研究判断的工作，而不只看模型分数。重点区分预训练增益、可读性、信号结构、身份捷径和目标错配。相互关联的结论见[专用预训练的证据地图](notes/domain-pretraining.md)及[表征目标与动态建模](notes/research-questions.md#4-表征目标与动态建模)。

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [Promises & Perils of EEG Foundation Models: On the Role of Pretraining](https://arxiv.org/html/2611.37346v1) | 2026 | 对照随机权重、经典特征、频谱替代信号及监督目标；诊断预训练目标与下游任务错配。[深读笔记](papers/2611.37346-promises-perils.md) |
| [An Empirical Comparison of Pretraining Objectives](https://arxiv.org/html/2612.04233v1) | 2026 | 新研究候选：共享 VQ 与骨干的目标比较、等算力与中间层证据。[简档](papers/2612.04233-pretraining-objectives.md) |
| [SpecBraM](https://arxiv.org/html/2610.07484v1) | 2026 | 固定窄带功率 vs 同架构波形重建；睡眠少标签收益和警觉回归反例。[简档](papers/2610.07484-specbram.md) |
| [Controlled Evaluation of EEG Foundation Models](https://arxiv.org/abs/2610.32067) | 2026 | 随机初始化、频带功率及验证集选择的 probe。 |
| [What Do EEG Foundation Models Capture from Human Brain Signals?](https://arxiv.org/abs/2605.11410) | 2026 | 表征实际包含的信息及潜在混杂。 |
| [Probing Spatial and Spectral Grounding in EEG Foundation Models](https://arxiv.org/abs/2610.29367) | 2026 | 空间与频谱干预；分类实验的线性读出限制。[简档](papers/2610.29367-spatial-spectral-grounding.md) |
| [The Identity Trap](https://arxiv.org/abs/2606.06647) | 2026 | 被试身份捷径及 1/f 成分诊断。 |
| [Negative-Control Protocol](https://arxiv.org/abs/2607.24519) | 2026 | 数据集身份、随机初始化与外部队列压力测试。 |
| [NERVE-ML](https://doi.org/10.1088/1741-2552/adbfbd) | 2025 | 验证方法候选：SEED-V 被试/session/trial 分组与随机标签负对照；非基模性能排名。[简档](papers/10.1088-1741-2552-adbfbd-nerve-ml.md) |
| [EEG-FM-Audit](https://arxiv.org/abs/2605.26910) | 2026 | 公平调参、范式消融及生理探针。 |

## 适配与实际任务验证

关注基础模型在实际任务中的价值、适配代价，以及不能从单一任务外推的结论。

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [EEG Decoding in Context](https://arxiv.org/html/2611.31171v1) | 2026 | 冻结通用表格预测器、支持集路由；平均 BA 与排名、标签预算须分开。[简档](papers/2611.31171-eeg-decoding-in-context.md) |
| [From four electrodes to minutes-ahead forecasts](https://arxiv.org/html/2612.09130v1) | 2026 | 新研究候选：特定入睡预测竞赛、返回者个体适配和外部数据准入；非通用基模。[简档](papers/2612.09130-sleep-onset.md) |
| [LEAD](https://arxiv.org/html/2502.01678v5) | 2025/26 | AD 专用预训练；同架构从头、冻结与微调，被试级评测。[简档](papers/2502.01678-lead.md) |
| [Visual-evoked BCI / Zhou et al.](https://doi.org/10.34133/cbsystems.0746) | 2026 | 刺激依赖 BCI 的背景阅读；不等同于自发运动意图解码。[简档](papers/10.34133-cbsystems.0746-visual-evoked-bci.md) |
| [ICU burst-suppression detection](https://arxiv.org/abs/2606.20074) | 2026 | 临床事件检测中的预训练模型正向例证；全量微调与冻结差异。 |

## 数据与基线

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [EEG-DLite](https://arxiv.org/abs/2512.12210) | 2025/26 | 筛选异常及冗余样本，数据蒸馏。 |
| [EEGDash](https://arxiv.org/abs/2606.16041) | 2026 | 公开神经生理数据平台；数据来源、标准化与可追溯性。 |
| [Evaluating portable EEG](https://doi.org/10.7717/peerj.20416) | 2026 | 数据候选：同19人三设备分次采集，NEMAR nm001302；真实跨设备比较，非模型泛化验证。[简档](papers/10.7717-peerj.20416-portable-eeg.md) |
| [HumanCOIN](https://arxiv.org/abs/2611.26434) | 2026 | 第一视角操作多模态数据；总时长不能直接视为 EEG 时长。 |
| [EEGNet](https://pubmed.ncbi.nlm.nih.gov/29932424/) | 2018 | 轻量专用监督基线。 |
| [Euclidean Alignment](https://arxiv.org/abs/1808.05464) | 2019/20 | 协方差对齐，跨被试迁移；注意测试域统计的使用边界。 |
| [EEG Conformer](https://doi.org/10.1109/TNSRE.2022.3230250) | 2023 | 卷积与注意力监督基线。 |
| [Unified EEG data registry](https://onlinelibrary.wiley.com/doi/10.1002/brx2.70046) | 2026 | 数据发现与元数据审核，不等于已取得数据。 |
| [The More, the Better?](https://doi.org/10.1109/TNSRE.2025.3547616) | 2025 | 系统比较下游 EEG 预处理；不能直接归因于预训练。 |

## 跨领域方法

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [Qwen-SVG](https://arxiv.org/html/2612.15631v1) | 2026 | 跨领域技术报告：CodeAudio 基于 MDCT 的显式量化表达；不是 EEG 证据，已核对技术报告 §3.3。[简档](papers/2026-qwen-svg.md) |
| [H-Net / Dynamic Chunking](https://arxiv.org/abs/2507.07955) | 2025/26 | 端到端学习动态分块；不直接证明 EEG 动态聚合收益。 |
| [SplitJEPA](https://arxiv.org/abs/2610.12349) | 2026 | 分解不变与变化因素；跨领域启发，非 EEG 证据。 |
| [LLaVA / Visual Instruction Tuning](https://arxiv.org/abs/2304.08485) | 2023 | 多模态投影和语言指令对齐；EEG-LLM 接口的类比。 |
| [I-JEPA](https://openaccess.thecvf.com/content/CVPR2023/html/Assran_Self-Supervised_Learning_From_Images_With_a_Joint-Embedding_Predictive_Architecture_CVPR_2023_paper.html) | 2023 | 图像潜变量目标预测；目标与上下文采样。 |
| [data2vec](https://proceedings.mlr.press/v162/baevski22a.html) | 2022 | 跨视觉、语音与文本的潜在目标自蒸馏，不是统一多模态联合模型。 |

## 探索性路线：通用模型能否替代 EEG 专用预训练？

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [SeeEEG](https://arxiv.org/abs/2611.17031) | 2026 | 冻结 DINOv3 + 可训练显示前端和分类头；检验视觉特征竞争力。[简档](papers/2611.17031-seeeeg.md) |
| [Strong EEG Decoding without EEG-Specific Pretraining (Temporal folding)](https://arxiv.org/html/2612.03068v1) | 2026 | 近期讨论：可逆重排、全量视觉模型微调及布局/随机权重对照。[简档](papers/2612.03068-vision-temporal-folding.md) |
| [Leveraging Generic Time Series Foundation Models for EEG Classification (Mantis)](https://arxiv.org/html/2510.27522) | 2025 | 新增探索性阅读候选：比较通用/合成预训练与 EEG 专用模型；采用全量适配，不是冻结迁移证据。[简档](papers/2510.27522-mantis-eeg.md) |

这些工作并非因结果领先而入选，而是它们改变问题的问法：真正需要 EEG 特定的时空归纳偏置、数据和目标函数的环节在哪里？参见 [专用预训练证据地图](notes/domain-pretraining.md)。

## 阅读路径

- **核心路线**：EEGNet / Conformer → LaBraM → EEGPT → REVE → EEG-Arena → LaBraM at Scale → Compass。掌握模型、数据和评价三条主线。
- **理解基模为什么有效或失效**：Promises & Perils → Controlled Evaluation → Probing Spatial and Spectral Grounding → Identity Trap / Negative-Control Protocol → NERVE-ML。围绕预训练目标、表征、读出和混杂组织证据。
- **判断实际收益**：NeuroAtlas → EEG Decoding in Context → ICU burst-suppression detection。对比适配预算、强基线及真实任务的正反证据。
- **构建异构输入**：REVE → HEAR → LUNA → CSBrain → BrainOmni → FoME / BrainWave；真实设备数据可参阅 Evaluating portable EEG。区分空间拓扑、传感器与信号模态。
- **探索性路线**：SeeEEG → Temporal folding → NeuroAtlas → Mantis；再参考 H-Net、I-JEPA、data2vec、SplitJEPA。比较问题和证据，不把跨领域类比当成结论。
