# library_exec 工具调用粒度诊断

## 运行证据

以下对比使用[2026-07-30 诊断运行](multi_thesis_blind_run_2026_07_30_results.md)，只描述该版本。

同一 `deepseek-v4-pro`、reasoning effort `max` 的既有 trace 显示：

- Codex CLI 调用 18 次 `exec_command` 和 1 次 `write_stdin`，其中 2 次环境发现、17 次论文研究；
- Codex 每次工具输出平均 11142 字符，PC 平均 5035 字符；
- 禁用 Skill 的 PC 总工具输出更多，但按“定位—局部读取—修正范围—再次读取”分散在更多轮次；
- PC 没有权限或协议失败，现有通用 shell、循环、管道和受控 Python
  已足以表达跨论文批处理；
- Codex 的较少调用同时伴随 UDA 误判和 T03 漏项，不能把最低调用数直接等同于更强
  Agent。

改动前 PC 存在两个具体容量差异：

1. `LibraryExecInput.max_output_tokens` 默认和硬上限均为 10000；
2. `LibraryEnvironment` 在模型侧 token 截断之前，先以 64000 bytes 的 head-tail
   buffer 收集原始输出。

该次 V4 Pro 运行中已有一次命令在第二层省略 88810 bytes。因此只修改 prompt 或仅提高
schema 上限都不能验证 Codex 式批量读取；底层收集和模型侧截断必须作为同一协议切片
处理。

## 固定 Codex 源码依据

固定源码 `fe01054a28fa4bd04716d9ceadb410f2443a50ce`：

- `core/src/tools/handlers/shell_spec.rs`：`exec_command` 与 `write_stdin` 暴露
  `max_output_tokens`，描述为较大请求可由 policy 限制，而不是在 schema 中固定
  10000 上限；
- `core/src/tools/context.rs::ExecCommandToolOutput::response_text`：模型可见结果按
  chunk、wall time、exit/session、original token count 和 output 组成稳定文本；
- `ExecCommandToolOutput::truncated_output`：token 截断与底层 collection omission
  分别标记，不静默把两者合并；
- `core/src/unified_exec/process_manager.rs`：completed 与 yielded 共享 output
  collection metadata，并由 `write_stdin` 返回后续增量。

## 判断与限制

评估批量读取时，应同时观察原始字节收集和模型 Token 截断，比较完成、yield 和轮询时返回的
字段。调用次数与每次输出只用于解释差异。主要标准是质量超过对照组，或质量不下降且总 Token
更少。不能靠固定调用次数、为某个 Query 编写流程或放宽沙箱获得优势。
实现与取舍见[命令执行映射](library_exec_codex_source_mapping.md)。

V4 Flash 直连运行同时更换了模型和协议，且在 T03 前混入项目指令。只可用于计量与污染诊断，
不能作为干净的调用次数基线。详见[计量纠正](codex_paper_copilot_agent_gap_investigation.md)
和[上下文污染复核](../../eval/experiments/codex-vs-pc-v4flash/experiment.md)。
