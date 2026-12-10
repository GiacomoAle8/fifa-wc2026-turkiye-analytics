# Data Engineering Log: Step 2 (Explore & Clean)

**Notebook:** [`notebooks/01_data_cleaning.ipynb`](../notebooks/01_data_cleaning.ipynb) · **Owner:** Giacomo Aleotti (data engineer) · **Completed:** 10 Nov 2026

This log records every important data decision and the reason for it. It was the basis of the methods note in the executive brief.

## 1. The question in one line

Türkiye had the most valuable squad in Group D and was expected to qualify, but finished last. **Was it bad luck (poor finishing) or a real problem?** The data has to show (a) what was expected, (b) what happened and (c) why.

## 2. Raw sources

| File | One row = | Content | Used? |
|---|---|---|---|
| `World Cup 2026.csv` (Kaggle) | team (48) | group, confederation, squad market value, pre-tournament probabilities, history | Yes: the **expected** side |
| `matches.csv` (Kaggle) | match (104) | date, stage, teams, score, winner, penalties, notes | Yes: the **actual** side |
| `teams.csv` (Kaggle) | team (48) | host nation, debut, elimination round | Host flag only (the elimination round was wrong) |
| Official FIFA ranking (in the notebook code) | team | rank on 1 April and in June 2026 | Yes: replaces the wrong column |
| `manual_fifa_groupD_team_match_stats.csv` | team in a match (12) | xG, shots, possession, from FIFA Post Match Summary Reports | Yes: explains **why** |
| Free xG dataset (GitHub, mominullptr) | match | shots, xG | **Rejected** after checks (finding 7) |

## 3. Rules followed

- **Raw files are never edited.** Every change is made in code, so anyone can re-run it and get the same result.
- **Every change is logged** with `log()` → `transformation_log.csv` (15 decisions).
- **Derive, don't trust.** If a column can be calculated from the raw match results, calculate it instead of trusting a pre-made label.
- **Check every external source against a second, independent source** before using it.
- **Flag outliers, don't delete them.** In football an extreme value is usually real (e.g. France's €1,580m squad).
- **Validate with assertions.** The code stops with an error if a check fails.

## 4. Findings that required action

| # | Problem | Why it matters | Decision |
|---|---|---|---|
| 1 | The Excel file is a duplicate of `World Cup 2026.csv` | Using both would double the data | Not used |
| 2 | The FIFA ranking is wrong for **23 of 48 teams** (Türkiye 42 instead of 22; Paraguay 64 instead of 40) | With rank 42 Türkiye looks average, which hides the main story | Replaced with the official 1 April 2026 ranking; June added as a check; 10 teams spot-checked |
| 3 | `teams.csv` says South Africa went out in the group stage, but it played the Round of 32 | Wrong labels would give a wrong "stage reached" | Stage reached **calculated from the match results** |
| 4 | "Bosnia & Herz." vs "Bosnia and Herzegovina" | A join between files would fail silently | Names harmonised |
| 5 | "—" in *Last WC Result*; 8 redundant columns | "—" is not missing (= did not qualify); redundant columns risk double counting | Recoded; columns dropped |
| 6 | Squad values add up to €22.1bn vs ~€17.5bn reported | Values are rounded / approximate | Used for **ranks and comparisons**, not exact euros |
| 7 | Free xG dataset: Türkiye 0.40 xG vs Paraguay (FIFA: 2.13); impossible save counts; wrong match order | With 0.40 xG the story flips to "Türkiye created nothing" | **Rejected**. Official FIFA reports used instead |

## 5. Main transformations

1. **Clean team file:** strip spaces, harmonise names, rename columns, recode "—", drop redundant columns, replace the ranking. Checks: 48 unique teams, values > 0, probabilities in 0–100.
2. **Clean match file:** real date type, Yes/No → True/False, `extra_time` flag detected from the notes. Check: the winner agrees with the score in all 104 matches.
3. **Long format:** one row per team per match (208 rows), so goals and points are easy to sum.
4. **Group tables:** points → head-to-head points → goal difference → goals scored (2026 tie-breakers). Validation: top 2 of each group + exactly 8 third-placed teams = 32 qualifiers.
5. **Final team table:** 48 × 34, joined with `validate='1:1'`. Expectation measure: `group_gap = value_rank_in_group − group_position`.
6. **Group D xG measures:** `finishing_gap = goals − xG`, `conceding_gap = conceded − xGA`, `xg_per_shot`, `conversion_pct`. The goals are checked against `matches.csv`.

## 6. Limitations recorded for the brief

- 3 matches per team: evidence, not proof.
- xG is a model estimate; one provider (FIFA) is used for all matches.
- Market values are estimates, so they are used as ranks.
- FIFA statistics were transcribed manually; the goals are checked automatically and every value was checked by hand against the PDFs.
- The pre-tournament probabilities come from one source, with an unknown method.
- Extra time is detected from free-text notes and could miss a case.

## 7. AI use

The cleaning code was drafted and the FIFA report figures were transcribed with the help of Claude (Anthropic). Every output was reviewed and checked against the original sources by the data engineer, and every step above can be explained without AI support.
