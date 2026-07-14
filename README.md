# Titanic Data Science Project — BCS 404

**Accra Technical University — Department of Computer Science**
**Course:** BCS 404, Introduction to Data Science with Python
**Lecturer:** Dr. Joseph Dadzie
**Academic Year:** 2025/2026 — Second Semester

## Overview
This repository contains an end-to-end data science project on the Kaggle Titanic dataset, covering:

- Data acquisition and inspection
- Data cleaning (missing values, duplicates)
- Data visualisation (histogram, bar chart, boxplot, scatter plot, correlation heatmap, pairplot)
- Statistical analysis (descriptive statistics, frequency distributions, correlation analysis)
- Machine learning (Logistic Regression classifier predicting passenger survival)

## Repository Structure
- `titanic_analysis.ipynb` — Main Jupyter Notebook (full analysis, code, charts, and outputs)
- `train.csv` — Raw Titanic dataset
- `Titanic_Project_Report.pdf` — Full written project report
- `README.md` — This file

## How to Run
1. Install dependencies:
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
2. Launch the notebook:
jupyter notebook titanic_analysis.ipynb

3. In Jupyter: **Kernel → Restart Kernel**, then **Run → Run All Cells**

## Key Results
- **Survival rate:** 38.4% of the 891 passengers survived.
- **Strongest positive correlation:** `SibSp` and `Parch` (r = 0.41).
- **Strongest negative correlation:** `Pclass` and `Fare` (r = -0.55).
- **Model:** Logistic Regression, ~80.4% accuracy on a held-out 20% test set.
- **Most influential predictors:** `Sex` and `Pclass`.

## Dataset
Titanic dataset, Kaggle competition "Titanic: Machine Learning from Disaster":
https://www.kaggle.com/competitions/titanic/data

## Author
Prince — BCS 404 Project Submission, Academic Year 2025/2026, Second Semester.
