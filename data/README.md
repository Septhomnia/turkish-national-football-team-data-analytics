# Data notes

## Match data (not published)

The analysis is based on `qry_ANationalMatch_Data.xlsx`, supplied by the course instructor (Istanbul Atlas University, Data Visualization course). It has one row per match of the Turkish A National Football Team: 660 matches from 26 October 1923 to 15 November 2026, 63 columns, 94 opponents.

The file is **not** included in this repository because its redistribution terms are not known. The public workbook contains only aggregated results (counts, rates and rankings by opponent, month, stadium, city, coach and referee country). All aggregated results are shown, including groups with only one or two matches.

Main column groups: match identification, date and time, opponent and confederation, result and goals, FIFA ranking and team value (many zeros mean "not available"), tournament, stadium, city and country, attendance, referee, and both coaches. The dataset has no player or club information, which is why Q4 uses separate data.

## Squad data for Q4 (not published)

Q4 uses five official candidate-squad announcements of the Turkish Football Federation (TFF) from 2025 (143 squad entries, 40 players, 46 player-club pairs). The player-level records are not published here until redistribution permissions are confirmed. The repository keeps:

- the aggregated Q4 results (clubs ranked by distinct players), in the report, the slides and the workbook;
- the source links, listed below and in the references of the report;
- the counting rules: one player counts once per club in 2025; squads are selections, not appearances.

| Announcement | Source |
|---|---|
| 14.03.2025, Hungary matches | https://www.tff.org/default.aspx?pageID=202&ftxtID=47025 |
| 28.05.2025, USA and Mexico matches | https://www.tff.org/default.aspx?pageID=202&ftxtID=47692 |
| 29.08.2025, Georgia and Spain matches | https://www.tff.org/default.aspx?ftxtID=48263&pageID=202 |
| 03.10.2025, Bulgaria and Georgia matches | https://www.tff.org/default.aspx?ftxtID=48600&pageID=202 |
| 07.11.2025, Bulgaria and Spain matches | https://www.tff.org/default.aspx?pageID=202&ftxtID=48927 |

The pages were read with an automated tool on 8 December 2026 and not fully checked by hand.
