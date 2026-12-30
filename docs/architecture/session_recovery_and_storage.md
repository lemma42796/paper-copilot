# 会话恢复与数据存储

## 会话与恢复

| 记录 | 职责 |
|---|---|
| session | 模型历史、工具调用和恢复上下文 |
| job | 调度、attempt、审批、客户端事件和最终结果 |
| trace | rollout 诊断；不决定 job 或 session 状态 |

一个 conversation 拥有一个长生命周期 session；job 只记录一个用户 turn 的调度和结果，
attempt 只记录该 turn 的一次执行。客户端断线不终止任务；服务重启后遗留的
queued/running job 转为 interrupted。Resume 在同一 job/turn 下创建新 attempt，继续
同一 session，不复制 conversation history。每个 attempt 在 session 中追加
`turn_started`，并以 `turn_completed` 或带 turn/job/attempt 标识的 `turn_aborted`
结束。后续新 turn 只使用已完成 turn；当前 job 的重试可使用该 turn 已持久化的部分历史。
同一 conversation 同时只运行一个 turn。

继续旧会话时，新 session 在 turn 边界前追加一次 `recovery_base`，保留原来的
`paper-copilot-<job>-attempt-<n>` 记录。此后不再复制完整历史。研究质量统计按 turn 读取
FinalOutput、LLMCall 和页面证据。每个 attempt 的诊断记录独立，Reducer 只消费完整事件前缀，
并校验顺序与引用。

客户端优先通过 SSE 接收事件，断线后按同一游标增量轮询。App 重启只恢复显示，不自动重跑任务。

### 恢复策略的源码依据

Codex `fe01054a28fa4bd04716d9ceadb410f2443a50ce` 中，`core/src/session/mod.rs` 的
`record_conversation_items` 同步追加历史和 rollout，`session/turn.rs` 的
`run_hooks_and_record_inputs` 记录用户输入。`session/turn_context.rs` 和 `tasks/regular.rs`
将单轮配置与会话分离，`context/turn_aborted.rs` 追加中断标记。Paper Copilot 在
[任务恢复](../../src/paper_copilot/chat/jobs.py)时区分重试与新问题，避免未完成的研究污染新请求。

## 数据位置

用户授权目录保存原始 PDF 和用户文档。应用数据默认位于
`~/.paper-copilot/`：

```text
papers/<conversation_id>/session.jsonl
papers/<standalone_session_id>/session.jsonl
jobs/<job_id>/{job.json,events.jsonl,attempts/<n>/{manifest.json,trace.jsonl,state.json,payloads/}}
cache/<pdf_sha256>/<extractor_fingerprint>/revisions/<revision_id>/{layout.txt,formulas.jsonl,manifest.json}
stress-tests/<run_id>/{run.json,summary.json,samples.json}
```

macOS 客户端拥有的 Formula OCR 可选组件不位于 `~/.paper-copilot/`，而位于：

```text
~/Library/Application Support/Paper Copilot/optional-components/formula-ocr/
  {active.json,downloads/,artifacts/,versions/<version>/}
```

论文目录本身是论文清单的唯一事实源。Core 不保存论文结构化字段、全文索引、向量索引或
embeddings。客户端启动后的首次完整 inventory 扫描成功时，删除没有任何现存 PDF 哈希
对应的孤立缓存；扫描失败时不删除。受控 `paper read/search` 读取每次先重新计算当前 PDF 的
SHA-256，再命中或生成对应缓存。

安装、复用、签名和原子激活见[公式 OCR 可选组件](../design/formula_ocr_optional_component.md)。

PDF 的 `paper_id = SHA1(PDF bytes)[:12]`，移动或重命名不改变 ID。它与 conversation session ID
分属不同命名空间。模型凭据由 macOS 客户端保存在权限受限的 Application Support 中，
经 Runtime 环境变量传入，不进入论文库、session 或 trace。

## 客户端压测

客户端压测是 macOS 设置中的本地诊断入口。它只在 Swift 进程内确定性生成 job 事件、回答
文本和公式，并复用现有事件归约、conversation timeline 与完成报告渲染路径；不调用
`PaperCopilotAPI`、Python Runtime、模型或凭据存储。运行期间禁止提交真实任务，结果只写入
`stress-tests/<run_id>/`：`run.json` 在回放前立即保存预设和零模型边界，`samples.json` 在
运行中按检查点原子更新 CPU、常驻内存与主 actor 采样间隔，`summary.json` 在正常结束时
保存完整性哈希和聚合指标。诊断会话不写入正常 `jobs/` 或 session 历史。

已通过 3,278 条、10,000 条和 500 公式的长流验收。范围不含 50,000 条耐久、停止或强退恢复、
重复长跑，也不能据此断言真实模型长期运行无内存泄漏。
