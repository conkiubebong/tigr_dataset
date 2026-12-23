# tigr_dataset

## Package install

```sh
daomai install tigr_charset-0.2.1 tigr_tokenizer-0.1.0 tigr_sha256-0.4.0 tigr_dataset-0.1.1
```

Use DaoMai 0.2.36 for the verified source and native x64 smoke checks. Set
DAOMAI_GITHUB_AUTH to a GitHub Authorization header for the private packages.

Optional adapters use the explicitly documented sibling source checkouts.

Versioned dataset manifests, deterministic source-family splitting,
exact-duplicate dedupe, a streaming shard reader and a resumable
deterministic shuffle, for Tigr-native ML/data workloads
(docs/05-ecosystem.md's `tigr_dataset` row). Built for the TigrAI/TANN
blueprint, wave P1 "local foundation".

## What this is

- `dataset.DatasetManifest` / `dataset.ManifestEntry` - one row per accepted
  record: `record_id`, `source_family`, `content_hash` (sha256 hex of the
  record's exact UTF-8 text), `byte_len`, and its deterministic `split`.
- `dataset.deterministic_split(source_family, record_id, train_pct, val_pct)`
  assigns the complete source family using a SHA-256-derived bucket.
  `record_id` stays in the signature for existing callers. A manifest retains
  each family's first assignment if callers change the ratios later.
- `dataset.DedupeIndex` - exact-duplicate detection by content hash only
  (not near-duplicate detection, not a tamper-proof signature).
- `dataset.ShardReader` / `dataset.ShardSetReader` / `dataset.open_shard` - a
  streaming JSONL reader: records come out one at a time via
  `has_next()`/`next()`, and at most one shard's text is held in memory at a
  time across a `ShardSetReader`'s files. `close()` releases the held lines
  explicitly (no `__del__` - unsupported on the ARM64 backend).
- `dataset.ResumableShuffle` / `dataset.resume_from` - a seeded
  (SplitMix64/Fisher-Yates) deterministic permutation of `[0, n)`. A
  consumer that persisted only its `checkpoint()` index can call
  `resume_from(seed, n, checkpoint)` later and get exactly the same
  remaining order an uninterrupted run would have produced.
- `dataset.tokenize_record(tok, record)` - the one real pipeline step: loads
  a `tigr_tokenizer` (F03) tokenizer and tokenizes a record's text end to
  end, including a mixed Vietnamese/English record, with UTF-8 byte-offset
  spans.

See `MODULE_MAP.md` for the file-by-file layout and
`E:\github\TigrClusterAI\work\discovery\F05-dataset.md` for provenance,
the initial implementation and its test results.

## Local use

The default manifest is now `tigr_dataset.manifest.v2`. Rebuild older manifests
and regenerate split-specific artifacts before using the new assignments for
train/validation/test, since the older record-keyed assignments could divide
one family across sets.

Use one flat JSON object per line with string fields `id`, `source_family`,
and `text`. Extra string fields are accepted. Duplicate keys, malformed
escapes and trailing content are rejected. The reader accepts a UTF-8 BOM at the
start of a shard and limits each record to 65,536 characters.

Shard readers accept an optional `max_chars` limit, defaulting to 8,388,608.
`open_shard` and `ShardSetReader` use the full-file `fs.read_text` built-in and
check the resulting size before splitting lines. Use trusted shard paths for
these entry points.

For native Windows or Linux x64, import
`from dataset.native_shard import open_shard_native` and call
`open_shard_native(path, max_bytes, max_chars)`. This entry point checks the
file size before reading, reads at most that byte count, and validates UTF-8
before constructing a `ShardReader`. It rejects raw NUL, malformed UTF-8
and a detectable file-size change during the read. `max_chars` defaults to
the same limit as `ShardReader`.

This checkout was tested with DaoMai 0.2.36 and tokenizer revision
`7e04bfd7e35acb2113056d86554ac50b9beb798d`. From the repo root in PowerShell:

```powershell
$runtime = Join-Path $env:LOCALAPPDATA 'Programs/Tigr/SelfHost'
$sourcePaths = @('--path', '.', '--path', 'module', '--path', '../tigr_tokenizer', '--path', '../tigr_tokenizer/modules', '--path', $runtime)
daomai run --strict --no-cache @sourcePaths tests/test_dataset.tg
daomai build tests/test_dataset.tg --strict --no-cache @sourcePaths --target windows-x64 -o out/dataset-f05.exe
& ./out/dataset-f05.exe
daomai build tests/test_dataset.tg --strict --no-cache @sourcePaths --target linux-x64 -o out/dataset-f05-linux-x64
wsl -d Debian --cd /mnt/e/github/tigr_dataset ./out/dataset-f05-linux-x64
```

The native adapter uses local `tigr_fs@4fe13b9` and
`tigr_win32@90d8acd` (Windows). Add `--features dataset-linux` for Linux:

```powershell
daomai build tests/test_native_shard.tg --strict --no-cache --path . --path ../tigr_fs --path ../tigr_win32 --path $runtime --target windows-x64 -o out/dataset-native-shard.exe
& ./out/dataset-native-shard.exe
daomai build tests/test_native_shard.tg --strict --no-cache --path . --path ../tigr_fs --path $runtime --features dataset-linux --target linux-x64 -o out/dataset-native-shard-linux-x64
wsl -d Debian --cd /mnt/e/github/tigr_dataset ./out/dataset-native-shard-linux-x64
```

## What this is not

- Not near-duplicate / fuzzy dedupe (minhash, simhash, shingling).
- Not a cryptographic integrity/tamper-proofing system - sha256 here is a
  content-identity fingerprint only.
- Not an implementation of docs/02-training.md's full
  `tann.dataset.sample.v1` JSONL schema (nested `source`/`messages`/`spans`
  objects) - this module's own JSONL shape is a documented, smaller subset
  (`id`, `source_family`, `text`).
- Not a chunked/paged disk reader - "streaming" means shard-level and
  record-level, not sub-file OS-level chunked reads (see
  `dataset/shard.tg`'s docstring for why).
