# Paper Copilot 工具系统 v2 计划

2026-07-30 的设计计划。历史实现见[工具系统 v2 历史实现与阶段记录](tool_system_v2_implementation_history.md)，Query 1 验证见[工具系统 v2 Query 1 页面证据验证结果](tool_system_v2_query1_page_evidence_results.md)。

## 1. 目标与边界

目标是让 Agent 用少量、可组合的原语完成论文研究，同时由 Runtime 持有安全、缓存、
证据、恢复和完成性不变量。

固定原则：

1. Agent 编排研究步骤，工具只执行一次明确动作。
2. PDF 和页级产物是证据基础；摘要、模型文本、搜索命中和 embedding 不是原文真源。
3. 正常文字层 PDF 默认走全文 TXT、确定性搜索和页级读取，不以向量 RAG 为前置条件。
4. Skill 指导工作流，但不承担授权、安全或完成性校验。
5. session、job 和 trace 保持 append-only，并分别承担模型历史、运行状态和审计职责。
6. Agent 基础设施先映射固定 Codex 源码，再做必要的论文领域适配。
7. 一次只实施并验收一个 bounded slice。

不在 v2 当前范围内：

- OCR、云端论文库、第二模型审稿；
- PostgreSQL、向量数据库或强制 embedding；
- 用模型判断引用是否语义蕴含自然语言 claim；
- benchmark 专用作者、标题、方法、答案或关键词；
- SwiftUI 重写 Python Core；
- 在冻结评测通过前删除旧实现。

## 6. 页面证据 slice

### 6.1 已完成目标

把页面读取和证据登记收回 Runtime，减少模型协调工具协议的负担。论文专用最终引用
校验后来因 Codex 默认不存在该机制而撤下。

候选目标表面：

| 能力 | 候选处理 |
|---|---|
| `paper_set` 模型工具 | 删除 |
| `paper read/search` | 仅作为占据整个命令的 `library_exec` broker，按需生成或命中缓存并返回页文本 |
| `inspect_page` | 保留，负责视觉页面读取 |
| authorized inventory | 本 slice 固定为 Runtime preflight 论文预算；cache 仍由模型按需生成 |
| 页级证据 | 文本使用权威命令与模型可见输出；`inspect_page` 继续登记视觉页事实 |
| 完成性与引用 | 默认不拦截；可解析引用转成可点击论文页链接 |

这会删除工具入口，不会删除底层能力：

- 删除 `paper_set` 不等于删除集合、stale、coverage 和恢复；
- `paper read/search` 只允许直接命令，不允许管道、循环、命令链或命令替换；
- `library_exec` 只读取授权的逻辑 library/cache 根，不开放宿主任意路径；
- evidence ledger 不保存完整正文、图片、PDF 或宿主绝对路径。

### 6.2 已确认决策

`runtime_research_evidence_codex_source_mapping.md` 已按严格 Codex 方向修订：

1. 文本命令、模型可见输出和完整会话历史；
2. Query 1 inventory 等于 Runtime preflight 成功登记的授权论文集合；
3. 旧 `paper_set` 事件可重放但不再产生 citation-grade evidence；
4. `library_exec` 仅接受窄化的 `paper read/search` 直接命令；
5. 通用 Stop hook 默认关闭，Paper Copilot 不配置论文专用 handler。

Query 2–4 的范围约束继续由冻结用户消息和同一 conversation 的历史表达，不再维护
产品特定的结构化排除状态。

该映射检查的固定 Codex source ref 为：
`61a44880a85d2fd0d8770908dea5733495e571c8`。Codex 已提供可选 Stop hook 的
block-and-continue 结构，但没有 PDF 页证据、论文集合或 Markdown 论文引用校验；
当前只保留页面证据与安全链接这一最小领域适配。

### 6.3 实现范围

预计修改：

- `src/paper_copilot/agents/loop.py`
- `src/paper_copilot/agents/paper_copilot.py`
- `src/paper_copilot/agents/library_exec_tool.py`
- `src/paper_copilot/agents/inspect_page_tool.py`
- `src/paper_copilot/agents/paper_set_tool.py`
- 新增 `src/paper_copilot/agents/read_page_tool.py`
- 新增 `src/paper_copilot/agents/research_evidence.py`
- research Skill、工具注册、相关设计和状态文档

预计不修改：

- SwiftUI、API transport、MCP 和数据库 schema；
- PDF cache 文件格式、模型配置和依赖；
- trace lifecycle 语义；
- 旧实现删除范围。

## 7. 页面证据 Definition of Done

以下为当前实现条件；此前冻结 Query 1 的通过结果属于已撤下的结束拦截版本：

- 模型工具表面不再包含 `paper_set`；
- `library_exec` 只接受直接的 `paper read/search`，拒绝复合使用；
- 文本读取只通过 `library_exec`，命令与实际返回输出进入权威 trace 和会话历史；
- 只有成功返回给模型的 `inspect_page` 产生结构化视觉页证据事实；
- session/recovery 可确定性重建 active set 和 evidence ledger；
- 没有 Stop handler 时，任何模型 `end_turn` 都直接结束；
- 合法完整引用 `[<64-lowercase-hex>:page[<positive-int>]]` 转成可点击页码链接；
- 未知或格式错误的引用保持原样，不触发自动重答；
- `heuristic_v3_unvalidated` 明确不冒充引用校验；
- 不新增 LLM call site、依赖、网络、OCR、embedding 或固定逐篇模型调用；
- session `tool_use` 与 trace `tool_call.started` 的 call ID 集合保持一致。

按照仓库规则，设计修订、代码实施、定向验证和冻结 Query 1 重跑分别属于明确步骤。
未获当前步骤授权时不提前进入下一步。

## 8. Slice 7 冻结评测

按[多论文盲测协议](codex_multi_thesis_blind_experiment_protocol.md)执行。该阶段要求同一配置至少重复三次，报告中位数、最差结果及全部失败或不可核验项，并执行经确认的消融。运行结果见[2026-07-30 记录](multi_thesis_blind_run_2026_07_30_results.md)。

Slice 7 通过后，另行确认 Slice 8，才可删除旧工具和只服务旧流程的实现。

后续根因分析见[同模型 Agent 差距研究](codex_paper_copilot_agent_gap_investigation.md)。
