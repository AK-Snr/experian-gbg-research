# Experian / GBG | Hypothetical acquisition underwriting

**Research update | 26 November 2026 | Historical market close: 25 November 2026**

A dated independent M&A research case study examining strategic fit, acquisition financing, synergy economics and risk-adjusted capital allocation. The acquisition is hypothetical and unannounced; there is no claim of client work, a live mandate, or a fairness opinion.

## Executive assessment

The earlier source edition proposed a conditional 185p all-cash approach, with a rounded 205p base ceiling and a 115p bear ceiling. The newly reported deterioration in Americas Identity is economically important: goodwill impairment is non-cash, but the customer attrition underlying the impairment is relevant to sustainable revenue, margins and the synergy base. GBG's H1 debt is higher than March and its adjusted operating profit has fallen even while FY27 guidance is maintained. Experian's 1.9x reported leverage and new $500m buyback make alternative capital allocation and financing capacity explicit decision variables. No current bid is approved. Re-underwrite the standalone target, customer concentration, retention, new contract economics and completion net debt before recalculating bid caps. A cheaper quote alone is not evidence of greater intrinsic value.

## Reproducible diagnostics

All values use the units embedded in their labels (pence, millions, billions, dollars or percentages). Calculations are generated from [inputs.json](inputs.json) by [model.mjs](model.mjs); [results.json](results.json) preserves machine-readable full precision. Historic inputs are explicitly distinguished from newly reported observations.

| Diagnostic | Value |
|---|---:|
| historical bid premium pct | 22.0317 |
| fixed 185p premium to new close pct | 40.5775 |
| price change pct | -13.1926 |
| historical share basis m | 231.5728 |
| illustrative fixed bid equity cost m | 428.4097 |
| debt increase vs march m | 18.754 |
| h1 adjusted op margin pct | 19.3548 |
| h1 adj profit change pct | -8.4746 |
| experian h1 benchmark margin pct | 28.7545 |

The premium scenarios use the old diluted share assumption only; they are not current offer valuations. The 185p bid implies a much larger premium to the new market quote, and the March-to-September debt increase is not automatically the acquisition completion debt change. The constant-currency revenue/profit illustrations mechanically apply management's guidance to FY26 revenue; they are not nominal GBP forecasts. A formal ROIC or NPV update is intentionally withheld.

| Illustrative premium | Price (p) | Equity purchase cost (£m; old share basis) |
|---:|---:|---:|
| 20% | 157.92 | 365.70 |
| 30% | 171.08 | 396.17 |
| 40% | 184.24 | 426.65 |

## Underwriting decision and remaining work

Replace forecast stubs with H1 actuals; refresh share registers, award dilution, FX, both debt schedules and working capital; build a contract-linked downside and synergy ramp; rerun buyer NPV, year-three ROIC, accretion, sources/uses, purchase accounting and all cash/share structures. Recompute static scenario snapshots; obtain deal diligence and legal advice before any hypothetical firm-offer recommendation.

## Evidence register

| ID | Date | Source | Link | Coverage |
|---|---|---|---|---|
| HIST | 12 Oct 2026 | Historical project README | [Source](../../versions/2026-11-02/11_Experian_GBG_Project_README.md) | Historical model assumptions and reported output; not independently recalculated |
| GBG1 | 24 Nov 2026 | GB Group issuer RNS (republished) | [Source](https://www.tradingview.com/news/reuters.com%2C2026-11-24%3Anewsml_RSX3433Ea%3A0-reg-gb-group-plc-half-year-results/) | Revenue, profitability, impairment, debt, outlook |
| GBG2 | 24 Nov 2026 | GB Group issuer RNS (republished) | [Source](https://financialfilings.com/filings/gb-group-plc/earnings-release/2026/76534806/) | Cross-check key results and prior-year comparison |
| EXP1 | 18 Nov 2026 | Experian H1 FY27 release | [Source](https://www.experianplc.com/newsroom/press-releases/2026/half-year-results-fy27) | Ongoing revenue and benchmark EBIT, leverage, buyback, guidance |
| PX1 | 25 Nov 2026 | LSE quote | [Source](https://www.londonstockexchange.com/en/quote/equity/GBG/gb-group-plc) | Regular session close; not an unaffected price |
| PX2 | 25 Nov 2026 | FT historical prices | [Source](https://markets.ft.markitdigital.com/data/equities/tearsheet/historical?s=GBG%3ALSE) | Independent close cross-check |

## Coverage and acceptance

This is a bounded source-verified update, not a completed forensic audit or refreshed investment recommendation. Original binary PDF, XLSX, PPTX and DOCX files were inventoried but the connected GitHub file/blob interface rejected binary content (UTF-8 decoding). The accessible historical Markdown and source register references were reviewed; the original workbook formulae, caches, full documents, source claims and visuals have not been independently validated. The new calculation supplement is a standalone diagnostic, not a replacement integrated model. Its calculations and assertions were evaluated in JavaScript; the archived XLSX has not been recalculated. No original artifact or archive manifest was changed. No institutional affiliation or professional certification is implied.

