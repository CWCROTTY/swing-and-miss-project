# Stuff or Location: Predicting Swing and Miss Pitches with MLB Statcast Data

Data Science Research Project by Cameron Crotty.

Everything is in one Google Colab notebook: `swing_and_miss_project.ipynb`.

**What it does**
- Downloads regular season MLB Statcast pitch data (2022-2025) from Baseball Savant with pybaseball
- Keeps every non-bunt swing and predicts whether it is a whiff
- Compares feature groups: stuff (velocity, spin, movement, release), location, and the batter's prior whiff rate
- Models: pitch type baseline, logistic regression, and XGBoost
- Trains on 2023-2024 and tests on 2025, with results overall and by pitch family (fastball, breaking, offspeed)
- Evaluation: ROC AUC, PR AUC, log loss, Brier score, calibration, pitcher bootstrap intervals, permutation importance

**How to run:** open the notebook in Google Colab and run the cells from top to bottom. Data, result tables
(`results/`), and figures (`figures/`) are saved to the project folder in Google Drive.

**Data:** MLB Advanced Media, Baseball Savant Statcast, https://baseballsavant.mlb.com/csv-docs ;
pybaseball, https://github.com/jldbc/pybaseball
