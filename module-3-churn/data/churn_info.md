# Описание датасета Telco Customer Churn

**Источник:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn

## Размеры
- Всего примеров: 7043
- Признаков: 19 (+ `customerID` + целевая `Churn`)
- Числовых признаков: 3
- Категориальных признаков: 17

## Распределение классов
- No (остался): 5174 (73.5%)
- Yes (ушёл):   1869 (26.5%)
- Дисбаланс: умеренный (73.5 / 26.5)

## Ключевые столбцы (доля пропусков)
| Столбец | Тип | Пропуски |
|---------|-----|----------|
| customerID | object | 0.0% |
| gender | object | 0.0% |
| SeniorCitizen | int | 0.0% |
| tenure | int | 0.0% |
| MonthlyCharges | float | 0.0% |
| TotalCharges | object | 0.0% |
| Contract | object | 0.0% |
| Churn | object | 0.0% |

## Особенности
- `TotalCharges` хранится как строка; 11 значений — пустые (пробелы) → приводим к float и заполняем медианой.
- `customerID` — уникальный идентификатор, в признаки не идёт.
