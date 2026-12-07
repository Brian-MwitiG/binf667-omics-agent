# omics-agent (notebook edition)

All code lives in Jupyter notebooks. Open them in order; each one loads the previous notebook with
`%run -i` (skipping its demo cells), so any notebook can be opened on its own and run top to bottom.

| Notebook | Contents |
| --- | --- |
| `01_setup_and_data` | configuration (one YAML block), data loading, ID detection, output schema, term normalisation |
| `02_tools` | run state, tool wrapper, the 5 tools, offline fallbacks, `download_resources()` |
| `03_llm_and_prompts` | prompt templates, Gemini client, scripted fake, judge clients |
| `04_control_baseline_agent` | fixed pipeline (control), baseline LLM, agent loop + live demo on one dataset |
| `05_evaluation` | matching (strict/fuzzy/semantic), metrics, evidence checks E1–E5, statistics |
| `06_experiments` | the 12 configurations and the resumable runner |
| `07_scoring_and_analysis` | attainable recall, scoring, judge validation, RQ1–RQ3 tables and figures |
| `08_offline_checks` | 33 checks + the whole study end to end in a synthetic world (no internet, no keys) |

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env        # GEMINI_API_KEY + ANTHROPIC_API_KEY (or OPENAI_API_KEY) for the judge
jupyter lab
```

1. Run **08_offline_checks** first: everything should print PASS.
2. In **01**, edit `CONFIG_YAML`: `llm.model_id` (confirm the exact Gemini API ID), `judge.provider`, `judge.model_id`.
3. Run **02** once (downloads HGNC, Enrichr libraries, Reactome hierarchy), then **03** and **04** on HCM.
4. Freeze the configuration, then **06** (`run_experiments(["primary"])`, later `["ablation"]`) and **07**.

Data: `data/gdb/` (GDB ground truth, commit in `COMMIT.txt`); `data/test_fixtures/` (small files for the checks).
Outputs: `runs/` (one JSON per run + JSONL traces), `results/` (CSVs, figures, SUMMARY.md), `cache/`.
