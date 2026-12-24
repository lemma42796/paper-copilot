# Poppler 自动恢复与预览版发布交接

已有 Homebrew 的开发 App 已覆盖缺少 Poppler 后自动恢复。下一步在完全没有 Homebrew 的 macOS 上验证官方安装脚本、管理员密码输入和取消。

构建新的 Apple Silicon DMG，检查内嵌 Runtime 后发布下一版 Preview。从 Release 下载并安装，复验 Poppler 恢复、论文解析、产品缓存字体修复、SwiftMath 和 Formula OCR 设置页下载。上一份发布记录为 `v0.1.0-preview.1`。管道退出码仅做过定向验证，本轮未运行 Python 测试、Ruff 或 mypy。

[恢复验证记录](../design/poppler_recovery_validation.md) · [打包评估](../design/poppler_packaging_assessment.md)
