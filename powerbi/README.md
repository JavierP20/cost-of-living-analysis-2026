# Legacy Power BI dashboard (pre-correction)

[Download original cost_of_living_dashboard.pbix](cost_of_living_dashboard.pbix?raw=true)

This is the author's original Power BI file, preserved without modification. **Do not use its saved visuals as verified corrected findings.** A replacement report is in development; use the [verified dataset findings](../README.md#verified-dataset-findings) and [corrected analysis CSV](../data/cleaned/cost_of_living_monthly_analysis.csv) for the current validated calculations.

## Open the report

1. Download the PBIX using the link above (or GitHub's **Download raw file** control).
2. Open the downloaded file in Power BI Desktop.
3. The original query contains a hard-coded local Windows CSV path. Reconfigure the data source if inspecting refresh behavior, and note that refresh alone does not correct the legacy measure and visual issues listed below.

The repository's [cleaned datasets](../data/cleaned/) and [Python notebook](../notebooks/data_cleaning.ipynb) are available separately. The embedded report contains 427 rows from the old analysis CSV, not the corrected version. Original static [page screenshots](../README.md#dashboard-previews) and a [four-page PDF export](../exports/cost_of_living_dashboard.pdf) are included as pre-correction artifacts. No hosted interactive report URL is provided.

## Upload verification

- File size: **6,662,932 bytes**
- SHA-256: `8f68420e06a935fc7dde8ea9cb06423c9a2d100e14420668b88f186dceabec7b`
- Git blob SHA: `b2f0be039d31cddc8a936caaea212f59bf488ac7`

The uploaded Git blob hash matches the supplied file. This checks file integrity, not analytical correctness.

## Confirmed model audit findings

Read-only inspection of the embedded data, DAX definitions, and report visual configuration found:

- All 427 embedded rows match the pre-correction analysis dataset. Latest CPI and wage YoY measures use the old stored percentages directly. March 2026 embedded CPI and wage growth were +3.32% and +3.82%; the corrected CSV contains +3.29% and +3.38%.
- The executive overview's chart labeled `Real Wage Index` binds to average CPI, rather than the CPI-adjusted hourly wage index.
- The gas comparison sums CPI and gasoline prices across observations instead of displaying appropriate monthly values.
- The original wage comparison preview's `Latest Real Wage Growth` card displays 0.50% using the difference between wage and CPI growth. This is a percentage-point difference; the exact real wage growth percentage requires `(1 + wage_growth/100) / (1 + CPI_growth/100)` minus one, times 100.
- The data query refers to a hard-coded local Windows CSV path. Portability and successful refresh have not been demonstrated.

The file was preserved as-is. These findings do not establish a validated corrected dashboard, Power BI Desktop refresh, or valid forecast. A replacement is being developed and will need separate measure, visual, and refresh validation before its publication. See the [project README](../README.md) for the corrected notebook and CSV results.
