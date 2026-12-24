# `library_exec` Codex 源码映射

状态：Codex 权限申请、审批、sandbox override 与进程生命周期语义已移植；已有 Homebrew、
缺少 Poppler 的恢复路径已在 Xcode 开发 App 中真实验证，Homebrew 缺失路径与分发包待验证
日期：2026-08-10
Codex source ref：`8cabf5a6cf103cebe338d46346e43e3201e64f41`
Codex worktree：`/Users/a123/Documents/agent学习/codex`，审计时无本地修改

## 1. 目的

本文按仓库的 Codex-first 原则，逐项核对 Paper Copilot `library_exec` 与固定 Codex
源码。分类只有三种：

- **直接采用**：Codex 已有对应机制，Paper Copilot 保持其结构和语义；
- **必要适配**：Codex 有基础机制，但论文库授权边界要求收窄；
- **Codex 缺失**：固定 source ref 中没有论文领域对应能力，才允许增加最小专用设计。

未列入本文的自定义机制不得进入 Slice 2。

## 2. 源码映射

| 需求 | Codex source | Codex 机制 | Paper Copilot 分类 | 结论 |
|---|---|---|---|---|
| 工具输入 | `core/src/tools/handlers/shell_spec.rs`、`unified_exec.rs` | 必填 `cmd`；可选 `workdir`、`shell`、`tty`、`yield_time_ms`、`max_output_tokens` 和权限参数 | 直接采用 + 必要适配 | 保留 `cmd/yield_time_ms/max_output_tokens`，增加硬 `timeout_ms` 与 Codex 同名 sandbox 权限参数；仍不开放 `workdir`、shell 或 PTY |
| 命令解析 | `unified_exec.rs::get_command` | 由选定 shell 将 `cmd` 解析为实际 argv；登录 shell 由配置控制 | 直接采用 + 必要适配 | 使用固定非登录 zsh 生成实际 argv，不允许模型选择 shell |
| cwd | `unified_exec/exec_command.rs` | 相对 `workdir` 基于 environment cwd 解析，并验证本机路径约定 | 必要适配 | 不接受模型提供 cwd；默认与附加 sandbox 权限使用论文逻辑 workspace，`require_escalated` 使用固定系统临时目录，避免从 cwd 暴露论文库链接 |
| 环境变量 | `core/src/exec_env.rs`、`unified_exec/process_manager.rs` | 通过 `ShellEnvironmentPolicy` 构造环境，再叠加非交互执行变量 | 直接采用 + 必要适配 | 引入窄化环境策略；不继承用户凭据，并采用 Codex 的 `NO_COLOR`、`TERM`、locale 和 pager 语义 |
| sandbox 选择 | `sandboxing/src/manager.rs` | `SandboxManager` 根据文件系统、网络策略和平台选择 sandbox，再把声明式权限转换为平台命令 | 直接采用 | handler 不直接拥有安全规则；先构造声明式策略，再由 macOS renderer 生成 Seatbelt 命令 |
| macOS sandbox | `sandboxing/src/seatbelt.rs` | 基础策略 + readable roots + writable roots + network policy，最终包装 `/usr/bin/sandbox-exec` | 直接采用 + 必要适配 | readable roots 为 library/cache；writable root 仅 scratch；网络 restricted |
| 权限审批 | `exec_policy.rs`、`tools/orchestrator.rs`、`tools/handlers/mod.rs` | compound command、cwd、sandbox permissions 和 additional permissions 共同进入审批；sandbox 拒绝后只经新的受控申请升级 | 直接采用 + 必要适配 | 支持 `use_default`、`with_additional_permissions`、`require_escalated`；审批绑定精确 command/cwd/permissions/input hash，默认拒绝不会静默升级 |
| 特殊命令拦截 | `unified_exec/exec_command.rs` 中的 `intercept_apply_patch` | 命令解析后、通用进程启动前，把一个窄化命令交给专用 handler | 直接采用 + Codex 缺失 | `paper read/search` 采用相同拦截位置和失败语义，仅接受占据整个 `cmd` 的直接命令；复合使用明确拒绝，缓存操作由专用 broker 内部完成 |
| 进程生命周期 | `unified_exec/process_manager.rs` | 分配 process id、启动、yield、取消、退出 watcher、并发上限和持续进程存储 | 必要适配 | Slice 2 仅实现一次性有界进程、取消和进程组终止；不实现 PTY、yield session 或 `write_stdin` |
| 执行时限 | `tools/runtimes/shell.rs`、`unified_exec/process_manager.rs` | request 携带 expiration/cancellation；长进程可 yield 后继续 | 必要适配 | 因不提供持续进程，`timeout_ms` 作为硬 deadline，超时终止整个进程组 |
| 原始输出上限 | `unified_exec/head_tail_buffer.rs` | 固定容量保存 head 和 tail，丢弃中间内容并记录 omitted bytes | 直接采用 | 替换当前只保留开头的 stdout/stderr capture，采用对称 head-tail 和明确 omission marker |
| 模型输出预算 | `tools/context.rs::ExecCommandToolOutput` | 使用 token budget 和模型 truncation policy，而不是字符预算 | 直接采用 | 删除 `max_output_chars`，改为 `max_output_tokens` |
| 返回结构 | `tools/context.rs::ExecCommandToolOutput::code_mode_result` | `output`、`exit_code`、`wall_time_seconds`，持续进程时另有 `session_id` 和 `chunk_id` | 直接采用 + 必要适配 | 返回 `output`、`exit_code`、`wall_time_seconds` 和截断元数据；不返回 session 字段 |
| trace/hook | `unified_exec.rs`、`unified_exec/exec_command.rs` | pre/post tool payload 保存实际 command 和 response；审批 identity 使用 canonical command、cwd 和权限 | 直接采用 + 必要适配 | 完整输入/输出进入现有权威 trace；稳定 identity 放在 trace，不作为模型输出协议 |
| PDF 缓存 | Codex source ref 中无论文 TXT 内容寻址缓存 | 无对应领域机制 | Codex 缺失 | 复用 Slice 1 `PdfTextCache`，只增加 `status/ensure/page` 窄化 broker |
| 受控外部命令供应 | `core/src/exec_env.rs`、`sandboxing/src/seatbelt.rs`、`scripts/codex_package/{README.md,rg,dotslash.py,ripgrep.py}` | Codex 构造受控 PATH；package builder 从固定 DotSlash manifest 下载官方 ripgrep 发布包，命中缓存前校验 archive size 和 SHA-256，并只提取目标平台 `rg` | 直接采用 + 必要适配 | `.app` 使用同一 Codex source ref 的 ripgrep 15.2.0 macOS ARM64 artifact、size/SHA-256 和缓存语义；PATH 仅增加 Runtime 控制的调用级 `bin/`。cache、`library_exec` 和 `inspect_page` 共用 Poppler resolver，按 runtime PATH、应用 bundle `bin/`、固定 Homebrew 前缀解析；Seatbelt 只放行已解析命令的精确 Mach-O 闭包 |
| CPU/file-size `ulimit` | Codex unified exec 未发现对应通用限制；`process-hardening` 只关闭 core dump | Codex 缺失 | Codex 缺失 | 用户已明确确认作为 Paper Copilot 一次性论文命令的额外资源边界保留 |

