# Project Summary: Titanic EDA

## Objective
Perform Exploratory Data Analysis on the Titanic passenger dataset (891 passengers) with Python and Pandas to find out which categories of passengers had higher survival rates.

## Research questions
1. Did women have a higher survival rate than men?
2. Did passenger ticket class influence survival rates?
3. Was passenger age related to survival rates?

## Three key findings
1. **Gender:** women survived at **74.2%** versus **18.9%** for men, a gap of 55.3 percentage points. The gap held in every class.
2. **Class:** survival fell with class: First **63.0%**, Second **47.3%**, Third **24.2%**.
3. **Age:** children (12 and under) had the highest survival rate, **58.0%**, versus **36.0%** for adults (18-40). The relationship is mainly a child advantage, not a steady decline (overall age/survival correlation about -0.06).

Overall survival was 38.4% (342 of 891).

## Conclusion
Survival was strongly associated with sex, ticket class and age. Women, children and first-class passengers fared best. These are associations, not proof of cause. Limitations: 177 ages (19.9%) were estimated by group median, some groups are small (for example seniors), and no statistical tests or models were used.

## Technical skills gained
Pandas (inspection, grouping, aggregation, `pd.cut`, pivot tables); handling missing values and duplicates with justified choices; data-type conversion; Matplotlib and Seaborn visualisation; correlation analysis and its limits; robustness checking; writing findings with numbers; reproducible Jupyter notebooks; Git and GitHub.
