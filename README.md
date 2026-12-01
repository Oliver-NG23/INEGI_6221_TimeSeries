# Time Series of Healthcare System 6221 INEGI 

The healthcare system in Mexico faces a critical low hostpital staffing, accorging to news reports and constant strikes, operating below the international standards. This issue is exacerbated by a unequal distribution of the hospital staff, leading to hospital overcrowding, delays on the service,shortage of medical supplies ,and a long working hours that compromises both, quality of care attention and the well-being of heathcare workers.

## Goals
* Analyze relationships between the variables.
* Build a model to predict hospital sector 6221.

## Findings

### 1. Trends 
The evolution of financial indicator in Mexico´s hostpitals sector from 2013 to 2025 from definitive data.As shown in the graph, there is a consistent increase in personal expenses and total remuneration, while hospital income also grows, albeit with some fluctuations.
Primarily after 2020, rising labor costs and expenses may reflect increasing pressure on hospital supplies; these trends are relevant for addressing the issue of hospital understaffing

![Hospital Trends](Hospital%20Trends.png)

### 2. SARIMA vs SARIMAX

| Modelo | MAE | MSE | RMSE |
| :--- | :---: | :---: | :---: |
| SARIMA | 0.49587 | 0.66738 | 0.81693 |
| SARIMAX | 0.48743 | 0.64380 | 0.80237 |

We found in the data set, that the model have the gratest variation in Perios of COVID, therefore we add a exogenous variable.
In conlcusion the model SARIMA and SARIMAX have almost the same accurancy, that shows that the model SARIMA(Less complex model), can capture successfully trends, 
specially considering that the series contains a limited data set.

### 3. Predictions

![Predictions SARIMA vs SARIMAX](Predictions%20SARIMA%20vs%20SARIMAX.png)

Evaluating Sector 6221 shows that both the **SARIMA** (MAE: 0.4959 | RMSE: 0.8169) and **SARIMAX** (MAE: 0.4874 | RMSE: 0.8024) models achieve high accuracy and stable residuals, with average monthly errors below 0.5 points. Including the COVID-19 variable in the SARIMAX model slightly improves the fit by accounting for outliers without distorting the overall growth trend, yielding consistent projections between both models. 

Economically, this high accuracy reflects the stability of the healthcare sector, which is anchored by committed budgets, fixed staffing, and recurring demand. Over the medium term, however, the widening confidence intervals properly capture the compounding uncertainty of an integrated series (𝑑=1), accounting for future risks like public spending shifts, medical inflation, and seasonal outbreaks to support prudent financial planning.

## 4. Overall

| Fecha      | REAL DATA | SARIMA  | SARIMAX |
|------------|----------:|--------:|--------:|
| 2024-07-01 | 114.0699  | 114.0772 | 114.0770 |
| 2024-08-01 | 114.5173  | 113.9061 | 113.9063 |
| 2024-09-01 | 114.3395  | 114.5336 | 114.5336 |
| 2024-10-01 | 114.7391  | 114.3654 | 114.3655 |
| 2024-11-01 | 114.9979  | 114.6042 | 114.6047 |
| 2024-12-01 | 114.9558  | 114.8244 | 114.8249 |

We can see the high accuracy of both models with the real data; To convert the index back into real values, we simply divide the monthly index (base 2018 = 100) by 100 and multiply it by the actual value recorded in the base period.
* Having a **99.5% baseline accuracy** into real values, if a healthcare sector 6221 had **1,000 direct employees in 2018**, and have a growth rate in **2024(Real data) of 114.9558** the staff **increases only 150** in six years.

## Technologies
* Python 3 (Pandas, NumPy, Matplotlib, Seaborn, statsmodels)
* Jupyter Notebook

## Data set
* https://www.inegi.org.mx/datosabiertos/

