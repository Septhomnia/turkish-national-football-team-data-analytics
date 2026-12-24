# Metric definitions and conventions

These definitions apply to the report, the presentation and the public workbook. They follow the original report and the README sheet of the original workbook.

## Metrics

- **Win, draw and loss rate:** wins, draws or losses ÷ matches of the group × 100. Wins + draws + losses reconcile to the 660 matches (261 / 150 / 249).
- **Points per match (PPM):** (3 × wins + draws) ÷ matches. The same 3-1-0 rule is applied to every period. The dataset's own `TurkiyePoint` column is not used: it follows the old rule (2 points for a win until 1994) and differs from 3-1-0 in 85 rows. PPM is a comparison measure, not the historical scoring system.
- **Goal difference:** goals scored − goals conceded.

## Ranking, thresholds and ties

- **Minimum number of matches for ranking (the group's own analytical choices, not instructor rules):** at least 20 matches for a month (Q2) or a coach (Q5), at least 10 matches for a referee country (Q7). Months below 20 matches (January 11, July 8) are shown but not ranked, and months in general are interpreted with care. Without a minimum for coaches, those with one or two matches would rank first with a 100% record; 8 of the 45 coaches meet the 20-match rule. With a minimum of 15, Ersun Yanal (15 matches, 1.87) would be second; with a minimum of 30, Stefan Kuntz would drop out.
- **Ranking rule:** `RANK.EQ` on the unrounded value. Tied entries share a rank and all tied entries are shown. In Q1, four countries share 9th place with 15 matches (and three share 5th place), so 12 opponents are listed for a top 10.

## Grouping conventions

- **Coach type (Q6):** the original workbook classifies a coach with a helper column: *Local* if the dataset value of `DirectorCountry` is "Turkey", *Foreign* otherwise (27 local and 18 foreign coaches; 453 and 207 matches). The narrative text calls the same country Türkiye. Only this column is used; experience or club background is not. *Competitive* matches are all matches except friendlies. Because the two groups managed different eras, the comparison is repeated by period (split at 1990 and at 1995), by decade and by competition type.
- **Referee nationality (Q7):** matches are grouped by the dataset's `RefereeCountry`. The results are descriptive and do not suggest that referees influence results.
- **Stadiums and cities (Q3):** names are standardized with lookup tables (see `cleaning_log.md`). "İnönü Stadı", "Mithatpaşa Stadion" and "Beşiktaş İnönü Stadı" are counted as one stadium (65 matches); this rests on a secondary source (Wikipedia) and was not checked against an official one. The rebuilt Tüpraş Stadyumu is kept separate.
- **Clubs (Q4):** clubs are ranked by the number of *distinct players* (distinct player-club pairs) in five official TFF squad announcements of 2025: 143 squad entries, 40 players, 46 player-club pairs. A player who appears with two clubs counts once for each. This differs from the number of *squad selections* (squad entries per club; for example Fenerbahçe has 7 distinct players but 29 selections). A squad shows who was called up, not who played, and one year is not a historical ranking.

## Known data issues and limitations

- **Records to verify (Appendix B of the report)**, used as recorded and not checked against official sources: MatchID 656 (score text "1-4" conflicts with the numeric goals 1 and 3); MatchID 451 (recorded as a 4-2 win with 0-0 at half-time, probably because penalty shoot-out goals were included); MatchID 4 and seven further rows where the referee country equals the opponent country; the 15 matches at Mithatpaşa Stadion merged into İnönü Stadı; the 143 squad records (read from the TFF pages with an automated tool, not checked by hand); doubtful stadium and city labels, left unchanged.
- **Also unverified:** referee nationalities, and the link between the Mithatpaşa and İnönü stadium names.
- **No control for confounders:** period, competition type and opponent strength are not controlled in any comparison, so the results show patterns, not causes. The data also lacks a penalty shoot-out field, coach tenure dates and player or club information for the 660 matches.
- **Small groups (public edition):** results of groups with fewer than 3 matches (including coaches with fewer than 3 matches in the full Q5 list) are not published; they appear as `n<3` in the public workbook. Where this would allow the hidden value to be calculated from a neighbouring figure (decade totals in the Q6 coach-type table), the neighbouring cells are suppressed as well.
