# EEG Papers — Research Agent Guide

This repository is a curated public literature knowledge base, not a dataset of ground truth or an experimental repository. Notes are in Chinese; original sources are linked. Start with [README](README.md), then read the relevant problem map in [notes/research-questions.md](notes/research-questions.md) or [notes/domain-pretraining.md](notes/domain-pretraining.md). For detailed evidence, follow the corresponding paper archive under `papers/`. If no archive link exists, it is currently indexed, not yet deeply reviewed. Select a research question using the quick route table first. Inside a deep archive, read the short takeaway before the method and experimental evidence; use section-level citations and check the primary paper for unverified details.

## Use evidence responsibly

This repository supports independent reasoning. It does not prescribe a research agenda or an accepted conclusion. Treat interpretations and ideas as optional hypotheses, and independently revisit source evidence or overturn them when warranted. Keep retrieval simple; read only what is relevant.

- Identify the research question first (architecture, objective, data, evaluation, transfer, or modality), then compare the relevant papers. Do not read every file into one prompt by default.
- Distinguish frozen readout, parameter-efficient adaptation, full fine-tuning, and training from scratch. Check label budget, data overlap, split, metric, baseline, seed, and uncertainty before comparing results.
- Cite the original source and the exact section/table where possible. Research notes are secondary interpretations, not a substitute for the primary paper. Unknown or unchecked details remain unknown.
- Treat negative results and alternative approaches as evidence. A paper's claims, our interpretation, and future hypotheses are different.
- Do not infer undisclosed experiments, proprietary data, or implementation details from this public repository. No internal context is intentionally included.
- For maintenance and archive fields see [MAINTENANCE.md](MAINTENANCE.md).
