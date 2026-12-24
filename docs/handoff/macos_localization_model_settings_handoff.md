# macOS 中英切换与模型设置验收交接

界面改动已实现。用 Xcode 的 `PaperCopilot` scheme 和 `My Mac` 构建，逐页检查中英切换及重启后的语言、添加模型表单、聊天菜单宽度和当前模型与思考强度显示。既有 Qwen 3.6 自定义配置应保留。

上次交接记录的 Python 全量测试发生在移除 Composer proposal 后，早于后续 SwiftUI 修改。界面修改当时仅做过 diff 检查，仍需本轮 Xcode 构建和 App 内验收。
