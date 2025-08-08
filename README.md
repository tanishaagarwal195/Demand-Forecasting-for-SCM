# 📦 Demand Forecasting Models for Supply Chain Management Using Statistical and Machine Learning Algorithms

Demand forecasting is a critical component of any organization's **Supply Chain Management (SCM)** process. It empowers businesses to make data-driven inventory decisions, minimize wastage, and optimize logistics. This project focuses on building a **real-time forecasting model** that analyzes different sales patterns and delivers accurate forecasts using a combination of **Time Series**, **Machine Learning**, and **Ensemble Algorithms**.

The dataset used for this project originates from a **USA-based lighting manufacturing company**, provided by the **Analytic Labs Research Group (India)**. It covers historical sales data from **November 2013 to August 2017** for multiple SKUs (Stock Keeping Units), each exhibiting unique sales behaviors such as:

- **New Product Introductions (NPI)**
- **Seasonal Products**
- **Growing Trends**
- **Declining Trends**
- **Sparse Sales Products**

---

## 📌 Introduction

In today's competitive and fast-paced markets, businesses generate massive volumes of data. Processing this data effectively to **predict future sales** is crucial for making informed strategic decisions. With an increasing variety of product types and sales patterns, it's inefficient to build a separate model for each category. Therefore, this project aims to build **a unified model** capable of handling diverse sales trends and providing high-accuracy forecasts across product categories.

---

## ❓ Research Question

> *"To what extent can the proposed decision integration strategy forecast different sales patterns of products/SKUs (sparse, new introduction, seasonal, seasonal damping) using a combination of Time Series (AR, ARMA, ARIMA, SMA, SES, HWES) and Machine Learning algorithms (Linear Regression, Lasso, Ridge, Elastic Net, etc.) via ensemble methods (AdaBoost, Random Forest, Gradient Boosting), without compromising accuracy or the cyclic nature of the data?"*

---

## 🎯 Objectives and Contributions

### ✅ Objective 1: Data Acquisition & Preparation
- Extracted and cleaned sales data across a defined time period
- Conducted **ABC Classification** to prioritize key SKUs
- Performed **Auto-Correlation (ACF)** and **Partial Auto-Correlation (PACF)** analysis

### ✅ Objective 2: Time Series Modeling
Implemented and evaluated:
- **Auto Regressive (AR)**
- **Simple Moving Average (SMA)**
- **Auto Regressive Moving Average (ARMA)**
- **Auto Regressive Integrated Moving Average (ARIMA)**
- **Simple Exponential Smoothing (SES)**
- **Holt-Winter Exponential Smoothing (HWES)**

Evaluation Metrics: **RMSE**, **MAPE**, **Forecast Accuracy**

### ✅ Objective 3: Machine Learning Models
Tested ML algorithms on sales data:
- **Linear Regression**, **Lasso**, **Ridge**, **Elastic Net**, **Huber**
- **Lasso Lars**, **Passive Aggressive**, **KNN**, **Decision Tree**, **Extra Tree**, **SVM Regressor**

Evaluation Metrics: **RMSE**, **MAPE**, **Forecast Accuracy**

### ✅ Objective 4: Ensemble Modeling
Used ensemble techniques to combine model predictions:
- **AdaBoost**, **Bagging**, **Random Forest**, **Extra Trees**, **Gradient Boosting Regressor**

Worked particularly well for:
- Seasonal products
- Seasonal damping products
- Normal sales SKUs

Struggled with:
- Sparse sales products

### ✅ Objective 5: Forecasting & Evaluation
Built an integrated pipeline for:
- Automated SKU classification by sales pattern
- Forecasting using the best-suited model per SKU

### ✅ Objective 6: Comparative Analysis
Compared all approaches and models to determine the best-performing methods across SKU types.

---

## 📈 Results

- Achieved high accuracy for forecasting seasonal and trend-driven products.
- Demonstrated that **ensemble models outperform single algorithms** for most SKU types.
- Sparse products posed forecasting challenges due to minimal historical data.

---

## 📘 Abbreviations Glossary

| Abbreviation | Full Form                             |
|--------------|----------------------------------------|
| SKU          | Stock Keeping Unit                    |
| NPI          | New Product Introduction              |
| SCM          | Supply Chain Management               |
| AR           | Auto Regressive                       |
| ARMA         | Auto Regressive Moving Average        |
| ARIMA        | Auto Regressive Integrated Moving Avg |
| SMA          | Simple Moving Average                 |
| SES          | Simple Exponential Smoothing          |
| HWES         | Holt-Winter Exponential Smoothing     |
| RMSE         | Root Mean Squared Error               |
| MAPE         | Mean Absolute Percentage Error        |
| ACF          | Auto Correlation Function             |
| PACF         | Partial Auto Correlation Function     |
| KNN          | K-Nearest Neighbors                   |
| BAG          | Bagging                               |
| RF           | Random Forest                         |
| ET           | Extra Trees                           |
| GBM          | Gradient Boosting Machine             |

---

## 🔧 Tech Stack

- **Languages**: Python  
- **Libraries**: Pandas, NumPy, Scikit-learn, Statsmodels  
- **Visualization**: Matplotlib, Seaborn  
- **Time Series Tools**: `statsmodels.tsa`, `pmdarima`  
- **Ensemble Methods**: `sklearn.ensemble`

---

## 📎 Folder Structure

```bash
.
├── Code/                            # Jupyter Notebooks for TS/ML modeling 
├── Input_Data/                      # Raw & preprocessed data files
├── Output Files/                    # Trained models & results
├── Visualization/                   # Forecast plots & evaluation metrics
├── README.md                 

```             
## 📌 Future Scope
- Improve sparse SKU forecasting with Bayesian or zero-inflated models
- Deploy as a microservice for real-time SKU forecasting
- Add UI/dashboard for SKU analysis
- Automate pattern classification of SKUs