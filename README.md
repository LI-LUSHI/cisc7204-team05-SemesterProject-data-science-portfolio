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

