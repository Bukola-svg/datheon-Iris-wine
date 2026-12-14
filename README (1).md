# Iris & Wine Classification: Model Evaluation Portfolio

Well-documented Jupyter Notebooks that train, evaluate, and compare machine learning classifiers on the Iris and Wine datasets, with confusion matrices, ROC curves, and performance summaries.

Built as a proof-of-work project for **Datheon**.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Tasks Completed](#tasks-completed)
3. [Repository Architecture](#repository-architecture)
4. [Installation](#installation)
5. [How to Run](#how-to-run)
6. [Results Summary](#results-summary)
7. [Methodology](#methodology)
8. [Evaluation Charts](#evaluation-charts)
9. [Tech Stack](#tech-stack)
10. [Author](#author)

---

## Project Overview

This repository contains end-to-end multi-class classification projects. Each task follows the same structure so the notebooks are easy to read and compare:

1. Load and inspect the data
2. Clean and preprocess
3. Split into train and test sets
4. Train a baseline model and an improved model
5. Evaluate with a confusion matrix, one-vs-rest ROC curves (AUC), and a precision/recall/F1 report
6. Summarize findings in plain language

The goal is reproducible, production-ready code with clear documentation, not just a high score.

---

## Tasks Completed

| # | Task | Dataset | Models | Status |
|---|------|---------|--------|--------|
| 1 | Iris species classification | scikit-learn `load_iris` | Logistic Regression, Random Forest | In progress |
| 2 | Wine cultivar classification | scikit-learn `load_wine` | Logistic Regression, Random Forest | Planned |

---

## Repository Architecture

```
datheon-Iris-wine/
├── README.md
├── requirements.txt
├── .gitignore
├── task1_iris/
│   ├── task1_iris.ipynb
│   └── figures/
│       ├── confusion_matrix.png
│       └── roc_curve.png
└── task2_wine/
    ├── task2_wine.ipynb
    └── figures/
        ├── confusion_matrix.png
        └── roc_curve.png
```

- Each task lives in its own folder with one notebook and a `figures/` directory for saved charts.
- `requirements.txt` lists the libraries needed to run every notebook.

---

## Installation

**Prerequisites:** Python 3.9 or newer and Git. Anaconda works well because it already includes Jupyter and the data science libraries.

```bash
# 1. Clone the repository
git clone https://github.com/Bukola-svg/datheon-Iris-wine.git
cd datheon-Iris-wine

# 2. Install dependencies (skip if you use Anaconda and already have them)
pip install -r requirements.txt
```

---

## How to Run

```bash
jupyter notebook
```

Open any notebook inside a `task*/` folder and choose **Kernel > Restart & Run All**. Every notebook is self-contained and runs top to bottom without extra setup. Both datasets load directly from scikit-learn, so no downloads are needed.

---

## Results Summary

_Fill this table in after running the notebooks._

| Task | Model | Accuracy | Precision (macro) | Recall (macro) | F1 (macro) | ROC AUC (OvR) |
|------|-------|----------|-------------------|----------------|------------|---------------|
| 1. Iris | Logistic Regression | TBD | TBD | TBD | TBD | TBD |
| 1. Iris | Random Forest | TBD | TBD | TBD | TBD | TBD |
| 2. Wine | Logistic Regression | TBD | TBD | TBD | TBD | TBD |
| 2. Wine | Random Forest | TBD | TBD | TBD | TBD | TBD |

---

## Methodology

- **Train/test split:** stratified split with a fixed `random_state` for reproducibility.
- **Preprocessing:** feature scaling where the model needs it, such as for Logistic Regression.
- **Baseline vs improved model:** a simple model sets the benchmark, and a stronger model is compared against it.
- **Multi-class evaluation:** both datasets have three classes, so the confusion matrix is 3x3 and ROC curves use a one-vs-rest approach, with one curve per class.
- **Metrics:** accuracy, precision, recall, F1 (macro-averaged), and ROC AUC.
- **Interpretation:** each notebook ends with a short written summary of what the numbers mean and where the model makes mistakes.

---

## Evaluation Charts

_Add the charts here after running the notebooks._

### Task 1: Iris

| Confusion Matrix | ROC Curve |
|------------------|-----------|
| ![Iris confusion matrix](task1_iris/figures/confusion_matrix.png) | ![Iris ROC curve](task1_iris/figures/roc_curve.png) |

### Task 2: Wine

| Confusion Matrix | ROC Curve |
|------------------|-----------|
| ![Wine confusion matrix](task2_wine/figures/confusion_matrix.png) | ![Wine ROC curve](task2_wine/figures/roc_curve.png) |

---

## Tech Stack

- Python
- pandas, NumPy
- scikit-learn
- matplotlib, seaborn
- Jupyter Notebook

---

## Author

**Bukola**
GitHub: https://github.com/Bukola-svg
LinkedIn: <your-linkedin-url>

Project verified through **Datheon**.
