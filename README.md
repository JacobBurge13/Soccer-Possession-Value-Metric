# Possession Value (PV) Model

# Project Overview
Possession Value(PV) is a metric I developed to quantifying individual contributions in soccer by measuring how actions influence a team's likelihood of scoring and conceding goals.

The metric utilizes two machine learning models trained on MLS match event data:
- **Scoring Probability Model:** Estimates the probability of a team scoring
- ** Conceding Probability Model:** Estimates the probability of a team conceding.

The difference between these probabilities represents the value of a given game state. Individual actions are evaluated on how they change this value, rewarding players for increasing their team's scoring probability or reducing their team's conceding proability.

Unlike traditional statistics such as goals and assists, PV captures contributions throughuot the entirety ofa possession, regardless of its eventual outcome.

# Methodology
The models utilize LightGBM to capture nonlinear relationships between event-level features and scoring outcomes.

Individual contributions are separated into five components: passing, receiving, carrying, shooting, and defending. This allows players to be evaluated not only by how much value they generate, but also by how they generate it.

Action-level values can be aggregated across possession sequences, matches and seasons, providing a consistent framework for evaluating individual players and teams at multiple levels.

# Applications
- **Player Evaluation:** Quantifying contributions beyond traditional metrics.
- **Player Profiling:** Identifying strengths, weaknesses, and stylistic tendencies.
- **Recruitment:** Benchmarking players against positional peers and identifying tactical fits.
- **Possession Analysis:**Examining how value is created and distributed throughout sequences.
- **Team Analysis:** Evaluating collective performance, attacking/ defensive effectivenss and tactical tendencies over time.

## Technical Framewrok
Python, LightGBM, scikit-learn, pandas, NumPy, PostgreSQL, Matplotlib, and mplsoccer.
