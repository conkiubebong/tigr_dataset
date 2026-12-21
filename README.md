# tigr_dataset

Versioned dataset manifests, deterministic source-family splitting,
exact-duplicate dedupe, a streaming shard reader and a resumable
deterministic shuffle, for Tigr-native ML/data workloads
(docs/05-ecosystem.md's `tigr_dataset` row). Built for the TigrAI/TANN
blueprint, wave P1 "local foundation".

**Status: NOT RELEASED.** Created locally at `E:\github\tigr_dataset`
(real git repo, local commits only), not pushed, no GitHub repo created, no
`daomai install` run, per this task's scope. See `update.json`'s `status`
field and `module/VENDORED.md`.

## What this is

- `dataset.DatasetManifest` / `dataset.ManifestEntry` - one row per accepted
  record: `record_id`, `source_family`, `content_hash` (sha256 hex of the
  record's exact UTF-8 text), `byte_len`, and its deterministic `split`.
- `dataset.deterministic_split(source_family, record_id, train_pct, val_pct)`
  - a pure function of its inputs (via a sha256-derived bucket), so the same
    `(source_family, record_id)` always lands in the same split, on any run,
    not a random draw.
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
exact test commands/results and stated gaps.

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
