# Irish Household Budget Dashboard

An interactive, single-file dashboard (`index.html`) modelling a **typical Irish household budget**, using official averages:

- **Expenditure baseline:** CSO Household Budget Survey 2022–2023 — €1,007.47 average weekly household expenditure, split into the nine CSO commodity groups (Food €160.93, Housing €184.56, Transport €142.39, Fuel & Light €63.11, etc.), with editable breakdowns of Housing (mortgage/rent/other) and Miscellaneous (pensions, medical, holidays, childcare…).
- **Income baseline:** CSO SILC 2023 — €1,736 average gross weekly household income (€1,509 market income + €227 social transfers), with PAYE/USC/PRSI deductions.

## Features

- **Edit everything** — sliders, number inputs and ± steppers for every income, deduction and expenditure item.
- **Macro-factor sliders** — inflation (CPI), energy prices, public sector wage deal / national pay agreement, social welfare increases, rent changes, ECB/mortgage rate changes and VAT, each with category-specific pass-through rates.
- **Live visuals** — doughnut charts for expenditure mix and income composition, a baseline-vs-current bar chart, and a 12-month cumulative savings projection.
- **Spreadsheet import** — load a CSV or XLSX with columns `Type, Item, Amount` (types: `income`, `deduction`, `expenditure`). Matching items are updated; new items are added. A template can be downloaded from the header, and the current scenario can be exported to CSV.
- **Persistence** — the scenario is saved in the browser (localStorage); "Reset to CSO baseline" restores the official figures.

## Run it

No build step — open `index.html` in any modern browser (Chart.js and SheetJS load from CDN).

## Sources

- [CSO Household Budget Survey 2022–2023](https://www.cso.ie/en/releasesandpublications/ep/p-hbs/householdbudgetsurvey2022-2023/)
- [CSO SILC 2023 — Household Income](https://www.cso.ie/en/releasesandpublications/ep/p-silc/surveyonincomeandlivingconditionssilc2023/householdincome/)

The macro sliders are an illustrative model with indicative pass-through rates, not a forecasting tool.
