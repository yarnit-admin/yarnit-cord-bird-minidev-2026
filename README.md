# Yarnit CORD (v1) on BIRD Mini-Dev 2026

| | SQLite | MySQL | PostgreSQL | Overall |
|---|---:|---:|---:|---:|
| Execution accuracy (EX) | 93.20 | 87.20 | 92.40 | **90.93** |
| Soft-F1 | 92.41 | 85.77 | 91.54 | **89.91** |

Dataset: `birdsql/bird_mini_dev` (`Mini-Dev 1024`, revision `colleague_review_fixes_20261025`), 500 questions per dialect, with BIRD's `evidence`.

## Method

- **Overview.** Yarnit CORD (Contextual Orchestration and Reasoning over Data for Model-Efficient Text-to-SQL) is a proprietary multi-stage Text-to-SQL pipeline executed identically across SQLite, MySQL, and PostgreSQL.
- **Schema and data grounding.** Combines offline schema/value profiling with bounded read-only database inspection so the generator sees verified table relationships, null behavior, and stored literal formats before writing SQL. Reference SQL and ground-truth outputs are never shown to the system.
- **Multi-path synthesis and verification.** Generates four SQL candidates from distinct reasoning paths, checks and repairs syntax or runtime failures on read-only connections, and groups candidates by execution results for final selection.
- **Models.** Gemini 4 (`gemini-4-hydrogen` across schema linking, database inspection, candidate generation, repair, and pairwise selection, with `gemini-4-carbon` fallback). No fine-tuning and no BIRD training examples are used.

## Scoring

`predict_mini_dev_<dialect>.json` holds the 500 predicted queries per dialect in BIRD's format (`SQL\t----- bird -----\tdb_id`). Scoring all three files with BIRD's `evaluation_ex.py` and `evaluation_f1.py` against live SQLite, MySQL 8.0, and PostgreSQL 16 (30-second timeout per query) gives 466, 436, and 462 exact matches out of 500 (`93.20%`, `87.20%`, `92.40%`). Running `evaluation_ex.py` twice per dialect produces identical results.

## Files

- `predict_mini_dev_sqlite.json`
- `predict_mini_dev_mysql.json`
- `predict_mini_dev_postgresql.json`

The Yarnit CORD runtime and orchestration codebase are proprietary and remain private.

## Limits

This submission covers one evaluation run per dialect using BIRD's `evidence` field. Because the pipeline performs read-only database inspection, multi-path generation, and execution-based selection, median latency is roughly 28-40s per question (~$0.116 per query across tested workloads).
