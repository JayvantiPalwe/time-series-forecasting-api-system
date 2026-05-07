# time-series-forecasting-api-system
End-to-End Time Series Forecasting System with REST API integration using SARIMA, Prophet, XGBoost, and LSTM models to forecast next 8 weeks of state-wise sales. The project includes data preprocessing, feature engineering, automatic best model selection, evaluation metrics, and FastAPI deployment.
# End-to-End Time Series Forecasting System with REST API

## Project Overview
This project forecasts the next 8 weeks of state-wise sales using historical sales data.  
The system is designed as a production-ready forecasting pipeline with automatic model selection and REST API deployment.

---

## Objective
- Forecast future sales for each state
- Handle missing dates and missing values
- Perform feature engineering
- Train multiple forecasting models
- Compare model performance
- Select the best model automatically
- Expose predictions through REST API

---

## Models Implemented
1. SARIMA
2. Facebook Prophet
3. XGBoost
4. LSTM

---

## Feature Engineering
The following features were created:
- Lag Features (t-1, t-7, t-30)
- Rolling Mean
- Rolling Standard Deviation
- Day of Week
- Month Feature
- Holiday Flag

---

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- TensorFlow/Keras
- Prophet
- Statsmodels
- FastAPI

---

## Evaluation Metrics
- RMSE
- MAE
- MAPE

---

## API Endpoint
```python
/predict
```

---

## Sample API Response
```json
{
  "forecast": [1200, 1250, 1300, 1280]
}
```

---

## Project Workflow
Dataset → Preprocessing → Feature Engineering → Model Training → Model Evaluation → Best Model Selection → FastAPI Deployment

---

## Author
Jayvanti Palwe
