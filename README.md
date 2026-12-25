# Combining Gapminder and World Bank Data

This workflow aligns country and year identifiers across a Gapminder CSV and World Bank urban population data. It separates quality checks from structural changes and records the cleaned tables used for the figures.

In 2007 the Spearman correlation between life expectancy and urban population share was approximately 0.75. Country-level comparisons cannot identify individual outcomes.

## Selected files

- [figures/spearman_correlations_2007.csv](figures/spearman_correlations_2007.csv)
- [figures/urbanization_group_summary_2007.csv](figures/urbanization_group_summary_2007.csv)

## Sources and reuse

Based on free material from [Gapminder](https://www.gapminder.org/free-material/) under CC BY via [Plotly](https://github.com/plotly/datasets/blob/master/gapminderDataFiveYear.csv), combined with [World Bank urban population shares](https://data.worldbank.org/indicator/SP.URB.TOTL.IN.ZS) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Country identifiers were aligned and results aggregated. The raw archives and combined rows are omitted.

Developed by Sverker during Udacity coursework with assistance from OpenAI Codex. This portfolio selection omits the original teaching materials and full course submissions. [Course terms](https://www.udacity.com/en-US/legal/terms-of-use) apply to the educational content.
