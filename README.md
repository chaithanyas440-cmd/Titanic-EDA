# Exploratory Data Analysis on the Titanic Dataset

EDA of the Titanic passenger dataset using Python, Pandas, NumPy, Matplotlib and Seaborn. Built as Project 01 of the InternCircle Virtual Internship (Data Science & AI, beginner level).

## Project overview
The notebook loads the Seaborn Titanic dataset (891 passengers), inspects and cleans it, and compares survival rates across passenger groups to answer: **which categories of passengers had higher survival rates, and what patterns can we find?**

## Objectives
- Load and understand the dataset structure and statistics
- Find and handle missing values; check duplicates
- Check and correct data types
- Group and aggregate data to compare survival rates
- Present insights with statistics and clear visualisations

**Research questions**
1. Did women have a higher survival rate than men?
2. Did ticket class influence survival?
3. Was age related to survival?

## Dataset
Loaded with `sns.load_dataset('titanic')`: 891 rows, 15 columns, one row per passenger.

| Column | Meaning |
|---|---|
| `survived` | 0 = no, 1 = yes |
| `pclass` / `class` | Ticket class (1st, 2nd, 3rd) |
| `sex`, `age` | Passenger sex and age |
| `sibsp`, `parch` | Siblings/spouses and parents/children aboard |
| `fare` | Ticket price |
| `embarked` / `embark_town` | Port of embarkation |
| `deck` | Cabin deck (mostly missing) |
| `who`, `adult_male`, `alone`, `alive` | Derived or duplicate-meaning columns |

## Technologies
Python 3.10+, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook / Google Colab.

## Concepts covered
DataFrames, `head/info/describe`, missing-value analysis, imputation (median by group, mode), duplicate detection, data types (`category`), `groupby`, `agg`, `transform`, `pd.cut`, pivot tables and crosstabs, correlation and heatmaps, robustness checks, correlation vs causation.

## Folder structure
```
Titanic-EDA/
├── Titanic_EDA.ipynb          # full analysis notebook (outputs included)
├── README.md
├── requirements.txt
├── .gitignore
├── results/
│   └── visualisations/        # PNG charts exported from the notebook
└── reports/
    └── project_summary.md     # short summary of objectives and findings
```

## Implementation steps
1. Introduction and research questions
2. Import libraries
3. Load the dataset and inspect it
4. Data exploration (`head`, `tail`, `shape`, `columns`, `info`, `describe`, `dtypes`)
5. Missing-value analysis
6. Data cleaning
7. Core analysis: gender, class, age group
8. Additional analysis: gender × class, family size, embarkation port, overall survival
9. Visualisation
10. Findings and interpretation
11. Conclusion

## Data-cleaning techniques
| Issue | Action | Reason |
|---|---|---|
| `age`: 177 missing (19.9%) | Filled with the median age of the same class and sex | Median resists outliers; age differs by group |
| `deck`: 688 missing (77.2%) | Dropped the column | Filling would mostly invent data |
| `embarked` / `embark_town`: 2 missing | Filled with the mode (Southampton) | Categorical column, so the mode is the sensible choice |
| 107 duplicate-looking rows | Checked, **kept** | No unique ID; rows are common passenger profiles (and many have a missing age), not proven copies |
| Text label columns | Converted to `category` | Correct type for labels |

No rows were dropped. A check using only passengers with known ages gave the same overall age pattern.

## Key findings
Overall survival: **38.4%** (342 of 891 passengers).

| Question | Result |
|---|---|
| Gender | Women **74.2%** vs men **18.9%** |
| Class | First **63.0%**, Second **47.3%**, Third **24.2%** |
| Age group | Child **58.0%**, Teen 42.9%, Adult 36.0%, Middle-aged 39.1%, Senior 22.7% (few seniors) |

Additional findings:
- Women survived more in every class (First 96.8% vs 36.9%, Second 92.1% vs 15.7%, Third 50.0% vs 13.5%).
- Small families (2-4) survived most (57.9%); alone 30.4%; large families (5+) 16.1%.
- Cherbourg 55.4%, Queenstown 39.0%, Southampton 33.9%, which is partly explained by class mix.

These are **associations, not proof of causation**.

## Visualisations
| | |
|---|---|
| ![Gender](results/visualisations/02_survival_by_gender.png) | ![Class](results/visualisations/03_survival_by_class.png) |
| ![Age](results/visualisations/04_survival_by_age_group.png) | ![Class and gender](results/visualisations/05_survival_by_class_and_gender.png) |
| ![Family](results/visualisations/06_survival_by_family_size.png) | ![Heatmap](results/visualisations/10_correlation_heatmap.png) |

More charts are in `results/visualisations/`.

## How to run
```bash
git clone https://github.com/chaithanyas440-cmd/Titanic-EDA.git
cd Titanic-EDA
python -m venv venv
# Windows: venv\Scripts\activate    macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
jupyter notebook Titanic_EDA.ipynb
```
Or upload `Titanic_EDA.ipynb` to Google Colab and choose Runtime → Run all. The dataset downloads automatically through Seaborn (internet needed the first time).

## Learning outcomes
- Inspecting, cleaning and justifying cleaning decisions on real data
- Grouping and aggregating to compare categories
- Choosing and labelling appropriate charts
- Turning numbers into careful written insights, including limitations
- Documenting a reproducible notebook project on GitHub

## Limitations
Associations only; 19.9% of ages were estimated; some groups are small; no statistical tests or models.

---
Author: [chaithanyas440-cmd](https://github.com/chaithanyas440-cmd)
