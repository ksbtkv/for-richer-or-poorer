# For Richer or Poorer

**Has the Average Briton Become Richer?** — Interactive Power BI analysis of 800+ years of UK macroeconomic data.

![Dashboard](screenshots/dashboard.png)

> **Explore:** [Download PBIX](powerbi/For_Richer_or_Poorer_Dashboard.pbix) · [Full Report](docs/report.docx)

---

## Overview

| | |
|---|---|
| **Question** | Has the average Briton become richer over the last 150 years? |
| **Dataset** | [Bank of England — A Millennium of Macroeconomic Data](https://www.bankofengland.co.uk/statistics/research-datasets) (1200–2016) |
| **Tools** | Power BI Desktop, Power Query, DAX |
| **Role** | End-to-end: data cleaning, modelling, dashboard design, analysis, report |

I built an interactive dashboard that lets viewers explore UK living standards across eight named economic eras — from Victorian free trade to the post-GFC recovery — using dynamic KPI cards and six linked analytical visuals.

## Key Insights

**1. Long-run prosperity** — Real wages rose steadily from 1760 to 2016 while average weekly hours worked fell. The average Briton gained purchasing power while spending less time at work.

**2. Crisis interruptions** — During the post-GFC period (2008–2016), wages lagged inflation for most of the recovery. GDP per capita rebounded faster than wages.

**3. Interconnected drivers** — GDP growth and real wages correlate positively; unemployment and inflation correlate negatively with wage growth.

## Explore the Dashboard

Download the Power BI file and open it in **Power BI Desktop** to explore the interactive dashboard, era slicers, KPI cards, data model, and DAX measures:

**[For_Richer_or_Poorer_Dashboard.pbix](powerbi/For_Richer_or_Poorer_Dashboard.pbix)**

Screenshots below provide a preview for viewers who do not have Power BI installed.

## Dashboard

Six visuals answer the research question from different angles:

| Chart | What it shows |
|---|---|
| Inflation vs Wages | Did nominal wages outpace price rises? |
| Real Wages vs GDP per Capita | Did workers share in economic growth? |
| Real Wages vs Unemployment | How labour market conditions affect wages |
| Wages vs Hours Worked | Long-run living standards — the strongest signal |
| Debt vs GDP | Fiscal context of the recovery |
| Correlation Matrix | Relationships between macro variables |

![Model](screenshots/model.png)

## Technical Approach

**Power Query** — Cleaned seven Excel worksheets: removed metadata rows, renamed columns, set data types, imputed one missing value.

**Star-schema model** — Central `Date_Table` with era dimension; seven fact tables joined on date.

**DAX** — Dynamic KPI measures that respond to era and year-range slicers:

```dax
Hours_Change_Slicer =
VAR MinYear = MIN('Date_Table'[Year])
VAR MaxYear = MAX('Date_Table'[Year])
VAR StartValue = CALCULATE(MAX('A1 Headline series'[Avg_Weekly_Hours_Worked]), 'Date_Table'[Year] = MinYear)
VAR EndValue   = CALCULATE(MAX('A1 Headline series'[Avg_Weekly_Hours_Worked]), 'Date_Table'[Year] = MaxYear)
RETURN ROUND(EndValue - StartValue, 1)
```

```dax
GDP_PerCapita_Change_Pct =
VAR CurrentValue = 'A21  GDP per capita 1086+'[GDP_PerCapita_Real (UK - post-1922, Real)]
VAR PreviousValue = LOOKUPVALUE('A21  GDP per capita 1086+'[GDP_PerCapita_Real (UK - post-1922, Real)], 'A21  GDP per capita 1086+'[Year], 'A21  GDP per capita 1086+'[Year] - 1)
RETURN DIVIDE(CurrentValue - PreviousValue, PreviousValue) * 100
```

See [docs/technical-section.md](docs/technical-section.md) for the full model walkthrough.

## Repository Structure

```
├── README.md                          ← You are here
├── screenshots/
│   ├── dashboard.png                  ← Hero image
│   ├── model.png                      ← Data model diagram
│   └── charts/                        ← Individual visual exports
├── docs/
│   ├── case-study.md                  ← One-page portfolio narrative
│   ├── technical-section.md           ← Model + DAX deep dive
│   ├── methodology.md                 ← Full workflow
│   ├── data-dictionary.md             ← Variable definitions
│   └── report.docx                    ← Full academic report
└── powerbi/
    └── For_Richer_or_Poorer_Dashboard.pbix
```

## Limitations

- Data ends in 2016 — no COVID-19 or recent cost-of-living period
- National aggregates only — no distributional or regional breakdown
- Household wealth data loaded but not yet visualised (future extension)

## Links

| Resource | Link |
|---|---|
| Interactive dashboard | [Download PBIX](powerbi/For_Richer_or_Poorer_Dashboard.pbix) — open in Power BI Desktop |
| Full report | [docs/report.docx](docs/report.docx) |
| Screenshots | [screenshots/](screenshots/) |

---

*INMT5526 Business Intelligence — University of Western Australia*
