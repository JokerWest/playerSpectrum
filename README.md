# playerSpectrum

*a football-inspired classification script*

## 🎯 Overview

A machine learning system that identifies football players with similar playing styles,
clusters them into style groups, and predicts player styles using performance statistics.

Built on **15,946 player-seasons** from the top five European leagues (2017-18 → 2024-25),
playerSpectrum ships as a reusable pipeline with three capabilities:

| Task | Output |
| :--- | :--- |
| **Style discovery** | 7 playing-style clusters learned from 17 per-90 features via KMeans on PCA space |
| **Style prediction** | XGBoost classifier at **94.6%** cross-validated accuracy (Random Forest: 92.9%) |
| **Similarity search** | Per-season, evolution, and career-average modes; cosine + Euclidean + position overlap |

---

## The 7 playing styles

| # | Style | Players | Signature features |
| :--- | :--- | ---: | :--- |
| 0 | Creative Wide Midfielder / Inside Forward | 2,506 | High key passes, PPA, progressive receptions |
| 1 | Poacher | 2,215 | High goals/90, xG/90, shots/90; low key passes |
| 2 | Destroyer (DM) | 2,834 | Very high blocks, interceptions, tackles, recoveries |
| 3 | Goalkeeper | 2,203 | Near-zero outfield actions; high pass completion |
| 4 | Elite Playmaker / Attacking Midfielder | 1,083 | Highest key passes, PPA, progressive carries |
| 5 | Deep-Lying Playmaker / Ball-Playing Defender | 1,604 | High progressive passes, recoveries, tackles |
| 6 | Balanced Defender / Fullback | 3,501 | Moderate across all defensive and passing metrics |

Styles are **continuous, not discrete** — players blend roles (a "FW,MF" player is
genuinely both a poacher and a creator). The system reports a **cluster confidence**
score per player, flagging hybrids (confidence < 0.5) as versatile.

---

## Dataset

**Source:** [Top 5 League Football Player Stats (2017-2025)](https://www.kaggle.com/datasets/emrey3lmaz/top-5-league-football-player-stats-2017-2025) — originally scraped from FBref.

| Property | Value |
| :--- | :--- |
| Leagues | Premier League, La Liga, Serie A, Bundesliga, Ligue 1 |
| Seasons | 2017-18 → 2024-25 (8 seasons) |
| Rows | 15,946 player-seasons (after a 450-minute filter) |
| Raw columns | 178 |
| Modelling features | 17 per-90 style metrics |

### The 17 features

| Group | Features |
| :--- | :--- |
| Attacking | `Per 90 Minutes_Gls`, `Per 90 Minutes_Ast`, `Per 90 Minutes_xG`, `Per 90 Minutes_xAG` |
| Shooting | `Standard_Sh/90`, `Standard_SoT%` |
| Passing | `Total_Cmp%`, `KP_`, `PPA_`, `PrgP_` |
| Progression | `Progression_PrgC`, `Progression_PrgR` |
| Defensive | `Tackles_Tkl`, `Tackles_TklW`, `Performance_Int`, `Blocks_Blocks`, `Performance_Recov` |

---

## Pipeline
