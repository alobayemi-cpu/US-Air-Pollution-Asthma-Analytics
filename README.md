# Examining PM2.5 Air Pollution and Asthma Prevalence Across U.S. States

## Project Overview

This project uses Python to examine whether the number of days with PM2.5 above a threshold was associated with asthma prevalence across all 50 U.S. states from 2019 to 2023. The dataset contains 250 observations, with one record per state per year.

## Analysis Methods

- **Descriptive statistics** summarized PM2.5 exceedance days and asthma prevalence across states and years.
- **Regression analysis** examined the relationship between PM2.5 exceedance days and asthma prevalence.
- **ANCOVA and two-way fixed-effects regression** assessed the association while accounting for differences across states and years.
- **Post-hoc comparisons** examined specific differences after the overall analysis.

## Key Finding

After accounting for state and year effects, the analysis found no statistically significant association between PM2.5 exceedance days and asthma prevalence in the same year (p ≈ 0.73).

## Visualizations
![Figure 1](figure_01.png)

![Figure 2](figure_02.png)

![Figure 3](figure_03.png)

![Figure 4](figure_04.png)

![Figure 5](figure_05.png)

![Figure 6](figure_06.png)

![Figure 9](figure_09.png)

![Figure 10](figure_10.png)

![Figure 11](figure_11.png)

![Figure 12](figure_12.png)

- **U.S. choropleth maps** show the geographic distribution of asthma prevalence and PM2.5 exceedance days by state.
- **State-by-year heatmap** shows how asthma prevalence varied from 2019 to 2023.
- **Scatterplot** shows the relationship between PM2.5 exceedance days and asthma prevalence across all 250 observations.
## Key Findings

| Measure | Result |
| --- | ---: |
| U.S. states included | 50 |
| Study period | 2019–2023 |
| State-year observations | 250 |
| Two-way fixed-effects model, PM2.5 coefficient | ≈ 0.0022 |
| Two-way fixed-effects model, p-value | ≈ 0.73 |

After accounting for state and year effects, the analysis did not find a statistically significant association between PM2.5 and asthma prevalence in the same year.

[View the full analysis and saved outputs](PM25_Asthma_State_Fixed_Effects_Analysis.ipynb)
