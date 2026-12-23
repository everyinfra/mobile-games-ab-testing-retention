# Mobile Games A/B Testing & Player Retention Benchmark (90K+ Players)

> Classic Cookie Cats mobile game A/B experiment dataset measuring Day-1 and Day-7 retention across 90K+ players — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-90,189-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`90,189` total rows, `0.4 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/mobile-games-ab-testing-retention/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `cookie_cats.parquet` | 90,189 | 0.44 MB | [Download Parquet](https://github.com/everyinfra/mobile-games-ab-testing-retention/release |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `cookie_cats.parquet` | 90,189 | 0.44 MB | userid, version, sum_gamerounds, retention_1, retention_7 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/mobile-games-ab-testing-retention/releases/download/v2026.12/cookie_cats.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("cookie_cats.parquet")
```

## Schema Preview (`cookie_cats.parquet`)

| Column | Parquet Type |
| --- | --- |
| `userid` | `VARCHAR` |
| `version` | `VARCHAR` |
| `sum_gamerounds` | `VARCHAR` |
| `retention_1` | `VARCHAR` |
| `retention_7` | `VARCHAR` |

## Query Live Updates Directly from AI Agents & API

Use these Parquet files for historical baselines, and query today's live incremental records straight via [EveryInfra Unified Data API & MCP](https://everyinfra.com/?ref=g3-gh-abtest-b&utm_source=github&utm_medium=dataset&utm_campaign=mobile-games-ab-testing-retention) — Benchmark growth experiments and collect live user feedback across 156 platforms (1,595 APIs).

```bash
export EVERYINFRA_API_KEY="your_key"
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset mursideyarkin/mobile-games-ab-testing-cookie-cats and original public platform records) and enriched with reproducible refresh tooling._
