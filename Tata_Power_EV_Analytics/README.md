# Tata Power — EV Charging Infrastructure Analytics

**Project:** Bengaluru EV Charging Network | Excel Dashboard | WsCube Tech Assignment

## Project structure
```text
Tata_Power_EV_Analytics/
├── raw_files/
│   ├── charging_sessions.csv
│   ├── charging_stations.csv
│   ├── customers.csv
│   ├── districts.csv
│   ├── roi_bengaluru_districts.csv
│   └── data_dictionary_Tata_Power.txt
├── cleaned_files/
│   └── charging_sessions_enriched.csv
├── dashboards/
│   └── Tata_Power_Executive_Dashboard.xlsx
└── README.md
```

## Open the dashboard
Open `dashboards/Tata_Power_Executive_Dashboard.xlsx` in Microsoft Excel. Start on **Start Here**, then open the four numbered dashboard sheets. Change the **district dropdown in cell C5** to update KPI cards and applicable charts. Source tables on separate tabs make each calculation auditable.

## What the four pages answer
- **01 Business & Usage:** session counts, kWh, session revenue, unique active customers, revenue/session, kWh/session, monthly trends.
- **02 Station Efficiency:** current plugs, station throughput, sessions per plug, district load and existing vs projected plugs.
- **03 Customer Insights:** sessions and revenue by customer income, activity per customer, car-model and battery-capacity patterns.
- **04 Financial ROI:** planned project CAPEX, projected annual revenue and EBITDA, subsidies, 5-year ROI, payback and projected plug gaps.

## Source data and cleaning
The `raw_files` directory retains **all five original uploaded CSVs unchanged**; the data dictionary is also retained. Primary keys, blanks, whitespace, foreign-key joins and finance arithmetic were checked. No blank primary-key cells or duplicate primary keys were found; **no records were removed**. The session dataset was parsed for date and enriched with station district, customer income tier, car model and battery capacity, producing `cleaned_files/charging_sessions_enriched.csv` (114,000 rows). This is a *derived analytical dataset*, not evidence that original source rows were faulty. The source ROI file already contains the priority-tier and land-lease adjustments documented by the original data dictionary.

## Methodology and caveats
- Observed operating data: **11 August to 8 November 2024** (partial August and November months) (114,000 sessions, 65 stations, 8,000 distinct active customers); observed charging-session revenue ₹49,693,947.
- The stations list contains multiple operating brands; **these are network-wide measures, not Tata Power-only performance**.
- Annual ROI/project numbers are *forecasts* for 98 proposed station projects. Do not confuse or add them to the realised Aug–Dec 2024 transaction revenue.
- District forecasts are one row per district; ROI has multiple proposed projects per district. District demand and plug forecast totals are calculated only from the district master table to avoid double counting.
- 5-year project portfolio ROI = `(5 × sum(annual EBITDA) − sum(CAPEX)) / sum(CAPEX) × 100`; it is CAPEX-weighted, not the simple average of project percentages.
- Forecast plug gap = `projected plugs − current plugs`, not the difference between EV count and plugs (different units).
- **All 65 stations report exactly 6 plugs**. This could be a placeholder and should be validated in real operations.
- Sessions per plug is *five-month transaction throughput per connector*, **not actual occupancy/utilisation percentage**. Charger operating hours and charging duration are not available.
- A customer who charges in multiple districts appears in each district’s distinct count. Network-wide customer count remains deduplicated.
- District dropdowns are Excel **data-validation filters**, not PivotTable slicers; charts ranking locations are network-wide comparisons unless noted.
- The source dictionary describes 23 reclassifications of negative ROI and capitalised 10-year lease already completed before upload. We did not invent new corrections.

## File checks
| Check | Value |
|---|---:|
| Primary-key duplicates | 0 |
| Empty cells in original CSVs | 0 |
| Missing customer/station join links | 0 |
| Session billing mismatches > ₹0.03 | 0 |
| CAPEX reconciliation mismatches > ₹0.08 lakh | 0 |
| EBITDA reconciliation mismatches > ₹0.08 lakh | 0 |
| Negative ROI projects mislabelled above Low | 0 |

The original dataset is an educational assignment dataset. Investment prioritisation is illustrative, not investment advice.
