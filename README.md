# Challenge 5 — Clustering Analysis (Group 7)

This repository contains a clustering analysis applied to an NYC incidents dataset (`NY2024.csv`). It includes preprocessing, PCA representations, multiple clustering algorithms (K-Means, DBSCAN, Agglomerative), and evaluation/visualization notebooks and artifacts.

**Contents**
- `workflow.ipynb` — end-to-end pipeline to run algorithms, search hyperparameters, and save results to `artifacts/tables` and `artifacts/models`.
- `best_run.ipynb` — loads best artifacts, compares seeds, generates cluster plots, and writes `artifacts/tables/best_run_results.csv`.
- `NY2024.csv` — input dataset (expected in repo root).
- `artifacts/` — generated outputs (models, plots, and result tables).

**Requirements**
- Python 3.14+ (project specifies `requires-python = ">=3.14"`)
- Dependencies (from `pyproject.toml`): `ipython`, `joblib`, `matplotlib`, `numpy`, `pandas`, `scikit-learn`, `scipy`

Install with pip (recommended inside a virtual environment):

```bash
python -m venv .venv
source .venv/Scripts/activate   # Windows: .venv\\Scripts\\activate
pip install --upgrade pip
pip install ipython joblib matplotlib numpy pandas scikit-learn scipy
```

Or with Poetry (if you use Poetry):

```bash
poetry install
```

**Quickstart**
1. Ensure `NY2024.csv` is present in the repository root.
2. Run `workflow.ipynb` (execute cells or run via Jupyter) to generate artifacts.
3. Run `best_run.ipynb` to load the best models/results, produce plots, and write `artifacts/tables/best_run_results.csv`.

Notes
- If `artifacts/tables` or `artifacts/models` are missing, run `workflow.ipynb` first.
- Notebooks save plots to `artifacts/plots` and models to `artifacts/models`.

License & Contact
- This project is prepared for the Challenge 5 group exercise. For questions, open an issue or contact the repository owner.
# Challenge_5_Group_7