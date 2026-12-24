# PDF 字体修复产品验收交接

源码缓存已覆盖 Cambria Math、Symbol MT 和 ReaderEx。还缺使用显式 `CIDToGIDMap` 流的真实 PDF，目前只有定向测试覆盖该路径。

找到样本后做集成验证。新版 DMG 发布后从 Release 全新安装，确认内嵌 Runtime 包含 fontTools，并在产品缓存目录复现源码结果。

[代表样本与修复记录](../design/pdf_font_unicode_repair_validation.md)
