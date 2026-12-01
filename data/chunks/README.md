# Chunks

Generated locally by `ingest/chunkers.py` from `data/processed/docs.jsonl`.
The `.jsonl` files are gitignored; this README documents the three strategies
used by the chunking/retrieval ablation.

| File | Strategy | One chunk contains | `doc_id` mapping |
|---|---|---|---|
| `chunks_semantic.jsonl` | semantic / per-document (production) | exactly one knowledge item | `doc_id` is the source document |
| `chunks_heading.jsonl` | subject + type groups | all items of one `subject`/`type` | `doc_ids` lists every source document |
| `chunks_fixed.jsonl` | fixed-length sliding window | a character window, possibly spanning documents | `doc_ids` lists every overlapped document |

## Fields

```json
{
  "chunk_id": "semantic_0001",
  "doc_id": "hero_900_skill_0",
  "doc_ids": ["hero_900_skill_0"],
  "strategy": "semantic",
  "text": "...",
  "subject": "云舟",
  "type": "技能",
  "version": "synthetic",
  "source_url": "https://example.com/hero/900"
}
```

`doc_id` / `doc_ids` are what let retrieval results map back to citations and to
the evaluation's gold documents.

## Rebuild

```bash
# requires data/processed/docs.jsonl (not distributed)
uv run python ingest/chunkers.py
```

The production setting is `semantic` chunks + hybrid retrieval; see
[`docs/evaluation.md`](../../docs/evaluation.md) for the ablation and the
measurement caveats.
