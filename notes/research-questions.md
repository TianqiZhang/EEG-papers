# 研究问题与证据边界

这些主题是从公开论文之间的关系提炼的阅读笔记。论文结果、解释和待验证问题明确区分；不记录未发表内部实验、私人对话原文或未公开知识产权。

## 1. 预训练是否真的降低适配成本？
- 更完整的正反证据、通用模型和适配方式比较见 [EEG 专用预训练的独特价值](domain-pretraining.md)。
- [EEG-Arena](https://arxiv.org/abs/2609.32743) 对比同一架构的预训练与随机初始化，回答预训练本身的贡献。关注 Protocol II 的不同标注预算。
- [EEG-FM-Compass](https://doi.org/10.1093/nsr/nwag466) 更直接研究跨被试与少样本场景，轻量专用模型仍是必要比较对象。两项证据并不矛盾：是否优于同架构从头训练，不等于是否优于不同架构专用模型。
- [NeuroAtlas 简档](../papers/2605.14698-neuroatlas.md) Table 5 癫痫 LODO 下六模型事件级平均均低于目标域标签训练的随机 CBraMod 参照；不等同于预训练零重叠。睡眠的跨 epoch 读出能改变排名。
- [EEG Decoding in Context 简档](../papers/2611.31171-eeg-decoding-in-context.md)：冻结 TabPFN-2.5 与有标签支持集的表示路由，十数据集平均 BA .6985 对 Raw .4788、CSBrain .6707；对 CSBrain 5胜5负且差异不显著。无需梯度更新并非无需标签或少样本。
- [UBM 简档](../papers/2026-universal-brain-model.md) Fig 3d：线性读出、冻结注意力读出、LoRA 与全微调结果和排名不同；LoRA 保留大部分综合分数，线性往往不足一半。不同任务与模型不可用固定比例外推。
- 阅读问题：分别比较冻结特征、轻量适配器和全量微调；以真实校准时间、标注量、GPU 时间和最终性能衡量成本。明确预训练数据是否与测试来源重叠。

## 2. EEG 的空间、频率和读出
- [Probing Spatial and Spectral Grounding 简档](../papers/2610.29367-spatial-spectral-grounding.md) 通过空间/频谱扰动研究表征。分类实验的线性读出评价不能直接等同于全量微调的能力。非线性读出可能揭示线性不可分的信息，但也可能自行学习任务特征。
- [DIVER-0 简档](../papers/2507.14141-diver-0.md)：通道置换等变的联合时空注意力；Table 2 FACED 优于同数据比例 CBraMod，PhysioNet-MI 消融不一致；Table 3 编码后还原顺序再分类，不等于未知坐标、参考方式与缺导联的泛化。
- [CBraMod 简档](../papers/2412.07236-cbramod.md)：网格 ACPE、并行时空注意力和时频输入；不等同物理位置不变。Appendix I 的联合时频输入增益有限，Appendix J 全量微调明显优于冻结。
- [SeeEEG](https://arxiv.org/abs/2611.17031) 以冻结 DINOv3 加任务可训练的显示前端与分类头，论文中八项平衡准确率领先冻结 EEG 基模；不足以证明固定视图的零样本迁移或所有微调协议更优。关注参考方式、视觉 patch 与时间/导联对齐。
- [HEAR 简档](../papers/2510.12515-hear.md)：同任务跨布局微调后推理，BCI-IV-2B 的双向布局对照；全局字典 1,132 个身份仍需可靠坐标来源。
- [ZUNA 简档](../papers/2602.18478-zuna.md)：坐标条件通道插补优于球面样条，尤其高 dropout；重建误差与实际下游迁移是不同证据，生成导联不能等同于测量导联。
- [REVE](https://arxiv.org/abs/2510.21585)、[LUNA](https://arxiv.org/abs/2510.22257)、[SPERA](https://arxiv.org/abs/2610.10571)：分别关注空间坐标编码、异构布局及几何频谱先验。
- [Evaluating portable EEG](../papers/10.7717-peerj.20416-portable-eeg.md)：同19人三设备分次记录五范式，NEMAR 57段/34.90h；相同人和任务不等于同步信号，且参考、电极、噪声与 session 共同变化。与 DIVER-0 的置换等变、HEAR 跨布局形成不同证据。
- 阅读问题：空间身份、参考电极和幅值信息应如何保留？固定映射、可训练适配器、冻结/微调应独立比较。

## 3. 数据规模、数据效率与模型规模
- [LaBraM at Scale](https://arxiv.org/abs/2611.03165)：重点阅读 Figure 10 / Data Fraction 与各模型规模对比。数据池总时长与数据集构成同时变化的比较，不能视为只改变数据量的因果实验；固定数据池抽样更接近受控比较。
- [CBraMod 简档](../papers/2412.07236-cbramod.md)：TUEG 原 27,062h 经筛选约 9,246h，Table 4 清洗预训练四项均值高于未清洗与从头训练；清洗同时改变数据量，不能直接推广到最优幅值阈值。
- [EEG-DLite](https://arxiv.org/abs/2512.12210)：数据蒸馏提供效率研究入口。需监控难例、稀有任务和来源的覆盖。
- [入睡时间预测竞赛简档](../papers/2612.09130-sleep-onset.md) §4：外部睡眠数据加入/不加入的配方对照显示收益因模型族而异。该筛选依据目标任务验证，非通用数据质量指标。
- 阅读问题：报告独立被试、来源、有效时长、重复和质量控制；不能以总小时数替代多样性。比较相同训练预算下的数据选择。

## 4. 表征目标与动态建模
- [LaBraM](https://arxiv.org/abs/2405.18765)、[EEG2Rep](https://arxiv.org/abs/2402.17772)、[EEGPT](https://proceedings.neurips.cc/paper_files/paper/2024/hash/4540d267eeec4e5dbd9dae9448f0b739-Abstract-Conference.html)、[EEG-JEPA](https://arxiv.org/abs/2608.00114) 是离散目标与潜在预测路线的对照入口。
- [EEGPT 简档](../papers/10.52202-079017-1239-eegpt.md)：Table 5 加潜表征对齐的模型在三项任务均优于仅重建，去掉目标归一化虽重建损失更低却损害下游；与 INCEPT 的全量微调证据互补。注意与 [BrainGPT（旧名 EEGPT）](../papers/2410.19779-braingpt.md) 区分。
- [EEG-JEPA 简档](../papers/2608.00114-eeg-jepa.md)：Table 6 从同骨干波形重建 40.49% 到结构化潜预测 50.42%（冻结 MLP 宏 BA），多层预测增量较大；另25轮多源继续训练后52.94%，非纯目标消融。
- [BrainGPT 简档](../papers/2410.19779-braingpt.md)：L2 AR 相对 MAE 在五任务族平均均有增益，但相邻窗口重叠87.5%，不等于真正未来信号预测；空间图在有标签下游共同训练。与 Mantis 的逐通道架构形成对照。
- [预训练目标实证比较简档](../papers/2612.04233-pretraining-objectives.md)：共享已训练 VQ 和骨干，MAE 在七项 LoRA 任务中六项最高；等骨干算力冻结对照仍呈任务差异，AR 更擅长未来频带功率预测、SLCL 更擅长身份检索。21/22 有正增益的目标-任务组合观察峰值在中间层；并非独立验证选层后的结果。共享 VQ 已融合完整窗口上下文，不属于严格因果原始 EEG 预测。
- [INCEPT 简档](../papers/2608.24597-incept.md)：同一架构和 TUEG 语料、全量微调下，结合跨视图不变性与掩码目标有相对收益；不等于冻结表征或跨 session 证据。
- [EEG-World 简档](../papers/2611.32825-eeg-world.md)：6s 历史预测 10s 频带功率，视频条件与个体校准可比较；历史线性对照、无校准 MSE 和跨设备的负结果限定证据。不是下游任务读出或真波形预测。
- [入睡时间预测竞赛](../papers/2612.09130-sleep-onset.md) Table 4：既有标注夜晚的返回者共享→个体集成误差35.53→34.74s，未见人36.95→37.10s。不同于 EEG-World 的连续频带预测，公开验证折有调参用途，未证明新被试无需标签的历史适配。
- [ODEBrain](https://proceedings.iclr.cc/paper_files/paper/2026/hash/aebec8058f23a445353c83ede0e1ec48-Abstract-Conference.html) 从连续时间动态图建模脑状态；不能将特定疾病任务的结果外推为通用 EEG 状态预测。
- [H-Net](https://arxiv.org/abs/2507.07955) 与 [SplitJEPA](https://arxiv.org/abs/2610.12349) 为跨领域方法。关注固定与动态分块、表征因子分解的对照，而非把跨领域性能直接外推到 EEG。
- [Promises & Perils](https://arxiv.org/html/2611.37346v1) §4：在相同任务数据和骨干下，重建加标签监督大幅提高运动想象与 ERP 冻结读出（κ 0.074→0.367、0.005→0.277），但改为仅重建继续训练后降至 0.146、0.013；重建误差差异很小。持续联合监督亦非完全防止下降。论文还对比 JEPA 型目标和 LaBraM 离散预测，提示只更换预测空间未必解决目标错配。值得区分任务信息的获取、保持和读出；这不是对所有 JEPA 或多任务监督路线的有效性证明。
- [NeuroRVQ 简档](../papers/2510.13068-neurorvq.md) Appendix H/K：同数据训练重建 MSE 1.071→.016；四个 EEG 任务同训练设置 BA 均提高，但量化容量、输入结构与目标同时改变。与 UBM 直接聚类目标并列，尚无同骨干等预算比较。
- [SpecBraM](../papers/2610.07484-specbram.md) 在同骨干、数据和步数下检验固定功率目标；睡眠冻结/少标签收益明显，警觉回归全量微调不占优。论文的逐 patch 目标消融说明睡眠收益不依赖相邻可见样本；不比较 VQ 或 MDCT。
- [Qwen-SVG](../papers/2026-qwen-svg.md) 技术报告 §3.3 提供重叠变换、稀疏量化和信号合成的音频类比，不提供 EEG 证据。相比 [LaBraM](../papers/2405.18765-labram.md)、[UBM](../papers/2026-universal-brain-model.md) 或固定频带目标，问题在于目标保留什么信息、变换窗是否跨越掩码边界，而不仅是哪种变换。
- 阅读问题：目标预测波形、离散符号还是潜变量？改变信息粒度能否在相同实际计算量下提升跨来源下游表现？

**离散 tokenizer 的训练时间与目标。** 对比实际配置，而不是把不同阶段的 epoch 混合：
| 论文 | 数据小时 | Tokenizer epoch / checkpoint | 论文峰值 LR | EEG batch |
|---|---:|---|---:|---:|
| [LaBraM](../papers/2405.18765-labram.md) 附录 C Table 3 | 2,535 | 100 | 5e-5 | 1024 |
| [NeuroLM](../papers/2409.00101-neurolm.md) D.1 Table 7 | 约25,000 | 50 | 5e-5 | 512（另有文本） |
| [CodeBrain](../papers/2506.09110-codebrain.md) J.1 Table 9 | 9,246 | 20 | 1e-4 | 256 |
| [目标实证比较](../papers/2612.04233-pretraining-objectives.md) A Table 3 | 50,894（原记录） | 60 | 2e-5 | 400 |
| [NeuroRVQ](../papers/2510.13068-neurorvq.md) C Table 6 | 总时长未报告 | 100 | 5e-5 | 256 |
| [UBM](../papers/2026-universal-brain-model.md) Table S5 | 113,100（EEG 42,300） | 在线EMA前1,000步后冻结；非独立 tokenizer | 不适用 | 联合1024窗 |
| [LaBraM at Scale](../papers/2611.03165-labram-at-scale.md) B.4 Table 8 | 25,067/49,628/79,910 | ep39/ep16/ep39 | 8e-4/2.4e-4/2.4e-4 | 2048/2048/6144 |

原版公开代码对 LR 按全局 batch 缩放，官方命令推得 4e-4，未核实原论文实验实际 LR；Scale 表值明确已缩放。各论文的数据组成、目标、词表及采样曝光不一致；少于100 epoch 的有效 tokenizer 已存在，但缺少同原版语料与架构下等下游性能的训练日程消融。重建损失、code 利用率与最终解码性能分别是不同指标。

## 5. EEG 与语言
- [NeuroLM](https://arxiv.org/abs/2409.00101)、[EEG-CLIP](https://pmc.ncbi.nlm.nih.gov/articles/PMC12417489/)、[CerebraGloss](https://openreview.net/pdf?id=Xi1jkajWi9) 分别提供量化语言模型、文本对比学习、临床图像视觉语言模型路线。语言表现与 EEG 表征的通用性是两个不同问题。
- [EEG-Video-R1 简档](../papers/2611.38342-eeg-video-r1.md) 提供多帧视觉语言路线；区分整记录问答/定位与冻结窗口表征，窗口聚合规则改变比较差距。与 [SeeEEG 简档](../papers/2611.17031-seeeeg.md) 对比训练目标、上下文及标签预算。
- 阅读问题：先验证原始 EEG 编码器不依赖语言后端的迁移表现，再评价跨模态对齐；明确标签、提示和任务文本是否泄漏目标。

## 6. 数据质量与可复现性
- [EEGDash](https://arxiv.org/abs/2606.16041) 提供数据索引与标准接口；原始物理单位、电极身份、空间坐标、参考方式仍需按来源验证。
- [Euclidean Alignment](https://arxiv.org/abs/1808.05464) 可作跨被试/设备对齐比较；持出域是否参与统计估计必须写清。
- [NERVE-ML 简档](../papers/10.1088-1741-2552-adbfbd-nerve-ml.md) §2.2.2 Table 2：SEED-V 29,168窗/16人，普通实例 CV 情绪准确率1.000，被试分组 .318±.048；随机被试标签 session 分组 .937、真正被试分组 .209；被试持出仍可能利用共享 session 结构。明确按推广对象分组，而不是将切片数量视为独立样本。
- 阅读问题：数据质量状态与训练切片策略分开；清晰记录滤波、采样率、参考、幅值单位和异常标记；报告泄漏控制。

## 7. 异构传感器之间能否共享表征？
- [FoME](https://arxiv.org/abs/2409.12454)、[BrainWave](https://arxiv.org/abs/2402.10251) 混合头皮和颅内信号。混合数据的总量不能直接视作头皮 EEG 预训练量；共同训练并不等于已经证明跨模态正迁移。
- [UBM 简档](../papers/2026-universal-brain-model.md) Fig 4e：Base 90k 步联合对单设备分数差 EEG +0.5、MEG +2.9、iEEG +1.4、fMRI −0.3、fNIRS +0.7；仅 MEG/iEEG 95%区间排除0。单设备 batch 为联合1/5，非等总计算量、非两两归因。NeuroRVQ 各模态分别训练，不证明联合正迁移。
- [BrainOmni](https://proceedings.neurips.cc/paper_files/paper/2025/hash/3aef4a18c2646b9d11d9ab4d9bec72c8-Abstract-Conference.html) 检验 EEG/MEG 的传感器感知 token 化；[CSBrain](https://arxiv.org/abs/2506.23075) 关注空间和时间多尺度。
- [M2S 简档](../papers/10.1609-aaai.v39i2.32134-m2s.md) 使用配对无标签 EEG/眼动等预训练，冻结后跨模态转移分类器；成人影片诱发任务的被试内结果不能当新被试证据。 [CMCRD 简档](../papers/2504.09221-cmcrd.md) 使用有标签教师蒸馏，在持出被试的单模态分类有收益，但双模态融合总体更强。两者共同区分预训练共享表示、训练特权信息与部署融合；未证明跨图片/临床风险迁移。
- [GRACD](../papers/10.1007-s44443-026-01477-w-gracd.md) 提供眼动分组、不加 EEG 的强基线，以及均匀和门控蒸馏。SEED-IV/V 是新被试、原刺激语料；性能差异不识别哪类知识或个体配对产生收益。
- 阅读问题：混合模态时，是否分别报告头皮 EEG、颅内 EEG、MEG 的数据量和下游收益？共享与独立编码、模态对齐、传感器布局变化应分开比较。

## 8. 数据准入、通道和预处理
- [Unified EEG data registry](https://onlinelibrary.wiley.com/doi/10.1002/brx2.70046) 与 EEGDash 互补：前者发现和审计数据来源，后者提供数据读取接口。目录条目不等于可用训练记录。
- [I-CARE v2.1 原始发布](https://physionet.org/content/i-care/2.1/) 与 [EEGDash NM000289](https://eegdash.org/api/dataset/eegdash.dataset.NM000289.html) 是核查临床数据量、幅值单位与来源质量的入口。恢复数字信号与证明真实物理单位是不同问题；归一化不能恢复量化时丢失的信息。
- [nm001302 / Evaluating portable EEG](../papers/10.7717-peerj.20416-portable-eeg.md)：转换方排除857套衍生文件；19个 BA 公开 sidecar 为9个250Hz、10个500Hz，与论文统一250Hz口径不同；EM 另含两个触发通道，事件语义待核。训练与评测需以来源和实际文件记录追溯。
- [The More, the Better?](https://doi.org/10.1109/TNSRE.2025.3547616) 比较下游深度学习任务的预处理流程，不直接证明预训练最优策略。区分原始记录质量、数据入库与训练采样权重，同时考察空间覆盖、有效通道与参考方式，而不是只数通道。
