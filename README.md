# California Housing Price Prediction

## Overview
Built a **Gradient Boosting regression model** to predict California housing prices using the California Housing dataset (20,000+ records). Achieved an **R² of 0.82** (82% variance explained) with an RMSE of 0.49.

## Tools & Libraries
- **Python** (primary language)
- Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn

## Methods
- **Gradient Boosting Regressor** (scikit-learn)
- Feature engineering and data preparation
- Train/test split with StandardScaler
- Feature importance analysis
- Model evaluation: RMSE, R²

## Key Findings
- **Median income** was by far the most influential predictor of housing prices
- Location features (latitude, longitude) and housing characteristics (rooms, age) also contributed significantly
- Model explains 82% of price variance, suitable for real estate valuation and lending risk assessment

## Files
- `California_Housing_Prediction.ipynb` — Jupyter Notebook with full analysis
- `California_Housing_Prediction.html` — Rendered HTML report
- `data/` — Dataset (fetched via sklearn.datasets)

## Author
**Kye Jones** — MS in IT Management (Data Analytics), Central Washington University
Completed as part of IT 684: Approaches to Data Mining for IT Managers

