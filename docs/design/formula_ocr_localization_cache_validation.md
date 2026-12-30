# 公式 OCR 主动定位与缓存验证

- 已用新 fingerprint 缓存执行真实任务：模型通过
  `query_page_geometry` 定位物理页 28、39、46；无编号 Rank-3 内联式直接使用字符几何，
  没有不必要地调用 OCR；
- 公式 (2-9) 与 (4.10) 均由模型明确给出 region，并在第一次 recognize 中恢复完整数学
  结构；分别用时 8.7 秒和 3.126 秒，模型均为 `PP-FormulaNet_plus-M`，没有重裁剪；
- 首次运行暴露并修复两个真实协议边界：公式 OCR tool schema 2 不能直接充当
  `PageEvidence` schema 版本；PyMuPDF 可能返回孤立 UTF-16 surrogate，现已在几何提取
  边界替换为 `U+FFFD`，保证工具结果可序列化；
- 已在 `docs/assets/formula-ocr-active-localization/` 保存两组缓存文本、实际模型裁图和可读
  OCR 渲染；两张裁图文件 SHA-256 与 trace 中 `render_sha256` 完全一致。

## 缓存复用

Skill v3 重跑 Q2 时识别 4 次，两次接受均为 `refined=false`。manifest v4
记录两条公式，`layout.txt` 哈希未变。Q3 用全新会话读取已接受公式，没有再次识别或接受。
回答评分、缓存精确匹配结果及其限制见[对应实验](../../eval/experiments/codex-vs-pc-deepseek-font-repair-ocr-v2/experiment.md)。
