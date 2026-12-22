# dlc-assignment1-ids2017
# DLC - Deep Learning in Cybersecurity — Assignment 1
### Data preparation and MLP-based intrusion detection

**Course:** Deep Learning in Cybersecurity, School of Cybersecurity, Fall 2026
**Group:** CS-2409
**Authors:**
- Nurzhan Mustafin, 240156 (Part A, Part B)
- Konstantin Davydov, 241762 (Part C, Part D)

## Overview

This project builds an intrusion detection pipeline on the **CIC-IDS2017** dataset, with a focus on honest, leak-free evaluation. Splits are made by whole capture file (not random rows), so the model never sees the same network session in two splits. Three models are compared:

- Logistic Regression
- HistGradientBoosting
- PyTorch MLP (ResMLP with residual blocks)

## Structure

- `DLC_Assignment1_Report_CS-2409-1.pdf` — full report (methodology, tables, figures, conclusions)
- Add your notebook(s) here, e.g. `notebook.ipynb`

## Key Results

| Model | Val PR-AUC | Test PR-AUC |
|---|---|---|
| Logistic Regression | 0.92 | 0.12 |
| HistGradientBoosting | 0.91 | 0.07 |
| MLP (3 seeds) | 0.90 | 0.05 |

The main finding: strong validation scores (~0.90–0.92 PR-AUC) do **not** hold on the test set (0.05–0.12), because the test capture contains attack types (FTP-Patator, SSH-Patator) never seen in training — a realistic "unseen attack" shift scenario.

## Pipeline Summary

1. **Data audit** — missing values, +/-Inf, duplicates, constant/near-constant columns
2. **Leak-aware splits** — by capture file (train: Mon/Wed/Thu; val: Fri AM + Fri DDoS; test: Tue)
3. **Preprocessing** — median imputer + StandardScaler fit on train only
4. **Baselines** — tuned Logistic Regression and HistGradientBoosting
5. **MLP** — ResMLP with BatchNorm, GELU, Dropout, class-weighted loss, cosine annealing
6. **Threshold selection** — max recall at ≤1% validation FPR
7. **Evaluation** — multi-seed test results, shift stress tests (burst/noise), error analysis

## Libraries

| Library | Version / Use |
|---|---|
| PyTorch | 2.11.0 (CPU), MLP and training |
| scikit-learn | 1.6.1, baselines, imputer, scaler, metrics |
| pandas, NumPy | 2.3.3, data work |
| matplotlib, seaborn | plots |
| joblib, threadpoolctl | saving models, limiting threads |

## Dataset

CIC-IDS2017: Sharafaldin, I., Lashkari, A. H., Ghorbani, A. A. (2018). *Toward generating a new intrusion detection dataset and intrusion traffic characterization.* ICISSP, pp. 108-116.

## References

1. Sharafaldin, I., Lashkari, A. H., Ghorbani, A. A. (2018). ICISSP, pp. 108-116.
2. Paszke, A., et al. (2019). PyTorch: an imperative style, high-performance deep learning library. NeurIPS 32.
3. Pedregosa, F., et al. (2011). Scikit-learn: machine learning in Python. JMLR, 12, 2825-2830.
