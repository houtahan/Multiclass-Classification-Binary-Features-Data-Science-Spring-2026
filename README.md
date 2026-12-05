# Multiclass Classification with Binary Features

## 📌 Project Overview

This project focuses on solving a multiclass classification problem using machine learning techniques. The objective is to predict one of 11 diagnostic categories based on 64 binary features representing synthetic indicators such as abnormal laboratory findings, symptoms, or billing codes.

This project was developed as part of **Assignment #4 – Classification Challenge** for the Data Science course at Shahid Beheshti University (Spring 2025).

## 🎯 Problem Statement

The goal is to build a machine learning model that accurately classifies observations into one of 11 categories using binary input features.

The project uses a Kaggle competition dataset and explores different approaches to feature selection, model training, and hyperparameter optimization.

## 📊 Dataset Description

The dataset consists of three main files:

| File | Description |
|---|---|
| `train.csv` | 564 labeled observations |
| `test.csv` | 143 unlabeled observations |
| `sample_submission.csv` | Submission template |

**Dataset characteristics:**
- 64 binary features (0 and 1).
- 11 target classes (0–10).
- No missing values.
- An ID column identifying each observation.

Dataset source: [Kaggle – DataScience 4 Competition](https://www.kaggle.com/competitions/datascience-4-competition)

*Note: The original competition data files are not included in this repository.*

## 🔍 Exploratory Data Analysis (EDA)

The exploratory analysis focuses on understanding the dataset through:

- Analyzing the distribution of target classes.
- Identifying the most frequent binary features.
- Visualizing class imbalance.
- Examining feature importance.

Key observations from the original analysis:
- Classes 8 and 2 are the most frequent.
- Class 4 is the least frequent.
- Features 4, 3, and 7 are among the most frequently occurring features.

## ⚙️ Methodology

The original project follows these main steps:

1. **Data Preprocessing:** Removing the non-informative ID column and separating input features from target labels.
2. **Feature Selection:** Using Random Forest and `SelectFromModel` to identify informative features.
3. **Cross-Validation:** Applying Stratified 5-Fold Cross-Validation in the feature-selection workflow.
4. **Model Training:** Using CatBoost, a gradient boosting algorithm, for multiclass classification.
5. **Hyperparameter Optimization:** Applying GridSearchCV to search for suitable model parameters.
6. **Feature Importance:** Using Random Forest feature importance to identify influential features.
7. **Prediction:** Generating predictions for the competition test dataset and preparing a Kaggle submission file.

## 🤖 Machine Learning Algorithms & Libraries

**Algorithms:**
- Random Forest Classifier
- CatBoost Classifier

**Libraries:**
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- CatBoost

## 📈 Results

The original project report records a prediction score of **0.38**.

The top features identified in the original Random Forest feature-importance analysis include:
- `feature11`
- `feature3`
- `feature1`

*The reported score is taken from the original project report and has not been independently re-evaluated in this repository.*

## 📁 Repository Structure

```text
multiclass-classification-binary-features/
│
├── assignment4.ipynb
├── report.pdf
└── README.md
```

## 🚀 How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/multiclass-classification-binary-features.git
```

2. Navigate to the project directory:

```bash
cd multiclass-classification-binary-features
```

3. Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn catboost jupyter
```

4. Download the competition dataset from Kaggle.

5. Place the required CSV files in the notebook's working directory and adjust file paths if necessary.

6. Open Jupyter Notebook:

```bash
jupyter notebook
```

7. Open `assignment4.ipynb` and run the notebook cells.

## 📝 Project Deliverables

- Jupyter Notebook containing theoretical answers and practical implementation.
- PDF report describing the methodology, exploratory analysis, and findings.

---

**Course:** Data Science  
**Assignment:** #4 – Classification Challenge  
**University:** Shahid Beheshti University  
**Semester:** Spring 2025
