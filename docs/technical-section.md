# Technical Section

## Data Model

The model follows a **date-centered star schema**. A single `Date_Table` (1200–2016) connects to seven fact tables via one-to-many relationships on the `Date` column.

![Data model](../screenshots/model.png)

### Date_Table (Dimension Hub)

| Column | Type | Purpose |
|---|---|---|
| `Date` | Date | Primary key — one row per day; facts join on 1 Jan of each year |
| `Year` | Whole number | Used in slicers and DAX filter context |
| `Era` | Text | Named economic periods (Victorian free trade, Post-war boom, etc.) |
| `Era_Sort` | Whole number | Hidden — ensures chronological sort order in visuals |

### Imported Tables

| Table | Key measures |
|---|---|
| A1 Headline series | Wages, CPI, unemployment, hours worked |
| A21  GDP per capita 1086+ | Real GDP per capita, YoY change |
| A29 The National Debt | Debt-to-GDP ratio |
| A48 Real Earnings | Real wages growth, real wages index |
| A56 Productivity | Labour productivity per head/hour |
| A35 Trade volumes and... | Export/import volumes and deflators |
| A57 Household saving | Disposable income, saving ratio, wealth |

### Relationship Design

- All relationships: `Date_Table[Date]` → imported table `[Date]` columns (one-to-many)
- Cross-filter direction: mostly single-direction (Date filters facts); some bidirectional filters retained for slicer compatibility
- Foreign key `Date` columns in fact tables should be hidden in Report view

## Power Query Pipeline

Applied consistently across all seven worksheets:

1. Delete auto **Promoted Headers** step (metadata was incorrectly promoted)
2. Remove 4–7 metadata rows from top of each sheet
3. **Choose Columns** by description text (robust to column position changes)
4. Rename to snake_case convention (`Real_Wages_Growth_Pct`, `Unemployment_Rate`)
5. Set `Year` → Whole Number; numeric columns → Decimal Number
6. Filter null years; impute one missing value via prior-year growth rate

## DAX Highlights

### 1. GDP Per Capita Year-on-Year Change

Calculates annual percentage change using `LOOKUPVALUE` for the prior year. Uses `DIVIDE` to safely handle zero/null denominators.

```dax
GDP_PerCapita_Change_Pct =
VAR CurrentValue =
    'A21  GDP per capita 1086+'[GDP_PerCapita_Real (UK - post-1922, Real)]
VAR PreviousValue =
    LOOKUPVALUE(
        'A21  GDP per capita 1086+'[GDP_PerCapita_Real (UK - post-1922, Real)],
        'A21  GDP per capita 1086+'[Year],
        'A21  GDP per capita 1086+'[Year] - 1
    )
RETURN
    DIVIDE(CurrentValue - PreviousValue, PreviousValue) * 100
```

### 2. Dynamic KPI — Working Hours Change

Responds to era tile slicer and year-range slider by reading `MIN`/`MAX` year from the current filter context.

```dax
Hours_Change_Slicer =
VAR MinYear = MIN('Date_Table'[Year])
VAR MaxYear = MAX('Date_Table'[Year])
VAR StartValue =
    CALCULATE(
        MAX('A1 Headline series'[Avg_Weekly_Hours_Worked]),
        'Date_Table'[Year] = MinYear
    )
VAR EndValue =
    CALCULATE(
        MAX('A1 Headline series'[Avg_Weekly_Hours_Worked]),
        'Date_Table'[Year] = MaxYear
    )
RETURN ROUND(EndValue - StartValue, 1)
```

### 3. Era Dimension (Calculated Column)

Assigns each year to a named economic period with chronological sort control.

```dax
Era =
SWITCH(TRUE(),
    'Date_Table'[Year] >= 1200 && 'Date_Table'[Year] <= 1869, "Before 1870",
    'Date_Table'[Year] >= 1870 && 'Date_Table'[Year] <= 1913, "Victorian free trade 1870-1913",
    'Date_Table'[Year] >= 1914 && 'Date_Table'[Year] <= 1938, "WWI + Inter-war 1914-1938",
    'Date_Table'[Year] >= 1939 && 'Date_Table'[Year] <= 1944, "WWII 1939-1944",
    'Date_Table'[Year] >= 1945 && 'Date_Table'[Year] <= 1972, "Post-war boom 1945-1972",
    'Date_Table'[Year] >= 1973 && 'Date_Table'[Year] <= 1982, "Stagflation 1973-1982",
    'Date_Table'[Year] >= 1983 && 'Date_Table'[Year] <= 2007, "Globalisation 1983-2007",
    'Date_Table'[Year] >= 2008 && 'Date_Table'[Year] <= 2016, "Post-GFC 2008-2016"
)
```

## Data Flow

```mermaid
flowchart LR
    SourceData["Bank of England Dataset"] --> PowerQuery["Power Query Cleaning"]
    PowerQuery --> DataModel["Date-Centered Model"]
    DataModel --> DAXMeasures["DAX Measures and KPIs"]
    DAXMeasures --> Dashboard["Interactive Power BI Dashboard"]
    Dashboard --> Portfolio["Portfolio Case Study"]
```

## Dashboard Visuals

| # | Chart | Contribution |
|---|---|---|
| 1 | Inflation vs Wages | Purchasing power — did wages beat inflation? |
| 2 | Real Wages vs GDP per Capita | Did workers share in economic growth? |
| 3 | Real Wages vs Unemployment | Labour market conditions and wage growth |
| 4 | Wages vs Hours Worked | Long-run living standards — more pay, less time |
| 5 | Debt vs GDP | Fiscal context of prosperity |
| 6 | Correlation matrix | Interdependencies between macro variables |

See [methodology.md](methodology.md) for the full workflow and [data-dictionary.md](data-dictionary.md) for variable definitions.
