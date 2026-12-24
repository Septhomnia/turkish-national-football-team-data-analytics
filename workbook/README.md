# Public aggregated workbook

`Turkish-National-Team-Analytics-Workbook-aggregated.xlsx` holds the aggregated results of the project as **static values** with native Excel tables and charts. It is a public edition of the workbook that was submitted for the course.

## Original vs public edition

| | Original academic workbook | This public workbook |
|---|---|---|
| Sheets | 17 | 13 |
| Row-level data | Course dataset, cleaned match table, player-level squad records | None |
| Calculations | Live formulas (COUNTIFS, SUMIFS, SUMPRODUCT, INDEX/MATCH, lookups) | Static values |
| PivotTables | 21 (with caches) | None; their output was kept as values |
| Charts | 22, of which 11 PivotCharts | 22 ordinary charts |
| Slicers | 3 on the Dashboard | None |

All numbers in the public workbook are the values saved in the original workbook; nothing was recalculated. Sheet notes that mention removed sheets (Original_Data, Cleaned_Data, Q5_Q6_Data, Supplementary_Data) describe how the original was built.

## Small groups

Results of groups with fewer than 3 matches (venues, cities, referee countries, and coaches in the full coach list of Q5) are shown as `n<3`; the match counts are kept. In the Q6 decade table the 1920s and 1980s are suppressed completely (one of the two coach groups had fewer than 3 matches) and are left out of its chart. Totals elsewhere are unchanged.

## Sheets

| Sheet | Content |
|---|---|
| README | Purpose, flow, definitions, thresholds, public-edition notes |
| Cleaning_Log | 22 documented checks and corrections, label lookup tables |
| Descriptive_Statistics | Overall results, numerical summaries, outcomes by decade |
| Dashboard | Overview charts (static) |
| Q1 to Q7 | One sheet per research question: result table, chart, notes |
| Summary | One result sentence per question, with limitations |
| References | Sources with access dates and limitations |
