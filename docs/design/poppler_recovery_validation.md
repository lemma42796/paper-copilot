# macOS 开发版 Poppler 自动恢复验证

本次使用 Research Skill v29。首次读取论文前检查 `pdfinfo`、`pdftotext`、`pdftoppm`；缺少
Poppler 时先检查 Homebrew，按审批分别安装 Homebrew 和 Poppler，最后回到默认 sandbox
复验工具并重试原论文操作。已有工具链路径由
`trace-5287b51caa264d7eae63cfe065cd7521` 验证，没有重复安装或申请权限。

缺少 Poppler 的真实开发 App 验收由 `trace-ce7fccb047d24934b9ffa339bbeda742`
完成：独立 Reviewer 三次均把精确 `brew install poppler` 判定为 high risk、high
authorization、allow；最终在 sandbox 外安装 Poppler 26.07.0，未使用管理员权限，随后在
默认 sandbox 确认三个命令版本，并用真实《FaceNet》PDF 完成元数据读取、首页文本提取和
页面 PNG 渲染。测试 PNG 已清理。

首次验收暴露审批模型 300 Token 输出预算不足，现已提高到 1000；上述三次真实审批分别使用
601、686、838 Token。安装命令使用 `| tail` 时还会掩盖 Homebrew 的失败退出码，默认与升级
shell wrapper 现已启用 `pipefail`；定向验证中失败管道返回 1，成功管道返回 0。

## 历史发布证据

- Apple Silicon App 开发预览
  [`v0.1.0-preview.1`](https://github.com/lemma42796/paper-copilot/releases/tag/v0.1.0-preview.1)
  的 Release 包含 70,614,645 字节的 `PaperCopilot-arm64.dmg` 和 SHA-256 文件，
  GitHub API 报告的 DMG 摘要与校验文件一致。此记录只覆盖该版本的发布资产。
