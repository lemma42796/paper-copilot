# macOS 完成报告的数学排版

- Swift Package 依赖锁定 SwiftMath `1.7.3`，只在本地通过 AppKit/CoreText 排版，不使用
  WebView 或运行时联网；
- `MarkdownReportView` 将 `latex`、`tex`、`math` fenced code block，以及 `$$...$$`、
  `\[...\]` 和完整 `\begin{...}...\end{...}` 识别为展示公式；
- 段落、标题、列表、引用和表格单元格识别 `$...$` 与 `\(...\)` 行内公式，同时保留
  Markdown 链接、强调、代码和删除线样式；
- 公式图片按 LaTeX、字号和显示模式缓存；单个公式解析失败时降级显示原始 LaTeX，不让
  整份报告变空或失败；
- 为避免重新引入流式滚动卡顿，模型生成中的活动文本仍使用轻量纯文本，任务完成后的正式
  报告才启用数学排版。
