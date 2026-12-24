# Turkish National Football Team: Data Analytics Project

This project studies 660 matches of the Turkish A National Football Team from 1923 to 2026. It was built in Microsoft Excel and reported in a written report and slides.

It is a completed course project for *Data Visualization* at **Istanbul Atlas University** (instructor: Dr. Mustafa Çoruh). This repository is the public portfolio version.

![Match outcomes of the Turkish National Team by decade](docs/images/overview-outcomes-by-decade.png)

## Research questions and key findings

Türkiye won 261, drew 150 and lost 249 matches. The win rate is 39.5%, with 1.41 points per match (PPM).

| # | Question | Key finding |
|---|---|---|
| Q1 | Which 10 countries has Türkiye played most often? | Romania (27 matches), Bulgaria (25) and Germany (22) are first. Four countries share 9th place with 15 matches, so the list has 12. Türkiye has not won any of its 18 matches against Italy. |
| Q2 | In which months are results better or worse? | Among months with at least 20 matches, March is best (1.70 PPM) and April is worst (0.91). Most April matches were played before 1995, so the period also affects this result. |
| Q3 | Which stadium and city hosted the most matches? | İnönü Stadium (65 matches, after combining three names) and İstanbul (150 matches). |
| Q4 | Which clubs provide the most players? | Only partly answered, using five squad announcements from 2025. Fenerbahçe and Galatasaray have 7 different players each, Beşiktaş 5 and Trabzonspor 3. |
| Q5 | Who are the three most successful coaches? | With at least 20 matches: Stefan Kuntz (1.95 PPM), Fatih Terim (1.84) and Şenol Güneş (1.70). Kuntz has only 20 matches. |
| Q6 | Are local or foreign coaches more successful? | Local coaches overall (1.46 against 1.30 PPM). The gap changes by period and is very small in competitive matches since 1995. |
| Q7 | Which referee nationality is linked to the best results? | Among countries with at least 10 matches, Serbia is highest (1.87 PPM) and Switzerland is lowest (0.53). |

These results describe the data. They do not show causes, and they do not show that referees change results.

## Explore the project

| File | What you will find |
|---|---|
| [Report](docs/report/Turkish-National-Team-Analytics-Report.pdf) (PDF, 32 pages) | Method, results and recommendations |
| [Slides](docs/presentation/Turkish-National-Team-Analytics-Presentation.pdf) (PDF, 19 slides) | A short version of the results |
| [Excel workbook](workbook/Turkish-National-Team-Analytics-Workbook-aggregated.xlsx) | Summary tables and charts. Download it and start with the `README` sheet. |
| [Workbook guide](workbook/README.md) | What each sheet contains |
| [Definitions](methodology/definitions.md) and [cleaning log](methodology/cleaning_log.md) | Metrics, ranking rules and data corrections |
| [Data notes](data/README.md) and [charts](docs/images/) | What data was used, and the chart images |

## Method and technical skills

- **Data cleaning:** Excel tables, lookup tables for different names of the same place, total checks and 22 logged checks and corrections.
- **Formulas:** COUNTIFS, SUMIFS, AVERAGEIFS, SUMPRODUCT, RANK.EQ and INDEX/MATCH.
- **Analysis and visuals:** 21 PivotTables, 11 PivotCharts and a dashboard with 3 slicers.
- **Points per match:** (3 × wins + draws) ÷ matches, used for every period.
- **Fair rankings:** a month or coach needs at least 20 matches. A referee country needs at least 10. Tied results share a rank.

## Original and public workbook

The original workbook was submitted for the course and is not published. The public workbook is a safer summary of it.

| | Original workbook | Public workbook |
|---|---|---|
| Sheets | 17, with match and squad records | 13, with summary results only |
| Calculations | Live formulas, 22 Excel tables, 21 PivotTables | Fixed values, 19 Excel tables |
| Charts | 22 charts, including 11 PivotCharts, with 3 slicers | 22 normal charts, no slicers |

## Data and privacy

This repository does not include the course dataset, player-level squad records, student numbers or instructor contact details. The university logo, assignment text and stock images are also removed.

The public workbook shows all aggregated results, including stadium, city, coach and referee country groups with only one or two matches. Such a group can describe a single match.

## Limitations

- **Q4:** the five announcements list 40 players who were called up, not who played. They cannot show a historical club ranking. The data was collected with an automated tool and was not fully checked by hand.
- **Unverified data:** some match and referee records look incorrect or unclear (see Appendix B of the report). Some stadium names were not checked. Combining the İnönü names relies on Wikipedia.
- **Small groups:** results based on very few matches say little and should not be compared with large groups. The ranking limits (at least 20 matches for months and coaches, 10 for referee countries) still apply.
- **Comparisons:** the historical period affects many results. Opponent strength is not considered.
- **Checking the results:** totals agree across the workbook, report and slides. This shows consistency, not accuracy. The results have not been checked independently or against official statistics.
- **Rebuilding:** this repository alone is not enough to repeat the analysis. You need the course dataset and the squad announcements below.

## Contributors

- **Esra Rüzgar:** project coordination, data preparation, research methodology and project overview.
- **Ecem Karadaş:** opponent analysis (Q1) and monthly performance analysis (Q2).
- **Oğuz Pekmezci:** stadium and city analysis (Q3) and club contribution analysis (Q4).
- **Belinay Biçen:** coach performance analysis (Q5) and local vs. foreign coach analysis (Q6).
- **Kourtouma Brahim:** referee nationality analysis (Q7), key findings, limitations, recommendations and conclusion.

## Sources

- **Match data:** `qry_ANationalMatch_Data.xlsx` from the course instructor (660 rows, 63 columns).
- **Squad announcements, Turkish Football Federation (2025):** [14 March](https://www.tff.org/default.aspx?pageID=202&ftxtID=47025), [28 May](https://www.tff.org/default.aspx?pageID=202&ftxtID=47692), [29 August](https://www.tff.org/default.aspx?ftxtID=48263&pageID=202), [3 October](https://www.tff.org/default.aspx?ftxtID=48600&pageID=202), [7 November](https://www.tff.org/default.aspx?pageID=202&ftxtID=48927).
- **Stadium history:** [Wikipedia](https://en.wikipedia.org/wiki/BJK_%C4%B0n%C3%B6n%C3%BC_Stadium) (CC BY-SA) and [Beşiktaş JK](https://bjk.com.tr/en/cms/tesisler/6/106/).
- **Course materials:** Data Visualization course (Dr. Mustafa Çoruh). The Citi Bike example was used only as a model for the slide structure.

The report contains the full reference list.

## How to cite

Rüzgar, E., Karadaş, E., Pekmezci, O., Biçen, B., & Brahim, K. (2026). *Turkish National Football Team data analytics project* [Course project, Data Visualization]. Istanbul Atlas University. https://github.com/Septhomnia/turkish-national-football-team-data-analytics

## Sharing policy

This project is shared for learning and portfolio purposes. It has no open-source licence. You may read it, link to it and cite it with credit. Please ask the authors before any other use. The match dataset, federation announcements and Wikipedia content belong to their providers.
