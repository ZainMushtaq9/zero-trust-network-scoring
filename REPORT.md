# Zero-Trust Network Scoring — UNSW-NB15 Flow Classification

## 1. Title

Zero-Trust Network Scoring: Per-Flow Trust from a Binary Attack Classifier on UNSW-NB15 Traffic, with XGBoost at 0.9695

## 2. Abstract

This project scores network flows for a zero-trust policy: each flow is classified as normal or attack, and the classifier's predicted probability of "normal" is the per-flow trust score — a flow is trusted only as far as the model believes it is normal. The data are a stratified subsample of 20,000 flows from the UNSW-NB15 training set (45 columns), with the `attack_cat` column dropped because it encodes the label and 4,581 exact-duplicate rows removed after dropping `id`, leaving 15,419 flows and 42 features (39 numeric + proto, service, state). The split is 80/20, stratified, seed 42: 12,335 train, 3,084 test (attack rate 0.4332 on both sides).

XGBoost (200 trees, depth 6, learning rate 0.1) is the best model at test accuracy **0.9695** (2,990/3,084 correct), macro precision 0.9698, macro recall 0.9681, macro F1 0.9689 and ROC-AUC 0.9950. Its 3-fold cross-validation accuracy on the training set is **0.961** (std 0.0006). A majority-class baseline scores 0.5668, so the models are doing real work. The honest limits are the benchmark's: no IP columns exist in the file, so trust is scored per flow and per service group, not per host; rare attack categories (Worms 11 flows, Shellcode 92) cannot be learned; and several services have a handful of training flows, so their trust scores are noisy.

## 3. Gap

Zero-trust scoring needs a per-flow trust signal, and the usual way to build one on this benchmark is to train a classifier and read off its predicted probability of "normal". Two things need care in the data before that signal means anything. First, the file's `id` column makes every row unique, so a plain duplicate check reports 0 — but once the meaningless `id` is dropped, 4,581 rows are exact duplicates of other flows, and identical flows on both sides of a split inflate the score. Second, `attack_cat` encodes the label (Normal vs the attack categories), so it must stay out of the features entirely — the notebook drops it explicitly before modelling, with the reason stated in the code.

What was missing was a rebuild that does both cleanups before the split and reports the classifier honestly: duplicates dropped, the label-encoding column dropped, and the result reported against cross-validation and a dummy baseline.

## 4. Innovation

The fix is a **deduped, label-clean rebuild with trust read off the classifier**:

- **Duplicates removed before the split.** `id` and `attack_cat` are dropped first, then exact-duplicate rows are removed (20,000 → 15,419 rows, 4,581 removed). The attack rate falls from 0.5506 to 0.4332, because the duplicates were mostly attack flows — the dedup changes the class balance, and the report says so.
- **The label-encoding column is dropped.** `attack_cat` encodes the label (Normal vs the attack categories); it is removed from the features entirely, so the model can only use flow features.
- **Per-flow trust from predicted probability.** The classifier's predicted P(normal) is the per-flow trust score: a flow the model is confident is normal scores near 1, a flow it believes is an attack scores near 0. The trust decision is the classifier, not a separate hand-built table.
- **Four models, one split.** Logistic Regression, Random Forest (150 trees), HistGradientBoosting and XGBoost (200 trees, depth 6) all run on the same 80/20 stratified split (seed 42) with the same 42 features, so the ranking is a fair comparison.

## 5. Methodology

1. **Load** the local file `data_unsw_nb15_subsample.csv` (20,000 rows, 45 columns).
2. **Explore** the raw flows: shape, columns, dtypes, missing values (0), exact-duplicate rows (0 before dropping `id`), descriptives, label balance (attack 11,012, 55.06%), attack categories, protocol/service/state counts and attack rates, correlations with the label.
3. **Clean**: drop `id` and `attack_cat` (`attack_cat` encodes the label); drop exact-duplicate rows (4,581 removed, 20,000 → 15,419 rows); 0 missing values remain; 43 columns.
4. **Build features**: 39 numeric flow features + ordinal-encoded `proto`, `service`, `state` (42 features). Unseen category codes in the test set (10) are handled by the encoder guard.
5. **Split** 80/20, stratified, seed 42: train 12,335 (attack rate 0.4332), test 3,084 (attack rate 0.4332).
6. **Baseline**: majority class (normal), test accuracy 0.5668, macro F1 0.3618.
7. **Train** four models: Logistic Regression (max_iter=1000, scaled), Random Forest (150 trees), HistGradientBoosting, XGBoost (200 trees, max depth 6, learning rate 0.1, subsample 0.9, colsample_bytree 0.9).
8. **Validate** with 3-fold stratified cross-validation on the training set (XGBoost) and a learning curve (3-fold, accuracy).
9. **Evaluate** on the 3,084 held-out test flows: accuracy, macro precision/recall/F1, ROC-AUC, classification report, confusion matrix, ROC curves, feature importances, per-class results. All metrics are saved to `results_summary.csv`.

## 6. Dataset

