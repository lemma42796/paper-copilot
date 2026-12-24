# 工具系统 v2 Query 1 页面证据验证结果

旧实现的冻结 Query 1 正常 `end_turn`，但页面证据合同未通过：

| 指标 | 结果 |
|---|---:|
| Preflight | 14/14 成功，0 失败，309 ms |
| 模型工具调用 | 113 |
| `library_exec` | 84 |
| `paper_set` | 29 |
| Lifecycle trace | 113 started / 99 completed / 14 failed |
| LLM 调用 | 23 |
| 总耗时 | 约 280 秒 |
| 费用 | 约 ¥0.161 |

关键失败：

- 14 次 `paper_set` 调用因 evidence ref 缺少外层 `[]` 失败后重试；
- 3 次 `library_exec` 非零退出；
- 没有调用 `paper read` 或 `inspect_page`；
- 模型以 approximate pages 使 `paper_set` 显示 14/14 complete；
- 最终 14 个引用均使用 8 位短 hash，不符合完整 SHA-256 合同；
- `heuristic_v1` 仍错误报告 evidence coverage 1.0；
- 与旧版 Query 1 的 103 次调用相比增加 10 次。

session 与 trace 的 113 个 started call ID 完全一致。此前将 99 个 completed 误认为全部
lifecycle 调用的结论已纠正，trace 修复不属于下一 slice。

权威产物：

- `/Users/a123/.paper-copilot/jobs/job-20260728T124406-7645b6c00e/attempts/1/trace.jsonl`
- `/Users/a123/.paper-copilot/papers/paper-copilot-job-20260728T124406-7645b6c00e-attempt-1/session.jsonl`
- `/Users/a123/.paper-copilot/papers/paper-copilot-job-20260728T124406-7645b6c00e-attempt-1/research-report.md`

最后一个路径以实际 job 目录为准；专项实验文档保存完整统计和纠正记录。

修订后的冻结 Query 1 已通过：

| 指标 | 结果 |
|---|---:|
| Runtime 论文准备 | 14/14 |
| 不同观察页面 | 46 |
| `library_exec` | 12 |
| `read_page` | 74 |
| 有效引用 | 28 |
| active-set 引用覆盖率 | 1.0 |
| LLM 调用 | 33 |
| 总耗时 | 209.5 秒 |
| 费用 | ¥0.19964604 |
