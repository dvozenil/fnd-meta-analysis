# FND neuroimaging: systematic review and coordinate-based meta-analysis

Project repository for *Neuroimaging findings in adult functional neurological disorder: a systematic review and coordinate-based meta-analysis*. The review synthesizes whole-brain peak coordinates with activation likelihood estimation (ALE) in NiMARE, with structured narrative synthesis where ALE cannot be run.

## Where things are

| | |
|---|---|
| **Protocol (v1.0)** | [Zenodo, DOI 10.5281/zenodo.25063171](https://doi.org/10.5281/zenodo.25063171) — published 14 December 2026, CC BY 4.0 |
| **Registration** | PROSPERO, under the review title — submitted 15 December 2026 (awaiting approval); CRD number to be added once issued |
| **Search strings and screening corpus (31 July 2026 search)** | [`data/screening_corpus_2026-07-31/`](data/screening_corpus_2026-07-31/README.md); the protocol links the pinned commit `e7a355d` |
| **Search and deduplication code** | `fnd_meta_search.py`, `dedup_asysd.py` (documented below) |
| **Team and collaborators** | Listed in the protocol |

The protocol on Zenodo is the protocol of record. Where anything in this repository differs from it, the protocol applies.

## Status

Database searches (inception to 31 July 2026), deduplication and title/abstract screening are complete: 7,088 raw records, 3,472 after deduplication, 319 advanced to full-text assessment. Full-text assessment, citation checking, extraction, appraisal and synthesis have not started. *(Update this section as stages complete.)*

## Screening in the registered review

Title/abstract screening followed the protocol: two reviewers screened all 3,472 records independently in separate ASReview projects without early stopping, and a third reviewer resolved disagreements. Counts, agreement statistics and the handling of edge cases are in the protocol and in the corpus README.

No LLM was used to make any screening decision in the registered review. An LLM-assisted screening tool (`prompts/`, `scripts/llm_screen_abstracts.py`) was developed and tested against two published gold standards while the pipeline was being built; the tests are documented in `validation/`. It may be run later as a separate supplementary investigation if time permits, and would then be reported separately from the registered workflow.

## Repository contents

```
fnd_meta_search.py              # search script (PubMed, Europe PMC, Web of Science, Scopus; PsycINFO manual)
dedup_asysd.py                  # ASySD-class deduplication (author + abstract similarity)
search_configs/                 # YAML search configurations
data/
  screening_corpus_2026-07-31/  # raw exports, queries, PRISMA metadata, adjudicated corpus (3,472 records)
docs/
  reusing-the-pipeline.md       # how to configure and run searches via YAML + --db
  archive/                      # superseded planning documents (see note below)
tests/, test_dedup_asysd.py     # parser and deduplication unit tests
validation/                     # pipeline-development benchmarks (frozen; see validation/README.md)
prompts/, scripts/              # screening-tool development material, not used in the registered review
requirements.txt, .env.example
```

## Search script

`fnd_meta_search.py` queries PubMed, Europe PMC, Web of Science, and Scopus via their APIs. PsycINFO has no REST API and is searched manually via EBSCOhost. The script supports a **two-phase workflow**: run all searches first, collect manual exports, then deduplicate everything at once.

### Quick start

```bash
# Phase 1: Run searches (API databases only, no dedup)
python fnd_meta_search.py --full --no-dedup

# (human: run EBSCOhost PsycINFO query from queries.txt, drop CSV into output dir)
# (human: run WoS query from queries.txt if API unavailable, drop RIS into output dir)

# Phase 2: Deduplicate all sources and export final PRISMA artifacts
python fnd_meta_search.py --dedup fnd_search_YYYYMMDD_HHMMSS/

# Or run everything in one pass (API databases only, no manual imports)
python fnd_meta_search.py --full
```

### Search modes

```bash
# Full track: inception to present (the mode used for the registered search)
python fnd_meta_search.py --full

# Functional track: 2015 onward
python fnd_meta_search.py --update

# Non-interactive mode (skip confirmation prompts)
python fnd_meta_search.py --full --auto

# Choose deduplication algorithm (default: asysd)
python fnd_meta_search.py --full --dedup-algo simple   # DOI + title-hash only
python fnd_meta_search.py --full --dedup-algo asysd    # ASySD-class (default)

# Use a custom YAML config instead of a mode flag
python fnd_meta_search.py --terms my_project.yaml --auto
```

The benchmark modes `--os_validation`, `--os_table_recall` and `--ludwig_validation` belong to the pipeline-development archive in `validation/` and are not part of the registered review.

> **YAML search configs and `--db` selection.** The term lists are externalized into YAML files under `search_configs/`, and the mode flags are thin wrappers that load them. You can supply your own config with `--terms <path>` (takes precedence over the mode flags) and narrow which databases execute with the repeatable `--db` flag. See [docs/reusing-the-pipeline.md](docs/reusing-the-pipeline.md) for the config schema, per-database syntax overrides, and a worked example.

### Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Put API keys in .env at the repo root. Start from:
cp .env.example .env
```

The search script loads `.env` automatically. Required keys:

| Variable | Required for | Notes |
|---|---|---|
| `NCBI_EMAIL` | PubMed | NCBI requires a contact email; API key optional (10 req/s vs 3 req/s) |
| `SCOPUS_API_KEY` | Scopus | Elsevier Developer Portal; also enables abstract + full author retrieval |
| `WOS_API_KEY` | Web of Science | Requires institutional WoS license; rarely available, so the script generates a manual query file instead |

### Scopus enrichment

The Scopus search API returns bibliographic metadata (title, DOI, year, journal) but only the first author (`dc:creator`). When using the COMPLETE search view, abstracts (`dc:description`) are included for ~88% of records. The script enriches the remaining records via the Elsevier Abstract Retrieval API, which also fills in the **full author list** needed for dedup matching.

### Cross-database abstract recovery

After all databases are fetched (and Scopus enrichment is done), the pipeline runs a cross-database abstract recovery pass for any records still missing abstracts:

1. **PubMed efetch by PMID**: for PubMed records that came back without an abstract
2. **PubMed title search, then efetch**: for non-PubMed records (Scopus, WoS, PsycInfo, Europe PMC) whose title can be found in PubMed
3. **Europe PMC title search**: broader coverage including conference papers

This runs **before** deduplication so the similarity matcher has maximum text. Typical recovery rate: ~20% of empty abstracts recovered.

### Deduplication

Two algorithms are available via `--dedup-algo`:

- **ASySD-class** (default): uses `rapidfuzz` fuzzy string matching on author lists and abstracts to detect duplicates across databases, plus DOI matching. Handles cross-database duplicates (e.g., PubMed/Scopus overlap) that simple DOI matching misses when DOIs are absent.
- **Simple**: DOI-normalized match + title+year hash. Faster but misses records without DOIs or with variant titles.

### Two-phase workflow

When manual database exports are involved (PsycINFO via EBSCOhost, or WoS when the API is unavailable), use the split workflow:

```bash
# Phase 1: Search only, save raw CSVs and manual queries
python fnd_meta_search.py --full --no-dedup

# (Add EBSCOhost CSV exports and/or WoS RIS exports to the output directory)

# Phase 2: Dedup all sources and export final artifacts
python fnd_meta_search.py --dedup fnd_search_YYYYMMDD_HHMMSS/
```

The dedup phase auto-discovers all sources in the directory:

- `raw_*.csv`: API exports (Record schema)
- `EBSCO*.csv`: EBSCOhost exports (PsycINFO / PsycArticles format)
- `*.ris`: RIS files (WoS or other manual exports)

Multiple RIS files from the same database are automatically combined. The dedup can be re-run safely: it skips manual export files when their corresponding `raw_<db>.csv` already has data.

### Output

Each run creates a timestamped folder (`fnd_search_YYYYMMDD_HHMMSS/`) containing:

- `queries.json`: exact Boolean strings used (reproducibility anchor)
- `queries.txt`: human-readable query file for copy-paste into manual databases
- `raw_<database>.csv`: per-database results before dedup (includes manual imports after dedup phase)
- `records_deduplicated.csv`: unified deduplicated records
- `records_deduplicated.ris`: RIS export for Rayyan / ASReview / Covidence / EndNote
- `maybe_pairs.csv`: uncertain duplicate pairs flagged for human review (ASySD only)
- `prisma_search_metadata.json`: PRISMA flow diagram numbers
- `search_log.txt`: full execution log

The generated raw screening outputs are not committed by default; the committed corpus for the registered search is documented in [data/README.md](data/README.md).

## Reproducing the registered search

The 31 July 2026 search is archived in [`data/screening_corpus_2026-07-31/`](data/screening_corpus_2026-07-31/README.md). Deduplication is exactly reproducible from the archived raw files; the search itself is method-reproducible but not byte-identical, because the database APIs change over time. See the corpus README for the run identity, regeneration notes and the adjudication log.

## Note on older documents

Planning documents written before the protocol was finalized (for example `docs/archive/prospero_protocol_neuroimaging.md` and `docs/archive/repo_cleanup_and_next_steps.md`) describe earlier plans, including LLM-assisted screening as part of the main workflow, that the registered protocol does not use. They are kept in `docs/archive/` for history only.

## Prior work

This review sits alongside Boeckle et al. (2016), McSweeney et al. (2017), Mavroudis et al. (2024), Homayoun et al. (2026) and Butler et al. (2026); the protocol describes how it differs from each.

## License and citation

Code (Python scripts, tests, YAML search configurations) is MIT licensed — see `LICENSE`. Documentation, the protocol text, archived documents and the screening corpus are CC BY 4.0 — see `LICENSE-CC-BY-4.0.md`. Citation metadata is in `CITATION.cff`; please cite the protocol (DOI 10.5281/zenodo.25063171) and, once published, the review itself.
