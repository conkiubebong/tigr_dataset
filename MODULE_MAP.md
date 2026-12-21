# dataset module map

Import name: `dataset`

| File | Contents | Origin |
|------|----------|--------|
| `__init__.tg` | Public re-exports | Original, this module |
| `manifest.tg` | `DatasetManifest`, `ManifestEntry`, `MANIFEST_VERSION` | Original, this module |
| `dedupe.tg` | `DedupeIndex` - exact-duplicate detection by content hash | Original, this module |
| `split.tg` | `deterministic_split`, `SPLIT_TRAIN`/`SPLIT_VAL`/`SPLIT_TEST` | Original, this module |
| `jsonl.tg` | `Record`, `parse_record_line` - minimal strict-subset JSONL reader for this module's own 3-field shape | Original, this module (bounded-scanner approach modeled on `tigr_tokenizer`'s `_vocabjson.tg`, not copied from it - different fields/shape) |
| `shard.tg` | `ShardReader`, `ShardSetReader`, `open_shard` - streaming shard reader | Original, this module |
| `native_shard.tg` | `open_shard_native` - optional bounded UTF-8 file input for native Windows/Linux | Uses platform readers from `tigr_fs` |
| `shuffle.tg` | `ResumableShuffle`, `resume_from` - seeded resumable shuffle | Original, this module |
| `rng.tg` | `Rng` - pure SplitMix64 PRNG | Original, this module (fresh implementation of the public SplitMix64 algorithm; not copied from `compiler/rt/random.tg`, which is native-FFI-only and cannot run under `daomai run`) |
| `pipeline.tg` | `TokenizedRecord`, `tokenize_record` - the real `tigr_tokenizer` integration step | Original, this module |
| `_bytes.tg` | `utf8_bytes` - UTF-8 byte helper for hashing | Original, this module (same builtin-call pattern as `tigr_fs` v0.2.3's `tigrfs/types.tg` `utf8_bytes`, not vendored wholesale) |

This module vendors real (unmodified) source from `tigr_sha256` v0.4.0 under
`module/sha2/` + `module/sha256/`, and from `tigr_fs` v0.2.3 under
`module/tigrfs/` (these vendored fragments are unused, see
`module/VENDORED.md`). The optional native adapter uses the separate
`tigr_fs` source checkout for platform operations. The dataset pipeline
depends on `tigr_tokenizer` (F03's real local module,
`E:\github\tigr_tokenizer`) by `--path` reference only, read-only, never
copied.

## Public API

```tigr
import dataset

manifest = dataset.DatasetManifest()                 # default 80/10/10 split
digest = manifest.add_record(record_id, source_family, text)   # raises on duplicate id or duplicate content
entry = manifest.entries[record_id]                   # ManifestEntry: content_hash, byte_len, split

idx = dataset.DedupeIndex()
digest = idx.add(text)                                # registers; idx.is_new(digest) before calling tells you if it was new

split = dataset.deterministic_split(source_family, record_id)   # "train" | "val" | "test" for the whole source family

reader = dataset.ShardSetReader(["shard1.jsonl", "shard2.jsonl"])
while reader.has_next():
    record = reader.next()                            # dataset.Record: record_id, source_family, text
reader.close()

shuffle = dataset.ResumableShuffle(seed, n)
while shuffle.has_next():
    index = shuffle.next()
checkpoint = shuffle.checkpoint()
resumed = dataset.resume_from(seed, n, checkpoint)     # continues the same order

tok = tokenizer.load("vocab.json")                     # tigr_tokenizer
tokenized = dataset.tokenize_record(tok, record)        # TokenizedRecord: ids, starts, ends
```

See `E:\github\TigrClusterAI\work\discovery\F05-dataset.md` for the full
scope, test commands/results and gaps.
