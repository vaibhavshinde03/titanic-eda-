# Titanic EDA with Pandas

Exploratory data analysis of the Titanic passenger dataset (891 rows, 12 columns) to find what drove survival.

## What it covers
- **Inspection:** `head`, `tail`, `info`, `describe` (numeric and categorical)
- **Missing values:** Cabin (~77%) flagged then dropped, Age (~20%) imputed by median per Sex and Pclass, Embarked (2) filled with mode
- **Duplicates:** checked on full rows, on PassengerId, and ignoring ID (none found); shared tickets explained; drop logic demonstrated
- **Feature engineering:** Title, FamilySize, IsAlone, AgeGroup, FareBand, HasCabin
- **Grouping and aggregation:** `groupby`, named `agg`, `pivot_table`, `crosstab`
- **Visuals:** survival by sex, class, age, family size; fare outliers; correlation heatmap

## Headline findings
| Factor | Result |
|---|---|
| Overall survival | 38.4% |
| Women vs men | 74.2% vs 18.9% |
| 1st / 2nd / 3rd class | 63.0% / 47.3% / 24.2% |
| 1st-class women | 96.8% |
| 3rd-class men | 13.5% |
| Children vs seniors | 58.0% vs 22.7% |
| Travelling alone vs family of 2-4 | 30.4% vs 55-72% |

## Run it
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook titanic_eda.ipynb
```
Data source: https://github.com/datasciencedojo/datasets (titanic.csv)

## Next steps
Train a logistic regression / random forest on `data/titanic_clean.csv` and compare feature importance with these findings.
