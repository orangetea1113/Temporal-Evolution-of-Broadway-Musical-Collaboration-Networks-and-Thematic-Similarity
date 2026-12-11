# Temporal Evolution of Broadway Musical Collaboration Networks and Thematic Similarity

SI 671 course project. The project studies how the collaboration networks of Broadway musical creators changed between 1920 and 2026, whether musicals that share creators also share themes, and how musical themes changed over time.

## Research questions

1. **RQ1** – How have collaboration networks among Broadway musical creators evolved over time?
2. **RQ2** – Are musicals with overlapping creative teams more likely to share similar themes?
3. **RQ3** – How have musical themes changed over time?

## Repository structure

```
musical.ipynb          all code, from data collection to figures
requirements.txt       Python dependencies
data/
  raw/                 cached API responses (104 list pages, 1,742 work records, ~19 MB)
  processed/           cleaned tables written by the notebook: works.csv, credits.csv, themes.csv
figures/               figures written by the notebook
proposal.md / .pdf     project proposal
report.pdf / .tex      final report (LaTeX source compiles with figures/)
```

## Data

- Source: [The Drama Nerds Database API](https://www.dramanerds.com/api/v1/) (no API key; CC0-1.0). Data retrieved in November 2026.
- Scope: original musicals (`form == "musical"`) first produced in 1920 or later. A work is included when its record has creative credits with a composer or lyricist and a director. Later records with the same title and the same writers as an earlier work (revivals or return engagements) are excluded.
- Result: 1,574 musicals, 670 included, 1,412 creators in the included works. 616 included works have at least one content theme.
- The database does not guarantee stable identifiers and keeps changing, so the cached responses in `data/raw/` are the reference data for this project.

## Setup

Python 3.10 or later.

```bash
pip install -r requirements.txt
jupyter notebook musical.ipynb
```

The first run downloads the sentence-transformers model `all-MiniLM-L6-v2` (about 90 MB) from Hugging Face, so it needs an internet connection.

## Running

Run all cells in order (Run All). With the cached data this takes about 3–5 minutes; the slowest cells are the small-world baseline in RQ1 and the permutation tests in RQ2.

- `OFFLINE = True` (default) in the Setup cell makes the notebook use only `data/raw/` and never call the API, which reproduces the reported results exactly.
- With `OFFLINE = False`, any record missing from `data/raw/` is fetched from the API (rate limited to about one request per second). Deleting `data/raw/` and re-crawling takes about 30 minutes and may give slightly different data.
- All random steps use the seed `SEED = 671`.

## Notebook sections

| Section | What it does |
|---|---|
| Setup | Imports, paths, periods, plotting style |
| Data collection | Fetches and caches the work list and work details |
| Data cleaning | Cleans creator names (fragments, split joint credits, mixed-in notes, non-person entries), applies inclusion rules, excludes revivals, writes `data/processed/`, shows a coverage audit by decade |
| Load processed data | Reads the cleaned tables and assigns periods (1920–39, 1940–59, 1960–79, 1980–99, 2000–26) |
| RQ1 | Work–creator bipartite graph projected to a weighted creator network per period; network metrics with equal-size resampling (each draw takes 80% of the smallest period's works); small-world test against a bipartite null model; central creators; core network plots; recurring partnerships; roles of brokers; robustness checks (sliding windows, excluding likely posthumous credits) |
| Theme categorization | Normalizes theme tags, embeds them with sentence-transformers, assigns each tag to one of 27 categories by similarity to seed-tag prototypes, with manual corrections for low-confidence tags |
| RQ2 | Creator overlap vs. theme similarity for all same-period work pairs; three similarity measures; within-period permutation tests; shared writers vs. shared directors/choreographers |
| RQ3 | Share of works with each theme category per period; Cochran–Armitage trend tests with Benjamini–Hochberg FDR; theme co-occurrence (lift), overall and by era |
| Synthesis | Repeat collaboration vs. within-period theme similarity over time |

## Figures

| File | Content |
|---|---|
| `rq1_period_metrics.png` | Six network metrics by period with 95% resampling intervals |
| `rq1_networks.png` | Core collaboration network of each period, colored by creator role |
| `rq1_partnerships.png` | Timeline of the top recurring partnerships |
| `rq1_broker_roles.png` | Share of directors/choreographers among top brokers vs. all creators |
| `rq2_similarity.png` | Theme similarity of work pairs by type of creator overlap, against permutation ranges |
| `rq3_significant_trends.png` | Theme categories with a significant trend |
| `synthesis_partnerships_vs_themes.png` | Repeat-tie share and within-period theme similarity over time |

## Limitations

- Only about 44% of the musicals have full records, and full records favour well-known productions, especially before 1940.
- Some credits are posthumous adaptations of earlier material; a robustness check that removes them leaves the RQ1 trends unchanged.
- Themes are database annotations, and later works are annotated with more themes.
- Theme categories rely on seed tags and manual review of low-confidence assignments.
- All results are associations, not causal effects.

## Attribution

Data: The Drama Nerds Database (CC0-1.0).
