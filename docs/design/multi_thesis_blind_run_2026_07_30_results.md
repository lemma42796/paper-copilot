# 多论文盲测 2026-07-30 运行结果与限制

[三方评测](../../eval/experiments/codex-vs-pc-v4pro/experiment.md)记录了 T01–T04 的系统配置和
Gold revision 2 工作评分。历史 Paper Copilot + V4 Flash 的 strict、weighted 和 coverage
分别为 57.7%、66.2%、76.1%，仅作辅助参照。

## 禁用 Skill 的诊断

两组均使用提交 `46d048c` 的同一 runner，分别完成一次连续四轮。该 runner
隐藏 `load_skill`、Skill catalog 和强制加载指令，但保留 manifest、短论文别名及其余
Runtime/System Prompt。

V4 Flash 结果为 71.8% strict、77.5% weighted、87.3% coverage；
25 次模型调用、62 次 `library_exec`、1695794 total tokens、0.21706872 元、约
227 秒。配置值为 reasoning effort `low`，当时适配器的 effective 值为 `high`。
完整答案、逐项裁决和运行元数据位于私有实验目录
`runs/paper-copilot-v4-flash-no-skill-low/formal-single-2026-07-30/`。

该运行确认 Skill 未被调用，但没有形成严格的 Skill-only 因果对照：历史 Flash
基线还使用旧 Agent/Runtime/工具表面。其工具调用数与历史基线同为 62，支持“高调用数
还来自模型的逐论文检索策略”，不支持“禁用 Skill 自然减少工具调用”的推断。

切换为 DeepSeek V4 Pro/max，结果为 76.1% strict、80.3% weighted、
85.9% coverage；63 次模型调用、59 次 `library_exec`、4872896 total tokens、
0.787 元。完整产物位于
`runs/paper-copilot-v4-pro-no-skill-max/formal-single-2026-07-30/`。

调用次数与输出带宽对比见[工具调用粒度诊断](library_exec_tool_call_granularity_diagnosis.md)。

## 结果限制

各组均为单次运行，工作评分不能用于统计显著性结论。独立复核已取消，不再重跑相同四轮。
仅在完成单变量改动并获得明确授权后，才可创建新的隔离会话评测。
