# cisc7204-team05-SemesterProject-data-science-portfolio
## CISC7204 Semester Project — Crime and House Prices in London Boroughs

- **Team Repository:** [DeoxysD/cisc7204-london-boroughs](https://github.com/DeoxysD/cisc7204-london-boroughs) (CISC7204 Class A · Team 05)
- **My Role (LI LU SHI, MC639271):** Project Analyst — Robustness Checks (Count vs. Rate & Without Westminster), APA 7th References, and Final Submission Packaging

### Documentation & Environment
- [README.md](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/README.md) — Project overview, findings, and test-run instructions
- [CODEBOOK.md](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/CODEBOOK.md) — Sample rules, variable definitions, and statistical methods
- [requirements.txt](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/requirements.txt) — Python dependencies
- [.gitignore](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/.gitignore)

### Notebooks
- [notebooks/CISC7204-Team05-Analysis.ipynb](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/notebooks/CISC7204-Team05-Analysis.ipynb) — Full analysis notebook (with Alberto Cairo 01–05 evaluations)
- [notebooks/01_eda.ipynb](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/notebooks/01_eda.ipynb) — Initial EDA walkthrough

### Datasets ([data/](https://github.com/DeoxysD/cisc7204-london-boroughs/tree/main/data))
- [data/DESCRIPTION.md](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/data/DESCRIPTION.md) — Dataset descriptions & UK Open Government Licence notes
- [data/housing_in_london_monthly.csv](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/data/housing_in_london_monthly.csv) — Monthly borough prices, sales & crime totals
- [data/housing_in_london_yearly.csv](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/data/housing_in_london_yearly.csv) — Annual earnings, population & workplace jobs
- [data/MPS_Borough_Level_Crime_Historical.csv](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/data/MPS_Borough_Level_Crime_Historical.csv) — Metropolitan Police offence breakdown (2016–2018 snapshot)
- [data/borough_summary_2016_2018.csv](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/data/borough_summary_2016_2018.csv) — 32-borough cross-section summary

### Figures ([figures/](https://github.com/DeoxysD/cisc7204-london-boroughs/tree/main/figures) & [figures/analysis/](https://github.com/DeoxysD/cisc7204-london-boroughs/tree/main/figures/analysis))
- [fig1_baseline.png](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/figures/analysis/fig1_baseline.png) — Baseline scatter (Spearman ρ = 0.47, n = 32)
- [fig2_bars.png](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/figures/analysis/fig2_bars.png) — Baseline vs. earnings vs. raw crime count (ρ = 0.25, p = 0.168)
- [fig3_heatmap.png](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/figures/analysis/fig3_heatmap.png) — 4-variable rank-correlation matrix
- [fig4_denominator_curve.png](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/figures/analysis/fig4_denominator_curve.png) — Denominator sweep (`residents + k × jobs`, sign flip near k ≈ 1.22)
- [fig5_inner_outer.png](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/figures/analysis/fig5_inner_outer.png) — Inner London (+0.83) vs. Outer London (−0.29)
- [fig6_offence.png](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/figures/analysis/fig6_offence.png) — 11 major offences (Burglary vs. Criminal Damage)
- [crime_vs_house_price.png](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/figures/crime_vs_house_price.png) — Early draft figure
- [earnings_on_both_sides.png](https://github.com/DeoxysD/cisc7204-london-boroughs/blob/main/figures/earnings_on_both_sides.png) — Early draft figure



# Crime and house prices in London boroughs

CISC7204 Class A · Team 05

## Research question

In London, do boroughs with a higher recorded crime rate have lower average house prices?

The common-sense claim says yes. On the 2016–2018 means of 32 London boroughs, the claim does not hold.

## Dataset source and usage permissions

The working files are the two tables in the Kaggle dataset [Housing in London](https://www.kaggle.com/datasets/justinas/housing-in-london) by Justinas Cirtautas. That dataset page says the files were extracted from the [London Datastore](https://data.london.gov.uk/) and are released under the [UK Open Government Licence v2 and v3](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

The house-price series is the Greater London Authority aggregation of HM Land Registry Price Paid Data: [Average house prices](https://data.london.gov.uk/dataset/average-house-prices). Yearly earnings, population, and jobs come from the same London Datastore extract.

This repository includes those public tables and the 32-borough summary built from them. It does not include passwords, API keys, or personal records. The City of London is left out of the 2016–2018 window.

## Methods and tools

Python, pandas, NumPy, SciPy, and Matplotlib, run from `notebooks/01_eda.ipynb`.

Monthly prices are averaged to a calendar year and crimes are summed. A borough-year enters only when crime is recorded for at least 10 months. The crime rate is crimes ÷ population × 1,000. The plotted points are borough means over 2016–2018 (n = 32). Association is Spearman’s rank correlation. A partial Spearman correlation residualises both rank series on the rank of median earnings, then correlates the residuals.

## Key findings

Spearman’s ρ between the crime rate and average price is **0.47** (n = 32, p = 0.007). The association is positive: boroughs with more recorded crime per resident tend to have higher prices, not lower ones.

Median earnings move with both prices (ρ = 0.51) and the crime rate (ρ = 0.59). The raw crime count, without the population adjustment, only reaches ρ = 0.25 (p = 0.16). After earnings are partialled out of the ranks, the crime–price correlation falls from 0.47 to **0.24**.

## Limitation

The result describes 32 boroughs in 2016–2018. It does not show that crime causes high prices, and it does not describe a street or a household. Earnings sit on both sides of the scatter, so the positive ρ is not a clean measure of crime.

## What is in this repository

| Path | Contents |
| --- | --- |
| `notebooks/01_eda.ipynb` | Load, join, rate, correlations, and both figures |
| `data/housing_in_london_monthly.csv` | Monthly prices, sales, and crime totals |
| `data/housing_in_london_yearly.csv` | Annual earnings, population, jobs, and dwellings |
| `data/borough_summary_2016_2018.csv` | The 32-borough table the figures use |
| `figures/crime_vs_house_price.png` | Crime rate against average price |
| `figures/earnings_on_both_sides.png` | The same boroughs, including the crime–price correlation after earnings are removed (ρ = 0.24) |

## How to run

From the repository root, with Python 3:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_eda.ipynb
```

Run all cells. The notebook looks for `data/` in the current directory, then in the parent directory, so it also runs if the kernel starts inside `notebooks/`. It rewrites both PNG files in `figures/`.

## Portfolio

This repository is the project linked from [the portfolio site](https://deoxysd.github.io/data-science-portfolio/). The semester project is ongoing.

![Crime rate and house price](https://github.com/LI-LUSHI/cisc7204-team05-SemesterProject-data-science-portfolio/blob/main/crime_vs_house_price.png)

![Earnings on both sides](https://github.com/LI-LUSHI/cisc7204-team05-SemesterProject-data-science-portfolio/blob/main/earnings_on_both_sides.png) 


## Full project archive

The file submitted on Moodle is `cisc7204-Class_A-Team_05-FinalProjectArchive.zip`. The same pieces are in this repository:

| Path | Contents |
| --- | --- |
| `notebooks/CISC7204-Team05-Analysis.ipynb` | Full run: panel, denominator sweep, inner/outer split, offence types, six figures |
| `CODEBOOK.md` | Sample rules, variables, and what each figure is for |
| `data/DESCRIPTION.md` | Short description of each table |
| `data/MPS_Borough_Level_Crime_Historical.csv` | Borough offence counts, including 2016–2018 |
| `figures/analysis/` | The six figures the notebook writes |

Each storytelling figure in that notebook is followed by a markdown cell on Cairo’s checks: truthful, functional, beautiful, and insightful. `notebooks/01_eda.ipynb` remains the shorter walkthrough of the baseline result. Install with the same `requirements.txt`; the full notebook does not call SciPy.

