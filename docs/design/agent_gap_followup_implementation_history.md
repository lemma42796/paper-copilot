# Agent 差距研究后续工程实施记录

## 13. 后续工程 Slice E1：Conversation-owned Session

用户已在根因研究完成后确认开始工程改造。E1 只消除 conversation/session 生命周期
差异，不与 Prompt、工具、World State、Exec、provider 协议或 Skill 生命周期改造混合。
第 8–12 节描述的是固定基线 `e79f64e...` 的历史事实，不因本节实现而回写。

固定 Codex 源码依据：

- `core/src/session/mod.rs::record_conversation_items` 在同一 `Session` 中同时追加模型
  history、持久 rollout 和 raw item 事件；
- `core/src/session/turn.rs::run_hooks_and_record_inputs` 将真实用户输入直接记录到该
  session；
- `core/src/session/turn_context.rs::TurnContext` 将单 turn 配置与长生命周期 history
  分离；
- `core/src/tasks/regular.rs` 让一次 task/turn 在相同 session 上执行，attempt/retry
  不产生新的 conversation；
- `core/src/context/turn_aborted.rs` 以模型可见追加标记表达中断，不改写既有历史。

Paper Copilot 的领域适配：

```text
conversation_id
└── papers/<conversation_id>/session.jsonl
    ├── turn_started(job T01, attempt 1)
    ├── T01 conversation items
    ├── turn_completed
    ├── turn_started(job T02, attempt 1)
    └── ...

job
└── attempts/<n>/ observability bundle
```

- job 仍负责排队、审批、中断、客户端事件和最终结果，但不再拥有模型 session；
- 同一 conversation 同时只运行一个 turn，保证 append-only 顺序；
- completed turn 和当前重试 turn 进入恢复 history；其他 aborted/incomplete turn 保留
  在 session 中但不进入新的不同 turn；
- 同一 job resume 使用相同 turn ID 和 session，只创建新的 attempt trace；
- 旧 `paper-copilot-<job>-attempt-<n>` session 保持不变。首次继续旧 conversation
  时，新 conversation session 在 turn 边界之前追加一个 `recovery_base`，后续不再复制
  完整 history；
- research quality 从共享 session 按 turn 读取 FinalOutput、LLMCall 和页面证据，避免
  把前轮计数累计到当前 run。

这里有一个用户已确认的产品域差异：Codex 可把 interrupted marker 和部分历史继续暴露
给后续 turn；Paper Copilot 对“另起的新 job/turn”排除从未完成的旧 turn，避免失败研究
污染新请求，但对同一 job 的 resume 保留其部分历史和 aborted tool result。

E1 不改变：

- PDF 授权根、Seatbelt、网络和写入策略；
- `library_exec` / `inspect_page` / `library_edit` 工具协议；
- Prompt、`research-papers` v10、cache index 和页码引用格式；
- Chat Completions provider、模型、token 预算和 compaction 算法。

## 14. 后续工程 Slice E2：World State 与 Context Engine

E2 只消除重复 Runtime 文本与不可恢复 baseline 的上下文差异，不改工具执行器、工具
协议、provider wire 或按需 Skill 生命周期。

固定 Codex 源码依据：

- `core/src/context/world_state/mod.rs::WorldState` 以稳定 section ID 生成 snapshot，
  `WorldStateSnapshot::merge_patch_from` 使用 RFC 7386 patch；
- `core/src/session/world_state.rs::build_world_state_for_step` 从同一个 step view 构造
  模型可见状态；
- `core/src/session/mod.rs::record_step_world_state_if_changed` 从同一对 snapshot 同时
  生成模型 diff 与持久 patch；
- `record_context_updates_and_set_reference_context_item` 在缺少 reference baseline 时
  注入 full，steady-state 只注入 diff；
- `replace_compacted_history` 在新 context window 后持久化 full baseline。

Paper Copilot 领域适配：

- `agents/context/world_state.py` 实现 root-object snapshot、RFC 7386 create/apply、
  full/patch render 和 session baseline reconstruction；
- section 为 authorization、paper library、cache inventory、model、budgets、tools 和
  skill catalog；
- `world_state` 作为 append-only session entry 持久化 `mode/state/rendered`，恢复 history
  使用当时实际给模型的 rendered fragment；
- 首次进入旧 session 若没有 world-state baseline，追加 full；之后只有真实变化才追加
  patch；
- 每次工具 batch 不再重复完整 Runtime 文本。已用费用不进入动态 patch，预算、deadline
  和权限仍由 Runtime 强制；
- compaction replacement history 注入 full，并在 compaction entry 后追加新的 full
  baseline；该持久 full 标记为非重复模型项，因为 replacement history 已含同一
  fragment。

