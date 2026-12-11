# 📉 Module 3 — Customer Churn: Ансамблевые методы

**Автор:** Захаров Николай Сергеевич, АСОиУбз-23-2 (ЗФО)  
**Дата обучения:** 2026-12-15  

## 📊 Результаты

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC | Время, с |
|--------|----------|-----------|--------|-----|---------|----------|
| Random Forest | 0.7622 | 0.5373 | 0.7513 | 0.6265 | 0.8383 | 0.31 |
| XGBoost | 0.7630 | 0.5415 | 0.6979 | 0.6098 | 0.8289 | 1.83 |
| LightGBM | 0.7601 | 0.5344 | 0.7487 | 0.6236 | 0.8379 | 1.43 |
| CatBoost | 0.7559 | 0.5279 | 0.7594 | 0.6228 | 0.8381 | 0.66 |
| Stacking (бонус) | 0.7963 | 0.6268 | 0.5749 | 0.5997 | 0.8413 | 9.34 |
| **LightGBM (Optuna)** ⭐ | — | — | — | — | **0.8460** | — |

**Лучшая модель:** `LightGBM (Optuna)` — **ROC-AUC = 0.8460**. Прирост от Optuna: **+0.0081**.

## 🚀 Быстрый старт

```python
import joblib, requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/abuser-art/ml-course-zakharov/main/module-3-churn"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/best_model.pkl").content))
features = requests.get(f"{BASE_URL}/models/feature_cols.json").json()
```

## 📁 Структура
- `notebook.ipynb` — полный отчёт из 14 разделов
- `data/` — `telco_churn.csv`, `churn_info.md`
- `models/` — 4 модели + Stacking + `best_model.pkl`, `scaler.pkl`, `label_encoders.pkl`, `feature_cols.json`, `metrics.json`
- `examples/` — графики (`eda_plots.png`, `roc_curves.png`, `confusion_matrix.png`, `feature_importance.png`, `shap_summary.png`, `shap_waterfall.png`, `shap_dependence.png`)
- `requirements.txt` — зависимости модуля
