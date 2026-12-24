# 研究工具、缓存与页面证据

Agent loop 根据请求调用工具、聚合证据并生成自然语言或 grounded Markdown。终止条件为
模型 `end_turn`、预算、deadline、用户中断或失败；Runtime 处理重复签名、工具超时和
rollout deadline。

当前模型按能力和任务条件看到下列工具子集：

| 工具 | 当前职责与边界 |
|---|---|
| `load_skill` | 从可信 Skill catalog 按需加载固定版本领域指令；当前含 `research-papers` 与独立 `formula-ocr`，同一 conversation 同版本只首次返回正文 |
| `library_exec` | 默认在 conversation 级逻辑 workspace 中执行有界命令，`library/`、`cache/`、`papers/`、`research-manifests/` 只读，持久 `scratch/` 可写且无网络；可按单次精确审批申请附加 sandbox 权限，sandbox 外执行改用固定系统临时目录；长命令可 yield |
| `library_write_stdin` | 以不透明 session ID 写入或轮询已 yield 的 `library_exec` 进程；继承原命令 sandbox |
| `inspect_page` | 按授权 PDF SHA-256、页码和可选 region 渲染单页图像；不做 OCR、批量处理或文本回退 |
| `query_page_geometry` | 仅在纯文本模型且 Formula OCR 可用时，搜索页面文字或枚举限定 region 的行与逐字符坐标；只返回弱几何证据，不自动构造 crop |
| `recognize_formula` | 仅在纯文本模型且可选 Formula OCR 组件已安装时暴露；`recognize` 接收模型明确给出的 region 并返回未验证 LaTeX，`accept` 用 candidate ID 发布已接受公式；同一公式最多三次 recognize，与 `inspect_page` 互斥暴露 |
| `library_edit` | 授权论文库内的用户可见写操作；禁止静默覆盖和永久删除，需要时持久审批 |

## 研究上下文与缓存

World State 只发布内建只读 `research-papers` Skill 的 catalog metadata。模型按需调用
`load_skill`；session 固定首次加载的名称、版本、正文和 SHA-256，后续不重复返回正文。
Skill 只指导研究流程，不授予权限。

Runtime 在模型循环前只准备授权论文清单、页数、哈希和应用内 `citation_base`，不批量生成
正文缓存。模型确定任务需要某篇论文后，通过占据整个 `library_exec` 命令的
`paper read <pdf> <page>` / `paper search <pdf> <query>` 按需生成并读取内容寻址
`layout.txt`；同一 revision 的 `formulas.jsonl` 按需保存模型已接受的 OCR LaTeX。模型不接触缓存键、哈希或 revision。TXT 以换页符保留物理页定位，读取页时 Runtime 在末尾附加该页的已接受公式，模型可见输出进入会话历史。详细契约见
[library_exec_codex_source_mapping.md](../design/library_exec_codex_source_mapping.md)。

`layout.txt` 是从 PDF 派生的搜索、普通正文读取和物理页定位层，不是 PDF 原文或
通用的引用级（citation-grade）内容层。换页边界只保证定位关系，不保证公式字形、数学
符号、复杂表头、合并单元格、勾叉标记或二维布局的语义保真；这些内容可能变成 Unicode
替换字符（replacement character）、私用区字形（private-use glyph）或错误的阅读顺序。
原始 PDF 始终是权威来源。未经视觉或结构化证据复核，模型不得从乱码缓存精确转写公式，
也不得把符号列不完整的表格作为完整证据。

在 `pdftotext -layout` 前，Runtime 只处理 Type0、Identity-H 且字符码到内嵌 GID 的关系
可证明的字体损坏。`DescendantFonts` 可为直接数组或指向单元素数组的间接对象；
`CIDToGIDMap` 可为 `/Identity` 或显式映射流。映射缺失时，Cambria Math 保持不处理；
Symbol MT 只接受页面 `get_texttrace()` 观测到唯一 GID、且该 GID 的内嵌字形名与原私用区
码点一致的条目；`B3+SimSun` 还要求该 GID 为空轮廓、同一私用区码点不由其他字体输出，
才从原始提取文本删除 ReaderEx 控制符。

Cambria Math 用内嵌字体自身的 Unicode `cmap` 和 OpenType `MATH` 变体表重建损坏的
`ToUnicode`；Symbol MT 用预置的 Adobe Symbol 标准编码恢复数学字符。只有重建
`ToUnicode` 时才写临时 PDF 副本；ReaderEx 删除直接作用于原始 `pdftotext` 产物，避免
临时重映射改变 `-layout` 阅读顺序。完整字符恢复为 Unicode，公式拼装件和未知字形继续
输出替换字符，交给现有损坏证据路径处理。该修复不读取或分发本机 Word/WPS 字体，不做
OCR；字体恢复本身不改变公式定位或缓存 schema。修复版本进入 extractor fingerprint，确保旧
缓存不会冒充新结果。确定性门槛、代表样本与整体乱码率的长期记录见
[PDF 字体 Unicode 恢复验证](../design/pdf_font_unicode_repair_validation.md)。

