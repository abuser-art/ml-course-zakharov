# Описание датасета House Prices

**Источник:** https://www.kaggle.com/c/house-prices-advanced-regression-techniques

## Размеры
- train.csv: 1460 строк, 81 столбцов
- test.csv : 1459 строк, 80 столбцов
- Признаков: 79 (+ `Id` + целевая `SalePrice` в train)

## Распределение целевой SalePrice
- Среднее: $180,921.20
- Медиана: $163,000.00
- Минимум / максимум: $34,900 / $755,000
- Асимметрия (skew): 1.88 — сильное правое смещение (основание для log1p)
- Эксцесс: 6.54

## Ключевые столбцы (доля пропусков в train)
| Столбец | Пропуски |
|---------|----------|
| Id | 0.0% |
| MSZoning | 0.0% |
| LotFrontage | 17.7% |
| OverallQual | 0.0% |
| GrLivArea | 0.0% |
| YearBuilt | 0.0% |
| Neighborhood | 0.0% |
| TotalBsmtSF | 0.0% |
| GarageCars | 0.0% |
| SalePrice | 0.0% |

## Топ-10 признаков по корреляции с SalePrice
| # | Признак | |corr| |
|---|---------|-------|
| 1 | OverallQual | 0.791 |
| 2 | GrLivArea | 0.709 |
| 3 | GarageCars | 0.640 |
| 4 | GarageArea | 0.623 |
| 5 | TotalBsmtSF | 0.614 |
| 6 | 1stFlrSF | 0.606 |
| 7 | FullBath | 0.561 |
| 8 | TotRmsAbvGrd | 0.534 |
| 9 | YearBuilt | 0.523 |
| 10 | YearRemodAdd | 0.507 |
