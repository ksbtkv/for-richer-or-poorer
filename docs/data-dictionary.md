# Data Dictionary

Variables used in the final dashboard. Full definitions from the project report.

| Variable | Source | Type | Unit | Coverage | Description |
|---|---|---|---|---|---|
| `Real_Consumption_Wages` | A1, Col AQ | Decimal | Index (1900=100) | GB | Real consumption wages index. Value of 624 in 2016 = 6.24× purchasing power vs 1900. |
| `Real_Wages_Growth_Pct` | A48, Col C | Decimal | Annual % | GB | YoY % change in real consumption wages. Pre-calculated series used directly. |
| `Average_Weekly_Wages_Pct` | A1, Col AN | Decimal | Annual % | England/GB | YoY change in nominal average weekly earnings. |
| `Consumer_Price_Inflation` | A1, Col AP | Decimal | Annual % | GB/UK | YoY change in CPI. Preferred headline inflation measure. |
| `Unemployment_Rate` | A1, Col AB | Decimal | % of workforce | UK | Unemployment as % of total workforce (LFS-consistent). |
| `Avg_Weekly_Hours_Worked` | A1, Col AC | Decimal | Hours/week | GB | Spliced average weekly hours worked by all workers. |
| `Debt_to_GDP` | A29, Col AP | Decimal | % of nominal GDP | GB | Consolidated UK national debt as % of nominal GDP. |
| `GDP_PerCapita_Real` | A21, Col X | Decimal | £ (2013 prices) | GB | Real GDP per capita at 2013 market prices. |
| `GDP_PerCapita_Change_Pct` | Derived (A21) | Decimal | Annual % | GB | YoY % change in real GDP per capita. |
| `Date` | Calculated | Date | — | — | Date value 1200-01-01 to 2016-01-01. |
| `Year` | Calculated | Whole number | — | — | Year extracted from Date. |
| `Era` | Calculated | Text | — | — | Named economic period for filtering. |
| `Era_Sort` | Calculated | Whole number | — | — | Chronological sort key for Era. |
| `Selected_Period_Label` | Measure | String | — | — | Returns "MinYear – MaxYear" for KPI display. |

## Calculated Measures (KPI Cards)

| Measure | Logic |
|---|---|
| Real wages multiplier | End-year index / start-year index for selected period |
| GDP per capita change | Absolute £ change between start and end year |
| Unemployment at end year | Unemployment rate in the final year of selection |
| Hours change | Difference in avg weekly hours (start vs end year) |
| Debt/GDP change | Change in debt-to-GDP ratio in percentage points |

## Geographic Coverage Notes

- **GB** = Great Britain (England, Scotland, Wales)
- **UK** = United Kingdom (GB + Northern Ireland from 1921)
- Wage series based on England before 1750
- Debt/GDP denominator uses GB + all of Ireland up to 1920, GB + N. Ireland from 1921

## Assumptions

- One missing value imputed via prior-year growth rate
- Real wages index uses dataset authors' preferred earnings and CPI series
- Pre-calculated growth series (A48) used without recomputation for consistency
