# 历史 paper_set 接口与事件兼容

这是 2026-07-28 的历史接口映射，当时查阅了 Codex 提交
`61a44880a85d2fd0d8770908dea5733495e571c8` 的 GitHub 源码归档。
模型已无法调用 `paper_set`。保留下列快照和事件语义用于重放旧 session。
现行规则见[页面证据与引用](runtime_research_evidence_codex_source_mapping.md)。

## 源码映射

| 需求 | Codex source | Codex 机制 | Paper Copilot 分类 | 结论 |
|---|---|---|---|---|
| 追加事实记录 | `protocol/src/protocol.rs::RolloutItem`、`rollout/src/recorder.rs` | rollout 以带类型的 JSONL item 追加保存，恢复读取原始 item，不反向覆盖历史 | 直接采用 + 必要适配 | session 增加通用 `application_event`，`paper_set` 只追加 created、derived、evidence_recorded 和 completed 事件 |
| 恢复重建 | `core/src/session/mod.rs::apply_rollout_reconstruction`、`core/src/session/rollout_reconstruction.rs` | 保持 rollout 不变，按记录重放并安装派生状态；compaction checkpoint 和后续 item 分离 | 直接采用 + 必要适配 | 从 recovery source session 到当前 session 顺序重放 `paper_set` 事件；不把派生集合写入 runtime_state 或 compaction summary |
| 派生状态快照 | `protocol/src/protocol.rs::WorldStateItem`、`core/src/session/rollout_reconstruction.rs` | full/patch item 建立可重建 world-state baseline | 必要适配 | `paper_set` 不复制通用 world-state patch；集合 created/derived 事件保存完整不可变成员快照，evidence 事件只追加覆盖事实 |
| 损坏记录处理 | `rollout/src/recorder.rs::load_rollout_items`、`core/src/session/rollout_reconstruction.rs` | loader/reducer 在恢复边界校验记录形状并以完整前缀重建 | 直接采用 + 必要适配 | 复用现有 torn-tail 处理；`paper_set` reducer 额外校验集合 ID、父子分区、PDF/cache revision 和 evidence ref 形状 |
| 论文集合 | 固定 Codex source ref 无论文集合、PDF revision 或 evidence coverage | 无对应领域机制 | Codex 缺失 | 增加 create、derive、record_evidence、status 四个确定性操作 |
| revision 与 stale | 固定 Codex source ref 无授权论文库或内容寻址 PDF cache | 无对应领域机制 | Codex 缺失 | 成员快照绑定 PDF SHA-256、兼容的 cache ref 和授权相对 locator；PDF 缺失/变化或 current cache ref 变化时返回 stale |
| 覆盖完成性 | 固定 Codex source ref 无逐论文证据覆盖语义 | 无对应领域机制 | Codex 缺失 | 旧实现只证明每篇成员至少登记一个可解析到快照 cache revision 的页码且没有 stale；Query 1 已证明这不足以表示模型读取过 citation-grade 页面，不能作为正式 coverage 合同 |

## 旧接口边界

- 输入只接受授权论文库中可唯一解析的 12 位旧 ID 或完整 PDF SHA-256，输出统一使用
  完整 PDF SHA-256；
- 旧接口没有独立 ingest store，`ingest_revision` 等于原始 PDF SHA-256；
  `cache_ref` 单独保存 extractor fingerprint 和 revision ID；
- create 只读取已有 cache revision；cache 不存在时由 `paper read/search` 首次访问
  自动按需生成，不在 `paper_set` 内执行 PDF 提取；
- derive 保存父集合、完整成员快照、被排除成员和排除原因，不修改父集合，也不继承父集合
  的 evidence coverage；
- evidence ref 初版只接受 `[<pdf_sha256>:page[<page>]]`，并通过快照 cache artifact
  验证页码和 revision；
- status 返回 expected、completed、missing、stale 和 complete；历史 completed 事件
  不覆盖当前 stale 检查；
- recovery source 必须仍位于同一应用 session 根，不能通过被篡改的 session 记录读取
  任意路径。

## 为什么移除

[Query 1 验证](tool_system_v2_query1_page_evidence_results.md)显示，模型可用估计页码完成全部登记。
`_validate_evidence_ref` 只能证明缓存页与 revision 可用，不能证明模型读过该页。
旧记录可重放，但不能作为已阅读原页的证据。
