# Runtime 页面证据与最终输出合同 Codex 源码映射

依据 Codex `fe01054a28fa4bd04716d9ceadb410f2443a50ce`。早期方案中的逐篇登记和最终引用拦截
已撤下，验证结果见[历史 Query 1 记录](tool_system_v2_query1_page_evidence_results.md)。

## Codex 源码依据

| 需求 | Codex source | Codex 机制 | 结论 |
|---|---|---|---|
| 工具尝试审计 | `core/src/tools/registry.rs::dispatch_any_with_terminal_outcome`、`tool_dispatch_trace.rs` | dispatch 前启动 trace，early failure 记录 failed | 沿用调用开始和失败终态 |
| 原始请求持久化 | `core/src/stream_events_utils.rs::handle_output_item_done`、`session/mod.rs::record_conversation_items` | 执行前保存 call，结果继续追加历史 | 沿用 |
| 参数失败反馈 | `tools/handlers/mod.rs::parse_arguments`、`tools/parallel.rs::failure_response` | 失败 output 保留 call ID，模型可修正重试 | 沿用 |
| 工具成功后处理 | `tools/registry.rs` PostToolUse 路径 | 受信任生命周期处理后再把结果交回模型 | 区分文本历史和带来源的页面观察 |
| 完成前阻断 | `session/turn.rs::run_turn`、`hook_runtime.rs::run_turn_stop_hooks`、`hooks/src/events/stop.rs` | Stop hook 可选；没有 handler 就不阻断 | 通用 loop 保留默认关闭的 Stop hook，产品默认不配置 |
| 页级论文证据 | 固定 Codex ref 无 PDF cache/page artifact 对象 | 无对应机制 | 文本保留原始工具历史，视觉与 OCR 记录来源 |
| 论文集合 coverage | 固定 Codex ref 无论文集合语义 | 无对应机制 | 不增加结束拦截 |
| 跨轮次论文排除 | 固定 Codex ref 依赖同一 session 历史，没有论文范围工具 | 无基线失败 | 不增加产品特定工具，使用 conversation history |
| Markdown 引用展示 | `tui/src/markdown_render.rs` | 标准 Markdown 链接由目标地址解析和展示 | 使用安全应用链接，显示论文标题和页码 |

## 证据写入与恢复

1. `library_exec` 返回实际命令输出，受控的[论文读取命令](library_exec_codex_source_mapping.md)
   不把搜索命中或文字页自动登记成已观察页面。审计时结合命令和模型可见历史。
2. [Agent 循环](../../src/paper_copilot/agents/loop.py)持久化成功的工具结果后调用
   `on_tool_result_persisted`。仅当可信 trace 属性含 `page_evidence` 时，
   [证据处理器](../../src/paper_copilot/agents/research_evidence.py)才校验并追加
   `research_evidence.page_observed`。按调用 ID 去重，恢复按原 session 事件重放。
3. `inspect_page` 和公式识别分别产生 `pdf_page_render`、`pdf_formula_ocr`。
   事件绑定 PDF、物理页、产物哈希以及适用的裁剪区域和渲染哈希，不保存原图、正文或宿主绝对路径。
   旧 `cached_text_page` 类型仍可读取。页面观察不能证明结论正确或已覆盖全部论文。

若结果和观察事件之间发生中断，恢复不补造观察。历史 [paper_set](legacy_paper_set_codex_source_mapping.md)
登记不折算成页面证据。跨轮排除条件由会话历史表达。基线未出现约束记忆失败，实跑又发现模型可能
跳过 `update_research_scope`，因此撤下该工具，旧事件只作历史记录。

## 结束条件与引用

`agents/loop.py` 的可选 Stop hook 接收 `stop_hook_active` 和 `last_assistant_message`。
只有 handler 明确阻断并给出原因时才继续。产品默认不配置论文专用 handler，
不按引用数量、样式或论文覆盖率触发重答。

Runtime 在研究清单中为论文提供 `citation_base`。模型直接生成 Markdown 链接，例如
`[《论文题目》第 4 页](paper-copilot://open?ref=324a2128&page=4)`。
Runtime 不改写答案，另在结果中提供 `citation_targets`，把 ref 映射到授权逻辑路径。
macOS 只通过该映射打开 PDF，并检查授权目录、扩展名、文件和页码。
无效链接不触发打开操作，也不影响回答。

历史 quality 字段只用于兼容。撤下专用引用解析后，不从观察页数推算引用覆盖率。
