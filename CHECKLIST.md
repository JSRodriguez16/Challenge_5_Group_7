# Challenge 5 — Submission Checklist

Dataset:
- Name: NY2024.csv (local copy in repository root)
- Source: NYC Open Data (NYPD incident records or equivalent) — please include the original download URL here if you track provenance.
- Number of records: (run instructions in `RUN.md` to compute exact count for your local copy)

Features:
- Raw features used after preprocessing: 51 (mixed numeric + categorical features used in the notebook preprocessing pipeline)
- Representation used for final experiments: PCA-90 (PCA retaining 90% explained variance)
- Number of PCA components retained (PCA-90): aprox. 16

Final hyperparameters (best configurations selected):
- K-Means (MiniBatchKMeans on PCA-90): `k = 2`, `random_state = 42`, `batch_size = 4096`, `n_init = auto`, `max_iter = 200`
- DBSCAN (on PCA-90): `eps = 1.7937539592271734`, `min_samples = 20`
- Agglomerative (Hierarchical, on PCA-90 with label propagation): `linkage = average`, `k = 2`

Required metrics for best configuration of each algorithm (internal validation):
- K-Means (PCA-90, k=2): Silhouette: 0.3384974142529119, Davies–Bouldin: 1.5210715471420353, Calinski–Harabasz: 27235.248451081734

- DBSCAN (PCA-90, eps ≈ 1.7938, min_samples=20): Silhouette: 0.1800388199252005, Davies–Bouldin: 1.7169625685259053, Calinski–Harabasz: 2182.701178814603, Noise fraction: 2.98%

- Agglomerative Hierarchical (PCA-90, average linkage, k=2): Silhouette: 0.8786662839530913, Davies–Bouldin: 0.08480348803071107, Calinski–Harabasz: 116.42523264524878

Reproducibility artifacts included in repo:
- Notebook: `workflow.ipynb` (end-to-end pipeline: preprocessing, PCA, hyperparameter sweeps, model selection, visualisations)
- Environment spec: `pyproject.toml` (listed dependencies)
- Saved models: `artifacts/models/best_kmeans_pca90.joblib`, `artifacts/models/best_dbscan_pca90.joblib`
- Plots: `artifacts/plots/hyperparameter_analysis.png`, `kmeans_pca2d.png`, `dbscan_pca2d.png`, `hierarchical_pca2d.png`
- Results tables: `artifacts/tables/kmeans_result.csv`, `dbscan_result.csv`, `hierarchical_result.csv`
- Best-run notebook: `best_run.ipynb` — reproducible single-best configurations; produces `artifacts/tables/best_run_results.csv` and updated figures in `artifacts/plots`.

Short comparison:

Hierarchical (agglomerative) clustering achieved the strongest internal separation on the PCA-90 representation (silhouette 0.879, Davies–Bouldin 0.085), indicating a clear two-way partition aligned with operational incident characteristics (status, temporal patterns). K‑Means produced a moderate-quality, interpretable two-cluster partition (silhouette 0.338) with very high between-cluster variance (Calinski–Harabasz), useful when centroid-based descriptions are needed, also, DBSCAN identified density-connected regions and a small noise fraction (2.98%); its lower silhouette (0.180) reflects conservative clustering that isolates high-confidence dense regions and flags outliers, the choice depends on the application: use hierarchical methods when multi-resolution structure and tight separation are desired; prefer K‑Means for concise centroid-based partitions and interpretability; use DBSCAN to detect anomalies and arbitrary-shaped dense regions without committing to k. All conclusions are reported on the PCA-90 representation and documented in the paper and notebook.
