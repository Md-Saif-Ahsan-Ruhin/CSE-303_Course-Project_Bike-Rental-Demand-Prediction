# Seoul Bike Sharing Demand Prediction

A machine learning project for **CSE303 (Statistics for Data Science)** focused on predicting hourly bike rental demand in Seoul using meteorological and temporal features.

## Project Overview
Urban bike-sharing systems require accurate demand forecasting to ensure optimal bike availability across stations. This project analyzes hourly bike rental records alongside weather conditions and seasonal indicators to build and compare regression models for demand prediction.

## Dataset
* **Source:** [UCI Machine Learning Repository – Seoul Bike Sharing Demand](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand)
* **Size:** 8,760 hourly records and 14 attributes (with zero missing values).
* **Key Features:** Date (extracted `Month`), `Hour`, `Temperature(°C)`, `Humidity(%)`, `Wind speed (m/s)`, `Visibility`, `Solar Radiation`, `Rainfall`, `Snowfall`, `Seasons`, `Holiday`, and `Functioning Day`.
* **Target Variable:** `Rented Bike Count`

## Methodology
1. **Exploratory Data Analysis (EDA):** Analyzed hourly commuting peaks, seasonal variations, and correlations between weather conditions and rental counts.
2. **Preprocessing Pipeline:** Split data into 80% training (7,008 rows) and 20% testing (1,752 rows). Applied `StandardScaler` to numerical features and `OneHotEncoder` to categorical features inside a unified Scikit-learn `Pipeline` to prevent data leakage.
3. **Model Training & Evaluation:** Evaluated a mean baseline alongside Linear Regression, Decision Tree Regressor, and Random Forest Regressor using MAE, RMSE, and $R^2$ metrics.

## Model Performance
| Model | MAE | RMSE | $R^2$ Score |
| :--- | :---: | :---: | :---: |
| Simple Baseline (Mean) | 520.94 | 645.48 | -0.0000 |
| Linear Regression | 330.33 | 440.63 | 0.5340 |
| Decision Tree Regressor | 169.62 | 286.63 | 0.8028 |
| **Random Forest Regressor** | **139.86** | **232.33** | **0.8704** |

**Key Finding:** The **Random Forest Regressor** achieved the strongest performance ($R^2 = 0.8704$), capturing non-linear relationships across daily commuting hours and seasonal weather shifts.

## Repository Contents
* `CSE303_Bike_Rental_Demand.ipynb` — Complete Jupyter Notebook containing EDA, preprocessing, model training, and evaluation.
* `IEEE_Project_Report.pdf` — Formal IEEE-formatted project report.
* `Project_Presentation.pdf` — Presentation slides summarizing methodology and results.

## Team Members
* **Md. Saif Ahsan Ruhin** (`2024-1-60-198`) — Exploratory data analysis, visualization generation, error analysis, and IEEE report preparation.
* **Md. Mahmudul Hasan Fatin** (`2023-3-60-182`) — Dataset preprocessing, feature engineering, baseline & regression modeling, and GitHub repository management.

