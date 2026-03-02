# WebSci 2026 Reproducibility Package

This repository reproduces the visualizations and statistical analyses for the WebSci 2026 evaluation study.

## Included Analysis

- Main notebook: `GESIS_Methods_Hub_visualizations.ipynb`
- Input data: `correlation - all variables.csv`
- Output figures:
  - `error_distribution.png`
  - `success_rate.png`
  - `task_time.png`
  - `assistance_mentions.png`
- Output statistical tables:
  - `familiarity_descriptives_by_condition.csv`
  - `familiarity_kruskal_wallis.csv`
  - `spearman_rho_matrix_all_data.csv`
  - `spearman_p_matrix_all_data.csv`
  - `spearman_pairwise_all_data.csv`
  - `success_binary_contingency_table.csv`
  - `inferential_tests_by_condition.csv`
  - `tested_variables_descriptives_by_condition.csv`
  - `error_rate_dunn_pairwise.csv`

## Environment

Recommended: Python 3.10+.

Install dependencies:

```powershell
pip install pandas numpy scipy matplotlib seaborn jupyter ipykernel
```

## Reproduce Results

### Option A: Run interactively in Jupyter

Open and run all cells in:

`GESIS_Methods_Hub_visualizations.ipynb`

### Option B: Run from terminal (recommended for reproducibility)

```powershell
$env:JUPYTER_ALLOW_INSECURE_WRITES='true'
$env:JUPYTER_RUNTIME_DIR = "$PWD\\.jupyter_runtime"
$env:IPYTHONDIR = "$PWD\\.ipython"
jupyter nbconvert --to notebook --execute --inplace "GESIS_Methods_Hub_visualizations.ipynb"
```

This executes all cells and writes outputs back into the notebook and CSV/PNG files.

## Statistical Tests Implemented

- Success rate (binary): Chi-square test (`reproducibility(binary)`)
- Time on task: Kruskal-Wallis test
- Error rate/count (`error rate (Error Bs)`): Kruskal-Wallis test
- Post-hoc for error rate: Dunn pairwise comparisons
  - Comparisons: `A vs B`, `A vs C`, `B vs C`
  - Multiple-testing corrections: Holm and Bonferroni

## File Locking Note (OneDrive/Excel)

If a CSV is locked by another process, the notebook writes a fallback file with suffix:

`_fallback_YYYYMMDDTHHMMSS.csv`

Close the process locking the original file (often Excel or sync tooling), then rerun to overwrite canonical filenames.

## What to Commit to GitHub

Commit at minimum:

- `GESIS_Methods_Hub_visualizations.ipynb`
- `correlation - all variables.csv`
- `README.md`

Recommended to also commit reproducible outputs:

- All PNG and canonical CSV outputs listed above.

Do **not** commit temporary/lock artifacts, for example:

- `*_fallback_*.csv`
- `write_test_tmp.csv`
- local runtime folders like `.jupyter_runtime/` and `.ipython/`

## Minimal Verification After Run

After executing the notebook, verify:

- The notebook has executed cells (execution counts filled).
- `error_rate_dunn_pairwise.csv` contains exactly 3 comparisons (`A vs B`, `A vs C`, `B vs C`).
- `inferential_tests_by_condition.csv` contains 3 tests (Chi-square, Kruskal-Wallis for time, Kruskal-Wallis for error).
