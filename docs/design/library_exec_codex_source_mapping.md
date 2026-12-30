# `library_exec` Codex 源码映射

依据 Codex `8cabf5a6cf103cebe338d46346e43e3201e64f41`。本页解释[命令工具](../../src/paper_copilot/agents/library_exec_tool.py)
如何适配论文库。权限与审批见[Runtime 授权与信任](../architecture/runtime_authorization_and_trust.md)。

## 源码映射

| 需求 | Codex source | Codex 机制 | Paper Copilot 分类 | 结论 |
|---|---|---|---|---|
| 工具输入 | `core/src/tools/handlers/shell_spec.rs`、`unified_exec.rs` | 必填 `cmd`；可选 `workdir`、`shell`、`tty`、`yield_time_ms`、`max_output_tokens` 和权限参数 | 直接采用 + 必要适配 | 保留 `cmd/yield_time_ms/max_output_tokens`，增加硬 `timeout_ms` 与 Codex 同名 sandbox 权限参数；仍不开放 `workdir`、shell 或 PTY |
| 命令解析 | `unified_exec.rs::get_command` | 由选定 shell 将 `cmd` 解析为实际 argv；登录 shell 由配置控制 | 直接采用 + 必要适配 | 使用固定非登录 zsh 生成实际 argv，不允许模型选择 shell |
| cwd | `unified_exec/exec_command.rs` | 相对 `workdir` 基于 environment cwd 解析，并验证本机路径约定 | 必要适配 | 不接受模型提供 cwd；默认与附加 sandbox 权限使用论文逻辑 workspace，`require_escalated` 使用固定系统临时目录，避免从 cwd 暴露论文库链接 |
| 环境变量 | `core/src/exec_env.rs`、`unified_exec/process_manager.rs` | 通过 `ShellEnvironmentPolicy` 构造环境，再叠加非交互执行变量 | 直接采用 + 必要适配 | 引入窄化环境策略；不继承用户凭据，并采用 Codex 的 `NO_COLOR`、`TERM`、locale 和 pager 语义 |
| sandbox 选择 | `sandboxing/src/manager.rs` | `SandboxManager` 根据文件系统、网络策略和平台选择 sandbox，再把声明式权限转换为平台命令 | 直接采用 | handler 不直接拥有安全规则；先构造声明式策略，再由 macOS renderer 生成 Seatbelt 命令 |
| macOS sandbox | `sandboxing/src/seatbelt.rs` | 基础策略 + readable roots + writable roots + network policy，最终包装 `/usr/bin/sandbox-exec` | 直接采用 + 必要适配 | 默认读写范围由[授权策略](../architecture/runtime_authorization_and_trust.md)限定 |
| 权限审批 | `exec_policy.rs`、`tools/orchestrator.rs`、`tools/handlers/mod.rs` | compound command、cwd、sandbox permissions 和 additional permissions 共同进入审批；sandbox 拒绝后只经新的受控申请升级 | 直接采用 + 必要适配 | 支持 `use_default`、`with_additional_permissions`、`require_escalated`；审批绑定精确 command/cwd/permissions/input hash，默认拒绝不会静默升级 |
| 特殊命令拦截 | `unified_exec/exec_command.rs` 中的 `intercept_apply_patch` | 命令解析后、通用进程启动前，把一个窄化命令交给专用 handler | 直接采用 + Codex 缺失 | `paper read/search` 采用相同拦截位置和失败语义，仅接受占据整个 `cmd` 的直接命令；复合使用明确拒绝，缓存操作由专用 broker 内部完成 |
| 进程生命周期 | `unified_exec/process_manager.rs` | 分配 process id、启动、yield、取消、退出 watcher、并发上限和持续进程存储 | 必要适配 | 持久执行环境支持 yield、轮询和写入 stdin，不提供 PTY |
| 执行时限 | `tools/runtimes/shell.rs`、`unified_exec/process_manager.rs` | request 携带 expiration/cancellation；长进程可 yield 后继续 | 必要适配 | `yield_time_ms` 只控制本次等待，`timeout_ms` 限制原始进程总时长，超时终止进程组 |
| 原始输出上限 | `unified_exec/head_tail_buffer.rs` | 固定容量保存 head 和 tail，丢弃中间内容并记录 omitted bytes | 直接采用 | 合并 stdout/stderr，保留首尾并标明省略字节数 |
| 模型输出预算 | `tools/context.rs::ExecCommandToolOutput` | 使用 token budget 和模型 truncation policy，而不是字符预算 | 直接采用 | 按 `max_output_tokens` 和 Runtime 上限截断，与原始字节省略分开记录 |
| 返回结构 | `tools/context.rs::ExecCommandToolOutput::code_mode_result` | `output`、`exit_code`、`wall_time_seconds`，持续进程时另有 `session_id` 和 `chunk_id` | 直接采用 + 必要适配 | 按文本分节返回输出、耗时、退出或超时状态、chunk ID、原始 token 估算，未退出时附带 session ID |
| trace/hook | `unified_exec.rs`、`unified_exec/exec_command.rs` | pre/post tool payload 保存实际 command 和 response；审批 identity 使用 canonical command、cwd 和权限 | 直接采用 + 必要适配 | 实际命令与结果进入会话历史，命令解析和 sandbox 标识进入 trace |
| PDF 缓存 | Codex source ref 中无论文 TXT 内容寻址缓存 | 无对应领域机制 | Codex 缺失 | 通过专用命令调用 `PdfTextCache`，不让模型操作缓存键和 revision |
| 受控外部命令供应 | `core/src/exec_env.rs`、`sandboxing/src/seatbelt.rs`、`scripts/codex_package/{README.md,rg,dotslash.py,ripgrep.py}` | Codex 构造受控 PATH；package builder 从固定 DotSlash manifest 下载官方 ripgrep 发布包，命中缓存前校验 archive size 和 SHA-256，并只提取目标平台 `rg` | 直接采用 + 必要适配 | `.app` 使用同一 Codex source ref 的 ripgrep 15.2.0 macOS ARM64 artifact、size/SHA-256 和缓存语义；PATH 仅增加 Runtime 控制的调用级 `bin/`。cache、`library_exec` 和 `inspect_page` 共用 Poppler resolver，按 runtime PATH、应用 bundle `bin/`、固定 Homebrew 前缀解析；Seatbelt 只放行已解析命令的精确 Mach-O 闭包 |
| CPU/file-size `ulimit` | Codex unified exec 未发现对应通用限制；`process-hardening` 只关闭 core dump | Codex 缺失 | Codex 缺失 | 用户已明确确认作为 Paper Copilot 论文命令的额外资源边界保留 |

