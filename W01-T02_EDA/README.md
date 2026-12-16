# W01-T02: Exploratory Data Analysis (EDA) with Charts

## What I did
- Loaded the Titanic dataset (seaborn version, 891 passengers) in a new notebook.
- Made 7 labelled charts: 2 histograms (age, fare), 3 bar charts (survival by sex, by class and sex, by embark town), 1 box plot (fare by class) and 1 correlation heatmap.
- Used `groupby()` to calculate survival rate by sex, class and embark town.
- Wrote 5 insights and a summary.
- Pro Challenge: repeated the EDA on a second dataset, Palmer Penguins (license CC0).
- Dataset Hunt: `datasets.md` lists 2 open-license datasets with source and license links.

## Survival rate with groupby()
Overall survival rate: 38.4% (342 of 891).

| Group | Survival rate |
|:--|--:|
| Female | 74.2% |
| Male | 18.9% |
| First class | 63.0% |
| Second class | 47.3% |
| Third class | 24.2% |
| Cherbourg | 55.4% |
| Queenstown | 39.0% |
| Southampton | 33.7% |

## 5 Insights
1. **Sex was the strongest factor.** 74.2% of women survived but only 18.9% of men (314 women and 577 men on board).
2. **Class mattered a lot.** Survival was 63.0% in first class, 47.3% in second and 24.2% in third. Third class was also the biggest group with 491 of 891 passengers.
3. **Sex and class together make a huge gap.** First class women survived 96.8% of the time while third class men survived only 13.5%.
4. **Survivors paid more.** Survivors paid an average fare of 48.4 vs 22.1 for non survivors. Fare is linked with survival (0.26) mostly because fare reflects class (-0.55).
5. **Children and people travelling with family did better.** The 83 passengers under 16 survived 59.0% vs 38.2% for older passengers. Passengers who were not alone survived 50.6% vs 30.4% for those alone.

## Summary: 3 most useful columns for predicting survival
1. **`sex`**: the biggest gap (74.2% vs 18.9%).
2. **`pclass`**: survival falls from 63.0% to 47.3% to 24.2%, with the strongest negative correlation with `survived` (-0.34).
3. **`fare`**: the strongest positive correlation with `survived` (0.26).

`age` is useful too, but it has 177 missing values and a weaker overall link, so it ranks fourth.

## Charts
![Survival by class and sex](survival_by_class_and_sex.png)
![Correlation heatmap](correlation_heatmap.png)

## Pro Challenge: Palmer Penguins (CC0)
Notebook: `W01-T02_Pro_Penguins_EDA.ipynb` (6 charts, 5 insights).
1. Gentoo are the biggest: average 5076 g, about 37% more than Adelie (3701 g) and Chinstrap (3733 g).
2. Flipper length and body mass have a 0.87 correlation, the strongest in the data.
3. Males average 4546 g and females 3862 g (about 18% more).
4. Bill length separates Adelie (38.8 mm) from Chinstrap (48.8 mm) even though their body masses are almost equal.
5. Island tells you a lot about species: all 52 Torgersen penguins are Adelie, all 68 Chinstrap live on Dream and all 124 Gentoo live on Biscoe.

![Penguin body mass boxplot](penguins_body_mass_boxplot.png)

## Files
- `W01-T02_EDA.ipynb`: Titanic EDA with all charts visible
- `W01-T02_Pro_Penguins_EDA.ipynb`: Pro Challenge notebook
- `survival_by_class_and_sex.png`, `correlation_heatmap.png`: chart images
- `penguins_body_mass_boxplot.png`: extra chart image
- `datasets.md`: open-license dataset list
