# Data

This repository does **not** ship the Honor of Kings corpus. It ships the
ingestion/chunking code, the expected schema, and a tiny synthetic sample so the
pipeline is readable without redistributing third-party text.

## Layout

```text
data/
├── sample/docs.sample.jsonl      # committed: 3 synthetic documents
├── processed/docs.jsonl          # local only (gitignored): cleaned corpus
├── chunks/chunks_semantic.jsonl  # local only (gitignored)
├── chunks/chunks_heading.jsonl   # local only (gitignored)
├── chunks/chunks_fixed.jsonl     # local only (gitignored)
└── raw/                          # local only (gitignored): crawl output
```

`data/chunks/` keeps a `README.md` that documents the three chunking strategies;
the generated `.jsonl` files stay local.

## Document schema

Each line of `data/processed/docs.jsonl` is one knowledge item:

```json
{
  "doc_id": "hero_900_skill_0",
  "subject": "云舟",
  "type": "技能",
  "text": "云舟的被动「示例被动」，冷却值：0，消耗：0。这是一条合成示例。",
  "source_url": "https://example.com/hero/900",
  "version": "synthetic"
}
```

See [`sample/docs.sample.jsonl`](sample/docs.sample.jsonl) for a minimal,
clearly synthetic example.

## Build

Put a corpus you have the right to use at `data/processed/docs.jsonl`, then:

```bash
uv run python ingest/chunkers.py   # writes data/chunks/*.jsonl
uv run python ingest/build_index.py  # requires EMBED_API_KEY; writes chroma_db/
```

For a smoke test, start from the synthetic sample:

```bash
mkdir -p data/processed
cp data/sample/docs.sample.jsonl data/processed/docs.jsonl
uv run python ingest/chunkers.py
```

## Copyright

Honor of Kings (王者荣耀) and its game text belong to Tencent. The corpus is
**not** part of this repository and is **not** covered by the MIT license. If you
add data locally, make sure you have the right to use it. See `NOTICE`.
