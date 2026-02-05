# Myopia Prediction - Machine Learning Classification

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0%2B-orange.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

##  Overview

Machine learning pipeline for predicting different levels of myopia (nearsightedness) in medical students from the University of Navarra. The project implements multiple classification tasks using various algorithms including Random Forest, Gradient Boosting, and ordinal classification approaches.

###  Classification Tasks

| Task | Type | Classes | Description |
|------|------|---------|-------------|
| **M** | Binary | YES/NO | Myopia presence |
| **MM** | Binary | YES/NO | Myopia Magna (severe myopia) |
| **COMBO** | Multi-class Ordinal | C/M/MM | Combined myopia classification |
| **DCOMBO** | Multi-class Ordinal | C/M1/M2/MM | Detailed myopia classification |

##  Results

| Target | Model | Evaluation Metric | Score |
|--------|-------|-------------------|-------|
| M | Random Forest + SelectKBest | F1-score (5-fold CV) | **0.856** |
| MM | Gradient Boosting + SelectKBest | F1-score (5-fold CV) | **0.800** |
| COMBO | Ordinal Classification (2 Binary LR) | Macro F1 (OOF) | **0.797** |
| DCOMBO | Ordinal Classification (3 Binary LR) | Macro F1 (OOF) | **0.733** |

##  Project Structure
```
myopia-prediction-ml/
│
├── data/
│ ├── X_train.csv # Training features
│ ├── X_test.csv # Test features
│ └── Y_train.csv # Training labels
│
├── notebooks/
│ └── myopia_prediction.ipynb # Main analysis notebook
│
│
└── README.md # This file
```

##  Key Visualizations

The notebook includes detailed visual analysis to evaluate model performance:

* **ROC and Precision-Recall curves** for binary classifiers.
* **Confusion matrices** (both absolute and normalized).
* **Feature importance plots** to identify key predictors.
* **Threshold sensitivity analysis** to optimize classification boundaries.


## Technical Details

### Class Distribution

| Class | Count | Percentage |
| :--- | :---: | :---: |
| **M=YES** | 76 | 66.1% |
| **M=NO** | 39 | 33.9% |
| **MM=YES** | 10 | 8.7% |
| **MM=NO** | 105 | 91.3% |

### Key Challenges Addressed

* **Imbalanced classes:** Implemented class weighting and utilized robust metrics (F1-score) instead of simple accuracy.
* **Label inconsistencies:** Automated detection and removal of conflicting data points.
* **Ordinal nature of targets:** Applied a hierarchical/ordinal classification approach to maintain the logical relationship between myopia levels.
* **Limited samples:** Strict adherence to cross-validation protocols to prevent data leakage and ensure generalization.