# Experian / GBG — hypothetical M&A advisory pack

Valuation cut-off: **12 October 2026**. Transaction values are in GBP; Experian reports in USD. This is a hypothetical, unannounced analytical exercise. No investment-bank endorsement, financing commitment, professional audit, legal opinion or fairness opinion is represented.

## Recommendation

Approve confidential diligence and an indicative **185p all-cash approach**, subject to a **205p rounded Base ceiling** (raw limit 206.4p). Do not approve a firm Rule 2.7 offer until current trading, contracts, capitalization, funding and clearance have been validated. Year 3 ROIC is the binding price constraint.

At 185p, equity consideration is £428.4m, completion enterprise consideration is £482.0m and Base acquisition NPV is £150.7m. Year 3 ROIC is 11.6%, against 10.54% GBP WACC. Combined Bear NPV is **−£79.5m**, with a 115p ceiling. Illustrative Base/Bull/Bear weights of 50%/20%/30% produce £104.2m expected NPV; these are analyst judgments, not empirically estimated probabilities.

## Deliverables

| File | Content |
|---|---|
| 01 — Main Pitch.pptx | 38 editable slides, native charts, source notes and speaker notes |
| 02 — Main Pitch.pdf | Final exported main presentation |
| 03 — MA Model.xlsx | 28 worksheets; integrated forecasts, funding, accounting and value creation |
| 04 / 05 — Investment Memo.docx / .pdf | Formal recommendation and 25 objections from five IC perspectives |
| 06 — Research Register.xlsx | 80 sources, financial observations, assumptions, diligence gaps, scenarios and slide provenance |
| 07 — Model Audit.pdf | Separately authored limited computational review; 81 comparisons across three cases |
| 08 — Technical Appendix.pdf | Detailed supporting calculations, methods, execution and sources |
| 09 — Executive Presentation.pptx | 12-slide condensed pitch |
| 10 — Presentation Defence.docx | 52 technical questions, 38 slide notes and 1,353-word executive script |
| 11 — Project README.md | Instructions, boundaries and refresh process |

The delivery ZIP contains these eleven files and a verification manifest with file hashes. The script is approximately 10–12 minutes at 120–140 words per minute with pauses; actual duration depends on delivery pace.

## Using the model

- Open in Excel with automatic calculation enabled. Native formulas and populated cached outputs are supplied. Recalculate in the intended spreadsheet application before relying on an edited scenario. No macros or external workbook links are present.
- `Assumptions!C5`: **1 Base / 2 Bull / 3 Bear**. The primary forecast, valuation, funding, accounting and return outputs update automatically. Blue denotes hardcodes, black same-sheet formulas and green cross-sheet formulas.
- `C13`: acquisition premium; `C14`: cash fraction (1 all cash, 0 all shares, 0.5 mixed); `C16`: borrowing rate; `C29/C30`: implementation/synergy scales. Case-specific growth and margins are in rows 81–104.
- `C77`: benefits after year 5 (1 continuing, 0 finite life); `C78`: integer integration delay of 0–2 years. Case-specific overrides also affect borrowing cost, partner losses, integration cost and capex.
- `Scenarios` rows 14–20 show live selected-case outputs. Rows 26–41 are **dated recomputed snapshots** and do not refresh automatically after editing inputs. Refresh these before relying on the snapshot-weighted result at `C45` under a new mandate.
- Forecasts cover FY27–32; completion is assumed on 31 March 2027 and the first full acquired year is FY28. DCF includes a 170/365 remaining-FY27 stub; buyer NPV excludes pre-completion cash flows. End-year discounting and constant 1.323 USD/GBP are explicit assumptions.
- The EPS tab is named `Accretion_Dilution` because Excel disallows a slash in sheet names. All-cash price caps assume the stated financing structure. Share and mixed consideration require their own final capital-allocation decision.
- Mechanical checks use £/$0.01m tolerance. Arithmetic closure does not validate the commercial hypothesis or prove account-level financial completeness.

## Evidence and limitations

