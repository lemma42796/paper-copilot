# 模型配置与上下文

## 上下文

- `agents/context/` 按稳定 section 构建模型可见 World State。一个 context window 首次
  注入 `full`，后续 turn 和工具 batch 只在状态变化时追加 RFC 7386 merge patch；
  session 同步持久化 full/patch，恢复时从最后 full 顺序应用 patch 重建 baseline。
- 当前 section 包含论文授权摘要、模型、静态预算、模型可见工具和 Skill catalog；
  逐论文 inventory 不再进入 World State。费用、deadline、授权与工具策略仍由 Runtime
  强制；World State 不是授权边界。
- Compaction 删除旧窗口中的 World State fragment，并在 replacement history 与 session
  中重新建立 full baseline。
- 窗口预算、压缩阈值、客户端显示和 World State 的实现依据见
  [上下文窗口与状态映射](../design/context_window_codex_source_mapping.md)。

## 模型与协议

- 一次任务使用客户端选择的同一模型，不做模型分层。
- 主 Agent 和回答修复不设置客户端 `max_tokens`；有界专用调用可按契约设置。
- OpenAI-compatible endpoint 必须支持所选 Thinking 与流式协议，不能静默退化。
- Python Core 直接使用 [Chat Completions](../../src/paper_copilot/agents/llm_client.py)。
  Codex 实验中的适配器负责将 Responses 转为 Chat Completions，产品无需反向引入 Responses。
  2026-07-30 对当时直连端点的请求返回 HTTP 404，该结果只适用于当次配置。

更换默认模型与新增调用点的条件见 [AGENTS.md](../../AGENTS.md)。
