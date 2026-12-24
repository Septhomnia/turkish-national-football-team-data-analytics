# Turkish National Football Team: Data Analytics Project

A descriptive analysis of 660 matches played by the Turkish A National Football Team between 1923 and 2026, covering opponents, months, stadiums and cities, clubs, coaches and referees.

**Status:** completed academic project. It was built by **Group C** at **Istanbul Atlas University** for the course *Data Visualization* (instructor: Dr. Mustafa Çoruh). The repository is a public portfolio edition of the course submission and is not under active development.

![Match outcomes of the Turkish National Team by decade](docs/images/overview-outcomes-by-decade.png)

## Overview

The project examines seven research questions with Microsoft Excel (cleaned tables, formulas, PivotTables, PivotCharts and slicers) and reports the results in a written report and a slide deck. Every question follows the same structure: question, method, formula, table, chart, interpretation, key findings and limitations.

- **Documented data cleaning:** 22 logged checks and corrections, label standardization through lookup tables, and explicit flags for records that could not be verified.
- **Clear metric design:** points per match (3-1-0 in every era), tie-aware rankings and minimum sample sizes, so that small groups are not over-interpreted.
- **Honest scope:** every result is descriptive, Q4 can only be answered in part with the available data, and the limitations are written down.

## Getting started

1. **Read the report:** [`docs/report/Turkish-National-Team-Analytics-Report.pdf`](docs/report/Turkish-National-Team-Analytics-Report.pdf) (32 pages). Section 4 explains how the original workbook was built, Section 5 answers the seven questions, and the appendices list the data cleaning and the records to verify.
2. **Browse the slides:** [`docs/presentation/Turkish-National-Team-Analytics-Presentation.pdf`](docs/presentation/Turkish-National-Team-Analytics-Presentation.pdf) (19 slides) gives the same results in short form.
3. **Open the workbook:** download [`workbook/Turkish-National-Team-Analytics-Workbook-aggregated.xlsx`](workbook/Turkish-National-Team-Analytics-Workbook-aggregated.xlsx) and open it in Microsoft Excel or a compatible spreadsheet application. Start with the `README` sheet, then the `Dashboard` and the sheets `Q1` to `Q7`. It contains static values and charts, no formulas or PivotTables. The [workbook guide](workbook/README.md) describes every sheet.
4. **Check the method:** [`methodology/definitions.md`](methodology/definitions.md) defines the metrics, thresholds and ranking rules, and [`methodology/cleaning_log.md`](methodology/cleaning_log.md) lists every correction.

## Repository contents

| Path | Content |
|---|---|
| [`docs/report/`](docs/report/) | Project report (PDF) |
| [`docs/presentation/`](docs/presentation/) | Presentation slides (PDF) |
| [`docs/images/`](docs/images/) | Charts from the report |
| [`workbook/`](workbook/) | Public aggregated Excel workbook and its guide |
| [`methodology/`](methodology/) | Metric definitions and the full cleaning log |
| [`data/`](data/README.md) | Data notes: what the project used and what is not published |

## Research questions and key findings

All findings are descriptive. They describe what happened in the data and do not claim causes. Seven research questions were examined; Q4 is only partly answered.

