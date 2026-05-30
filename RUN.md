# Reproduce results (Challenge 5)

Work from the repository root: Challenge_5_Group_7

Windows PowerShell example steps to create environment, install dependencies, and run the notebook end-to-end.

1) Create & activate a virtual environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

2) Install required Python packages

```powershell
pip install ipython joblib matplotlib numpy pandas scikit-learn scipy jupyter nbconvert
```

3) (Optional) Install extras from `pyproject.toml` via pip if you prefer

```powershell
pip install -e .
```

4) Count dataset rows (header excluded) using PowerShell

```powershell
$lines = (Get-Content .\NY2024.csv | Measure-Object -Line).Lines
Write-Output "Total lines (including header): $lines"
Write-Output "Records (rows excluding header): $($lines - 1)"
```

Or using Python

```powershell
python - <<'PY'
import pandas as pd
print('Loading CSV (may be slow for large files)...')
df = pd.read_csv('NY2024.csv', low_memory=False)
print(f'Records: {len(df):,}')
print(f'Columns: {len(df.columns)}')
PY
```

5) Execute the notebook end-to-end to regenerate figures, models, and result tables

```powershell
jupyter nbconvert --to notebook --execute workflow.ipynb --ExecutePreprocessor.timeout=1200 --output workflow.ipynb
```

This will run `workflow.ipynb` in-place and produce/overwrite artifacts in `artifacts/plots`, `artifacts/models`, and `artifacts/tables`. The notebook prints dataset sizes and the selected best configurations.

6) If you prefer interactive exploration, start Jupyter Lab / Notebook:

```powershell
jupyter lab
# or
jupyter notebook
```

7) After running, update `CHECKLIST.md` with the exact dataset URL and the record count printed by the notebook or by the commands above.

5b) Run the condensed "best-run" notebook (faster: runs only chosen best configurations and saves final tables/figures):

```powershell
jupyter nbconvert --to notebook --execute best_run.ipynb --ExecutePreprocessor.timeout=1200 --output best_run.ipynb
```

This will create `artifacts/tables/best_run_results.csv` and `artifacts/plots/best_*` images.

Troubleshooting
- If the CSV is very large and operations are slow, use the sampling settings in the notebook (`KMEANS_SAMPLE_SIZE`, `DBSCAN_TUNE_SAMPLE_SIZE`, `HIERARCHICAL_SAMPLE_SIZE`) to reduce memory/time requirements.
- If the notebook times out during `nbconvert`, increase `--ExecutePreprocessor.timeout` value.
