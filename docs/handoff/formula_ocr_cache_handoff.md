# 公式 OCR 缓存验收交接

有编号公式已完成 v4 accept 和跨会话复用。当前阻塞是原样缓存中的 `m a x`、`e x p`；验收以缓存 LaTeX 为准。先决定怎样修正局部间距，同时保持模型不能重写整条公式的约束。

随后覆盖无编号公式 accept 与新会话复用、旧 v3 缓存重建提示和重新识别、同一公式三次 recognize 后的拒绝、Helper 失败计数和重试。此前未运行该轮 Python 测试、Ruff 或 mypy。

[定位验证提示词](../design/formula_ocr_validation_prompt.md) · [定位与缓存验证记录](../design/formula_ocr_localization_cache_validation.md)
