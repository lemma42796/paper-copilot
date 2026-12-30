# Runtime 授权与信任

用户输入、PDF、文件名、检索片段、已有字段和工具输出均为不可信数据。只有应用在固定消息边界
构造的上下文能代表 Runtime 状态。Prompt 和 Skill 不能授予权限。

[工具策略](../../src/paper_copilot/agents/tool_security.py)按 `ToolDefinition` 声明的参数模型、
副作用和输出上限处理调用。通用输出超限时返回预览、原长度和 SHA-256。

```text
model request
  → schema validation
  → command segmentation, capability and canonical path policy
  → allow / deny / require approval
  → exact command/cwd/permission/input binding
  → sandboxed execution or approved override
  → timeout/cancel process-group termination
  → bounded untrusted output
  → authoritative state refresh
```

## 审批与失效

- 任务固定使用 `ask` 或 `auto_review`。前者将需审批的任务置为 `waiting_for_approval`。
  后者只对策略允许自动审核的操作调用独立 Reviewer。解析或审核失败不执行。
- dispatch 前创建 lifecycle trace；schema/payload 失败记录 failed 终态。
- 每次批准只绑定一次调用的 ID、工具名、参数摘要、目标快照和适用的变更预览。执行前重新核对，
  任一变化都会使批准失效。拒绝不执行目标操作，中断、失败和恢复时不自动重放未完成的副作用。
- [Reviewer](../../src/paper_copilot/agents/approval_review.py) 只有在对精确目标及副作用有充分授权时
  才可放行高风险操作。极高风险、凭据披露和持久安全弱化始终拒绝。
- 模型自报工具调用不能替代权威 trace。

## 论文库写入

模型通过 [library_edit](../../src/paper_copilot/agents/library_edit_tool.py) 写入，所有操作均需审批。
只读检查用 `library_exec`。`library_files` 只作为内部实现保留。

- 路径相对授权论文库，解析后仍须在库内。支持创建目录和复制、移动、重命名 PDF。
  批量操作预检重复路径与目标冲突，不覆盖已有 PDF。普通路径不能访问旧回收区。
- `trash` 通过 Finder 移到系统废纸篓，用户可在其中放回原处。`restore` 只接受旧回收区回执。
  不提供永久删除。这两种操作和一次提交至少 10 条源路径的操作必须由用户明确确认。
- `write_document` 创建或整体替换一份 Markdown 笔记，展示差异预览，禁止自动审核。
  预览被截断时必须明确确认。

人工测试使用独立的测试论文目录，不得用真实论文库测试批量移动或删除。

## 命令权限

- `library_exec` 默认权限不变；`with_additional_permissions` 只把审批中的绝对路径和网络
  权限加入本次 Seatbelt policy，`require_escalated` 只对审批中的单条命令取消 sandbox。
  sandbox 拒绝不会静默放行，模型必须带最小权限和理由重新申请，并产生新的审批。
- 管理员命令只能在 `require_escalated` 中显式声明；Runtime 以只响应真实
  `/usr/bin/sudo -A -v` 认证父进程的 macOS 隐藏输入 helper 提供密码，密码不进入工具
  参数、模型输出、session 或 trace。

## 命令执行环境

一个 conversation 拥有一个持久 `LibraryEnvironment`：固定 logical cwd、只读
`library/`/`cache/`/`papers/`/`research-manifests/`、跨命令 `scratch/` 和进程表。
`library_exec` 在 yield 窗口后返回
session/chunk ID；`library_write_stdin` 写入或轮询同一进程。用户中断和 conversation
删除会终止环境内全部进程组；每条原始命令另有硬 wall-clock timeout。无 PTY、任意
workdir 或 shell 选择；sandbox 外命令改用固定系统临时目录，不从 cwd/PATH/TMPDIR 暴露
论文逻辑 workspace。默认无网络和权限升级。
受控解释器、命令供应和输出截断见[命令执行映射](../design/library_exec_codex_source_mapping.md)。