| # | Question | Result |
|---|---|---|
| Q1 | Which 10 countries has Türkiye played most often? | Romania (27 matches), Bulgaria (25) and Germany (22) lead. Four countries tie at 15 matches for 9th place, so the list has 12 countries. Türkiye has no win in 18 matches against Italy. |
| Q2 | In which months are results better or worse? | Among months with at least 20 matches, March has the highest points per match (1.70) and April the lowest (0.91). Most of April's matches were played before 1995, so month and period are mixed. |
| Q3 | Which stadium and city hosted the most matches? | İnönü Stadium (65 matches after merging three name variants) and İstanbul (150 matches). |
| Q4 | Which clubs provide the most players? | Partly answered, only for five official TFF squad announcements of 2025: Fenerbahçe and Galatasaray have 7 distinct players each, Beşiktaş 5, Trabzonspor 3. This is not a historical ranking. |
| Q5 | Who are the 3 most successful coaches? | By points per match with at least 20 matches: Stefan Kuntz (1.95), Fatih Terim (1.84) and Şenol Güneş (1.70). Kuntz's result rests on only 20 matches. |
| Q6 | Are local or foreign coaches more successful? | Local coaches overall (1.46 vs 1.30 points per match), but the gap depends strongly on the period and almost disappears in competitive matches since 1995. |
| Q7 | Which referee nationality is linked to the best results? | Among countries with at least 10 matches, Serbia has the highest points per match (1.87) and Switzerland the lowest (0.53). This does not show that referees influence results. |

Overall, Türkiye won 261, drew 150 and lost 249 of the 660 matches: a win rate of 39.5% and 1.41 points per match.

## Method and technical approach

