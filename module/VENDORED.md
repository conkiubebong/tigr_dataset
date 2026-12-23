# Vendored real dependencies (not fetched by `daomai install`)

This task ("F05 dataset") was told to depend on `tigr_fs` and `tigr_sha256`
rather than reimplement them, and separately told not to run
`daomai install`. Per `docs/modules.md`'s documented manual-installation
method ("place the source under `modules/` and keep its layout") - and
following `tigr_modelcache`'s precedent for the exact same constraint
(F07-modelcache.md) - the real source of both modules is copied here
verbatim (unmodified) from the checkouts this task was told to read, under
this project-local `module/` folder, which DaoMai's loader searches first.

| Vendored here | From | Real version (its own `update.json`) | Files | Why these files |
|---|---|---|---|---|
| `module/sha2/` | `E:\github\tigr_sha256\sha2\` | v0.4.0 | `__init__.tg`, `_core256.tg`, `_core512.tg`, `_hasher.tg` | `sha256`'s own package imports all four (streaming `Hasher`, both SHA-2 widths) |
| `module/sha256/` | `E:\github\tigr_sha256\sha256\` | v0.4.0 | `__init__.tg` | the public import name this task uses (`sha256.sha256_hex`), for content-hash dedupe and the deterministic split bucket. `LICENSE-MIT`/`LICENSE-APACHE` copied from `tigr_modelcache/module/sha256/` (same upstream files `tigr_modelcache` already copied out of this same `tigr_sha256` v0.4.0 checkout for the same reason; not re-fetched from a different source). |
| `module/tigrfs/` | `E:\github\tigr_fs\tigrfs\` | v0.2.3 | `path.tg`, `types.tg` | copied for completeness/parity with `tigr_modelcache`'s vendoring, but **not actually imported by any `tigr_dataset` code** - see below. `LICENSE-MIT`/`LICENSE-APACHE` copied from `tigr_modelcache/module/tigrfs/`. |

**Not vendored, and why:**
- `tigrfs_windows.tg` / `tigrfs_linux.tg` (the real disk-I/O adapters) and
  their dependency `tigr_win32`: native-build-only ("Native builds only:
  `daomai build`; `daomai run` cannot call kernel32" - that file's own
  docstring), same finding `tigr_modelcache` made (F07-modelcache.md). This
  task's shard reader (`dataset/shard.tg`) instead uses the Tigr **compiler
  built-in** `fs.read_text`/`fs.exists` (a different module from the
  ecosystem's `tigr_fs` - confirmed by reading `compiler/interp/mir_interp.tg`'s
  `op_fs_read_text`/`op_fs_exists` and by `tigr_tokenizer`'s own
  `tokenizer.load` using exactly this call under `daomai run`, per
  F03-tokenizer.md), because that is the one file-read primitive that
  actually runs under `daomai run`. **Consequence: `module/tigrfs/` is
  vendored here but dead code for this module** - kept only because the task
  asked to check `tigr_fs`'s real exported API first and depend on it rather
  than reimplement, and `tigrfs.path`'s pure join/clean helpers were a
  candidate for shard-path handling; in the end `dataset/shard.tg` takes
  already-resolved paths from its caller and never joins path segments
  itself, so the dependency was never exercised. Flagged here rather than
  silently dropped, so a reader does not assume `tigrfs.path`/`tigrfs.types`
  are load-bearing.
- `tigr_charset`: not vendored into *this* repo at all. `tigr_tokenizer`
  (F03) already vendors it under `E:\github\tigr_tokenizer\modules\charset\`,
  and `tigr_dataset`'s own tokenize pipeline step
  (`dataset/pipeline.tg`) only calls `tokenizer.encode`/`tokenizer.load`,
  which internally imports `charset` - this repo never calls `charset`
  directly, so the test commands add `--path ..\tigr_tokenizer\modules`
  instead of copying `tigr_charset`'s source a second time.
- `tigr_json`: not used. `dataset/jsonl.tg` is a small, self-written,
  strict-subset JSONL reader for this module's own 3-field record shape
  (`id`, `source_family`, `text`), the same reasoning `tigr_tokenizer`'s
  `_vocabjson.tg` documents for its own file shape: the only real general
  JSON module is compiler-bundled (`E:\github\Tigr\modules\tigr_json`), not
  a released `tigr-anything` package, and depending on it would need
  `daomai install`.

No vendored file here was edited; this is a byte-for-byte copy taken on
2026-12-21. If `tigr_sha256` or `tigr_fs` publish a real release, re-vendor
from the new `update.json`-pinned source rather than patch these copies in
place.

The path helpers are ports of Go `path/filepath` and Rust `std::path`; their notices are in `module/tigrfs/LICENSE-UPSTREAM`.
