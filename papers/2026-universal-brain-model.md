# Universal Brain Model: a unified architecture to scale with human brain activity

- Hubert Banville、Stéphane d’Ascoli、Simon Dahan 等，Meta FAIR；2026-12-09 公开稿。
- [原始 PDF](https://github.com/facebookresearch/universal-brain/blob/main/paper/universal_brain_model.pdf) · [代码](https://github.com/facebookresearch/universal-brain) · [官方模型卡](https://huggingface.co/facebook/universal-brain-base) · [项目介绍](https://aidemos.atmeta.com/universal-brain/blog/)。
- 核查状态：简档；原文 §3、附录 A.4/B.2/B.3、Table S4/S5 和 Figure 3–4 已核对。

## 快速结论

五种脑记录信号共享 Transformer，以分别匹配的输入投影和掩码预测目标预训练。全量微调在作者扩展的 NeuralBench EEG 综合分数领先；同架构预训练对照有明显收益。真正的多模态增益则集中于 MEG 与 iEEG，头皮 EEG 没有显著增益。榜首 Large 与多模态消融的 Base 不能混用。

## 数据、输入与预训练（§2、A.4、Table S5）

训练划分共113.1k小时、526项研究、38.1k人次（按研究累计，不是跨源去重的人数）：

| 信号 | 小时 | 研究 | 人次 |
|---|---:|---:|---:|
| EEG | 42.3k | 108 | 22.0k |
| MEG | 1.6k | 68 | 1.9k |
| iEEG | 61.1k | 207 | 4.1k |
| fMRI | 6.5k | 63 | 7.7k |
| fNIRS | 1.5k | 80 | 2.4k |

EEG/MEG 0.1–75Hz、200Hz；8s 窗内抽取64通道（各0.5s patch），1,024 token。其他信号按各自时空尺度处理；传感器位置统一 MNI 空间的 Fourier 特征，加入时间及模态编码，设备特异输入投影。共享双向 Transformer encoder、四个 register token，4层共享 decoder。75%脑信号 token 掩码，刺激表示总是完全掩码。刺激目标来自 Llama-3.2-3B、w2v-BERT 2.0、DINOv2-L；并非行为/临床标签。具有刺激的训练小时仅3%，平衡采样后约25%的窗。

EEG/MEG/iEEG/fNIRS 对归一化 patch 做残差向量量化（RVQ）：四层各512码（iEEG 2,048），k-means初始化，EMA(.99)更新前1,000步后冻结。与 LaBraM 的独立神经网络 tokenizer 不同；仍有可学习输入投影。用交叉熵预测离散码，另回归 log 标准差以保留幅值；iEEG 增加连续波形回归，fMRI 与刺激用连续 MSE。没有单独对 RVQ 和连续 EEG 目标做受控下游消融。

五种 encoder 规模1.6M/5.3M/21M/85M/308M；Large 含五种输入投影354M。90k步缩放及消融每模型1024窗/步（单设备消融除外）；每种规模一次预训练。主排行 Large 396k步，峰值LR 1.5e-4，8 H100 73h（约590 GPU-hours），与90k缩放日程不同。按模态有/无刺激分池，池采样权重为小时数四次方根，池内按研究窗口数平方根采样。

## 结果与协议（§3、Fig 3/4、B.2）

扩展 NeuralBench 74任务、132任务-模态组合；EEG35任务。综合分数先按任务归一化（0为 dummy，100为完美预测），七类任务等权聚合，不是准确率。主榜 AP-FT（注意力读出并全量微调），3下游种子，EEG 前七：

| 模型 | EEG 综合分 |
|---|---:|
| UBM Large | 46.9 |
| NeuroRVQ | 44.2 |
| REVE | 42.0 |
| LaBraM | 40.5 |
| DIVER-1 | 40.4 |
| ST-EEGFormer | 40.0 |
| CBraMod | 39.8 |

临床 EEG 任务族仅第3，NeuroRVQ 领先。Table S4 LaBraM 对照是原版 braindecode checkpoint，REVE-base、DIVER-1-1s-small；不含 LaBraM at Scale 或 EEG-JEPA、INCEPT。不能外推至其他榜单。

Fig 4c–e 对比的是 Base 85M、90k 步。以下增量为综合分数点，*表示按任务和微调种子 bootstrap 的95%区间排除0。

| 模态 | 相比从头 | 相比去掉刺激监督 | 相比仅此设备 |
|---|---:|---:|---:|
| EEG | +9.0* | +0.7 | +0.5 |
| MEG | +14.3* | +2.4* | +2.9* |
| iEEG | +11.2* | +0.3 | +1.4* |
| fMRI | +8.7* | +1.9* | −0.3 |
| fNIRS | +8.9* | +2.6 | +0.7 |

同架构预训练胜112/132组；联合相对单设备 MEG 18/24、iEEG 19/27任务改善。单设备训练的 batch 为联合总 batch 的1/5，步数/模型大小一致而总计算量不同；并非逐对模态消融。不能据此归因 EEG→MEG 或推算单设备 Large=46.9−0.5。fMRI 五个类别变差但总体未显著。

Fig 4a/b 同窗数模型规模与验证损失、下游分数关系，作者报告 EEG 规模顺序与下游顺序一致，验证损失/下游关联 R²=.99（五个尺寸）；每种仅一次预训练，范围有限。Fig 3d LoRA 保留约95–100%分数，冻结注意力读出70–90%；线性 probe 往往不足一半且 EEG/MEG 线性与全微调排名 Kendall τ仅.10/.07。不是所有任务的固定比例，读出差异影响归因。

## 限制与复现

95/132任务-设备对的整数据集未进预训练，剩37对保留训练部分但声明持出验证/测试被试或窗口及测试刺激；身份/切片排除尚未独立复现。其他模型预训练来源可能不同。论文未报告跨预训练种子的置信区间；不能将同任务套件中的许多窗口视为独立人群。
截至2026-12-10已开放四种较小尺寸的部分训练研究 checkpoint（模型卡明确说明）；主结果 Large 尚未开放。代码 MIT、权重 CC BY-NC 4.0；研究用途，不代表临床可用。
与 [LaBraM](2405.18765-labram.md)、[NeuroRVQ](2510.13068-neurorvq.md) 的离散目标比较时区分码本、输入投影、目标、数据与计算预算；与 [NeuroAtlas](2605.14698-neuroatlas.md) 冻结分析及 [EEG-Arena](2609.32743-eeg-arena.md) 的全量微调对照不能直接合榜。开放问题：在相同 EEG 语料、训练预算与下游协议下，以直接聚类目标替代独立 tokenizer 的贡献；联合训练对无标签跨设备/被试迁移的增益。
