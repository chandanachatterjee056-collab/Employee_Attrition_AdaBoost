# Employee Attrition Prediction using AdaBoost

A machine learning classification project that predicts whether an employee is likely to leave an organization using the **AdaBoost (Adaptive Boosting)** ensemble algorithm.

## Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Model Evaluation](#model-evaluation)
- [Tech Stack](#tech-stack)
- [Installation & Usage](#installation--usage)
- [Repository Structure](#repository-structure)

## Overview
Employee turnover creates significant recruitment and training costs for organizations. This project builds a predictive model to identify employees at high risk of attrition based on demographic, job-role, and satisfaction attributes, enabling HR teams to take proactive retention measures.

## Dataset
- **Target Variable:** `Attrition` (Binary: Yes / No)
- **Key Features:** Age, Department, Distance From Home, Education, Job Satisfaction, Monthly Income, OverTime, Years at Company, and Work-Life Balance *(update to match your exact dataset columns)*.

## Methodology
1. **Exploratory Data Analysis (EDA):** Analyzed feature distributions, class imbalance, and correlations with employee attrition.
2. **Data Preprocessing:**
   - Handled missing values and removed non-informative identifier columns.
   - Encoded categorical features using Label Encoding / One-Hot Encoding.
   - Split the dataset into training and testing sets.
3. **Model Training:** Trained an `AdaBoostClassifier` (using Decision Tree base estimators) to combine weak learners into a strong predictive model.
4. **Evaluation:** Assessed model performance on unseen test data using standard classification metrics.

## Model Evaluation
*(Replace the placeholders below with the exact outputs from your notebook)*
- **Accuracy:** `XX.XX%`
- **Precision:** `XX.XX%`
- **Recall:** `XX.XX%`
- **F1-Score:** `XX.XX%`
- **ROC-AUC Score:** `0.XX`

## Tech Stack
- **Language:** Python 3
- **Environment:** Jupyter Notebook / Google Colab
- **Libraries:**
  - `pandas` & `numpy` — Data manipulation and numerical operations
  - `matplotlib` & `seaborn` — Data visualization
  - `scikit-learn` — Data preprocessing, `AdaBoostClassifier`, and performance metrics

## Installation & Usage
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Employee_Attrition_AdaBoost
   ```

2. **Install required dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn notebook
   ```

3. **Run the notebook:**
   - Open `Employee_Attrition_AdaBoost.ipynb` in Jupyter Notebook, VS Code, or Google Colab.
   - Run all cells sequentially from top to bottom.

## Repository Structure
```text
Employee_Attrition_AdaBoost/
│
├── Employee_Attrition_AdaBoost.ipynb   # Main notebook containing EDA, training, and evaluation
└── README.md                           # Project documentation
```
