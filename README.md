# 100K News Classification — End-to-End Machine Learning, Unsupervised Learning & AutoML Benchmark (`Izba Pre-2`)

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Supervised%20%26%20Unsupervised-F7931E.svg)](https://scikit-learn.org/)
[![AutoML](https://img.shields.io/badge/AutoML-6%20Frameworks%20%2B%20Benchmarks-brightgreen.svg)]()
[![Dataset](https://img.shields.io/badge/Dataset-100K%20News%20Articles-informational.svg)]()

A structured, reproducible machine learning repository covering the complete **100,000-article multiclass news classification** workflow (`politics`, `technology`, `stock`, `health`, `energy`) — progressing from **data scraping and validation** (Tasks 01–04) through **5 manually trained supervised classifiers + comparative audit** (Task 05), **unsupervised clustering** (Task 06), **6 AutoML frameworks** (Task 07), and **final head-to-head research benchmarks** (Task 08).

> **Clean Single-Notebook Organization:** To avoid repository clutter from dozens of loose charts, CSVs, logs, and scripts, **every model/experiment is packaged into one self-contained Jupyter Notebook (`.ipynb`)** with inline embedded PNG visualizations, metric tables, reports, JSON configs, and full Python source code.

---

## 1. Complete Task Sequence (Tasks 01 → 08)

### Already Pushed (Tasks 01–04)
| Task | Stage | Status |
| :---: | :--- | :---: |
| **Task 01** | **Web Scraping** ([`Task-1-Scraping/`](Task-1-Scraping/)) | Completed |
| **Task 02** | **Data Preprocessing** ([`Task-2-Preprocessing/`](Task-2-Preprocessing/)) | Completed |
| **Task 03** | **Data Validation** ([`Data-Validation/`](Data-Validation/)) | Completed |
| **Task 04** | **Exploratory Data Analysis (EDA)** ([`Task-4-EDA/`](Task-4-EDA/)) | Completed |

### Tasks 05–08 (Self-Contained Merged Notebooks)
| Task | Folder | Notebooks Included |
| :---: | :--- | :--- |
| **Task 05** | [`Task-5-Supervised-ML-Models/`](Task-5-Supervised-ML-Models/) | `01_Logistic_Regression_Complete.ipynb` · `02_KNN_Classification_Complete.ipynb` · `03_Decision_Tree_Complete.ipynb` · `04_Random_Forest_Complete.ipynb` · `05_SVM_Classification_Complete.ipynb` · `06_Final_Comparative_Audit_Complete.ipynb` |
| **Task 06** | [`Task-6-Unsupervised-Learning/`](Task-6-Unsupervised-Learning/) | `01_KMeans_Clustering_100K.ipynb` · `02_MiniBatch_KMeans_Clustering_100K.ipynb` |
| **Task 07** | [`Task-7-AutoML-Frameworks/`](Task-7-AutoML-Frameworks/) | `01_LazyPredict_100K_Analysis.ipynb` · `02_PyCaret_100K_Analysis.ipynb` · `03_TPOT_100K_Analysis.ipynb` · `04_H2O_AutoML_100K_Analysis.ipynb` · `05_AutoGluon_100K_Analysis.ipynb` · `06_FLAML_100K_Analysis.ipynb` |
| **Task 08** | [`Task-8-Comparative-Analysis/`](Task-8-Comparative-Analysis/) | `01_AutoML_Libraries_Comparative_Analysis.ipynb` · `02_AutoML_vs_Manual_ML_Comparison.ipynb` |

---

## 2. Key Results Summary

### A. Overall Leaderboard — Supervised ML vs. AutoML (`100K` News Holdout Test Set, $N = 19,917$)

| Model / Framework | Paradigm | Test Accuracy | Macro F1 | Weighted F1 | Balanced Acc | Fit Time (s) | Feature Representation |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Manual Random Forest** | Manual ML | **95.36%** | **0.9464** | **0.9534** | **93.62%** | 27.3s | 94 Engineered Domain Features (Text + Publisher) |
| **Manual SVM (RBF, C=10)** | Manual ML | **94.91%** | **0.9404** | **0.9489** | **93.41%** | 272.0s | 94 Engineered Domain Features (Text + Publisher) |
| **FLAML (LightGBM Tuned)** | AutoML | **94.19%** | **0.9368** | **0.9415** | **92.62%** | 1,231.5s | Engineered (TF-IDF Text + Metadata) |
| **Manual Decision Tree** | Manual ML | **93.96%** | **0.9310** | **0.9395** | **92.64%** | 19.5s | 94 Engineered Domain Features (Text + Publisher) |
| **TPOT (SelectPercentile + LogReg)** | AutoML | **93.42%** | **0.9278** | **0.9338** | **91.82%** | 1,234.8s | Text-Only (1,200 TF-IDF Features) |
| **Manual Logistic Regression** | Manual ML | **93.33%** | **0.9248** | **0.9331** | **91.43%** | 9.8s | 94 Engineered Domain Features (Text + Publisher) |
| **LazyPredict (LGBMClassifier)** | AutoML | **92.83%** | **0.9210** | **0.9277** | **90.35%** | 39.8s | Text-Only (1,200 TF-IDF Features) |
| **PyCaret (LightGBM)** | AutoML | **92.82%** | **0.9210** | **0.9276** | **90.36%** | 1,386.3s | Text-Only (1,200 TF-IDF Features) |
| **H2O AutoML (StackedEnsemble)** | AutoML | **92.54%** | **0.9173** | **0.9249** | **90.01%** | 1,862.8s | Text-Only (1,200 TF-IDF Features) |
| **AutoGluon (WeightedEnsemble_L3)** | AutoML | **92.31%** | **0.9170** | **0.9227** | **89.76%** | 1,200.0s | Raw Multimodal (Text + Tabular Metadata) |
| **Manual KNN (k=15)** | Manual ML | **89.24%** | **0.8746** | **0.8913** | **84.93%** | 2.9s | 94 Engineered Domain Features (Text + Publisher) |

### B. Unsupervised Clustering (`Task 06`, `99,582` Articles, `TruncatedSVD 50-D`, $K = 5$)

| Algorithm | Inertia | Silhouette Score ($N=10,000$) | Davies-Bouldin | Calinski-Harabasz | ARI | NMI | Training Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Standard K-Means** | `82,120.70` | `0.0797` | `3.5678` | `3,458.21` | `0.1475` | `0.2235` | `3.87 s` |
| **MiniBatch K-Means** (`batch=1024`) | `82,589.07` | `0.0806` | `2.9501` | `3,305.00` | `0.1469` | `0.2242` | **`0.285 s`** |

---

## 3. Key Findings & Insights

1. **Unconstrained Winner — Manual Random Forest (`95.36%` Acc, `0.9464` Macro F1):** Achieved top overall accuracy using 94 hand-engineered domain features (including publisher/domain metadata).
2. **Text-Only Apples-to-Apples Finding:** When publisher metadata is removed to evaluate pure text understanding:
   - **AutoML** leads decisively: **TPOT (`93.42%`)**, **LazyPredict (`92.83%`)**, **PyCaret (`92.82%`)**, **H2O (`92.54%`)**.
   - **Manual ML (Text-Only)**: Random Forest (`89.79%`), SVM (`89.17%`), Decision Tree (`87.94%`), Logistic Regression (`87.00%`), KNN (`85.78%`).
3. **Speed vs. Quality in Clustering:** **MiniBatch K-Means** matched standard K-Means quality (`Silhouette 0.0806` vs `0.0797`, `NMI 0.2242` vs `0.2235`) while training **~13.6× faster** (`0.285 s` vs `3.87 s`).
4. **Best End-to-End Automation:** **AutoGluon** built a 3-layer stacking ensemble directly from raw text + tabular columns with zero manual vectorization.

---

## 4. Folder Structure

```text
Pre2--Izba-/
├── README.md
├── Task-1-Scraping/
├── Task-2-Preprocessing/
├── Data-Validation/
├── Task-4-EDA/
├── Task-5-Supervised-ML-Models/
│   ├── 01_Logistic_Regression_Complete.ipynb
│   ├── 02_KNN_Classification_Complete.ipynb
│   ├── 03_Decision_Tree_Complete.ipynb
│   ├── 04_Random_Forest_Complete.ipynb
│   ├── 05_SVM_Classification_Complete.ipynb
│   └── 06_Final_Comparative_Audit_Complete.ipynb
├── Task-6-Unsupervised-Learning/
│   ├── 01_KMeans_Clustering_100K.ipynb
│   └── 02_MiniBatch_KMeans_Clustering_100K.ipynb
├── Task-7-AutoML-Frameworks/
│   ├── 01_LazyPredict_100K_Analysis.ipynb
│   ├── 02_PyCaret_100K_Analysis.ipynb
│   ├── 03_TPOT_100K_Analysis.ipynb
│   ├── 04_H2O_AutoML_100K_Analysis.ipynb
│   ├── 05_AutoGluon_100K_Analysis.ipynb
│   └── 06_FLAML_100K_Analysis.ipynb
└── Task-8-Comparative-Analysis/
    ├── 01_AutoML_Libraries_Comparative_Analysis.ipynb
    └── 02_AutoML_vs_Manual_ML_Comparison.ipynb
```

---

## 5. How to View & Upload
- Every `.ipynb` file is **under 3.5 MB** and completely **GitHub-upload safe** (no raw datasets, no large `.joblib`/model weight folders, no duplicate images).
- Simply open any folder in GitHub and upload its notebooks — all **charts, tables, reports, configs, and source code** render cleanly right inside GitHub's notebook viewer.