E2 不改变：

- `library_exec`、`inspect_page`、`library_edit` 的 schema、dispatch、sandbox 或输出；
- Chat Completions provider、模型和 token 阈值；
- research Skill 的自动加载策略；本 slice 只把其当前 metadata/body 纳入 World State，
  按需 catalog/load 留给后续 Skill lifecycle slice；
- PDF 引用链接和 macOS 授权校验。

## 15. 后续工程 Slice E3：Unified Library Environment

E3 将 `library_exec` 从 call-local 临时目录改为 conversation 级持久执行环境，并增加
Codex 式 process store、yield 和 stdin/poll 工具。

固定 Codex 源码依据：

- `tools/handlers/unified_exec/exec_command.rs` 负责模型参数、环境选择和 process ID；
- `unified_exec/process_manager.rs::exec_command` 在初始 yield 前保存存活进程，并返回
  chunk ID、可选 process ID 与 exit code；
- `process_manager.rs::write_stdin` 对同一 process 串行交互、drain 增量输出并在退出后
  移除；
- `tools/handlers/unified_exec/write_stdin.rs` 把空输入作为 poll，非空输入作为原进程
  transport。

领域适配：

- session 目录下的 `library-environment/` 保存 fixed workspace 与 persistent scratch；
- `library/`、`cache/` 和受控命令仍由同一 Seatbelt profile 限制，无网络和权限升级；
- Python `subprocess.Popen` 加 reader thread 使 process store 不绑定单个 asyncio loop，
  因而可跨 chat attempt/turn 使用；
- 模型新增 `library_write_stdin`；completed 和 yielded 调用共享
  `output/exit_code/wall_time_seconds/session_id/chunk_id` 输出；
- Agent 取消和 conversation 删除终止环境内全部 process group。

E3 不包含 PTY、任意 shell/workdir、受控 Python、provider Responses 或 Skill 按需加载。

## 16. 工程 Slice E4–E7 实施与边界记录

以下四个 slice 已按用户授权顺序实施，均以固定 Codex 源码
`fe01054a28fa4bd04716d9ceadb410f2443a50ce` 为结构真源。2026-07-30 快速测试
45/45 通过，macOS Debug 构建成功；尚未运行完整测试集、有效的真实 provider 工具轮
smoke 或当前实现启用 Skill 的成对模型评测。曾对 DeepSeek 直连 endpoint 误启用
Responses 的请求只得到 404，用于确认 E6 边界，不构成 provider 能力验证。

### E4 Controlled Python

- 参考 unified exec 的单一 runtime/sandbox 路径，不建立 Python 旁路；
- Paper Copilot 将当前解释器注册为固定命令，沿用 LibraryEnvironment process store；
- Seatbelt 只增加标准库读取，并显式拒绝 purelib/platlib；`PYTHONNOUSERSITE` 与
  `PYTHONDONTWRITEBYTECODE` 固定开启；
- library/cache 只读、scratch 可写、网络拒绝和输出上限保持不变。

### E5 Tool Registry

- 参考 `core/src/tools/registry.rs` 与
  `core/src/tools/spec_plan.rs::build_model_visible_specs_and_registry`；
- `RegisteredTool` 同时拥有 definition、handler 与 exposure predicate；
- 同一 registry 生成模型 schema、解析调用并执行，隐藏旧工具无法绕过公开表面；
- exposure 由 PDF library、持久执行环境和模型 input modality 决定。

### E6 Provider 路径：不实施

- Codex CLI 原生只走 Responses，实验 adapter 的职责是把 Codex 请求转换为 DeepSeek
  Chat Completions；
- Paper Copilot 已原生调用 DeepSeek Chat Completions，不需要反向增加 Responses
  transport；
- 2026-07-30 的最小 smoke 也确认直连 provider 的 `/responses` 返回 HTTP 404；
- PC 侧曾加入的 Responses payload/SSE、wire selector 和 provider-item session
  持久化已全部清理。H6 若需复核，只在隔离实验 harness 中控制 adapter 差异。

### E7 Skill Registry / On-demand Loading

- 参考 `core-skills/src/loader.rs`、`core-skills/src/injection.rs` 与 Skill metadata；
- World State 只发布可信 catalog metadata，不再在每个新 job 自动注入正文；
- `load_skill` 首次返回 conversation 固定版本正文，同时追加
  `agent.skill.loaded` lifecycle event；相同版本后续只返回 metadata；
- compaction replacement history 保留已加载 Skill fragment，但不制造第二次加载；
- Skill 不扩大 registry、sandbox、网络、路径、安装或写入授权。
