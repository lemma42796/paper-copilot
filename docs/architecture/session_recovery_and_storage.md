# 会话恢复与数据存储

| 真源 | 职责 |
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

旧 session 通过 append-only 兼容路径迁移，不改写原记录。每个 attempt 有独立
observability bundle；Reducer 只消费完整事件前缀并校验顺序与引用。恢复和迁移细节见
[会话恢复实施记录](../design/agent_gap_followup_implementation_history.md)。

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
对应的孤立缓存；扫描失败时不删除。受控 `page/search` 读取每次先重新计算当前 PDF 的
SHA-256，再命中或生成对应缓存。

Formula OCR 是独立、签名且内容寻址校验的可选组件。主客户端和主 Python Runtime 不包含
PaddlePaddle、PaddleOCR、PaddleX、OpenCV 或公式模型权重；模型悬浮提示和本地状态检查
不得联网。只有用户在设置中点击下载后，macOS 客户端才读取固定 HTTPS manifest。manifest
分别声明 Helper Runtime 与公式权重的 archive、安装目录树 SHA-256 和大小。安装器优先复用
哈希匹配且签名有效的已安装 Runtime、自有下载/解包缓存，以及哈希匹配的 PaddleX 官方模型
缓存；只下载缺失产物。任意 Python 环境中的零散依赖不得拼装为可信 Runtime。全部校验通过后
才原子激活 `active.json`。Runtime 工具调用本身禁止下载，只执行当前 `active.json` 指向且位于
上述 macOS 可选组件根内的 helper。

客户端压测是 macOS 设置中的本地诊断入口。它只在 Swift 进程内确定性生成 job 事件、回答
文本和公式，并复用现有事件归约、conversation timeline 与完成报告渲染路径；不调用
`PaperCopilotAPI`、Python Runtime、模型或凭据存储。运行期间禁止提交真实任务，结果只写入
`stress-tests/<run_id>/`：`run.json` 在回放前立即保存预设和零模型边界，`samples.json` 在
运行中按检查点原子更新 CPU、常驻内存与主 actor 采样间隔，`summary.json` 在正常结束时
保存完整性哈希和聚合指标。诊断会话不写入正常 `jobs/` 或 session 历史。覆盖规模见[长流性能验收范围](../design/macos_streaming_performance_validation_scope.md)。

PDF 的 `paper_id = SHA1(PDF bytes)[:12]`，移动或重命名不改变 ID；它与 chat
conversation session ID 是不同命名空间。模型凭据由 macOS 客户端保存在权限受限的
Application Support 中，经 Runtime 环境变量传入，不进入论文库、session 或 trace。

客户端优先通过 SSE 接收 job 事件，断线后按同一游标增量轮询。App 重启只恢复显示，
不自动重跑任务。
