# Zero-Trust Network Scoring — UNSW-NB15 Flow Classification

Score network flows for a zero-trust policy: each flow is classified normal vs attack, and the predicted probability of "normal" is its trust score.

## Results

| Model | Test accuracy | Precision (macro) | Recall (macro) | F1 (macro) | ROC-AUC | CV accuracy (3-fold) |
|---|---|---|---|---|---|---|
| **XGBoost** | **0.9695** | 0.9698 | 0.9681 | 0.9689 | 0.9950 | **0.961** |
| HistGradientBoosting | 0.9679 | 0.9680 | 0.9666 | 0.9673 | 0.9945 | — |
| RandomForest | 0.9591 | 0.9586 | 0.9582 | 0.9584 | 0.9935 | — |
| LogisticRegression | 0.8917 | 0.8903 | 0.8888 | 0.8895 | 0.9598 | — |

- Test set: **3,084 held-out flows** (1,748 normal, 1,336 attack), 2,990 correct for the best model; 37 false alarms and 57 missed attacks.
- Majority-class baseline: **0.5668** — the models are doing real work.
- Train–test gap: **0.0225** (train 0.9921, test 0.9695); CV 0.961 agrees with test 0.9695 — neither over- nor underfit.
- Final live demo in the notebook: **2/3 CORRECT** on three sampled test flows (the miss is a false alarm on a normal http flow).
- Honest limits: no IP columns, so trust is per flow, not per host; rare attacks (Worms 11 flows) cannot be learned; `sttl` carries 0.2810 of the importance. Full discussion in `REPORT.md`.

## Data

Stratified subsample of 20,000 flows from the UNSW-NB15 training set in `data_unsw_nb15_subsample.csv`. `id` and `attack_cat` are dropped (`attack_cat` encodes the label), then 4,581 exact-duplicate rows are removed, leaving **15,419 flows** with 42 features (39 numeric + proto, service, state). Attack rate is 55.06% as shipped, 43.32% after dedup. 0 missing values. Split is 80/20, stratified, seed 42 (train 12,335 / test 3,084). **The data file is not shipped in the repository** — place `data_unsw_nb15_subsample.csv` in the same folder as the notebook to rerun it.

Attack flows differ sharply from normal ones: median source TTL 254 vs 62; very short flows (≤ 0.001 s) are 69.96% attack, while 0.001–0.1 s flows are only 0.64% attack.

![Source TTL by label](figures/sttl-by-label.png)

![ROC curves](figures/roc-curves.png)

![XGBoost top 12 feature importances](figures/feature-importance.png)

![Learning curve (XGBoost)](figures/learning-curve.png)

## Files

- `48-zero-trust-network-scoring-github.ipynb` — the full analysis, 34 code cells, executed with stored outputs (0 errors). Loads the local `data_unsw_nb15_subsample.csv`, dedups and drops the label-encoding column, trains four models, validates and evaluates.
- `REPORT.md` — the complete report: gap, innovation, methodology, dataset, results, validation, prediction demo, future plan, references, and rerun notes.
- `figures/` — the notebook's own plot outputs: feature distributions, source TTL by label, ROC curves, feature importance, learning curve.

## Rerunning

Python 3.12 with NumPy, pandas, Matplotlib, scikit-learn and XGBoost. Place `data_unsw_nb15_subsample.csv` in the same folder as the notebook and run it top to bottom — it regenerates `results_summary.csv`. All random seeds are fixed (`random_state=42`), so a rerun gives the same numbers.
