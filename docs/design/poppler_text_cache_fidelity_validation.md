# Poppler 文本缓存生成与保真度验证

## 已完成的运行时验证

未打包的本机 Poppler adapter 已验证：

- 首次查询为 cache miss；
- `ensure` 生成完整 TXT revision；
- 第二次查询命中同一 revision；
- 页级文本可以按 manifest 边界读取；
- artifact hash 损坏后状态为 corrupt，并生成新 revision；
- PDF 内容变化生成新的内容 hash；
- 原始 PDF 未被修改；
- 临时验收缓存已随临时目录删除。

该验证只证明缓存接口和本机命令行为，不证明 `.app` 分发合规或打包完整。

## 缓存保真度复核

2026-08-02 对一篇代表性论文同时检查原始 PDF 页面和 `pdftotext -layout` 缓存，已经
足以否定“TXT 可作为所有论文内容的唯一模型可见证据源”：

- 张耀斌论文的公式密集页在原始 PDF 渲染中可读；对应 `layout.txt` 中 GraphSAGE、
  相似度、损失函数和动量更新公式的大量变量变成 `�` 或私用区字形
  （private-use glyph）；
- 正文段落和物理分页仍可用于搜索与定位，但公式的变量、上下标、求和范围和矩阵符号
  已无法可靠恢复；
- 数值表格的主体数值有时仍能保留，但符号表头、复杂层级、合并单元格和勾叉标记不具备
  同等保证。不能从“数值行可读”推断整张表语义完整。

该问题发生在 PDF 到文本缓存的提取阶段，不是原始 PDF 损坏。后续遇到同类保真度问题，
一篇代表性 PDF 的原页/缓存对照即可证明机制缺陷；只有要估计发生率、受影响论文比例或
回归覆盖时才需要全量扫描。

因此当前证据层级为：

1. `layout.txt` 按模型实际需要生成，承担普通正文搜索和物理页定位；
2. 原始 PDF 是公式、复杂表格和视觉布局的权威来源；
3. 图像输入模型可通过 `inspect_page` 检查原页；纯文本（text-only）模型在任务确实依赖
   公式级准确性时，可通过 `query_page_geometry` 主动定位明确 `region`，再调用
   `recognize_formula`，但 OCR 结果仍不是真值；
4. 不能只把 TXT 改名为 Markdown，也不能把损坏字符直接替换成 LaTeX。PDF 通常只保存
   字形和坐标而非源 LaTeX；识别器还可能生成“语法合法但数学含义错误”的公式。

当前 `layout.txt` 保留正文和来源映射（provenance）。缓存只对包含损坏字符且没有中英正文
的连续行记录弱定位提示，不生成可执行裁剪框或替换目标。`recognize_formula` 只返回进程内
候选，不修改缓存；模型显式接受后，Runtime 把 LaTeX、原 PDF 页、明确 `region`、
`formula_ref`、OCR 模型与证据哈希写入新 revision 的 `formulas.jsonl`，原样复制
`layout.txt`，再原子发布 `current`。页面读取和搜索将已接受公式作为 `verified=false` 的
独立 overlay 附加。复杂表格恢复和无法建立可靠 region 的公式仍没有强制识别路径。

### Codex 源码对照

在 Codex 源码 `6751b54cae32b23786001e2414d749a9916201e1` 中：

- `codex-rs/protocol/src/user_input.rs` 的 `UserInput` 支持 text、image、audio、Skill 和
  mention，没有 PDF 输入类型；
- `codex-rs/core/src/tools/handlers/view_image.rs` 只读取本地图像，并在模型不支持
  `InputModality::Image` 时直接返回不支持错误；
- 当前 Codex PDF Skill 建议先用 `pdftoppm` 把 PDF 页面渲染成 PNG，再交给图像模型
  视觉检查；`pdfplumber`/`pypdf` 只用于文本提取和快速检查，并明确不能承担布局保真。

因此 Codex 核心（core）没有内建通用的 Mathpix/Nougat/Marker 式公式转 LaTeX 工具。
它的一般高保真路径是“PDF 页面渲染为图像 -> `view_image` -> 支持图像输入的模型”，
这条路径对当前纯文本 V4 Flash 不可用。
