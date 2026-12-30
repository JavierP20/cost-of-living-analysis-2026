# U.S. Cost of Living Analysis | CPI, Wages & Gas Prices

**Data analysis portfolio project** | Python (pandas) · Time-series analysis · Power BI

## The business question

**Have hourly earnings kept pace with the changing cost of living in the United States?**

This project brings together three public U.S. economic series to examine inflation, wages, and fuel prices over time. Its purpose is to distinguish **nominal wage growth** from **purchasing power**, examine fuel-price volatility, and communicate what the data can and cannot establish.

> **Status:** The Python notebook and cleaned CSVs have been corrected and verified for calendar-month year-over-year alignment. The original [Power BI file](powerbi/cost_of_living_dashboard.pbix) and its previews are preserved as **legacy, pre-correction artifacts**. Inspection confirmed that the embedded report data and several measures/visuals need revision. A replacement is in development; no refreshed or validated replacement Power BI report is published yet. Use the [verified dataset findings](#verified-dataset-findings) for the corrected numerical results.

## Legacy Power BI dashboard

- [Download the original Power BI file (pre-correction)](powerbi/cost_of_living_dashboard.pbix?raw=true)
- [Opening instructions and model audit](powerbi/README.md)

The PBIX is the original downloadable report, not an updated version. There is no hosted interactive report. Its query references a hard-coded local Windows CSV path. A successful refresh with the corrected data and revised measures has not been demonstrated.

## Dashboard previews

**Legacy previews (pre-correction):** The original PNG screenshots and four-page PDF are preserved for reference, not as evidence of the corrected results. They show the old report's saved state and have not been regenerated. Several displayed metrics and visual definitions need correction.

[View or download the original four-page dashboard PDF (pre-correction)](exports/cost_of_living_dashboard.pdf)

### Page 1: Executive overview

![Executive overview of CPI, wages, and gasoline prices](screenshots/executive_overview.png)

### Page 2: Wage comparison

![Wage comparison, inflation, and real wage gap](screenshots/wage_comparison.png)

### Page 3: Gas prices vs. inflation

![Gas prices versus inflation and CPI](screenshots/gas_prices_vs_inflation.png)

### Page 4: Purchasing power

![Purchasing power and real wage index; original page titled Wage](screenshots/purchasing_power.png)

### Confirmed legacy model and visual issues

- **Old embedded data:** The PBIX contains all 427 rows of the pre-correction analysis CSV. Latest CPI and wage growth measures use those saved YoY values directly, so the five affected observations are stale. For March 2026, the embedded CPI and hourly wage YoY values are +3.32% and +3.82%, rather than the corrected +3.29% and +3.38%.
- **Executive overview:** The visual labeled `Real Wage Index` actually averages CPI; it is not the CPI-adjusted wage index.
- **Gas-price comparison:** Its CPI and gasoline price values are summed across observations. Summing price or index levels across months is misleading; the replacement should use appropriate month-level measures with explicit units.
- **Purchasing power:** The original wage comparison preview shows CPI at 3.3%, wage growth at 3.82% and a card titled `Latest Real Wage Growth` at 0.50%. The last value is the difference between wage and CPI growth, a percentage-point gap, not an exact real wage growth rate. The corrected March 2026 exact growth rate is approximately +0.10%; the replacement will distinguish the two measures.
- **Refresh:** A hard-coded local Windows CSV path prevents portable refresh without reconfiguration. A refresh of the corrected data and revised dashboard is still to be tested in Power BI Desktop.
- **Forecast and readability:** The chart extending toward 2040 has not been validated; projected and observed values require clear separation and documented methods. Text contrast, clipped summaries, chart labels, and date ranges are also planned for revision.

## Questions explored

1. How has the Consumer Price Index changed year over year?
2. How have average hourly earnings changed over the same periods?
3. How do nominal wage growth and CPI inflation compare?
4. How have regular gasoline prices moved relative to general inflation?
5. Which patterns reflect short-term volatility, and which persist across longer windows?

## Data sources

Public time series downloaded from [FRED](https://fred.stlouisfed.org/):

| Series | FRED identifier | Frequency in source | Use |
|---|---|---|---|
| Consumer Price Index for All Urban Consumers, All Items | [CPIAUCSL](https://fred.stlouisfed.org/series/CPIAUCSL) | Monthly | General consumer price level |
| U.S. Regular All Formulations Retail Gasoline Prices | [GASREGW](https://fred.stlouisfed.org/series/GASREGW) | Weekly | Retail fuel price |
| Average Hourly Earnings, Production and Nonsupervisory Employees, Total Private | [AHETPI](https://fred.stlouisfed.org/series/AHETPI) | Monthly | A wage indicator, **not** an all-worker income measure |

The repository contains local extracts; check the original series pages for units, adjustments, updates, and revisions.

## What the published Python notebook does

The [data-cleaning notebook](notebooks/data_cleaning.ipynb):

1. Loads the three datasets from `data/raw/`.
2. Standardizes field names and converts dates and numeric columns.
3. Resamples weekly gas prices to a monthly **arithmetic mean**.
4. Left-joins monthly CPI, gasoline, and wage observations by date.
5. Establishes the shared analysis period and aligns its observations to a complete month-start calendar.
6. Calculates changes against the same month one year earlier without filling missing data, then retains months with all three observed values and calculates the CPI-adjusted wage index.
7. Exports the merged and analysis-ready datasets to CSV.

**Calculation notes**

- `CPI YoY % = (CPI_t / CPI_(t-12) - 1) × 100`
- `Wage YoY % = (Wage_t / Wage_(t-12) - 1) × 100`
- `Gas YoY % = (Gas_t / Gas_(t-12) - 1) × 100`
- `Real wage index` is proportional to `hourly_wage / CPI`, rebased to 100 in the first valid analysis observation.

The exact real wage growth rate is `((1 + nominal_wage_growth/100) / (1 + CPI_inflation/100) - 1) × 100` when the input growth rates are percentages. Subtracting CPI inflation from wage growth is only an approximation.

## Verified dataset findings

The source extracts cover the common analysis period from August 1990 to March 2026 (427 complete monthly observations). October 2025 lacks a CPI observation, consistent with the [BLS November 2025 CPI release](https://www.bls.gov/news.release/archives/cpi_12182025.htm). Its gas price and wage observations remain in the full CSV; no CPI observation was imputed. The original row-based calculation shifted the five later comparisons back 13 months. The revised notebook instead uses a complete monthly calendar and preserves the original analysis period and real-wage-index levels.

| Observation | CPI YoY | Hourly wage YoY | Gas price YoY |
|---|---:|---:|---:|
| November 2025 | +2.70% | +4.02% | -0.11% |
| December 2025 | +2.65% | +3.82% | -4.08% |
| January 2026 | +2.39% | +3.73% | -8.68% |
| February 2026 | +2.43% | +3.66% | -6.83% |
| March 2026 | +3.29% | +3.38% | +17.48% |

In March 2026, nominal hourly earnings barely outpaced CPI, yielding approximately **+0.10%** in exact year-over-year real wage growth. The gas-price series rose 17.48% from the same month a year earlier. These describe the repository's historical extracts and wage population, not current economic conditions or every household's purchasing power.

**Validation:** All three raw CSVs were processed through the notebook with pandas 2.2.3. The full CSV reproduced byte-for-byte; the complete analysis dataset retained 427 unique months. An independent same-month lookup validated every YoY result, including the missing first-year comparisons. Exactly five rows changed, confined to the three YoY columns; all price, wage and real-wage-index levels were unchanged. The legacy PBIX was inspected and confirmed to contain the old 427-row dataset; its original exports are pre-correction. A corrected replacement report and refresh verification remain outstanding.

## Repository layout

```text
.
├── README.md
├── data/
│   ├── raw/
│   │   ├── cpi.csv
│   │   ├── gas_prices.csv
│   │   └── hourly_wages.csv
│   ├── cleaned/
│   │   ├── cost_of_living_monthly_analysis.csv
│   │   └── cost_of_living_monthly_fully.csv
│   └── README.md
├── notebooks/
│   ├── data_cleaning.ipynb
│   └── README.md
├── powerbi/
│   ├── cost_of_living_dashboard.pbix
│   └── README.md
├── screenshots/
│   ├── executive_overview.png
│   ├── wage_comparison.png
│   ├── gas_prices_vs_inflation.png
│   └── purchasing_power.png
└── exports/
    ├── cost_of_living_dashboard.pdf
    └── README.md
```

**Reproducibility:** The notebook uses relative paths assuming it is run from the `notebooks/` working directory. It writes the repository's existing `cost_of_living_monthly_fully.csv` and `cost_of_living_monthly_analysis.csv`. The saved source extracts were processed and checked using pandas 2.2.3.

## How to review

- [Inspect the Python notebook](notebooks/data_cleaning.ipynb)
- [Inspect the analysis-ready dataset](data/cleaned/cost_of_living_monthly_analysis.csv)
- [Inspect the source extracts](data/raw/)
- [Review the other economic dashboard](https://github.com/JavierP20/U.S.-Economic-Dashboard)

To execute the notebook locally, install Python, Jupyter, and pandas; start Jupyter with the working directory set to `notebooks/`. Rerun the cells in order after checking file paths and dependencies.

## Interpretation and limitations

- CPI measures a representative consumer price basket; it is not every household's personal cost of living.
- AHETPI covers production and nonsupervisory employees in the private sector, not all U.S. workers.
- A single national CPI series does not establish local or household-specific affordability.
- Nominal wages and gasoline prices can move together without one causing the other.
- Monthly averaging smooths weekly fuel-price swings and may hide shorter spikes.
- A purchasing-power comparison should align units, observation dates, seasonal adjustment, and population coverage.
- Public macroeconomic time series may be revised.

## Next milestones

- [x] Validate monthly coverage and correct the 12-month change calculations.
- [x] Resolve the cleaned full-dataset filename discrepancy.
- [x] Preserve the original Power BI file and pre-correction exports for reference.
- [x] Inspect the embedded report data and identify confirmed model and visual issues.
- [ ] Build and validate the replacement Power BI report, measures, visuals, and refresh behavior.
- [ ] Replace the legacy previews after a successful corrected report refresh.
- [ ] Address screenshot readability, chart aggregation labels, and forecast documentation.
- [ ] Document DAX measures and the dashboard data model.
- [x] Document verified CSV findings, time frames, and the missing-month correction.
- [ ] Verify the report's numerical findings and include actionable interpretations.
- [ ] Include data-refresh date and a reproducible environment/requirements file.

---

**Portfolio:** [JavierP20](https://github.com/JavierP20) · [U.S. Economic Dashboard](https://github.com/JavierP20/U.S.-Economic-Dashboard)
