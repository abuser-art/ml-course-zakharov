# 🏠 Module 2 — House Prices: предобработка и регрессия

**Автор:** Захаров Николай Сергеевич, АСОиУбз-23-2 (ЗФО)  
**Дата обучения:** 2026-12-15  

## 📊 Результаты

| Модель | RMSE(log) | MAE(log) | R²(log) | RMSE($) | MAE($) | Время, с |
|--------|-----------|----------|---------|---------|--------|----------|
| LinearRegression | 0.1331 | 0.0920 | 0.8804 | 23 669 | 15 879 | 0.0158 |
| Ridge | 0.1258 | 0.0841 | 0.8933 | 21 402 | 14 394 | 6.4762 |
| **Lasso** ⭐ | **0.1185** | **0.0785** | **0.9053** | **19 948** | **13 377** | 2.9184 |
| ElasticNet | 0.1245 | 0.0852 | 0.8955 | 22 114 | 14 695 | 0.0677 |
| GradientBoosting (бонус) | 0.1274 | 0.0825 | 0.8905 | 22 625 | 14 546 | 2.4885 |

**Лучшая модель:** `Lasso` — **R² = 0.9053** (в долларах R² = 0.9210). Цель R² ≥ 0.90 достигнута.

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
