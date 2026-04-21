# Retail-Demand-Forecasting
Predictive analytics project using Facebook Prophet to forecast multi-store retail demand. Features time-series decomposition, automated seasonality detection, and MAPE-based model validation.

**Project Overview**
In a multi-store retail environment, inventory is a liability if it sits on shelves and a lost opportunity if it runs out. This project uses five years of historical sales data (913,000 transactions) to build a predictive model that forecasts daily demand for 50 items across 10 store locations.

By accurately predicting future sales, businesses can optimize their supply chain, reduce warehouse holding costs, and ensure high-demand items are always in stock.

---

## Key Business Insights
 - The Summer Peak: Analysis revealed a 35% increase in total volume every July. This suggests a seasonal procurement cycle that must begin in Q2 to avoid stockouts.

 - Weekend Operations: Sunday represents the highest sales volume of the week (the "Sawtooth" pattern). I recommended a 20% increase in weekend staffing levels to handle the surge.

 - Store Disparity: Store 10 consistently out-performed Store 1 by nearly 2x, despite following identical seasonal trends, indicating a higher localized market density.

---

## Technical Workflow
1. Data Engineering & EDA
 - Aggregated 913,000 rows into a clean daily time-series format using Pandas.

 - Visualised 5-year trends to identify Yearly Seasonality and Weekly Cycles.

 - Compared high vs. low performing stores to ensure model scalability.

2. Time-Series Modelling

<img width="848" height="528" alt="image" src="https://github.com/user-attachments/assets/d97c361b-deba-47f1-bfb4-e860d0c6735d" />

- Model: Implemented Facebook Prophet to handle non-linear trends and complex holiday effects.

 - Components: Decomposed the series to isolate the growth trend from the seasonal "noise."

3. Model Valisation (The "Score")
 - Model: Implemented Facebook Prophet to handle non-linear trends and complex holiday effects.
 - Performance: Achieved an average MAPE of 4.39%, demonstrating an accuracy rate of over 95% in predicting daily demand across 10  locations.
 - Reliability: The model's high precision (under 5% eroor) allows for significant reductions in safety stock, potentially saving thousands in monthly holding costs.

---

## Addressing Data Sparsity & Zero-Demand Logic
In the raw dataset, days with no sales for specific items were represented as missing entries. To maintain a continuous time-series for Facebook Prophet, I performed the following:

**Zero-Filling (Imputation):** Systematically filled gaps with 0 sales to ensure the model recognized periods of low demand rather than treating them as missing observations.

**Business Logic Impact:** This prevented the model from 'hallucinating' demand during slow periods, resulting in a more conservative and accurate MAPE (Mean Absolute Percentage Error).

**Scale Management:** Handled this across **913,000 rows**, ensuring the data remained performant for the forecasting engine.

---

## Visualisations
90-Day Forecast
<img width="989" height="612" alt="90_day_sales_forecast" src="https://github.com/user-attachments/assets/75b750b1-9d07-4b16-86d0-baa7969a1ac7" />

Figure 1: The model's prediction for the next 3 months, including the 95% confidence interval (shaded blue area).

Seasonal Decomposition
<img width="886" height="890" alt="Forecast_trend_weekly_yearly" src="https://github.com/user-attachments/assets/784175d0-3b0d-4c50-895b-6a0c67d1d04b" />

Figure 2: Breaking down the data into overall growth Trend (top). Weekly cycle (middle), and Yearly seasonality (bottom)
