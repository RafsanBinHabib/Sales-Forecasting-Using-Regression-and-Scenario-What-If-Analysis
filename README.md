# Sales Forecasting Using Regression and Scenario (What-If) Analysis

Business data analysis project for course **BI334 – Data Analysis and Business Modeling**, Daffodil International University. The project uses multiple linear regression and sensitivity/what-if analysis to forecast e-commerce sales and evaluate business decision scenarios.

## Overview

An e-commerce business needs to forecast daily **Units Sold** to guide inventory, marketing spend, and discount decisions. This project builds a multiple linear regression model using Price, Discount, and Marketing Spend as predictors, validates it with an in-sample and out-of-sample train/test split, and runs sensitivity and scenario ("what-if") analysis to support business recommendations.

**Key finding:** Neither in-sample (R² ≈ 0.001) nor out-of-sample (R² < 0) results show a reliable relationship between the tested features and sales — forecasting the historical average currently outperforms the regression model. See `Report/232_16_052_18_A_BI334_Assignment.pdf` for full analysis and discussion.

## Repository Structure

```
Sales-Forecasting-Using-Regression-and-Scenario-What-If-Analysis/
├── Code/
│   └── main.ipynb   # Data analysis, regression, sensitivity & scenario analysis
├── Dataset/
│   └── Ecommerce_Sales_Prediction_Dataset.csv   # E-commerce Sales Prediction Dataset (Kaggle)
├── Charts/
│   └── chart1_monthly_trend.png   # Monthly sales trend, correlation heatmap, category boxplot
├── Report/
│   └── 232_16_052_18_A_BI334_Assignment.pdf   # Full written report
└── Results/
    └── descriptive_stats.csv  # Descriptive statistics output
```

## Dataset

**Source:** [E-commerce Sales Prediction Dataset](https://www.kaggle.com/datasets/nevildhinoja/e-commerce-sales-prediction-dataset) (Kaggle)

**Fields:** `Date`, `Product_Category`, `Price`, `Discount`, `Customer_Segment`, `Marketing_Spend`, `Units_Sold`
**Size:** 1,000 daily records (Jan 2023 – Sep 2025)

## Methodology

1. **Data Cleaning** — cleaned tidy and dirty data
2. **Exploratory Data Analysis** — performed plots
3. **Descriptive & correlation analysis** — summary statistics and exploratory charts.
4. **Regression model** — `Units_Sold ~ Price + Discount + Marketing_Spend` (Python, `statsmodels`).
5. **Model validation** — 80/20 train/test split (`scikit-learn`) to check out-of-sample generalization.
6. **Sensitivity analysis** — tested ±10–20% changes in Price, Discount, and Marketing Spend.
7. **Scenario comparison** — compared an aggressive discount/marketing strategy vs. a premium-pricing strategy.

## Tools Used

- Python (pandas, statsmodels, scikit-learn, matplotlib, seaborn)
- Jupyter Notebook

## How to Run

```bash
pip install pandas statsmodels scikit-learn matplotlib seaborn
jupyter notebook Code/main.ipynb
```

Update the dataset path in the notebook to point to `Dataset/Ecommerce_Sales_Prediction_Dataset.csv` if needed.

## Author

Rafsan Bin Habib 
Daffodil International University
