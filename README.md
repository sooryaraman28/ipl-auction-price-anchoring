# IPL Auction Price Anchoring (2018–2025)

Can a player's IPL auction price be predicted from his on-field performance, and which signings look over- or undervalued? This project combines auction, player-performance and match data for the 2018–2025 seasons and fits ridge regression models to find out.

> MSc Data Analytics dissertation project, Queen Mary University of London, 2025/26.

## What the project does

1. Cleans and combines auction results, player batting/bowling statistics and match results from several public datasets (2018–2025).
2. Matches player names across sources using name normalisation plus fuzzy matching.
3. Measures how auction price relates to performance (correlations, price bands, team spend vs win rate).
4. Fits ridge regression models (player-grouped 5-fold cross-validation, alpha chosen by grid search) to predict auction price, and uses the out-of-fold errors to flag over- and undervalued players.
5. Tests whether a player's previous auction price ("price anchoring") improves the prediction.

## Notebooks (run in this order)

| # | Notebook | What it does |
|---|----------|--------------|
| 1 | `notebooks/01_Auction_EDA_2018_2025.ipynb` | Loads and standardises the auction files; trends by season, role, price band, nationality |
| 2 | `notebooks/02_Player_Performance_EDA_2018_2025.ipynb` | Loads and standardises batter and bowler season statistics |
| 3 | `notebooks/03_Matches_EDA_2018_2025.ipynb` | Match-level EDA: toss, venues, scoring, win margins |
| 4 | `notebooks/04_Auction_Correlation_Analysis_2018_2025.ipynb` | Reads the three Excel appendices from steps 1–3, matches names across datasets, runs price-vs-performance correlations |
| 5 | `notebooks/05_Model1_Ridge_Mispricing_Regression_2018_2025.ipynb` | Ridge regression on performance only; flags most over/undervalued players |
| 6 | `notebooks/06_Model1B_PriceAnchoring_Regression_2018_2025.ipynb` | Adds the player's previous auction price as a feature |

Each notebook writes an Excel appendix that the next step reads, so run them in order.

## Key results

**Name matching (step 4):** 1,130 of 1,182 batter-season rows (95.6%) and 775 of 818 bowler-season rows (94.7%) were matched to an auction price.

**Model 1 (performance only, all matched players):** out-of-fold R² = 0.078 for batters (n = 1,130) and 0.081 for bowlers (n = 775).

**Model 1B (price anchoring, players with a prior auction price):**

| Features | Batters R² (n = 168) | Bowlers R² (n = 119) |
|----------|----------------------|----------------------|
| Performance only | 0.133 | 0.207 |
| Previous price only | 0.165 | 0.172 |
| Previous price + performance | 0.417 | 0.388 |

Model 1B uses a smaller group (players who had been auctioned before), so compare its rows with each other, not with Model 1.

## Data

Eight public Kaggle datasets are used. The raw CSV files are not included in this repository. Download them from Kaggle and place them in the project folder:

| Dataset | Period used | Author on Kaggle |
|---------|-------------|------------------|
| IPL Auction 2013–2022 | 2018–2022 | Santosh Kumar |
| IPL Auction 2023 | 2023 | Rishabh Karn |
| IPL 2024 Players Auction Stats | 2024 | Sandeep Mistry |
| TATA IPL-2025 Datasets | 2025 | Raju Sai Painkra |
| IPL – Player Performance Dataset | 2018–2022 | Sourav Banerjee |
| IPL 2023 & 2024: Batsmen & Bowler Stats | 2023–2024 | Rakesh Kudmulwar |
| IPL 2025 | 2025 | Vinayak S |
| IPL Year-Wise Dataset 08–26 | 2018–2025 | Yusuf Murtaza |

Links: [Auction 2013–2022](LINK) · [Auction 2023](LINK) · [Auction 2024](LINK) · [Auction 2025](LINK) · [Performance 2018–2022](LINK) · [Performance 2023–2024](LINK) · [Performance 2025](LINK) · [Matches](LINK)

Model 1B uses the 168 batter-season records (125 players) and 119 bowler-season records (88 players) where the player had been auctioned before.

## Requirements

Python 3, numpy, pandas, matplotlib, seaborn, scipy, openpyxl (for the Excel appendices). Notebooks 1–3 can also build an automatic EDA report with ydata-profiling (optional; they carry on without it).

## Notes

- The ridge regression is implemented directly with NumPy (normal equation), without scikit-learn, in the Model 1B notebook.
- Author: Soorya Raman, [LinkedIn](https://www.linkedin.com/in/soorya280802)
