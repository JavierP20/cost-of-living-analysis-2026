# Data Cleaning Notebook

The repository includes [data_cleaning.ipynb](data_cleaning.ipynb), a pandas notebook used to prepare CPI, gasoline prices, and hourly wage data for economic analysis.

## Implemented steps

1. Read the three source CSVs from `../data/raw/`.
2. Rename fields and parse dates/numeric values.
3. Average weekly gasoline prices into monthly observations.
4. Join CPI, monthly gasoline prices, and average hourly wages on date.
5. Establish the common analysis period and reindex it to a complete calendar of month-start dates.
6. Calculate per-series changes relative to the same calendar month last year, without filling missing observations; then retain complete observations and calculate the CPI-adjusted hourly wage index.
7. Export analysis CSVs to `../data/cleaned/`.

## Running it

Install `pandas` and Jupyter, start Jupyter **from this folder**, and run notebook cells in order. The notebook uses relative paths based on `Path("..")`; running it from another working directory may fail.

## Validation and limitations

- The notebook now writes the existing cleaned filenames, `cost_of_living_monthly_fully.csv` and `cost_of_living_monthly_analysis.csv`.
- October 2025 has missing CPI; the full CSV preserves the observation as missing and the analysis CSV excludes the incomplete month. Calendar-aligned comparisons correct the five later observations without changing other data.
- The notebook was executed using the original three raw CSVs and pandas 2.2.3. Independent date-keyed validation checked all 427 complete monthly observations, exactly five changed rows, no duplicate dates, and unchanged real wage index levels. The full CSV reproduced exactly.
- Gasoline date conventions and source units/seasonal adjustments remain topics for further review. The Power BI dashboard must be validated separately.

The notebook is **implemented**, not merely planned; the dashboard and final quantitative conclusions are tracked separately in the [main README](../README.md).
