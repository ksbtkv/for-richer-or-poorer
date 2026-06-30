# For Richer or Poorer

**Has the Average Briton Become Richer?**

An interactive Power BI analysis of UK living standards using the Bank of England's *A Millennium of Macroeconomic Data* (1200–2016).

![Dashboard](../screenshots/dashboard.png)

---

## The Question

Has the average Briton become richer over the last 150 years — and what macroeconomic forces shaped that trajectory?

I defined "richer" as rising real earnings and stronger purchasing power: did wages outpace inflation, and did people work fewer hours to achieve a higher standard of living?

## Why It Matters

Long-run trends in wages, inflation, unemployment, and public debt inform how policymakers and business leaders interpret fiscal decisions. A single interactive dashboard makes 800+ years of UK economic history explorable by era — from Victorian free trade to the post-GFC recovery.

## Dataset

| | |
|---|---|
| **Source** | Bank of England — *A Millennium of Macroeconomic Data* |
| **Coverage** | 1200–2016, Great Britain / United Kingdom |
| **Sheets used** | 7 worksheets (wages, GDP, debt, earnings, productivity, trade, household saving) |
| **Citation** | Hills, S., Thomas, R., & Dimsdale, N. (2010). Bank of England Quarterly Bulletin. |

## Tools and Methods

- **Power Query** — removed metadata rows, renamed columns, set data types, handled one imputed value
- **Star-schema model** — central `Date_Table` with era dimension and chronological sort
- **DAX** — dynamic KPI measures responding to era and year-range slicers
- **Dashboard design** — tile slicer, six KPI cards, six analytical visuals, narrative text box

## Key Insights

1. **Long-run gains** — From 1760 to 2016, real wages rose steadily while average weekly hours worked fell. The average Briton gained purchasing power while spending less time at work.

2. **Crisis interruptions** — The Global Financial Crisis (2008–2016) saw wages lag inflation for most of the recovery period. GDP per capita rebounded faster than wages.

3. **Interconnected drivers** — Correlation analysis shows GDP growth and real wages move together, while unemployment and inflation correlate negatively with wage growth.

## Explore

Download the Power BI file and open it in **Power BI Desktop** for the full interactive experience:

**[For_Richer_or_Poorer_Dashboard.pbix](../powerbi/For_Richer_or_Poorer_Dashboard.pbix)**

| Resource | Link |
|---|---|
| Full report | [report.docx](report.docx) |
| Screenshots | [../screenshots/](../screenshots/) |

## Limitations and Next Steps

- Data ends in 2016 — does not cover COVID-19 or the recent cost-of-living crisis.
- National aggregates mask distributional inequality (no Gini or regional breakdown).
- Household wealth tables (A57) are loaded but underused — a natural extension for a second dashboard page.

---

*University of Western Australia — INMT5526 Business Intelligence Portfolio*