## 3. 当前实现复核

### 3.1 可以保留

- `LibraryExecInput.cmd`；
- 固定非登录 shell；
- 固定论文授权根；
- macOS Seatbelt、无网络和仅 scratch 可写；
- deadline 后终止进程组；
- `paper read/search` 作为窄化内部 broker；
- Runtime 控制的 `rg`/`pdfinfo` 调用级命令目录；`pdftotext` 只由缓存生成器内部调用，
  不再暴露给模型命令环境；
- tool input/result 写入现有 session 和 trace。

### 3.2 已按 Codex 回改

1. `max_output_chars` 改为 `max_output_tokens`；
2. stdout/stderr 首部截断改为聚合 head-tail buffer，并带 omitted-bytes marker；
3. 返回结构对齐 Codex 的 `output`、`exit_code`、`wall_time_seconds`，不再自定义
   `completed/failed` 状态作为主要协议；
4. `command_ref` 和 sandbox identity 移入权威 trace，不作为模型工具返回字段；
5. 把 handler 内手写安全规则拆成声明式 filesystem/network policy 和 macOS renderer；
6. `paper read/search` 在命令完成 shell resolution 后拦截，参照 `intercept_apply_patch`，
   只接受占据整个命令的直接调用；复合使用明确拒绝，不在入口处用独立解析路径抢先执行；
7. 环境策略补齐 Codex 的非交互输出约束。
8. 补齐 Codex restricted platform defaults 中用于获取 cwd 的根目录项读取规则；
9. 默认 PATH 只链接 Runtime 已解析的命令；Homebrew 存在时把 `brew` 脚本和其只读 prefix
   加入受控命令视图，Poppler 安装后在同一 conversation 动态补入
   `pdfinfo/pdftotext/pdftoppm`，无需重建环境。
10. cache、命令 sandbox 和页渲染统一使用同一 Poppler resolver，避免“命令可用但
    cache 报缺失”的分裂判断。

### 3.3 用户已确认的必要适配

- 不开放 Codex 的 `workdir`、模型可选 shell、login shell、PTY 和远程 environment；
- Slice 2 不实现 `yield_time_ms`、持续 session 和 `write_stdin`；该历史限制已由 E3
  conversation 级环境取代；
- 默认 sandbox 不变；附加路径/网络与 sandbox 外执行均为单次精确审批。sandbox 外命令的
  cwd、PATH 和 TMPDIR 不暴露 conversation workspace。sandbox 失败只返回
  可审计提示，模型必须带权限和理由发起新调用，不自动放行；
- `administrator_privileges` 只与 `require_escalated` 同时使用。Runtime 生成只响应真实
  `/usr/bin/sudo -A -v` 认证父进程的 `SUDO_ASKPASS` helper，由 macOS 隐藏输入框把密码
  直接交给 `sudo`，不进入模型可见 I/O；
