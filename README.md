# 🌫️ Air Quality Index (AQI) Prediction

## 📌 Project Overview
This project focuses on predicting air quality levels using pollutant concentration
and geographic information. Due to the absence of official AQI labels, **RSPM
(Respirable Suspended Particulate Matter)** is used as a proxy for air quality.

The project emphasizes **real-world data challenges**, including missing values,
high-cardinality categorical features, and non-linear relationships.

---

## 📊 Dataset Description
The dataset contains air pollution measurements across multiple Indian states and
monitoring stations, including:

- **SO₂** – Sulphur dioxide concentration
- **NO₂** – Nitrogen dioxide concentration
- **RSPM** – Air quality proxy (target variable)
- **State** – Encoded using aggregation
- **Location** – Encoded using aggregation
- **Monitoring Area Type** – Residential, Industrial, Rural, etc.

---

## 🧹 Data Preprocessing
- Columns with extreme missing values (PM2.5, SPM) were removed
- Missing numerical values were handled using **median imputation**
- High-cardinality categorical features (`state`, `location`) were encoded using
  aggregation-based techniques
- Area type was one-hot encoded
- All features were converted to numeric form

---

## 📊 Exploratory Data Analysis
- Pollution values show strong right skew and natural outliers
- NO₂ shows moderate correlation with air quality
- SO₂ shows weaker correlation
- Location and geographic factors strongly influence pollution levels

---

## 🤖 Model Training

### Models Used:
- **Linear Regression** (baseline)
- **Random Forest Regressor** (non-linear model)

### Performance Comparison:
| Model | R² Score | RMSE |
|------|---------|------|
| Linear Regression | ~0.38 | ~56 |
| Random Forest | ~0.50 | ~51 |

---

## 🔍 Feature Importance Insights
- Geographic location is the strongest predictor
- NO₂ contributes more than SO₂
- Industrial areas show higher pollution levels
- Results align with domain knowledge and EDA findings

---

## 📈 Key Takeaways
- Air quality prediction is inherently complex and noisy
- Tree-based models handle pollution data better than linear models
- Geographic encoding adds significant predictive power
- Interpretability is as important as accuracy in environmental modeling

---

## 🚀 Future Work
- AQI category classification (Good / Moderate / Poor)
- Time-series forecasting
- Weather feature integration
- Hyperparameter tuning
