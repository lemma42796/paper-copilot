# library_exec 工具调用粒度诊断

## 运行证据

同一 `deepseek-v4-pro`、reasoning effort `max` 的既有 trace 显示：

- Codex CLI 共 19 次原生 function call，其中 2 次环境发现、17 次论文研究；
- Paper Copilot 禁用 Skill 的当前实现共 59 次 `library_exec`；
- Codex 每次工具输出平均 11142 字符，PC 平均 5035 字符；
- PC 总工具输出更多，但按“定位—局部读取—修正范围—再次读取”分散在更多轮次；
- PC 没有权限或协议失败，现有通用 shell、循环、管道和受控 Python
  已足以表达跨论文批处理；
- Codex 的较少调用同时伴随 UDA 误判和 T03 漏项，不能把最低调用数直接等同于更强
  Agent。

改动前 PC 存在两个具体容量差异：

1. `LibraryExecInput.max_output_tokens` 默认和硬上限均为 10000；
2. `LibraryEnvironment` 在模型侧 token 截断之前，先以 64000 bytes 的 head-tail
   buffer 收集原始输出。

最新 V4 Pro 运行中已有一次命令在第二层省略 88810 bytes。因此只修改 prompt 或仅提高
schema 上限都不能验证 Codex 式批量读取；底层收集和模型侧截断必须作为同一协议切片
处理。

## 固定 Codex 源码依据

固定源码 `fe01054a28fa4bd04716d9ceadb410f2443a50ce`：

- `core/src/tools/handlers/shell_spec.rs`：`exec_command` 与 `write_stdin` 暴露
  `max_output_tokens`，描述为较大请求可由 policy 限制，而不是在 schema 中固定
  10000 上限；
- `core/src/tools/context.rs::ExecCommandToolOutput::response_text`：模型可见结果按
  chunk、wall time、exit/session、original token count 和 output 组成稳定文本；
- `ExecCommandToolOutput::truncated_output`：token 截断与底层 collection omission
  分别标记，不静默把两者合并；
- `core/src/unified_exec/process_manager.rs`：completed 与 yielded 共享 output
  collection metadata，并由 `write_stdin` 返回后续增量。

## 当前工作区实现

目标是让同一模型获得与 Codex 等价的执行反馈和批量证据带宽，不追求固定调用次数。

实施范围：

1. 将 `library_exec` / `library_write_stdin` 的模型可见结果改为固定 Codex 的文本分节
   语义；结构化 sandbox identity、命令解析和授权信息继续只进入权威 trace；
2. 采用 Codex 的 `max_output_tokens` policy 形态，允许较大请求由 Runtime policy
   限制，不在 Pydantic schema 中把最大值固定为默认值；
3. 联动调整原始 output collection，使其容量与模型侧 token budget 一致，并继续
   暴露准确的 `original_token_count`、collection omitted bytes 和截断 marker；
4. 保留 PC 的必要领域边界：固定 logical cwd、默认只读 `library/cache/papers`、仅
   `scratch` 可写且无网络；任何扩大都绑定单次精确审批，无 PTY/login shell/任意 workdir；
5. 用简洁环境事实声明现有受控 Python 可用于批处理，不增加论文专用
   搜索、待办或 Query 模板。
6. 停止向 World State 预注入逐论文 `research_cache_index`；把准备完整性、PDF
   SHA-256、短文本别名和 `citation_base` 保存在内容寻址 manifest 中，并通过模型只读
   的 `research-manifests/current.jsonl` 稳定入口按需发现。
7. 去重基础 prompt、工具 description、参数 description 和 research Skill；各层分别
   负责结果约束、工具能力、参数语义和可选研究方法。

非目标：

- 不设置工具调用硬预算或强制一次读取多少篇论文；
- 不针对冻结四轮 Query、Gold claim 或论文名称编码工作流；
- 不修改模型、reasoning effort、Skill 加载生命周期、provider wire、底层 cache 格式
  或引用合同；Skill 正文只做职责去重和 manifest 入口迁移；
- 不以取消 sandbox 换取调用数；
- 不为冻结 Query 编码 system prompt 研究策略。

Definition of Done：

- completed、yielded 和 poll 的模型可见字段与固定 Codex 语义逐项映射；
- 大批量命令不会在模型侧 token policy 之前被未说明的 64 KB 上限静默截断；
- collection omission 与模型侧 token truncation 可在 trace 和模型反馈中区分；
- 默认授权、网络和写入边界不扩大；获批 override 的边界进入 trace 且只作用于一次调用；
- 状态区分源码实现、定向包装器验证、开发 App 真实 trace、分发包与全新安装；不把未运行
  的 Homebrew bootstrap 或发布安装标为完成。

评测主门槛为二选一：质量超过 Codex CLI，或在质量不下降时 total tokens 低于 Codex
CLI。工具调用数和平均输出/调用只作为机制诊断；单次运行不作显著性结论。

## 2026-08-01 direct CLI 诊断补充

独立的 `codex-deepseek CLI + deepseek-v4-flash/max` 四轮 run 保存在：

```text
/Users/a123/paper-copilot-eval-private/multi-thesis-v1/runs/codex-deepseek-cli-v4-flash/formal-single-20260731T163926Z/
```

该 run 的 native trace 只暴露 `exec_command`，共记录 144 次调用，其中绝大多数命令
使用 `pdftotext`；它不是对 Paper Copilot `library_exec` 的协议验证。相较历史
`deepseek-v4-pro` adapter run 的 19 个 native function call，当前 V4 Flash 采用了更
细粒度的 PDF 查询策略。两次运行同时改变了模型和 provider 路径，调用数差异只能作为
工具粒度诊断，不能作为某个实现切片的因果结论。

该 run 的原始 `run_metadata.json` 还暴露了一个计量问题：每个
`turn.completed.usage` 已经是会话累计值，汇总器却再次累加四轮。修正后 formal usage
为 10,617,376 total tokens、¥0.54661056；此前的 22,519,931 / ¥1.31295844 只能标为
错误汇总，不用于效率比较。当前文档不把这个修正冒充为 runner 代码修复。

metadata 虽保存了 research-papers Skill v16 的 SHA-256，native trace 没有显示
`load_skill` 或 Paper Copilot 论文工具的加载记录，因此本次 direct run 不能作为 Skill
v16 已实际加载的证据，也不能替代当前实现的成对消融。
