# 🏠 Module 2 — House Prices: предобработка и регрессия

**Автор:** Захаров Николай Сергеевич, АСОиУбз-23-2 (ЗФО)  
**Дата обучения:** 2026-12-15  

## 📊 Результаты

| Модель | RMSE(log) | MAE(log) | R²(log) | RMSE($) | MAE($) | Время, с |
|--------|-----------|----------|---------|---------|--------|----------|
| LinearRegression | 0.1333 | 0.0919 | 0.8946 | 22 500 | 15 641 | 0.0173 |
| Ridge | 0.1324 | 0.0885 | 0.8960 | 21 925 | 15 260 | 6.1585 |
| **Lasso** ⭐ | **0.1230** | **0.0831** | **0.9103** | **19 806** | **14 187** | 3.1311 |
| ElasticNet | 0.1251 | 0.0860 | 0.9072 | 21 370 | 14 792 | 0.0630 |
| GradientBoosting (бонус) | 0.1245 | 0.0829 | 0.9080 | 20 400 | 14 308 | 2.8592 |

**Лучшая модель:** `Lasso` — **R² = 0.9103** (в долларах R² = 0.9290). Цель R² ≥ 0.90 достигнута.

## 🚀 Быстрый старт

```python
import joblib, requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/abuser-art/ml-course-zakharov/main/module-2-house-prices"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/best_model.pkl").content))
scaler = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/scaler.pkl").content))
```

## 📁 Структура
- `notebook.ipynb` — полный отчёт из 14 разделов
- `data/` — `train.csv`, `test.csv`, `sample_submission.csv`, `data_description.txt`, `house_prices_info.md`
- `models/` — 4 обязательные модели + Gradient Boosting + `best_model.pkl`, `scaler.pkl`, `feature_cols.json`, `metrics.json`
- `examples/` — графики (`eda_plots.png`, `target_distribution.png`, `missing_values.png`, `outliers.png`, `feature_importance.png`, `predictions_scatter.png`)
- `requirements.txt` — зависимости модуля