The data are a stratified subsample of 20,000 flows from the UNSW-NB15 network-traffic training set, in the local file `data_unsw_nb15_subsample.csv`. **The data file is not shipped in the repository** — place `data_unsw_nb15_subsample.csv` in the same folder as the notebook to rerun it.

| Item | Value |
|---|---|
| File | `data_unsw_nb15_subsample.csv` (not shipped in the repository) |
| Rows as shipped | 20,000 |
| Columns | 45 — 39 numeric + proto, service, state, attack_cat, label, id |
| Target | `label`: 1 = attack 11,012 (55.06%), 0 = normal 8,988 (44.94%) |
| Attack categories | Generic 4,584; Exploits 2,704; Fuzzers 1,473; DoS 993; Reconnaissance 849; Analysis 164; Backdoor 142; Shellcode 92; Worms 11 |
| Missing values | 0 |
| Rows after cleaning | 15,419 (4,581 exact-duplicate rows removed after dropping `id` and `attack_cat`) |
| Features used | 42 (39 numeric + proto, service, state) |
| Protocols | tcp 10,268; udp 4,470; unas 188; arp 137; ospf 56 (131 distinct values) |
| Services | no service 9,393; dns 2,755; http 1,961; smtp 418; ftp 377; ftp-data 355 |
| States | FIN 9,373; INT 3,969; CON 1,673; REQ 402; ACC 2 |
| Strongest linear signal | sttl r = 0.4153 with the label; ct_dst_sport_ltm 0.3380; dload −0.2516 |
| Train / test split | 80/20, stratified, seed 42 → train 12,335, test 3,084 (attack rate 0.4332 both sides) |

Attack flows differ sharply from normal ones: median source TTL is 254 for attacks vs 62 for normal; very short flows (duration ≤ 0.001 s, n = 4,301) are 69.96% attack, while flows of 0.001–0.1 s are only 0.64% attack. Some services are always attack in this subsample (dhcp, snmp, ssl, pop3, irc all 100% attack), but on tiny counts (ssl 7, snmp 6, dhcp 1, irc 2 flows), so those rates are noise.

![Feature distributions (log1p)](figures/feature-distributions.png)

![Source TTL by label](figures/sttl-by-label.png)

## 7. Results

All numbers below come from the executed notebook outputs and `results_summary.csv`. Nothing is estimated or rounded beyond the four decimals shown.

### Model comparison (test set, n = 3,084)

| Model | Test accuracy | Precision (macro) | Recall (macro) | F1 (macro) | ROC-AUC | CV accuracy (3-fold, train only) |
|---|---|---|---|---|---|---|
| **XGBoost** | **0.9695** | 0.9698 | 0.9681 | 0.9689 | 0.9950 | **0.961** |
| HistGradientBoosting | 0.9679 | 0.9680 | 0.9666 | 0.9673 | 0.9945 | — |
| RandomForest | 0.9591 | 0.9586 | 0.9582 | 0.9584 | 0.9935 | — |
| LogisticRegression | 0.8917 | 0.8903 | 0.8888 | 0.8895 | 0.9598 | — |

Best model by test accuracy: **XGBoost**. The majority-class baseline scores **0.5668**. The three tree models are within 0.011 of each other; the linear model is 8 points behind, which shows the decision boundary is non-linear in these features.

### Cross-validation folds (XGBoost, 3-fold, accuracy)

| CV accuracy per fold | CV mean | CV std |
|---|---|---|
| 0.9601, 0.9613, 0.9616 | 0.961 | 0.0006 |

### Classification report — XGBoost, test set (n = 3,084)

| Class | Precision | Recall | F1-score | Support |
|---|---|---|---|---|
| normal | 0.9678 | 0.9788 | 0.9733 | 1,748 |
| attack | 0.9719 | 0.9573 | 0.9646 | 1,336 |
| **Accuracy** | | | **0.9695** | **3,084** |
| Macro avg | 0.9698 | 0.9681 | 0.9689 | 3,084 |
| Weighted avg | 0.9695 | 0.9695 | 0.9695 | 3,084 |

Confusion matrix (rows true, columns predicted): [[1,711, 37], [57, 1,279]] — 37 normal flows called attack (false alarms) and 57 attacks missed. Both error directions are small and balanced.

![ROC curves](figures/roc-curves.png)

### Feature importance (XGBoost, top 15)

| Feature | Importance |
|---|---|
| sttl | 0.2810 |
| service | 0.1325 |
| ct_state_ttl | 0.0922 |
| response_body_len | 0.0685 |
| swin | 0.0595 |
| proto | 0.0517 |
| ct_dst_src_ltm | 0.0383 |
| ct_dst_sport_ltm | 0.0304 |
| dbytes | 0.0273 |
| dttl | 0.0250 |
| dmean | 0.0181 |
| tcprtt | 0.0130 |
| ct_srv_dst | 0.0130 |
| rate | 0.0124 |
| state | 0.0115 |

Source TTL (`sttl`) dominates at 0.2810 — more than double the next feature — which matches the EDA: median sttl is 254 for attacks vs 62 for normal. The model leans heavily on one signal, so its accuracy would fall on traffic where TTL does not separate attacks from normal flows.

![XGBoost top 12 feature importances](figures/feature-importance.png)

