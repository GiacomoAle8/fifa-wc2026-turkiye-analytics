# The Most Valuable Squad, The Biggest Fall
### Why Türkiye finished last in Group D at the FIFA World Cup 2026 — a board-level analytics case

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20cleaning-150458?logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-statistics-8CAAE6?logo=scipy&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly%20%7C%20Matplotlib-visualization-3F4F75?logo=plotly&logoColor=white)
![Status](https://img.shields.io/badge/status-completed-2E8B57)

> Group project for the **Data Visualization for Business Analytics** Datathon · MSc in Business Analytics, Nova SBE (Lisbon) · November 2026 · Team 09

![Executive dashboard](docs/img/dashboard_preview.png)

---

## TL;DR

| | |
|---|---|
| **Client (role-play)** | Executive Committee of the Turkish Football Federation (TFF) |
| **Board question** | Should the Federation review *why* Türkiye did not convert its chances, and how it conceded, **before** changing the national-team squad and staff? |
| **Answer** | **Yes.** Türkiye created the most chances in the group but converted the fewest. A replay of the group on those chances qualifies Türkiye **88% of the time**. Fix the conversion, not the squad. |
| **My role** | **Data engineer**: data exploration, cleaning, validation and data sourcing (notebook `01`) |

---

## 1. The business problem

Türkiye arrived at the 2026 World Cup with the **most valuable squad in Group D** (€620m, Transfermarkt estimate), a **70% pre-tournament chance to qualify** and FIFA rank 22. It finished **4th of 4 with 3 points** and went out.

With Euro 2028 next and Euro 2032 at home, the Board must decide whether to **rebuild** the squad and staff or first **diagnose** what went wrong. We acted as an analytics consulting team and answered three questions:

1. **What happened?** How unusual was this result?
2. **What drove it?** Was it lack of chances, poor finishing, or defence?
3. **What should the Board do next?**

## 2. Key insights

**① The most valuable squad finished last, and that almost never happens.**
Across all 48 teams, squad value is strongly linked to group points (Spearman ρ = 0.81). Of the 12 group favourites by value, 10 won their group. Türkiye was the only one to finish last: a value-rank gap of **−3, the worst of all 48 teams**.

**② The problem was conversion, not creation.**
Türkiye created the **most chances in the group (5.50 xG, 70 shots)** but scored only 3 goals. That is a **4.3% conversion rate, the lowest in the group** (USA: 18.2%). It also conceded 5 goals from only 3.13 expected goals against.

> **xG (expected goals)** = how many goals a team *should* score given the quality of its chances. Business analogy: the expected value of a sales pipeline. A €2.1m pipeline that closes at €0 means the problem is *closing* deals, not *generating* them. That is Türkiye vs Paraguay: 2.13 xG, 0 goals.

**③ Two scoreless defeats explain most of the gap.**
Against Paraguay (0–1) and Australia (0–2), Türkiye had 62 shots and 0 goals from 3.79 xG. The expected goal difference of **+2.37 became −2**: 57% of the gap comes from finishing, 43% from goals conceded.

<p align="center"><img src="docs/img/xg_vs_goals.png" width="48%" alt="xG vs goals"> <img src="docs/img/simulation.png" width="48%" alt="Simulation"></p>

**④ On its chances, Türkiye should have qualified.**
We replayed Group D **200,000 times** (Poisson goals drawn from each match's official xG, with the 2026 tie-breakers):

| | Base case | Stress test (xG −20%, xGA +20%) |
|---|---|---|
| Expected points | 5.7 (actual: 3) | 4.7 |
| P(advance) | **88%** | 75% |
| P(finish last) | 5% | 11% |

## 3. Recommendation

| # | Action | KPI (benchmark = other three Group D teams) | Targets |
|---|---|---|---|
| **R1** | Shot-by-shot review of the 62 shots in the two defeats (shot choice, position, accuracy) | Conversion ≥ 12.9% · xG per shot ≥ 0.09 | 57% of the gap |
| **R2** | Review the whole defensive phase (organisation, set pieces, the sequences behind the 5 goals) | Goals conceded ≤ xGA | 43% of the gap |
| **R3** | Grow the youth base before Euro 2032 at home | Children reached · new registered youth players | Long term |

No € impact is claimed: the data has no cost or revenue information, so impact is expressed as a share of the gap and as qualification probability.

## 4. How it was built

```
Raw data (Kaggle + official FIFA reports)
        │
        ▼
01_data_cleaning.ipynb ──► data/clean/*.csv    (one source of truth for the team)
        │
        ├──► 02_drivers_analysis.ipynb          5 hypotheses: correlations, gaps, xG / xGA, match level
        └──► 03_simulation_recommendations.ipynb  Poisson simulation, sensitivity, KPI benchmarks
                        │
                        ▼
        dashboard/ · reports/ (executive brief + boardroom pitch)
```

### Data engineering highlights (my part)
- **Never edit raw files.** Every transformation is in code and is logged with a `log()` function (15 decisions → [`transformation_log.csv`](data/clean/transformation_log.csv)).
- **Derive, don't trust.** The group tables and the stage each team reached are **recomputed from the 104 match results** with the 2026 tie-breakers, because the source labels were wrong (e.g. South Africa).
- **Cross-check every source.** The FIFA ranking in the dataset was **wrong for 23 of 48 teams** (Türkiye 42 instead of 22), so I replaced it with the official release. With the wrong rank, Türkiye looks average and the main story disappears.
- **Reject bad data, even when it is convenient.** A free xG dataset was tested and **rejected**: it gave Türkiye 0.40 xG vs Paraguay, against FIFA's official 2.13, and it had impossible goalkeeper-save counts. Using it would have flipped the recommendation.
- **Official FIFA match statistics** (xG, shots, possession) for the 6 Group D matches were transcribed from FIFA's Post Match Summary Reports, with a link to each PDF. The goals are checked automatically against the match results.
- **Assertions stop the pipeline** if something is off (e.g. 48 unique teams; 32 qualifiers = top 2 of 12 groups + 8 best third-placed teams).

Full decision log: [`docs/data_engineering_log.md`](docs/data_engineering_log.md)

## 5. Repository structure

```
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_data_cleaning.ipynb              # Step 2 · exploration, cleaning, validation  (Giacomo)
│   ├── 02_drivers_analysis.ipynb           # Step 3 · hypotheses H1–H5                   (Paolo)
│   └── 03_simulation_recommendations.ipynb # Step 5 · simulation + KPIs                  (Pietro)
├── data/
│   ├── README.md                           # sources, data dictionary, how to get raw files
│   ├── raw/fifa/                           # official FIFA match stats, transcribed (with source links)
│   ├── raw/kaggle/                         # not tracked: download instructions in data/README.md
│   └── clean/                              # outputs of notebook 01, used by every other step
├── outputs/                                # tables and charts written by notebooks 02 and 03
├── dashboard/turkiye_dashboard.html        # executive dashboard (single HTML file)
├── reports/                                # executive brief (PDF) and boardroom presentation (PDF)
└── docs/                                   # data engineering log, images
```

## 6. Run it yourself

```bash
git clone https://github.com/GiacomoAle8/fifa-wc2026-turkiye-analytics.git
cd fifa-wc2026-turkiye-analytics
pip install -r requirements.txt
```

- **Notebooks 02 and 03** run immediately: they read the clean data already in `data/clean/`.
- **Notebook 01** rebuilds `data/clean/` from scratch. First download the three Kaggle files into `data/raw/kaggle/` (links in [`data/README.md`](data/README.md)).

All notebooks find the project folder automatically, so they also run in Google Colab after `git clone`. Re-running the pipeline reproduces every clean file byte for byte.

## 7. Limitations (the honest part)

- **Small sample:** 3 matches per team. That is evidence, not proof: enough to know *where to look*, not to prove causes.
- **Association ≠ causation:** squad value is linked to results, but it does not cause them.
- **xG is a model estimate.** We use **one provider (FIFA) for all matches** so the comparison is consistent.
- **Market values are estimates** (rounded; they add up to €22.1bn vs ~€17.5bn reported in the press), so we use them as **ranks**, not as exact euros.
- **The simulation treats goals as independent** and ignores game state (e.g. Paraguay played the second half with ten men).

## 8. Team

| Member | Role |
|---|---|
| **Giacomo Aleotti** | **Data engineer**: exploration, cleaning, official FIFA ranking, group tables, FIFA xG transcription & validation |
| Paolo Cavagnoli | Analyst: five hypotheses, reconciliation checks |
| Fabio Barbagallo | Visualisation designer: executive dashboard and Tableau views |
| Elisa Danieli | Visualisation designer: executive dashboard and Tableau views |
| Pietro Cassera | Lead & strategist: storyline, simulation, recommendations |

Course: *Data Visualization for Business Analytics*, Nova SBE, 2026/27.

**AI-use note:** generative AI tools (Claude, ChatGPT) helped draft parts of the code, the figure transcription and the texts. All outputs were reviewed and verified by the team against the original sources, and the team remains responsible for the analysis.

## Data sources

1. khayalmammadov, *FIFA World Cup 2026 – 48 Teams Dataset*, Kaggle (market values from Transfermarkt, qualification probabilities from Yahoo Sports)
2. mann14, *2026 FIFA World Cup* (104 match results), Kaggle
3. FIFA/Coca-Cola Men's World Ranking, 1 April and June 2026
4. FIFA Training Centre, Post Match Summary Reports, matches 4, 6, 31, 32, 59, 60