- **Metric:** points per match (PPM) = (3 × wins + draws) ÷ matches, applied to every era instead of the dataset's own historical points column.
- **Thresholds** (the group's own analytical choices): a month or coach is ranked only with at least 20 matches (January and July have fewer and are shown but not ranked), a referee country with at least 10 matches. Rankings use `RANK.EQ` on the unrounded value; tied entries share a rank and are all shown.
- **Data preparation:** structured tables, lookup tables for stadium, city and country label corrections, and check cells that reconcile totals (for example wins + draws + losses = 660).
- **Analysis in the original workbook:** COUNTIFS, SUMIFS, AVERAGEIFS, SUMPRODUCT, RANK.EQ, INDEX/MATCH and exact-match lookups; 21 PivotTables; 11 PivotCharts; 3 slicers on a Dashboard (coach type, period, competition type).
- **Reporting:** a Word report with a fixed structure per question and a slide deck, both built on the same numbers. The PDFs in this repository are exports of both.

## Original academic workbook vs public workbook

| | Original academic workbook (course submission) | Public aggregated workbook (this repository) |
|---|---|---|
| Purpose | Original academic analysis and course submission | Showcase of the results |
| Sheets | 17, including the raw dataset, the cleaned match table and squad records | 13, aggregated results only |
| Calculations | Live formulas, 22 Excel tables, 21 PivotTables | Static values, 19 Excel tables, no PivotTables or formulas |
| Charts | 22 charts, 11 of them PivotCharts, 3 slicers | 22 ordinary charts, no slicers |
| Row-level data | Yes | No |
| Small groups | Shown | Results of groups with fewer than 3 matches are shown as `n<3` |

The original workbook is not published. Section 4 of the report describes it.

**What the public edition leaves out:** student numbers, instructor contact details, the university logo and the instructor's assignment text; the course dataset and the player-level TFF squad records collected for Q4 (their source links remain in the report and in [`data/README.md`](data/README.md)); and the stock images of the original slide design, which are replaced by neutral graphics. The Work Order is summarized instead of reproduced.

## Reproducibility

The original datasets are withheld, so the analysis cannot be re-run from this repository alone.

- **Internal consistency checks:** the published totals and rankings agree across the workbook, the report and the slides (for example 261 + 150 + 249 = 660 matches), and every metric, threshold, formula and correction is documented in [`methodology/`](methodology/) and in Section 4 and the appendices of the report. These checks show that the documents are consistent with each other.
- **No independent validation:** the results have not been replicated by a third party or checked against official statistics, and the records flagged as unverified under [Limitations](#limitations) remain unverified.
- **What you cannot recompute:** the workbook holds static values copied from the original, not recalculated ones, and has no formulas or PivotTables. Results for groups with fewer than 3 matches are not directly disclosed (shown as `n<3`); this protects individual matches but does not guarantee that such values could never be inferred from other published figures.
- **What you need to rebuild it:** the course dataset `qry_ANationalMatch_Data.xlsx` (660 rows, 63 columns), which the course instructor supplied and which is not redistributed, and the five TFF squad announcements listed under [Sources and attribution](#sources-and-attribution) for Q4. With both, the steps in the report and the cleaning log (C01 to C22) describe how to rebuild the original workbook.
- **Q4 squad records:** the squad data was collected from the TFF pages with an automated tool and has not been fully checked by hand, so a rebuild should check it again.

## Limitations

- Q4 covers only five 2025 TFF candidate-squad announcements (143 squad entries, 40 players, 46 player-club pairs). They show who was called up, not who played. Clubs are ranked by distinct players, not by the number of squad selections.
- The merge of "Mithatpaşa Stadion", "Beşiktaş İnönü Stadı" and "İnönü Stadı" into one stadium relies on a secondary source (Wikipedia). Several other stadium labels were not externally verified.
- A few records are flagged as unverified in the report (Appendix B): MatchIDs 656, 451 and 4, and seven further rows where the referee country equals the opponent.
- Nearly every comparison is influenced by the historical period; opponent strength is not controlled.
- Squad data was read from the TFF pages with an automated tool and has not been fully checked by hand.
- Results of groups with fewer than 3 matches (venues, cities, referee countries and coaches) are suppressed in the public workbook and in the decade chart of Q6 (the 1920s and 1980s are not shown there).

## Contributors

This project was completed by Group C at Istanbul Atlas University. Contribution breakdown:

- **Esra Rüzgar:** project coordination, data preparation, research methodology, and project overview.
- **Ecem Karadaş:** opponent analysis (Q1) and monthly performance analysis (Q2).
- **Oğuz Pekmezci:** stadium and city analysis (Q3) and club contribution analysis (Q4).
- **Belinay Biçen:** coach performance analysis (Q5) and local vs. foreign coach analysis (Q6).
- **Kourtouma Brahim:** referee nationality analysis (Q7), key findings, limitations, recommendations, and conclusion.

## Sources and attribution

- **Match data:** `qry_ANationalMatch_Data.xlsx`, supplied by the course instructor (660 rows, 63 columns). Not redistributed.
- **Squad announcements used for Q4** (Turkish Football Federation, 2025):
  [14.03.2025](https://www.tff.org/default.aspx?pageID=202&ftxtID=47025), [28.05.2025](https://www.tff.org/default.aspx?pageID=202&ftxtID=47692), [29.08.2025](https://www.tff.org/default.aspx?ftxtID=48263&pageID=202), [03.10.2025](https://www.tff.org/default.aspx?ftxtID=48600&pageID=202), [07.11.2025](https://www.tff.org/default.aspx?pageID=202&ftxtID=48927).
- **Stadium name history:** [Wikipedia, "BJK İnönü Stadium"](https://en.wikipedia.org/wiki/BJK_%C4%B0n%C3%B6n%C3%BC_Stadium) (CC BY-SA) and the [Beşiktaş JK facilities page](https://bjk.com.tr/en/cms/tesisler/6/106/), both secondary sources.
- **Course materials:** Data Visualization course (Dr. Mustafa Çoruh). The Citi Bike example project was used only as a structural model for the presentation; no data or findings from it are used.

The full reference list is at the end of the report.

## How to cite

Group C (Rüzgar, E., Karadaş, E., Pekmezci, O., Biçen, B., & Brahim, K.). (2026). *Turkish National Football Team data analytics project* [Course project, Data Visualization]. Istanbul Atlas University. https://github.com/Septhomnia/turkish-national-football-team-data-analytics

## Public-sharing policy

This repository is shared publicly to document a completed academic project for educational and portfolio purposes. The contributors have not granted an open-source licence. The report, presentation, workbook and charts remain the authors' work: they may be read, linked and cited with attribution, and any other reuse needs the authors' permission. The match dataset, the TFF announcements and the Wikipedia material belong to their providers and are not covered by this repository.
