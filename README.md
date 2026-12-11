# BID Stock Price Forecasting: ARIMA vs XGBoost

> Ứng dụng mô hình ARIMA và XGBoost trong dự báo giá cổ phiếu BID trên thị trường chứng khoán Việt Nam
> Course project – *Forecasting and Data Analysis (Dự báo và phân tích dữ liệu)*, Hanoi University of Industry (HaUI), School of Economics, 2026.

Forecasting the daily closing price of **BID (BIDV)** with a classical time-series model (**ARIMA**, Stata) and a machine-learning model (**XGBoost**, Python), then comparing the two.

## Highlights

- **Data:** 2,745 daily observations, 01/01/2015 – 31/12/2025 (target: closing price, unit: thousand VND).
- **ARIMA (Stata):** ADF test shows the raw series is non-stationary (p = 0.4633); after first differencing it becomes stationary. The selected model is **ARIMA(0,1,0)** (random walk with drift, lowest AIC/BIC); residual checks (Ljung–Box) and a 30-day forecast are included.
- **XGBoost (Python):** features are lagged prices (1, 2, 7, 30 days), 7- and 30-day rolling means and calendar variables; chronological 80/20 train/test split; 500 trees, learning rate 0.05, max depth 6. January 2026 is forecast recursively (≈ 40.2 → 48.5).
- **Evaluation:** MAE, RMSE, MAPE.

## Results

| Model | MAE | RMSE | MAPE | Evaluated on |
| --- | --- | --- | --- | --- |
| ARIMA(0,1,0) | 0.501 | 0.742 | 1.49% (R² = 0.996) | full sample, one-step-ahead fitted values |
| XGBoost | 0.924 | 1.281 | – | chronological hold-out test set (last 20%) |

**Caveat:** the two models are evaluated on different samples (in-sample fit for ARIMA, hold-out set for XGBoost), so the figures are not a like-for-like comparison. A random-walk model naturally scores very well on one-step-ahead price-level errors; a fairer comparison would use the same out-of-sample window and a naive baseline.

## Repository structure

```
.
├── data/
│   └── BID_price_history_2015_2025.xlsx   # daily price history (sheet "Demo")
├── notebooks/
│   └── xgboost_forecast.ipynb             # feature engineering, training, evaluation, forecast
├── stata/
│   ├── arima.do                           # ADF test, ACF/PACF, ARIMA, residual tests, forecast
│   └── arima.dta
├── results/
│   └── xgboost_forecast_jan2026.xlsx      # XGBoost forecast for 01/2026
├── reports/
│   └── Bao_cao_Nhom5_du_bao_BID.pdf       # full project report (Vietnamese)
├── requirements.txt
└── README.md
```

## How to run

**XGBoost (Python)**
```bash
git clone https://github.com/<your-username>/bid-stock-forecasting-arima-xgboost.git
cd bid-stock-forecasting-arima-xgboost
pip install -r requirements.txt
cd notebooks
jupyter notebook xgboost_forecast.ipynb
```

**ARIMA (Stata)**: in Stata, `cd` to the repository root, then `do stata/arima.do`.

## Tech stack

Python · pandas · scikit-learn · XGBoost · matplotlib · Stata

## Disclaimer

This is an academic project. Nothing here is investment advice.

## Team

Group 5 – Supervisor: MSc. Trương Hoàng Giang

- Nguyễn Thị Ngọc Linh (team leader)
- Cấn Thị Yến
- Nguyễn Thế Anh Quân
- Đào Văn Duy
- Nguyễn Gia Vũ Hưng

---

## 🇻🇳 Tóm tắt (Tiếng Việt)

Đề tài dự báo giá đóng cửa cổ phiếu BID giai đoạn 2015–2025 (2.745 phiên) bằng ARIMA (Stata) và XGBoost (Python). Chuỗi giá gốc không dừng, sau sai phân bậc 1 được mô hình ARIMA(0,1,0). XGBoost dùng các biến trễ, trung bình trượt và biến thời gian. Chi tiết xem tại `reports/Bao_cao_Nhom5_du_bao_BID.pdf`.
