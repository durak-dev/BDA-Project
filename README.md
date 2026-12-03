# BDA-Project

Using Databricks to build a scalable ML pipeline for bank customer churn and transaction fraud analysis.

## Overview

The project analyzes two raw datasets:

* **Bank churn data** (10,000 customers, `churn.csv`) — loaded and analyzed end-to-end in one notebook (EDA + model training)
* **Bank transactions** (1,000 transfers, `bank_transactions.csv`) — processed through a medallion architecture (Bronze → Silver → Gold) in `GL_01`, then analyzed with graph algorithms and machine learning

On top of the batch analyses, two streaming notebooks process events as they arrive: `GL_05_Churn_streaming` scores incoming customers for churn risk, and `GL_06_Transaction_streaming` monitors incoming transactions in 5-minute event-time windows.

## Notebooks

| Notebook | What it does | Depends on |
| --- | --- | --- |
| `GL_01_Data_Engineering` | Medallion pipeline for transaction data: `bronze_transactions` (raw + lineage columns) → `silver_transactions` (typed, validated, invalid rows quarantined, deduplicated) → `gold_accounts` + `gold_transfers` (graph vertices/edges) | — |
| `GL_02_Churn_EDA_and_Model` | Churn analysis on the full raw CSV: data quality checks, EDA on a stratified sample, churn-driver visualizations, then a k-fold cross-validated grid search over four model families (Naive Bayes, Logistic Regression, Random Forest, Gradient Boosting) with MLflow tracking; the final model is selected manually | — |
| `GL_03_Transaction_Graph` | Network analysis of accounts and transfers: degrees, connected components, PageRank, fraud motifs (chains, round trips) | `GL_01` |
| `GL_04_Fraud_Detection` | Fraud detection on `silver_transactions`: EDA, feature engineering into `gold_fraud_features`, cross-validated model comparison, streaming alerts | `GL_01` |
| `GL_05_Churn_streaming` | Real-time churn risk scoring: incoming customer records are scored with the churn model trained in `GL_02` and labeled high/low risk; writes a score history table and a current-risk table | `GL_02` |
| `GL_06_Transaction_streaming` | Real-time transaction monitoring with Structured Streaming: arriving files are validated with `GL_01`'s cleaning rules and written to two Delta sinks — every valid transaction, plus per-5-minute-window metrics per device (volume, failed share, flagged share, latency) with watermark and late-data handling | — |

## Run order

1. **`GL_01_Data_Engineering`** — run first; it creates the transaction tables every transaction notebook reads
2. **`GL_02_Churn_EDA_and_Model`** — independent of GL_01 (reads the raw churn CSV directly); run it before GL_05, which loads the model it trains
3. **`GL_03_Transaction_Graph`** and **`GL_04_Fraud_Detection`** — after GL_01, in any order (both read `silver_transactions`; GL_03 also uses the gold tables)
4. **`GL_05_Churn_streaming`** and **`GL_06_Transaction_streaming`** — the streaming pair. GL_05 needs the trained churn model from GL_02; GL_06 reads its own copy of the transaction history and re-applies GL_01's cleaning rules, so it can run any time

## Notes

* Churn data has no medallion preprocessing — `GL_02` reads the raw CSV directly and does its own quality checks
* All notebooks run on serverless compute; the graph algorithms in `GL_03` are implemented with plain Spark because the GraphFrames plugin is unavailable there
* Raw data locations: `churn.csv` in `/Volumes/workspace/default/customer_data/raw`, `bank_transactions.csv` in `/Volumes/workspace/default/bank_data/raw`
* Both streaming notebooks simulate arrivals from files under `/Volumes/workspace/default/streaming_bonus` and are self-resetting — re-running from the top reproduces the same results
