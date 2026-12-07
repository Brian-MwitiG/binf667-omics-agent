# Does tool access improve an LLM's pathway enrichment analysis?

BINF 667 (Fall 2026) final project. We compare a Gemini LLM alone, a fixed Enrichr pipeline, and a tool-augmented Gemini agent on the 8 datasets of the Grounded Discovery Bench (GDB; 30 ground-truth pathways), and measure (RQ1) recall of the ground-truth pathways, (RQ2) which tools matter, and (RQ3) how many reported pathways the data do not support.

**Main result:** the agent's recall@10 was 0.31 against 0.49 for the LLM alone (difference −0.18, 95% CI −0.27 to −0.09) and 0.26 for the fixed pipeline. The agent halved unsupported pathways (0.45 vs 0.91). Full report: `report/BINF667_Final_Report.docx`; slides: `report/BINF667_Omics_Agent_Final.pptx`.

---

## Repository layout

```
.
├── 01_setup_and_data.ipynb          configuration, GDB data, frozen libraries
├── 02_tools.ipynb                   the five tools + submit_answer
├── 03_llm_and_prompts.ipynb         Gemini client, prompts, output schema
├── 04_control_baseline_agent.ipynb  P (pipeline), B0/B0-nc (LLM alone), agent loop
├── 05_evaluation.ipynb              matching (strict/fuzzy/semantic) + evidence checks E1–E5
├── 06_experiments.ipynb             runs every configuration (parallel, resumable)
├── 07_scoring_and_analysis.ipynb    scoring, main tables, paired statistics, ablations, figures
├── 07b_extraanalysis.ipynb          post-hoc analyses + semantic-threshold sweep
├── 08_offline_checks.ipynb          33 offline checks + synthetic end-to-end run (no network)
├── visualisation.ipynb              figures for the report and slides
├── data/
│   ├── gdb/                         GDB gene lists and ground truth (commit in COMMIT.txt)
│   ├── libraries/                   frozen gene-set libraries + MANIFEST.json
│   └── test_fixtures/               small files for the offline checks
├── runs/                            one JSON record + JSONL trace per run (304 runs)
├── results/                         tables (CSV), figures (PNG), SUMMARY.md, SUMMARY_extra.md
│   └── slides/                      presentation figures
├── report/                          Full report: report/BINF667_Final_Report.pdf
├── requirements.txt
├── .env.example                     name of the required key, no value
└── .gitignore
```

## Setup

Python 3.11 or later.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # then add your keys to .env
```

`.env` needs:

```
GEMINI_API_KEY=...
```

Never commit `.env`. It is listed in `.gitignore` together with `.venv/`, `__pycache__/`, `.ipynb_checkpoints/`, `cache/`, `runs/_notebook/` and `runs_dryrun/`.

Enrichr, Reactome, STRING, HGNC and Ensembl are public APIs and need no key.

## How to reproduce

### Option A: check the analysis without new API calls (minutes, free)

The 304 run records are in `runs/`. Run, in order:

1. `08_offline_checks` — offline checks and synthetic run (confirms the install works).
2. `07_scoring_and_analysis` — scores all runs and writes the main tables and figures.
3. `07b_extraanalysis` — post-hoc analyses. The threshold sweep reuses `cache/term_embeddings.json` if present; otherwise it calls the Gemini embedding API.
4. `visualisation` — figures (optional).

This reproduces every number in the report exactly.

### Option B: re-run the experiments (hours, uses Gemini credits)

1. `08_offline_checks` — offline checks.
2. `06_experiments` — in the switches cell set `RUN_PRIMARY=True` (B0, B0-nc, P, A-full) and then `RUN_ABLATION=True` (8 ablation configurations). Runs execute `N_WORKERS=3` at a time and skip runs already saved, so an interrupted run can be restarted. The runner stops cleanly on quota errors (HTTP 402/429); failed runs are not saved.
3. `07_scoring_and_analysis`, `07b_extraanalysis`, then `visualisation`.

Tool responses are cached and library versions frozen, but model calls are not cached. A re-run therefore gives close but not identical numbers; seeds (11, 22, 33, 44, 55) and temperature 0.2 are fixed.

## Experimental design

| Configuration | Tools | Repeats |
|---|---|---|
| B0 (LLM alone) | none | 5 |
| B0-nc (no phenotype context) | none | 3 |
| P (fixed Enrichr pipeline, no LLM) | Enrichr + ID mapping, fixed order | 1 |
| A-full (agent) | all five | 5 |
| A-E, A-R, A-EM (add one) | Enrichr; Reactome; Enrichr + mapping | 3 each |
| A-full-E/-R/-G/-M/-X (leave one out) | all but one | 3 each |

Agent limits: 12 tool calls, 150,000 tokens, forced submission at the limit.
Primary metric: recall@10 with semantic matching (gemini-embedding-2, cosine ≥ 0.80), fixed in advance.
Statistics: paired over the 8 datasets; bootstrap 95% CI (10,000 resamples), wins/ties/losses, two-sided Wilcoxon, Holm across ablations.

## Where each report item comes from

| Report item | File (in `results/`) | Notebook |
|---|---|---|
| Table 7, attainable recall | `attainable.csv` | 07_scoring_and_analysis |
| Table 8, main results | `table_main.csv` | 07_scoring_and_analysis |
| Table 9, paired comparisons | `rq1_comparisons.csv` | 07_scoring_and_analysis |
| Table 10, attainable split | `extra_attainable_split.csv` | 07b_extraanalysis |
| Table 11, ablations; Figure 3 | `rq2_ablation.csv`, `fig_ablation.png` | 07_scoring_and_analysis |
| Table 12, tool use | `tool_usage.csv`, `run_metrics.csv` | 07_scoring_and_analysis |
| Table 13, evidence checks | `table_main.csv` (evidence columns) | 07_scoring_and_analysis |
| Table 14, error taxonomy | `error_taxonomy.csv` | 07_scoring_and_analysis |
| Table 15, term outcomes | `extra_term_outcome_counts.csv` | 07b_extraanalysis |
| Figure 2, recall per dataset | `fig_recall_heatmap.png` | 07_scoring_and_analysis |
| Gains/losses vs B0 | `rq3_gain_loss.csv`, `rq3_unsupported_removed.csv` | 07_scoring_and_analysis |
| Threshold sensitivity | `threshold_sensitivity.csv` | 07b_extraanalysis |
| Library breakdown | `extra_source_breakdown.csv` | 07b_extraanalysis |
| Slide figures | `slides/*.png` | visualisation |

## Troubleshooting

- **`PermissionError` / `OSError [Errno 22]` when saving a CSV or PNG (Windows):** the file is open in Excel or an image viewer. Close it and re-run the cell.
- **`402 RESOURCE_EXHAUSTED` or `429`:** Gemini credits or rate limit. Top up or wait, then re-run `06`; completed runs are skipped.
- **`NameError` after a kernel restart:** re-run the notebook from the top (or the cell that loads the result tables).
- **Reactome errors:** the service occasionally fails; errors are logged in each run record and counted in the report.

## Data and licences

GDB data: [github.com/NIH-NEI/gdb](https://github.com/NIH-NEI/gdb) (Nagarajan et al., *Cell Reports Methods* 2026, doi:10.1016/j.crmeth.2026.101503). Gene-set libraries from Enrichr (KEGG, Reactome, GO Biological Process, WikiPathways, MSigDB Hallmark, ChEA, TRRUST) are used under their respective terms.

