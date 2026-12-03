# Zero-Trust Network Scoring — UNSW-NB15 Network Traffic
## Complete Report
**Notebook:** `zero-trust-network-scoring.ipynb` (40 code cells, 0 markdown cells, executed end-to-end, no errors)
**Date of this report:** 3 December 2026
**Seed used everywhere:** 42
**What changed in this rebuild:** training and results are identical to the checked baseline — same 20,000-row stratified subsample of the UNSW-NB15 training set, same numeric flow features plus ordinal-encoded protocol/service/state, same 80/20 stratified split with seed 42, same RandomForest (300 trees) and XGBoost (200 trees). Only the variable names were renamed consistently throughout the notebook, and 30 EDA cells (EDA 1–30) were added. No new models were added and nothing in the training pipeline was changed. The zero-trust scoring (per-service trust from training rows only, per-flow trust from the classifier) is part of this notebook's design, not a change to the baseline training.
**No-markdown rebuild (user rule):** the notebook is 40 code cells only (0 markdown cells), each EDA code cell starting with a short `print("EDA N")` line. It was executed end-to-end and the results match the claim (RandomForest test accuracy 0.9692, XGBoost 0.9762, on n=4000).
---
## 1. Dataset and model
| Item | Detail |
|---|---|
| Dataset used | UNSW-NB15 network traffic, training set — stratified subsample of 20,000 flows by attack category (seed 42) from the full 82,332-row training file |
| Model | RandomForest (300 trees) and XGBoost (200 trees, max depth 6, learning rate 0.1), binary normal vs attack |
| Target | `label`: 1 = attack (11,012 flows, 55.06%), 0 = normal (8,988 flows, 44.94%) |
| Features (42) | 39 numeric flow features (dur, spkts, dpkts, sbytes, dbytes, rate, sttl, dttl, sload, dload, sloss, dloss, sinpkt, dinpkt, sjit, djit, swin, stcpb, dtcpb, dwin, tcprtt, synack, ackdat, smean, dmean, trans_depth, response_body_len, ct_srv_src, ct_state_ttl, ct_dst_ltm, ct_src_dport_ltm, ct_dst_sport_ltm, ct_dst_src_ltm, is_ftp_login, ct_ftp_cmd, ct_flw_http_mthd, ct_src_ltm, ct_srv_dst, is_sm_ips_ports) + ordinal-encoded proto, service, state |
| Trust scoring | Per-service trust from training rows only (Laplace-smoothed 1 − attack rate); per-flow trust = classifier's predicted P(normal); quarantine rule flags trust < 0.5 |
**What the code does (by cell number in the downloaded file):**
- **Cell 0:** imports, output folders, loads `data/unsw_nb15_subsample.csv`.
- **Cells 1–30:** EDA 1–30 (see §3).
- **Cell 31:** feature prep (OrdinalEncoder on proto/service/state) and 80/20 stratified split (`random_state=42`).
- **Cell 32:** RandomForest + XGBoost + majority-class dummy training, model comparison, classification report.
- **Cell 33:** confusion matrix (RandomForest).
- **Cell 34:** ROC curves (both models).
- **Cell 35:** RandomForest feature importance.
- **Cell 36:** 3-fold CV (RandomForest, training set).
- **Cell 37:** learning curve (RandomForest, accuracy).
- **Cell 38:** zero-trust scoring — per-service trust, per-flow trust, trust bands, quarantine rule.
- **Cell 39:** run summary (`outputs/models/run_summary.txt`).
---
## 2. Dataset
| Item | Detail |
|---|---|
| Dataset | UNSW-NB15 training set (full file: 82,332 rows × 45 columns) |
| Local copy in this repo | `data/unsw_nb15_subsample.csv` (20,000 rows, 3.85 MB) — stratified subsample by `attack_cat`, seed 42 |
| Rows | **20,000** |
| Columns | **45** — 39 numeric + proto, service, state, attack_cat, label, id |
| Target | `label`: 1 = attack — **11,012 (55.06%)**; 0 = normal — **8,988 (44.94%)** |
| Attack categories | Normal 8,988; Generic 4,584; Exploits 2,704; Fuzzers 1,473; DoS 993; Reconnaissance 849; Analysis 164; Backdoor 142; Shellcode 92; Worms 11 |
| Duplicated rows | 0 |
| Literal missing values (NaN) | **0 in every column** |
| Train / test split | 80/20, seed 42, stratified → train **16,000**, test **4,000** (test: 1,798 normal, 2,202 attack) |
| Distinct values | proto **131**, service **13**, state **5** |
| Flow duration | Mean 0.96 s, median 0.0137 s, max 60 s |
---
## 3. EDA summary — 30 cells
The notebook contains **exactly 30 EDA code cells**, each as a code cell only (no markdown heading — the notebook has 0 markdown cells). Each EDA code cell starts with a short `print("EDA N")` line so the numbering is visible from the code alone. Every cell produces a real output (table or chart). All EDA cells work on a copy of the data (`eda_df`), so they cannot change the training data or the results.
| # | EDA cell | What it shows | Key finding |
|---|---|---|---|
| 1 | Dataset shape, columns and data types | Shape, columns, dtypes | 20,000 rows × 45 columns; 39 numeric, 3 categorical, attack_cat, label, id |
| 2 | First 10 rows | `head(10)` | Real flow rows; no obvious data-entry errors |
| 3 | Last 10 rows | `tail(10)` | Nothing unusual at the end of the file |
| 4 | Descriptive statistics | Numeric summary | Duration mean 0.96 s, median 0.0137 s; most byte/load columns are heavy-tailed |
| 5 | Target balance | Counts, % and bar chart | Normal 8,988 (44.94%) vs attack 11,012 (55.06%) |
| 6 | Attack categories | Counts and bar chart | Generic is the largest attack group (4,584); Worms is the smallest (11) |
| 7 | Missing values | Literal NaNs and zero counts | 0 literal NaNs in every column |
| 8 | Duplicates and unique values | Duplicates, unique counts | 0 duplicates; proto has 131 distinct values, service 13, state 5 |
| 9 | Flow duration | Summary + log histogram | Median duration 0.0137 s, mean 0.96 s, max 60 s |
| 10 | Source/destination bytes | Summary + log histograms | Both byte counts are heavy-tailed; medians far below means |
| 11 | Flow rate | Summary + log histogram | Rate is highly skewed; plotted on a log1p scale |
| 12 | Protocol counts | Value counts + bar chart | 131 distinct protocol values; counts in `eda12_protocol.csv` |
| 13 | Service counts | Value counts + bar chart | 13 services; the unnamed service `-` is the largest group (11,452 flows) |
| 14 | Connection-state counts | Value counts + bar chart | 5 states; FIN is the most common (9,507 flows) |
| 15 | Correlation heatmap (numeric) | Correlation of 39 numeric features | Strongest single correlations are among the count features (ct_*); see EDA 25 for the label |
| 16 | Attack rate by protocol | Rate table + chart | Rare protocols 3pc and a/n are 100% attack — but on only 10 flows each |
| 17 | Attack rate by service | Rate table + chart | dns 0.8577 (5,213 flows); unnamed service `-` 0.4202 (11,452 flows) |
| 18 | Attack rate by connection state | Rate table + chart | CON 0.0441 (1,700 flows) is the safest state; FIN 0.3812 (9,507 flows) |
| 19 | Protocol by attack category | Crosstab + row shares | Attack mix differs by protocol; table in `eda19_protocol_by_attack_category.csv` |
| 20 | Packets/bytes by label | Group means and medians | Attack flows carry fewer packets (median spkts 2 vs 10) but a higher mean sbytes (9,376 vs 4,001) with a lower median (200 vs 922) — a few large attack flows pull the mean up |
| 21 | Bytes by label | Histograms by label | Attack and normal byte distributions overlap heavily on the log scale |
| 22 | TTL by label | Boxplots + summaries | Attack mean sttl 228.1 vs normal 124.7; attack median sttl 254 vs 62 |
| 23 | ct_srv_src distribution | Summary + histogram | Connections to the same service and source, 0–56 |
| 24 | Attack rate by ct_srv_src bin | Rate table + chart | U-shaped: 1 connection 0.6787, 2–3 0.3400, 4–10 0.4401, 11+ 0.7853 |
| 25 | Correlation of each feature with target, ranked | Ranked table + bar chart | Strongest: sttl 0.5075, swin −0.4233, ct_dst_sport_ltm 0.3937, dwin −0.3780, ct_src_dport_ltm 0.3404, rate 0.3304 |
| 26 | Load by label | Summaries + log histograms | Attack median sload 5.07e7 vs normal 8.62e4; attack median dload 0 vs normal 7,343 |
| 27 | trans_depth / response_body_len by label | Summaries + crosstab | trans_depth is 0 for 18,182 of 20,000 flows; response_body_len median is 0 for both classes |
| 28 | Attack rate by duration bin | Rate table + chart | ≤0.001 s flows are 82.81% attack (8,562 flows); 0.001–0.1 s flows are only 0.68% attack (2,651 flows) |
| 29 | FTP login / small-IP-port flags by label | Crosstabs | is_ftp_login flows: 43.6% attack vs 55.2% without; weak signal either way |
| 30 | Attack-category means | Mean dur/rate/bytes/packets per category | Table in `eda30_attack_category_means.csv`; Generic and Exploits dominate the attack rows |
**Main EDA conclusions:** attack traffic is recognisable from flow shape — very short flows (≤0.001 s) are 82.8% attack while 0.001–0.1 s flows are almost never attack, attack flows have a much higher source TTL (median 254 vs 62), and the dns service is 85.8% attack. The single strongest linear signal is sttl (r = 0.51 with the label). The 11 Worms flows are too few to learn anything about.
---
## 4. Models
| Step | Settings (exactly as the baseline) |
|---|---|
| Features | 39 numeric flow features + ordinal-encoded proto, service, state (encoder fit on the full subsample before the split, as the baseline does) |
| Target | Binary `label` (1 = attack, 0 = normal) |
| Train / test split | 80/20, `random_state=42`, stratified → train 16,000, test 4,000 |
| Models | `RandomForestClassifier(n_estimators=300, random_state=42)`; `XGBClassifier(n_estimators=200, max_depth=6, learning_rate=0.1, subsample=0.9, colsample_bytree=0.9, random_state=42)`; `DummyClassifier(strategy="most_frequent")` baseline |
| Trust scoring | Per-service trust = 1 − Laplace-smoothed attack rate from training rows only; per-flow trust = RandomForest predicted P(normal) |
---
## 5. Results accuracy
"Verified" is what this project measured by running the code (test set n=4000, seed 42). **The verified result is RandomForest 0.9692 and XGBoost 0.9762 accuracy, both far above the 0.5505 majority-class baseline.**
| Metric | RandomForest (verified) | XGBoost (verified) | Majority baseline |
|---|---|---|---|
| Test accuracy | **0.9692 (3,877/4,000)** | **0.9762 (3,905/4,000)** | 0.5505 |
| Balanced accuracy | 0.9695 | 0.9768 | 0.5000 |
| Precision (macro) | 0.9685 | — | — |
| Recall (macro) | 0.9695 | — | — |
| F1 (macro) | 0.9690 | 0.9760 | 0.3550 |
| F1 (attack class) | 0.9719 | 0.9783 | 0.7101 |
| ROC-AUC | 0.9956 | 0.9966 | — |
Full table: `outputs/tables/model_comparison.csv`.
Per-class results, RandomForest (test set, n=4000):
| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| 0 = normal | 0.9604 | 0.9716 | 0.9660 | 1,798 |
| 1 = attack | 0.9766 | 0.9673 | 0.9719 | 2,202 |
Full table: `outputs/tables/classification_report.csv`.
The majority-class baseline (always predict attack) scores **0.5505** on the test set, so both models beat it by more than 40 points. The gap is real but should be read with the caveat in §8: the subsample comes from one benchmark's training file, and short-duration / TTL signals that separate the classes here may not separate them on live traffic.
---
## 6. Model validation
### 6.1 3-fold cross-validation (RandomForest, training set)
Manual `StratifiedKFold(n_splits=3, shuffle=True, random_state=42)` on the training set (n=16,000). Full table: `outputs/tables/cv_table.csv`.
| Fold | 1 | 2 | 3 |
|---|---|---|---|
| Accuracy | 0.9627 | 0.9608 | 0.9676 |
**Mean 0.9637, std 0.0028.** The CV mean (0.9637) is close to the test accuracy (0.9692), so the test result is not a lucky split.
### 6.2 Confusion matrix (RandomForest, test set, n=4000; rows = true, columns = predicted)
| | Predicted normal (0) | Predicted attack (1) |
|---|---|---|
| **True normal (0)** | **1,747** | 51 |
| **True attack (1)** | 72 | **2,130** |
Chart: `outputs/figures/confusion_matrix.png`. Errors are balanced: 51 false alarms and 72 missed attacks.
### 6.3 ROC-AUC
| Model | ROC-AUC |
|---|---|
| RandomForest | **0.9956** |
| XGBoost | **0.9966** |
Chart: `outputs/figures/roc_curve.png`.
### 6.4 Classification report (test set)
Full table: `outputs/tables/classification_report.csv` (see Section 5 for the per-class numbers). Macro-average precision/recall/F1 are 0.97/0.97/0.97; weighted average is 0.97/0.97/0.97.
### 6.5 Feature importance (RandomForest)
Full table: `outputs/tables/feature_importance.csv`.
Chart: `outputs/figures/feature_importance.png`.
| Rank | Feature | Importance |
|---|---|---|
| 1 | ct_dst_src_ltm | 0.0835 |
| 2 | sttl | 0.0765 |
| 3 | ct_state_ttl | 0.0714 |
| 4 | sbytes | 0.0606 |
| 5 | sload | 0.0604 |
Connection-count features and TTL dominate, matching the EDA finding that sttl is the strongest single correlate (EDA 25).
### 6.6 Learning curve (RandomForest, accuracy, 3-fold)
Full table: `outputs/tables/learning_curve.csv`.
Chart: `outputs/figures/learning_curve.png`.
| Training examples | Training accuracy | Validation accuracy |
|---|---|---|
| 1,066 | 1.0000 | 0.9334 |
| 3,466 | 1.0000 | 0.9514 |
| 5,866 | 1.0000 | 0.9576 |
| 8,266 | 1.0000 | 0.9604 |
| 10,666 | 1.0000 | 0.9638 |
Training accuracy is 1.0 at every size (the forest memorises the training rows) while validation accuracy rises from 0.9334 to 0.9638 and is still climbing slowly — more training data would help a little, but the curve is flattening.
### 6.7 Zero-trust scoring (verified, test set n=4000)
Per-service trust is computed from training rows only, so the test flows are scored by a trust table they never touched: trust = 1 − (attacks + 1) / (flows + 2). Full table: `outputs/tables/trust_by_service.csv`. Chart: `outputs/figures/trust_by_service.png`.
| Service | Flows (train) | Attack rate | Trust score |
|---|---|---|---|
| pop3 | 79 | 1.0000 | 0.0123 |
| ssl | 7 | 1.0000 | 0.1111 |
| snmp | 6 | 1.0000 | 0.1250 |
| dns | 4,121 | 0.8542 | 0.1460 |
| http | 1,609 | 0.5177 | 0.4823 |
| (unnamed `-`) | 9,188 | 0.4227 | 0.5773 |
| ftp-data | 293 | 0.3242 | 0.6746 |
| ssh | 31 | 0.0000 | 0.9697 |
Per-flow trust = RandomForest predicted P(normal). Mean per-flow trust on the test set is 0.4464 (median 0.215); normal flows average 0.9240 trust, attack flows 0.0565 — the classifier is confident and usually right. Trust bands (full table: `outputs/tables/trust_bands.csv`; chart: `outputs/figures/trust_distribution.png`):
| Trust band | Flows | Attack rate |
|---|---|---|
| Low (< 0.5) | 2,181 | 0.9766 |
| Medium (0.5–0.8) | 254 | 0.2047 |
| High (> 0.8) | 1,565 | 0.0128 |
**Quarantine rule (trust < 0.5):** flags 2,181 of 4,000 test flows; 97.66% of flagged flows are attacks, so the rule catches 2,130 of the 2,202 test attacks (96.8%) while quarantining 54.5% of all flows. The 20 attacks sitting in the high-trust band (1.28% of 1,565) are the ones this rule misses.
---
## 7. Graphs and tables
All files are generated by running the notebook. Figures are PNG (150 dpi); tables are CSV.
### Figures — `outputs/figures/` (27 files)
| File | Content |
|---|---|
| `eda05_target_balance.png` | Normal vs attack bar chart (8,988 vs 11,012) |
| `eda06_attack_category.png` | Flows by attack category |
| `eda07_missing_values.png` | Missing values per column (none in any column) |
| `eda09_duration.png` | Flow duration, log1p histogram |
| `eda10_bytes.png` | Source/destination bytes, log1p histograms |
| `eda11_rate.png` | Flow rate, log1p histogram |
| `eda12_protocol.png` | Flows by protocol |
| `eda13_service.png` | Flows by service |
| `eda14_state.png` | Flows by connection state |
| `eda15_correlation_heatmap.png` | Correlation heatmap (39 numeric features) |
| `eda16_attack_rate_by_protocol.png` | Attack rate by protocol |
| `eda17_attack_rate_by_service.png` | Attack rate by service (10 busiest) |
| `eda18_attack_rate_by_state.png` | Attack rate by connection state |
| `eda21_bytes_by_label.png` | Bytes by label (log1p histograms) |
| `eda22_ttl_by_label.png` | TTL by label (boxplots) |
| `eda23_ct_srv_src.png` | ct_srv_src histogram |
| `eda24_attack_rate_by_ct_srv_src_bin.png` | Attack rate by ct_srv_src bin |
| `eda25_feature_target_corr.png` | Top 15 features by correlation with the attack label |
| `eda26_load_by_label.png` | Load by label (log1p histograms) |
| `eda28_attack_rate_by_duration_bin.png` | Attack rate by flow-duration bin |
| `confusion_matrix.png` | Confusion matrix (RandomForest, test set, n=4000) |
| `cv_fold_accuracy.png` | 3-fold CV accuracy bars |
| `feature_importance.png` | Top 15 RandomForest features |
| `roc_curve.png` | ROC curves, RandomForest and XGBoost |
| `learning_curve.png` | Learning curve, RandomForest (accuracy) |
| `trust_by_service.png` | Trust score by service |
| `trust_distribution.png` | Per-flow trust score distribution (test set) |
### Tables — `outputs/tables/` (26 files)
| File | Content |
|---|---|
| `dataset_summary.csv` | Descriptive statistics (numeric columns) |
| `target_distribution.csv` | Label counts and percentages |
| `missing_zero_counts.csv` | Literal NaNs and zero counts per column |
| `unique_counts.csv` | Unique values per column |
| `correlation_matrix.csv` | Full correlation matrix (numeric features) |
| `eda06_attack_category.csv` | Flows by attack category |
| `eda12_protocol.csv` | Flows by protocol |
| `eda13_service.csv` | Flows by service |
| `eda14_state.csv` | Flows by connection state |
| `eda16_attack_rate_by_protocol.csv` | Attack rate by protocol |
| `eda17_attack_rate_by_service.csv` | Attack rate by service |
| `eda18_attack_rate_by_state.csv` | Attack rate by connection state |
| `eda19_protocol_by_attack_category.csv` | Crosstab of protocol × attack category |
| `eda20_packet_byte_means_by_label.csv` | Packet/byte means by label |
| `eda24_attack_rate_by_ct_srv_src_bin.csv` | Attack rate by ct_srv_src bin |
| `eda25_feature_target_corr.csv` | Ranked correlation of each feature with the label |
| `eda28_attack_rate_by_duration_bin.csv` | Attack rate by duration bin |
| `eda30_attack_category_means.csv` | Mean dur/rate/bytes/packets per attack category |
| `model_comparison.csv` | Accuracy, balanced accuracy, F1, ROC-AUC — both models + dummy baseline |
| `cv_table.csv` | 3-fold CV accuracy per fold (training set) |
| `classification_report.csv` | Precision, recall, F1 per class |
| `feature_importance.csv` | RandomForest feature importances |
| `learning_curve.csv` | Training / validation accuracy by training-set size |
| `roc_auc.csv` | ROC-AUC for both models |
| `trust_by_service.csv` | Per-service trust scores (training rows only) |
| `trust_bands.csv` | Trust-band flow counts and attack rates (test set) |
### Other files in this folder
| File | Content |
|---|---|
| `zero-trust-network-scoring.ipynb` | **The notebook** — 40 code cells, 0 markdown cells, executed, no errors |
| `data/unsw_nb15_subsample.csv` | The dataset (20,000 flows, 45 columns) |
| `REPORT.md` | This report |
| `README.md` | Short README with how to run and the results table |
---
## 8. Limitations
1. **No IP columns, so no per-host trust.** The shipped training-set file carries no source/destination IP columns, so trust is scored per service group and per flow, not per host. A real zero-trust deployment scores hosts; this notebook cannot.
2. **One benchmark, one subsample.** All 20,000 flows come from a single benchmark's training file. Accuracy on this subsample does not promise the same accuracy on live traffic, where the mix of attacks and the TTL/duration signals may differ.
3. **Rare categories are unlearnable here.** Worms has 11 flows, Shellcode 92, Backdoor 142 — the models cannot learn these categories, and the per-class scores in §5 are for the binary label only, not per attack type.
4. **Tiny-n trust scores.** Several services have a handful of training flows (ssl 7, snmp 6, dhcp 1, irc 2), so their trust scores are noisy despite the Laplace smoothing.
5. **The quarantine rule is aggressive.** Flagging trust < 0.5 quarantines 54.5% of test flows; in a real network that false-alarm load would need a second-stage check, not a block.
6. **Training accuracy is 1.0.** The forest memorises the training rows (learning curve, §6.6). The test and CV numbers are the honest ones; the training accuracy is not.
7. **Ordinal encoding imposes order.** OrdinalEncoder turns proto/service/state into integers; the models treat those integers as ordered values, which is arbitrary for nominal categories.
8. **Not a security tool.** This is a learning / portfolio notebook. It must not be used to allow or block real network traffic.
---
## 9. How to run
```bash
# 1. Go to this folder
cd 48-zero-trust-network-scoring
# 2. Use the project Python environment (pandas, matplotlib, scikit-learn, xgboost, nbconvert)
~/workspace/venv_nb/bin/python -m nbconvert --to notebook --execute \
zero-trust-network-scoring.ipynb \
--output zero-trust-network-scoring.ipynb \
--ExecutePreprocessor.timeout=1200
```
The notebook reads `data/unsw_nb15_subsample.csv` (shipped in this folder). Running it regenerates all files under `outputs/figures/` and `outputs/tables/`. Runtime is a few minutes.
---
