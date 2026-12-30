# 研究工具、缓存与页面证据

Agent 根据请求调用工具、收集证据并回答。模型结束回答、预算耗尽、超时、中断或失败会终止循环。
Runtime 处理重复调用、单次工具超时和任务总时限。

## 模型可见工具

[工具注册表](../../src/paper_copilot/agents/paper_copilot.py) 根据论文库、执行环境和模型能力决定可用工具。
World State 只列出可信 Skill 的元数据。内建的 [research-papers](../../src/paper_copilot/agents/skills/research-papers/SKILL.md)
指导论文研究，[formula-ocr](../../src/paper_copilot/agents/skills/formula-ocr/SKILL.md) 指导公式识别。

| 工具 | 用途与可用条件 |
|---|---|
| `load_skill` | 按需加载。同一会话同一版本只首次返回正文 |
| `library_exec` | 在授权环境运行有界命令，按需搜索或读取论文 |
| `library_write_stdin` | 有持久执行环境时，轮询或向尚未退出的命令写入数据 |
| `library_edit` | 执行需审批的论文库修改 |
| `inspect_page` | 支持图像输入的模型可查看指定 PDF 页或局部区域 |
| `query_page_geometry` | 选择纯文本模型且已安装可选组件时，可查文字和字形坐标 |
| `recognize_formula` | 同上，识别指定区域或接受已有候选 |

工具注册、Skill 固定版本与压缩恢复见[工具与 Skill 源码映射](../design/agent_infrastructure_codex_source_mapping.md)。
命令权限、进程生命周期和写入审批见[Runtime 授权与信任](runtime_authorization_and_trust.md)。

## 论文清单与缓存

Runtime 在研究开始前准备授权清单、页数、哈希与 `citation_base`，不批量提取正文。
模型通过 `research-manifests/current.jsonl` 发现论文，按需用 `paper read` 或 `paper search`
访问缓存。[命令与缓存读取契约](../design/library_exec_codex_source_mapping.md)说明命令限制和生成时机。

`layout.txt` 通过换页符保留物理页位置，适于搜索和普通正文阅读。公式、符号列、合并单元格等
可能丢失含义，精确引用以原 PDF 为准。详见[文本保真度验证](../design/poppler_text_cache_fidelity_validation.md)
和[字体修复条件与样本](../design/pdf_font_unicode_repair_validation.md)。

## 页面证据与引用

- 图像模型可看原页。纯文本模型需要已安装的[可选组件](../design/formula_ocr_optional_component.md)
  才能主动定位和识别公式。使用条件、重试、候选接受和缓存复用统一见
  [公式 OCR 工具与缓存契约](../design/formula_ocr_tool_cache_contract.md)。
- 证据不足时说明限制，不能用乱码文本精确转写公式或补全复杂表格。
- 文本依据保留在命令与会话输出中。原页渲染和公式识别可产生结构化观察记录。
  模型生成可点击的论文链接，Runtime 不重写答案。详见[页面证据与引用映射](../design/runtime_research_evidence_codex_source_mapping.md)。
