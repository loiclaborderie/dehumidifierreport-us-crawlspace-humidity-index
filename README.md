# 50-State U.S. Crawlspace Humidity & Dehumidifier Cost Index (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25367500.svg)](https://doi.org/10.5281/zenodo.25367500)

Open-data CSV dataset modeling monthly and annual crawlspace dehumidifier electricity costs across all 50 U.S. states (plus the U.S. National Average) using official September 2026 EIA residential utility rates and NOAA regional humidity duty-cycle tiers.

- **Full Study & Regional Analysis:** [DehumidifierReport — 50-State Crawlspace Humidity & Dehumidifier Cost Index](https://dehumidifierreport.com/guides/us-state-crawl-space-humidity-cost-index)
- **Interactive Running-Cost Calculator:** [DehumidifierReport Running Cost Calculator](https://dehumidifierreport.com/calculators/running-cost)
- **Crawlspace Sizing Calculator:** [DehumidifierReport Sizing Calculator](https://dehumidifierreport.com/calculators/dehumidifier-sizing)
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## Primary Federal Data Sources

1. **U.S. Energy Information Administration (EIA) Table 5.6.A:** September 2026 residential electricity rates (`¢/kWh`) by state (U.S. average `18.17 ¢/kWh`).
2. **NOAA U.S. Climate Normals & EPA Moisture Guidance:** Regional dew-point and summer relative humidity normals used to assign realistic annual compressor duty cycles.

## Modeling Assumptions

- **Reference Home:** `1,400 sq ft` encapsulated crawlspace running a `55 PPD` AHAM horizontal crawlspace dehumidifier rated at `2.4 L/kWh` (`~450 W` compressor draw).
- **Humidity Duty-Cycle Tiers:**
  - **High Humidity / Coastal & Gulf (55% annual avg duty):** `~5.9 kWh/day`
  - **Moderate / Four-Season (40% annual avg duty):** `~4.3 kWh/day`
  - **Arid / Low-Humidity (20% annual avg duty):** `~2.2 kWh/day` (California coastal/arid blend modeled at `25%`)

## Key Findings (2026)

- **National Cost Range:** `$8.67/month` (`$104/yr` in Nevada) to `$86.67/month` (`$1,040/yr` in Hawaii), with a U.S. national average of **`$23.77/month` (`$285/yr`)**.
- **Highest Annual Costs:** Hawaii (`$1,040/yr`), Maine (`$491/yr`), Massachusetts (`$486/yr`), Rhode Island (`$470/yr`), and Maryland (`$464/yr`, just ahead of New Hampshire at `$458/yr`).
- **Best Mold-Risk-to-Cost Value (Gulf & Southeast):** Tennessee (`$286/yr`), Louisiana (`$287/yr`), Mississippi (`$312/yr`), Arkansas (`$313/yr`), and Florida (`$317/yr`).

## File Schema (`us-crawlspace-humidity-cost-index-2026.csv`)

| Column | Description |
| :--- | :--- |
| `state` | U.S. state name (plus `U.S. National Avg`, 51 rows total) |
| `eia_residential_cents_per_kwh` | EIA September 2026 residential rate (`¢/kWh`) |
| `humidity_risk_tier` | Assigned NOAA-based tier (`High`, `Moderate`, `Arid`, `Arid / Coastal`) |
| `est_duty_cycle_pct` | Estimated annual average compressor duty cycle (`%`) |
| `est_monthly_cost_usd` | Estimated monthly electricity cost (`USD`) |
| `est_annual_cost_usd` | Estimated annual electricity cost (`USD`) |

## Citation

> Dehumidifier Report (2026). *50-State Crawlspace Humidity & Dehumidifier Cost Index (Sept 2026 EIA Data)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25367500 — Full study: https://dehumidifierreport.com/guides/us-state-crawl-space-humidity-cost-index
