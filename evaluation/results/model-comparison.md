# Forecast model comparison

Dataset `ds-6853575c446b`: 219 training rows and 67 test rows from 16 / 4 simulation runs (split by run). Engine 1.1.0, model version `forecast-20261221-060205`.

| Target | Model | MAE | RMSE | R² | Fit time (s) | Selected |
| --- | --- | --- | --- | --- | --- | --- |
| revenue | persistence (reference) | ₹91,875 | ₹161,732 | 0.9491 | 0.0 |  |
| revenue | linear_regression | ₹453,971 | ₹631,817 | 0.2226 | 0.0 |  |
| revenue | random_forest | ₹140,725 | ₹209,699 | 0.9144 | 0.2 | ✓ |
| revenue | xgboost | ₹145,432 | ₹240,522 | 0.8873 | 1.1 |  |
| customers | persistence (reference) | 94.0 | 114.5 | 0.9812 | 0.0 |  |
| customers | linear_regression | 468.7 | 556.7 | 0.5565 | 0.0 |  |
| customers | random_forest | 222.0 | 354.0 | 0.8207 | 0.2 | ✓ |
| customers | xgboost | 188.6 | 378.0 | 0.7955 | 0.2 |  |
| churnRate | persistence (reference) | 0.0102 | 0.0240 | 0.5381 | 0.0 |  |
| churnRate | linear_regression | 0.0733 | 0.0816 | -4.3330 | 0.0 |  |
| churnRate | random_forest | 0.0146 | 0.0291 | 0.3205 | 0.2 |  |
| churnRate | xgboost | 0.0141 | 0.0287 | 0.3414 | 0.2 | ✓ |

Revenue errors are in rupees; churnRate is a monthly fraction. The persistence row is a
reference, not a candidate: it predicts that next month equals this month.
