# Poppler 打包与许可证评估

状态：已选择 Agent 经精确审批后单独安装，不随 `.app` 分发；已有 Homebrew、缺少
Poppler 的开发 App 路径已真实验证，Homebrew 缺失路径与新 DMG 待验证
日期：2026-08-10
保真度复核：2026-08-02  
公式 OCR 机制复核：2026-08-12
范围：工具系统 v2 Slice 1

## 结论

当前不能把 Homebrew Poppler 或基于同一许可证构建的 `pdfinfo`、`pdftotext` 直接加入
Paper Copilot `.app`。

Paper Copilot 当前使用 MIT License。Poppler 26.04.0 随附的上游 `README.md` 明确说明
Poppler 使用 GPL 而不是 LGPL，并声明调用 Poppler 的程序也需要采用 GPL。随附
`COPYING` 是 GPL v2；Homebrew 公式元数据把当前版本标记为
`GPL-2.0-only OR GPL-3.0-only`。

Paper Copilot 通过独立进程和命令行参数调用 Poppler，而不是把 `libpoppler` 链接进
Python Runtime。GNU GPL FAQ 将简单 `fork`/`exec` 和命令行通信视为通常保持程序分离的
因素，但是否构成一个组合程序仍取决于通信语义和整体设计。将两个程序一起放入单个
`.app` 并把 Poppler 作为核心内建能力分发，不能在没有明确许可证决策或法律审查时假定
仍属于 mere aggregation。

因此本结论是工程发布门，不是法律意见：在项目所有者明确选择分发策略前，不修改
`scripts/build_macos_app.sh`，不复制 Poppler 二进制或动态库，也不改变项目许可证。

## 本机打包证据

评估版本：

- Poppler 26.04.0；
- Apple Silicon；
- Homebrew bottle；
- `pdfinfo` 和 `pdftotext` 均为 ad-hoc 签名。

两个命令都动态链接 `libpoppler.159.dylib`。该库继续依赖 Freetype、Fontconfig、
JPEG Turbo、OpenJPEG、Little CMS、libpng、libtiff、NSS、NSPR、GPGME 及其传递依赖。
Homebrew Poppler keg 本身约 33 MB，动态库 install name 指向
`/opt/homebrew/opt/...`。直接复制两个命令不会形成可运行的独立包；需要收集依赖、
重写 install name、固定配置文件和字体发现行为，并对完整闭包重新签名。

现有 `scripts/build_macos_app.sh` 使用 PyInstaller 收集 Python Runtime 和
`sqlite_vec`，并按固定 Codex package manifest 下载、校验和打包自包含的 `rg`。
这不提供 Poppler 的第三方 Mach-O 依赖闭包收集、install-name 重写或对应源码发布
流程，也不改变本评估的 Poppler 分发结论。

本机缓存行为及公式、图表的取证限制见[Poppler 文本缓存生成与保真度验证](poppler_text_cache_fidelity_validation.md)。

## 可选方向

### A. 解决现有 PyMuPDF 许可证后复用 Python PDF 底座

使用仓库已经依赖的 PyMuPDF 实现相同的确定性全文 TXT、换页边界和 extractor
fingerprint，不增加新依赖，也不修改公开工具。

PyMuPDF 官方文档说明其采用 AGPL 或商业双许可证。因此它不是当前 MIT 分发的自动安全
替代品；项目需要确认已有商业许可，或决定满足 AGPL。现有 `.app` 已内嵌 PyMuPDF，
所以这是当前分发就已存在的问题，不是 v2 才引入的问题。

许可证边界解决后，PyMuPDF 的文本布局仍与 Poppler 不完全相同，需要使用冻结论文重新
做缓存和证据定位验收。

### B. 保留 Poppler，建立 GPL 合规分发方案

明确项目整体许可证策略，并实现许可证文本、版权声明、对应源码、构建脚本、依赖清单
和可重建发布流程。该方向会改变当前 MIT 分发政策，需要项目所有者明确批准，并建议先
获得专业法律意见。

### C. Agent 经审批安装 Homebrew 与 Poppler

`.app` 不分发 Poppler。环境缺少 Poppler 时，Research Skill 先检查
`pdfinfo/pdftotext/pdftoppm`；若 Homebrew 已存在，经单次精确审批执行
`brew install poppler`。Homebrew 也缺失时，经另一项精确审批从官方安装脚本安装；需要
`sudo` 时由 macOS 隐藏输入 helper 收集密码，密码不进入模型、session 或 trace。安装后
回到默认 sandbox 验证三项命令，成功后才重试论文操作。

### D. 选择其他 PDF substrate

单独评估 macOS PDFKit、BSD-3-Clause 的 pypdf、MIT 的 pdfminer.six、其他许可兼容的
实现或商业许可证。pypdf/pdfminer.six 都是新依赖；PDFKit helper 会新增 Swift/Python
边界。任一方向都需要项目所有者批准、质量对比和分发审查。

## 建议

项目所有者已选择 C：Poppler 不随 `.app` 分发；Research Skill 通过 Codex 式
`library_exec` 权限请求、用户或独立 Reviewer 审批、sandbox override、超时/取消和进程组
终止来安装 Homebrew/Poppler。默认无网络和只读边界保持不变，只有获批的精确命令获得
相应权限。Xcode 开发 App 已在卸载 Poppler 后真实完成自动审批、sandbox 外
`brew install poppler`、默认 sandbox 版本检查及真实 PDF 的元数据读取、文本提取和页面
渲染；Trace 为 `trace-ce7fccb047d24934b9ffa339bbeda742`。审批输出预算已由 300 调整为
1000 Token，实际三次审批分别使用 601、686、838 Token；shell wrapper 也已启用
`pipefail`，其成功/失败退出码完成定向验证。完全没有 Homebrew 时的官方安装脚本、管理员
密码输入/取消路径、新 DMG 打包及 Release 安装仍未验证。

现有 PyMuPDF 的 AGPL/商业双许可证仍是独立的既有分发问题，不因 Poppler 改为单独安装
而自动解决。

## 依据

- Poppler 26.04.0 随附 `README.md` 和 `COPYING`；
- Poppler 官方文档中的 GPL 版权声明：
  <https://poppler.freedesktop.org/api/cpp/poppler-image_8h_source.html>；
- GNU GPL v2 FAQ 对独立进程、命令行通信、mere aggregation 和组合程序的说明：
  <https://www.gnu.org/licenses/old-licenses/gpl-2.0-faq.html>；
- GNU GPL FAQ 对二进制分发和对应源代码的说明：
  <https://www.gnu.org/licenses/gpl-faq.en.html>；
- PyMuPDF 官方许可证说明：
  <https://pymupdf.readthedocs.io/en/latest/about.html>；
- pypdf 官方许可证说明：
  <https://pypdf.readthedocs.io/en/latest/meta/faq.html>；
- pdfminer.six 官方文档与包元数据：
  <https://pdfminersix.readthedocs.io/en/master/>、
  <https://pypi.org/project/pdfminer.six/>；
- 本机 `brew info --json=v2 poppler`、`otool -L`、`codesign -dvvv` 和 `du` 输出；
- `LICENSE`、`pyproject.toml` 与 `scripts/build_macos_app.sh`。
