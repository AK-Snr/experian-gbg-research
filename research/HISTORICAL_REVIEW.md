# Historical research review — scope and acceptance

**Audited starting commit:** `a20d2686e3afead9b5a054ed45c4756adfeeb836`. **Information date:** 12 October 2026 (historical source edition).

## Owner's numerical freeze

Preserve every original financial figure, assumption, valuation, scenario, forecast, price target and research conclusion. Do not refresh the historical information date or introduce later market data. Do not alter Excel inputs or formula outputs. Any verified discrepancy must be documented, not silently repaired. Numerical changes require separate owner approval. Explanations, methodology, sources, structure and professional presentation may be improved without changing the numerical record or misrepresenting its reliability.

## Project-specific review focus

Explain the walk-away price methodology, distinction between accounting accretion and economic value, commercial evidence for synergies, scenario dependencies, static versus live workbook outputs and uncertainty around capitalisation and contracts.

## Coverage

The repository inventory, original root README, archive manifest and accessible historical narrative were inspected in the initial review. Full original workbook formula-level verification, complete binary report and presentation inspection, and cross-document reconciliation have not been completed. The initial connector requests for binary content failed. No independent professional certification is represented. No final quality score has been assigned. Historical financial figures are preserved, not declared independently correct.

The previously proposed November refresh is withdrawn from the active branch tree under the owner's instruction. All original research artifacts and the original archive manifest remain unchanged. Git history preserves the prior draft for traceability.

## Read-only workbook structural inspection — 26 November 2026

Original workbook bytes were retrieved via the authenticated GitHub contents interface at the audited starting commit. The ZIP central directory was parsed, stored/DEFLATE members decoded and each member CRC-32 and uncompressed length checked. Workbook relationship targets were resolved and worksheet XML inspected for formula elements, stored result values, cached error cells and literal broken-reference tokens. Namespaced worksheet tags were included. No workbook was modified or exported.

| File | Git blob SHA | Worksheets | Formula cells |
|---|---|---:|---:|
| `reports/Experian_GBG_MA_Model.xlsx` | `01552b90be43a464f24b33f1dfa4b0ee4f43691d` | 28 | 1280 |
| `versions/2026-11-02/03_Experian_GBG_MA_Model.xlsx` | `dc6b58320248616e1ef3d925460eea271f9d10f4` | 28 | 1280 |

For both inspected workbooks: all ZIP member checks passed; every detected formula cell contained a nonempty stored result; no cached error-typed cells, literal `#REF!` formula tokens, external workbook-link XML parts or embedded VBA project were detected. Workbook calculation metadata requests full calculation on load. These are structural checks, not a calculation-engine run, Excel compatibility certification, source reconciliation, circularity proof or independent validation of inputs, forecasts or valuation. Counts refer to formula-bearing cells, not unique formulas. Cached values can be stale or incorrect.

Both editions contain 1,280 formula cells. The historical project README identifies static scenario snapshots (Scenarios rows 26–41) feeding the weighted result at C45; this remains a priority for scenario-refresh testing, not a finding of a numerical error.

Remaining: fresh recalculation in a supported spreadsheet engine; cell-level formula and scenario checks; historical primary-source validation; cross-deliverable reconciliation; complete publication and confidentiality review. Any numerical discrepancy must be recorded separately without modifying the original figures.

## Archive integrity — 26 November 2026

All 23 entries in the original `ARCHIVE_MANIFEST.json` were fetched as base64 from the audited starting commit, decoded to bytes, and compared against the manifest's SHA-256 digest and size. The SHA-256 implementation passed the standard ASCII "abc" known-answer test before use. 23/23 entries matched both digest and size. This verifies byte preservation relative to the recorded manifest, not authorship, factual accuracy, or visual quality. No archived file or manifest was edited.

## Fresh historical workbook calculation — 26 November 2026

The historical `versions/2026-11-02/03_Experian_GBG_MA_Model.xlsx` was recovered as a byte-identical copy from the owner's Library. SHA-256 `58b5f61ebb09884b1cf5d00b6372acce6538681b0f63b18716b3e7cebc71e479` and Git blob SHA-1 `dc6b58320248616e1ef3d925460eea271f9d10f4` match the audited GitHub artifact. This exact copy was imported into an isolated spreadsheet engine (artifact_tool), and `workbook.recalculate()` was called. All 1,280 stored formula results were comparable and reproduced: numeric tolerance absolute 1e-8 + relative 1e-9, exact match for comparable text/Boolean results. No cached formula error or mismatch was detected in the comparison. All 40 checks in Model Checks rows 5–44 report PASS.

Disposable in-memory scenario tests: selecting Assumptions!C5 = 1, 2 and 3 reproduced all 21 comparisons between live Scenarios!C14:C20 and the respective dated snapshots C26:I28. Maximum observed absolute difference across all comparisons was 2.85e-14. Raising the premium temporarily to 40% reproduced the dated stress NPV in D29; live acquisition NPV changed while the probability-weighted snapshot-based C45 remained unchanged. The latter is explicitly labelled historical and requires refreshed scenario snapshots if assumptions change. This is a confirmed usability/control limitation, not a finding that the original numerical calculation is wrong.

The initial selector and premium were restored in memory; the workbook was never exported or saved. The original SHA-256 was rechecked and remained unchanged. This is a fresh computational verification of the historical edition, not the later presentation workbook, full Excel compatibility, independent valuation judgement or primary-source accuracy. The later edition's calculation and the full source/report reconciliation remain outstanding.

## Workbook edition parity — 26 November 2026

Both workbook editions were decoded directly from GitHub. Worksheet relationships and cell addresses were resolved, numeric/Boolean hardcodes and all formula-bearing cells compared by sheet name and address, XML entity references decoded, numeric cached values compared as parsed numbers, and formula strings compared exactly. All 1,982 numeric/Boolean-or-formula cells in both editions match, including all 1,280 formula cells. No such cell was added, removed, or changed. This establishes core computational-cell parity with the freshly recalculated historical edition; it does not establish identical text, styles, comments, metadata, defined names, calculation-engine behavior or a separate execution of the presentation workbook.

Both archived files remain byte-for-byte unchanged.

## Selected historical source reconciliation — 26 November 2026

Experian's [FY26 results, 20 May 2026](https://www.experianplc.com/newsroom/press-releases/2026/full-year-results-fy26) support the FY25/FY26 historical statutory revenue, ongoing revenue, total benchmark EBIT, ongoing benchmark EBIT, statutory operating profit and profit before tax values in the historical workbook (Historical Experian, D5:E9 and D14:E14). GB Group's [FY26 results announcement, 2 June 2026](https://www.lse.co.uk/rns/GBG/full-year-results-for-the-year-ended-31-march-2026-27reb60ipq4bstu.html), as reproduced in the [financial filing](https://financialfilings.com/filings/gb-group-plc/earnings-release/2026/47929470/), supports the FY25/FY26 revenue, adjusted operating profit and statutory operating profit figures. This is a targeted reconciliation, not verification of all historical inputs.

Presentation issue: the Historical Experian sheet has a generic GBP millions header, although Experian historical financial results are reported in USD. Interpret the row-level source units and the model's explicit conversion logic; the header must not be interpreted as proof the figures are already GBP. This ambiguity is recorded rather than changing the original workbook. All original figures and the historical cutoff remain frozen.
