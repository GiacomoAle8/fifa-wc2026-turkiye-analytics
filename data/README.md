# Data

## Folder layout

| Folder | Content | Tracked in git? |
|---|---|---|
| `raw/kaggle/` | The three original Kaggle files (never edited) | **No**: download them yourself (see below) |
| `raw/fifa/` | `manual_fifa_groupD_team_match_stats.csv`: official FIFA match statistics, transcribed by the team | Yes |
| `clean/` | The six outputs of `notebooks/01_data_cleaning.ipynb`. Every other step reads only these | Yes |

## How to get the raw Kaggle files

Download these files into `data/raw/kaggle/` with the exact names below, then run `notebooks/01_data_cleaning.ipynb`:

| File | Kaggle dataset |
|---|---|
| `World Cup 2026.csv` | [khayalmammadov – FIFA World Cup 2026, 48 Teams Dataset](https://www.kaggle.com/datasets/khayalmammadov/fifa-world-cup-2026-48-teams-dataset) |
| `matches.csv`, `teams.csv` | [mann14 – 2026 FIFA World Cup](https://www.kaggle.com/datasets/mann14/2026-fifa-world-cup) |

## Official FIFA match statistics (`raw/fifa/`)

xG, shots, shots on target and possession for the **6 Group D matches** (FIFA match numbers 4, 6, 31, 32, 59, 60), taken from the "Match Summary – Key Statistics" page of FIFA's **Post Match Summary Reports** ([FIFA Training Centre – Match Report Hub](https://www.fifatrainingcentre.com/en/fifa-world-cup-2026/match-report-hub.php)).

- One row per team per match (12 rows): each match appears twice, once from each team's point of view.
- Every row has a `source_url` pointing to its PDF.
- Notebook 01 checks automatically that the goals match the official results in `matches.csv`.
- The values were checked by hand against the PDFs (10 Nov 2026).

## Clean data dictionary

### `wc2026_teams_clean.csv`: one row per team (48 × 34)

| Column | Meaning |
|---|---|
| `team`, `group`, `confederation` | Identifiers |
| `market_value_eur_m` | Squad market value, € millions (Transfermarkt estimate, used for ranking) |
| `value_rank` / `value_rank_in_group` | 1 = most valuable of the 48 / of its group of 4 |
| `value_share_of_group_pct` | Share of the group's total squad value |
| `fifa_rank_apr2026`, `fifa_rank_jun2026` | Official FIFA ranking (replaces the wrong column in the source) |
| `prob_qualify_group_pct`, `prob_title_pct` | Pre-tournament probabilities (Yahoo Sports, as stated in the dataset) |
| `group_points`, `group_gf`, `group_ga`, `group_gd`, `group_position` | Group table **recomputed from the match results** with the 2026 tie-breakers |
| `group_gap` | `value_rank_in_group − group_position`. Negative = did worse than its value (Türkiye: −3) |
| `stage_reached` (0–6), `stage_reached_label` | Furthest round played, derived from the match results |
| `advanced_from_group`, `wins`, `draws`, `losses`, `goals_for`, `goals_against` | Whole-tournament record |
| `host_nation`, `debut` | Flags |

### Other files

| File | Rows | One row = |
|---|---|---|
| `wc2026_matches_clean.csv` | 104 | one match (typed dates, penalty and extra-time flags) |
| `wc2026_team_matches_long.csv` | 208 | one team in one match (`goals_for`, `goals_against`, `result`, `points`) |
| `groupD_team_match_stats_fifa.csv` | 12 | one team in one Group D match: xG, xGA, shots, possession |
| `groupD_xg_team_totals.csv` | 4 | one Group D team: `finishing_gap` = goals − xG, `conceding_gap` = conceded − xGA, `xg_per_shot`, `conversion_pct` |
| `transformation_log.csv` | 15 | one cleaning decision and the reason for it |
