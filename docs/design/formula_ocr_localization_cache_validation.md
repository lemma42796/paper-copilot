# 公式 OCR 主动定位与缓存验证

- 已用新 fingerprint 缓存执行真实任务 `job-20260809T092725-b68b814a53`：模型通过
  `query_page_geometry` 定位物理页 28、39、46；无编号 Rank-3 内联式直接使用字符几何，
  没有不必要地调用 OCR；
- 公式 (2-9) 与 (4.10) 均由模型明确给出 region，并在第一次 recognize 中恢复完整数学
  结构；分别用时 8.7 秒和 3.126 秒，模型均为 `PP-FormulaNet_plus-M`，没有重裁剪；
- 首次运行暴露并修复两个真实协议边界：公式 OCR tool schema 2 不能直接充当
  `PageEvidence` schema 版本；PyMuPDF 可能返回孤立 UTF-16 surrogate，现已在几何提取
  边界替换为 `U+FFFD`，保证工具结果可序列化；
- 已在 `docs/assets/formula-ocr-active-localization/` 保存两组缓存文本、实际模型裁图和可读
  OCR 渲染；两张裁图文件 SHA-256 与 trace 中 `render_sha256` 完全一致。
- Skill v3 重跑 Q2 完成 4 次 recognize 和 2 次 `refined=false` accept；manifest v4 的
  `formulas.jsonl` 保存 2 条记录，原 `layout.txt` 哈希保持不变；
- Q3 在全新 conversation 中直接读到 accepted overlay，recognize/accept 均为 0，证明
  跨会话零 OCR 复用有效；Q2/Q3 最终答案各 12/12 标签正确；
- 原样记录仍含 `\operatorname*{m a x}` 与 `e x p`，因此缓存公式精确匹配 Gold 为 false；
  当前不能把最终回答的正确规范化反推成缓存 LaTeX 已正确。

[实验协议与评分入口](../../eval/experiments/codex-vs-pc-deepseek-font-repair-ocr-v2/experiment.md)
