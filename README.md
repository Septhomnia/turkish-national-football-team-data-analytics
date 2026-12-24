# Turkish National Football Team: Data Analytics Project

A descriptive analysis of 660 matches played by the Turkish A National Football Team between 1923 and 2026. The project answers seven research questions about opponents, months, stadiums and cities, clubs, coaches and referees. It was built with Microsoft Excel (cleaned tables, formulas, PivotTables, PivotCharts and slicers) and reported in a written report and a slide deck.

A collaborative academic project completed by **Group C** at **Istanbul Atlas University** for the course *1418211009 Data Visualization* (instructor: Dr. Mustafa Çoruh).

## Highlights

- Documented data cleaning: 22 logged checks and corrections, label standardization through lookup tables, and explicit flags for records that could not be verified.
- Clear metric design: points per match (3-1-0 in every era), tie-aware rankings, and minimum sample sizes so that small groups are not over-interpreted.
- Seven questions answered with the same structure each time: question, method, formula, table, chart, interpretation, key findings, limitations.
- Honest scope: every result is descriptive, Q4 is only partly answerable from the available data, and the limitations are written down.

## Repository contents

| Path | Content |
|---|---|
| [`docs/report/`](docs/report/Turkish-National-Team-Analytics-Report.pdf) | Project report (PDF): problem, data, method, results, recommendations, limitations, references |
| [`docs/presentation/`](docs/presentation/Turkish-National-Team-Analytics-Presentation.pdf) | Presentation slides (PDF, 19 slides) |
| [`workbook/`](workbook/README.md) | Public aggregated Excel workbook (static values and charts) and a guide to its sheets |
| [`data/`](data/README.md) | Data notes: what the project used, and what is not published |
| [`methodology/`](methodology/) | Metric definitions and the full cleaning log |
| [`docs/images/`](docs/images/) | Charts from the report |

## Research questions and key findings

All findings are descriptive. They describe what happened in the data and do not claim causes.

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

![Match outcomes by decade](docs/images/overview-outcomes-by-decade.png)

## Method and technical approach

- **Metric:** points per match (PPM) = (3 × wins + draws) ÷ matches, applied to every era instead of the dataset's own historical points column.
- **Thresholds** (the group's own analytical choices): a month or coach is ranked only with at least 20 matches (January and July have fewer and are shown but not ranked), a referee country with at least 10 matches. Rankings use `RANK.EQ` on the unrounded value; tied entries share a rank and are all shown.
- **Data preparation:** structured tables, lookup tables for stadium, city and country label corrections, and check cells that reconcile totals (for example wins + draws + losses = 660).
- **Analysis in the original workbook:** COUNTIFS, SUMIFS, AVERAGEIFS, SUMPRODUCT, RANK.EQ, INDEX/MATCH and exact-match lookups; 21 PivotTables; 11 PivotCharts; 3 slicers on a Dashboard (coach type, period, competition type).
- **Reporting:** a Word report with a fixed structure per question and a slide deck, both built on the same numbers.

Details are in [`methodology/definitions.md`](methodology/definitions.md) and [`methodology/cleaning_log.md`](methodology/cleaning_log.md).

## Original academic workbook vs public workbook

| | Original academic workbook (course submission) | Public aggregated workbook (this repository) |
|---|---|---|
| Purpose | Working analysis, graded with the course | Showcase of the results |
| Sheets | 17, including the raw dataset, the cleaned match table and squad records | 13, aggregated results only |
| Calculations | Live formulas, 22 Excel tables, 21 PivotTables | Static values, 19 Excel tables, no PivotTables or formulas |
| Charts | 22 charts, 11 of them PivotCharts, 3 slicers | 22 ordinary charts, no slicers |
| Row-level data | Yes | No |
| Small groups | Shown | Results of groups with fewer than 3 matches are shown as `n<3` |

The original workbook is not published. Section 4 of the report describes it; the workbook README explains what the public edition keeps.

## Public edition notes

This repository is a public edition of the course submission:

- no student numbers, instructor contact details, university logo or instructor-provided assignment text;
- the course dataset (`qry_ANationalMatch_Data.xlsx`) is not redistributed, and neither are the player-level TFF squad records collected for Q4. Their source links remain in the report's references and in [`data/README.md`](data/README.md);
- the Work Order is summarized instead of reproduced;
- the slide deck uses neutral graphics instead of the stock images and logo of the original design.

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
- **Course materials:** DV-1009 Data Visualization (Dr. Mustafa Çoruh). The Citi Bike example project was used only as a structural model for the presentation; no data or findings from it are used.

The full reference list is at the end of the report.

## Status and licence

No licence has been chosen yet. Until one is added, all rights are reserved by the authors. The match dataset belongs to its provider and is not covered by any licence of this repository.
