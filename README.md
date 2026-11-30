# EEG Papers · 脑电文献库

以实际讨论过的公开论文为范围，按研究问题组织、持续增量维护。不是无差别的论文列表，也不把论文的结果等同于已经验证的通用能力。

**初始索引：2026-11-30，37 篇。** 历史对话仍在分批回溯，未完成全量覆盖；条目按原始论文或正式发表入口去重。年份带 `/` 表示预印本与发表时间可能不同，未确认发表状态的以链接版本为准。

- [主题研究笔记](notes/research-questions.md)
- [维护规范与回溯队列](MAINTENANCE.md)

## 基础模型

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [BENDR](https://arxiv.org/abs/2101.12037) | 2021 | 对比式自监督与 Transformer；观察跨数据集迁移。 |
| [BIOT](https://proceedings.neurips.cc/paper_files/paper/2023/hash/f6b30f3e2dd9cb53bbf2024402d02295-Abstract.html) | 2023 | 异构生理信号统一建模；跨数据集训练。 |
| [LaBraM](https://arxiv.org/abs/2405.18765) | 2024 | 离散神经频谱 tokenizer 提供掩码预测目标；下游直接接收波形片段。 |
| [EEGPT](https://proceedings.neurips.cc/paper_files/paper/2024/hash/4540d267eeec4e5dbd9dae9448f0b739-Abstract-Conference.html) | 2024 | 时空 EEG 表征及预测学习；关注冻结特征与适配。 |
| [EEG2Rep](https://arxiv.org/abs/2402.17772) | 2024 | 信息性掩码与潜空间预测；不只是波形重建。 |
| [CBraMod](https://arxiv.org/abs/2412.07236) | 2025 | 交叉时空注意力；任务间迁移与强基线。 |
| [REVE](https://arxiv.org/abs/2510.21585) | 2025 | 连续空间和时间位置编码，异构布局。 |
| [LUNA](https://arxiv.org/abs/2510.22257) | 2025 | 拓扑无关的高效模型；可变通道。 |
| [DeeperBrain](https://arxiv.org/abs/2601.06134) | 2026 | 神经生理先验与通用解码。 |
| [EEG-X](https://arxiv.org/abs/2511.08861) | 2025/26 | 设备无关及噪声鲁棒性；区分真实扰动与模拟扰动。 |

## 潜在预测

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [EEG-JEPA](https://arxiv.org/abs/2608.00114) | 2026 | 结构化掩码下潜在目标预测；比较同骨干同预算重建目标。 |
| [Laya](https://arxiv.org/abs/2603.16281) | 2026 | LeJEPA 风格潜变量预测。 |
| [PATCHCODE](https://proceedings.mlr.press/v306/yu26aa.html) | 2026 | 离散潜变量预测。 |
| [SPERA](https://arxiv.org/abs/2610.10571) | 2026 | 球面几何及频谱感知潜变量预测。 |
| [ODEBrain](https://proceedings.iclr.cc/paper_files/paper/2026/hash/aebec8058f23a445353c83ede0e1ec48-Abstract-Conference.html) | 2026 | 连续时间动态 EEG 图；从状态表示到状态演化。 |

## 多模态与语义

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [NeuroLM](https://arxiv.org/abs/2409.00101) | 2025 | EEG 量化与语言/多任务训练；区分编码器与语言解码器价值。 |
| [CerebraGloss](https://openreview.net/pdf?id=Xi1jkajWi9) | 2026 | 临床 EEG 波形图进入 VLM；复用视觉先验，不等同于原始信号基模。 |
| [EEG-CLIP](https://pmc.ncbi.nlm.nih.gov/articles/PMC12417489/) | 2025 | EEG 与临床文本对比学习；零样本语义对齐。 |
| [USEA](https://pubmed.ncbi.nlm.nih.gov/42673935/) | 2026 | 异构 EEG 的半监督语言对齐。 |
| [SeeEEG](https://arxiv.org/abs/2611.17031) | 2026 | 冻结 DINOv3 + 可训练显示前端和分类头；检验视觉特征竞争力。 |

## 评测与缩放

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [EEG-Arena](https://arxiv.org/abs/2609.32743) | 2026 | 广泛评测；同架构预训练/随机初始化与标注预算对照。 |
| [EEG-FM-Compass](https://doi.org/10.1093/nsr/nwag466) | 2026 | 综述、LOSO、少样本适配、计算开销及专用模型比较。 |
| [EEG-FM-Bench](https://proceedings.mlr.press/v306/xiong26f.html) | 2026 | 系统评测与诊断；读出与训练协议。 |
| [NeuralBench](https://arxiv.org/abs/2605.08495) | 2026 | 跨神经数据任务统一评测；模型比较依赖协议。 |
| [LaBraM at Scale](https://arxiv.org/abs/2611.03165) | 2026 | 扩展模型和数据；数据组成、下游收益饱和及冻结/微调差异。 |
| [Controlled Evaluation of EEG Foundation Models](https://arxiv.org/abs/2610.32067) | 2026 | 随机初始化、频带功率及验证集选择的 probe。 |
| [What Do EEG Foundation Models Capture from Human Brain Signals?](https://arxiv.org/abs/2605.11410) | 2026 | 表征实际包含的信息及潜在混杂。 |
| [Probing Spatial and Spectral Grounding in EEG Foundation Models](https://arxiv.org/abs/2610.29367) | 2026 | 空间与频谱干预；分类实验的线性读出限制。 |
| [EEG foundation models: a critical review of current progress and future directions](https://arxiv.org/abs/2507.11783) | 2025/26 | 评测异质性与通用性证据边界。 |

## 数据与基线

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [EEG-DLite](https://arxiv.org/abs/2512.12210) | 2025/26 | 筛选异常及冗余样本，数据蒸馏。 |
| [EEGDash](https://arxiv.org/abs/2606.16041) | 2026 | 公开神经生理数据平台；数据来源、标准化与可追溯性。 |
| [HumanCOIN](https://arxiv.org/abs/2611.26434) | 2026 | 第一视角操作多模态数据；总时长不能直接视为 EEG 时长。 |
| [EEGNet](https://pubmed.ncbi.nlm.nih.gov/29932424/) | 2018 | 轻量专用监督基线。 |
| [Euclidean Alignment](https://arxiv.org/abs/1808.05464) | 2019/20 | 协方差对齐，跨被试迁移；注意测试域统计的使用边界。 |

## 跨领域方法

| 论文 | 年份 | 讨论关注点 |
|---|---|---|
| [H-Net / Dynamic Chunking](https://arxiv.org/abs/2507.07955) | 2025/26 | 端到端学习动态分块；不直接证明 EEG 动态聚合收益。 |
| [SplitJEPA](https://arxiv.org/abs/2610.12349) | 2026 | 分解不变与变化因素；跨领域启发，非 EEG 证据。 |
| [LLaVA / Visual Instruction Tuning](https://arxiv.org/abs/2304.08485) | 2023 | 多模态投影和语言指令对齐；EEG-LLM 接口的类比。 |

## 阅读路径

初读：EEGNet → LaBraM → EEGPT → REVE → EEG-Arena → LaBraM at Scale → Compass。再按潜变量预测、输入拓扑、多模态、数据效率分支选读。对照不同评测协议，避免将公开权重的线性 probe 与全量微调混为一谈。
