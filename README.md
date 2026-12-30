# Fraud Detection Using Machine Learning – Anomaly Detection
Submission for the **Fraud Detection Using Machine Learning – Anomaly Detection** evaluation on [Nimbus](https://anurag.university/nimbus) ([Dashboard](https://anurag.university/dashboard)).
## Dataset
* Minimum **300** transaction records (`fraud_data.csv` / `tx.csv`) with:
* `Transaction Amount`
* `Transaction Frequency`
* `Account Age`
* `International Transaction`
* `Is Fraud`
## Tasks Covered
1. **EDA & Class Distribution** – Dataset dimensions, missing checks, summary stats, and genuine vs. fraud breakdown.
2. **Anomaly Detection Model** – Outlier flagging with `IsolationForest`.
3. **Label Comparison** – Confusion matrix and crosstab comparing flagged anomalies against `Is Fraud`.
4. **Performance Metrics** – Precision, recall, F1 score, ROC-AUC, and a saved comparison plot.
5. **Limitations & Improvements** – Notes on unsupervised false positives and next steps (e.g., `LocalOutlierFactor`, class-weighted supervised models, Precision-Recall AUC).
## How to Run
1. Open the notebook in [Nimbus](https://anurag.university/nimbus) or [Editor](https://anurag.university/editor).
2. Run the cells in order and confirm the CSV and chart files are created.
3. Upload the notebook, dataset, and plot to your repo, then submit on [Dashboard](https://anurag.university/dashboard).