## 命令供应与 Python

受控 PATH 只链接已解析的命令。Homebrew 存在时加入 `brew` 和其只读前缀。
`pdfinfo`、`pdftotext`、`pdftoppm` 安装后可在同一会话中重新解析。
[打包评估](poppler_packaging_assessment.md)记录了为何不随应用分发 Poppler。
随应用分发的 `rg` 自含 PCRE2，并携带对应许可证。

`python` 和 `python3` 指向同一受控解释器，沿用统一进程和沙箱机制。
Seatbelt 允许标准库读取并拒绝 purelib/platlib，环境固定设置 `PYTHONNOUSERSITE`
和 `PYTHONDONTWRITEBYTECODE`。不设置独立的 Python 执行通道。

## 持久进程与交互

进程管理依据 Codex `fe01054a28fa4bd04716d9ceadb410f2443a50ce`。

- `core/src/tools/handlers/unified_exec/exec_command.rs`：exec 分配 process ID，解析
  yield/output budget，并把仍存活进程交给 session 级 manager；
- `core/src/unified_exec/process_manager.rs::exec_command`：进程在初始 yield 前进入
  store，返回增量输出、chunk ID、可选 process/session ID 和 exit code；
- `process_manager.rs::write_stdin`：同一 process 的交互串行化，非空输入写入、空输入
  轮询，退出后从 store 移除；
- `core/src/tools/handlers/unified_exec/write_stdin.rs`：模型使用 `session_id` 继续原命令，
  不重新执行权限或 pre-tool 流程。

Paper Copilot 在 session 目录下的 `library-environment/` 保留工作区和 scratch。
`subprocess.Popen` 与独立读取线程让进程跨 attempt 和 turn 使用，不绑定单个 asyncio loop。
`library_write_stdin` 使用不透明 session ID 与原进程交互，空输入表示轮询，每次返回增量输出和新 chunk ID。
不重复申请原命令权限。中断与删除会话的清理规则见[命令执行环境](../architecture/runtime_authorization_and_trust.md)。

## 跨论文读取与按需缓存

源码与运行记录中支持跨论文批量读取的机制如下。

- `core/src/tools/handlers/shell_spec.rs::create_shell_command_tool` 提供通用命令入口；
- `core/src/tools/handlers/shell/shell_command.rs::to_exec_params` 把模型命令映射到同一
  执行环境；
- 原生论文运行在平坦 cwd 中直接枚举 PDF，并用一次 Python 批处理覆盖多篇论文。

Codex 没有 Paper Copilot 的论文授权、内容寻址 cache 和应用内引用契约，因此不能原样
开放任意本地 Python 或把原始 PDF 复制到平坦目录。以下约束适用于论文读取命令。

- Runtime 启动时建立不可变的授权 PDF 清单，包含物理页数、论文标识和引用入口。
  模型按需读取 `research-manifests/current.jsonl`，无需在每轮上下文中重复整份清单。
- `paper read <relative-pdf> <page>` 和 `paper search <relative-pdf> <query>` 必须独占整条命令。
  只能访问授权根内的相对 PDF 路径，不允许管道、循环、命令链、命令替换或额外权限。
- 读取时检查当前 PDF，按需命中或生成内容寻址的 `layout.txt`。读取一页或在单篇里搜索，
  页码越界、文件缺失和超时均明确返回失败。模型无需管理缓存生成与版本切换。
  公式内容见[公式 OCR 工具与缓存契约](formula_ocr_tool_cache_contract.md)。
- 多篇发现和整理可使用同一环境的通用命令或受控 Python。Skill 建议为批量结果标明来源，
  不固定研究顺序，也不保证减少调用。证据见[工具调用粒度诊断](library_exec_tool_call_granularity_diagnosis.md)。
