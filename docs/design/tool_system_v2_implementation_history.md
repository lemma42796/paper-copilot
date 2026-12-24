# 工具系统 v2 历史实现与阶段记录

## 2. 当前实现

当前模型可见工具表面已切换为：

| 工具 | 当前职责 | 状态 |
|---|---|---|
| `library_exec` | 在授权论文库和只读缓存上批量搜索、读取带页边界文本 | 已实施 |
| `inspect_page` | 检查一张明确 PDF 页面或区域 | 已实施 |
| `library_edit` | 执行授权论文库中的用户可见写操作 | 已实施 |

Runtime preflight 只建立授权论文 inventory；`library_exec` 通过窄化 `paper read/search`
命令按模型当前任务所需自动生成和读取 cache。模型只读取命令返回的页文本，实际命令输出
随完整会话历史保留，不再使用模型可见的文本页面专用工具。

旧 `read_paper`、`paper_search`、query/compare/related、专用方案编排工具、
`library_files` 和 `notes_patch` 已从模型工具表面移除。

以上为 v2 阶段的工具表面。当前接口见[研究工具与页面证据](../architecture/research_agent_tools_and_page_evidence.md)。

## 3. 已完成阶段

| Slice | 结果 | 详细依据 |
|---|---|---|
| 0 计划冻结 | 已完成 | 本计划与 Git 历史 |
| 1 内容寻址 TXT 缓存 | 已完成 | 14 篇、1169 页首次生成 4.211 秒；二次 14/14 命中 83 ms |
| 2 `library_exec` | 已完成 | `library_exec_codex_source_mapping.md` |
| 3 论文研究 Skill | 已完成 | `agent_infrastructure_codex_source_mapping.md` |
| 4 `inspect_page` | 已完成 | `agent_infrastructure_codex_source_mapping.md` |
| 5 `paper_set` | 历史兼容，不再模型可见 | `paper_set_codex_source_mapping.md` |
| 6 公开工具切换 | 已切换为按能力暴露的统一 registry；当前最多五工具；快速测试 45/45 通过 | `agent_infrastructure_codex_source_mapping.md` |
| 7 冻结评测 | 三套目标系统单次四轮均完成并形成工作评分；独立复核已取消，结果仅作诊断输入 | [运行记录](multi_thesis_blind_run_2026_07_30_results.md) |
| 8 删除旧实现 | 未开始 | 仅在 Slice 7 通过并获确认后执行 |

已完成的底层能力包括：

- 以 PDF SHA-256、提取器版本和参数标识跨会话缓存；
- 固定逻辑 workspace、过滤环境、无网络 sandbox、deadline 和输出预算；
- 缓存 preflight、原子发布、revision 和并发去重；
- Skill catalog 常驻，正文由 `load_skill` 首次按需注入，compaction 保留已加载版本；
- `inspect_page` 的模型能力检查和页级渲染；
- `paper_set` 的 append-only 事件、集合快照、stale 检查和恢复；
- session tool call 与 lifecycle trace 的 call ID 对齐。

## 5. 已撤下的持续排除工具

曾为运行冻结 Query 2 增加最小 `update_research_scope`。Codex 四轮基线没有发生
`constraint_memory_failure`，Paper Copilot 实跑又确认模型可能不调用该工具，因此它
不是由基线失败支持的有效改造，现已从工具表面、Runtime 恢复和上下文注入中删除。
历史 session 事件保持 append-only，仅作为原始实验记录。
