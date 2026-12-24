# Formula OCR tool and cache contract

## Tool contract

Formula OCR guidance lives in the separate `formula-ocr` Skill. The general
`research-papers` Skill describes formula evidence limits but contains no OCR
workflow. The specialized Skill may be loaded only when the user asks to explain
or verify a specific formula, or the current task genuinely depends on exact
formula structure that prepared text cannot establish. Runtime rejects both geometry
exploration and recognition until that Skill has been loaded in the conversation.

`query_page_geometry` provides two bounded, read-only operations on an authorized
PDF page:

- `search_text` finds an exact printed label, prose fragment, or visible formula
  text and returns the phrase and containing-line rectangles;
- `inspect_region` returns bounded line and per-character rectangles for a rough
  region, including damaged characters exposed by the PDF text layer.

The model uses a printed equation label only to find the page and the displayed
formula near it. Unnumbered formulas are first narrowed by semantic context and
surrounding prose. The model may use cached coordinate hints or explore the page
directly, then supplies the final diagonal crop itself.

`recognize_formula` accepts an authorized PDF ID, a one-based physical page, a
stable `formula_ref`, and an explicit normalized `region`. It no longer accepts a
label or stored bounding box as an automatic crop. A printed equation number is the
preferred `formula_ref`; an unnumbered formula uses a short distinctive nearby prose
fragment. The model never copies garbled text or manages a cache replacement target.

The Runtime renders the explicit crop with Poppler and gives only the temporary PNG
path to the helper. On the first request, Runtime starts the Helper in server mode;
the Helper loads the packaged `PP-FormulaNet_plus-M` weights on demand and then
serves a serialized, bounded JSON-lines request/response protocol over stdin/stdout.
Repeated formula requests reuse that model process. After one hour without a
request, the Helper exits and releases its model memory; the next request starts a
fresh process. Runtime also discards the process when the selected Helper path
changes, a request times out, the protocol becomes desynchronized, the calling task
is cancelled, or Runtime exits. The original one-shot `--image` entry point remains
available for component build checks and diagnostics.

The process-reuse pattern follows the pinned Codex implementation at
`codex-rs/shell-command/src/command_safety/powershell_parser.rs`: one cached child
behind a mutex, a request ID on every JSON-line exchange, strict response matching,
and one fresh-child retry after a broken or desynchronized stream. Formula OCR adds
one domain-specific lifecycle rule that Codex's parser does not need: the signed
Helper owns a one-hour idle timeout so its substantially larger model memory is
released even while the main Runtime remains open.

The `recognize` result contains candidate LaTeX, a `candidate_id`, page, region,
PDF and render hashes, model identity,
and explicit unverified warnings. It never presents OCR output as mathematical
ground truth or invents confidence. Recognition never changes the cache. Every
recognize request that reaches Helper inference is charged to both
`PDF + page + normalized formula_ref` in the conversation session immediately before
OCR begins. Invalid render preflight does not consume an attempt; a Helper failure does.
The fourth attempt for the same
formula is rejected; `accept` is not charged. After the model inspects the candidate, it may
adjust the crop and retry up to that limit, or call `accept` with the frozen
`candidate_id`.

Acceptance rechecks the PDF, then appends a record containing PDF-bound page, region,
`formula_ref`, LaTeX, model and evidence hashes to `formulas.jsonl` in a new cache
revision. `layout.txt` is copied unchanged. The revision is atomically published and
superseded revisions for the same cache key are deleted. Page read and search append the
accepted formulas for that page as a separate model-visible section with
`verified=false`.
Candidates are held only in the current Runtime process. If that process exits before
`accept`, the model must run `recognize` again; an unaccepted candidate is never written
to the persistent cache.
When geometry exploration cannot establish a bounded region, the model must report the
gap rather than sending a whole page to a formula-only recognizer.

## Cache hint contract

Cache generation never writes an executable formula crop. For each visual line that
contains damaged characters:

- if the line also contains Chinese or an English prose word, no coordinate is
  embedded for any damage on that line;
- otherwise, a one-line run records the first and last damaged-character boxes;
- for consecutive damaged non-prose lines, the run records the first damaged box on
  the first line and the last damaged box on the final line, ending at the next prose
  line or the page edge.

The marker includes `advisory=true` and a line count. A damaged non-prose run is marked
as possible garble, but receives no replacement identifier; a mixed prose line receives
no automatic coordinate. The model may ignore a hint, refine beyond it, or locate the
formula from the original page.

The hint source and damage-marker version participate in the extractor fingerprint, and
the cache manifest schema is v4. Each revision contains `layout.txt`, `formulas.jsonl`,
and `manifest.json`; the formula artifact has its own hash, byte count, and record count.
Older caches are rebuilt on demand. Accepted OCR revisions from the replacement schema
are not copied automatically; a material formula must be recognized again with an
explicit region.