## 页面证据与引用展示

`inspect_page` 只在模型支持图像输入时渲染 PNG。结果绑定 PDF SHA-256、页码、region
和 render SHA-256；图像只进入当前模型上下文，不写入 session、日志或 trace。

纯文本（text-only）模型不能使用该视觉回退。未安装可选 Formula OCR 组件时，Runtime
仍不暴露公式识别工具，遇到公式、符号表格或明显提取损坏时只能明确报告证据限制。组件
安装后，纯文本模型可调用 `recognize_formula`；当前组件使用准确率优先的
`PP-FormulaNet_plus-M`。缓存不再预判可执行的公式框：建库时只对“包含损坏字符且没有中英
正文”的连续行预埋弱提示，记录首行第一个损坏字符和末行最后一个损坏字符的字形矩形；混合
正文行不写提示。提示带 `advisory=true`，只帮助回到 PDF 探索坐标，不构成自动裁剪或
写入目标；损坏文本仅标记为可能乱码，不要求模型记忆或复述原始乱码。

纯文本模型通过 `query_page_geometry` 主动查询编号、正文、乱码字符、行及其归一化坐标。
公式有编号时，编号只用于快速找页和辨认真正的展示公式；无编号时先用上下文语义找页和大概
区域。模型可参考预埋提示，也可直接探索原文，最后必须自行给出对角线两点构成的明确
`region`。`recognize_formula` 不再接受自动裁切的 `cache_slot` 或 `equation_label`，也不再
执行双正文锚点推框；OCR 结果不完整时模型可调整 region 重试。
Runtime 在首次公式识别时按需启动 Helper，并通过串行请求复用同一已加载模型；连续一小时
没有公式请求时 Helper 自行退出并释放模型内存，之后的请求会自动重启。Helper 路径切换、
协议失步、超时或 Runtime 退出也会丢弃对应子进程，不跨版本复用模型状态。
公式 OCR 不提供数学正确性保证，结果必须携带原 PDF 页、region、render hash、模型身份和
未验证警告。OCR 只在用户要求解释或核实某个具体公式，或当前任务确实依赖公式级准确性且
缓存文本不足时调用；不得仅因发现无关乱码而识别。调用坐标或 OCR 工具前必须先加载独立
`formula-ocr` Skill，Runtime 会拒绝未加载 Skill 的调用。同一任务内同一公式最多三次
`recognize`，次数以 session application event 持久计数，`accept` 不计次数。

首次 `recognize` 只返回候选 LaTeX 和 `candidate_id`，不修改缓存。模型判断原始候选的完整
数学结构得到裁图支持后调用 `accept`。工具 schema 仍保留受校验的可选
`refined_latex`，但内建生产 `formula-ocr` Skill 要求模型省略该字段，不得为清理空格、命令
风格、定界符、杂散文本或记号而重写完整公式；原始候选不忠实时应调整 region 重试，仍不
可靠则不接受。Runtime 重新验证 PDF 哈希，把页码、明确 `region`、`formula_ref` 和 LaTeX
追加到 `formulas.jsonl`，写入新 revision 并原子发布 current；原始 `layout.txt` 保持不变。
公式编号存在时优先作为辅助 `formula_ref`；无编号公式使用附近短语作为引用，持久身份仍绑定
PDF 哈希、物理页和 region。读取或搜索该页时，Runtime 在原文本之后展示已接受公式并保留
`verified=false`。无法可靠确定 region 时不得整页强行识别，复杂表格恢复仍属于待设计能力。

成功 `inspect_page` 后，Runtime 只追加不含图像正文的页面观察事件。文本读取不另设
登记工具；权威命令、模型可见输出和完整会话历史构成审计依据。默认 Agent loop 不按
论文覆盖率或引用格式阻断模型 `end_turn`。

模型使用 manifest 的 `citation_base` 生成 Markdown 链接；Runtime 不改写最终答案。
Chat result 携带可信 citation ref 映射，macOS 在授权目录、扩展名和文件存在校验通过后
打开指定 PDF 页。完整设计见
[runtime_research_evidence_codex_source_mapping.md](../design/runtime_research_evidence_codex_source_mapping.md)。
