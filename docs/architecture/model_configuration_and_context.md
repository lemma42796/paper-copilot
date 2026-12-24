# 模型配置与上下文

- 所有 LLM 调用经过 `agents/llm_client.py`。
- `agents/context/` 按稳定 section 构建模型可见 World State。一个 context window 首次
  注入 `full`，后续 turn 和工具 batch 只在状态变化时追加 RFC 7386 merge patch；
  session 同步持久化 full/patch，恢复时从最后 full 顺序应用 patch 重建 baseline。
- 当前 section 包含论文授权摘要、模型、静态预算、模型可见工具和 Skill catalog；
  逐论文 inventory 不再进入 World State。费用、deadline、授权与工具策略仍由 Runtime
  强制；World State 不是授权边界。
- Compaction 删除旧窗口中的 World State fragment，并在 replacement history 与 session
  中重新建立 full baseline。
- 一次任务使用客户端选择的同一模型，不做模型分层。
- 主 Agent 和回答修复不设置客户端 `max_tokens`；有界专用调用可按契约设置。
- OpenAI-compatible endpoint 必须支持所选 Thinking 与流式协议，不能静默退化。
- 上下文预算、压缩阈值、UI 百分比和 `CompactionSummary` 遵循固定 Codex 语义；具体
  参数以代码和
  [context_window_codex_source_mapping.md](../design/context_window_codex_source_mapping.md)
  为准，原始 session 始终保持不变。
- 默认模型变更前必须运行 smoke eval；零回归只是必要条件，还需有质量、成本或延迟的
  可测量收益。
