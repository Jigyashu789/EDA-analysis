# Exploratory Data Analysis with Seaborn

A hands-on EDA notebook covering distribution, categorical and relational plots with pandas and seaborn, on three classic datasets.

## What's inside

- **Tips** (`sns.load_dataset('tips')`): bill vs tip relationships, day/time breakdowns
- **Titanic**: survival by class, sex and age; fare and age distributions; KDE comparison of survivor ages
- **Flights** (`sns.load_dataset('flights')`): passenger trends over years and months, heatmaps

## Run it

```bash
pip install pandas seaborn matplotlib notebook
jupyter notebook "EDA anlysis.ipynb"
```

The Titanic data isn't bundled. Download `train.csv` from the [Kaggle Titanic competition](https://www.kaggle.com/c/titanic/data), save it next to the notebook as `train 1.csv` (or change the `read_csv` path in cell 5).

## Skills shown

Data loading and inspection · univariate and bivariate plots · grouped bar plots · KDE and histograms · heatmaps · reading patterns from charts
