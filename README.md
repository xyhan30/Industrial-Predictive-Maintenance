# Industrial Predictive Maintenance Using Python

## Overview

This project applies statistical analysis and machine learning techniques to investigate industrial machine failures using the **AI4I 2020 Predictive Maintenance Dataset** from the UCI Machine Learning Repository.

The project explores relationships between machine operating conditions and failure events, performs statistical hypothesis testing, and develops classification models for predictive maintenance.

**Dataset note:** The AI4I 2020 dataset is simulated and designed to reflect predictive maintenance scenarios. It does not contain real-world industrial sensor recordings.

## Objectives

- Explore machine operating conditions and failure patterns through exploratory data analysis (EDA).
- Investigate relationships between sensor measurements and machine failures.
- Apply statistical tests to compare failure and non-failure groups.
- Develop and evaluate Logistic Regression and Random Forest models.
- Compare model performance using metrics suitable for imbalanced classification.

## Dataset

- **Source:** [UCI AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)
- **Observations:** 10,000
- **Original variables:** 14
- **Target:** Machine failure

Six predictors were used: product type, air temperature, process temperature, rotational speed, torque, and tool wear.

Identifier variables and failure-mode labels were excluded to avoid data leakage.

## Tools and Technologies

- **Language:** Python
- **Data analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Statistical analysis:** SciPy
- **Machine learning:** Scikit-learn
- **Environment:** Jupyter Notebook

## Methodology

### 1. Exploratory Data Analysis

- Examined dataset structure, missing values, and duplicate records.
- Analyzed machine failure distribution and failure rates across product types.
- Compared sensor measurements between failure and non-failure groups.
- Investigated correlations among operating variables.
- Identified potential outliers using the Interquartile Range (IQR) method.

### 2. Statistical Analysis

- Conducted Welch's independent-samples t-tests.
- Applied a chi-square test to examine the association between product type and machine failure.
- Calculated Cohen's d and Cramér's V to assess effect sizes.

### 3. Predictive Modeling

Developed two classification models:

- Logistic Regression
- Random Forest

Categorical variables were one-hot encoded, and numerical variables were standardized. The dataset was divided into training and testing sets using an 80:20 stratified split. Class weighting was applied to address class imbalance.

### 4. Model Evaluation

Evaluated model performance using accuracy, precision, recall, F1-score, ROC-AUC, confusion matrices, and ROC curves.

## Key Findings

### Exploratory and Statistical Analysis

- Machine failures accounted for **3.39%** of all observations.
- Failed machines showed higher average torque and tool wear.
- Torque had the strongest positive correlation with machine failure among the numerical predictors.
- Torque showed a large group difference (Cohen's d ≈ 1.08).
- Product type had a statistically significant but very weak association with machine failure (Cramér's V ≈ 0.037).

### Model Performance

**Logistic Regression**
- Accuracy: 82.45%
- Precision: 14.18%
- Recall: 82.35%
- F1-score: 24.19%
- ROC-AUC: 0.9070

**Random Forest**
- Accuracy: 97.90%
- Precision: 70.31%
- Recall: 66.18%
- F1-score: 68.18%
- ROC-AUC: 0.9721

Random Forest achieved stronger overall performance, while Logistic Regression achieved higher recall at the default classification threshold.

### Feature Importance

The three most important predictors in the Random Forest model were:

1. Torque: 30.59%
2. Rotational speed: 29.74%
3. Tool wear: 20.94%

Together, these features accounted for approximately **81.82%** of total feature importance. Feature importance reflects model reliance, not causal relationships.

## Visualizations

The `figures/` directory contains 14 visualizations, including:

- Machine failure distribution and failure rates by product type
- Sensor measurement comparisons and correlation heatmap
- Rotational speed distribution and outlier analysis
- Model confusion matrices and ROC curve comparison
- Random Forest feature importance
- Model performance comparison

## Repository Contents

- `Industrial-Predictive-Maintenance.ipynb` — Jupyter Notebook containing the analysis and modeling workflow.
- `data/` — Dataset used in the project.
- `figures/` — Generated data visualizations.

## Limitations and Future Work

The dataset is simulated, so model performance may not generalize directly to real industrial environments. Future work could include hyperparameter tuning, decision-threshold optimization, and validation using real-world industrial data.

## Reference

UCI Machine Learning Repository. [AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset).