- GBG's 14 August 2026 guidance reset governs FY27. The scheduled 20 October update is outside the cut-off. Reported history and management guidance are distinguished from analyst forecasts; no market consensus is fabricated.
- GBG 151.6p is a vendor observation on 12 October at 16:29 BST, **not an exchange-certified auction close or verified unaffected price**. Experian 2698p is a vendor observation at 16:35 BST. US peer market caps are dated 9 October. FX 1.323 is a 12 October observation, not a certified final daily fix. Five/twenty-session volume-weighted closing prices are proxies, not intraday VWAP.
- GBG basic shares are 228.922829m from the latest 30 September notice; the 2.65m award reserve is illustrative. Experian's 879.388735m basic count assumes cancellation of announced purchases; legal cancellation and a current register were not verified. The diluted reserve is 6m. Verify both registers and awards before execution.
- Standalone equity DCF deducts £80.146m reported net bank debt at 31 March 2026, not verified debt at the valuation date. Funding and buyer NPV use forecast completion debt/cash. Current debt-like items, pensions, contingent obligations and minimum cash require diligence.
- Target leases are excluded from bank debt/EV, with lease cash payments deducted from DCF. Other claims are zero assumptions. All target cash is swept in funding; required retained cash or distribution restrictions increase borrowing.
- Neither actual Equifax change-of-control rights nor private revenue exposure were verified. £12m exposure, 40% Base / 80% Bear losses, 55% contribution margin, role counts, customer-win probabilities and £22m implementation cost are operating hypotheses. Existing ANZ partnership benefits are excluded from acquisition synergies.
- PPA intangibles total £215m, with 10/5/5-year lives. The aggregate reported £8.342m DTL is assumed entirely attributable to £96.477m acquired intangibles, implying £63.109m tax basis. £0.115m purchased software is retained separately. The finite tax shield and capped DTL releases reconcile, but asset-specific tax basis and fair values remain unverified.
- Aggregate balance sheets, lease renewals, shares/award offsets, capital allocation, FX, rates and other acquisitions are analyst assumptions. A zero residual demonstrates arithmetic closure, not complete financial due diligence.
- Peer denominators use latest complete financial years and dated rounded market caps. TransUnion SBC is restored; accounting, lease, scale and period differences remain. Trading 8–12x after-SBC EBITDA and precedent 2–3x revenue intervals are analyst judgments, not observed medians. Kount provides a bound, not an exact multiple. Undisclosed precedent premiums are left undisclosed.
- GBG FY24 geography and Experian FY24 new business-bucket breakdown were unavailable in reviewed disclosures; blanks are preserved. Re-presented periods and software expenditure definitions are identified.
- The £60m build alternative with £12m annual FCF from year 4 is hypothetical. The buyback EPS screen is not intrinsic NPV. No public ranked alternative-acquisition pipeline was established.
- Panel May 2026 rules, CMA December 2025 guidance and pre-cut-off ICO/NSI sources inform execution. Counsel must validate activity scope, thresholds, contracts, lawful data use, filings and permissions. No automatic clearance or NSI exemption is assumed.

## Verification and refresh

Forty mechanical controls passed across sixteen cases/structures. A separate reviewer reconstructed 27 controls in each of Base, Bull and Bear: **81 comparisons**, with maximum absolute error 3.64e−12. Scope includes DCF, operational synergies, funding/PPA, EPS, NPV, ROIC, all bid caps, opening balances and first-year cash/DTL. It is a bounded computational review, not professional certification or reauthentication of every source/private contract.

Cached results were populated with a formula interpreter; initial zero caches produced through LibreOffice were rejected as evidence. Native formulas remain editable. Static documents reflect one frozen model version. Main-deck exports, sample supporting-document pages, negative chart values, source hyperlinks and cross-document numbers were checked. The final manifest records file hashes and verification counts.

To refresh: obtain current trading, market prices, registers, debt/cash, contracts and tax/PPA evidence; update central assumptions; recalculate; rerun cases and replace snapshots; regenerate documents; repeat independent review. Never treat this cut-off pack as current after the valuation date. Synced project files under `sources/` remain read-only.
