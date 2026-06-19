# NBA Draft Value Analysis

## Overview

This project explores how NBA draft position and salary relate to player performance.

Using over 5,600 NBA player-seasons from 2010–2025, I developed machine learning models to estimate expected scoring output based on:

- Salary
- Draft Position
- Age
- NBA Experience

The project also includes an interactive Tableau dashboard to visualize draft value and player performance trends.

---

## Tools

- Python
- Pandas
- Scikit-Learn
- Tableau
- Matplotlib
- Seaborn

---

## Dataset

- NBA Salaries Dataset (Kaggle)
- NBA Draft History Dataset

Total observations: **5,685 player-seasons**

---

## Machine Learning Performance

| Model | R² | MAE |
|---------|---------|---------|
| Linear Regression | 0.435 | 3.76 |
| Random Forest | 0.552 | 3.31 |

The Random Forest model outperformed Linear Regression and explained approximately 55% of the variation in player scoring.

---

## Tableau Dashboard

![Dashboard](dashboard/tableau_dashboard.png)

---

## Average PPG by Draft Tier

![Draft Tier Analysis](outputs/average_ppg_by_draft_tier.png)

Key finding:

- Top-5 draft picks averaged approximately 14.2 PPG.
- Second-round picks averaged approximately 6.7 PPG.

---

## Feature Importance

![Feature Importance](outputs/feature_importance2.png)

Salary was the strongest predictor of scoring performance, followed by draft position.

---

## Actual vs Predicted Performance

![Actual vs Predicted](outputs/actual_vs_predicted_ppg.png)

The Random Forest model achieved an R² score of 0.55 and a mean absolute error of 3.31 PPG.

---

## Key Findings

- Earlier draft selections generally produced higher scoring output.
- Salary showed a strong positive relationship with player performance.
- Draft position remains relevant but does not fully determine NBA success.
- Several late-round and undrafted players substantially exceeded model expectations.

---

## Future Improvements

- Include advanced metrics such as BPM, VORP, PER, and Win Shares.
- Incorporate team context and player role.
- Predict career value instead of single-season scoring production.