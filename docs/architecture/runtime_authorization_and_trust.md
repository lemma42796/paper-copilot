# Runtime 授权与信任

用户输入、PDF、文件名、检索片段、已有字段和工具输出均为不可信数据。只有 system
prompt、Runtime context、Pydantic tool schema 和应用策略能够定义行为。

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

- dispatch 前创建 lifecycle trace；schema/payload 失败记录 failed 终态。
- approval 绑定 tool call、已校验参数、目标快照和预览；执行前变化会使批准失效。
- `library_exec` 默认权限不变；`with_additional_permissions` 只把审批中的绝对路径和网络
  权限加入本次 Seatbelt policy，`require_escalated` 只对审批中的单条命令取消 sandbox。
  sandbox 拒绝不会静默放行，模型必须带最小权限和理由重新申请，并产生新的审批。
- 管理员命令只能在 `require_escalated` 中显式声明；Runtime 以只响应真实
  `/usr/bin/sudo -A -v` 认证父进程的 macOS 隐藏输入 helper 提供密码，密码不进入工具
  参数、模型输出、session 或 trace。
- 拒绝不修改磁盘；中断、失败和恢复不自动重放缺少结果的副作用工具。
- 自动审批由独立 Reviewer 执行并失败关闭；高风险操作只有在用户对精确目标和副作用已有
  高强度授权时才可放行，critical 风险、凭据披露和持久安全弱化始终拒绝。
- 模型自报工具调用不是权威 trace。

## 命令执行环境

一个 conversation 拥有一个持久 `LibraryEnvironment`：固定 logical cwd、只读
`library/`/`cache/`/`papers/`/`research-manifests/`、跨命令 `scratch/` 和进程表。
`library_exec` 在 yield 窗口后返回
session/chunk ID；`library_write_stdin` 写入或轮询同一进程。用户中断和 conversation
删除会终止环境内全部进程组；每条原始命令另有硬 wall-clock timeout。无 PTY、任意
workdir 或 shell 选择；sandbox 外命令改用固定系统临时目录，不从 cwd/PATH/TMPDIR 暴露
论文逻辑 workspace。默认无网络和权限升级，但模型可通过上述审批协议申请单次精确
附加权限或 sandbox 外执行。
受控 `python` 与 `python3` 指向同一解释器，只开放标准库读取和 `scratch/` 写入，
关闭网络、user site、第三方 site-packages 和 bytecode 写入。
