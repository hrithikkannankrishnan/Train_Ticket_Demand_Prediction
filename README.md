# Estimating Demand Function for Train Travel

This repository contains the code, data-preparation scripts, and econometric models used to **empirically estimate the demand function for train travel** using detailed ticket-sales data from a specific train station. The analysis provides insights into **consumer behavior, price responsiveness, and travel patterns**, emphasizing causal inference and methodological rigor.

---

## Objective

Empirically estimate the demand function for train travel by analyzing transactional ticket data to understand:

* How price affects seat demand (elasticity estimation)
* Consumer booking behavior across trip types and time windows
* Segment-specific price sensitivity for managerial decision-making

> The study employs econometric models that address **endogeneity**, **data structure**, and **functional-form selection** to ensure causal interpretability.

---

##  Data Preparation

Key feature engineering steps:

* `days_to_departure` — booking window
* `log_price`, `log_seats` — log transformations for elasticity estimation
* `trip_type` — categorical feature (Oneway / Return / Neither)
* `Cumulative_sales`, `Train_Number_All`, and `Ym` — control for demand pressure, train fixed effects, and seasonality

Outlier treatment (winsorization) and unit standardization were also performed.

---

## Econometric Framework

1. **Baseline Model:** OLS (log–log form) to capture elasticity.
2. **Causal Estimation:** IV–2SLS using leave-one-out train×month mean price as instrument.
3. **Count Specification:** Poisson IV (2SRI) to handle discrete seat-count data.
4. **Fixed Effects:** Year–Month FE and Train FE to control unobserved heterogeneity.

---

## Key Results

* Demand follows the law of demand: price ↑ → quantity ↓.
* 2SLS elasticity = **–1.26**, indicating **elastic demand**.
* OLS underestimated the causal effect due to endogeneity.
* Poisson-IV model yields elasticity ≈ **–0.98**, confirming robustness.
* Segment-specific results suggest targeted pricing and differentiated promotions.

---

## Managerial Insights

* **Dynamic Pricing:** Adjust fares by customer sensitivity and trip timing.
* **Targeted Marketing:** Focus promotions on price-elastic segments.
* **Inventory Planning:** Optimize seat allocation using calibrated demand predictions.

---

## Tech Stack

* **Language:** Python
* **Libraries:** pandas, statsmodels, linearmodels, matplotlib
* **Modeling:** OLS, 2SLS (IV), Poisson 2SRI
* **Visualization:** Matplotlib & Seaborn calibration and elasticity plots

---

## Repository Structure

```
├── data/                     # Raw & cleaned datasets
├── notebooks/                # Jupyter notebooks for analysis
├── scripts/                  # Python scripts for data prep & modeling
├── results/                  # Output plots & tables
├── README.md
└── report.pdf                # Final project report
```

---

## 👥 Authors 

* Erica Chi Yi Tung
* Hrithik Kannan Krishnan
* Om Sanjay Gorakhia
* Priyanshi Verma
* Sai Ashwin Kumar Chandramouli


