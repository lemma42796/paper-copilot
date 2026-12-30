# Poppler 文本缓存生成与保真度验证

## 已完成的运行时验证

工具系统 v2 初期的缓存基准覆盖 14 篇、1,169 页。首次生成耗时 4.211 秒，二次读取全部命中，
耗时 83 ms。数据来自历史构建，仅供追溯。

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

仅改为 Markdown 或直接替换损坏字符无法恢复缺失的二维结构。PDF 通常只保存字形和坐标，
识别器也可能返回语法正确但数学含义错误的公式。使用证据时遵循
[页面证据边界](../architecture/research_agent_tools_and_page_evidence.md)。

## Codex 源码对照

在 Codex 源码 `6751b54cae32b23786001e2414d749a9916201e1` 中：

- `codex-rs/protocol/src/user_input.rs` 的 `UserInput` 支持 text、image、audio、Skill 和
  mention，没有 PDF 输入类型；
- `codex-rs/core/src/tools/handlers/view_image.rs` 只读取本地图像，并在模型不支持
  `InputModality::Image` 时直接返回不支持错误；
- 该版本的 Codex PDF Skill 建议先用 `pdftoppm` 把 PDF 页面渲染成 PNG，再交给图像模型
  视觉检查；`pdfplumber`/`pypdf` 只用于文本提取和快速检查，并明确不能承担布局保真。

因此 Codex 核心（core）没有内建通用的 Mathpix/Nougat/Marker 式公式转 LaTeX 工具。
它的一般高保真路径是“PDF 页面渲染为图像 -> `view_image` -> 支持图像输入的模型”，
这条路径对当次受测的纯文本 V4 Flash 不可用。
