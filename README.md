# Voter-Turnout
# 🗳️ India Lok Sabha Elections — Deep Analysis (1951–2019)

A comprehensive data science project analyzing **68 years of Indian parliamentary elections** across 17 Lok Sabha cycles. The project covers everything from exploratory data analysis and statistical testing to time-series forecasting, machine learning, and novel creative insights derived from constituency-level data.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Analysis Modules](#analysis-modules)
- [Key Findings](#key-findings)
- [Installation](#installation)
- [Usage](#usage)
- [Outputs](#outputs)
- [Dependencies](#dependencies)

---

## Overview

This notebook performs a multi-layered analysis of Indian Lok Sabha election data, structured across 14 analytical modules. The goal is to uncover patterns in voter turnout, party dominance, geographic trends, and predictive signals that span the entire democratic history of independent India.

**What makes this project stand out:**

- Constituency-level analysis across all 17 elections (1951–2019)
- Gender inference for candidates using name-based heuristics
- Novel metrics: Election Heat Index, Voter Efficiency Ratio, Suppression Score, Dynasty Index
- Forecasting using Holt-Winters, ARIMA, and Prophet
- ML-powered upset/flip prediction with SHAP explainability
- Constituency name NLP clustering using TF-IDF character n-grams

---

## Dataset

**Source file:** `India_Lok_Sabha_Master_Dataset_1951_2019.xlsx`

The workbook contains three sheets:

| Sheet | Description |
|---|---|
| `Master_Constituency_Data` | Constituency-level results for every election |
| `State_Year_Summary` | Aggregated state-level metrics per election year |
| `National_Year_Summary` | National-level summary per election year |

**Key columns used:**

`Election_Year`, `State`, `Constituency`, `Total_Electors`, `Total_Voters`, `Turnout_Pct`, `Winner_Party`, `Winner_Candidate`, `Runnerup_Party`, `Runnerup_Candidate`, `Winner_Votes`, `Runnerup_Votes`, `Margin_Votes`, `Margin_Pct`

> **Note:** Update the `FILE_PATH` variable in the notebook to point to your local copy of the dataset before running.

---

## Project Structure

```
VoterTurnout.ipynb        # Main analysis notebook (14 modules)
lok_sabha_cleaned.csv     # Cleaned & feature-engineered dataset (generated)
*.png                     # Exported visualizations (generated on run)
README.md
```

---

## Analysis Modules

### 1. Data Loading & Setup
Loads all three Excel sheets, verifies shapes and column names, and configures visualization defaults.

### 2. Data Audit
Full missing-value audit with counts, percentages, and sample values for each column. Includes a missing-value heatmap and bar chart.

### 3. Data Cleaning & Feature Engineering
- Type coercion and string normalization
- Imputation of `Turnout_Pct` and `Margin_Votes` where derivable
- Outlier removal (turnout outside 5–100%)
- New features: `Decade`, `Era`, `Margin_Category`, `Electorate_Size`, `INC_Win`, `BJP_Win`

### 4. Exploratory Data Analysis (EDA)
- National turnout trend (mean, median, ±1 SD)
- Distribution plots (histograms + boxplots) for key numeric columns
- Correlation heatmap
- Top 15 parties by total wins
- State × Year turnout heatmap
- Win margin distribution by political era
- Violin plots of turnout by era

### 5. Statistical Testing
- One-way ANOVA and Kruskal-Wallis test on turnout across eras
- Chi-square test for party dominance vs era
- Pearson correlation between electorate size and turnout
- Shapiro-Wilk normality test on win margins
- OLS regression: `Turnout ~ Margin_Pct + Election_Year`

### 6. Time-Series Forecasting
- ADF stationarity test
- ACF / PACF plots
- Holt-Winters Exponential Smoothing forecast (2024, 2029, 2034)
- ARIMA(1,1,1) forecast with 95% confidence intervals
- Facebook Prophet forecast

### 7. Machine Learning — INC Win Prediction
- Logistic Regression, Random Forest, Gradient Boosting
- 5-fold cross-validation with F1 scoring
- XGBoost classification (optional)
- SHAP summary plots for model explainability
- Confusion matrix heatmaps

### 8. PCA & Clustering
- PCA on constituency-level features (2 components)
- KMeans elbow curve and silhouette analysis
- Final k=4 clustering with cluster profile summary

### 9. Advanced Competitive Analysis
- INC ↔ BJP seat flip analysis by state and year
- Constituency volatility index (SD of win margin)
- Dominant party per state per era
- Win margin compression trends (INC vs BJP)
- Lorenz curve and Gini coefficient for vote concentration

### 10. Year-Specific Analysis
- Per-year summary: constituencies, states, turnout, margin, votes cast, party wins
- Dual-axis turnout vs margin chart
- Seat share stack plot (INC / BJP / Others)
- Total votes cast per election
- Party fragmentation index (unique winning parties)
- Year-on-year turnout change

### 11. Women's Participation Analysis
- Gender inference from candidate names using curated Indian name lists and title/suffix rules (~80–85% accuracy)
- Women winners and runner-ups per year (count + %)
- Top states and parties by women winners
- Women vs men performance comparison (turnout, margin, votes)
- Women's representation by political era

### 12. Constituency-Level Deep Dive
- Coverage analysis (elections appeared per constituency)
- Party strongholds (≥70% win rate)
- Volatility and safety rankings
- Electorate growth (1951→2019)
- Constituency churn (new vs disappeared seats)
- Turnout trajectory for most persistent constituencies

### 13. Creative Insights
Six novel analytical angles:
1. **Dynasty Index** — same surname winning the same seat ≥3 times
2. **Election Heat Index** — composite competitiveness score (high turnout + low margin)
3. **Underdog Ratio** — runner-up votes / winner votes over time
4. **Electorate Surge vs Turnout Drop** — scatter of growth vs participation change
5. **Party Longevity Score** — active eras × total wins
6. **Margin Momentum** — did winners improve or lose their advantage vs the prior election?

### 14. Upset Predictor (ML)
Predicts whether a constituency will **flip** to a different party, using:
- Lag features: previous margin, previous turnout, previous party
- Derived features: turnout change, electorate growth rate
- Models: Logistic Regression, Random Forest, Gradient Boosting
- Evaluation: ROC-AUC, classification report, confusion matrix
- Feature importance + permutation importance
- Flip probability scores for the most recent known state of each constituency

---

## Key Findings

- **National turnout rose steadily** from ~46% in 1951 to ~67% in 2019, with a dip in the 1990s coalition era.
- **ANOVA confirms** turnout differences across political eras are statistically significant (p < 0.05).
- **Electorate size is weakly negatively correlated** with turnout — larger constituencies tend to vote at slightly lower rates.
- **Incumbent retention rate** averages around 40–50%, varying significantly across eras.
- **Summer elections** (April–May) dominate modern India and show strong turnout; winter elections showed wider variance in earlier decades.
- **Women's representation** has grown from under 5% in the 1950s to around 14% by 2019, but progress has been slow and uneven.
- **Photo-finish elections** (margin < 1,000 votes) are rare but persistent, with certain states disproportionately producing them.
- **The BJP geographical takeover** is clearly visible in the heatmap: INC-dominant states flipped progressively from the 1980s onward.

---

## Installation

```bash
# Clone the repository
git clone https://github.com/your-username/lok-sabha-turnout-analysis.git
cd lok-sabha-turnout-analysis

# Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### requirements.txt

```
pandas
numpy
matplotlib
seaborn
scikit-learn
statsmodels
scipy
xgboost
shap
prophet
openpyxl
```

---

## Usage

1. Place the dataset file at the path configured in the notebook or update `FILE_PATH`:
   ```python
   FILE_PATH = "path/to/India_Lok_Sabha_Master_Dataset_1951_2019.xlsx"
   ```

2. Launch Jupyter:
   ```bash
   jupyter notebook VoterTurnout.ipynb
   ```

3. Run all cells in order. Each cell is self-contained within its module. Output charts are saved as `.png` files and a cleaned CSV (`lok_sabha_cleaned.csv`) is written to disk.

> **Tip:** Optional cells requiring `xgboost`, `shap`, and `prophet` are clearly marked. If these packages are not installed, you can skip those cells without affecting the rest of the analysis.

---

## Outputs

| File | Description |
|---|---|
| `lok_sabha_cleaned.csv` | Feature-engineered master dataset |
| `missing_heatmap.png` | Missing data visualization |
| `turnout_trend.png` | National turnout 1951–2019 |
| `correlation.png` | Correlation matrix |
| `state_year_heatmap.png` | State × Year turnout |
| `forecast.png` | ARIMA + Holt-Winters forecast |
| `shap_summary.png` | SHAP feature importance |
| `pca_clusters.png` | PCA + KMeans constituency clusters |
| `flip_heatmap.png` | INC ↔ BJP seat flips |
| `voter_efficiency.png` | State efficiency scores |
| `efficiency_heatmap.png` | State × Year efficiency |
| `swing_heatmap.png` | INC–BJP gap by state and year |
| `geo_takeover.png` | Dominant party heatmap (all states) |
| `women_over_years.png` | Women's participation over time |
| `year_turnout_margin.png` | Turnout vs margin dual-axis chart |

---

## Dependencies

| Package | Purpose |
|---|---|
| `pandas`, `numpy` | Data manipulation |
| `matplotlib`, `seaborn` | Visualization |
| `scikit-learn` | ML models, clustering, PCA |
| `statsmodels` | OLS regression, ARIMA, Holt-Winters |
| `scipy` | Statistical tests |
| `xgboost` | Gradient boosted classifier (optional) |
| `shap` | Model explainability (optional) |
| `prophet` | Bayesian forecasting (optional) |
| `openpyxl` | Excel file reading |

---

## Notes on Methodology

- **Gender inference** is heuristic-based (~80–85% accuracy) and should be treated as directional rather than exact.
- **Dynasty Index** uses surname matching as a proxy — it captures repeated surnames in the same constituency but cannot verify family relationships.
- **Voter Suppression Score** is a statistical signal, not evidence of intentional suppression. High scores indicate constituencies where electorate growth outpaced participation.
- Constituency boundaries have changed over the decades due to delimitation exercises; the analysis uses names as identifiers and acknowledges that some historical matches may be imperfect.

---

## License

This project is released under the MIT License.
