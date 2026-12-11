# 🚢 Module 1 — Titanic: EDA и бинарная классификация

**Автор:** Захаров Николай Сергеевич, АСОиУбз-23-2 (ЗФО)  
**Дата:** 2026-12-11  

## 📊 Результаты

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC | Время обучения |
|--------|----------|-----------|--------|----|---------|----------------|
| **Logistic Regression** | **0.8045** | 0.7833 | 0.6812 | **0.7287** | **0.8486** | 0.0087 с |
| Decision Tree (`max_depth=5`) | 0.7821 | 0.7419 | 0.6667 | 0.7023 | 0.8132 | 0.0030 с |
| Random Forest (`GridSearchCV`, бонус) | 0.7933 | 0.8333 | 0.5797 | 0.6838 | 0.8437 | 7.9370 с |

**Лучшая модель по ROC-AUC:** `Logistic Regression` (**0.8486**)

## 🚀 Быстрый старт

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/abuser-art/ml-course-zakharov/main/module-1-titanic"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/lr_model.pkl").content))
scaler = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/scaler.pkl").content))
```

## 📁 Структура
- `notebook.ipynb` — полный отчёт из 14 разделов
- `data/` — датасеты (`train.csv`, `test.csv`, `gender_submission.csv`) и `titanic_info.md`
- `models/` — обученные модели (`.pkl`), трансформеры, `feature_cols.json`, `metrics.json`
- `examples/` — графики (`eda_plots.png`, `confusion_matrices.png`, `roc_curves.png`, `feature_importance.png`)
- `requirements.txt` — зависимости модуля
