# Air Quality Prediction (India)

Predicting the **Air Quality Index (AQI)** of Indian cities from daily pollutant measurements, comparing linear models, tree-based models and gradient boosting.

## Overview

Air quality has a major impact on human health and the environment. The main pollutants that drive air quality in India are:

* **PM2.5 and PM10**: inhalable particulate matter
* **NO, NO2, NOx**: nitrogen oxides
* **NH3**: ammonia
* **CO**: carbon monoxide
* **SO2**: sulphur dioxide
* **O3**: ozone
* **Benzene, Toluene, Xylene**: volatile organic compounds

The goal of the project is to predict AQI accurately from these pollutant values. AQI summarizes how polluted the air is and what that means for public health, so reliable predictions help decision makers issue health warnings, shape environmental policy, manage traffic and industry, and help people plan their daily activities.

## Business problem

**What problem are we solving with machine learning?**
We analyze the factors that drive AQI and use machine learning to predict AQI from pollutant measurements (PM2.5, PM10, NO, NO2, NOx, NH3, CO, SO2, O3, Benzene, Toluene, Xylene). The predictions can be used to monitor air quality and to design improvement strategies.

**Why does it matter?**
Accurate AQI prediction is important for public health, environmental sustainability and biodiversity. It allows authorities and the public to act on air pollution: issuing health alerts, introducing regulations, optimizing industrial and traffic management, and improving quality of life.

**How is it solved today without ML?**
Mostly with basic statistical methods and expert judgement. Data from monitoring stations is analyzed to report daily or hourly AQI values, but these methods are limited when it comes to forecasting and to capturing complex relationships between pollutants.

**Who would use the results?**
- **Ministries of Environment and Health**: monitoring air quality, developing policy and regulation, protecting public health
- **Environmental agencies**: monitoring and regulating air quality
- **Public health authorities**: issuing health warnings and informing the public
- **Municipalities**: traffic management and decisions on industrial activity
- **Industry and businesses**: reducing emissions, staying compliant and adopting greener practices
- **Academic and research institutions**: research on air quality and environmental impact
- **The general public**: planning daily activities around air quality forecasts

## Data

[Air Quality Data in India (2015–2020)](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india) on Kaggle, file `city_day.csv`: **29,531 daily measurements** from 26 Indian cities between 01-01-2015 and 01-07-2020. The data contains historical AQI values, which are used as the training target.

| Column | Description |
|---|---|
| `City` | City where the measurement was taken |
| `Date` | Measurement date |
| `PM2.5` … `Xylene` | Measured pollutant values |
| `AQI` | Air Quality Index (**target**) |
| `AQI_Bucket` | AQI category (Good, Satisfactory, Moderate, Poor, Very Poor, Severe) |

**Known data issues**
- **Missing values** in many columns, including the target (`AQI`)
- **Data types**: `Date` is loaded as `object` and converted to `datetime`
- **Seasonality**: values vary strongly with the season

## Approach

1. **Exploratory analysis**: missing value table, distributions, box plots for outliers
2. **Cleaning**: outliers replaced with Q1 / Q3 using the IQR rule, `AQI_Bucket` dropped (it is derived from AQI), rows without AQI removed
3. **Feature selection**: correlation heatmap; `Benzene`, `Xylene` and `O3` dropped because of their weak correlation with AQI
4. **Visual analysis**: yearly and monthly AQI trends, most polluted cities, city-level PM2.5 / CO / AQI comparison
5. **Preparation**: 60 / 20 / 20 train / validation / test split, mean imputation and `StandardScaler` fitted on the training set only, one-hot encoding of `City`
6. **Modelling**: Linear Regression, Ridge, Lasso, ElasticNet, SGDRegressor, SVR, Gradient Boosting (tuned with `RandomizedSearchCV`), Decision Tree and Random Forest, compared against mean and random baselines

## Key findings

- **Seasonality:** AQI peaks in **December–January** (winter heating and higher fuel use) and is lowest in **June–July** (the monsoon disperses and cleans the air).
- **Delhi** has the highest pollution for almost every pollutant.
- **PM2.5** is the strongest driver of AQI, followed by PM10, CO and NOx.

## Results (R²)

> **Note:** These scores come from the earlier version of the notebook, where the validation split was taken from the full dataset, so the test set overlapped with the training data and test scores were optimistic. The split and the baseline R² calculation have since been fixed; re-running the notebook will update the scores (expect somewhat lower test values).

| Model | Train | Validation | Test |
|---|---|---|---|
| Linear Regression | 0.709 | 0.703 | 0.706 |
| Ridge | 0.709 | 0.703 | 0.706 |
| SGDRegressor | 0.709 | 0.703 | 0.706 |
| ElasticNet | 0.642 | 0.638 | 0.640 |
| Lasso | 0.687 | 0.681 | 0.686 |
| SVR (linear) | 0.685 | 0.683 | 0.685 |
| Gradient Boosting | 0.838 | 0.829 | 0.840 |
| Gradient Boosting (tuned) | 0.931 | 0.857 | 0.918 |
| Decision Tree | 1.000 | 0.737 | 0.949 |
| **Random Forest** | **0.980** | **0.857** | **0.956** |

Random Forest gives the best overall performance. The decision tree overfits the training data (train R² ≈ 1.00, validation ≈ 0.74). A mean-value baseline scores R² ≈ 0 and a random baseline scores well below zero, so every model clearly learns real structure in the data.

## How to run

The notebook downloads `city_day.csv` automatically from Kaggle with [`kagglehub`](https://github.com/Kaggle/kagglehub), so no manual download is needed. It runs directly in Google Colab; locally you may need [Kaggle API credentials](https://www.kaggle.com/docs/api).

```bash
pip install numpy pandas matplotlib seaborn plotly scikit-learn kagglehub jupyter
jupyter notebook India_Air_Quality_Prediction.ipynb
```

## Tech stack

Python · pandas · NumPy · Matplotlib · Seaborn · Plotly · scikit-learn · kagglehub
