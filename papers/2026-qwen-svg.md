# Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation

- **来源**：Zekai Zhang et al., 2026-12, 技术报告；[官方项目与示例](https://github.com/QwenLM/Qwen-SVG) · [技术报告 PDF](https://github.com/QwenLM/Qwen-SVG/blob/main/Qwen-SVG-tech-report.pdf) · [官方博客](https://qwen.ai/blog?id=qwen-svg)。
- **状态**：跨领域探索简档（官方 README 核对；本次未成功读取35.7 MB PDF 全文，不等于完整技术报告审查）。并非 EEG 论文。

## 快速结论

Qwen-SVG 以结构化代码表达图像、运动、语言和声音。CodeAudio 将音频短窗的频率系数和背景能量显式表示，再用确定性解码器和噪声合成恢复声音。公开示例展示了另一类连续信号表达方式；不是端到端 EEG 表征、基模或下游解码的实验证据。

## 官方项目提供的表示

- CodeImage 用向量形状及渐变描述视觉；CodeVideo 增加时间变化；CodeLanguage 用文本或字形路径表示语言。
- CodeAudio 的 C-DCT 基于 MDCT（修正离散余弦变换），对交叠短窗编码选定的频率 bin 和带符号量化系数；另存增益、低幅噪声频带能量包络，JavaScript 解码时合成各窗并重叠相加。注意是显式变换/量化表达，不是直接学习神经 RVQ 码本。
- 官方 README 的普通话示例为 16 kHz，64 ms 窗/32 ms hop。另一个示例用107行代码重建73,168个样点；行数并非 bit rate、模型 token 数、无损率或压缩公平性指标。
- 截至本次核查，官方 README 只展示生成和可编辑案例，未给出 EEG 实验，也未核实训练架构、参数、语料规模、定量基准和受控消融；不能凭视觉听觉案例断言跨模态迁移或训练效率优势。

## 与 EEG 研究的联系（开放问题，而非原文结论）

需要区分前端信号表达、预测目标、下游读出与生成后端；不用独立神经 tokenizer 与不丢失任务相关信息并非等价。与 [LaBraM](2405.18765-labram.md) 的学习式频谱离散目标、[NeuroRVQ](2510.13068-neurorvq.md) 的多尺度量化及 [UBM](2026-universal-brain-model.md) 的直接聚类目标作概念性对照。连续信号的保真度、事件时序保留、量化误差和下游价值仍是不同指标。音频背景噪声的处理不能直接套用于 EEG 生理成分。

官方完整报告的可复核细节留待补读；不镜像全文。
