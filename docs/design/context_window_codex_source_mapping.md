# 上下文窗口与 World State 的 Codex 源码映射

## 窗口预算

依据 Codex `61a44880a85d2fd0d8770908dea5733495e571c8`。运行参数见
[LLM 客户端](../../src/paper_copilot/agents/llm_client.py)。

| 需求 | Codex source ref | Codex 现有机制 | Paper Copilot 采用方式 |
|---|---|---|---|
| 原始模型窗口 | `codex-rs/models-manager/models.json` | 默认模型配置 `context_window: 272000` | `MODEL_CONTEXT_WINDOW_TOKENS = 272_000` |
| 有效窗口 | `core/src/session/turn_context.rs` | `context_window × effective_context_window_percent`；默认 95% | `272000 × 95% = 258400`，作为工作窗口和硬门槛 |
| 自动压缩 | `protocol/src/openai_models.rs` | 未显式配置时为原始窗口的 90% | `272000 × 90% = 244800`，在下一次模型调用前按估算值触发压缩 |
| 窗口使用量 | `protocol/src/protocol.rs`、`tui/src/token_usage.rs` | 使用最近调用的 `total_tokens`；百分比计算从分子和分母均扣除 12K baseline | 聊天 job 返回主 Agent 最近调用的原始 `total_tokens` 和 258.4K 有效窗口；客户端仅在百分比计算中从分子和分母扣除 12K |

Codex 在采样后根据实际 token 使用量决定是否开始新的上下文窗口；Paper Copilot 现有 loop
在下一次模型调用前依据估算值压缩。后者保留，以免把超出 provider 上限的请求发出；数值和
显示公式与 Codex 对齐。

压缩目标为 80K，近期完整历史预算为 40K。同一 conversation 的后续问题复用 session。
窗口用量取最近一次模型调用，费用和 attempt 状态按[会话恢复规则](../architecture/session_recovery_and_storage.md)处理。

## World State 与恢复

Codex `fe01054a28fa4bd04716d9ceadb410f2443a50ce` 提供以下依据。

- `core/src/context/world_state/mod.rs` 的 `WorldStateSnapshot::merge_patch_from` 按稳定
  section ID 计算 RFC 7386 差异。`core/src/session/world_state.rs` 的
  `build_world_state_for_step` 从同一个 step 构造模型状态。
- `record_step_world_state_if_changed` 让模型和持久化记录共用同一对快照。
  `record_context_updates_and_set_reference_context_item` 为没有基线的旧会话建立完整状态。
- `replace_compacted_history` 在压缩后重建完整基线。

[WorldStateEngine](../../src/paper_copilot/agents/context/world_state.py) 从最后一次完整状态
依次应用补丁。session 保存 `mode/state/rendered`，恢复时沿用当时呈现给模型的内容。
压缩后的替换历史已含完整状态，持久化基线不会再次注入模型。
