# EDA: Public Perception of Flock Cameras

Exploratory data analysis notebook (`EDA_AGV.ipynb`) examining how much attention Flock Safety cameras get in Illinois, what that attention tracks with, and how opinion of Flock differs by political group.

The notebook combines Google Trends search data with two public opinion surveys. It profiles and cleans each source, documents data anomalies, and produces three figures that each answer one research question.

## Research questions

| # | Question | Figure |
|---|---|---|
| **RQ1** | How has public *attention* to Flock cameras in Illinois changed over time, and which events line up with the spikes? | R1 |
| **RQ2** | Does Flock attention move with *opposition* activity (DeFlock) or with general surveillance interest (facial recognition, camera surveillance)? | R2 |
| **RQ3** | How does *opinion* of Flock differ across political groups, and is Flock viewed more negatively than public security cameras in general? | R3 |

The project began as "What is the public perception of Flock cameras in Chicago?" It was narrowed because Google Trends measures attention rather than approval, Trends data is only available at the media-market level, and the only opinion data found is national. Section 7 of the notebook explains these changes.

## Key findings

- **Attention is new and event-driven (RQ1).** Illinois searches for "flock camera" were near zero until late 2025 (mean 0.3 before Aug 2025, 19.8 after). Interest peaked in August 2026 and had fallen to 14% of the peak by November. The Navigator survey was fielded just after the peak.
- **Attention tracks opposition, not general surveillance (RQ2).** "flock camera" and "deflock" are strongly correlated (Pearson r = 0.95, Spearman ρ = 0.90). "deflock" tends to lead by about a month. Correlation with "facial recognition system" (r = 0.05) and "camera surveillance" (r = 0.30) is weak.
- **Flock is viewed more negatively than cameras in general (RQ3).** In 2022, all party groups were net positive on generic public cameras. In 2026, every group except MAGA Republicans is net negative on police use of Flock. Concern about data sharing with ICE splits sharply by party (34% of Democrats vs. 11% of MAGA Republicans).

## Data sources

| Role | Source | Files | Measures |
|---|---|---|---|
| Primary | Google Trends, Illinois, monthly, Nov 2021 – Nov 2026 | `time_series_*` | Search attention, relative 0–100 |
| Primary | Navigator Research national survey, Sept 2026 (n = 1,000 registered voters) | `navigator_flock_sept2026.csv` | Opinion of Flock |
| Secondary | YouGov daily poll, Oct 2022 (U.S. adults) | `yougov_poll_data.csv` | Feelings about generic public security cameras |
| Secondary | Google Trends regional and related queries | `by_region_*`, `searched_with_*` | Where people search and what they search for |

The raw data files are not bundled with the notebook itself.

## Notebook outline

1. **Setup and loading**: loads all CSVs from the raw data folder and builds a file inventory.
2. **Dataset profiles**: shape, schema, nulls, and `describe()` for every file, with a summary of what stands out.
3. **Anomalies**: detects and logs data problems in code, with the rows affected and the action taken.
4. **Cleaning**: parses dates and the "Breakout"/percent query values, drops redundant YouGov columns, splits Navigator percentages from net scores, and writes cleaned files to `data/processed/`.
5. **Distributions**: shape statistics and plots (Figures D1, D2).
6. **Relationships**: one figure per research question (R1, R2, R3), each with a "so what" and a "what next".
7. **Research questions revisited**: explains how and why the questions changed.

## Data quality issues handled

- One Google Trends export is empty (header only) and is excluded.
- Duplicate Trends exports are detected and skipped. When a term appears in several exports, the version with the highest peak is kept.
- Each Trends export is scaled 0–100 independently, so levels are not compared across files. Correlations are still valid.
- Regional Trends values are shares between the compared terms (each row sums to 100), not interest levels.
- Flock-related series are heavily zero-inflated and right-skewed. The 2026 surge is treated as signal and kept. The "ban flock cameras" series is too sparse to analyze.
- The Navigator CSV was transcribed by hand from the published PDF. It mixes percentages with net scores, and 8 values are derived rather than printed. The notebook checks that support + oppose + not sure = 100 and that net scores match their components.
- The YouGov file has no sample size, poll date, or publish date. The poll date is taken from the URL, and results are treated as directional only.

## Outputs

**Processed data** (written to `data/processed/`):

| File | Contents |
|---|---|
| `trends_monthly_IL.csv` | All monthly Trends series joined into one table |
| `yougov_clean.csv` | Cleaned YouGov poll |
| `navigator_percent.csv` | Navigator percentage rows |
| `navigator_net_scores.csv` | Navigator net-score rows |
| `*_parsed.csv` | Related-query files with numeric `increase_pct` and an `is_breakout` flag |

**Figures** (PNG copies written to `figures/eda/`):

| File | Description |
|---|---|
| `D1_trends_distributions.png` | Histograms and boxplots of monthly Trends interest |
| `D2_opinion_query_distributions.png` | Navigator values, YouGov answers, and related-query intent |
| `R1_attention_timeline.png` | Attention over time with event and survey dates |
| `R2_correlations.png` | Correlation matrix, scatter plot, and lag analysis |
| `R3_opinion_by_party.png` | Party net opinion (2022 vs. 2026) and concerns heatmap |

## Setup and usage

**Requirements:** Python 3 with Jupyter, `pandas`, `numpy`, and `matplotlib`. A recent matplotlib (3.10 or later) is recommended, since the notebook uses the `orientation` and `tick_labels` arguments of `boxplot`.

```bash
pip install pandas numpy matplotlib jupyter
```

**Expected folder layout.** Paths in the notebook are relative to the notebook's location (`notebooks/EDA M4/`):

```
repo/
├── data/
│   ├── raw/          # input CSVs (DATA_DIR = ../../data/raw)
│   └── processed/    # created by the notebook
├── figures/
│   └── eda/          # created by the notebook
└── notebooks/
    └── EDA M4/
        └── EDA_AGV.ipynb
```

**To run:**

1. Place the raw CSVs in `data/raw/`.
2. Open the notebook from its own folder and run all cells from top to bottom. The output folders are created automatically.

If your layout differs, edit `DATA_DIR` and `FIG_DIR` in the setup cell. The notebook asserts that the output folder is never the raw folder, so processed files cannot overwrite inputs.

## Limitations

- Trends data is Illinois-wide and measures attention, not approval. Chicago-only data was not available.
- Both surveys are national, not Illinois-specific, and differ in wording, population (registered voters vs. adults), and year. The 2022 vs. 2026 comparison is directional, not a significance test.
- The correlation analysis uses about 23 monthly points (Jan 2025 onward), which is too few for formal causal tests such as Granger.
- Query-intent labels come from keyword rules checked by hand.

## Suggested next steps

- Pull GDELT daily news volume and tone for "Flock Safety" to test whether coverage precedes search interest.
- Re-export Trends at weekly resolution for 2026 to date the peak to specific stories.
- Join DeFlock / Finding Flock camera counts per media market with the regional Trends shares.