- 保留 Paper Copilot 专用 `paper read/search` broker；
- Slice 2 保留一次性命令的硬 `timeout_ms`；E3 改为 bounded `yield_time_ms`，整体
  deadline 继续由 Agent/job Runtime 强制；
- 当前额外 CPU/file-size `limit` wrapper 是 Codex unified exec 中没有的设计，作为
  明确的 Paper Copilot 专用资源边界保留。
- `rg` 作为受控 Runtime 依赖随 `.app` 分发，供应方式直接采用 Codex package builder
  的固定官方 artifact、archive size/SHA-256 校验和临时缓存。该 artifact 自包含
  PCRE2，并携带 ripgrep 与 PCRE2 许可证。Poppler 不随 `.app` 分发，只解析用户安装后
  的固定 Homebrew `pdfinfo`/`pdftotext`。

上述差异已于 2026-07-27 获得用户确认。Runtime 手工验收与 `.app` 打包验收均已通过；
Slice 2 完成，不自动开始其他 v2 slice。

## 4. E3：conversation 级 Unified Library Environment

固定 Codex 源码 `fe01054a28fa4bd04716d9ceadb410f2443a50ce` 的后续映射：

- `core/src/tools/handlers/unified_exec/exec_command.rs`：exec 分配 process ID，解析
  yield/output budget，并把仍存活进程交给 session 级 manager；
- `core/src/unified_exec/process_manager.rs::exec_command`：进程在初始 yield 前进入
  store，返回增量输出、chunk ID、可选 process/session ID 和 exit code；
- `process_manager.rs::write_stdin`：同一 process 的交互串行化，非空输入写入、空输入
  轮询，退出后从 store 移除；
- `core/src/tools/handlers/unified_exec/write_stdin.rs`：模型使用 `session_id` 继续原命令，
  不重新执行权限或 pre-tool 流程。

Paper Copilot 的必要适配：

- `LibraryEnvironment` 位于 conversation session 目录，固定 `workspace/`、只读
  `library/`/`cache/`、持久 `scratch/` 和受控 `bin/`；
- process manager 使用不透明 UUID session ID，stdout/stderr 合并为按 interaction
  drain 的 bounded chunk；每次返回独立 chunk ID；
- `library_exec` 公开 `cmd/yield_time_ms/max_output_tokens`；
  `library_write_stdin` 公开 `session_id/chars/yield_time_ms/max_output_tokens`；
- 用户中断或删除 conversation 时终止全部进程组；
- 不开放 PTY、login shell 或 shell/workdir 选择；网络或权限只可通过新的精确审批参数申请；
- 受控 Python 留给 E4，不在本 slice 扩大 PATH。

## 5. Codex 式跨论文批量研究视图

固定 Codex 源码与原生运行证据表明，低工具调用数不只来自 shell 语法：

- `core/src/tools/handlers/shell_spec.rs::create_shell_command_tool` 提供通用命令入口；
- `core/src/tools/handlers/shell/shell_command.rs::to_exec_params` 把模型命令映射到同一
  执行环境；
- 原生论文运行在平坦 cwd 中直接枚举 PDF，并用一次 Python 批处理覆盖多篇论文。

Codex 没有 Paper Copilot 的论文授权、内容寻址 cache 和应用内引用契约，因此不能原样
开放任意本地 Python 或把原始 PDF 复制到平坦目录。最小产品适配为：

- Runtime 为本次已准备论文生成内容寻址、不可变的 JSONL manifest；
- Runtime 启动阶段只写授权 PDF inventory，不执行 cache ensure；模型确定需要某篇论文后，
  使用占据整个命令的 `paper read <pdf> <page>` / `paper search <pdf> <query>` 自动
  按需生成内容寻址 `layout.txt`；
- 模型通过 `research-manifests/current.jsonl` 按需发现当前 manifest，并在同一环境中
  使用短文本路径；
- `python3` 仅作为既有受控 `python` 的命令别名，不增加解释器、第三方包、网络或写权限；
- Skill 对多论文任务优先建议有明确标签的批量发现，但不强制固定搜索顺序。

这保留了 Paper Copilot 的确定性普通正文（prose）搜索缓存、物理页定位和引用边界，
同时避免首次对话批量生成所有论文缓存。`layout.txt` 只对符合条件的损坏非正文行记录弱
定位提示，不建立公式 OCR 写入槽。只有任务确实需要公式级准确性且缓存文本不足时才调用
OCR；模型接受候选后，Runtime 在新 revision 的 `formulas.jsonl` 中保存独立 overlay，
保持 `layout.txt` 不变，原子发布 `current`，并自动删除同一缓存键的旧 revision。该机制
仍不能单独保证复杂表格
或二维布局的语义保真。原始 PDF 和必要的视觉或结构化复核边界见
`poppler_packaging_assessment.md`。是否实际降低工具调用和
token，仍需在同一冻结问题集上做受控评测；本实现本身不把预期收益记为已验证结论。

调用次数与输出带宽的实验分析见[library_exec 工具调用粒度诊断](library_exec_tool_call_granularity_diagnosis.md)。
