# Optional local formula OCR

## Decision

Paper Copilot does not bundle PaddlePaddle, PaddleOCR, PaddleX, OpenCV, or
`PP-FormulaNet_plus-M` in the main macOS application. The complete formula OCR
helper is a separately built, signed, versioned download. Merely starting the
app, selecting a model, or hovering over a text-only model performs no network
request.

The optional component uses the medium model rather than the speed-oriented
small model because formula fidelity is the product boundary; inference is
on-demand, and the persistent Helper amortizes model initialization across nearby
requests. OCR output remains unverified regardless of model size.

The user starts the first network request by clicking the download button in
Settings. The client downloads a fixed HTTPS manifest. Schema v2 describes the
Helper Runtime and `PP-FormulaNet_plus-M` weights as separate content-addressed
archives, including archive byte length and SHA-256 plus a deterministic digest
of each installed directory tree. The client writes `active.json` atomically
only after all reused or downloaded artifacts pass validation.

## Reuse before download

After the user clicks download, the installer resolves each artifact in this
order:

1. an already assembled version whose Runtime tree, model tree, executable bit,
   and Helper code signature still match;
2. a matching Runtime or model from another installed version;
3. Paper Copilot's content-addressed extracted-artifact and archive caches;
4. for model weights only, the known PaddleX cache path
   `~/.paddlex/official_models/PP-FormulaNet_plus-M`, after its complete tree
   digest matches the manifest;
5. the artifact's fixed HTTPS archive.

The installer does not scan the whole disk. It never assembles a production
Helper from arbitrary Python environments because their Python ABI, native
libraries, architecture, and signature state are not a trusted release
boundary. A matching complete Runtime can be reused; loose Paddle packages
cannot. Reused sources are copied into a staging version, revalidated together,
and activated atomically. Cached archives remain keyed by archive SHA-256 so a
later reinstall does not download identical bytes again.

Settings keeps an explicit user-initiated update action after installation. A
Runtime-only release can therefore activate a new Helper while reusing the
unchanged model tree from the installed component; it does not silently check the
network or redownload matching weights.

## Runtime boundary

The main Runtime discovers only an executable selected by `active.json` under:

```text
~/Library/Application Support/Paper Copilot/optional-components/formula-ocr/
```

An explicit `PAPER_COPILOT_FORMULA_OCR_HELPER` override exists for source-tree
development. The model-visible `recognize_formula` tool is exposed only when:

- the selected LLM is text-only;
- the PDF library is available; and
- the optional helper is installed and executable.

Image-capable models continue to receive `inspect_page` instead, keeping the
maximum model-visible research tool count unchanged.

See the [Formula OCR tool and cache contract](formula_ocr_tool_cache_contract.md) and the [localization and cache validation record](formula_ocr_localization_cache_validation.md).

## Distribution prerequisite

`scripts/build_formula_ocr_component.sh` builds the optional macOS ARM64 helper,
signs the executable, and emits separate Runtime and model ZIPs plus a schema-v2
release manifest. It also assembles a complete development Helper under `dist/`
using the supplied local model directory. The manifest, Runtime `1.1.0`, and
`PP-FormulaNet_plus-M-1.0.0` model archive are now published at the pinned
[`formula-ocr-v1`](https://github.com/lemma42796/paper-copilot/releases/tag/formula-ocr-v1)
URL. The public manifest URLs, byte lengths, and SHA-256 values match the GitHub
Release assets. A fresh Settings download, installation, activation, and first
recognition from these public assets remain unverified. The current archives are
ad-hoc signed development artifacts; Developer ID signing and notarization would
still be required for a Gatekeeper-trusted production distribution.

The ARM64 build requires LLVM `libomp`. The script locates Homebrew's `libomp`
or accepts an explicit `FORMULA_OCR_LIBOMP` path, copies it under the GOMP ABI
name required by Paddle, and signs that copy. Paddle's bundled
`libgcc_s.1.dylib` is exposed under its referenced `libgcc_s.1.1.dylib` name by
an internal relative symlink. The finished Runtime must contain both names;
PyInstaller's unresolved-library warning alone is not an acceptable release
artifact.
