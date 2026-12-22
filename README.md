# wnba-physicality
Has the WNBA gotten more physical, and how does that physicality affect the league's officiating and rookie class?

**Overview**

This project investigates a question that's been part of the public conversation around the WNBA in recent seasons since its spike in popularity: How has physicality in the WNBA changed across seasons, and how do particular players and teams contribute to physicality in the league?

Using publicly available play-by-play and box score data, I built a composite "physicality index" as a proxy for on-court contact (no public tracking data exists for the WNBA), and tested whether foul-call rates have risen alongside it, whether rookies and veterans are officiated differently, and which teams play the most physically demanding style.

This is a proxy-based analysis, not a tracking-data study — that limitation is treated as a first-class part of the methodology, not a caveat buried at the end.


**Motivation**

Although I am a bit of a band-wagon fan of the WNBA due to its recent spike in popularity, I really do care a lot about its development and recognition. I wanted to make a project based around it to bring more awareness to the league, especially to more of its in-depth aspects, such as player physicality.

I see a lot of talk online about how the physicality in the WNBA has evolved over time, and how officiating may be one-sided or generally unfair. This has been especially true for some of the recent rookies that have joined the WNBA, which the league has tried to address through public statements with little to no avail. Many of these conversations happen anecdotally on social media platforms, but I wanted to really try to quantify it using data.


**Research Questions**

- Which foul types have changed the most?
- Which teams commit/draw the most fouls?
- Are playoffs more physical than the regular season?


**Data Sources**

sportsdataverse — WNBA play-by-play and box score data
Basketball Reference (WNBA) — season-level advanced stats for cross-checking
League public statements on rules/points of emphasis, used to annotate the timeline with real policy events

All data used is publicly available. No tracking or proprietary data is used in this project.


**Methodology**

Physicality Index

Personal foul rate (# Personal fouls / Minutes played)
Free throw rate (FTA/FGA)
Offensive rebound rate (Offensive Rebounds / Total Rebounds)
Contact-related turnovers (offensive fouls, charges)


These are combined into an equal-weighted composite score. This is a proxy for physical contact, not a direct measurement — the repo's notebooks/ folder documents this limitation and how it shapes interpretation of the results.

Analysis


Season-over-season trend of the physicality index vs. league-wide foul-call rate
Rookie vs. veteran foul-drawn comparison, controlled for possession/drive volume
Team-level physicality leaderboard, with regular-season vs. playoff foul-rate comparison


Repository Structure

wnba-physicality/
├── data/
│   ├── raw/            # Unmodified data pulls
│   └── processed/      # Cleaned, team-game level datasets
├── notebooks/          # Exploration, feature engineering, analysis
├── src/                # Reusable pipeline scripts
├── outputs/
│   └── figures/         # Saved charts
└── README.md

Key Findings

(To be filled in as the analysis is completed.)


Trend in league-wide physicality index: —
Trend in foul-call rate relative to physicality: —
Rookie vs. veteran foul-drawn gap: —
Most/least physical teams by index: —


**Limitations**

No public tracking data exists for the WNBA, so "physicality" is proxied through box-score-adjacent events rather than measured directly (e.g., contact frequency, force, or location).
Foul-type granularity varies across seasons in the underlying data, which may affect index precision in earlier years.
The composite index uses equal weighting across components; alternative weightings could shift results and are noted as a direction for future work.


How to Reproduce


Clone this repo and install dependencies:


bash   pip install -r requirements.txt


Run the data pull script to populate data/raw/:


bash   python src/pull_data.py


Run the processing pipeline to build the team-game level dataset:


bash   python src/build_dataset.py


Open notebooks/analysis.ipynb to reproduce the physicality index, charts, and segmentation analysis.


**Future Work**

Extend the physicality index with weighted components once enough data exists to validate weights against a held-out outcome (e.g., injury rates).
Compare findings against NBA data as a benchmark for whether WNBA physicality/officiating trends differ from the men's league.
Revisit with tracking data if it becomes publicly available.


**Author**

Brooke Hughes — built as part of a data science. Feedback welcome via issues or pull requests.


