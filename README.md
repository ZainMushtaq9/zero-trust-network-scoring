# Zero-Trust Network Scoring — UNSW-NB15 Network Traffic
An ML notebook, with a full 30-cell EDA, that scores trust for network
flows and classifies them as normal or attack. A per-service trust score is
built from training rows only, and a per-flow trust score comes from the
classifier's predicted probability of being normal.
Training and results are identical to the checked baseline (same 20,000-row
stratified subsample of the UNSW-NB15 training set, same numeric features
plus ordinal-encoded protocol/service/state, same 80/20 stratified split
with seed 42, same RandomForest and XGBoost). Only the variable names were
renamed consistently throughout the notebook, and 30 EDA cells (EDA 1–30)
were added. No new models were added and nothing in the training pipeline
was changed.
- **Dataset:** UNSW-NB15 training set, stratified subsample of 20,000 flows by attack category (seed 42) — 8,988 normal (44.94%), 11,012 attack (55.06%)
- **Notebook:** `zero-trust-network-scoring.ipynb` (40 code cells, 0 markdown cells, executed, no errors)
- **Full report:** `REPORT.md`
## Results (verified, test set n=4000, seed 42)
| Model | Accuracy | Balanced accuracy | F1 (macro) | ROC-AUC |
|---|---|---|---|---|
| RandomForest (300 trees) | **0.9692** | 0.9695 | 0.9690 | 0.9956 |
| XGBoost (200 trees) | **0.9762** | 0.9768 | 0.9760 | 0.9966 |
| Majority-class baseline | 0.5505 | 0.5000 | 0.3550 | — |
Per class (RandomForest): normal (0): precision/recall/F1 0.96/0.97/0.97; attack (1): 0.98/0.97/0.97. Confusion matrix (test, n=4000): [[1747, 51], [72, 2130]].
3-fold CV (RandomForest, training set): mean **0.9637**, std 0.0028; fold scores 0.9627, 0.9608, 0.9676.
**Trust scoring (verified):** per-flow trust = predicted P(normal). Low-trust flows (trust < 0.5) are 2,181 of 4,000 test flows and 97.66% of them are attacks, so a quarantine rule on trust < 0.5 catches 2,130 of the 2,202 test attacks (96.8%). High-trust flows (trust > 0.8) are 1,565 flows with only a 1.28% attack rate. Per-service trust (training rows only, Laplace-smoothed): pop3 0.0123 (79 flows, 100% attack), dns 0.1460 (4,121 flows, 85.4% attack), ssh 0.9697 (31 flows, 0% attack).
**Caveat:** the shipped file has no IP address columns, so trust is scored per service group and per flow, not per host IP — see `REPORT.md` §8.
## Graphs
![Target balance](outputs/figures/eda05_target_balance.png)
![Attack rate by service](outputs/figures/eda17_attack_rate_by_service.png)
![Confusion matrix](outputs/figures/confusion_matrix.png)
![Feature importance](outputs/figures/feature_importance.png)
![ROC curve](outputs/figures/roc_curve.png)
![Trust by service](outputs/figures/trust_by_service.png)
![Trust distribution](outputs/figures/trust_distribution.png)
![Learning curve](outputs/figures/learning_curve.png)
## What's inside
- `zero-trust-network-scoring.ipynb` — clean notebook: 40 code cells only (0 markdown cells), 30 EDA code cells (EDA 1–EDA 30),
RandomForest + XGBoost training, validation (CV, confusion matrix, ROC, classification report, learning curve), zero-trust scoring
- `data/unsw_nb15_subsample.csv` — dataset (20,000 flows, 45 columns)
- `outputs/figures/` — 27 PNG charts
- `outputs/tables/` — 26 CSV tables (model comparison, CV, classification report, trust tables, …)
## How to run
```bash
cd 48-zero-trust-network-scoring
~/workspace/venv_nb/bin/python -m nbconvert --to notebook --execute \
zero-trust-network-scoring.ipynb \
--output zero-trust-network-scoring.ipynb \
--ExecutePreprocessor.timeout=1200
```
Runs in a few minutes and regenerates `outputs/figures/` and `outputs/tables/`.
