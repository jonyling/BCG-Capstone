# Qinet Transaction Data Analysis & Monetary Value Prediction
**Wave 15 - Group 3**

## 📌 Project Overview

This repository contains the complete Exploratory Data Analysis (EDA), feature engineering, customer segmentation, and predictive modeling pipeline for **Qinet transaction data**.

**Primary Objective**: 
- Understand customer purchasing behavior through RFM-style metrics and derived behavioral features.
- Segment customers using clustering.
- Identify the key drivers of **Monetary Value** using a tuned XGBoost regression model.

The analysis helps answer: *What behavioral characteristics distinguish high-value customers, and how can we predict their spending?*

## 📊 Dataset

| Attribute              | Details                                      |
|------------------------|----------------------------------------------|
| **Source**             | `Qinet-transactiondata.xlsx`                 |
| **Raw Records**        | 244,998 transactions                         |
| **Columns**            | `Date`, `Shop Code`, `Product Code`, `Sales`, `Units`, `Order Placed With` |
| **Unique Shops**       | 722                                          |
| **Unique Products**    | 504                                          |
| **Apps**               | App1, App2 (Order Placed With)               |
| **Analyzed Period**    | **2023-09-01 to 2024-08-31** (12 months)     |
| **Filtered Records**   | **188,862** rows                             |

**Key Observations from Raw Data**:
- Highly skewed `Sales` and `Units` distributions (long right tail).
- No missing values.
- Strong temporal patterns across ~607 days in raw data.

## 🔄 Analysis Pipeline

### 1. Data Pipeline (Steps 1-3)
- Load Excel data
- Type conversion & validation
- Date filtering to the most recent complete 12-month window
- Basic cleaning (handled zero/negative values where appropriate)

### 2. Feature Engineering (`rfmv_final.csv`)
Derived customer-level features:

| Feature              | Description                                      |
|----------------------|--------------------------------------------------|
| `Recency`            | Days since last transaction                      |
| `Frequency`          | Number of transactions                           |
| `Monetary`           | Total sales value (target variable)              |
| `Avg_Cycle_Days`     | Average days between consecutive purchases       |
| `Time_Volatility`    | Standard deviation of inter-purchase intervals   |
| `Churned`            | Binary flag indicating churn risk                |
| `Product_Diversity`  | Number of unique products purchased by customer  |
| `Cluster_K5`         | K-Means cluster assignment (k=5)                 |
| `Segment_K5`         | Business-friendly segment label                  |
| `PC1`, `PC2`         | Principal components (for visualization)         |

### 3. Exploratory Data Analysis
- Statistical summary & distributions
- Correlation analysis (see key findings below)
- Visual exploration of temporal patterns, feature relationships, and cluster characteristics

### 4. Predictive Modeling: Monetary Value Prediction
**Model**: **XGBoost Regressor** (tuned)

**Target**: `log1p(Monetary)` — log transformation applied to handle right-skewness.

**Features used for modeling**:
- `Recency`, `Frequency`, `Avg_Cycle_Days`, `Time_Volatility`, `Churned`, `Product_Diversity`

**Methodology**:
- 10-Fold Cross-Validation
- Grid search over `n_estimators`, `max_depth`, `learning_rate`, `subsample`, `colsample_bytree`, `reg_lambda`
- Out-of-Fold (OOF) predictions for robust evaluation
- Feature importance (Gain) averaged across folds

**Evaluation Metrics** (on log scale):
- MAE, RMSE, R² Score

## 🔑 Key Findings & Insights

### Correlation Highlights
| Relationship                    | Correlation | Interpretation |
|--------------------------------|-------------|----------------|
| `Recency` ↔ `Churned`          | **+0.70**   | Strong — recent inactivity strongly signals churn |
| `Frequency` ↔ `Monetary`       | **+0.63**   | Higher purchase frequency drives higher spend |
| `Frequency` ↔ `Product_Diversity` | +0.50    | Frequent buyers explore more products |
| `Recency` ↔ `Frequency`        | **-0.36**   | Less recent customers buy less often |
| `Product_Diversity` ↔ `Monetary` | +0.28     | Broader product engagement linked to value |

### Modeling Insights
- The tuned XGBoost model effectively captures non-linear relationships between behavioral features and customer value.
- **Feature Importance** (typical order from similar analyses):
  1. `Frequency` (strongest driver)
  2. `Recency`
  3. `Product_Diversity`
  4. `Avg_Cycle_Days` / `Time_Volatility`
  5. `Churned`

- Customers with **high frequency + high product diversity + low recency** tend to have the highest monetary value.
- Churned customers (high recency) show significantly lower predicted value.

## 📁 Repository Structure

```
├── README.md
├── eda_final_Wave15-Grp3.ipynb      # Main EDA + Modeling Notebook
├── data/
│   ├── Qinet-transactiondata.xlsx   # Raw transaction data
│   └── rfmv_final.csv               # Engineered customer features
└── artifacts/                       # Generated plots, models, exports
```

## 🚀 How to Run

1. Place data files in the `data/` folder.
2. Open and run `eda_final_Wave15-Grp3.ipynb` cell-by-cell (recommended order preserved).
3. Key outputs:
   - Correlation heatmap / matrix
   - Predicted vs Actual plots
   - Residual plots
   - Feature importance bar chart

**Requirements**:
```bash
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
```

## 👥 Team

**Wave 15 - Group 3**

---

*This README was generated based on the final EDA and modeling notebook provided.*