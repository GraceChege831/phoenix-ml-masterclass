# Phoenix Analytics Africa — Machine Learning Masterclass

This repository documents my practical coursework, notes, and capstone project from the **Machine Learning Masterclass** organized by Phoenix Analytics Africa. It covers Python fundamentals, data preprocessing, exploratory data analysis (EDA), and building ML models using Scikit-Learn.

## Repository Structure

```text
phoenix-ml-masterclass/
├── notebooks/    # Daily Google Colab practice notebooks (.ipynb)
├── slides/       # Masterclass session slides (.pptx)
└── capstone/     # My First ML Model Project notebook & Group Capstone Project PDF presentation
```

## Capstone Project:

Wine Quality Prediction for KWAL (Group 3)

## Team & My Role:

Group 3 (John Mami — EDA Lead; Francis Njoroge — Model Lead; Sarahgrace Chege — Insight Lead).

## Problem Statement:

Can Kenya Wine Agencies Limited (KWAL) predict wine quality scores (on a 3–9 scale) from physicochemical properties to support early batch screening and quality consistency?

## Dataset:

Combined Red & White Wine Quality dataset (6,497 records, 13 attributes, no missing values; split 80/20 into 5,197 train and 1,300 test rows).

## Approach & Models:

Compared a mean/majority baseline (MAE = 0.6691, R² = 0.0000) and a baseline Linear Regression model (MAE = 0.5785, R² = 0.2546) against a RandomForestRegressor(n_estimators=100, random_state=42).

## Key Results:

Random Forest achieved MAE = 0.5176 and R² = 0.3916, reducing prediction error by 22.6% compared to the baseline Linear Regression model.

## Key Insights:

Alcohol content was a primary positive driver of quality predictions, while elevated volatile acidity signaled potential spoilage/oxidation risk. Future work noted incorporating citric acid, total sulfur dioxide, and pH.

## Presentation:

Preview the full slide deck directly in capstone/ (Group 3 DEKUT-Capstone-Presentation-Template 1.pptx.pdf).

## Tools & Technologies

Language: Python
Libraries: Pandas, NumPy, Matplotlib, Scikit-Learn
Environment: Google Colab, Git, GitHub

## How to Run

1. Clone the repo:
   ```bash
   git clone [https://github.com/GraceChege831/phoenix-ml-masterclass.git](https://github.com/GraceChege831/phoenix-ml-masterclass.git)
   ```
2. Then push it from Git Bash:

```bash
git add README.md
git commit -m "Add detailed README with KWAL wine quality capstone results"
git push
```
