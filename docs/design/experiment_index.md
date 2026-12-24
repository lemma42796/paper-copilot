# Experiment index

本文件只提供实验入口，不复制状态、分数或结论。每个实验目录使用一个
`experiment.md` 记录配置、结论和限制；私有目录中的 `scores.yaml` 保存最新汇总与逐项
评分，`evidence.yaml` 索引模型回答和 Agent 日志，实验目录不重复保存原始运行产物。

## Experiments

- [Codex vs Paper Copilot with DeepSeek V4 Pro](../../eval/experiments/codex-vs-pc-v4pro/experiment.md)
- [Codex vs Paper Copilot with DeepSeek V4 Flash](../../eval/experiments/codex-vs-pc-v4flash/experiment.md)
- [Paper Copilot V4 Flash current max single-system run](../../eval/experiments/pc-v4flash-current-max/experiment.md)
- [Paper Copilot V4 Flash component ablation](../../eval/experiments/pc-v4flash-component-ablation/experiment.md)
- [Codex PDF formula-reading diagnostic](../../eval/experiments/codex-pdf-formula-reading/experiment.md)
- [Codex CLI + DeepSeek vs Paper Copilot + DeepSeek formula OCR](../../eval/experiments/codex-vs-pc-deepseek-formula-ocr/experiment.md)
- [Codex CLI + DeepSeek vs Paper Copilot + DeepSeek font repair and formula OCR](../../eval/experiments/codex-vs-pc-deepseek-font-repair-ocr-v2/experiment.md)

## Private experiment root

`/Users/a123/paper-copilot-eval-private/multi-thesis-v1/experiments/`

2026-08 迁移前的归档入口为私有根目录下的 `legacy_experiment_artifacts/`。当前各实验的原始 run、session、job 和 trace 路径见对应的 `evidence.yaml`。
