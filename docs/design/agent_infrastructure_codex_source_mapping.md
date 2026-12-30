# 工具注册、Skill 和页面渲染的 Codex 源码映射

依据 Codex `fe01054a28fa4bd04716d9ceadb410f2443a50ce`。当前工具和启用条件以
[研究工具架构](../architecture/research_agent_tools_and_page_evidence.md)为准。
相关机制见[命令执行](library_exec_codex_source_mapping.md)和[页面证据](runtime_research_evidence_codex_source_mapping.md)。

## 源码映射

| 需求 | Codex source | 采用方式 | Paper Copilot 边界 |
|---|---|---|---|
| Skill 格式与加载 | `core-skills/src/loader.rs`、`skills/src/model.rs` | 直接采用标准 `SKILL.md` 和完整正文加载 | 只加载内建可信 Skill，不扫描或执行用户 Skill |
| Skill 注入 | `core-skills/src/injection.rs`、`skill_instructions.rs` | catalog + 按需 contextual fragment | world state 只放 metadata；`load_skill` 首次返回正文，compaction 保留已加载版本 |
| Skill 身份与审计 | `EnvironmentSkillMetadata`、`PathUri`、Skill analytics | 必要适配 | 使用固定 resource URI；trace 保存名称、正文版本和 SHA-256，不暴露宿主路径 |
| Skill 权限 | Codex Skill injection 不修改 registry 或 sandbox | 直接采用 | Skill 只指导工作流，不能授权命令、路径、网络、安装或写入 |
| 图像能力 | `protocol/src/openai_models.rs::InputModality` | 直接采用 | 调用前检查 `image`；纯文本模型不做文本回退 |
| 图像工具结果 | `core/src/tools/handlers/view_image.rs` | 直接采用结构、适配 Chat Completions transport | data URL 只进当前模型上下文，不写 session、日志或 trace |
| 文件授权 | `view_image.rs` 的 cwd 与 sandbox 读取 | 必要收窄 | 模型不传任意路径；只接受授权 PDF 身份和单页 |
| PDF 页面渲染 | 固定 Codex ref 无对应能力 | 最小领域适配 | 使用 Poppler 渲染一页或归一化 region，绑定 PDF/render SHA-256 |
| 模型可见工具 | `core/src/tools/spec_plan.rs::build_model_visible_specs_and_registry` | 直接采用 spec 与内部 registry 分离 | 由注册表和能力条件共同决定公开名称，隐藏工具不能通过别名调用 |
| Dispatch | `core/src/tools/router.rs`、`registry.rs` | 直接采用未注册名称显式失败语义 | Runtime 在 schema 解析和执行前拒绝未公开名称 |
| Schema/执行绑定 | `registry.rs::CoreToolRuntime`、`ToolExecutor` | 沿用结构 | `ToolDefinition` 声明名称、参数模型、副作用和输出上限，执行器在注册时绑定 |
| 审批绑定 | `tools/runtimes/shell.rs`、`tools/sandboxing.rs` | 直接采用规范化请求与执行策略绑定 | 绑定 call ID、input hash、目标快照和预览；`library_edit` 是用户可见写入口 |
| 工具输出信任 | shell sandbox、bounded output、tool-result boundary | 直接采用 | PDF、文件名、图片和命令输出均为有界不可信数据 |
| Loop 终止 | `core/src/session/turn.rs` 及 task loop | 直接采用无固定 turn count | 由 `end_turn`、预算、deadline、中断、确定性 guard 或失败收敛 |

## 实现取舍

- `RegisteredTool` 将定义、handler 和可用条件放在一起，同一份注册表负责生成 schema、解析和执行。
  早期的 `library_files`、`notes_patch` 和 [paper_set](legacy_paper_set_codex_source_mapping.md)
  不再直接向模型提供。保留兼容代码不代表允许调用。原计划要求[冻结评测](codex_multi_thesis_blind_experiment_protocol.md)通过并另获授权后才能删除旧实现。
- `load_skill` 首次加载时固定版本和正文，追加 `agent.skill.loaded` 事件。版本取自正文，
  SHA-256 标识实际内容。压缩保留已加载的片段，恢复不会伪造第二次加载。
- `inspect_page` 只渲染授权 PDF 的一个物理页或局部区域，限制像素、字节、时间和模型输入大小。
  兼容旧论文 ID，记录 PDF 和渲染结果的哈希。图像不进入持久历史。
- 循环不设固定轮数，读取历史 job 时丢弃旧 `max_turns` 字段。
