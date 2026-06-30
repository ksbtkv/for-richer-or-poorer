# Methodology

## Overview

Four-stage workflow: **data loading → cleaning → modelling → visualisation**. All work performed in Power BI Desktop using Power Query and DAX.

## 1. Data Loading

Seven worksheets loaded from the Bank of England Excel workbook via **Get Data → Excel Workbook**. Each sheet entered Power Query for cleaning before joining the data model.

| Sheet | Content |
|---|---|
| A1 Headline series | Wages, CPI, unemployment, hours, population |
| A21 GDP per capita | Real GDP per capita (1086+) |
| A29 National Debt | Debt-to-GDP ratio |
| A35 Trade volumes | Export/import volumes and deflators |
| A48 Real Earnings | Real wages growth and index |
| A56 Productivity | Labour productivity per head/hour |
| A57 Household saving | Income, wealth, saving ratio |

## 2. Data Cleaning

Each worksheet contains 4–7 rows of metadata (titles, descriptions, source citations) before data begins. Power BI's auto **Promoted Headers** step incorrectly treats this metadata as column headers — deleted manually for each query.

### Five-Step Cleaning Sequence

1. Rename columns to agreed short names with underscores
2. Retain required columns via **Choose Columns** (select by description text)
3. Remove metadata rows from top of sheet
4. Set `Year` → Whole Number; numeric columns → Decimal Number
5. Filter null years; impute one missing value using prior-year growth rate

## 3. Data Modelling

### Date_Table

```dax
Date_Table = CALENDAR(DATE(1200, 01, 01), DATE(2016, 12, 31))
```

Calculated columns: `Year`, `Era` (SWITCH-based economic periods), `Era_Sort` (chronological sort key).

### Relationships

Each fact table joined to `Date_Table` via a calculated `Date` column:

```dax
Date = DATE([Year], 1, 1)
```

Relationships: one-to-many, `Date_Table` on the "one" side.

### Derived Variables

- **GDP_PerCapita_Change_Pct** — calculated column using `LOOKUPVALUE` and `DIVIDE`
- **Dynamic KPI measures** — `MIN`/`MAX` of `Date_Table[Year]` within filter context
- **Selected_Period_Label** — text measure returning `"MinYear – MaxYear"`

## 4. Dashboard Design

Visual hierarchy (top to bottom):

1. **Era tile slicer** — eight named economic periods
2. **Six KPI cards** — selected period, wages multiplier, GDP change, unemployment, hours change, debt/GDP change
3. **Six analytical visuals** — two rows of three charts
4. **Year-range slider** — bottom right
5. **Narrative text box** — synthesises findings for the selected era

### Design Principles

- KPI cards answer the research question without reading charts
- Era slicer enables historical comparison across centuries
- Consistent colour palette (color-blind friendly theme)
- Dual-axis charts used only where scale differences require it

## References

- Bank of England (2016). *A millennium of macroeconomic data*. https://www.bankofengland.co.uk/statistics/research-datasets
- Hills, S., Thomas, R., & Dimsdale, N. (2010). The UK recession in context. *Bank of England Quarterly Bulletin*.