## 8. Validation

- **Cross-validation:** 3-fold stratified CV on the 12,335 training flows only. XGBoost scores 0.9601, 0.9613, 0.9616 (mean 0.961, std 0.0006). Test accuracy 0.9695 sits 0.0085 above the CV mean — CV and test agree closely, so the test result is not a lucky split.
- **Train/test gap:** XGBoost train accuracy 0.9921, test accuracy 0.9695, gap 0.0225. The learning curve's validation accuracy climbs from 0.9429 (1,644 rows) to 0.9596 (8,223 rows) while training accuracy falls from 0.9957 to 0.9808 — the curves converge, the signature of a stable fit. (Random Forest, by contrast, trains at 0.9998.)
- **Overfit / underfit verdict:** neither in practical terms. The 0.0225 train–test gap is small, CV and test agree within 0.009, and all three tree models land within 0.011 of each other. The binding limit is the benchmark, not the fit: one subsample of one benchmark's training file, no IP columns, and rare attack categories that cannot be learned.
- **Honest reading of 0.9695:** the score is real on this 3,084-flow test set and its limits are the benchmark's limits. Accuracy on this subsample does not promise the same accuracy on live traffic, where the mix of attacks and the TTL/duration signals may differ; a model that leans on `sttl` at 0.2810 importance is exposed if that signal shifts. This notebook must not be used to allow or block real network traffic.
- **Data quality:** 0 missing values; 4,581 exact-duplicate rows removed after dropping `id` and `attack_cat`; 0 duplicates remain after cleaning.

![Learning curve (XGBoost)](figures/learning-curve.png)

## 9. Final prediction demo

The last notebook cell runs the best model (XGBoost, test accuracy 0.9695) live on 3 randomly sampled held-out test flows (seed 42), with the true label next to each prediction:

| Sample | Protocol | Service | Predicted | True | Verdict |
|---|---|---|---|---|---|
| 1 | tcp | http | attack | normal | WRONG |
| 2 | udp | dns | attack | attack | CORRECT |
| 3 | udp | dns | attack | attack | CORRECT |

**Correct: 2 / 3.** The miss is a false alarm — a normal http flow called attack — the same direction as the 37 false alarms in the confusion matrix. In a zero-trust deployment that flow would be quarantined or challenged, not trusted.

## 10. Future plan

1. **Per-host trust.** The file carries no IP columns, so trust is per flow, not per host. A dataset with source/destination IPs would let the model score hosts, which is what a real zero-trust deployment needs.
2. **Rare-category handling.** Worms (11 flows), Shellcode (92) and Backdoor (142) cannot be learned at these counts; oversampling, synthetic data or a separate anomaly detector for rare attacks should be tested.
3. **TTL dependence.** `sttl` carries 0.2810 of the importance; test the model on traffic where TTL is normalised or spoofed, and measure how far accuracy falls.
4. **Calibration of the trust score.** The per-flow trust score is the predicted P(normal); a calibration curve and a threshold study (quarantine at trust < 0.5 vs other cutoffs, with the false-alarm cost stated) should be added.
5. **Live-traffic validation.** Test on a second capture or a later time window before any claim about real networks.
6. **Adversarial check.** Test evasion-style perturbations (TTL tweaks, packet-size changes) to see how easily the trust score can be gamed.

## 11. References

- UNSW-NB15 network traffic dataset — training set, stratified subsample of 20,000 flows; file `data_unsw_nb15_subsample.csv`. (Data provenance; the file is not shipped in this repository.)
- Scikit-learn — LogisticRegression, RandomForestClassifier, HistGradientBoostingClassifier, OrdinalEncoder, StandardScaler, Pipeline, StratifiedKFold cross-validation, learning curves, classification metrics.
- XGBoost — gradient-boosted trees (XGBClassifier).
- NumPy / pandas / Matplotlib — numerical work, data handling and figures.

## 12. Reproducibility

- **Notebook:** `48-zero-trust-network-scoring-github.ipynb` — 34 code cells, all executed with stored outputs (execution counts 1–34, 0 errors). Run top to bottom; it regenerates `results_summary.csv` from the data file.
- **File needed in the same folder:** `data_unsw_nb15_subsample.csv` (20,000 rows, 45 columns). The notebook loads this local file only — no download step and no external data path. The file is not shipped in the repository.
- **Environment:** Python 3.12; NumPy, pandas, Matplotlib, scikit-learn, XGBoost. Random seeds are fixed (`random_state=42`) for the split, the models and the cross-validation folds, so a rerun gives the same numbers.
- **Split rule (exact):** drop `id` and `attack_cat`, drop exact-duplicate rows (20,000 → 15,419); 80/20 stratified split (seed 42) → train 12,335, test 3,084 (attack rate 0.4332 both sides).
- **Expected outputs:** XGBoost test accuracy 0.9695 with CV 0.961; HistGradientBoosting 0.9679; Random Forest 0.9591; Logistic Regression 0.8917; majority baseline 0.5668; final demo 2/3 CORRECT.
- **Figures:** all figures in `figures/` are the notebook's own stored plot outputs, extracted unchanged.
