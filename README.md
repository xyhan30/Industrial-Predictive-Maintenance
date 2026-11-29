# Industrial Predictive Maintenance: Statistical Analysis and Machine Learning

## 1. Project Overview

This project investigates the application of statistical analysis and machine learning techniques to industrial predictive maintenance.

Using the AI4I 2020 Predictive Maintenance Dataset, the project examines the relationships between machine operating conditions and equipment failures, develops classification models to predict potential failures, and evaluates their effectiveness in supporting proactive maintenance decisions.

The analysis integrates exploratory data analysis (EDA), statistical hypothesis testing, feature analysis, Principal Component Analysis (PCA), and machine learning model optimization.

## 2. Dataset Description

**Dataset:** AI4I 2020 Predictive Maintenance Dataset  
**Source:** UCI Machine Learning Repository  
**Observations:** 10,000  
**Predictive Features:** 6  
**Target Variable:** Machine Failure

The dataset contains machine operating information, including:

- Air Temperature [K]
- Process Temperature [K]
- Rotational Speed [rpm]
- Torque [Nm]
- Tool Wear [min]
- Machine Type

The target variable indicates whether a machine failure occurred.

## 3. Methodology

### 3.1 Exploratory Data Analysis (EDA)

- Examined dataset structure, variable types, and missing values.
- Investigated descriptive statistics and variable distributions.
- Analyzed machine failure frequency and class imbalance.
- Explored relationships between operating conditions and machine failures.
- Visualized feature distributions and correlations.

### 3.2 Statistical Analysis

- Conducted correlation analysis to investigate relationships between numerical variables and machine failure.
- Performed chi-square testing to examine the association between machine type and failure occurrence.
- Applied Cramér's V to evaluate the strength of categorical associations.
- Compared average tool wear between failed and non-failed machines.

### 3.3 Feature Analysis and Dimensionality Reduction

- Examined relationships among operational variables.
- Applied Principal Component Analysis (PCA) to explore data structure and dimensionality.
- Evaluated feature importance to identify important predictors of machine failure.
- Used permutation feature importance and Partial Dependence Plots (PDP) to support model interpretation.

### 3.4 Machine Learning and Model Optimization

Developed and compared three classification models:

1. Logistic Regression (Baseline Model)
2. Random Forest Classifier
3. Optimized Random Forest Classifier

The modeling workflow included data preprocessing, model training, hyperparameter optimization, and evaluation using an independent test set.

## 4. Key Findings

### 4.1 Class Imbalance

Machine failures account for 339 out of 10,000 observations (3.39%), indicating substantial class imbalance.

This highlights the importance of evaluating precision, recall, and F1-score rather than relying exclusively on accuracy.

### 4.2 Operational Factors Associated with Machine Failure

Torque and tool wear emerged as important variables in the failure analysis.

Key observations include:

- Torque showed a positive correlation with machine failure (0.1913).
- Tool wear also showed a positive correlation (0.1054).
- Average tool wear was approximately 143.78 minutes for failed machines, compared with 106.69 minutes for non-failed machines.

These findings suggest that operational stress and accumulated tool wear are relevant indicators associated with machine failure.

### 4.3 Optimized Random Forest Performance

The optimized Random Forest model achieved the following results on the independent test set:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 97.95% |
| Precision | 71.43% |
| Recall | 66.18% |
| F1 Score | 68.70% |
| ROC-AUC | 97.21% |

The model demonstrated strong overall discrimination performance while identifying approximately two-thirds of actual failure cases.

However, the recall score indicates that further improvements in failure detection remain important.

## 5. Business Implications

The findings demonstrate the potential value of predictive analytics in industrial maintenance management.

Potential applications include:

- Identifying machines with elevated failure risks.
- Monitoring torque and tool wear as important operational indicators.
- Supporting preventive maintenance scheduling.
- Reducing unexpected equipment downtime.
- Improving maintenance resource allocation through data-driven decisions.

## 6. Limitations and Future Improvements

- The dataset contains a relatively small proportion of failure observations.
- Model performance may not generalize directly to real-world industrial environments.
- Further validation using real-world operational data is necessary.
- Future work could explore cost-sensitive learning, alternative classification algorithms, and classification threshold optimization to improve failure detection.

## 7. Technologies and Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 8. Repository Structure

```text
Industrial-Predictive-Maintenance/
│
├── data/
│   └── ai4i2020.csv
│
├── figures/
│   └── 18 analytical and model evaluation visualizations
│
├── industrial_predictive_maintenance.ipynb
│
├── README.md
└── .gitignore
```

## 9. Project Files

- **Jupyter Notebook:** Contains the complete analytical workflow, including exploratory data analysis, statistical analysis, PCA, feature analysis, model development, optimization, and evaluation.
- **Data:** Contains the AI4I 2020 Predictive Maintenance Dataset.
- **Figures:** Contains 18 visualizations generated throughout the project.

## 10. References

- UCI Machine Learning Repository. *AI4I 2020 Predictive Maintenance Dataset.*

  [AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)
