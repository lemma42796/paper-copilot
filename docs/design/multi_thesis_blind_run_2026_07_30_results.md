# 多论文盲测 2026-07-30 运行结果与限制

以下三套目标系统均已在全新连续会话中单次完成 T01–T04，并按 Gold revision 2 形成
工作评分：

| 系统 | Strict | Weighted | Coverage |
|---|---:|---:|---:|
| Codex CLI + `gpt-5.6-sol` | 76.1% | 83.1% | 90.1% |
| Codex CLI + DeepSeek V4 Pro | 74.6% | 81.0% | 90.1% |
| Paper Copilot + DeepSeek V4 Pro | 57.7% | 72.5% | 90.1% |

Paper Copilot + DeepSeek V4 Flash 的 57.7% / 66.2% / 76.1% 继续作为历史辅助参照，
不属于当前三方主对照。

2026-07-30 另完成一次当前实现下禁用 Skill 的 V4 Flash 单次四轮诊断运行。该 runner
隐藏 `load_skill`、Skill catalog 和强制加载指令，但保留 manifest、短论文别名及其余
Runtime/System Prompt。结果为 71.8% strict、77.5% weighted、87.3% coverage；
25 次模型调用、62 次 `library_exec`、1695794 total tokens、0.21706872 元、约
227 秒。配置值为 reasoning effort `low`，当前适配器的 effective 值为 `high`。
完整答案、逐项裁决和运行元数据位于私有实验目录
`runs/paper-copilot-v4-flash-no-skill-low/formal-single-2026-07-30/`。

该运行确认 Skill 未被调用，但没有形成严格的 Skill-only 因果对照：历史 Flash
基线还使用旧 Agent/Runtime/工具表面。其工具调用数与历史基线同为 62，支持“高调用数
还来自模型的逐论文检索策略”，不支持“禁用 Skill 自然减少工具调用”的推断。

2026-07-30 随后在相同提交 `46d048c`、相同禁用 Skill runner 上只把模型配置切换为
DeepSeek V4 Pro/max，完成单次连续四轮运行。结果为 76.1% strict、80.3% weighted、
85.9% coverage；63 次模型调用、59 次 `library_exec`、4872896 total tokens、
0.787 元。完整产物位于
`runs/paper-copilot-v4-pro-no-skill-max/formal-single-2026-07-30/`。

与既有 Codex CLI + V4 Pro/max trace 比较，Codex 有 19 次原生 function call
（2 次环境发现、17 次研究），PC 有 59 次研究命令。该对照确认提高模型档位和禁用
Skill 都没有自然形成 Codex 的调用粒度；PC 的单次输出带宽、执行反馈协议和检索路径
仍是下一步机制变量。调用次数与输出带宽的证据见[工具调用粒度诊断](library_exec_tool_call_granularity_diagnosis.md)。

这些结果都只有一次运行，属于描述性工作评分，不能用于统计显著性结论。用户已取消
独立评分复核，也不再次运行相同四轮。后续只有在完成单变量 bounded slice 并明确授权
后，才创建新的隔离会话评测。
