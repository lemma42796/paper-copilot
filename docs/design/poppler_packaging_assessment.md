# Poppler 打包与许可证评估

## 分发决策

Paper Copilot 不把 Poppler 放入 `.app`。缺失时，由研究 Skill 引导 Agent 检查 Homebrew，
按[命令审批规则](../architecture/runtime_authorization_and_trust.md)分别申请安装 Homebrew 和 Poppler。
安装后回到默认沙箱复验工具并重试原操作。实际结果见[自动恢复验证](poppler_recovery_validation.md)。

项目原创代码的当前许可见 [LICENSE](../../LICENSE) 和 [NOTICE](../../NOTICE)。
原评估基于当时的 MIT 版本，项目后来切换到 Apache-2.0。以下保留评估时的第三方材料和打包依据，
不把历史判断直接套用到新版本。

## 评估依据与限制

Poppler 26.04.0 随附的上游 README 和 COPYING 以及当时的 Homebrew 元数据均标明 GPL。
评估区分了命令行启动独立进程、直接链接动态库以及把依赖一起打包分发三种情况。
若改变分发方式，需重新审查对应版本的许可、源代码提供方式和完整构建流程。
现有 PyMuPDF 依赖需要单独审查，选择外部 Poppler 没有解决该问题。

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

[构建脚本](../../scripts/build_macos_app.sh) 使用 PyInstaller 收集 Python Runtime，并按固定的
Codex package manifest 下载、校验和打包自包含的 `rg`。这套流程没有覆盖上述 Poppler 依赖。
文本提取质量见[缓存保真度验证](poppler_text_cache_fidelity_validation.md)。

## 其他方案的取舍

- 改用 PyMuPDF 前需核对许可，并用同一批论文复验分页、布局和证据定位。
- 随应用分发 Poppler 还需解决依赖收集、重签名和发布材料问题。
- PDFKit 需要新的 Swift/Python 接口，pypdf、pdfminer.six 或商用实现则涉及新增依赖。
  任一替代方案都需要独立的质量对比和分发评估。

## 参考资料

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
